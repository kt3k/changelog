---
date: 2026-11-30
repo: leanprover/lean4
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "Lean 4 ships a big month of kernel, HTTP, and tactic work"
excerpt: "Major gains in HTTP/RFC compliance, kernel safety, VC generation, and proof automation, plus new formatter, EPR, and runtime APIs."
commits: 401
---

### **Proof automation gets stronger and faster**
`grind`, `lia`, `sym`, `vcgen`, `cbv`, and `bv_decide` saw a steady stream of upgrades across the month. Highlights include better mixed `Nat`/`Int` cast reasoning, stronger disjunction and backtracking handling, cheaper kernel checking for arithmetic certificates, smarter match-equation generation, and broader support for join points, `have`/`let` sharing, and literal-driven control flow. `bv_decide` also picked up incremental solving, boolean-layer caching, substitution support, and a new `epr` tactic built on bitvector encoding.

### **Kernel and checker safety tightened**
Lean hardened several soundness-sensitive paths: universe matching and unification became more robust, inductive/constructor replay and registration were validated more strictly, match-condition proof generation was fixed, and weak-head/defeq behavior was refined around theorem opacity, unit-like eta, and recursive `Prop` eliminations. The checker and replay paths were also made safer against malformed `.olean`s and forged metadata, while several heartbeat, hashing, and large-value edge cases were corrected.

### **HTTP, process, and runtime APIs were substantially improved**
`Std.Http` had the biggest library-side overhaul of the month, with RFC 9110/9112 compliance fixes, better incremental parsing/framing, improved timeouts, pipelining throughput gains, and more robust server/client behavior. Process handling was reworked around concurrent I/O and libuv-based spawning, `deepCopy` landed for runtime object graphs, stack-size handling became more correct, and scalar-array and file-loading failure paths were hardened.

### **Compilation and build performance improved across the stack**
A lot of effort went into reducing elaboration and import overhead: simp/instance data is now merged lazily, parser declarations are loaded lazily, typeclass caches are more reusable, match and equation theorem generation is faster, and well-founded recursion avoids several quadratic paths. Lake also got safer and faster cache/build plumbing, including cache-service configuration, atomic downloads/writes, background cache upload in CI, and better build-trace storage.

### **New formatting infrastructure landed**
Lean gained a new formatter subsystem in `Lean.Fmt`/`Lean.FmtM`, core syntax formatters for many built-in forms, and a linter to catch missing formatter coverage. Doc comments and module docs now format more faithfully, laying groundwork for source-preserving tooling and richer IDE support.

### **Other misc changes**
- `#html` display command added.
- `Nat.repeat` was renamed and reworked as `Nat.iterate`, with compatibility shims.
- `Std.Time` became more round-trippable and later gained leap-second / zone-ID improvements.
- `Std.WP`/predicate-transformer APIs were refactored for more general weakest-precondition reasoning.
- Numerous CI, deprecation-lint, and regression-test updates across Lean, Lake, `Std.Http`, `vcgen`, `grind`, and the runtime.
