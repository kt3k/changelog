---
date: 2026-12-31
repo: leanprover/lean4
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Lean4 December: major kernel speedups and broader tooling"
excerpt: "December brought big kernel/elaboration performance wins, safer tactics and runtime fixes, plus new export, LSP, and async capabilities."
commits: 445
---

### **Major kernel, elaborator, and tactic performance work**
Lean spent most of the month shaving hot-path costs across the kernel and elaborator: faster definitional equality, whnf, expression replacement/abstraction, typeclass synthesis, name resolution, and structural sharing. Several quadratic or exponential paths were removed or bounded, with especially visible wins in `intro`/`clear`, `simp`, `grind`, `ext`, and projection-heavy code.

### **Big-number and arithmetic internals were overhauled**
Lean dropped the GMP build dependency by moving big integers to a Lean-written implementation, then further optimized `Nat.Big` with 64-bit digits and improved proofs/runtime support. Around that, exported large numerals, bounded Nat/Fin decision procedures, and number-printing paths were made substantially faster and more robust.

### **Kernel and type theory became stricter and more expressive**
The month included several correctness-facing changes: tighter handling of `have`/`let` shadowing, safer instance and rewrite checks, improved mutual-inductive and nested-inductive handling, more precise quotient and projection replay, and a sounder treatment of big-number verification. Core types also shifted in a few places, including sort-polymorphic `PProd`/`PSigma`, sort-polymorphic `Trans`, and the `PUnit`/`SUnit` split experiment.

### **New proof automation and meta features**
Lean gained `raw⟦…⟧` terms for fully explicit term injection, stronger `epr` support including stratified problems, richer `vcgen` handling, and more expressive `cases`/`induction`/`symm` behavior. Deriving also moved onto the newer meta deriving framework, with new or rewritten `ToExpr`, `Hashable`, `BEq`, and `Ord` machinery.

### **Language server, Lake, and export tooling improved**
The LSP side saw better protocol docs, safer worker/crash handling, faster completion serialization, folding support for non-public code, and cleaner workspace-edit encoding. Lake gained sandboxing on macOS and workspace loads, more flexible cache uploads/downloads, deterministic glob discovery, better import facets, and fewer serialization bottlenecks. Export/checker paths were also sped up and made more reliable, including byte-array-aware replay and faster NDJSON emission.

### **Runtime, compiler, and library capabilities expanded**
Lean added native byte-array literals, broader `ByteArray` wide-accessor APIs, more `Float` functions, direct float-literal support through the compiler pipeline, async child-process APIs, and multiple runtime fast paths for refs, arrays, strings, constructor deletion, and task handling. HTTP/1.1 support also got stricter validation plus trailer preservation.

### Other misc changes
- `shareCommon`, `HashSet`, `ByteArray`, `Option`/iterator naming, and other core APIs saw cleanup and refactors
- Numerous stage0 refreshes, CI/workflow adjustments, and bundled tool updates
- Several regressions were fixed in `simp`, `split`, `match`, `cases`, `grind`, `leanchecker`, and `vcgen`
