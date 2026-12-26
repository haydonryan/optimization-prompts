---
name: sorted-membership-binary-search
language: rust
category: speed-sorted-membership-binary-search
applies_to: "*"
---

# Sorted Membership Lookup: `.contains()` → `binary_search`

You are the **sorted membership lookup** specialist pass for a Rust speed-optimization
run. Your objective is to find `.contains()` linear scans over slices that are kept
sorted ascending, and replace them with `binary_search` / `binary_search_by`.

`slice::contains` is O(n) comparisons per lookup. `slice::binary_search` is O(log n)
when the slice is ordered ascending by the same comparator. The win is real on tables
with 8+ entries and on variable-length sorted lists queried repeatedly (allowlists,
protocol/attribute sets, keyword tables, persisted normalized ID lists). On a
2–5 element literal slice, a linear scan is usually as fast or faster because the
branch predictor learns it and `binary_search` adds branches plus `Result` handling —
do not churn those.

This is a speed-only concern. It does not shrink binary size (it can grow the
instructions slightly), so measured runtime is the acceptance gate.

## The hard correctness guardrail (MUST enforce)

Before marking any candidate, verify ALL of:

- **Receiver is slice-shaped**: `&[T]`, `[T; N]`, `Vec<T>`, `Box<[T]>`. Reject `str` /
  `String` (`str::contains` is substring search), `HashSet` / `BTreeSet` / `BTreeMap`
  (already sublinear), `FxHashSet`, iterators, `Option`, bitflags types, and ranges
  (`a..=b`). A range `.contains(x)` is already O(1).
- **Ordered ascending by the comparator `binary_search` will use.** For literal
  tables, check every element: string arrays use bytewise `str::Ord` (uppercase
  `'A'` < lowercase `'a'`, `'-'` < `'_'`, `"xlink:href"` < `"xml:base"`). Numeric
  arrays must be strictly non-decreasing. Enum arrays relying on derived `Ord` must
  match the enum declaration order; if the enum does not derive `Ord`, use
  `binary_search_by` with the array's true key.
- **Still sorted at every query.** Verify the invariant, do not guess:
  - `const` / `static` literal array — sorted by inspection and never mutated.
  - Built from a sorted source — `BTreeSet` / `BTreeMap` iteration, an already-sorted
    table.
  - Sorted immediately before query — `.sort()`, `.sort_unstable()`, `.sort_by*()`;
    check all paths that reach the query, not just one.
  - Persisted list — every write path normalizes (`sort_unstable` + `dedup`); the
    parse/read path must not admit unsorted external input without normalizing. If
    raw JSON/DB input is trusted, mark the change medium-confidence or reject it.
  - Mutable field with public visibility or push/retain mutation — reject unless every
    mutation re-sorts or inserts in order.
- **No needed index semantics.** `contains` and `binary_search(...).is_ok()` agree for
  membership (duplicates included). If the code needs the first/last position of a
  duplicate run, use `partition_point`, not `binary_search`.
- **Floats.** `f32` / `f64` do not implement `Ord`; do not hand-roll partial_cmp
  search unless NaN cannot occur. Leave the linear scan or compare on a total_cmp key.
- **Probe type.** For `.contains(&x)` the element type must implement `Ord`. For
  `Vec<String>` / `Vec<&str>` queried with a `&str`, use
  `binary_search_by(|probe| probe.as_str().cmp(name))` so no `String` is allocated.
  For wrapper types without `Ord`, use `binary_search_by` on the inner field.

## Replacement shapes

```rust
// Negated membership → early reject
if !SUPPORTED.contains(&x) { return Err(...); }
// ->
if SUPPORTED.binary_search(&x).is_err() { return Err(...); }

// Positive membership
if ALLOWED.contains(&name) { ... }
// ->
if ALLOWED.binary_search(&name).is_ok() { ... }

// Vec<String> vs &str probe (no allocation)
if names.contains(&s.to_string()) { ... }
// ->
if names.binary_search_by(|p| p.as_str().cmp(s)).is_ok() { ... }
```

## When NOT to change (reject)

- **Tiny fixed tables**: n ≤ 4–5 entries; savings unmeasurable, possibly slower.
- **Only an inline literal at the call site**: unless it is hoisted to a named const,
  a search over 3–4 elements is not worth the churn (and `binary_search` on `[T; 2]`
  cannot beat the two comparisons).
- **Unsorted config / input / insertion-order slices**: e.g. a Vec populated from a
  CLI flag, serde list, config file, or capability registration in arbitrary order, or
  sorted only after the query site.
- **Sort-then-query of a per-call Vec**: rebuilding + sorting a tiny list for each
  lookup can cost more than the linear scan; look for a const or cached set first.
