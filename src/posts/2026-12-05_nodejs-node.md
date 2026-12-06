---
date: 2026-12-05
repo: nodejs/node
size: M
title: "TLS groups API lands; fs perms cleaned up"
excerpt: "Node adds TLS group introspection and a CLI knob, removes fs permission fallbacks, and fixes Windows stack traces plus misc docs/tests."
commits: 9
authors: [jasnell, avivkeller, legendecas, lightning4747, IlyasShabi, christianaurichzm]
commit_authors: {"f9e0031": avivkeller, "d01a5bc": legendecas, "b4e1e7a": jasnell, "d5943f5": jasnell}
---

### **TLS exposes supported key-exchange groups** (b4e1e7a)
Node now has `tls.getGroups()`, returning the TLS groups available for `ecdhCurve` and `tls.DEFAULT_ECDH_CURVE`. It’s wired through OpenSSL support in C++ and will throw on older OpenSSL builds, so consumers can detect and use supported groups more directly.

### **Add `--tls-groups` to set the default ECDH curve list** (d5943f5)
A new CLI/env-config option lets users set `tls.DEFAULT_ECDH_CURVE` at startup instead of relying on the hardcoded `'auto'` default. This makes the default TLS group list configurable from the command line and documents it across the CLI and config schema.

### **Remove the fs recursive-readdir permission fallback** (f9e0031)
`readdirRecursive()` and `readdirSyncRecursive()` now always use the native recursive binding path, dropping the older permission-model fallback logic. This simplifies the implementation and changes how recursive directory reads are handled under the permission model.

### **Fix Windows native stack frame names when symbols are missing** (d01a5bc)
Backtraces on Windows now avoid showing misleading export-table names when Node’s PDB symbols are unavailable, and instead report image offsets with a helpful hint. That should make crash output more accurate and easier to debug on systems missing the matching symbols.

### **Other misc changes**
- Large pull request detection workflow added
- HTTP/HTTP2 doc clarification for `sendingHeaders` timing
- `queueMicrotask()` ALS fast-path tweak and benchmark updates
- Deflake `test-util-throttle`
- Doc/package-lock updates in `tools/doc`
