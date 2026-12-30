---
date: 2026-12-29
repo: biomejs/biome
size: L
title: "Biome ships formatter, parser, and CLI fixes"
excerpt: "Major JS formatter and parser improvements, a GritQL panic fix, CSS lint coverage, and a breaking wasm API change."
commits: 14
authors: [dyc3, ematipico, vibbix, Desert-Fox-Rommel, JohnAdib]
commit_authors: {"9a64530": dyc3, "e0e5eaa": dyc3, "f16e9b5": dyc3, "aa6e342": dyc3, "0c059e0": dyc3, "10d09c3": dyc3, "62f721a": vibbix, "e5076ae": ematipico, "2150a99": JohnAdib}
---

### **Breaking wasm API change and config loading refactor** (e5076ae)
Biome removes `Workspace.updateSettings()` from the `@biomejs/wasm-*` packages, so those packages and `@biomejs/js-api` now need to be upgraded together. The `js-api` configuration flow also changes: `applyConfiguration()` now replaces prior config instead of merging, and rejects invalid configs by throwing while preserving the previous state.

### **Formatter now matches Prettier for sequence expressions** (aa6e342, f16e9b5, e0e5eaa, 10d09c3)
The JavaScript formatter got a substantial overhaul for sequence expressions, assignment operands, and `for` heads. It now matches Prettier’s parentheses behavior, formats long assignment chains in linear time, and applies `operatorLinebreak` correctly to TypeScript intersection types—reducing incorrect output and improving performance on large expressions.

### **Parser stops false duplicate-binding errors in nested destructuring** (0c059e0)
Biome no longer treats bindings introduced inside destructuring defaults or computed keys as part of the enclosing binding-declaration duplicate check. This fixes false errors for patterns like defaults containing function parameters or computed keys containing declarations, which previously could be reported as duplicate names.

### **CLI project scan selection respects `--only` and `--skip`** (2150a99)
`biome check` and `biome ci` now use `--only`/`--skip` when deciding whether a project scan is needed. That means rule-targeted runs scan the right subset of the project instead of ignoring the user's selection.

### **GritQL random() now rejects reversed bounds** (9a64530)
`random()` now fails with a clear error when `floor` is greater than `ceiling`, instead of panicking. That makes the pattern safer and turns a runtime crash into a diagnosable query error.

### **CSS layered-styles lint now handles SCSS mixins/includes** (62f721a)
The `useLayeredStyles` nursery rule was expanded to understand SCSS mixin includes, closing a coverage gap in layered-styles analysis. This should reduce missed violations in mixed CSS/SCSS codebases.

### **Other misc changes**
- Updated prettier snapshots for the JS formatter.
- Small docs typo fix in the changelog.
- CI/test/tooling churn and dependency/workflow updates.
- Minor formatter/parser test additions and internal refactors.
