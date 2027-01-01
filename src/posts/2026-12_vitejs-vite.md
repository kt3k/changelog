---
date: 2026-12-31
repo: vitejs/vite
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Vite 8.5 beta lands with import attributes and URL hooks"
excerpt: "December focused on new import-attributes support, renderBuiltUrl, bundled-dev/HMR hardening, and many correctness fixes."
commits: 131
---

### **Major platform features and beta release**
Vite cut **8.5.0-beta.0** and landed a broad feature batch, led by experimental **importAttributes** support across dev, build, optimize-deps, dynamic imports, and `import.meta.glob`. Built-in loaders now understand `type: 'text'` and `type: 'bytes'`, and related paths were updated to respect module-type overrides and static import attributes.

### **Build URL customization and CSS ergonomics improved**
The new **`renderBuiltUrl`** build hook is now wired through output generation, with legacy-plugin integration and preload/chunk filename fixes around rewritten URLs. CSS modules also gained the ability to emit **named exports for keyword class names**, making named imports work in more cases without fallback to the default map.

### **Bundled dev and HMR got a major stability pass**
A large chunk of the month hardened bundled-dev behavior: reconnects now recover missed updates, fallback pages are handled more explicitly, asset imports are watched, and HMR no longer relies on client IDs. Several fixes also tightened CSS/asset URL handling, preserved query/hash suffixes, and improved sourcemap behavior in bundled dev.

### **Resolution, transforms, and plugin metadata are more correct**
Vite fixed a set of subtle integration bugs: `resolveId` metadata now survives queried imports, `this.load()` preserves `moduleType` into transforms, Oxc dev transforms now emit helper imports correctly, and browser-field `false` entries resolve as externals. Windows path handling, HTML/script scanning, and import-glob invalidation were also corrected in edge cases.

### **Diagnostics, security, and lifecycle handling tightened up**
CLI and plugin errors now surface the plugin/file context more clearly, preview shuts down cleanly on startup failure, watch mode always runs `closeBundle` on errors, and inline import maps are escaped to avoid HTML/script injection issues. Vite also vendored ETag generation, reduced lock contention edge cases, and fixed legacy-loader DOM clobbering.

### Other misc changes
- Rolldown, legacy plugin, and template/package version bumps throughout the month.
- Scanner and Svelte snippet import-crawling fixes.
- Various sourcemap, CSS, asset, worker, WASM, and manifest regression tests.
- Dependency, docs, CI, and release bookkeeping updates.
