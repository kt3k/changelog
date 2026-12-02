---
date: 2026-12-01
repo: leanprover/lean4
size: L
title: "Lean tightens decide and adds log1p, hashset marking"
excerpt: "Security-focused decide changes, a faster EPR refactor, new float log1p APIs, and a hash-set linearity marker landed today."
commits: 8
authors: [TwoFX, hargoniX, nomeata, wkrozowski]
commit_authors: {"c544183": TwoFX, "48fb9df": hargoniX, "8c9d8e8": TwoFX, "afb6708": nomeata, "bbd1761": TwoFX, "e8aa3cf": wkrozowski}
---

### **`native_decide` now requires explicit trust** (c544183)
`decide +native` no longer works by default: Lean now rejects declarations that use native evaluation unless `trustEvalAsAxioms` is enabled. The docs and error messaging were updated to make it clear this path depends on compiled code, `@[implemented_by]`, `@[extern]`, and the resulting axiom showing up in downstream axiom checks.

### **EPR encoding now carries BitVec terms directly** (48fb9df)
`bv_decide`’s EPR support was refactored so quantified facts are encoded over `BitVec` terms instead of reusing the old abstract-sort quantifier shape. This simplifies instantiation and prepares the way for future stratified EPR support, while also updating the corresponding Std-side encoding.

### **`Float.log1p` and `Float32.log1p` added** (8c9d8e8)
Lean’s float API now exposes `log1p` for both `Float` and `Float32`, backed by the platform `log1p`/`log1pf` functions. This gives more accurate results near zero than computing `(1 + x).log` manually.

### **`ShareCommon.StateFactory.mk` is now unsafe** (bbd1761)
`StateFactory.mk` was made `unsafe` after a miscompilation showed that callers must guarantee the provided map/set builders are lawful. The standard factory constructors were updated accordingly, and a regression test locks in the kernel rejection of unsafe misuse.

### **`constructorNameAsVariable` avoids expensive reduction** (afb6708)
The linter now uses reducible-only weak-head normalization when inspecting binder types, preventing failures on expensive definitions. It still recognizes constructor-like names through reducible aliases, but no longer trips over deep unfolding in ordinary binders.

### **`HashSet.markLinear` added** (e8aa3cf)
Std now has `HashSet.markLinear` and `HashSet.Raw.markLinear`, mirroring the existing hash-map API for detecting non-linear reuse under `LEAN_ABORT_ON_NONLINEAR`. The new tests exercise resizing, erasing, and sharing cases to ensure the marker survives normal operations.

### Other misc changes
- Stage0 refreshed (1 commit)
- BVDecide EPR refactor/simplifications (1 commit)
- Tests and docs updated across the affected changes
