---
date: 2026-12-26
repo: leanprover/lean4
size: L
title: "Lean4 gets a big performance sweep"
excerpt: "Multiple core runtime, interpreter, and kernel hot paths were sped up, plus a fix for deriving name collisions."
commits: 11
authors: [leodemoura, Kha, basvandijk, sgraf812]
commit_authors: {"d34fdc7": leodemoura, "9c12e47": basvandijk, "2dfc794": leodemoura, "59bad04": leodemoura, "211f9a8": leodemoura, "fab9f89": leodemoura, "0353461": Kha}
---

### **Interpreter and kernel applications get faster** (fab9f89)
Lean now builds and inspects applications more efficiently, with `Expr.getAppArgs`, `getAppNumArgs`, `withApp`, and related helpers rewritten to avoid unnecessary allocations and boxed work. The kernel and elaborator should see lower overhead in code that frequently deconstructs application spines.

### **IR interpreter dispatches more primitives natively** (2dfc794)
The interpreter’s primitive fast path now covers common arithmetic, comparisons, array size, strings, and `UInt32` equality, so interpreted metaprograms can skip boxed wrappers for many hot operations. That reduces call-frame overhead and should noticeably speed up interpreter-heavy code.

### **IR interpreter reuses stack slots across calls** (59bad04)
The interpreter now keeps variable and join-point stack storage around instead of resizing vectors on every frame pop. This cuts a large amount of avoidable work during metaprogram execution, especially in large builds.

### **Runtime object marking is streamlined** (0353461)
`lean_mark_persistent` and `lean_mark_mt` now filter and handle common cases earlier, including leaves and already-marked objects, with a more cache-friendly traversal structure. That lowers instruction count in startup/import and stdlib workloads.

### **Constructor deletion is specialized for common shapes** (211f9a8)
`lean_del_core` now handles 1- and 2-field constructors with direct code instead of a generic loop. This trims deletion overhead in a very common case and should help reference-count-heavy workloads.

### **Level-parameter instantiation reuses more structure** (d34fdc7)
`Expr.instantiateLevelParams` now reuses unchanged level-list suffixes instead of always rebuilding the entire constant. That preserves sharing and reduces allocation when only part of a universe-argument list changes.

### **`deriving BEq` and `deriving Ord` avoid ambiguous instance names** (9c12e47)
Deriving now uses hygienic instance naming more carefully, preventing failures when open namespaces already contain same-named instances or when the target type name comes from a macro. This fixes a user-visible elaboration bug that could break otherwise valid `deriving` declarations.

### Other misc changes
- Stage0 update
- macOS/Windows bench guard in `incr_header_load.lean.before.sh`
- Test updates and new regression coverage for the performance/deriving fixes
