---
date: 2026-12-15
repo: vitejs/vite
size: L
title: "Vite 8.4.4 ships HMR and sourcemap fixes"
excerpt: "A release day with bundled-dev fallback cleanup, asset watching, better error positions, and a few sourcemap and glob fixes."
commits: 10
authors: [btea, h-a-n-a, aaronanish-t, Nic-Polumeyv]
commit_authors: {"14b916a": h-a-n-a, "82f8375": aaronanish-t, "6a8f984": btea, "bd5e13e": btea}
---

**Bundled dev fallback handling is hardened** (14b916a)
The bundled-dev client/server HMR flow now distinguishes fallback pages explicitly, so reloads and patch URLs are routed correctly without racing or resetting active runner requests. This reduces flakiness around the bundling fallback page and makes HMR behavior more reliable in bundled dev mode.

**Imported assets now get watched in bundled mode** (82f8375)
Asset imports register their underlying files with the watcher, so editing an imported asset can finally trigger updates instead of going stale. The playground coverage shows this working for `?url` imports as well as regular imported assets.

**Worker and `/public` import errors now point to the right source location** (6a8f984)
Vite now reports parse and validation errors for worker options with precise positions, and `/public` import errors are emitted through the plugin context with a `pos` value. That makes these diagnostics much easier to act on in editors and overlays.

**Dev sourcemap ignore lists now populate the standardized field too** (bd5e13e)
The server sourcemap helper now writes matched entries to both `ignoreList` and the older `x_google_ignoreList`, avoiding cases where Chrome prefers the empty standardized field. This fixes dev sourcemap filtering for users relying on `server.sourcemapIgnoreList`.

### Other misc changes
- Rolldown-related dependency bumps and bundled-dev build config updates (2 commits)
- Native import glob sourcemap fix in dev
- HTML pre-transform refactor to use `environment.warmupRequest`
- Wasm HMR/import-source test coverage
- Release/changelog version bump to 8.4.4
