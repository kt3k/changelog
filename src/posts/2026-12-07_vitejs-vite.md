---
date: 2026-12-07
repo: vitejs/vite
size: M
title: "Rolldown bumps and dev/runtime fixes"
excerpt: "Native transform sourcemaps are skipped when off, metadata now flows through resolveId, and several dev/runtime edge cases got fixed."
commits: 12
authors: [sapphi-red, btea, magurotuna, h-a-n-a, materwelonDhruv]
commit_authors: {"1bec96e": btea, "1aaf22b": magurotuna, "9faa0e9": sapphi-red, "5d7ea8c": sapphi-red}
---

**Skip native transform sourcemaps when build sourcemaps are disabled** (1aaf22b)
Vite now avoids asking the native transform path for sourcemaps during build when `build.sourcemap` is `false`, while still enabling them for build modes that emit maps and for dev. This reduces unnecessary work in the OXC/Rolldown pipeline and should make no-sourcemap builds a bit leaner.

**Preserve `resolveId` metadata for queried imports** (9faa0e9)
The plugin container now carries `resolveId` metadata through imports that include query strings, so later hooks can read that metadata from `getModuleInfo()`. This fixes a subtle integration gap for plugins that attach metadata during resolution.

**Reset HTML script scanning state before each scan** (1bec96e)
The optimizer scanner now resets `scriptRE.lastIndex` before matching scripts in HTML. That prevents stale regex state from causing missed matches across scans.

**Improve CSS module HMR for composed dependencies** (5d7ea8c)
A new playground test covers HMR updates when a CSS module composes from another file, and the demo app now updates those composed classes reactively. This closes a long-standing hot-reload gap for composed CSS dependencies.

### Other misc changes
- Rolldown-related dependency updates across the repo (including `rolldown`, `rolldown-plugin-dts`, and `tsdown`) and lockfile refreshes.
- Test refactors to use `for` loops consistently instead of `test.for`/`test.each`.
- Docs tweaks for GitHub Pages version pinning and `fs.allow` wording.
- Minor dependency bump for `minimatch`.
- Small doc/comment/link and test housekeeping changes.
