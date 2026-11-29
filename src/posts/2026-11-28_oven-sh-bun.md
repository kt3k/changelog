---
date: 2026-11-28
repo: oven-sh/bun
size: L
title: "Bun tightens FFI and string handling"
excerpt: "A day of large refactors: safer Rust/C bindings, typed queue ownership, and smarter UTF-8 decoding to reduce copies."
commits: 5
authors: [dylan-conway, sosukesuzuki]
commit_authors: {"5ad134b": dylan-conway, "09a1f58": dylan-conway, "6a8bf92": dylan-conway, "e3bbc3f": sosukesuzuki}
---

### **Safer Rust/lsquic QUIC bindings** (5ad134b)
The QUIC bridge was heavily typed up, replacing many raw-pointer assumptions with opaque handles and safe FFI signatures between Rust and lsquic/HTTP3. That cuts unsafe usage and makes the engine, connection, stream, and context relationships clearer and harder to misuse.

### **Cross-thread queues now pass ownership explicitly** (09a1f58)
The queue API was changed to take and return owned values instead of raw pointers, with several task-scheduling paths updated to use typed batch wrappers. This is a meaningful safety refactor for Bun’s worker/install/runtime machinery because it makes lifetime and transfer semantics explicit across threads.

### **String and buffer code now uses typed helpers instead of ad hoc unsafe wrappers** (6a8bf92)
A broad refactor swapped several low-level wrappers for typed APIs, including borrowed cursors for crypto output and stronger pointer/list abstractions in allocator and parser code. This reduces unsafe surface area and should make future buffer handling and string stores less error-prone.

### **UTF-8 decoding now preserves 8-bit strings when possible** (e3bbc3f)
Bun’s string pipeline now decodes text into the narrowest representation it can: ASCII stays ASCII, and any UTF-8 that fits in Latin-1 can remain 8-bit instead of inflating to UTF-16. That affects common paths like `Buffer#toString`, `TextDecoder`, `Blob`, `Response`, `Bun.file().text()`, hashing, and WebSocket message handling, reducing copies and memory use.

### Other misc changes
- FFI cleanup and signature/documentation updates across JavaScriptCore, uWS, and QUIC code
- Static assertion added to the lsquic shim layout
- Docs/test updates for bindgen and string behavior
