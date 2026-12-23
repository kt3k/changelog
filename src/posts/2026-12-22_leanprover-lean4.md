---
date: 2026-12-22
repo: leanprover/lean4
size: L
title: "Lean gets faster, safer, and more expressive"
excerpt: "Performance wins across whnf, defeq, and the compiler, plus LSP hardening and several correctness fixes for elaboration and VCGen."
commits: 33
authors: [Kha, leodemoura, sgraf812, TwoFX, hargoniX, mhuisi, Vtec234, nomeata, vincentqb]
commit_authors: {"0d51104": leodemoura, "b65d95d": hargoniX, "74810a8": Vtec234, "c2e4d78": Kha, "adefd69": Kha, "a6be330": mhuisi, "424a123": mhuisi, "aa46efb": nomeata, "d510b68": hargoniX, "94b78ee": Kha, "b980d37": sgraf812, "3e77005": hargoniX, "60052ab": sgraf812, "479b3b8": sgraf812, "bd076b9": Kha, "76e0331": Kha, "e0af3c0": Kha, "b3db8a0": Kha, "95fd592": Kha, "537c835": Kha, "fbe8839": TwoFX, "d0fe0cb": TwoFX, "637674c": TwoFX, "7ca2cdf": TwoFX, "c6b28d5": leodemoura, "a307c86": leodemoura, "ea08f35": leodemoura, "af8161c": vincentqb, "e9fc1e7": leodemoura, "b308c0b": leodemoura, "54367ff": leodemoura}
---

### **Lean server hardening and safer worker handling** (a6be330)
The language server now distinguishes crash modes more precisely, errors out immediately when requests target a crashed worker, and avoids routing stdin/stdout for user tasks through the LSP transport. This closes several failure modes around restarted workers, dropped requests, and blocked RPC lookups.

### **Major LSP feature: fold non-public code** (424a123)
Lean now exposes a separate `$/lean/extraFoldingRanges` request and server capability for folding private/non-public regions without interfering with normal editor folding ranges. This gives clients a cleaner way to hide implementation-only parts of a file.

### **Compiler now supports float literals end-to-end** (3e77005)
Float and float32 literals are now represented directly in LCNF/IR and emitted by the C backend as bit-pattern-based float constants. This avoids the previous indirection through closed terms and unlocks better constant folding and simpler generated code.

### **Equivalence and setoid APIs are being refactored** (637674c)
`Equivalence` is deprecated in favor of `Std.Equiv`, with `Std.Refl`, `Std.Symm`, and `Std.Trans` introduced as reusable relation classes. `Setoid` was updated to use the new naming, which is a broad API shift that will ripple through downstream code.

### **Definitional equality gets a new fast path for inductive apps** (c6b28d5)
`isDefEq` now recognizes applications of the same inductive type and skips expensive proof-irrelevance/head-reduction work in that case. This directly speeds up nested type comparisons such as `List (List α)` vs. `List (List β)`.

### **WHNF caching now handles shallow open terms** (a307c86)
Weak-head normalization can now be cached for certain open expressions, not just closed ones, when the context and term shape make reuse safe. That reduces repeated reduction work during elaboration while keeping the cache conservative around metavariables, local defs, and zeta/level-sensitive cases.

### **`grind` case-split selection is much cheaper** (ea08f35)
Resolved case splits are now indexed modulo congruence so the next split can be chosen without repeatedly scanning all prior splits. This removes a major bottleneck in long single-branch `grind` searches.

### **Kernel `by decide` on bounded Nat quantifiers is now linear-time** (af8161c)
The bounded `∀`/`∃` decision procedures for `Nat` and `Fin` were reworked to use tail-recursive loops in both compiled code and kernel reduction. The result is faster `by decide` on large bounded quantifiers and much lower recursion depth requirements.

### **Other notable bug fixes and perf improvements**
- `whnfCore` now dispatches constant-headed applications directly into ι-reduction, shaving elaboration overhead (0d51104).
- `do←` now accepts monad-specific wrappers like `IO α` after reducing wrapper types more aggressively (b980d37).
- Functional induction derivation no longer unfolds termination proofs, fixing a server-hanging regression on well-founded recursion (aa46efb).
- `vcgen` now handles universe-polymorphic proof terms and pure postconditions of the form `fun r => ⌜φ r⌝` correctly (60052ab, 479b3b8).
- `lia` now ignores `mdata` wrappers around relation types instead of dropping relevant hypotheses (e9fc1e7).
- Field notation now works even when a pending instance blocks the term type, by synthesizing the instance earlier (b308c0b).
- The object header and tag handling were tightened for runtime/compile-time speedups, including direct tag loads and fixed-width header fields (b65d95d, 54367ff).
- Several memory-regression reversions were merged after proving too costly in initialization and command-line compilation (c2e4d78, 94b78ee, adefd69).

### Other misc changes
- Dependency/perf follow-ups and runtime cleanup around persistent refs, tasks, and cached imported constants (76e0331, e0af3c0, b3db8a0, 95fd592, bd076b9, 537c835).
- Delaborator binder info annotations and matcher-variable tracking were improved for better editor diagnostics (74810a8).
- A handful of docs/tests/CI tweaks, including a tsan libuv patch and name/style normalization (7ca2cdf, fbe8839, d510b68, d0fe0cb).
