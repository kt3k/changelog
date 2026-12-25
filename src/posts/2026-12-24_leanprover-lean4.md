---
date: 2026-12-24
repo: leanprover/lean4
size: L
title: "Lean lands a wave of performance wins"
excerpt: "Major kernel, elaborator, interpreter, and runtime speedups landed, plus a few targeted fixes and CI cleanup."
commits: 16
authors: [leodemoura, nomeata, sgraf812]
commit_authors: {"99551ae": leodemoura, "df2c2ab": leodemoura, "f1ba376": leodemoura, "0bd8207": leodemoura, "d7aa2fc": nomeata, "37a728f": leodemoura, "75f899b": leodemoura, "58976e0": leodemoura, "a51ccb8": sgraf812, "f2cbc04": leodemoura, "11bf882": leodemoura, "fd29e1f": leodemoura, "0198e97": leodemoura, "287babd": leodemoura, "ef7f644": leodemoura, "6bad875": leodemoura}
---

### **Array operations and compiler RC handling got much faster** (58976e0)
Lean now has new compiler primitives for exclusive array access, letting the optimizer coalesce read/modify/write patterns without extra reference-count churn. This speeds up array copies, updates, indexing, and some string traversal in compiled code.

### **Structure elaboration is cheaper and scales better** (f2cbc04)
This refactor cuts the cost of elaborating structures by reusing work in `noConfusion`, discrimination trees, and related meta code. It should especially help files with many small structures and large instance/simp indexes.

### **Kernel reduction now avoids redundant recursor checks** (d7aa2fc)
The kernel skips repeated work when reducing recursors for inductive types with multiple constructors. That helps proof-heavy workflows, including reflection-style proofs such as those produced by `grind`.

### **`simp` got faster on nested projections and repeated subterms** (6bad875)
`Simp` now avoids repeated unfolding and lookup work for structure projections, reuses cached WHNF results, and skips empty discrimination trees. This should noticeably improve simplification on terms with nested projections or many shared hypotheses.

### **Interpreter and runtime calls were streamlined** (df2c2ab, f1ba376, 37a728f)
Several hot paths in interpreted and compiled execution were tightened: tail-call checks now avoid unnecessary name comparisons, interpreter frames borrow function names instead of refcounting them, and unary closure calls were split so the common case avoids a heavy generic path. Together these target frequent elaboration/runtime overheads.

### **Kernel/typechecker and import lookup hot spots were optimized** (0bd8207, ef7f644, 0198e97, fd29e1f)
Lean reduced reference-count traffic in level traversal and environment lookups, improved sharing for well-founded recursion reduction, and cut sorting work when checking imports for duplicate declarations. These are broad infrastructure wins that should pay off across large projects.

### **Natural-number comparisons and empty unions got cheaper** (75f899b, 11bf882, 99551ae)
The compiler and runtime now simplify some successor comparisons and avoid scanning empty hash tables during unions. Definitional equality also skips a trivial eta-expansion case that was doing redundant work.

### **`grind` no longer burns budget on nested folds** (287babd)
The `grind` annotations for `foldl_append` and `foldr_append` were narrowed so nested folds don’t trigger runaway instance search. A new regression test covers the case across lists, arrays, and vectors.

### **Other misc changes**
- Duplicate-declaration import checking got a linear prefilter before sorting (0198e97).
- Environment/scoped-extension lookup APIs were inlined and simplified (ef7f644).
- `sym_arith` tests were skipped in one fsanitize CI job to avoid OOM failures (a51ccb8).
- Minor test and lint updates around the above changes.
