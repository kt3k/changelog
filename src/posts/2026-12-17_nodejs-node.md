---
date: 2026-12-17
repo: nodejs/node
size: L
title: "HTTP fixes, SBOM cleanup, async speedup"
excerpt: "Security-related HTTP parser fixes, an async_hooks optimization, and SBOM generation changes headline the day; mostly docs and test cleanup otherwise."
commits: 21
authors: [BethGriggs, jasnell, aduh95, magurotuna, tamird, huadeng408, mertcanaltin, nodejs-github-bot, RafaelGSS, vishalranaut, inoway46, vincentKiee, jorgejuniordev]
commit_authors: {"c4671a4": huadeng408, "b2dc2cb": nodejs-github-bot, "86e0ded": BethGriggs, "2ae0160": BethGriggs, "f8b2360": BethGriggs, "fb16509": magurotuna, "16f9554": RafaelGSS, "7883b7e": magurotuna, "fcd9b92": inoway46, "e7947ed": vincentKiee}
---

### **HTTP client stops parsing after destroyed sockets** (e7947ed)
The client now bails out if a socket is destroyed while handling 1xx responses, preventing a follow-up `response` or `upgrade` event from firing on a dead socket. This closes a correctness hole in edge cases where multiple responses arrive in the same TCP segment.

### **HTTP client request construction is faster with AbortSignal** (fb16509)
`ClientRequest` delays creating the `optsWithoutSignal` copy and avoids a `delete` that pushed objects into V8 dictionary mode. The benchmark and tests were expanded to cover signal-bearing requests, so common HTTP client paths should stay on the fast path more often.

### **async_hooks.bind() avoids redefining function length** (7883b7e)
`AsyncResource.prototype.bind()` now skips unnecessary `length` redefinitions on common wrapper shapes, avoiding a costly hidden-class downgrade in V8. The change is paired with a new benchmark and tests, and should reduce overhead for code that binds async callbacks frequently.

### **SBOM generation now treats build components as required** (f8b2360)
The SBOM tool stops modeling included build components as “optional” and instead treats them as required unless configuration flags exclude them entirely. That makes generated SBOMs better reflect what is actually in the build, and the helper API/test expectations were simplified accordingly.

### **SBOM package version detection handles compiler wrappers better** (2ae0160)
The SBOM generator now resolves ccache wrappers before attributing package versions, so build-environment compiler entries report the underlying clang or GCC package instead of ccache. This improves the accuracy of exported software inventories.

### **SBOM metadata now reads libffi version from configure.ac** (86e0ded)
The libffi SBOM entry now derives its version from `configure.ac` instead of the removed `doc/version.texi`. This keeps SBOM generation working against the current source layout.

### **HTTP pipelining preserves informational response order** (fcd9b92)
Queued final headers are now appended in a way that preserves the order of 100 Continue responses when pipelined requests mix body types. The added tests cover string, Buffer, and Uint8Array bodies to lock in the wire order.

### **Docs record the MessagePort close-event deprecation** (c4671a4)
The worker_threads docs now mark the `MessagePort` `close` event as deprecated and add the deprecation entry to the central deprecations list. This makes the API status explicit for users.

### **Docs update version metadata across several APIs** (b2dc2cb, 16f9554)
Release metadata was filled in across multiple docs as the new alpha and LTS tags were cut, including QUIC, DTLS, module, URL, and changelog files. This is mostly release bookkeeping, but it keeps the public docs aligned with the shipped versions.

### Other misc changes
- Dependency bumps in tooling lockfiles (2 commits)
- Test and CI tweaks, including shared workflow stats and fixture cleanup
- Docs updates for child_process sync stdio behavior and security release stewardship
- Small test fixes for QUIC, bound sockets, TLS CA counting, and tick-processor retry behavior
- Added a collaborator entry to the README
