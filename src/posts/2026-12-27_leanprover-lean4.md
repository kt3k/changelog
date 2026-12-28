---
date: 2026-12-27
repo: leanprover/lean4
size: L
title: "Lean4 lands a major performance sweep"
excerpt: "Big elaboration, runtime, and parser speedups across imports, simp, instance search, hashing, and allocation, plus one regression fix and a CI tweak."
commits: 23
authors: [leodemoura, nomeata]
commit_authors: {"08bc560": leodemoura, "2a91166": leodemoura, "fd92e5b": leodemoura, "bf02ec5": leodemoura, "4e97f45": leodemoura, "ba40183": leodemoura, "eedc8f1": leodemoura, "0bf3fd7": leodemoura, "10a199e": nomeata, "5c63222": leodemoura, "4dd47e8": leodemoura, "d7aff8f": leodemoura, "e6e535b": leodemoura, "c1de1a6": leodemoura, "af68c55": leodemoura, "dcb9ef0": leodemoura, "e84c2ac": leodemoura}
---

### **Import/unfolding lookups avoid extra task allocation** (08bc560)
Lean now reads imported `ConstantInfo` directly in unfolding lookups, instead of allocating resolved async tasks for the signature and body. That trims elaboration overhead and also avoids waiting on theorem proofs when only the declaration kind is needed.

### **Instance search fast-paths projections and diagonal instances** (2a91166)
Type class synthesis now short-circuits a common case where the goal already fixes the class head arguments, such as projections and instances like `[Add α] → HAdd α α α`. It creates only the truly unknown subgoal, which should reduce metavariable churn in synthesis-heavy code.

### **Metavariable instantiation sheds unused state** (fd92e5b)
`instantiateExprMVars` no longer carries an unused cache alongside the metavariable context, cutting allocation in elaboration. The change also tightens the heartbeat accounting in the `try?` tactic path.

### **Structural sharing got cheaper to hash and probe** (bf02ec5)
`ShareCommon.shareCommon` now uses lighter-weight constructor lookup, linear probing, and cached hashes in its structural table. This should reduce work when elaborating declarations with many repeated subterms.

### **Name-set unions stop rebuilding search paths on duplicates** (4e97f45)
`NameSet` unions now insert names into the second tree one by one, preserving existing nodes when a key is already present. That notably speeds up large unions with lots of overlap, such as prefix sets of Mathlib module names.

### **Revert restores previous variable-ID equality behavior** (ba40183)
The earlier inlining change for `FVarId`, `MVarId`, and `LevelMVarId` is reverted to fix a standard-library build regression. This is a corrective performance rollback, not a new feature.

### **Quick name comparisons are inlined, then partially reverted** (0bf3fd7, eedc8f1)
Lean first inlined `Name.quickCmp`/`quickLt` to speed up sorting and searching names using cached hashes and pointer checks. The same day, that change was reverted after it regressed standard-library build and large `do`-block elaboration.

### **`simp` no longer generates useless match equations** (5c63222)
`match` rewriting now skips alternatives that are provably impossible when a discriminant is a value and the pattern is a different value. This also shrinks generated `.olean` files and unblocks large stuck-match cases that were previously hitting heartbeat limits.

### **Metavariable assignment checks are faster** (4dd47e8)
Elaboration now shares traversal logic between the quick assignment check and occurs check, with a specialized fast path for shallow expressions. The change reduces instruction count in Mathlib-heavy builds.

### **Compiled array quicksort uses machine indices** (d7aff8f)
`Array.qsort` got a new compiled implementation that uses `USize` indices and fuses partitioning with sorting. It preserves the proof-facing definition while reducing allocations and instruction count in the runtime path.

### **JSON parsing copies unescaped string runs in bulk** (e6e535b)
The JSON parser now scans and copies ordinary string prefixes directly instead of pushing characters one at a time. That should help especially when reading setup files with long file paths.

### **Constructor allocation/deletion got a runtime overhaul** (c1de1a6)
Lean’s constructor allocator was streamlined by packing header metadata more tightly and moving some work out of line. The deletion path also now uses a constructor-specific free helper, which should cut runtime overhead in allocation-heavy code.

### **Imported scoped extensions skip empty arrays** (af68c55)
Module import processing now avoids looping over empty scoped-extension arrays, which are overwhelmingly common. This is a small but broad import-time win.

### **Imported IR declarations are looked up directly by name** (dcb9ef0)
The compiler/environment extension path now avoids constructing temporary extern declarations for imported IR lookups. It uses a projection-based sorted lookup instead, reducing name-comparison overhead.

### **Name equality gets faster pointer/hash checks** (e84c2ac)
`lean_name_eq` now does its pointer and cached-hash checks in an inline wrapper before falling back to the slower structural comparison. The fallback also special-cases short and medium strings to avoid expensive `memcmp` calls.

### **Other misc changes**
- CI: skip `simpMatchLookup` in the Linux fsanitize job to avoid an OOM-killed test (10a199e)
- Performance reverts for quick name comparisons and variable-ID equality were merged and then backed out as part of the same day’s tuning work (eedc8f1, ba40183)
- Stage0 artifacts were refreshed (a50722f)
