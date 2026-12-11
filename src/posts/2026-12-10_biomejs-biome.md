---
date: 2026-12-10
repo: biomejs/biome
size: L
title: "Biome ships new CSS lint rule and fixups"
excerpt: "New CSS lint coverage and several migration/linter fixes, plus a regex performance pass and GitHub Actions YAML support."
commits: 7
authors: [dyc3, bonchevskyi, Netail]
commit_authors: {"2dc632b": dyc3, "6b67f60": bonchevskyi, "d4e1b82": dyc3, "3ca94af": dyc3, "4eee35d": dyc3, "5e259f8": dyc3, "335213c": Netail}
---

### **New CSS rule flags unknown at-rule descriptors** (6b67f60)
Biome adds `noUnknownAtRuleDescriptor`, a nursery CSS rule that catches invalid descriptors in at-rules like `@font-face`, `@property`, and `@counter-style`. The change also wires the rule into config/migration tooling and ships the needed keyword/data generation updates.

### **Migration now handles aliased ESLint plugins and promised configs** (4eee35d, 5e259f8)
`biome migrate eslint` now resolves plugin rules even when a flat config registers a plugin under a custom name, so rules like `ts/no-explicit-any` can map correctly. It also now loads JavaScript configs that export a promise and tolerates cyclic references when serializing config objects, fixing migration failures on real-world setups.

### **Regex lint fixes avoid unsafe autofixes** (d4e1b82)
Two regex fixes got stricter: `useUnicodeRegex` no longer auto-adds the `u` flag when that would change what the pattern matches, and `noMisleadingCharacterClass` avoids adding `u` to patterns that are invalid in Unicode mode. That makes the lints safer by keeping diagnostics without proposing incorrect fixes.

### **Duplicate-key/member detection now compares runtime property keys** (3ca94af)
`noDuplicateObjectKeys` and `noDuplicateClassMembers` now compare the property key that JavaScript actually defines, rather than the raw source text. This fixes false negatives and false positives around numeric forms like `0x1`, `1n`, and `1`, which all resolve to the same runtime key.

### **GitHub Actions YAML deserializer added** (335213c)
Biome now has a GitHub Actions workflow/action deserializer and associated utils, plus a new `github` rule domain. This lays groundwork for analyzing GitHub Actions YAML files and marks the domain as part of the analyzer/config schema.

### **Case-insensitive binary searches speed up several lookups** (2dc632b)
A performance pass removes repeated lowercase allocations across CSS/ARIA/HTML helpers by switching to case-insensitive binary searches. The affected checks include event handlers, CSS keyword/media/property matching, and a few related lint utilities, with tests updated to cover the new behavior.

### Other misc changes
- Dependency/configuration updates and changeset files across the day.
- Minor internal refactors and test fixture updates in CSS, JS, and CLI code.
