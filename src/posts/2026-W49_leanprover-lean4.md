---
date: 2026-12-06
repo: leanprover/lean4
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "EPR gets smarter while Lean tightens soundness and speed"
excerpt: "Stronger EPR/grind solving, safer kernel/elaboration checks, and build/LSP/runtime polish landed this week."
commits: 37
---

### **Solver and tactic advances**
Lean’s automation got a meaningful boost: `epr` now handles stratified problems, and the BitVec/EPR encoding was refactored to support this direction more cleanly. `grind` also picked up two hot-path optimizations that should help arithmetic-heavy goals, skipping redundant defeq checks on distinct numerals and avoiding zero-mediated path caching in the order solver.

### **Soundness and elaboration fixes**
Several changes tightened correctness around core elaboration and kernel behavior. `native_decide` now requires explicit trust via `trustEvalAsAxioms`, `withPtrEq` was made stricter for function types, mutual inductives no longer infer `hasEta` too eagerly, and a projection-translation regression was fixed so `lean.projNonPropFromProp` no longer appears unexpectedly. Kernel replay and unit-like eta handling were also hardened earlier in the week.

### **Induction and proof ergonomics**
`induction` now works better with wrapped variables, including one-field wrappers and projection towers, and `partial_fixpoint` generated induction principles now expose stronger hypotheses for recursive proofs. Backward application via `sym => apply` also now surfaces undetermined arguments as explicit goals instead of leaving stuck metavariables behind.

### **Build, compiler, and language-server improvements**
Lake and the compiler saw a set of workflow and parallelism improvements: build trace inputs were optimized, plain-import IR jobs no longer block elaboration, and cache uploads can now use temporary AWS-style credentials. On the LSP side, the protocol docs were expanded and fast completion serialization now escapes JSON correctly, fixing malformed completion payloads.

### **Standard library and APIs**
Std gained `Float.log1p`/`Float32.log1p` for better accuracy near zero and `HashSet.markLinear`/`HashSet.Raw.markLinear` to mirror hash-map linearity tracking. `ShareCommon.StateFactory.mk` was made `unsafe` after a miscompilation-related bug, and `constructorNameAsVariable` was tuned to avoid expensive reductions.

### Other misc changes
Weekly tooling and maintenance updates landed throughout the week, including bundled tool bump automation, stage0 refreshes, test/doc updates, and a temporary pause on bundled `lean4lean`/`nanoda` checker runs while they catch up with kernel changes.
