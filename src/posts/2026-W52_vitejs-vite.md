---
date: 2026-12-27
repo: vitejs/vite
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Import attributes and bundled-dev HMR headline Vite’s holiday week"
excerpt: "A feature-heavy week: import attributes, renderBuiltUrl, CSS module named exports, plus HMR, resolution, and security hardening."
commits: 64
---

### Major new capabilities land
**Import attributes across the stack** — Experimental import attributes now work through dev, build, optimize-deps, `import.meta.glob`, and dynamic imports, with built-in support for `text` and `bytes` loaders and broader handling for CSS, assets, workers, and JSON-style paths.

**`renderBuiltUrl` becomes a first-class build hook** — Build output now supports `renderBuiltUrl` directly, with matching docs and legacy-plugin integration, plus fixes around preload URLs and hashed chunk placeholders.

**CSS modules can export keyword class names** — Named CSS module exports now work even when class names collide with JS keywords, making named imports more ergonomic.

### Dev server, HMR, and runtime correctness
**Bundled-dev reconnects are more resilient** — Late-connecting pages now recover missed updates or errors instead of losing HMR state, and the bundled-dev protocol was simplified to rely on connection/state messages rather than client IDs.

**Dev transforms and sourcemaps got better** — Oxc helper imports now work for script-like files in dev, and dynamic import vars now emit sourcemaps outside build mode too.

**Overlay and legacy runtime improvements** — The error overlay gained a copy-error button, while the legacy loader now hardens element lookup to avoid DOM clobbering attacks.

### Resolution, assets, and platform fixes
**Asset URL handling is more context-aware** — URL caching and inlining decisions now account for request context, preventing incorrect reuse and fixing entry-asset emission/inlining edge cases.

**Windows and package resolution fixes** — Same-directory CSS rebasing now works correctly on Windows, package entries mapped to `false` in `browser` fields resolve as externals, and Windows 8.3 short-name junction targets are covered by new resolution tests.

**WASM and build edge cases** — Reserved WASM export names like `arguments`, `await`, and `eval` are now handled safely, build hook injection was optimized, and license scanning no longer mistakes directories for license files.

### Release and maintenance
**Release and dependency updates** — The week includes the `v8.5.0-beta.0` cut, patch releases for `vite`, `create-vite`, and `plugin-legacy`, TypeScript 7.1 updates, and assorted dependency and workspace maintenance.

### Other misc changes
- Docs update for migrating off `experimentalMinChunkSize`
- Manifest key and SSR preload fixes
- `preview.allowedHosts` merging fix
- Minor test stabilization, changelog updates, and internal refactors
