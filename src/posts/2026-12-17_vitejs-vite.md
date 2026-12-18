---
date: 2026-12-17
repo: vitejs/vite
size: M
title: "Vite fixes CSS HMR, glob scanning, and build perf"
excerpt: "Notable fixes land for stylesheet HMR, import.meta.glob invalidation, scan dedupe on Windows, and faster HTML build chunk lookup."
commits: 10
authors: [sapphi-red, btea, dielenol, shulaoda]
commit_authors: {"2ac12eb": dielenol, "ad574d1": sapphi-red, "b4f527e": btea, "9ec2b96": btea, "b59eb2e": shulaoda}
---

### **Preserve bare query flags in stylesheet HMR** (ad574d1)
Vite’s client-side URL cleanup now strips only the `direct` query marker without dropping bare flags like `lang.scss`. This fixes stylesheet hot updates for linked assets that rely on query flags to keep their language metadata intact.

### **Avoid quadratic entry chunk lookup during HTML build** (9ec2b96)
The HTML build plugin now precomputes a map of entry chunks instead of repeatedly scanning the whole bundle for each HTML file. That removes an O(n²) lookup pattern in `vite:build-html`, which should help larger builds scale better.

### **Fix import.meta.glob invalidation across environments** (b4f527e)
Glob matchers are now cleared per environment rather than globally, and the plugin is marked for per-environment start/end handling in dev. This prevents one environment from wiping another’s glob state, fixing HMR/SSR edge cases when files are added.

### **Avoid scanning the same file twice on Windows** (b59eb2e)
The scanner now normalizes resolved paths before handing them back to Rolldown’s crawl logic. That closes a Windows-only bug where a file could be visited twice when it was both an entry and an imported module.

### **Treat non-files as unreadable** (2ac12eb)
`isFileReadable()` now returns false unless the path resolves to an actual file, instead of accepting any stat-able path. This fixes directory handling and tightens up related behavior for symlinks and special files.

### Other misc changes
- Rolldown-related dependency bumps and Renovate config updates (3 commits)
- Internal test updates for CSS, HTML, glob, scanner, and sourcemap behavior
- Minor workspace cleanup (`allowBuilds` removal)
