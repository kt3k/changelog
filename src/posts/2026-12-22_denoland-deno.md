---
date: 2026-12-22
repo: denoland/deno
size: L
title: "Security fixes plus CI opt-in support"
excerpt: "Two Node.js security fixes landed alongside CI changes to let repos opt into the full build set."
commits: 5
authors: [bartlomieju, denobot, berniemackie97]
commit_authors: {"3979279": berniemackie97, "1032d5c": bartlomieju, "16077ad": bartlomieju}
---

**Ignore user-supplied `cachedData` in `node:vm`** (16077ad)
`vm.Script` and `vm.compileFunction` now refuse to consume caller-provided code cache and always report it as rejected. This closes off a dangerous trust boundary with V8 bytecode caches, where malformed cached data could corrupt memory or weaken the sandbox.

**Fix HTTP parser reuse during teardown** (3979279)
The llhttp binding now marks parsers as being freed and suppresses callbacks while teardown is in progress. That prevents freed parser state from continuing to deliver pipelined requests, which fixes a correctness bug that could surface as request mix-ups or crashes.

**Preserve user buffer windows for resizable ArrayBuffers** (1032d5c)
The Node stream/tls read path now revalidates the registered `Uint8Array` window against the live backing store instead of caching a raw pointer. This keeps reads safe when the buffer is detached or resized, and adds coverage for both net and TLS `onread` cases.

### Other misc changes
- CI workflows updated to let repositories opt into the full CI build set and to gate some jobs on a `DENO_FULL_CI` repo variable.
- Release/version bump for 2.9.10.
- Cargo publish workflow restricted to the main `denoland/deno` repository.
