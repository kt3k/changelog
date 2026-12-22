---
date: 2026-12-21
repo: leanprover/lean4
size: L
title: "ByteArray widenings and several perf wins"
excerpt: "Wide ByteArray accessors, Float conversion models, HTTP trailer/outbox changes, and a string of elaborator/kernel/runtime optimizations."
commits: 23
authors: [leodemoura, kim-em, TwoFX, mhuisi, algebraic-dev, SkanderBog, sgraf812, eric-wieser]
commit_authors: {"1675831": leodemoura, "2814058": leodemoura, "c006fbb": mhuisi, "8e08b95": kim-em, "f74d691": leodemoura, "821277a": leodemoura, "c3d85ae": leodemoura, "90631ed": leodemoura, "e5bde11": TwoFX, "f974b70": kim-em, "118dd42": TwoFX, "bc2caa1": TwoFX, "4769a77": kim-em, "95b1184": kim-em, "d5c1e72": leodemoura, "3228c22": algebraic-dev, "952a7c9": SkanderBog, "b4405e1": sgraf812, "d878cc3": TwoFX, "e298474": eric-wieser, "ebfd612": leodemoura, "94bc1d5": leodemoura, "d738f35": leodemoura}
---

### **ByteArray gets big-endian and Nat-indexed wide accessors** (8e08b95)
`ByteArray` now has a full wide-accessor layer for 16/32/64-bit reads and writes, including little- and big-endian variants plus Nat-indexed APIs with bounds proofs and panic-on-oob `!` forms. The old fixed-width little-endian helpers were removed from `Extra` and replaced by a shared logical model, which makes the API more uniform and extensible.

### **Float32/Float conversions now have a logical model** (95b1184)
`Float32.toFloat` and `Float.toFloat32` are now defined via the float model instead of staying opaque, while still compiling to the same C casts. This gives proof-friendly semantics for conversions, including correct handling of NaNs, infinities, signed zero, and round-to-nearest-even behavior.

### **HTTP/1.1 trailers are preserved, and outbox writes can be bounded** (3228c22)
The HTTP/1.1 machine now records trailer fields as they are parsed, exposes a `takeTrailers` API, and drops forbidden trailer names according to RFC rules. `Outbox` also gains an optional `maxWriteBytes` limit so long writes can be split, making write timeouts apply per chunk rather than across an entire large write.

### **`grind` gains additive module normalization APIs** (4769a77)
`Sym.Arith` now exposes module normalization and equality proving for additive reasoning over `NatModule` and `IntModule` terms. This adds a new capability for tactics and metaprograms that want to normalize sums of scalar multiples without relying on multiplicative structure.

### **Elaboration and kernel equality get faster** (f74d691, 821277a, 90631ed, c3d85ae, d5c1e72, 2814058, 94bc1d5, d738f35, ebfd612, 1675831)
A cluster of performance changes trims costs in expression rebuilding, structural equality, weak-head normalization, definitional equality, and small-object allocation. The common theme is avoiding repeated work and unnecessary allocations/caching overhead, with several commits reporting measurable instruction reductions on Mathlib builds.

### **HTTP and libuv shutdown behavior is hardened** (e5bde11)
Lean now stops libuv signal handles before shutdown to avoid the thread-sanitizer race triggered when exit-time cleanup closes the pipes used by signal handlers. This is primarily a correctness-and-sanitizer fix for process exit paths, especially around child-process handling.

### **Axioms collection now treats `privateInPublic` more accurately** (f974b70)
Imported private theorems exported under `privateInPublic` are now recorded with their original theorem kind instead of being mistaken for plain axioms. That fixes `collectAxioms`/`#print axioms` reporting for modules that rely on this export path.

### **Miscellaneous language and proof cleanup** (b4405e1, bc2caa1, d878cc3, e298474, 118dd42, c006fbb, 952a7c9)
A few user-visible proof/message tweaks landed, including deprecating `forall_congr` in favor of `pi_congr`, improving tactic wording, and making some tests more robust. There are also small compatibility and test additions around `FLT_EVAL_METHOD`, `Fin.induction`, `grind show_patterns`, completion benchmarking, and HTTP test stability.
