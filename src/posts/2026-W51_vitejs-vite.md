---
date: 2026-12-20
repo: vitejs/vite
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: M
title: "Vite hardens dev/build correctness across assets, HMR, and watch mode"
excerpt: "This week focused on fixing edge cases in asset URLs, CSS/HMR, glob invalidation, sourcemaps, and watch cleanup, plus a build perf win."
commits: 34
---

### **Dev-server correctness tightened across assets, CSS, and workers**
Vite fixed several subtle URL and module-handling bugs in dev and bundled-dev mode: asset URLs now preserve `?query`/`#hash` suffixes, stylesheet HMR keeps bare query flags like `lang.scss`, and worker output caches are isolated per build environment so client and SSR assets don’t leak into each other. Imported assets in bundled mode are also watched properly, so edits now invalidate as expected.

### **Sourcemaps and diagnostics got cleaner**
This week improved both sourcemap fidelity and debugging output. CSS `?url` modules now avoid leaking project paths into generated sourcemaps, dev sourcemap ignore lists are written to the standardized `ignoreList` field as well as `x_google_ignoreList`, and worker plus `/public` import errors now report better positions for editor overlays and tooling.

### **HMR, glob invalidation, and module loading were made more robust**
Bundled-dev HMR now handles fallback pages more reliably, `import.meta.glob` state is cleared per environment instead of globally, and `this.load()` now preserves `moduleType` when passed into `transform`, which helps downstream plugins route loaded modules correctly. A small but important server shutdown fix also resolves pending `waitForRequestsIdle` calls when the server closes.

### **Build and watch mode behavior was hardened**
HTML build work removed an O(n²) entry-chunk lookup pattern, improving scaling on larger builds. Watch mode now guarantees `closeBundle` runs even if output hooks fail, preventing cleanup from being skipped on broken rebuilds. The repository also picked up stronger build assertions around CSS output references to catch regressions earlier.

### Other misc changes
- Vite 8.4.4 release/version bumps and changelog updates
- Dependency and Renovate config updates
- CI/workflow tweaks and test refactors/coverage updates
- Minor workspace cleanup and test-style consistency fixes
