---
date: 2026-12-04
repo: denoland/deno
size: L
title: "Security and memory-safety fixes land"
excerpt: "Deno patches a node:net UAF risk and blocks source maps from reading local files across schemes."
commits: 2
authors: [bartlomieju]
commit_authors: {"2353841": bartlomieju, "d231607": bartlomieju}
---

**Fix node:net onread buffers against detached backing stores** (2353841)
The `onread.buffer` path now pins the `ArrayBuffer` backing store with `SharedRef<BackingStore>` instead of relying only on the `Uint8Array` view, closing a use-after-free window if the buffer is detached after registration. It also rejects user-resizable buffers, since a resize could move the data pointer behind libuv's back.

**Require read permission before resolving source maps to disk** (d231607)
Source-map resolution now refuses to map non-`file:` modules to arbitrary local `file:` sources, preventing stack traces from causing source-line reads on disk without permission. This blocks a data/remote-to-file leak path while preserving normal same-scheme `file:` source maps.

### Other misc changes
- Added regression tests for detached/resizable node:net onread buffers.
- Added regression tests for cross-scheme source-map leakage prevention.
