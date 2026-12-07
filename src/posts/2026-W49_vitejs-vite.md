---
date: 2026-12-06
repo: vitejs/vite
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: M
title: "Config merging, scanner fixes, and Rolldown tuning land"
excerpt: "Vite improved environment config merging, broadened runtime compatibility, fixed a Svelte scanning edge case, and refined Rolldown chunking/perf."
commits: 18
---

### Config and runtime correctness improvements
**Environment-aware config merging** — `mergeConfig` now treats each `environments.*` block as its own merge root, so nested options like `input` and `assetsInclude` combine correctly instead of being overwritten at the wrong level.

**More predictable plugin resolution** — `this.resolve()` now defaults to `external: false` unless a plugin explicitly marks an id external, matching expected container behavior.

**Bun and es-module-lexer compatibility** — Vite now distinguishes Bun runtime builtins from Node builtins, and it falls back from the WASM `es-module-lexer` path when SIMD isn’t available, keeping import analysis working on more hosts.

### Build and Rolldown improvements
**Faster SSR flag propagation** — SSR option injection in build output skips a full descriptor round-trip on each transform, trimming hot-path overhead in larger builds.

**Better CSS chunking signals** — CSS modules now report declared size information when code splitting is enabled, helping Rolldown keep shared CSS where it belongs and make better chunking decisions.

### Scanner fix for Svelte snippet imports
**OptimizeDeps now follows Svelte `#snippet` exports** — the scanner correctly detects imports used inside snippet exports, preventing missed dependency crawling and optimization failures in edge cases.

### Other misc changes
- Added debug logging for lexer initialization/fallback paths and updated related tests
- Rolldown, compression, and lockfile refreshes
- Small refactors, comment cleanup, and test fixture updates
