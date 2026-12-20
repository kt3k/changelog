---
date: 2026-12-19
repo: leanprover/lean4
size: L
title: "Lean gets faster and safer on several fronts"
excerpt: "Performance wins in runtime, compiler, and typeclass search; plus fixes for export/replay correctness and init/import behavior."
commits: 12
authors: [Kha, nomeata, sgraf812, kmill, Garmelon]
commit_authors: {"1b8f658": nomeata, "7f1c7d3": Kha, "aaba49b": Kha, "aa40b01": Kha, "7ba80d1": Kha, "5c1340c": Kha, "b04b690": sgraf812, "936b392": kmill}
---

### **leanexport now fails cleanly on missing constants** (1b8f658)
`leanexport` now exits nonzero with an ordinary error when a requested constant is absent, unless `--ignore-missing` is set. That avoids the previous panic-and-incomplete-export failure mode and makes export errors visible to callers.

### **Runtime marking skips unnecessary work** (7f1c7d3)
`lean_mark_mt` now marks objects as thread-shared when they are pushed onto the traversal stack, instead of when they are popped. This cuts work on scalars, already-shared nodes, and repeated DAG children, with reported instruction reductions in startup-heavy benchmarks.

### **Kernel theorem sharing pass removed from redundant path** (aaba49b)
The kernel no longer runs `sharecommon` again for theorem checking, since theorem values and types are already maximally shared before they reach it. Auxiliary theorems now do their own sharing earlier, which trims Mathlib build time a bit.

### **Typeclass cache now shares output-parameter queries across contexts** (aa40b01)
Instance synthesis now treats output parameters as wildcards in cache keys, so repeated queries like `Out Nat ?β` can be reused across local contexts that only differ in irrelevant instances. This improves cache hit rates and trims both instructions and wall-clock time during large builds.

### **Imported extension state is now lazy** (7ba80d1)
Simple persistent and scoped environment extensions no longer eagerly materialize imported state at every import. Their imported state is computed on first read or modification, reducing import overhead across the build.

### **Initializers are resolved through their defining module** (5c1340c)
Module initializers now run via the module they belong to instead of looking declarations up globally, which avoids consulting merged code-generator name trees during import. The change also enforces that `@[init f]` functions live in the same module as the declaration they initialize.

### **Interpreter caches persist across repeated native calls** (b04b690)
The IR interpreter now keeps constant-resolution and symbol caches alive across repeated calls on the same thread when the environment matches. This targets repeated calls from native code, improving performance for tactics and attributes invoked many times.

### **`ext` stops redoing failed searches and adds tracing** (936b392)
The `ext` tactic now logs its theorem search/application steps and avoids repeatedly retrying the same failing path until depth exhaustion. That fixes a performance regression and makes `ext` behavior easier to diagnose.

### Other misc changes
- Updated stage0 and release scripts.
- CI now reruns bundled checker tests as non-blocking checks.
- Fixed nested inductive replay/export correctness for metadata and binder-info edge cases.
