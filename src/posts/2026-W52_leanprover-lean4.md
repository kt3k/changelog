---
date: 2026-12-27
repo: leanprover/lean4
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Lean4 focused on major speedups plus LSP and API refinements"
excerpt: "A week of broad performance work landed across elaboration, kernel, runtime, and interpreter paths, alongside LSP folding and API shifts."
commits: 135
---

### Performance took center stage across the compiler and elaborator
The biggest story this week was a broad performance sweep that touched the kernel, elaborator, runtime, and interpreter. Lean sped up expression substitution/replacement, abstraction, application handling, weak-head normalization, definitional equality, structure elaboration, and `simp`, while also trimming allocation and reference-count churn in hot paths. Several of these changes target common bottlenecks in large Mathlib-style workloads, with measurable instruction-count reductions reported in benchmark notes.

### Runtime and interpreter hot paths were tightened
The runtime and interpreter saw a second wave of optimizations: faster primitive dispatch, better stack-slot reuse, cheaper constructor allocation/deletion, improved object marking, shorter string/name comparisons, and faster array operations. The compiler also gained more direct handling for floats, single-constructor case generation, and ThinLTO in release builds, all aimed at lowering overhead in compiled code.

### Proof search and kernel reduction got faster and more robust
`grind` received multiple improvements, including cheaper case-split selection, better parent tracking, limits on extensionality blowups, and narrower fold annotations to avoid runaway search. The kernel also picked up faster bounded quantifier decision procedures, better caching across binder scopes, cheaper application checking, and reductions that avoid redundant recursor work. Several related fixes addressed `simp`, `lia`, `vcgen`, and well-founded/mutual recursion edge cases.

### LSP and elaboration behavior were hardened
The language server got more resilient worker/crash handling and a new folding capability for non-public code via a separate request. On the elaboration side, Lean improved name resolution in large local contexts, `intro` and `clear` became much cheaper on large telescopes, and instance synthesis gained faster paths for common projections and repeated goals.

### APIs and semantics were cleaned up
This week also brought some notable API-level changes: `ByteArray` now has wide 16/32/64-bit little- and big-endian accessors plus Nat-indexed variants, float conversions gained a logical proof model, and `Equivalence` is being replaced by `Std.Equiv` with new relation classes. `PreservesSup` was generalized to maps between different complete lattices, and `collectAxioms` now reports `privateInPublic` exports more accurately.

### Other misc changes
Miscellaneous fixes and cleanup included HTTP trailer preservation and bounded outbox writes, shutdown/sanitizer hardening for libuv, improved error-message behavior, derivation-name hygiene, import/scoped-extension lookup optimizations, JSON parsing and file-path speedups, and assorted test/CI updates.
