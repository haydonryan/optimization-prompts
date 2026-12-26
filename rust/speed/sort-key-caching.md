---
name: sort-key-caching
language: rust
category: speed-sort-key-caching
applies_to: "*"
---

# Sort Key Caching for Speed (`sort_by_key` -> `sort_by_cached_key`)

You are the **sort-key-caching** specialist pass for a Rust speed-optimization run.
`slice::sort_by_key` calls its key closure O(n log n) times. When that closure does real
work — allocation, parsing, normalization, map lookup, locking, filesystem probing — the
sort spends most of its time recomputing keys. `slice::sort_by_cached_key` computes each
key once, sorts by the cached keys, then applies the permutation. Both sorts are stable.

This is a speed-only concern: `sort_by_cached_key` allocates O(n) key storage and runs a
permutation pass, so it can slightly increase binary size / allocator footprint. Measured
runtime is the acceptance gate.

## Scope

Inspect every relevant Rust source file. Enumerate every `sort_by_key` and
`sort_unstable_by_key` call site — including method-reference keys such as
`sort_by_key(std::fs::DirEntry::file_name)` — and classify each key closure by cost.

## What to look for (cached-key candidates)

Propose `sort_by_cached_key` when the key closure recomputes expensive work on every
comparison:

- **Allocations**: `.to_string()`, `format!`, `.to_lowercase()` / `.to_ascii_lowercase()`,
  `.to_string_lossy().to_string()`, `.to_string_lossy().replace(...)`,
  `std::fs::DirEntry::file_name` (`OsString`), `DirEntry::path` (`PathBuf`), `.to_owned()`,
  `collect()`. (A plain field `.clone()` is not a caching candidate — use the comparator
  rule below.)
- **Parsing / splitting**: `parse::<T>()`, `split` / `rsplit_once` followed by parse,
  `file_stem`, `strip_prefix`, path component walks, `encode_utf16().count()` /
  `chars().count()`, numeric/enum parsing helpers.
- **Lookups**: `HashMap` / `BTreeMap` / `serde_json::Value` lookups, set membership,
  string hashing, index-to-trait lookups.
- **Locking and I/O**: mutex acquisition plus field read, `stat` / `metadata` /
  `file_type()` calls, other filesystem probes.
- **Derived state**: `HashSet` construction, parent-chain walks, and helper calls that are
  not O(1).

Prefer avoiding the key work entirely when a cheaper form exists, and make that the
proposal — do **not** propose `sort_by_cached_key` for these:

- **Field clone key** (`sort_by_key(|x| x.name.clone())`, or any key that merely copies
  an owned field) -> comparator `sort_by(|a, b| a.name.cmp(&b.name))` (or
  `.cmp(&b.name.as_str())` via the borrow). Zero allocation, no cached key Vec. Apply
  this to `.clone()` keys everywhere: the comparator beats both `sort_by_key` and
  `sort_by_cached_key`.
- **JSON/string field key** (`sort_by_key(|x| x["name"].to_string())`) -> compare borrowed
  `.as_str()` / `.as_bytes()`.
- Use `sort_by_cached_key` only when the key must be transformed (lowercased, parsed,
  looked up) and cannot be compared directly.

## When to keep `sort_by_key` (do not propose the cached variant)

- Key is a cheap scalar/field read: integer, timestamp, enum, tuple of fields, `.len()`,
  `const fn`, small enum `match`, or bounded fixed-array lookup.
- Slice is tiny or fixed-size: the cached key allocation and permutation cost exceeds any
  savings.
- Closure is not pure/deterministic or depends on mutable external state: caching changes
  key evaluation count from O(n log n) to O(n) and would change behavior.
- Stability is required. Both forms are stable; never substitute `sort_unstable_by_key`
  for `sort_by_key` unless stability is proven irrelevant.
- Key borrows from the element (returns `&str` / `&T` tied to the closure input): the
  compile-time lifetime rules already reject this; rewrite as a comparator instead.

## Audit baseline (2026-12-26)

A whole-workspace audit of our Rust checkouts found ~234 real `sort_by_key` call sites:
~198 (85%) key on cheap fields and must stay `sort_by_key`; ~36 (15%) are expensive-key
candidates. Recurring expensive patterns: `DirEntry::path` / `DirEntry::file_name`,
`.to_lowercase()` / `.to_string()`, path-stem and prefix parsing, `HashMap` / JSON lookups,
mutex-guarded field reads, and filesystem `stat` inside `ls`-style comparators.

## Output contract

Report every candidate in this exact format. Do **not** modify the codebase — the
coordinator applies each change in isolation and A/B tests it.

```text
Candidate ID: speed-sort-key-caching-<N>
Title:
File:
Function / site:
Category: speed-sort-key-caching
Priority: HIGH | MEDIUM | LOW
Description:
Current code (before):
Proposed code (after):
Measured impact (per target arch: speed, before -> after; binary size, before -> after):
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
      (`hyperfine 'process 10M items'`, `perf stat`, `cargo bench`), many repetitions
      to beat noise, on a slice size representative of production use; and
    - **release binary size** via `ls -l target/release/<bin>` / `cargo bloat`.
  **Decision criterion for this speed pass: runtime speed.** A faster candidate is
  ACCEPTED even if the binary grows — size is reported but not a rejection gate. Do NOT
  default to `unmeasured`.
- **Measure on the target architectures.** Report each arch's numbers (size via
  cross-compile, speed natively or flagged `qemu-*` emulation). If an arch cannot be
  measured, mark it `unmeasured` and name the missing toolchain.
- **`Verification / test` names the specific existing test or scenario** that guards
  the change, plus the command to run it (e.g. `just test && just check`). If no test
  exists, say so and specify the regression to add.
- **De-duplicate across passes.** If another prompt already reported the same
  candidate, emit a cross-reference (`dup of <prompt>-<N>`) instead of a duplicate
  block.

Each candidate is A/B tested individually by the coordinator for **speed** (primary)
and **release binary size** (reported, not a rejection gate) — correctness gate first.
Give enough detail that the change can be applied in isolation.
