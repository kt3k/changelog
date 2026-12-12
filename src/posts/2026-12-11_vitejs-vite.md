---
date: 2026-12-11
repo: vitejs/vite
size: M
title: "Vite hardens import maps and drops etag dep"
excerpt: "Import maps now escape HTML safely, and Vite vendors its ETag logic to remove an external dependency."
commits: 2
authors: [sapphi-red, btea]
commit_authors: {"b021d81": sapphi-red, "a94217f": btea}
---

### **Escape inline import maps in HTML and legacy builds** (b021d81)
Vite now replaces `<` with `\u003c` when serializing inline `importmap` and `systemjs-importmap` scripts. This prevents crafted base URLs or import map contents from prematurely terminating the script tag and breaking or exposing the page.

### **Vendor ETag generation into Vite core** (a94217f)
Vite removes its runtime dependency on `etag` by inlining a local implementation in `packages/vite/src/node/server/etag.ts`. That trims external package surface area and keeps dev-server ETag generation self-contained without changing the public behavior.

### Other misc changes
- Removed `etag` from package manifests and bundled license metadata
- Updated server imports to use the vendored ETag helper
- Added/expanded a build test for escaped chunk import maps
