---
date: 2026-12-07
repo: biomejs/biome
size: M
title: "Formatter folder ignore fix lands"
excerpt: "Biome now avoids formatting files inside ignored folders and refreshes module-replacement and dependency data."
commits: 3
authors: [dyc3, ematipico]
commit_authors: {"d6da8b4": dyc3, "f294c1c": ematipico}
---

### **Ignore formatter diagnostics for files in excluded folders** (f294c1c)
Biome now checks a file’s containing folders against formatter, linter, and assist `includes`, so files under excluded paths like `!**/folder` won’t get formatting diagnostics anymore. This fixes `biome check` behavior for mixed configurations where other features may still apply.

### **Other misc changes**
- Updated `noRestrictedDependencies` module replacement data for better suggestions (1e26add).
- Dependency/advisory bump: refreshed `serde_json` and lockfile entries to address advisories (d6da8b4).