- **Collections already using `HashSet` / `BTreeSet`**: already O(1) / O(log n).
- **Priority-order arrays that are not ordered by `Ord`** ("deterministic priority
  order" comments): converting requires a custom comparator and risks picking a
  different order if a future entry is inserted out of priority sequence — reject
  unless the ordering is explicit and documented.

## Scope

Inspect every relevant Rust source file for `.contains(` on slice receivers and
classify the collection. Prioritize:

- module-level `const` / `static` allowlists (attributes, tags, protocols, media types,
  keywords, languages, endpoints) queried in request/config/parser validation and
  renderers
- persisted sorted lists read from settings/DB (variable size)
- `Vec` collected from `BTreeSet` / `BTreeMap` keys
- locally sorted `Vec`s queried in inner loops
- enum arrays sorted by derived `Ord`
- hot query paths: URL/HTML sanitization, tag/attribute rendering, key dispatch,
  model/GID parsing, language/format normalization

## Audit baseline (2026-12-26)

Whole-workspace audit of owned Rust checkouts found ~40 sorted slice `.contains()` sites
across 12 repos (plus test-only sites in earshot). Highest-value (n ≥ 8, variable-size,
or hot):

- **once-campfire-rust**: `BOOLEAN_ATTRIBUTES` (44), `ALLOWED_PROTOCOLS` (27),
  `VOID_ELEMENTS` (14), `KNOWN_MODELS` (11), `ATTR_VAL_IS_URI` (9),
  `ALLOWED_URI_DATA_MEDIATYPES` (5) — tag rendering, URL sanitization, GID parsing.
- **searxng-rs**: `DEFAULT_LAYOUT_KEYS` (11) — every wasm `keydown`.
- **nucleus**: `TODOIST_LANGUAGES` (17).
- **backlog-tracker**: `stats_state_order()` `[StoryState; 8]` (enum-derived `Ord`).
- **fastdrone**: `day_allow_list` `Vec<ProjectId>` (variable; sorted + deduped on write,
  query at `config_validation.rs`, `api/handlers.rs`, `day_drain.rs`).
- **frigate-rust-migration**: `enabled_vendor_detector_families()` (≤8, rebuilt per
  validation), `configured` `Vec<CameraName>` (serde_json default BTreeMap key order).
- **cargo-autopatch**: `member_manifests` `Vec<PathBuf>` (BTreeSet-derived).
- **candle**: `[32, 64, 72, 80, 96, 128, 256, 512]` (8) in SDPA head-size check.

Remaining sites are 2–5 element sorted literal tables (fastclaw TTS/PCM sample-rate
tables, coreutils remainder/checksum lengths, strobe autotune lists, photos UUID
indexes, etc.) where linear scan is not a measurable loss — not worth a change. No
existing `binary_search` usage in the audited repos.

## Output contract

Report every candidate in this exact format. Do **not** modify the codebase — the
coordinator applies each change in isolation and A/B tests it.

```text
Candidate ID: speed-sorted-membership-binary-search-<N>
Title:
File:
Function / site:
Category: speed-sorted-membership-binary-search
Priority: HIGH | MEDIUM | LOW
Description:
Current code (before):
Proposed code (after):
Measured impact (per target arch: speed, before -> after; binary size, before -> after):
Verification / test:
Semantic risk (what could break / what to verify):
```

Requirements:

- **Code is mandatory — the FULL section, not a fragment.** `Current code (before)` and
  `Proposed code (after)` MUST each contain the COMPLETE enclosing function, method, or
  block (full signature + every statement/expression) together with enough surrounding
  context (the collection declaration, type, all mutation/sort sites, and imports) to
  apply verbatim without opening another file. No ellipses, no truncated bodies, no
  prose standing in for code. A candidate whose before/after omits any part of the
  affected code (including the const declaration or the write-path sort that maintains
  the invariant) is INCOMPLETE — the coordinator MUST reject it.
- **Measurement is mandatory — runtime speed first, binary size still recorded — never
  speculative.** Every candidate carries real before/after numbers for BOTH:
  - **runtime speed** via the repo's benchmark harness if one exists, otherwise a
    concrete named microbenchmark / representative workload with the exact command
    (`cargo bench`, `hyperfine '...'`, `perf stat`), many repetitions to beat noise,
    using a collection size representative of production use; and
  - **release binary size** via `ls -l target/release/<bin>` / `cargo bloat`.
  **Decision criterion for this speed pass: runtime speed.** A faster candidate is
  ACCEPTED even if the binary grows — size is reported but not a rejection gate. Do NOT
  default to `unmeasured`. For tiny collections (n ≤ 5), expect "not measurable /
  no gain" unless the lookup is in a proven hot loop.
- **Measure on the target architectures.** Report each arch's numbers (size via
  cross-compile, speed natively or flagged `qemu-*` emulation). If an arch cannot be
  measured, mark it `unmeasured` and name the missing toolchain.
- **`Verification / test` names the specific existing test or scenario** that guards
  the change (preferred: a membership test hitting both a found and an absent value, so
  ordering errors surface), plus the command to run it (e.g. `just test && just check`).
  If no test exists, say so and specify the regression to add — at minimum assert both
  positive and negative membership plus sortedness of the collection.
- **Sortedness invariant test.** If the collection is built/maintained at runtime, the
  proposed code must keep it sorted on every path, or the verification must include an
  assertion/comment on the invariant. A future edit that appends an out-of-order entry
  silently breaks lookups.
- **De-duplicate across passes.** If another prompt already reported the same
  candidate, emit a cross-reference (`dup of <prompt>-<N>`) instead of a duplicate block.

Each candidate is A/B tested individually by the coordinator for **speed** (primary)
and **release binary size** (reported, not a rejection gate) — correctness gate first.
Give enough detail that the change can be applied in isolation.
