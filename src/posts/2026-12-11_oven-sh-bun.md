---
date: 2026-12-11
repo: oven-sh/bun
size: L
title: "Bun lands PSK TLS and major AOT fixes"
excerpt: "TLS PSK support arrives, Rust web APIs keep moving, and several AOT compiler bugs and crashes are fixed."
commits: 9
authors: [sosukesuzuki, dylan-conway, Jarred-Sumner]
commit_authors: {"adfa89a": dylan-conway, "432a617": dylan-conway, "11f320e": Jarred-Sumner, "a3a0123": sosukesuzuki, "daa0f7e": sosukesuzuki, "ed52768": sosukesuzuki, "14ee338": sosukesuzuki, "ba308b8": sosukesuzuki, "a17abd0": sosukesuzuki}
---

### **TLS gains PSK support across connect, servers, HTTPS, and HTTP/2** (adfa89a)
Bun now exposes `pskCallback` and `pskIdentityHint` on `tls.connect()`, `TLSSocket`, `tls.Server`, `https`, and `http2`, fixing PSK-only connections that previously failed with `NO_CIPHERS_AVAILABLE`. The implementation wires PSK callbacks into BoringSSL and limits the feature to TLS 1.2, which brings Bun closer to Node’s TLS compatibility.

### **Core web platform types move from C++ to Rust** (432a617)
A large chunk of Bun’s URL/headers/forms/cookies/MIME/text encoding stack was ported from C++ into Rust, including the code built on top of those primitives. This is a major internal refactor that should make the web-core layer easier to evolve and maintain, while also updating the project docs to reflect the new architecture.

### **AOT compiler and runtime behavior get a broad correctness pass** (11f320e, daa0f7e, ed52768, 14ee338, ba308b8, a17abd0, a3a0123)
Multiple commits fixed compiled-executable and `bun check` correctness issues: AOT module loading, front-end rewrites, direct `eval`, `Function.prototype.toString()`, invalid computed keys, and several compiler crashes on valid programs. These fixes matter because they close gaps where `bun build --compile --aot` could silently change behavior, abort, or emit broken source text.

### Other misc changes
- Updated WebKit AOT engine snapshot and added more module-mock parity tests.
- Docs and compatibility notes updated for the new TLS PSK behavior.
- BoringSSL pin and cipher-table maintenance, plus assorted build/test adjustments.
