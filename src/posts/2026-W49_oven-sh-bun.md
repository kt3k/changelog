---
date: 2026-12-06
repo: oven-sh/bun
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "Bun overhauls build, archives, and cross-platform runtime behavior"
excerpt: "Major build-system removal, expanded archive support, plus DNS, TLS, Windows, and AOT reliability fixes landed this week."
commits: 104
---

### **Build pipeline sheds Ninja and goes native**
Bun’s build system stopped generating `build.ninja` and now executes its own dependency graph and build log directly. That’s a foundational rewrite that changes scheduling and up-to-date checks, and it also removes the old `--aot=off` path as Bun standardizes on always shipping the AOT compiler.

### **Archive support grows from tar to full ZIP interoperability**
`Bun.Archive` gained zip create/extract support, then quickly expanded to handle encrypted ZIPs, legacy filename encodings, and more precise extraction semantics. The API now covers ZipCrypto and WinZip AES passwords, restores mtimes, and aligns tar/zip extraction behavior more closely for build and packaging tools.

### **DNS, networking, and TLS move closer to Node parity**
`node:dns` picked up Node.js 26 parity with new records and stricter behavior, while connection handling adopted Happy Eyeballs dialing across fetch, WebSocket, SQL, Redis, S3, and install flows. TLS also got important compatibility fixes, including smarter certificate selection and default ML-DSA verification support.

### **Windows, AOT, and worker reliability got a broad round of fixes**
The week included multiple Windows-specific fixes for stdin, IPC races, console input, and file path handling, plus AOT startup/runtime stability work for Linux and Windows. Worker startup now surfaces loop-creation failures as errors instead of killing the process, and test isolation bugs were fixed so module graph state no longer leaks between runs.

### **Performance and correctness work landed across hot paths**
Install, fetch, stream, crypto, sourcemap, diff, and text decoding paths were tuned to reduce allocations and avoid pathological spinning or unreachable searches. Bun also tightened compiled-module and Blob/FFI ownership flows, reducing unsafe pointer handling across core runtime code.

### **Other misc changes**
- `bun build --library` replaces `bun compile --library`
- `bun pm diff` now detects invisible/control characters and got formatting/sourcemap improvements
- CSS minification was corrected for color mixing, hue interpolation, and `color-scheme`
- CI, docs, and test suites saw a large batch of stability and maintenance updates
