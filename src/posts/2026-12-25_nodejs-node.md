---
date: 2026-12-25
repo: nodejs/node
size: L
title: "File API lands; module resolution gets faster"
excerpt: "Node adds experimental File API globals, while ESM/package resolution and TLS hostname checks get important correctness and performance fixes."
commits: 6
authors: [gurgunday, Trott, rozzilla, vansharora21, avivkeller, magurotuna]
commit_authors: {"bc19bdb": gurgunday, "8c0cfde": Trott, "cdaf496": rozzilla, "bae9220": vansharora21, "4ae6d8e": avivkeller, "823f0b7": magurotuna}
---

### **Experimental File API globals added** (4ae6d8e)
Node.js now exposes `FileReader`, `FileReaderSync`, and `ProgressEvent` behind `--experimental-fileapi`, with docs, CLI wiring, WPT status updates, and native/runtime support across blobs, file-backed blobs, and workers. This is a substantial new surface area for web-compatible file handling in Node.

### **Package/ESM resolution avoids unnecessary parsing and work** (bc19bdb)
Package JSON loading now preserves lazy `imports`/`exports` getters by mutating the deserialized object in place instead of spreading it, avoiding eager `JSON.parse()`-style work on every read. The resolver also skips a realpath-to-file-URL conversion when it is not needed and avoids touching `exports` for bare imports of non-matching packages, reducing overhead in common module resolution paths.

### **TLS server identity check no longer depends on mutable `push()`** (cdaf496)
`checkServerIdentity()` and its alt-name splitter now append to private arrays by index instead of calling `.push()`, closing off a way for user code to alter hostname verification by monkey-patching `Array.prototype.push`. The added test covers an escaped DNS alt name following an unescaped one, which strengthens coverage for a tricky parsing path.

### Other misc changes
- Comment typo fix in tick-processor test (8c0cfde)
- Buffer docs example formatting fix (bae9220)
- Stream comments updated to reflect current `AsyncResource.bind()` tradeoffs (823f0b7)
