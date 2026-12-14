---
date: 2026-12-13
repo: leanprover/lean4
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "Lean4 drops GMP, adds sandboxing, and speeds up core paths"
excerpt: "A week of major runtime changes, broader sandboxing, and many kernel/elaborator performance fixes."
commits: 119
---

### Major runtime and type-theory shifts
**Lean no longer depends on GMP** — Nat/Int big integers moved to a Lean-written implementation, removing the external GMP build dependency while keeping proofs and runtime support aligned.

**Big-number runtime and proof work** — Big naturals were reworked again during the week, including faster 64-bit digit arithmetic, new wide-word helpers, and a more robust verification story that no longer leans on step budgets or trusted glue.

**`PProd`, `PSigma`, and `PUnit` were redesigned** — Core universe behavior shifted for `PProd`/`PSigma` to be sort-polymorphic, and `PUnit` moved to `Type u` with a new `SUnit` for the old `Sort`-level use case. These are foundational changes with bootstrap and downstream fallout.

### Sandbox, Lake, and export tooling got much sturdier
**Lake sandboxing expanded across platforms and commands** — `lake check`/`lake comparator` now sandbox on macOS as well as Linux, and workspace-loading Lake commands gained a `--sandbox` mode / `LAKE_SANDBOX=1` wrapper to contain untrusted package code earlier in the workflow.

**Export and replay paths became faster and more exact** — `leanexport` now writes NDJSON directly, `LeanExport.parseStream` was rewritten around a verified byte scanner, and large numeric / byte-array replay cases were fixed so `leanchecker --from-export` handles them reliably and faster.

**Lake cache behavior improved** — Cache uploads no longer hang on rejected responses, cache parsing is more linear, uploads/downloads gained bounded parallelism, and uploads can now avoid overwriting existing artifacts.

### Kernel, elaborator, and tactic performance/fixes
**Hot kernel paths were trimmed repeatedly** — `whnf_core`, matcher reduction, cached lookup paths, and specialization caches were all tightened to avoid exponential or quadratic behavior in common proof workloads and long projection chains.

**Tactics became more reliable** — `symm`, `sym => apply`, `ext`, `cases`, `split`, and smart unfolding all picked up fixes for stale cache reuse, local shadowing, metavariable leakage, brittle match-equation handling, and poor fallback hints.

**Pretty-printing and delaboration were corrected** — Output now preserves `optParam`/`autoParam` intent, handles free variables and instance binders more accurately, and improves term readability in a few tricky cases.

### Other misc changes
- `ByteArray` gained replicate/shrink plus 16/32/64-bit little-endian accessors and related runtime support
- `@[export]` borrow annotations are now enforced/configurable
- `collectAxioms` handles unresolved imports and cycles more predictably
- New `ToExpr`/`Hashable` deriving handlers on the newer meta framework
- Deterministic globbed module discovery and bounded parallel transfers in Lake
- Misc CI/stage0 refreshes, tool updates, tests, benchmarks, and maintenance
