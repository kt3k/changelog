---
date: 2026-12-24
repo: vitejs/vite
size: L
title: "Vite adds import attributes, renderBuiltUrl, beta"
excerpt: "Major release prep plus several feature-heavy changes: import attributes support, new build URL hooks, preload hashing fixes, and a copy button in the overlay."
commits: 36
authors: [sapphi-red, btea, hyfdev, RajX-dev, hood, semimikoh, RFebrians, valuin, shulaoda, h-a-n-a, nawazish2]
commit_authors: {"3197086": sapphi-red, "1bfb74f": RajX-dev, "c8c84b2": hood, "690cb74": btea, "1adaf58": semimikoh, "2475ec6": shulaoda, "fff0efb": sapphi-red, "59c950e": sapphi-red, "8f1fd91": sapphi-red, "42ad324": sapphi-red, "c8a32be": sapphi-red, "75fd97c": sapphi-red, "bc4e364": sapphi-red, "4ad9d18": nawazish2}
---

### **Vite 8.5.0 beta lands with a broad feature batch** (5327167)
The repo cut `v8.5.0-beta.0`, updating the package metadata and changelog ahead of the release.

### **Import attributes now work across dev, build, and glob/dynamic import paths** (bc4e364, 3197086, 75fd97c, c8a32be, 42ad324, 8f1fd91)
Vite adds experimental `importAttributes` support and threads attribute-aware resolution through dev server, build, optimize-deps, dynamic imports, and `import.meta.glob`. Built-in loaders now handle `type: 'text'` and `type: 'bytes'`, while CSS, asset, worker, and JSON-style paths were updated to respect module-type overrides and static import attributes.

### **Build URL customization gets first-class hooks** (59c950e, 1bfb74f, fff0efb)
The new `renderBuiltUrl` hook is implemented for build output, with docs and legacy-plugin integration to match, replacing the older experimental-only path in practice. Related fixes ensure dynamic import preload URLs and hashed chunk filenames behave correctly when placeholders and rewritten preload dependencies are involved.

### **Vite can now emit named CSS module exports for keyword class names** (1adaf58)
CSS modules now export valid named bindings even when class names collide with JavaScript keywords. That closes a long-standing ergonomics gap for consumers who prefer named imports over the default mapping object.

### **Overlay gets a copy-error button** (1bfb74f)
The error overlay now includes a UI control for copying error details, with clipboard fallback behavior for browsers that lack the async clipboard API. This makes debugging faster when reproducing errors from the browser overlay.

### **SSR, manifest, and bundled-dev fixes shipped** (c8c84b2, 690cb74, 2475ec6, 4ad9d18)
A handful of notable fixes landed for server-side rendering preload handling, bundled dev HMR configuration, manifest keys for virtual entries, and `preview.allowedHosts` merging. These are the kinds of correctness fixes that reduce surprising behavior without changing the public API.

### **Other misc changes**
- Migration docs corrected for standard decorators
- Removed `dedupePeers` configuration and cleaned pnpm workspace warnings
- Dependency bumps and lockfile churn
- Test-only updates and small internal refactors
