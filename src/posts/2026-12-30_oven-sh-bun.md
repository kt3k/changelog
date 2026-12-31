---
date: 2026-12-30
repo: oven-sh/bun
size: M
title: "Crypto APIs widened, string fast-paths fixed"
excerpt: "Bun broadened crypto input handling and fixed a shared-string performance regression in WebKit-backed string operations."
commits: 2
authors: [sosukesuzuki]
commit_authors: {"eb0b80c": sosukesuzuki, "1aef192": sosukesuzuki}
---

### **Crypto temp-buffer handling expanded and hardened** (eb0b80c)
Bun extended the temporary-buffer behavior from the earlier crypto work to more APIs, including `pbkdf2`, `scrypt`, `argon2`, `Bun.password`, ECDH, and structured-clone/IPc paths. The change keeps results and wire formats unchanged, but it also removes a slowdown in `postMessage` and `structuredClone` for large keyed values and updates the public typings to accept string inputs where supported.

### **Shared atom/string regressions and import typing fixed** (1aef192)
This pull upgrades the bundled WebKit revision to pick up the fix for thread-shared atom table slowdowns, where Latin-1 property names could become much slower after a 16-bit key appeared on another thread. It also cleans up a related ignored import type issue and adjusts Bun's string handling internals to match the new behavior.

### Other misc changes
- Dependency/vendor updates for WebKit and rust-argon2
- Internal allocator, URL/form encoding, and structured-clone refactors
- Expanded test coverage for crypto, IPC, ECDH, PBKDF2, and AOT string-key cases
