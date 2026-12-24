---
date: 2026-12-23
repo: oven-sh/bun
size: L
title: "Crypto, router, fetch and vm fixes"
excerpt: "Performance wins for hashing/base64/string decoding, plus fixes for filesystem router reloads, macOS fetch aborts, and node:vm regressions."
commits: 6
authors: [alii, sosukesuzuki, Jarred-Sumner]
commit_authors: {"f4d77ac": alii, "0b79284": alii, "5a48665": alii, "df848a5": Jarred-Sumner, "c226756": sosukesuzuki, "7e1bb9c": sosukesuzuki}
---

### **Bun.CryptoHasher gets faster small-input hashing** (f4d77ac)
Small hashes now avoid extra BoringSSL error-queue work, tightening the hot path for `hash()`, `update()`, `digest()`, `copy()`, and HMAC operations. The added tests also verify the error queue is left in the expected state after these APIs run.

### **FileSystemRouter reloads folders more efficiently and safely** (0b79284)
Reloading now reads each folder once instead of revisiting it, which should cut redundant filesystem work during router refreshes. The resolver also gained cycle detection for chained `tsconfig` extends, preventing pathological config loops from being treated as loadable.

### **Base64, URL, and stream-path hot paths get faster** (5a48665)
This broad optimization pass speeds up forgiving base64 decode/write paths, URL setters, and several stream reader operations. It also includes a number of targeted correctness and performance adjustments in string handling and related tests.

### **`fetch()` aborts close sockets with RST sooner on macOS** (df848a5)
Aborting a fully-sent request body on macOS now forces the reset to follow the FIN much sooner, instead of waiting for the kernel’s default timeout. That matters for load balancers and other peers that ignore half-closed connections until they see an RST.

### **`node:vm` import() and stack traces are fixed** (c226756)
This fixes regressions in `node:vm` with `microtaskMode: "afterEvaluate"`, including caught `import()` failures no longer terminating the process and broken importer cycles no longer throwing `ReferenceError`. It also improves error-stack behavior so native-created errors and VM failures line up more closely with Node/V8 expectations.

### **`StringDecoder` is ported to safe Rust and sped up** (7e1bb9c)
`StringDecoder` moves out of C++ into safe Rust, removing a large native implementation while preserving output behavior. The new code is faster on chunked inputs, especially for non-ASCII and invalid-byte cases, and the benchmark suite was expanded to cover those scenarios.

### Other misc changes
- Docs update for bindgen `call` behavior
- Minor internal routing/config refactors
- Benchmark and test expansions across crypto, fetch, streams, URL, and SQL
- Dependency/build metadata tweaks
