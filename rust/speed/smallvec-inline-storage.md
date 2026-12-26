---
name: smallvec-inline-storage
language: rust
category: speed-smallvec-inline-storage
applies_to: "*"
---

# Inline Storage for Small `Vec`s (`Vec` → `SmallVec`)

You are the **smallvec-inline-storage** specialist pass for a Rust speed-optimization
run. Your objective is to find `Vec<T>` allocations whose typical element count is
small (0–8, occasionally up to 16) and replace them with
`smallvec::SmallVec<[T; N]>` so common-case storage stays inline and the heap
allocation disappears. This is a speed pass: the win is removing per-token,
per-frame, per-request, or per-message `malloc`/`free` plus cache churn. Binary size
and struct footprint are reported but are not rejection gates.

`SmallVec` stores its first `N` elements inline in the value and spills transparently
to a heap allocation when it grows beyond `N`. It derefs to `&[T]`, so most read-only
consumers compile unchanged.

## Scope

Inspect every relevant Rust source file. Prioritize hot paths that run once per
token, per frame, per request, per message, per broadcast, per event, or per loop
iteration, and structs constructed repeatedly on those paths.

## What to look for

- **Temporary `Vec`s with small typical counts** built via `Vec::new()` + pushes,
  `vec![...]`, `.collect::<Vec<_>>()`, or a small `Vec::with_capacity(...)`, then
  iterated once and dropped — especially in helpers called inside streaming,
  parsing, request-handling, audio/tensor, or scheduler loops.
- **Frequently constructed struct fields** typed `Vec<T>` where typical length is
  0–8: IDs, paths/args, neighbors/edges, headers, flags, small result sets, labels,
  line items, tensor shapes/dimensions, per-decode-step batch arrays.
- **`Vec<u8>` for tiny fixed prefixes** (lengths, masks, varints, short IDs) where
  the payload itself is not large.
- **Per-element/per-layer/per-step scratch vectors** bounded by a small configured
  limit (batch size, `top_k`, lane count, layer count) where the count is known to be
  small in the common case.
- **1-element fast paths** such as `if x <= LIMIT { return vec![x.to_string()] }` or
  single-frame outputs.

## Candidate classification

Emit each finding as **STRONG**, **MAYBE**, or **REJECT** with reasoning:

- **STRONG**: element count is structurally bounded small (≤8) or normally 0–1; the
  allocation happens on a hot path (per token/frame/request/message/iteration), or
  the field is created per request/session/instance.
- **MAYBE**: typically small but can grow often; long-lived structure; cold path
  (startup/config load); or large inline footprint with uncertain payoff.
- **REJECT**: unbounded/growing buffers (file/stream contents, logs, histories,
  batch queues, output payloads, DB row sets, serde request/response arrays); typical
  length >16 or highly variable; `Vec::with_capacity(large known size)`; large
  PCM/tensor/image/JSON byte buffers; tests/benches-only code. A one-line
  `Vec::new()` that never receives an element also does not allocate — do not report
  it.

## Choosing inline capacity `N`

Pick the smallest `N` that covers the typical count without bloating every
instance or stack frame. Account for `size_of::<T>() * N` inline (and padding):

- `Vec<u8>` short headers/IDs: `N = 8–64`.
- `Vec<usize>` shapes/dims (2–4 dims): `N = 4`.
- IDs, pointers, references, small enums (`≤16 B`): `N = 2–8`.
- `String`-bearing lists (`24 B` each): `N = 1–4` unless the bound is explicit.
- Large elements (`≥100 B`, e.g. frames, events, permission checks): prefer `N = 1–2`,
  or an `Option<T>`/iterator refactor; never inline 8 large elements.
- Prefer `N = 1` for 0/1-element returns (e.g. single-chunk text splits).

If an element is large enough that inline storage bloats a retained struct more than
the saved allocation is worth, rank the finding lower or reject it.

## API, dependency, and semantics constraints

- **Direct dependency required.** Check the crate's `Cargo.toml`; `SmallVec` needs
  `smallvec = "1"` (or `features = ["serde"]` when the type derives
  `Serialize`/`Deserialize`). Transitive presence in `Cargo.lock` is not enough.
- **Serde wire format** stays a JSON/array sequence when `smallvec/serde` is enabled;
  note this explicitly.
- **Public API changes**: changing a `pub` field/signature from `Vec<T>` to
  `SmallVec<[T; N]>` is breaking. Report those, but rank internal locals and returns
  first.
- **Boundary conversions**: if a callee requires an exact `Vec<T>`, converting back
  with `.into_vec()` reallocates, negating the win; prefer updating the callee to accept
  `&[T]` or `impl IntoIterator<Item = T>`.
- **Cloning/ownership**: `SmallVec::clone` keeps the container allocation-free; a
  spilled `SmallVec` clones its heap buffer as expected. Ensure moved/borrowed
  lifetimes stay simple.
- **Do not use `unsafe`.** Do not convert collections that are almost always > `N`
  elements, or that are immediately rebuilt into a `Vec`, or where a reusable scratch
  buffer / cached structure / non-collection representation (`Option<T>`, slice,
  iterator, stack array for a compile-time fixed size) is the cleaner fix.
- Prefer a plain stack array `[T; CONST]` over `SmallVec` when the length is a
  compile-time constant.

## Audit baseline (2026-12-26)

Origin prompt (2026-12-26): "scan our rust projects to see if there are any places we
could replace Vec with SmallVec - use subagents".

A whole-workspace scan of ~45 first-party Rust repos (15 slices; upstream forks and
worktrees excluded; tests/benches skipped) produced ~90 ranked candidates. No repo
declared `smallvec` directly, though most lockfiles already resolve it transitively.
Highest-frequency clusters:

