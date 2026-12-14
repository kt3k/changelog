---
date: 2026-12-13
repo: oven-sh/bun
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "Bun ships PSK TLS, AOT hardening, and big safety/perf work"
excerpt: "A week of major internal hardening plus PSK TLS, AOT correctness, allocator fixes, and several hot-path performance wins."
commits: 150
---

### **Security, compatibility, and runtime behavior improved across the board**
Bun added PSK support across TLS, HTTPS, HTTP/2, and `tls.connect()`, then fixed a session-resumption bug that could bypass PSK callbacks and closed CVE-2026-143937. The week also brought broad Node-compat fixes in HTTP, sockets, fetch, `fs.watch`, `TextDecoder`, and `fs.promises`, plus a Windows VPN crash workaround and better AOT crash reporting on Windows.

### **AOT and bundling saw major correctness and product changes**
The ahead-of-time compiler got stricter and more capable: unknown flags are now rejected, several options were renamed, and AOT is being surfaced as experimental in docs. Bun also fixed multiple compiled-executable miscompilations and runtime mismatches, added keyed `Promise.allSettledKeyed`/`allKeyed`, improved metafile determinism, and taught compiled apps to follow forked entrypoints and new data-file typing flows.

### **Large internal safety refactors removed a lot of unsafe/pointer-heavy code**
A major theme of the week was replacing raw pointers and erased state with borrowed/owned values and typed callbacks across the runtime, bundler, resolver, HTTP request handling, QUIC, WebSocket, structured clone, and core web-platform primitives. That work also migrated several subsystems from C++ to Rust, including Windows resource editing, core URL/headers/forms/cookies/text-encoding code, and structured-clone-related runtime pieces.

### **Allocator and memory management got substantial fixes and a new backend**
Bun replaced mimalloc with a Rust allocator (`bun_malloc`) and then spent the rest of the week hardening it: remote frees, idle sweeping, lazy zeroing, OOM recovery, deadlock fixes, and more. In parallel, large-buffer idle pages are now released back to the system, `bun check` uses less memory, and the build picked up safer release/build behavior.

### **Performance work cut hot-path overhead in parsing, install, lint, and fetch**
Several quadratic or overly chatty paths were rewritten, including TOML parsing, sourcemap sorting, lint/format workflows, YAML scalar parsing, and AOT object/import handling. Bun also reduced event-loop starvation from chatty child processes, lowered system-call overhead on keep-alive fetches, and trimmed memory residency after large reads and TLS writes.

### **Developer tooling and build infrastructure were cleaned up**
The build no longer needs Perl for the default path, generator inputs are tracked more accurately, and configure-time writes were removed. Release tooling got safer downloads and URL fixes, Sentry notifications were restored, and CI/test stability improved with multiple flake, scheduling, and platform-specific fixes.

### **Other misc changes**
- `bun test` fixes around `done`/thenable interaction and lost errors
- `Bun.Image.jpeg()` gained `maxBytes`
- `process.stdout._handle` now supports `ref()`/`unref()`/`hasRef()`
- Docs, completions, and many regression tests were updated across the week
