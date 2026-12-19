---
date: 2026-12-18
repo: leanprover/lean4
size: L
title: "Iterator API cleanup; several fixes"
excerpt: "Big WF-relations refactor plus targeted fixes to delaboration, Lake facets, and CI/tooling."
commits: 7
authors: [nomeata, hargoniX, david-christiansen, TwoFX, marcelolynch]
commit_authors: {"d633083": nomeata, "0ca3d22": nomeata, "d8cb78b": hargoniX, "d328d7b": david-christiansen, "d921a6d": TwoFX, "6d553c1": marcelolynch}
---

### **Well-founded relation API cleaned up across iterators** (d921a6d)
A broad refactor renames `wf`/`rel`-style fields and helpers to the more explicit `wellFounded`/`Rel` naming, with corresponding updates throughout iterator termination machinery and related docs. This is a substantial API cleanup that touches many core iterator modules and should make the naming around well-founded relations more consistent and less ambiguous.

### **Fix missing term info for fvar applications** (d328d7b)
Lean now annotates function-variable applications with term info during delaboration, restoring InfoView hovers and Verse docs that were regressed by a previous change. The added test covers both default printing and `pp.tagAppFns` to ensure the metadata is preserved.

### **Lake `importAllArts` now includes the private olean** (6d553c1)
Lake’s `importAllArts` facet now returns `i.allArts` instead of `i.arts`, so consumers get the `.olean.private` file needed by `import all`. That fixes cases where `lake query` or custom targets could miss the private segment even though module builds themselves were fine.

### **Bundled checker/tooling updates and CI skips** (d633083, 0ca3d22)
The bundled external checkers were bumped to newer upstream commits, and CI was temporarily adjusted to skip the `con-ron` and bundled-kernel paranoid checks. This keeps nightly builds green while the pinned checker definitions catch up with `Init` changes.

### **Whitespace fix in bwrap invocation** (d8cb78b)
A small but real command-line bug in Lake’s sandboxing wrapper call was fixed by splitting `--cap-drop ALL` into separate arguments. The test fake-bwrap script was updated accordingly.

### **Stage0 refreshed** (f5a8894)
The checked-in stage0 artifacts were regenerated, including a flag comment flip in `stdlib_flags.h` and many binary runtime/stdlib outputs. This is maintenance noise rather than a user-facing code change.
