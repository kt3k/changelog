---
date: 2026-12-23
repo: denoland/deno
size: M
title: "Release CI gets broader and safer"
excerpt: "Deno fixed Windows npm shims, hardened CDN purge verification, and extended release CI to work in opted-in full-CI repos."
commits: 3
authors: [bartlomieju]
commit_authors: {"6f5e8eb": bartlomieju, "c13732a": bartlomieju, "927d4b3": bartlomieju}
---

**Windows npm shim now handles quoted invocations** (6f5e8eb)
The generated `deno.cmd` wrapper was rewritten so `%~dp0` is resolved correctly even when the shim is invoked through a quoted PATH lookup, which is how `npx deno` behaves on newer npm versions. That should prevent broken Windows launches for package-installed Deno binaries.

**Release CDN purge now verifies eviction instead of assuming success** (c13732a)
The purge script now re-fetches each uploaded asset after purging, checking both content and cache age to confirm the edge is actually serving the fresh file. This catches cases where Cloudflare reports success for the wrong zone but nothing was evicted.

**Full-CI opt-in repos can now build and publish release artifacts** (927d4b3)
Release workflow conditions were broadened so repositories that set `DENO_FULL_CI=1` can run the release build path, including macOS signing, delta/bsdiff generation, and GitHub release publication. The workflow also adds a separate upload step for remaining release files in non-`denoland/deno` repos, making the release pipeline usable outside the main repo.

### Other misc changes
- None.
