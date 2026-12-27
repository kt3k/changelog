---
date: 2026-12-26
repo: biomejs/biome
size: M
title: "Comments preserved in type alias lint fix"
excerpt: "Biome fixes a lint autofix bug that could drop comments when converting type aliases to interfaces, improving correctness of generated code."
commits: 1
authors: [lm1sz]
commit_authors: {"21aa8d2": lm1sz}
---

### **Preserve comments when converting type aliases to interfaces** (21aa8d2)
The `useConsistentTypeDefinitions` autofix now keeps comments intact when rewriting type aliases into interfaces, including tricky cases around the opening brace and trailing semicolons. This matters because the fix previously risked changing source semantics or readability while applying an otherwise safe lint suggestion.

### Other misc changes
- Patch changeset for `@biomejs/biome`.
