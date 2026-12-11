---
date: 2026-12-10
repo: leanprover/lean4
size: L
title: "Lean4 gets faster numbers and smarter pretty-printing"
excerpt: "Major performance work for big numbers, byte arrays now exist natively in the kernel, plus export and delaborator fixes."
commits: 19
authors: [nomeata, Kha, TwoFX, kmill, hargoniX, Rob23oba]
commit_authors: {"ca4d287": nomeata, "5e4354d": kmill, "109f642": nomeata, "eb70a8d": nomeata, "42abba2": nomeata, "2feb1c8": Kha, "025a7b6": nomeata, "ea70376": hargoniX, "8a3cf4b": Kha}
---

### **Native byte array literals land in the kernel** (109f642)
`b"..."` byte arrays are now first-class in `Lean.Expr`, and the kernel can compare them directly in linear time. This also enables `simp`, `cases`, and `grind` to reason about byte-array literal equalities, and removes the old string-literal workaround machinery.

### **Big-number arithmetic is now much faster** (8a3cf4b)
`Nat.Big` switched from 32-bit to 64-bit digits, cutting the cost of large arithmetic operations significantly and speeding up decimal printing as well. This is a substantial internal refactor with wide fallout, including updated verification code and runtime support for wide-word operations.

### **Exported large naturals now print in subquadratic time** (eb70a8d, 2feb1c8, 42abba2)
The export pipeline now avoids quadratic behavior when serializing and parsing huge `Nat` literals. Large values are printed via `Nat.repr` and parsed with `String.toNat?`, which should eliminate the worst-case memory and time blowups for giant numeric data in `leanchecker --from-export` and `lake check`.

### **Borrow annotations on `@[export]` are enforced and configurable** (ea70376)
Borrow inference now treats export borrow annotations as a hard error by default, with new options to either allow them when they match inference or ignore them entirely. The pass also tracks overridden annotations so exported signatures can be validated explicitly.

### **`simp` and `split` now handle tricky match equations more robustly** (025a7b6)
Match-equation rewriting now instantiates motives and alternatives from the target match expression instead of relying on unification. That fixes fragile failures where alternatives only type-check after unfolding, which previously broke `simp`, `split`, and downstream equation-lemma generation.

### **Pi-type pretty-printing now preserves optparam/autoparam syntax** (5e4354d)
The delaborator now prints dependent binders using `(... := ...)` when they correspond to `optParam` or `autoParam`, matching constructor and signature pretty-printing more closely. This improves readability and avoids losing binder intent in printed terms.

### **`leanchecker --from-export` now replays byte-array dependencies correctly** (ca4d287)
Replay order was fixed so byte-array literal reductions can be reconstructed without missing `UInt8.ofNat` dependencies. This unblocks exported files that contain byte-array and string literals reduced by the kernel.

### Other misc changes
- Added regression tests for split on unrewritable match cases.
- Removed the temporary `byteStr` placeholder declaration.
- Updated stage0 several times.
- Renamed `Option.SomeLtNone.(le|lt)` to `Option.SomeLTNone.(LE|LT)`.
- Fixed a Grove GitHub Action workflow.
- Added `UInt64.mulHi`/`UInt64.divWide` runtime and proofs.
- Fixed delta-derived instances to enable realizations later.
