---
date: 2026-12-28
repo: biomejs/biome
size: L
title: "Biomes adds CSS, YAML, and JS lint fixes"
excerpt: "Major new lint rules and targeted formatter/linter fixes landed across CSS, YAML, JS, and Markdown support."
commits: 10
authors: [dyc3, vibbix, atharv1205, Netail, bonchevskyi, JohnAdib]
commit_authors: {"55e266c": vibbix, "5fa1372": atharv1205, "198d049": vibbix, "78c85ff": Netail, "40eebef": bonchevskyi, "00ec5c4": JohnAdib}
---

### **New CSS media-feature value lint rule** (40eebef)
Added `noUnknownMediaFeatureValue`, a new nursery rule that flags invalid values in CSS media features like `@media (hover: pointer)` and `@media (min-width: 768)`. It’s wired into config, diagnostics, and Stylelint migration, so existing setups can adopt it more easily.

### **New GitHub Actions wildcard-permissions lint rule** (78c85ff)
Biome now checks GitHub Actions workflows for wildcard permissions such as `write-all` and `read-all`. The rule is exposed in configuration/diagnostics and includes YAML parsing support plus test coverage for workflow and non-workflow files.

### **`useArrowFunction` now skips cases that need a prototype** (5fa1372)
The JS linter no longer suggests arrow functions when a function expression’s `prototype` is actually used, including patterns like `f.prototype`, `new f()`, `extends f`, and `instanceof f`. That avoids unsafe autofixes that would break code relying on constructor semantics.

### **CSS class matching now decodes escaped selectors** (198d049)
`noUnusedClasses` and `noUndeclaredClasses` now compare class selectors by decoded name, so escaped selectors like `.foo\+bar` match `class="foo+bar"`. This also tightens related module-graph handling and fixes missed undeclared-class checks in some embedded/style-block scenarios.

### **SCSS statement at-rules keep the first list item inline** (55e266c)
The formatter now keeps the first comma-separated item on the same line as `@return`, `@debug`, `@warn`, and `@error` when the value wraps. This brings long SCSS statement formatting in line with expected Prettier-style layout.

### **`noImportCycles` gets a backtracking performance improvement** (00ec5c4)
The import-cycle detector now resumes imports correctly after backtracking, improving traversal behavior on tricky graphs. This is a performance-oriented fix with dedicated regression coverage.

### Other misc changes
- Markdown parser tests for list-boundary behavior in quotes and indented code
- Service tests for embedded Vue/Svelte diagnostics and fixes
- JS `noUnusedImports` tests covering import attributes and module boundaries
- Node.js import-rule dependency exception tests