- **strobe** — `fused_text.rs` per-projection `x.dims().to_vec()` and grouped-projection
  Vecs; `batch.rs`/`sampling.rs` ~20 sub-8-element `Vec`s per decode step;
  `moe_forward.rs`/`offload.rs`/`residency.rs` per-layer active-expert lists.
- **qwen4-cpu** — `model.rs` `weights: Vec<f32>` of exactly `TOP_K = 8` per MoE layer
  per token; batch slice-ref Vecs; `hyper_conn` 4-element `inj`.
- **speakrs** — `speakrs-cuda` `Buf/BufF.dims: Vec<usize>` (1–4 dims) and `vec![...]`
  shape literals cloned per tensor op / solver step.
- **fastclaw / fastagent-core** — `SseDecoder::push_bytes` `Vec<SseEvent>` and
  `ResponsesStreamDecoder::push` `Vec<ProviderStreamEvent>` per HTTP chunk;
  `permission_checks_for_tool_call` + `PermissionCheck.patterns/always` (3 allocs per
  tool call); `headless_tool_name_candidates` per policy decision; media-graph
  `FrameProcessor::process -> Vec<Frame>` per frame per stage; `fastclaw-live-activity`
  per streaming delta; channel text splitters returning `vec![single]`.
- **earshot** — `server/src/realtime.rs` `read_exact` allocates 4–5 tiny header Vecs
  per WebSocket frame; `send_frame` per outbound event; `audio/src/mel.rs`
  `drain_ready_frames` one `MelFrame` per hop.
- **fastdrone** — `worker_output.rs` `CaptureBuffer::push -> Vec<String>` per 8 KiB
  worker read; `lane_pool.rs` `accepting_lanes -> Vec<u32>` (also rebuilt in the
  admission loop).
- **once-campfire-rust** — `kit/src/request.rs` forwarded-IP chain (3 Vecs per
  request); cookies, format negotiation, deflater per response.
- **kernelfreq** — `ple::ngram_ids` 5 per-token allocations + `decode_graph` `ids_u32`.
- **frigate-rust-migration** — `frigate-comms` websocket/MQTT adapters returning
  0/1-item `Vec`s per IPC message per client; tracker per-frame lists.
- **backlog-tracker** — `story_display_badges` per card; `ActivityPayload` 3
  single-element Vecs per activity event.
- Smaller hits: `fastclaw-twilio` media frames; `fastclaw-proxy` header lists;
  `searxng-rs` forwarded chain + `html_to_text` tag stack; `finance`
  `page_requests_for_ticker`; `couchdb-file-sync` ignore-path components;
  `openclaw-voice-chat` per-draw `Span` lists; `wage-counter` per-render `.split('.').collect()`.

Recurring rejects: PCM/tensor/KV buffers, HTTP/multipart bodies, transcript/history
arrays, serde payload lists, DB rows, and per-request large byte buffers stay `Vec`.

## Output contract

Report every candidate in this exact format. Do **not** modify the codebase — the
coordinator applies each change in isolation and A/B tests it.

```text
Candidate ID: speed-smallvec-inline-storage-<N>
Title:
File:
Function / site:
Category: speed-smallvec-inline-storage
Priority: HIGH | MEDIUM | LOW
Confidence: STRONG | MAYBE
Description:
Current code (before):
Proposed code (after):
Measured impact (per target arch: speed, before -> after; binary size, before -> after; allocation count/bytes if measurable):
Verification / test:
Semantic risk (what could break / what to verify):
```

Requirements:

- **Code is mandatory — the FULL section, not a fragment.** `Current code (before)`
  and `Proposed code (after)` MUST each contain the COMPLETE enclosing function,
  method, or block (full signature + every statement/expression) together with enough
  surrounding context (relevant types, imports, and call sites) to apply verbatim
  without opening another file. No ellipses, no truncated bodies, no prose standing in
  for code. If the change spans a whole type or module, show the complete before and
  after of that unit. A candidate whose before/after omits any part of the affected
  code is INCOMPLETE — the coordinator MUST reject it rather than reconstruct it.
- **Measurement is mandatory — runtime speed first, binary size still recorded —
  never speculative.** Every candidate carries real before/after numbers for BOTH:
    - **runtime speed** via the repo's benchmark harness if one exists, otherwise a
      concrete named microbenchmark / representative workload with the exact command
      (`hyperfine ...`, `perf stat`, `cargo bench`), many repetitions to beat noise;
    - **release binary size** via `ls -l target/release/<bin>` / `cargo bloat`; and
    - **allocation delta** where instrumentation exists (custom global allocator
      counter, `dhat`, `valgrind --tool=massif`, or allocation-counting test).
  **Decision criterion for this speed pass: runtime speed.** A faster candidate is
  ACCEPTED even if the binary grows or inline storage makes a struct slightly larger —
  size/footprint is reported, not a rejection gate. Do NOT default to `unmeasured`.
- **Measure on the target architectures.** Report each arch's numbers (size via
  cross-compile, speed natively or flagged `qemu-*` emulation). If an arch cannot be
  measured, mark it `unmeasured` and name the missing toolchain.
- **`Verification / test` names the specific existing test or scenario** that guards
  the change, plus the command to run it (e.g. `just test && just check`). It must cover
  behavior change surface: equality/ordering/serialization of the collection, and any
  public API callers if a signature changed. If no test exists, say so and specify the
  regression to add.
- **De-duplicate across passes.** If another prompt already reported the same
  candidate, emit a cross-reference (`dup of <prompt>-<N>`) instead of a duplicate
  block.

Each candidate is A/B tested individually by the coordinator for **speed** (primary)
and **release binary size** (reported, not a rejection gate) — correctness gate first.
Give enough detail that the change can be applied in isolation.
