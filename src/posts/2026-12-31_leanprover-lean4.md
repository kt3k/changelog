---
date: 2026-12-31
repo: leanprover/lean4
size: L
title: "Lean gets faster, safer kernel equality"
excerpt: "Major performance work across the kernel, meta, and compiler, plus one compiler bug fix and a few verification-oriented refactors."
commits: 16
authors: [leodemoura, hargoniX, sgraf812, Kha]
commit_authors: {"4e8a19f": leodemoura, "e7e4ce0": hargoniX, "e0554ce": leodemoura, "6904a0a": hargoniX, "0afa625": leodemoura, "e6d8b72": leodemoura, "9970bee": leodemoura, "ce25794": leodemoura, "ca006ff": sgraf812, "96e8ee8": Kha, "0503809": leodemoura, "08b087b": leodemoura, "ff60240": leodemoura, "e112f9c": leodemoura, "f5d8348": leodemoura}
---

### **Kernel expression equality gets much faster** (4e8a19f)
Structural equality now delays pair-cache setup until comparisons are nontrivial, compares cached 64-bit data directly, and trims work on small/shared DAGs. This should cut the cost of frequent equality checks in the kernel and reduce overhead without changing semantics.

### **Kernel skips proof arguments when it can** (e0554ce)
The type checker now caches a per-constant proof-argument mask and skips comparing arguments whose domains are visibly propositions. This fixes a costly source of proof irrelevance work and produced a large speedup on Mathlib builds.

### **Expression replacement and abstraction avoid refcount churn** (0afa625)
Core term-rewriting paths were reworked to use plain pointers and owned subterms instead of eagerly updating reference counts on unchanged children. This speeds up abstraction, instantiation, shifting, and replacement, which are hot paths throughout elaboration and kernel work.

### **Kernel equality and traversal got another round of tuning** (e112f9c)
Expression traversal is specialized more aggressively, and equality checks stop descending once application prefixes are already pointer-equal. These are incremental but meaningful follow-ups that shave more overhead off common kernel operations.

### **`FunInfo` is reused across universe instantiations** (0503809)
`getFunInfo` now shares generic function metadata across universe instantiations when only proposition-ness can vary, instead of recomputing everything per instance. That broadens cache hits for common abbreviations and trims Mathlib build costs.

### **`inferAppType` and unfolding instantiate fewer universe levels** (f5d8348)
Meta type inference now skips irrelevant binder domains when it only needs the remaining function body, and unfolding does the same for lambda bodies. This reduces work in two very common meta-level operations.

### **`letToHave` becomes linear in nested binders** (ca006ff)
The `Meta.letToHave` transformation was substantially rewritten to avoid quadratic behavior on deeply nested binders. The new traversal tracks clean binders and cached free-variable forms, which should make large definitions much cheaper to process.

### **Compiler RC coalescing borrows through projection chains and discriminants** (08b087b)
The native code optimizer now keeps roots alive through longer projection chains and more case-split patterns before releasing references. This unlocks more borrow/reuse opportunities and reduces generated-code overhead in compiled Lean programs.

### **Impure constructor classification avoids a native-code crash** (ff60240)
The compiler now handles impure trivial structures more carefully when deciding constructor layouts. This fixes a bug that could misclassify erased fields and lead to segmentation faults in generated native code.

### **Structural equality/`shareCommon` string handling was fixed** (e6d8b72)
Strings are now compared and hashed without considering buffer capacity, so equal strings can be shared even if their internal storage differs. That also prevents pathological cases where enclosing terms fail to share and equality becomes much slower.

### **UTF-8 string helpers process ASCII in 8-byte chunks** (9970bee)
Runtime UTF-8 counting and validation now check eight bytes at a time on ASCII input, with a fallback to the old bytewise path otherwise. This is a small but broad runtime win for string-heavy code.

### **More `FunInfo` caching for reducible definitions** (ce25794)
The `FunInfo` cache now covers more reducible heads such as common typeclass-related abbreviations. This is another incremental reduction in meta overhead for real-world codebases.

### **`shareCommon` now ignores string capacity** (e6d8b72)
Equal strings are shared based on content rather than buffer capacity, fixing a correctness/performance bug in term sharing. This removes a source of unnecessary DAG duplication.

### **LCNF verification refactor replaces opaque/partial defs** (e7e4ce0)
`LCNF.Basic` was rewritten to use explicit model/total definitions instead of opaque and partial ones. This is mostly a verification-oriented internal cleanup, not a user-facing language change.

### **Alpha-equivalence now checks `typeName` in more cases** (6904a0a)
A small correctness fix in LCNF alpha-equivalence tightens a case check around `typeName`. This is a targeted internal bug fix.

### **Stage0 and test-only updates** (182abea, 96e8ee8)
Stage0 artifacts were refreshed, and one benchmark’s thread-stack limit was doubled to avoid Windows overflow.
- Stage0 refresh
- CI/test configuration tweaks
- Benchmark stack-limit adjustment
- New/updated regression tests around the performance and bug-fix changes
