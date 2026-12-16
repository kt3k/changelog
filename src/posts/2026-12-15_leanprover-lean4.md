---
date: 2026-12-15
repo: leanprover/lean4
size: L
title: "Raw terms, VCGen fixes, and async shutdown"
excerpt: "Lean gets raw-term syntax, important async finalization behavior, and several correctness/perf fixes across do, vcgen, and WF."
commits: 10
authors: [sgraf812, nomeata, algebraic-dev, TwoFX]
commit_authors: {"2ea574b": algebraic-dev, "042edcf": nomeata, "da7d8ec": sgraf812, "2ade62e": sgraf812, "44451fc": sgraf812, "40d7a50": TwoFX, "cae7dc5": sgraf812}
---

### **Raw terms bring a fully explicit term format** (042edcf)
Lean now supports `raw⟦ … ⟧` terms, plus `show_raw_term` and `#print raw`, for feeding elaborated expressions directly without syntax expansion, namespace resolution, coercions, or typeclass search. This is a major new surface for generated code and tooling, and it also adds round-tripping and printing support for raw expressions.

### **Program shutdown now preserves deliverable async results** (2ea574b)
The runtime and async libraries were adjusted so operations that can still complete during finalization are not dropped when `main` returns. This changes `IO.Process.exit`, cancellation, and selector behavior in a meaningful way: pending work gets a bounded grace period, canceled errors are tracked explicitly, and ready results are no longer hidden by shutdown-related failures.

### **`vcgen` now rewrites and simplifies its own equations** (cae7dc5)
`vcgen` gained a dedicated simplification path that rewrites later goals and hypotheses using equations it learns, instead of carrying around heavier representations. That makes verification conditions smaller and more direct, which should improve both generated obligations and downstream proof automation.

### **`do` elaboration now rejects every shadowing binder for `mut` variables** (da7d8ec)
Shadowing checks were tightened so any binder that would reuse the name of a mutable variable is rejected consistently across `if`, `match`, `for`, `let`, `have`, forwarders, and recursive lets. This closes a correctness hole where the elaborator could previously write a binder’s value back into the mutable slot.

### **Nested `do` actions now carry control info correctly** (44451fc)
Control-flow information for nested actions inside `if`, `match`, `for`, and `try` is now propagated properly, so `return`, `break`, `continue`, and mutable reassignments take effect where they should. This fixes cases where nested actions were silently ignored or miscompiled.

### **`registerJoinPoint` no longer scales quadratically** (2ade62e)
Join-point registration now fills the `maxFVar` cache for the join-point value, removing repeated scans over the rest of the program. That turns a quadratic hot path into linear behavior for large `do` blocks with many join points, which is a substantial performance win.

### **`WellFounded` gets cleaned up and simplified** (40d7a50)
`Init.WF` was refactored to remove an unnecessary hypothesis from `FixGraph.unique`, deprecate `WellFounded.recursion` in favor of `WellFounded.fix`, and streamline a few induction proofs. This is mostly internal cleanup, but it simplifies the core well-founded recursion API.

### Other misc changes
- Bundled tools updated: `con-leche`, `con-ron` (1 commit)
- CI tweak: skip `rawTermRoundtrip` in fsanitize job (1 commit)
