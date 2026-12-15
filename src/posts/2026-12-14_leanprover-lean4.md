---
date: 2026-12-14
repo: leanprover/lean4
size: L
title: "Lean4 ships perf wins and comparator overhaul"
excerpt: "Import/codegen loading, comparator support, IR interpreter speedups, and a deprecation warning fix headline a busy day in Lean4."
commits: 17
authors: [hargoniX, nomeata, Kha, TwoFX, Garmelon, tydeu, sgraf812, kim-em]
commit_authors: {"2672034": tydeu, "b39a701": Garmelon, "8be2b43": Kha, "481d332": TwoFX, "2d131c2": hargoniX, "fddffb7": TwoFX, "3e07c3d": sgraf812, "5a94e20": hargoniX, "c605ad3": kim-em, "0b87159": nomeata, "5df0658": nomeata, "7dc83ed": nomeata, "f6e08db": hargoniX, "253896b": Kha}
---

### **External comparers and built-in statement matching in `lake comparator`** (5a94e20)
`lake comparator` can now run external comparer systems in addition to the built-in statement matcher, and `--paranoid` also uses the compare path. This broadens the checking pipeline and makes comparator behavior more configurable for downstream tooling.

### **Make import/codegen loading work for postponed and in-process codegen** (253896b)
Modules that generate code during elaboration can now import modules built with postponed codegen without tripping on missing IR signatures. The import pipeline was extended to load `.ir.sig` or full `.ir` as needed, which fixes a real dependency edge case for mixed codegen setups.

### **Speed up interpreted code by recording callee modules in IR** (8be2b43)
IR call sites now carry the module that declares the callee, letting the interpreter resolve symbols faster after imports. The changelog notes a measurable Mathlib win: 2.7% fewer build instructions and 3.3% lower wall-clock time.

### **Fix deprecation `+typeChanged` warnings even with the linter off** (481d332)
The deprecation machinery now emits `+typeChanged` guidance even when the deprecation linter itself is disabled. That matters because ill-formed deprecations can now still surface the warning users need to correct the annotation.

### **Lake avoids redundant `con-leche` work in compare modes** (2d131c2)
The check pipeline was simplified so `con-leche` no longer runs twice in compare and non-compare modes. This also reshapes the checker’s step bookkeeping and external kernel/comparer handling.

### **Cache the kernel’s unit-like check** (7dc83ed)
The kernel now memoizes `is_unit_like` results per type checker state, avoiding repeated recursive checks after failed definitional equality attempts. This targets a performance regression that had made some Mathlib modules much slower to check.

### **Other misc changes**
- Homebrew Intel macOS CI pinning to work around dropped cached binaries (b39a701)
- Disable `ProcessSpawn` tests on tsan (fddffb7)
- Rename `wp_monotone*` lemmas to `wp_mono*` with deprecated aliases (3e07c3d)
- Expose signed-integer Float conversions (c605ad3)
- Update stage0 snapshots (bc856d5, a683fa6, 37ff56c)
- Revert the `PUnit`/`SUnit` experiment and its follow-up prep work (5df0658, 0b87159)
- External libcadical linking tweak (f6e08db)
- Lake log deduplication for import logs (2672034)
