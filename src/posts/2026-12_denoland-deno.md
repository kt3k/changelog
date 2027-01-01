---
date: 2026-12-31
repo: denoland/deno
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "Security hardening, publish workflow shift, and runtime fixes"
excerpt: "December brought major security hardening, a JSR-backed publish/pack flow, and many Node/HTTP/TLS/runtime correctness fixes."
commits: 35
---

### **Publish and packaging now hand off to JSR CLI**
`deno publish` and `deno pack` were reworked to delegate the actual publishing/packing work to the external `jsr` CLI, while Deno keeps its flag handling and type-checking. This is the month’s biggest architectural shift and should make publish behavior easier to evolve independently of Deno releases.

### **Security hardening across loaders, buffers, caches, and cryptography**
A number of fixes tightened security-sensitive boundaries: source-map resolution now requires `file:` permission before reading mapped sources from disk; `node:vm` ignores user-supplied `cachedData`; the Node loader rejects non-public `node:` builtins; and WebCrypto now validates raw EC public keys on import. Deno also hardened several buffer-lifetime edges in `node:net`, TLS, and streams by pinning or revalidating backing stores instead of trusting raw pointers.

### **Runtime and Node-compat correctness improved in several hot paths**
The core runtime moved timer/immediate bookkeeping onto V8-owned backing stores, while HTTP/2 reentrancy state, HTTP parser teardown, SQLite statement lifetime, and HTTP native response handles all got safer ownership/guarding. Separate fixes corrected `node:fs.access` symlink semantics, `node:net` zero-copy writes, readable stream sink tracking, and V8 slice sizing for resizable backing stores.

### **HMR, release engineering, and platform compatibility got sturdier**
HMR was updated for V8 15.8’s lack of live-edit support, now warning once and falling back to restart. Release/build plumbing also saw targeted fixes for macOS arm64 `lzld` linking, Windows signing cache paths, quoted `deno.cmd` invocations, and CDN purge verification, plus broader CI/release support for `DENO_FULL_CI` repos.

### **Other misc changes**
- Bumped Deno to 2.9.9 and then 2.9.10, plus small dependency and URL serialization updates.
- Updated cache/lockfile key normalization for `url` 2.5.9 while preserving legacy entries.
- Raised the Rust toolchain to 1.100.1 and made related CI/build adjustments.
- Clarified the security policy language around bug bounties and vulnerability rewards.
