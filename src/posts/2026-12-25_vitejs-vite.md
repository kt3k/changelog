---
date: 2026-12-25
repo: vitejs/vite
size: S
title: "Vite docs on replacing chunk-size option"
excerpt: "Added migration guidance for replacing removed `experimentalMinChunkSize` with Rolldown chunk-splitting settings and caveats."
commits: 1
authors: [hyfdev]
commit_authors: {"744c1c3": hyfdev}
---

### Other misc changes
- Docs update: explain how to migrate off `build.rollupOptions.output.experimentalMinChunkSize` and what to use instead, including `codeSplitting.inlineChunks` and common edge cases (744c1c3).
