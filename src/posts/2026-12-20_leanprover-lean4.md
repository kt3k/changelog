---
date: 2026-12-20
repo: leanprover/lean4
size: L
title: "Lean gets faster, safer kernel and tactic fixes"
excerpt: "A performance-heavy day with new dsimp safeguards, kernel local-context changes, and several structural-recursion and elimination fixes."
commits: 26
authors: [nomeata, leodemoura, arthur-adjedj, sgraf812, thorimur, datokrat, plp127, Rob23oba, kim-em, Kha, user470750, jessealama, hexacardic, LLaurance]
commit_authors: {"ee5a7e3": leodemoura, "d308e21": arthur-adjedj, "1b9e652": arthur-adjedj, "1c65eb2": arthur-adjedj, "2ed0385": nomeata, "b93d71d": nomeata, "277220a": nomeata, "fbe3cc6": nomeata, "684240c": leodemoura, "a714748": nomeata, "d8afe3b": nomeata, "7c5ce1f": nomeata, "4f0db26": nomeata, "c63a6fd": thorimur, "1dc124c": datokrat, "023439d": leodemoura}
---

**`dsimp` can now refuse rewrites that leave mistyped instances** (1dc124c)
This adds a new guarded rewrite path behind `backward.dsimp.preventMistypedInstances`, so `simp`/`dsimp` can avoid lemmas that would leave dependent instance arguments in a bad state. It’s a notable new safeguard for theorem proving, and the PR also adds linter support and a large test suite.

**`have` values are hidden from their bodies in the kernel** (fbe3cc6)
The kernel now treats `have`-style nondependent lets like beta-redexes: the body is checked with the binder available, but without access to the value. That closes a soundness/meaningfulness gap for `nondep`, and requires matching changes in the C++ kernel and elaborator helpers.

**`whnfCore` and definitional equality get another performance boost** (ee5a7e3, 684240c, 023439d)
Lean adds a cache for negative ι-reduction results in `whnfCore`, skipping repeated recursor-lookups when the head alone rules out reduction. A separate round also reduces redundant traversals in `whnfCore`/`isDefEq`, and `Expr.hasAnyFVar`/`hasAnyMVar` now avoid exponential blowups on shared expressions.

**Inductive-elimination rules are tightened and several tactics learned the new boundary** (d308e21, 2ed0385, d8afe3b, 7c5ce1f, a714748, 4f0db26, b93d71d, 277220a, 1b9e652, 1c65eb2)
Multiple fixes landed around large elimination, nested inductives, and `below`/`brecOn`: Lean now blocks unsupported nesting, handles inductives that only eliminate into `Prop`, and correctly generates auxiliary constructions in more cases. Related fixes update `simp`, `contradiction`, `injection`, `grind`, reserved names, and projection elaboration so they don’t assume `noConfusion`/`ctorIdx` where those don’t exist.

**LSP workspace edits now serialize optional document versions correctly** (c63a6fd)
This is a user-visible LSP interoperability fix: `VersionedTextDocumentIdentifier` now encodes `version : null` instead of omitting the field when no version is known. It’s a breaking JSON shape change, but it fixes workspace edits for unopened files.

### Other misc changes
- Added `Ord` for `Dyadic` and corrected its docstring.
- Generalized a `List.take` lemma and rewrote some `Fin` theorems to use `NeZero`.
- Added a linter for blanket `simp` arguments and a regression test for `ByteArray.copySlice` with bignum `Nat`s.
- Cleanup/refactors in dyadic/list internals and a few small test updates.
