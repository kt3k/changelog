---
date: 2026-12-23
repo: nodejs/node
size: L
title: "DTLS PSK, zlib CRC64, and a pty fix"
excerpt: "Major DTLS PSK behavior changes, new crc64nvme support, a readline/repl paste deadlock fix, and a few security/bug fixes."
commits: 16
authors: [rozzilla, jasnell, maxhfisher, legendecas, tniessen, bmuenzenmeyer, aduh95, daeyeon, fr0stR, IlyasShabi, pipobscure, ShogunPanda, mcollina]
commit_authors: {"1083142": rozzilla, "9f404b4": maxhfisher, "75067ca": legendecas, "7d05608": tniessen, "e68392f": bmuenzenmeyer, "a167818": aduh95, "350fe9e": daeyeon, "01af237": rozzilla, "6bedae2": rozzilla, "e91aedd": fr0stR, "2bac63b": jasnell, "f07839c": jasnell, "fd9d202": IlyasShabi, "3fbbc08": pipobscure, "160a947": ShogunPanda, "aa89bc1": mcollina}
---

### **Readline/REPL bracketed paste now works without deadlocking** (9f404b4)
`readline` and the REPL gain bracketed-paste support, letting terminals mark pasted ranges so input is handled line-by-line instead of being misread as keystrokes. The fix also addresses a deadlock on large pastes in pseudo-TTY tests, which matters for anyone pasting substantial input into the REPL.

### **DTLS 1.3 PSK handling now supports hash binding and less callback churn** (f07839c, 2bac63b)
DTLS pre-shared keys can now declare which hash they are bound to under DTLS 1.3, and the handshake logic was tightened so the server asks the PSK callback only when it actually needs the answer. This changes API expectations for PSK configuration and closes off wasteful/ambiguous handshake paths, especially for servers with certificates versus those without.

### **New `zlib.crc64nvme()` checksum API** (aa89bc1)
Node now exposes a bigint-returning CRC-64/NVME implementation alongside the existing CRC helpers. This is a new public API for checksum workflows such as S3-compatible CRC headers and NVMe-style data protection.

### **VFS sandbox escape via symlinks fixed** (3fbbc08)
`RealFSProvider` now canonicalizes its root and keeps symlink containment checks outside the error-swallowing path that previously let escapes slip through. This is a security fix for sandboxed filesystem access, preventing symlink-based traversal outside the configured root.

### **Permissions on Windows now normalize UNC paths correctly** (e91aedd)
The permission model now treats extended-length UNC paths and standard UNC paths consistently on Windows. That fixes incorrect grant/check behavior and closes a path form that could bypass expected filesystem permission handling.

### **DTLS 1.3 PSK selection no longer over-queries callbacks** (2bac63b)
The DTLS handshake now avoids calling PSK callbacks for every ClientHello in situations where address validation or certificate-based negotiation makes that unnecessary. The change reduces handshake work and makes PSK behavior more predictable under DTLS 1.3.

### **Hash algorithms without a fixed size are rejected earlier in signing** (7d05608)
`createSign()`/`createVerify()` now reject hash algorithms that don't have a size instead of failing later. This tightens crypto input validation and makes unsupported algorithms fail fast.

### **Other misc changes**
- `assert`/`util`: fix two-element `Set` comparisons (350fe9e)
- `stream`: avoid mutable `push()` on private arrays in consumers/operators (01af237)
- `http`: avoid mutable `push()` on private arrays in request/response queues (6bedae2)
- `dgram`: fix receive blocklist behavior under Turkish locale (160a947)
- `inspector`: avoid mutable `push()` in HTTP/2 writev inspection (1083142)
- Docs updates for `node:formats`, collaborator guide, and release/changelog metadata (75067ca, e68392f, a167818)
- Version/changelog rollup and doc deprecation updates (a167818)
- `crypto`: clamp `setAAD()` plaintext length to int32 range (fd9d202)
