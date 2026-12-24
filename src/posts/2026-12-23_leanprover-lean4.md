---
date: 2026-12-23
repo: leanprover/lean4
size: L
title: "Lean gets faster across tactics, elaboration, and builds"
excerpt: "Major performance work plus a few correctness fixes: faster intro/clear/name lookup, improved grind, safer vcgen/whnf, and ThinLTO releases."
commits: 16
authors: [leodemoura, Kha, hargoniX, sgraf812]
commit_authors: {"a706474": leodemoura, "718cd3b": leodemoura, "adc532a": leodemoura, "98d42f3": hargoniX, "3289fdc": sgraf812, "adb06e3": hargoniX, "d9a2bd3": Kha, "124876f": sgraf812, "eaca62a": leodemoura, "7c682b9": leodemoura, "4169fcc": leodemoura, "930f6a2": leodemoura, "98aea70": leodemoura, "5fe7e8e": leodemoura}
---

### **Faster `intro` on large telescopes** (a706474)
`intro x₁ … xₙ` now batches simple arguments instead of re-traversing the goal after every binder. On large generated goals this cuts quadratic behavior down dramatically and brings `intro` in line with `intros` for performance.

### **Name resolution in big local contexts is now indexed** (718cd3b)
Term elaboration now keeps a persistent local-name index, so resolving names like `Nat` in huge telescopes no longer scans the whole context each time. This removes a major quadratic hot path and speeds up elaboration substantially in binder-heavy code.

### **`clear` can remove many hypotheses in one pass** (adc532a)
`clear h₁ … hₙ` now uses a new `clearMany` implementation that checks dependencies once for the whole batch. That avoids repeatedly rescanning the remaining context and makes clearing large sets of hypotheses much cheaper.

### **`grind` now limits extensionality explosion** (98aea70)
A new `extInstances` option caps how many extensionality-theorem instances `grind` may generate per search branch. This gives users a throttle for cases where function extensionality or similar instances blow up proof search.

### **`grind` membership checks are cheaper on repeated parents** (5fe7e8e)
`grind` now uses a pointer set for parent membership, so registering repeated applications of the same symbol no longer scales with how many were seen already. This is a direct speedup on goals with lots of repeated function applications.

### **`vcgen` handles nested tuple matches correctly** (124876f)
Verification-condition generation now reduces nested matches over tuple variables using matcher reduction that accounts for structure projections. This fixes a failing class of postconditions and loop invariants that previously hit kernel-projection simplification errors.

### **`whnf` no longer unfolds stuck matchers when smart unfolding is off** (eaca62a)
A simplification bug that caused exponential blowups on `rfl`-style goals with nested stuck matches is fixed. `#reduce` also now preserves stuck matches more faithfully when `smartUnfolding` is disabled.

### **Definitional equality avoids redundant `whnfCore` work** (7c682b9)
`isDefEq` now skips repeated `whnfCore` calls that were often returning unchanged expressions anyway. That trims unnecessary normalization work during elaboration, especially around constant-headed applications.

### **`simp` handles captured `let` bindings in stuck matches** (4169fcc)
A panic in `simp` on stuck matches whose matcher type contains captured local definitions is fixed. The rewrite logic now telescopes through the matcher more carefully so wildcard indexing still works.

### **Well-founded mutual recursion packs bodies at declared types** (930f6a2)
Mutual recursion packing now uses the declared result types when building the packed body, not just the inferred body types. This fixes a kernel type-mismatch failure for mutual definitions whose bodies are only definitionally equal to their declared codomains.

### **`PreservesSup` now works between different complete lattices** (3289fdc)
`PreservesSup` has been generalized from endofunctions to maps between two complete lattices. That broadens the abstraction for order-theoretic code, including concretization-style maps between different assertion lattices.

### **Single-constructor cases get faster generated C** (adb06e3)
The C emitter now special-cases case splits on types with exactly one constructor that may be represented as an object or scalar. This can avoid waiting on tag reads for types like `Option` and `List` and generate better branching code.

### **Task completion no longer reads refcounts in `resolve_core`** (d9a2bd3)
A race in task completion is fixed by reverting the refcount-based check in `resolve_core`. This prevents an assertion failure in `RelWithAssert` builds and avoids leaking task results when a task is dropped while finishing.

### **`vcgen` now handles nested tuple matches in specifications** (124876f)
The iota-reduction path in `vcgen` now uses matcher reduction that cooperates with structure eta expansion. That resolves failures when postconditions or loop invariants pattern-match on tuple components.

### **ThinLTO is enabled for release builds** (98d42f3)
Release builds now link `libleanshared` and the runtime with ThinLTO, enabling deeper cross-library optimizations. The packaging flow also strips the LTO bitcode back out after install so release artifacts don’t balloon in size.

### Other misc changes
- CI workflow tweak to keep forked PRs off the `chonk-release` runner (1 commit)
- Misc test additions and benchmark harness updates for the above changes
- `grind`/`intro`/`clear`/`vcgen` regression tests added or updated
