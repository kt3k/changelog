---
date: 2026-12-09
repo: leanprover/lean4
size: L
title: "Performance push plus symm and deriving fixes"
excerpt: "Kernel and elaborator performance get several targeted wins, alongside fixes for `symm`, `lake` cache uploads, and new deriving handlers."
commits: 16
authors: [leodemoura, nomeata, Rob23oba, hargoniX, kmill, Kha, tydeu]
commit_authors: {"97fe6dd": hargoniX, "b84c091": kmill, "de41720": nomeata, "0d04a8a": nomeata, "cfcc9e0": nomeata, "0aeb5a1": Kha, "00e4376": Rob23oba, "e4116b6": Rob23oba, "5b99b89": Rob23oba, "cd12e61": leodemoura, "ccdcec2": leodemoura, "6f90cd6": leodemoura, "ab4ba21": tydeu, "2b5d654": leodemoura}
---

### **Kernel cache lookups and matcher reduction get faster** (cd12e61, 2b5d654, 97fe6dd, de41720, 0d04a8a)
Several kernel/elaboration hot paths were tightened to avoid exponential behavior in nested matches and repeated reductions. Notable changes include looking up cached `whnf_core` results after β/ι/let steps, skipping wasted matcher reduction when generating equation lemmas, reading cached `Level`/binder info directly in the kernel, and making `partial_fixpoint` monotonicity and `_fix_eq` checks use exact types to keep kernel checking linear in cases that used to blow up.

### **`symm` now synthesizes instances and avoids stale rule reuse** (b84c091, ccdcec2)
The `symm` tactic was fixed to synthesize instances and verify that all arguments are actually solved, preventing metavariables from leaking into generated terms. The related `sym => apply` path no longer reuses cached backward rules for elaborated syntax, which avoids incorrect behavior across different goals, local contexts, and macro-generated terms.

### **Lake cache uploads no longer hang on rejected responses** (ab4ba21)
Lake now stores cache upload responses in a temporary buffer so unread `curl` output doesn't block the process. This fixes hangs when Cloudflare rejects uploads of already-existing artifacts.

### **New `ToExpr` deriving handler lands in the meta framework** (e4116b6)
`ToExpr` deriving was moved onto the newer `Lean.Meta.Deriving` framework, replacing the old handler implementation. This is a meaningful internal modernization that also simplifies how deriving handlers are organized.

### **New `Hashable` deriving handler plus faster struct hashing** (5b99b89)
`Hashable` deriving was rewritten on top of the new deriving framework, and the implementation now supports faster hashing for structures. The change also updates several imports/tests to match the new handler layout.

### Other misc changes
- CI build environment for PRs now comes from the PR head, not the merge commit (0aeb5a1).
- Added kernel/unit-like eta benchmarks and doc clarifications for whnf_core behavior (cfcc9e0, 6f90cd6).
- Restored/updated tests and stage0 artifacts after the Hashable deriving work (00e4376, 4b2ed5c).
