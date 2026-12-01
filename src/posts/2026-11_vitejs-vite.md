---
date: 2026-11-30
repo: vitejs/vite
period: monthly
slug: 2026-11
period_label: "November 2026"
size: L
title: "Vite 8.4 ships security hardening, SSR and build upgrades"
excerpt: "November’s release cycle brought stricter dev-server file access, duplicate-process locks, Wasm/CSS resolver gains, and multiple build/SSR fixes."
commits: 135
---

### **Major security and dev-server hardening**
Vite 8.4 introduced a stricter `server.fs` model with `server.fs.strict: 'extended'`, per-environment safe module tracking, and `environment.addSafeModule()` for plugins that need to register trusted modules explicitly. The dev server also now rejects duplicate runs for the same project unless `--bypass-lock` is used, and several fixes tightened HTML/module reference handling so file access checks stay accurate.

### **Build, SSR, and optimizer correctness improvements**
The build pipeline picked up a long run of correctness fixes: stable chunk import-map hashing across temp directories, better worker asset retention, CSS empty-chunk handling, manifest support for worker chunks, and safer transform-meta propagation for Rolldown internals. SSR and module runner work was also substantial, including bundled SSR dev support, cleaner startup-failure teardown, more accurate side-effect tracking, and better stack traces.

### **Import resolution and platform coverage expanded**
Vite added support for Wasm source-phase imports, CSS `url()` resolution through package subpath imports, and better handling for package `imports`/subpath specifiers in the dep optimizer. Compatibility also improved with fallback behavior when WASM SIMD isn’t available, plus fixes for Bun builtin detection and native config-loader/type-only imports.

### **Performance and DX polish**
Several hot paths were trimmed: Sass is imported once per worker, Windows UNC realpath lookups are deferred, preload rewrites avoid re-tracing sourcemaps, and terser/import-analysis work is skipped when unnecessary. On the DX side, plugin hook errors were made clearer and safer, config merging was fixed for environment blocks, and `create-vite` gained Vite+, DevTools, and Solid 2 template updates.

### **Release and ecosystem updates**
The month included patch releases through 8.3.x, beta releases for 8.4, and the final 8.4.0 cut, alongside matching `create-vite` updates and dependency refreshes across core, templates, docs, and playgrounds.

### Other misc changes
- Test and fixture cleanup across dev, build, optimizer, SSR, and playground suites
- Docs clarifications for `server.fs.deny`, `<base>`, migration guidance, and sourcemap config
- Misc dependency bumps, CI/workflow updates, and release bookkeeping
