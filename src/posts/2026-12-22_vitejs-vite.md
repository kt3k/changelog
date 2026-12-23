---
date: 2026-12-22
repo: vitejs/vite
size: M
title: "Legacy loader hardens against DOM clobbering"
excerpt: "plugin-legacy patches a DOM clobbering issue, while Vite’s dev transform now injects Oxc helpers correctly for script-only files."
commits: 3
authors: [sapphi-red, hyfdev]
commit_authors: {"061db53": sapphi-red, "e911e79": hyfdev}
---

### **Legacy loader avoids DOM clobbering** (061db53)
The legacy runtime now validates that its looked-up elements are real `<script>` tags and falls back to scanning scripts by id if needed. That prevents malicious or accidental DOM clobbering from hijacking the legacy entry or polyfill URLs.

### **Dev transform keeps Oxc helper imports working** (e911e79)
Vite’s Oxc plugin now forces `sourceType: 'module'` so dev helper imports are emitted even for files with no existing import/export syntax. This fixes a case where plain script-like files could miss required runtime helpers during dev transforms.

### Other misc changes
- Released `@vitejs/plugin-legacy` 8.2.7 and updated its changelog (1 commit).
