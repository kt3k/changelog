---
date: 2026-12-18
repo: nodejs/node
size: L
title: "Node updates: V8, DNS, VFS and ESM improve"
excerpt: "A V8 upgrade lands with ABI updates, plus fixes for DNS local binding, deferred ESM imports, ZIP VFS indexing, and more."
commits: 28
authors: [joyeecheung, legendecas, aduh95, Hakaou, Marti2203, archidoge0, deepak1556, islandryu, ShogunPanda, bmuenzenmeyer, nigrosimone, MayaLekova, avivkeller, charpeni]
commit_authors: {"dfa540c": Hakaou, "d3b2532": Marti2203, "f5bf690": ShogunPanda, "735aee6": MayaLekova, "a8fb785": avivkeller}
---

### **V8 serialization now preserves immutable ArrayBuffers** (dfa540c)
`v8.serialize()` now round-trips views over immutable `ArrayBuffer`s as immutable on deserialize, instead of silently making them mutable. It also rejects views over only part of an immutable buffer, nudging users toward `sliceToImmutable()` for safe cloning.

### **DNS local-address validation no longer leaves partial state behind** (d3b2532)
`resolver.setLocalAddress()` now validates both addresses before applying either one to the c-ares channel. That fixes a bug where a rejected second argument could still leave the first address active for later queries.

### **`process.entrypoint` is now exposed to userland** (a8fb785)
Node gains a new `process.entrypoint` property that reports the entry URL Node started with and is inherited by worker threads. This gives apps a stable way to inspect how execution was launched, including `undefined` for REPL-style starts.

### **Deferred ESM imports now cover dynamic modules** (735aee6)
The module loader now threads evaluation phase information through ESM execution so deferred imports work in more cases, including dynamic modules. This expands support for the TC39 defer-import proposal and fixes behavior in module graphs that mix deferred and regular execution.

### **ZIP-backed VFS lookups now index directories** (f5bf690)
ZIP provider directory checks now cache discovered directory prefixes instead of rescanning every archive entry on each lookup. That should materially improve `exists()`/`existsSync()` performance on large archives and keep the cache coherent across archive mutations.

### Other misc changes
- Node/V8 upgrade and ABI/module version bump
- Build and toolchain fixes for V8, gyp-next, OpenSSL, and Rust crates
- V8 cherry-picks for sandbox, snapshot, and compiler compatibility fixes
- QUIC HTTP/3 error-code handling fix
- Test runner name-filter tweak
- Minor doc and internal refactors
