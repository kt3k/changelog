---
date: 2026-12-08
repo: leanprover/lean4
size: L
title: "Lean4 drops GMP and speeds up export"
excerpt: "Big bignum rewrite removes GMP, export gets faster, and several compiler/tactic regressions are fixed."
commits: 13
authors: [Kha, leodemoura, hargoniX, nomeata, TwoFX]
commit_authors: {"8e53a8e": nomeata, "b5d7bf4": hargoniX, "f204aa2": Kha, "c424912": leodemoura, "66a0903": leodemoura, "789c829": leodemoura, "fa30e12": leodemoura}
---

### **Lean no longer needs GMP for big integers** (f204aa2)
Lean replaces its GMP-backed `Nat`/`Int` bignum implementation with a Lean-written one and drops the GMP build dependency. This is a major build/runtime change: Lean can now build and run without external GMP, while preserving correctness via proofs.

### **`leanexport` writes NDJSON directly for a large speedup** (8e53a8e)
The export pipeline now emits each line as bytes from record data instead of constructing and printing `Lean.Json` values. Output stays byte-identical, but export and export-scan workflows are significantly faster.

### **Computed fields handle special cases more safely** (b5d7bf4)
This fixes several `@[computed_fields]` edge cases and prevents computed fields from being specialized or macro-inlined. It also aligns scalar-field detection with the compiler’s runtime-relevant field logic, avoiding mismatches in generated code.

### **`ByteArray` gains little-endian 16-bit and 64-bit accessors** (fa30e12)
New `ByteArray.uget/usetUInt16LE` and `uget/usetUInt64LE` APIs add arbitrary-offset little-endian reads and writes for 16-bit and 64-bit values. These complement the existing 32-bit helpers and come with runtime support in the C layer.

### **Kernel `whnf_core` caches projection chains again** (66a0903)
Projection reduction results are now cached like the first term in a reduction chain, fixing a quadratic slowdown on long structure-projection sequences. This restores linear behavior for common proof terms that repeatedly access updated record fields.

### **Smart unfolding skips dead branches correctly** (c424912)
Smart unfolding now recognizes `&&`, `||`, `cond`, `ite`, and `dite` as match-like expressions and avoids descending into branches that reduction discards. This fixes cases where unfolding previously got stuck on a `match` hidden in an irrelevant branch.

### **`sym => apply` respects local shadowing** (789c829)
The grind tactic now resolves identifiers in local context before falling back to the global declaration cache, so a local hypothesis named `h` no longer gets shadowed by a global `h`. The fix also preserves the expected behavior for qualified names, hygiene, and polymorphic applications.

### Other misc changes
- Bitblasting lemmas moved under `BitVec.Bitblast`.
- Underapplied matcher handling in LCNF was fixed.
- Remaining GMP build options and related CI/build docs were removed.
- CI Lake cache upload now uses `--force-overwrite` to avoid hangs.
- Stage0 was updated.
