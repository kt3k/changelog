---
date: 2026-12-04
repo: leanprover/lean4
size: L
title: "Lean4 gets EPR stratification and grind speedups"
excerpt: "Major `epr` expansion, two `grind` performance wins, Lake S3 temp-credential support, and fixes to `withPtrEq` and inductive flags."
commits: 11
authors: [TwoFX, leodemoura, arthur-adjedj, hargoniX, marcelolynch]
commit_authors: {"1798f21": hargoniX, "3990d41": marcelolynch, "e8ac1ea": leodemoura, "583bade": arthur-adjedj, "7eb813e": TwoFX, "b50f94f": leodemoura, "64fd845": arthur-adjedj, "b779591": leodemoura, "8fe170c": TwoFX, "ddf51e9": TwoFX, "13d3389": TwoFX}
---

### **EPR tactic now supports stratified problems** (1798f21)
`epr` can now handle stratified EPR problems, including certain uninterpreted functions on uninterpreted types, by skolemizing nested existentials and tracking function/sort info more precisely. The PR also adds `eprRepairStratification` and extends counterexample diagnosis to recognize encoded EPR elements, so more problems can be solved and explained correctly.

### **Lake cache uploads now accept temporary credentials** (3990d41)
Lake can now sign cache uploads with temporary AWS-style credentials by reading `LAKE_CACHE_SESSION_TOKEN` and sending `x-amz-security-token` on upload requests. This unblocks cache uploads against services like STS-backed S3 or Cloudflare R2 temporary creds.

### **`grind` skips redundant defeq checks for distinct numerals** (e8ac1ea)
`grind`'s E-matching no longer calls `isDefEq` when a ground pattern and term are already known to be different interpreted values, which cuts a hot path for numeral-heavy goals. That should notably improve proof search on arithmetic-heavy contexts with lots of repeated bound comparisons.

### **`grind` order solver stops storing zero-mediated paths** (b50f94f)
The order solver now avoids caching shortest paths that only go through the numeral `0`, reducing a quadratic hotspot to linear behavior for common bound-constraint workloads. Proof reconstruction and propagation were adjusted accordingly, so goals with many bounded variables should scale much better.

### **`withPtrEq` is now rejected for function types too** (13d3389)
The compiler-side safety check for `withPtrEq` now treats functions like other erased-capture hazards and rejects them, closing a miscompilation hole. The error reporting was also improved to explain the restriction more clearly, including better handling of unnamed constructor fields.

### **Mutual inductives no longer infer `hasEta` incorrectly** (64fd845)
Flag inference for mutual inductive blocks now only enables `hasEta` when the whole mutual block qualifies, instead of inferring it per type and accidentally allowing unsupported cases. This fixes a soundness-related elaboration bug for structure-like types inside mutual blocks.

### Other misc changes
- `grind` order solver switched distance tables from assoc lists to hash maps (b779591)
- `epr` refactors and supporting API changes across BVDecide internals
- Deprecated `refine'`, `have'`, `let'`, and `refine_lift'` (ddf51e9)
- Restored `lean.projNonPropFromProp` named error (583bade)
- Docstring fixes and small build/CI/test updates, including TSAN/libuv changes (7eb813e, 8fe170c, 64fd845-related tests)
