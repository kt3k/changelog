---
date: 2026-12-25
repo: leanprover/lean4
size: L
title: "Lean lands a flurry of kernel and runtime speedups"
excerpt: "A mostly performance-focused day: several kernel and typeclass synthesis optimizations, plus a few fixes and file-path/runtime wins."
commits: 13
authors: [leodemoura, Kha, Rob23oba]
commit_authors: {"7886003": leodemoura, "03c6fc2": leodemoura, "233fb61": Kha, "541ff35": leodemoura, "8e6f979": leodemoura, "7b7baac": leodemoura, "0935d9f": leodemoura, "250d6fc": Kha, "e31466f": Rob23oba, "33d75f6": leodemoura, "0311025": leodemoura, "8cf1940": leodemoura, "01489e1": leodemoura}
---

### **Performance: speed up expression replacement and substitution in the kernel** (0935d9f)
Lean’s core expression rewriting paths got a broad optimization pass, including faster loose-bound-variable shifting, substitution, replacement, and beta-reduction-related work. The patch also adds tighter fast paths and new regression coverage, and its benchmark notes report a 1.34% instruction reduction on a representative workload.

### **Performance: share kernel cache entries across binder scopes** (541ff35)
The kernel can now reuse cache entries for structurally identical binder scopes, even when different binders get different fresh IDs. This should cut repeated type inference, reduction, and definitional-equality work in declarations that reuse the same subterms under different lambdas.

### **Performance: batch application checking in the kernel** (7886003)
Application checking now walks argument spines more efficiently and reuses pending substitutions instead of rebuilding the same dependent codomain repeatedly. That matters most for large dependent applications where later argument types depend on earlier ones.

### **Performance: defer server and private module data until needed** (33d75f6)
Lean now avoids loading server/private module artifacts when an import only needs public declarations. This reduces unnecessary work during ordinary imports and should help Lake builds that omit setup artifacts for dependencies.

### **Performance: speed up expression abstraction** (8e6f979)
Abstraction now returns immediately for empty substitutions and skips subterms that cannot possibly match, with a special fast path for a single free variable. This speeds up elaboration and kernel checking in code that repeatedly abstracts variables and metavariables.

### **Performance: speed up short-string equality in the runtime** (233fb61)
Short `String` and `Name` comparisons now use inlined word loads instead of falling back to `memcmp` for strings up to 16 bytes. That trims runtime overhead in common equality checks and name comparisons.

### **Performance: reuse instantiated types in typeclass synthesis** (8cf1940, 7b7baac)
Typeclass synthesis now reuses already-instantiated goal/subgoal types instead of recomputing them multiple times, and it can carry a resolved type through candidate matching when no metavariables remain. Together these changes reduce repeated work in instance search, especially when goals are revisited or have unused arguments.

### **Performance: speed up file path operations** (03c6fc2)
File-path handling got faster path-parent, stem, extension, and extension-setting logic by avoiding some string scans and unnecessary reconstruction. Since Lean repeatedly manipulates `.olean`-related paths while loading modules, this is a practical win for build-time overhead.

### **Fix: avoid mutating state while formatting type-mismatch messages** (e31466f)
`mkHasTypeButIsExpectedMsg` now checks sort definitional equality without keeping level metavariable assignments from the comparison. That fixes confusing error messages and keeps the diagnostic path side-effect free.

### Other misc changes
- Chore: reset benchmark page-cache state before runs (250d6fc)
- Performance tweaks to string-slice character reads (01489e1)
- Performance tweaks to application reduction and loose-bound-variable handling edge cases (0311025, 8e6f979-related support work)
- Misc test additions and benchmark fixtures across kernel, abstraction, synthesis, file-path, and error-message cases
