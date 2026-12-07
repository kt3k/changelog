---
date: 2026-12-06
repo: nodejs/node
size: M
title: "Node tightens internals, docs, and streaming safety"
excerpt: "A few runtime deprecations landed alongside Buffer/stream safety fixes and dependency updates, including llhttp and undici."
commits: 11
authors: [nodejs-github-bot, jasnell, cleissonom, vedchaudhari, araujogui, MikeMcC399, mcollina]
commit_authors: {"609ac80": jasnell, "61982a6": nodejs-github-bot, "3a234fe": vedchaudhari, "f2eea74": nodejs-github-bot, "31e9dc0": araujogui, "f35c0cd": mcollina}
---

### **Buffer writes now reject immutable ArrayBuffers** (3a234fe)
`Buffer.write()` and related string-write paths now throw `ERR_INVALID_ARG_VALUE` when the backing ArrayBuffer is immutable. This closes a correctness hole where writes could silently mutate or corrupt data that should be read-only.

### **Pending stream writes retain Buffer backing stores** (31e9dc0)
Node now keeps Buffer-backed ArrayBuffers alive until async writes complete, preventing detached memory from being reused while data is still in flight. This is a security and data-integrity fix for `WriteBuffer()`/`Writev()` paths that previously held raw pointers without retaining the underlying storage.

### **`fs.Stats` constructor is now end-of-life** (609ac80)
Calling `fs.Stats()` or `new fs.Stats()` now throws `ERR_ILLEGAL_CONSTRUCTOR` instead of only warning. The constructor stays exported for `instanceof` checks, but stats objects are now strictly created internally.

### **Piping to emitters without `prependListener` is deprecated** (f35c0cd)
Node adds a runtime deprecation for the legacy stream piping fallback that manually edits `_events` on emitters without `prependListener`. This is a migration warning ahead of removing compatibility code that only exists for very old emitter implementations.

### **llhttp upgraded to 9.5.0 with SSE4.2 dispatch** (f2eea74)
The bundled HTTP parser was updated and now conditionally builds a second x86-64 parser instantiation with SSE4.2 enabled. On supported builds, llhttp can dispatch to the faster path at runtime, improving HTTP parsing performance.

### **Undici updated to 8.14.1** (61982a6)
Node pulled in a newer undici snapshot, bringing upstream client/fetch/cache behavior changes and documentation updates. This can affect HTTP client internals and web platform fetch semantics.

### Other misc changes
- Updated corepack to 0.37.0
- Documentation clarifications for `StringDecoder.end()` and TLS post-quantum key exchange
- Contributing doc tweak for first-time contributors
- Updated a dev dependency in `/tools/eslint`
