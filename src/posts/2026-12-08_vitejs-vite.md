---
date: 2026-12-08
repo: vitejs/vite
size: M
title: "Vite 8.4.2 ships with CLI error polish"
excerpt: "A patch release lands plus better startup error output and a Svelte template typing fix."
commits: 3
authors: [hyfdev, materwelonDhruv]
commit_authors: {"2b68154": hyfdev, "f728a5f": materwelonDhruv}
---

### **CLI startup errors now show the plugin name** (f728a5f)
Vite now formats startup/build/preview/dep-optimization errors through a shared helper so the failing plugin name appears in the CLI output above the stack trace. This should make config and build failures much faster to diagnose.

### Other misc changes
- Release v8.4.2 and update `packages/vite` version (e6dcf98)
- Type the Svelte JS mount target in `create-vite` template (2b68154)
