---
date: 2026-12-29
repo: leanprover/lean4
size: L
title: "Computed goto, kernel speedups, compiler fixes"
excerpt: "Added experimental computed-goto codegen, landed several kernel/elaboration performance wins, and fixed borrow/deriving regressions."
commits: 24
authors: [leodemoura, hargoniX, sgraf812, ejgallego, nomeata, Kha, basvandijk]
commit_authors: {"60f0fd0": hargoniX, "0aaffe1": hargoniX, "d4775f5": hargoniX, "ce73379": hargoniX, "21c4205": hargoniX, "031aad6": hargoniX, "d7a690c": basvandijk, "6fce77e": sgraf812, "2f020cb": sgraf812, "59ff962": leodemoura, "860662e": leodemoura, "fc0ac88": leodemoura, "f8b77e9": leodemoura, "d335697": leodemoura, "dc3d573": leodemoura, "989712f": leodemoura, "af6fc32": leodemoura}
---

### **Experimental `@[computed_goto]` for C codegen** (2f020cb)
Adds a new attribute that makes the C backend compile inductive `match`es in tagged functions to a computed-goto jump table on GCC/Clang. This is aimed at interpreter-style loops where it can cut branch overhead and duplicate dispatch code; other compilers still get ordinary `switch` code.

### **Kernel type checking gets a faster projection path** (fc0ac88)
Projection type inference now walks the constructor telescope syntactically instead of repeatedly reducing and re-instantiating it. This should significantly reduce kernel work for structures with many fields, and the change also tightens the invariants around constructor parameters, fields, and universe instantiation.

### **Kernel caches and equality checks get multiple performance wins** (59ff962, 860662e, dc3d573, f8b77e9, d335697, af6fc32, 989712f)
These commits collectively trim a lot of overhead in the kernel and elaborator: budgeted equality caching, cheaper `whnf_core` behavior on stuck applications, faster `isDefEqQuick`, skipping empty universe instantiation caches, a specialized level-substitution worker, better free/meta-variable collection, and a more efficient replacement cache. Together they target common hot paths that had been doing redundant work on large or shared expressions.

### **Borrow inference now handles more scalar/boxing cases correctly** (ce73379, 60f0fd0, 0aaffe1, d4775f5, 031aad6, 21c4205)
Borrow and ownership inference was refined to treat scalar `fap`s and `reuse`/`ctor` cases more accurately, avoid resetting variables already captured by reuse, and fix a memory-leak corner case in join-point borrow inference. There’s also a small relaxation for `@[export]` borrow annotations and a more accurate `Ownedness.join`, which should reduce false positives and improve generated code behavior.

### **Deriving and VCGen fixes land** (d7a690c, 6fce77e)
`deriving` handlers now use fully-qualified constructor identifiers, fixing collisions when another same-named type is in scope. VCGen also now shares certain join points after `if`/`match` partial applications, so equivalent verification conditions are generated once instead of per branch.

### **Other misc changes**
- Updated bundled tools and Lean Beam.
- CI toolchain/workflow tweaks, including BOLT/ThinLTO handling for downstream PRs.
- Added tests for computed goto, borrow inference, collection deduplication, and kernel projection/type-cache behavior.
- Skipped some UBSan-specific LLVM IR checks in `exhaustive_switch`.
- Stage0 and benchmark-suite updates.
