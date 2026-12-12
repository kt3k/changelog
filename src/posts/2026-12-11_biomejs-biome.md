---
date: 2026-12-11
repo: biomejs/biome
size: M
title: "Vue a11y fix, safer JS autofix, new CSS option"
excerpt: "Three user-facing fixes land: Vue components are skipped by an a11y rule, exponentiation fixes avoid ASI bugs, and a CSS descriptor rule gains an allowlist."
commits: 4
authors: [dyc3]
commit_authors: {"d22cf33": dyc3, "e62fec5": dyc3, "3cfa6a4": dyc3, "ee49057": dyc3}
---

### **Safer exponentiation autofix avoids ASI hazards** (e62fec5)
`useExponentiationOperator` now inserts a leading semicolon when the replacement would otherwise merge with the previous statement, preventing accidental syntax changes in semicolon-less code. The fix also adds ASI-aware handling in shared JS utilities and related lint rules so the autofix stays correct in more edge cases.

### **`noUnknownAtRuleDescriptor` gets an `allow` escape hatch** (ee49057)
This CSS nursery rule now accepts an `allow` option for descriptor names that should be treated as valid across all at-rules. That makes the rule more configurable for browser or tooling support it doesn't know about yet, and the schema/backend wiring was updated accordingly.

### **`noStaticElementInteractions` now skips Vue-rendered components** (d22cf33)
The HTML a11y rule no longer flags event handlers on Vue component-like elements such as `<component>` or elements using `is="vue:..."`. This reduces false positives in Vue templates while keeping the rule active for plain HTML.

### Other misc changes
- Fixed a rare `biome rage --linter` panic for configured domains with no rules yet (3cfa6a4)
- Changeset/release note updates and test snapshot additions across JS, CSS, and HTML lint rules
