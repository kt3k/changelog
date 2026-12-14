---
date: 2026-12-13
repo: vitejs/vite
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: M
title: "Vite hardens dev/build flows and improves diagnostics"
excerpt: "This week brought safer import maps, clearer plugin errors, bundled-dev CSS/WASM fixes, and Rolldown/build pipeline polish."
commits: 29
---

### Safer error reporting and cleanup
**Plugin and CLI errors now point to the source** — Startup, build, preview, and dep-optimization failures now show the failing plugin name in CLI output, while server hook errors keep module/file context for easier debugging.
**Preview server shuts down on startup failure** — `vite preview` now tears down cleanly if setup hooks fail or strict-port binding can’t be satisfied, avoiding half-open processes.

### Build and dev pipeline fixes
**Bundled dev gets key CSS and WASM fixes** — `*.css?url` is handled as a transform-only request so plugin transforms and sourcemaps survive, and `?init` WASM imports now watch the underlying binary for hot updates.
**Rolldown/build compatibility keeps improving** — Build now supports `chunkImportMap.include`, build sourcemaps skip native transform sourcemap work when disabled, and HTML script scanning was hardened to avoid stale regex state.
**Plugin metadata and legacy targeting are more consistent** — `resolveId` metadata now survives queried imports, and `@vitejs/plugin-legacy` now derives CSS targets from the same legacy browser list as JS.

### Security and runtime hardening
**Inline import maps are escaped safely** — Vite now serializes inline `importmap` and `systemjs-importmap` scripts with `<` escaped to `\u003c`, reducing the risk of script-tag breakouts.
**ETag generation is vendored into core** — Vite removed its runtime `etag` dependency by inlining the helper, simplifying the server’s dependency surface.

### Other misc changes
- CSS module HMR now updates correctly for composed dependencies.
- `import.meta.glob` parse errors now point at the offending argument.
- Release and version bumps landed for Vite 8.4.2 and plugin packages, plus assorted docs, tests, and dependency refreshes.
