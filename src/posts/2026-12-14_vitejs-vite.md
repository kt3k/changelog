---
date: 2026-12-14
repo: vitejs/vite
size: M
title: "Vite patches CSS, assets, workers, and locks"
excerpt: "A release day for Vite with several bug fixes across asset handling, worker isolation, CSS sourcemaps, and stale CLI lock cleanup."
commits: 10
authors: [sapphi-red, magurotuna, btea, kaveenkumar, h-a-n-a]
commit_authors: {"c271288": sapphi-red, "3b79358": magurotuna, "0986a91": btea, "1a87545": kaveenkumar, "2931c57": sapphi-red, "60244e1": h-a-n-a}
---

### **Keep worker output isolated per build environment** (1a87545)
Vite now tracks worker output caches by environment instead of shared config, so shared plugins no longer leak worker assets between client and SSR builds. The fix closes a cross-environment correctness bug and adds a regression test for shared worker URLs.

### **Keep emitted asset query/hash postfixes in bundled dev** (60244e1)
Asset URL generation now preserves `?query` and `#hash` suffixes when emitting bundled-dev URLs, instead of dropping them in some cases. This matters for fragment/query-sensitive asset references, especially in dev/bundled-dev mode.

### **Omit generated CSS `?url` modules from sourcemaps** (2931c57)
CSS `?url` imports now return explicit sourcemaps that avoid embedding the project path in generated JS sourcemaps. That reduces noisy/leaky sourcemap output and fixes a path-privacy issue in build artifacts.

### **Clear stale CLI command locks held by inaccessible processes** (0986a91)
The command-lock logic now distinguishes `EPERM` from a truly alive process and treats inaccessible PIDs as stale unless they match the current lock record. This prevents Vite from getting stuck behind orphaned locks on systems where process probing is restricted.

### **Resolve `waitForRequestsIdle` when the server closes** (3b79358)
Server shutdown now completes pending `waitForRequestsIdle` waits, avoiding hangs during close. The change tightens server lifecycle behavior and fixes a shutdown edge case.

### **Adjust test style for parameterized suites** (c271288)
The test suite was refactored to use plain `for` loops instead of `describe.for`/`describe.each` in several SSR runtime tests. This is a consistency cleanup rather than a behavior change.

### Other misc changes
- Release/version bumps for `vite` and `create-vite`.
- Dependency updates across the repo.
- CI/workflow tweaks, including Semgrep and semantic pull request checks.
- Additional release-note and template package version updates.
