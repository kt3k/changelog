---
date: 2026-12-28
repo: leanprover/lean4
size: L
title: "Lean gets faster VCGen, WHNF and C emission"
excerpt: "Performance work, VCGen fixes, and a C backend UB change headline a busy Lean4 day."
commits: 18
authors: [leodemoura, sgraf812, hargoniX, Vtec234, Garmelon]
commit_authors: {"c9214f5": leodemoura, "63f2f89": sgraf812, "d03890e": sgraf812, "d0a7de4": sgraf812}
---

### **C backend now emits unreachable defaults for exhaustive switches** (d0a7de4)
Lean’s C emitter changed how exhaustive `match`es compile: when there is no default alternative, it now emits an unreachable `default` after the last reachable case. This lets the C compiler drop jump-table bound checks, but also makes out-of-range enum values from FFI undefined behavior.

### **VCGen now handles nested entailments and triples** (d03890e)
`vcgen` was fixed to keep descending when the right-hand side is itself an entailment or Hoare triple, instead of stopping and emitting the whole goal as a verification condition. This unblocks goals produced by `@[vcgen_rintro]` rules that run programs inside hypotheses.

### **VCGen split logic now supports repeated matchers with different parameters** (63f2f89)
The matcher-splitting code now abstracts matcher parameters and universe levels more carefully, so a single `vcgen` run can split the same matcher at different instantiations. This fixes failures like `Failed to apply split rule` when a polymorphic match appears multiple times with different types or levels.

### **Kernel skips identity universe substitutions** (c9214f5)
The kernel now short-circuits `instantiate_lparams` when a constant is instantiated with the same universe parameters it already has. That avoids traversing the type/value of many constants during Mathlib builds and yields a measurable instruction reduction.

### Other misc changes
- WHNF fast paths for imported inductives/constructors and applications of local variables
- `InfoTree.substitute` and `InfoTree.visitM'` allocation reductions
- Faster `simp` rewrites and persistent-array operations
- Faster persistent-environment-extension registration and import-header parsing
- Lake/setup, stage0, bundled tools, and README updates
- Added regression tests for the above fixes and perf changes
