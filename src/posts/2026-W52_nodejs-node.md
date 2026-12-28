---
date: 2026-12-27
repo: nodejs/node
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "Node hardens QUIC, adds cache control, and graduates APIs"
excerpt: "QUIC security hardening, new module cache eviction, File API globals, and API graduations headline a busy week."
commits: 108
---

### **QUIC and networking get a major security hardening pass**
Node spent the week tightening QUIC and related transport behavior: safer default address validation and rate limiting, stronger anti-spoofing/reflection defenses, keyed hashing for peer-controlled state, and multiple re-entrancy/use-after-free fixes in callbacks, packet lifecycle, and HTTP/3 handling. Nearby fixes also improved HTTP upgrade parsing, HTTP/2 push/error handling, HTTPS proxy SNI, stream timeout cleanup, and a TLS hostname-verification hardening against monkey-patched array methods.

### **Module and runtime control gains new public APIs**
A new experimental `module.clearCache(specifier, options)` lets users evict CJS and ESM resolution/load caches, including parent-based resolution and import-attribute-aware cases. The week also added experimental File API globals (`FileReader`, `FileReaderSync`, `ProgressEvent`), a new `test:config` event for test runner reporters, and a repeat mode for test execution via `test()`, `it()`, `suite()`, `describe()`, `run()`, and a CLI flag.

### **Crypto, hashing, and validation APIs expand**
Node added `zlib.crc64nvme()` for CRC-64/NVME checksums, new non-crypto hash helpers in `buffer.rapidHash()`, `buffer.sipHash13()`, and `buffer.sipHash24()`, and stricter crypto validation around OCB/SIV tag handling, unsupported hash algorithms, and WebCrypto `supports()` parameter checking. DTLS 1.3 PSK handling also gained hash binding support and less callback churn.

### **Stability and correctness fixes across core subsystems**
Several long-standing edge cases were fixed in streams, EventTarget dispatch, sparse-array deep equality, child-process advanced serialization, Readline/REPL bracketed paste, and permission/FS sandbox handling. Performance-oriented work also landed in package/ESM resolution, `TextEncoder.encode()` for short strings, and zlib CRC32/SIMD and build configuration.

### **API graduations and behavior changes**
`navigator` and `URLPattern` graduated to stable, with `--no-global-navigator` added as the supported opt-out. Other APIs such as `process.execve`, `util.getCallSites`, and `util.diff` were marked stable, and the REPL gained support for suppressing built-in default commands.

### Other misc changes
- More complete SBOM dependency recording and assorted docs/tooling updates
- Stale-PR automation was reworked to ignore non-human updates
- Various test, fixture, and dependency refreshes across crypto, WebCrypto, URLPattern, zlib, and CI
