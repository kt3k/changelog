---
date: 2026-11-29
repo: oven-sh/bun
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "Bun leans hard into safety, diffing, and Redis reliability"
excerpt: "Major safety refactors, faster/stricter diff APIs, and a wave of Redis, fetch, and runtime correctness fixes landed this week."
commits: 52
---

### **Big safety refactors reshape core bindings and ownership**
Bun spent the week aggressively reducing unsafe surface area across runtime internals. The JSC opaque-handle layer was hardened, socket handles now carry explicit lifetimes instead of being treated like copyable raw pointers, queued tasks and cross-thread queues now own their payloads, and QUIC/SSL bindings were retyped to avoid unsafe pointer fabrication. Together, these changes make core FFI and event-loop code significantly harder to misuse and more maintainable.

### **Diffing became faster, stricter, and more capable**
`Bun.diff` got a notable upgrade: it now supports `ignoreCase`, `ignoreWhitespace`, and `stripTrailingCr`, handles mixed Latin-1/UTF-16 inputs directly, and improved word-diff behavior for non-Latin scripts. Patch application was also tightened so ambiguous or malformed cases now fail more predictably instead of silently doing the wrong thing. In parallel, `util.diff` was decoupled onto its own binding, reducing coupling with Bun’s public diff API.

### **Redis received a broad correctness and API pass**
Redis was one of the biggest functional focus areas. Bun added buffer-mode replies for binary data, improved TLS verification with `checkServerIdentity`, preserved selected databases across reconnects, and fixed several reconnect and pipelining edge cases. URL/env parsing was tightened, refused DB selections now fail correctly, and argument handling became safer and more flexible. The client also gained `increx()`, while older `getBuffer()` usage is being deprecated in favor of `{ buffer: true }`.

### **Networking, fetch, and IO semantics were corrected**
Several runtime paths saw important reliability fixes. `fetch()` now accepts truncated compressed bodies when the HTTP message ends normally, IPC handle delivery and channel re-entry were hardened, and the request parser plus WebSocket server were moved from C++ into Rust. Bun’s file and descriptor IO also got fixes for broken pipes, silent pipe reads, append behavior, and canceled reads, alongside a broader rewrite of fd-waiting machinery.

### **AOT, parser, and build behavior got correctness fixes**
The parser/AST was refactored to distinguish syntax from semantics more cleanly, which touches lowering, printing, and compiler paths. The `--aot` pipeline picked up fixes for wrong answers, missing loads, and module-resolution edge cases. Build trimming was also corrected for ELF/Mach-O end-label handling, and React Compiler bundling preserved namespace-member bindings more accurately.

### **String handling and text decoding got more memory-efficient**
Bun improved its text pipeline so UTF-8 decoding preserves 8-bit strings when possible, keeping ASCII and Latin-1 data narrow instead of inflating to UTF-16. That benefits common paths like `Buffer#toString`, `TextDecoder`, `Blob`, `Response`, file reads, hashing, and WebSocket message handling, with lower copy and memory overhead.

### Other misc changes
- DNS and RNG no longer panic when the OS cannot provide entropy
- macOS/Windows socket and IPC fixes
- ICU bidi APIs added
- Diagnostics channel compatibility bumped
- Windows path regressions fixed across bundler, shell, install, and glob logic
- Docs, tests, and dependency refreshes across diff, Redis, compiler, and runtime code
