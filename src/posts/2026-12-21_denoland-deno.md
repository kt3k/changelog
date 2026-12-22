---
date: 2026-12-21
repo: denoland/deno
size: L
title: "Deno hardens loaders, cache keys, and core runtime"
excerpt: "Three important fixes tighten node loader behavior, preserve cache compatibility, and make core timer state GC-safe."
commits: 4
authors: [bartlomieju]
commit_authors: {"1111866": bartlomieju, "c7d3718": bartlomieju, "07205f3": bartlomieju}
---

### **Node loader now rejects non-public `node:` builtins** (07205f3)
Resolve hooks can still return `node:` URLs, but Deno now checks that they name a real public builtin before treating them as builtins. This closes a hole where loader hooks could otherwise reach internal runtime modules that should not be user-accessible.

### **Cache and lockfile keys stay stable across `url` 2.5.9** (c7d3718)
Deno now normalizes `^` and `` ` `` in URL paths back to the pre-2.5.9 serialization when hashing cache and lockfile keys, so existing entries remain readable after the `url` crate upgrade. It also adds an exact-serialization path for cases that need to preserve the newer spelling.

### **Timer and immediate state is moved onto V8-owned backing stores** (1111866)
The core runtime now keeps tick, immediate, and timer bookkeeping in V8-managed backing stores instead of raw realm-owned buffers, with detach-key protection to avoid unsafe cross-worker transfers. This is a safety hardening change that prevents dangling-memory and lifetime issues around Node-compat timer state.

### **Other misc changes**
- HTTP native response handles were reworked to be GC-owned and idempotent, reducing raw-pointer lifetime risk.
- Added and updated tests around module provenance and the new runtime/cache behavior.
