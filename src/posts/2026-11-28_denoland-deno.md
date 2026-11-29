---
date: 2026-11-28
repo: denoland/deno
size: M
title: "Deno regains tsgo flag support"
excerpt: "Deno restores the hidden --unstable-tsgo CLI path and updates a dependency set with a few targeted compatibility fixes."
commits: 2
authors: [bartlomieju]
commit_authors: {"4685539": bartlomieju, "d196f63": bartlomieju}
---

### **Restore hidden `--unstable-tsgo` support** (d196f63)
Deno now recognizes `--unstable-tsgo` again across CLI parsing, standalone binary generation, and runtime feature metadata. This reintroduces the unstable TypeScript Go integration flag and wires it through the feature/env plumbing so it behaves consistently with other unstable options.

### Other misc changes
- Dependency bump and related lockfile refresh (4685539)
- Minor compatibility cleanups in N-API helpers and desktop binary handling (4685539)
- Test/expectation updates from the dependency refresh (4685539)
