---
date: 2026-11-29
repo: leanprover/lean4
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "Lean4 tightens kernel safety and expands tooling"
excerpt: "Big formatter rollout, stronger kernel/replay checks, and major HTTP/epr/time upgrades landed this week."
commits: 62
---

### Formatter subsystem lands across Lean
**New core formatter infrastructure** was added in `Lean.Fmt`/`Lean.FmtM`, alongside broader syntax coverage for built-ins like arrays, bitvectors, `conv`, `by_cases`, ranges, and lists. A missing-formatter linter was also introduced to keep coverage complete as syntax evolves.

**Comment and module-doc formatting improved** so doc comments and module docs now use real layout handling, fixing width/height perturbations and several ordering/long-comment edge cases.

### Kernel safety and soundness checks got stricter
**Replay and inductive handling were hardened** in several places: malformed inductive metadata is now rejected safely, inductive registration order was fixed to close a kernel hole, and theorem values are now treated as opaque by the kernel to match elaborator behavior.

**Metavariable and definitional-equality fixes** tightened proof checking, including preserving instance-typed status when pruning metavariables and eta-expanding certain partial recursor applications for structures and K-like types.

**Smart unfolding was both corrected and sped up**: nested matches and extra arguments are handled more safely, and an exponential traversal blowup on shared subterms was removed.

### HTTP, time, and async infrastructure saw major upgrades
**HTTP server and client internals were refactored** around a new driver split, reducing per-request overhead and improving constant-space iteration behavior for synchronous loops and bounded memory under suspension.

**HTTP/1.1 parsing and client support expanded** with incremental parsing, total machine behavior, and new client-side machine/body/URI helpers.

**`Std.Time` became more correct around leap seconds and zones**, including better timezone lookup and formatting, zone ID extraction, and preserving `23:59:60` through formatting paths.

### Automation and proof search improved
**`epr` got a broad upgrade**: it now ignores irrelevant ground elements, encodes quantifier guards more directly, and gained skolemization plus stronger NNF support. Together these changes shrink search space and improve quantified reasoning.

**`LRAT` and `grind`-adjacent checking also improved**, including a faster RAT-step path in the LRAT checker and smaller proof-search overhead in related verification loops.

### Core API and toolchain changes
**`Nat.repeat` was renamed and reshaped into `Nat.iterate`**, with compatibility shims and a semantics-level adjustment to match mathlib expectations. `leanchecker` was simplified to export-based checking only, narrowing it to the main verification flow.

**Kernel/load-time robustness improved** with truncated `.olean` files now failing fast, plus cleanup on read failure to avoid leaking mapped buffers on Windows.

### Other misc changes
- `UIntX`/`SIntX` decidable quantifier instances were demoted from global instances to opt-in defs.
- `ShareCommon` internals were reorganized under `Legacy`/`Internal`.
- `IO.Process.getCurrentDir` now errors properly on failure; `ST.Ref` edge cases were tightened.
- Iterator helper APIs were made more private, discrimination-tree key formatting was cleaned up, and several CI/test/deprecation-linter updates landed.
- `admissible_flatOrder` was simplified for easier `partial_fixpoint` use in downstream code.
