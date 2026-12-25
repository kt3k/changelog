---
date: 2026-12-24
repo: biomejs/biome
size: S
title: "Tiny analyzer perf tweak"
excerpt: "Biome swapped rule-name comparison order to shave work in rule matching; a very small but targeted performance improvement."
commits: 1
authors: [dyc3]
commit_authors: {"1d7f6a4": dyc3}
---

### **Analyzer compares rule names first for faster matching** (1d7f6a4)
The rule filter now checks the rule name before the group name when matching a rule. Since rule names vary more often, this short-circuits mismatches sooner and slightly improves analysis performance.

### Other misc changes
- None
