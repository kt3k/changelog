---
date: 2026-11-29
repo: denoland/deno
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: M
title: "Deno rolls back TS changes, restores tsgo flag, updates tokio"
excerpt: "A quiet week with a TypeScript rollback, restored unstable tsgo support, an inspect safety fix, and a tokio 1.54 bump."
commits: 6
---

### TypeScript and CLI behavior settle back
**Restore the forked TypeScript checker** — Deno reverted the switch to stock TypeScript and the follow-up behavior changes, rolling back the new `export =` handling and web-platform global relocation to restore prior compiler behavior.

**Restore hidden `--unstable-tsgo` support** — The unstable tsgo flag is recognized again in CLI parsing, standalone binary generation, and feature metadata, so it now behaves consistently across Deno's plumbing.

### Runtime correctness and developer ergonomics
**Fix skipped-script advice for global installs** — Global installs now propagate enough context for lifecycle-script warnings to point users at the right recovery path when scripts are skipped.

**Guard inspection of uninitialized web prototypes** — `Deno.inspect` no longer trips over bare/prototype objects for `AbortSignal`, `AbortController`, `Blob`, and `File`, avoiding illegal-invocation errors on uninitialized prototypes.

### Networking/runtime dependency update
**Tokio 1.54 update with AsyncFd API adjustments** — Deno bumped tokio and updated `uv_compat` paths to use `AsyncFd::register`, tightening fd lifetime handling for pipes, streams, and ttys. It also cleaned up TCP reset handling to use the zero-linger helper.

### Other misc changes
- Dependency refreshes and lockfile updates
- Minor N-API and desktop binary compatibility cleanups
- Test and expectation updates across the tree
