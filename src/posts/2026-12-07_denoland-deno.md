---
date: 2026-12-07
repo: denoland/deno
size: M
title: "Deno ships 2.9.9 with a trio of fixes"
excerpt: "Release bump plus fixes for node fs access, V8 slice sizing, and zero-copy node:net writes."
commits: 5
authors: [bartlomieju, denobot, shaanmajid, bunnysayzz]
commit_authors: {"093d4e3": denobot, "e64b21e": bunnysayzz, "2f969c6": bartlomieju, "ab06e8c": bartlomieju}
---

### **Deno 2.9.9 release bump** (093d4e3)
Version metadata, release notes, and CI cache keys were updated for 2.9.9. This is mostly release plumbing, but it marks a new published version and touches a broad set of manifests/workflows.

### **Fix node:net zero-copy writes to retain backing stores** (ab06e8c)
The node stream write path now holds a strong reference to off-heap backing stores when it queues zero-copy writes, preventing detached buffers from being reused or freed while an async write is still in flight. It also falls back to owned copies for on-stack or resizable buffers, closing a subtle memory-safety/leak issue in `node:net`.

### **Make node/fs.access follow symlinks and real file perms** (e64b21e)
`access()`/`accessSync()` now use `stat` instead of `lstat`, so they check the target file rather than the symlink itself. The permission check was refactored into a helper and tests were added to cover symlink behavior, which fixes incorrect `access` results for linked paths.

### **Use backing-store byte length in V8Slice** (2f969c6)
`serde_v8` now measures `V8Slice` bounds from the backing store's byte length instead of the `Deref` slice length. This fixes incorrect length calculations for resizable backing stores, where the slice view can be empty even though the underlying storage is still valid.

### Other misc changes
- rustls dependency bump (1 commit)
