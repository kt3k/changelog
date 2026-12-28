---
date: 2026-12-27
repo: oven-sh/bun
size: L
title: "Rust WebCrypto lands; diff and macOS malloc speed up"
excerpt: "Bun moves WebCrypto into Rust, speeds up diffing, and makes large macOS reallocs and Workers faster."
commits: 3
authors: [Jarred-Sumner, sosukesuzuki]
commit_authors: {"43ab102": sosukesuzuki, "3d5d90a": Jarred-Sumner, "a6b2f77": Jarred-Sumner}
---

### **WebCrypto moves to Rust with safer keys and faster crypto** (43ab102)
`crypto.subtle` and `CryptoKey` were moved out of WebKit C++ into a new `bun_webcrypto` Rust crate, with the goal of memory safety and speed while still using BoringSSL for the cryptography. The implementation also tightens key handling: keys are immutable, zeroed on drop, and several now-unused WebIDL/C++ plumbing pieces were removed.

### **Bun.diff gets much faster for chars() and words()** (3d5d90a)
`Bun.diff.chars()` and `Bun.diff.words()` were reworked to search text directly instead of numbering every token up front, with a fallback path for large edit counts and a lookahead to stop early when a rewrite can’t match. The result is a substantial speedup on large inputs while preserving output, plus API/binding adjustments to return JS arrays more efficiently.

### **macOS malloc is faster for large buffers and Workers** (a6b2f77)
The allocator now uses macOS VM primitives to move large reallocations without copying, and splits growth across separate VM objects to reduce contention from page faults. That should materially improve large growing buffers and Worker-heavy workloads on macOS, with new benchmarks and allocator tests added to validate the change.

### Other misc changes
- Updated build/configuration files for the new WebCrypto crate and Rust TLS model on Windows.
- Removed obsolete dead-code lint overrides and refreshed internal developer docs.
- Added and adjusted benchmarks, fuzzing helpers, and allocator test fixtures.
