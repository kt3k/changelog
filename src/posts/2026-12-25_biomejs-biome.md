---
date: 2026-12-25
repo: biomejs/biome
size: L
title: "Security fix and core CLI refactor"
excerpt: "Biome hardened migrate config loading, added a security policy, and refactored CLI traversal/workspace handling; CI coverage builds were aligned with their profile."
commits: 3
authors: [Hexay, dyc3, ematipico]
commit_authors: {"5eebad4": dyc3, "793248b": ematipico}
---

### **Fix `biome migrate` to safely load quoted specifiers** (5eebad4)
`biome migrate eslint` and `biome migrate stylelint` no longer interpolate `extends` entries directly into Node.js code, which fixes failures when a specifier contains quotes and closes a code-injection footgun. The loader now passes the specifier through `process.argv`, and the repo also gained a SECURITY.md with a private disclosure policy.

### **Refactor CLI traversal into the workspace layer** (793248b)
This is a broad internal rewrite of the CLI's traversal/execution path, removing a large amount of duplicated command-specific plumbing and crawler/handler code. It appears aimed at consolidating file traversal and workspace interactions behind a cleaner core, which should make the CLI easier to maintain and extend.

### Other misc changes
- CI coverage workflows now build `xtask_coverage` with the same `release-with-debug` profile they cache.
- Added a changelog entry for the migrate fix.
