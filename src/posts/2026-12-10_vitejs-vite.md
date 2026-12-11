---
date: 2026-12-10
repo: vitejs/vite
size: M
title: "Vite lands build, legacy, and server fixes"
excerpt: "New chunk import map support, legacy CSS lowering, and several server/plugin error-handling fixes headline the day."
commits: 6
authors: [sapphi-red, james-elicx, materwelonDhruv, shulaoda]
commit_authors: {"5213600": materwelonDhruv, "38cc8c9": james-elicx, "ff9a3d6": sapphi-red, "0151fb8": sapphi-red, "24d9285": shulaoda}
---

### **Build now supports Rolldown chunkImportMap.include** (24d9285)
Vite’s build pipeline now understands Rolldown’s `chunkImportMap.include`, letting selective chunk import maps work with code-splitting and CSS handling. The new tests cover hash stability when mapped and unmapped chunks change, which helps ensure partial import maps don’t break asset naming or cache invalidation.

### **Legacy plugin now lowers CSS to the legacy browser target** (ff9a3d6)
`@vitejs/plugin-legacy` now derives CSS targets from the same legacy browser list as the JS build instead of using a hardcoded Chrome-only hint. That fixes CSS minification for truly old targets like IE 11 and makes legacy output more consistent with the browsers the plugin is actually aiming at.

### **Server plugin errors now carry module/file context** (5213600)
Load and transform hook failures now preserve the module id, and plugin-container logging includes the file name in the error output. This makes debugging broken plugins much easier because the error points at the module that triggered it instead of just surfacing a generic stack.

### **Bundled dev handles pending engine rejections after close** (38cc8c9)
The bundled dev server now catches rejections from the dev engine when the server has already been closed, avoiding noisy unhandled promise errors during shutdown. It also centralizes the full-reload path after rebuilds so stale-bundle recovery is a bit more robust.

### Other misc changes
- `plugin-legacy` release to 8.2.5 and changelog update (2dfd52f)
- Added `PluginContext.markNotCacheable` as a dummy implementation to satisfy types (0151fb8)
