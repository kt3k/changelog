---
date: 2026-12-06
repo: oven-sh/bun
size: L
title: "Bun lands Archive crypto and CSS fixes"
excerpt: "New ZIP password/encoding support plus major CSS rendering fixes; TLS gains ML-DSA defaults and the runtime gets big ownership refactors."
commits: 19
authors: [dylan-conway, robobun]
commit_authors: {"047bee0": dylan-conway, "9e483ea": dylan-conway, "c275db7": dylan-conway, "9586a7a": dylan-conway, "8e9dde7": dylan-conway, "0b37a3f": dylan-conway, "ff6a90e": dylan-conway, "09e8c94": dylan-conway}
---

### **Bun.Archive now supports encrypted zips and legacy encodings** (9e483ea)
`Bun.Archive` can now read ZipCrypto and WinZip AES archives with a `password`, and decode filenames using a selectable `encoding`. This adds new error codes for missing and invalid passwords and closes a major gap for real-world ZIP interoperability.

### **TLS now prefers ML-DSA certificates by default** (8e9dde7)
Bun's TLS handshake now includes `mldsa44`, `mldsa65`, and `mldsa87` in the default verify list, matching Node.js behavior. The change also fixes certificate selection when multiple key/cert pairs are provided, so ML-DSA certs are no longer masked by RSA/ECDSA ordering.

### **CSS minification now preserves more correct rendering details** (047bee0, 9586a7a)
The CSS pipeline got a substantial correctness pass: color mixing, hue interpolation, `color-scheme` parsing, fallback generation, and declaration ordering were all adjusted so output matches source semantics more closely. These are user-visible rendering fixes, not just formatter tweaks.

### **Core runtime ownership and safety refactors continue** (c275db7, ff6a90e, 09e8c94, 0b37a3f)
Several large internals rewrites tightened borrow/lifetime ownership across the CLI log, streams, Blob/Response, shell interpreter, and AST/bundler structures. The main impact is reduced `unsafe` and fewer raw-pointer-style flows, which should make the runtime easier to maintain and less fragile.

### **Test flake fixes and build-system cleanup** (multiple commits)
A large batch of test-only fixes stabilized cluster, inspector, HTTP/3, DNS, zlib, IPC, SQL, and timing-sensitive suites, and the build scripts were updated to work around ninja-related regressions. These improve CI reliability, but do not change runtime behavior directly.
