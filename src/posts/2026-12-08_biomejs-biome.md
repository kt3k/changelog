---
date: 2026-12-08
repo: biomejs/biome
size: M
title: "Markdown formatting and scan tracking fixes"
excerpt: "Range formatting now works correctly for Markdown/YAML, and the daemon keeps projects indexed while wider scans are still active."
commits: 5
authors: [ematipico, dyc3, garysassano]
commit_authors: {"00286fc": ematipico, "e53aedc": ematipico}
---

### **Markdown/YAML range formatting is now wired correctly** (e53aedc)
Biome fixed the LSP path for format-on-type and range formatting in Markdown and YAML, avoiding errors and ensuring these requests actually format the file. The formatter also got broader range-selection logic so it can choose the right root and preserve surrounding context when formatting partial selections.

### **Projects stay indexed until the widest-needed scan closes** (00286fc)
The daemon now tracks concurrent scans per project and keeps the widest scan kind alive until that project is fully closed, which prevents configuration reloads in one editor from starving another editor’s project-rule indexing. This matters for features like `noImportCycles`, where losing the scan would break analysis for still-open workspaces.

### Other misc changes
- Added real-world Vue/Svelte fixtures to HTML benchmarks and updated benchmark-trigger paths.
- Fixed WASM artifact naming in release/beta upload jobs.
- Dependency and CI workflow bumps (multiple commits).
