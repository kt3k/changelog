---
date: 2026-12-16
repo: nodejs/node
size: L
title: "Streams iter lands major spec upgrades"
excerpt: "Node’s iterable streams got broad new semantics: abort/return/throw handling, buffer normalization, writer signals, and a new duplex abort API."
commits: 51
authors: [jasnell, Ethan-Arrowood, aduh95, avivkeller, IlyasShabi, mcollina, legendecas, fatihguzeldev]
commit_authors: {"4326271": jasnell, "79d1578": IlyasShabi, "313ef3d": mcollina, "fa9ffbc": jasnell, "c016b3a": jasnell, "939e265": jasnell, "990cca2": jasnell, "76558fe": jasnell, "f3a8fcf": jasnell, "08c407a": jasnell, "f87829f": jasnell, "5629ea8": jasnell, "8a21f14": jasnell, "cdf88d6": jasnell, "cdcd102": jasnell, "7db9981": jasnell, "aac7b3c": jasnell, "123c5b7": jasnell, "f08a84a": jasnell, "9d1c282": jasnell, "40b87aa": jasnell, "fb1ff6f": jasnell, "fee9521": jasnell, "263ef4c": jasnell}
---

### **Iterable streams get a major semantics overhaul** (990cca2, c016b3a, 939e265, 76558fe, f3a8fcf, 08c407a, f87829f, 5629ea8, 8a21f14, 4326271, cdf88d6, cdcd102, 7db9981, aac7b3c, 123c5b7, f08a84a, 9d1c282, 40b87aa, fb1ff6f, fee9521, 263ef4c)
Node’s `stream/iter` implementation picked up a large set of spec-alignment changes: `return()`/`throw()` now have well-defined ordering and cancellation behavior, abort signals are checked earlier, transforms normalize output like `from()`, and writers now support buffer sources, lazy abort signals, and better error propagation. These changes also add new APIs like `broadcastFrom()` and `channel.abort()`, and tighten edge cases around cancellation, pending reads, and writer failure reasons.

### **Byte-stream handling now copies shared/resizable memory** (cdf88d6, 79d1578)
`from()` and related normalization paths now copy data backed by `SharedArrayBuffer` or resizable `ArrayBuffer`s instead of exposing mutable shared memory directly. The day also adds fast-path handling for on-heap `ArrayBufferView`s so they can be consumed without unnecessary materialization.

### **HTTP/2 compat responses now expose closed/destroyed state** (313ef3d)
`Http2ServerResponse` now reports `closed` and `destroyed`, which fixes `stream.finished()` not firing for already-closed responses. That prevents resource leaks in cases where an HTTP/2 stream is reset before the handler completes.

### **QUIC stream writers now follow the drain protocol** (fa9ffbc)
The QUIC writer’s drainable protocol was corrected so it returns the right promise/value shape while capacity exists and settles pending drain waiters correctly on `end()`. This makes QUIC writers behave consistently with the iterable-stream drain protocol and avoids hangs or incorrect completion states.

### Other misc changes
- Replaced `clang-format` tooling with `clang-format-node` and reformatted builtin lists.
- Fixed flaky permission tests.
- Auto-close automated account PRs in stale workflow.
- Several crypto cleanup/refactor commits and build/doc dependency bumps.
