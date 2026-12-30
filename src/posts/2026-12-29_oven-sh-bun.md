---
date: 2026-12-29
repo: oven-sh/bun
size: L
title: "WebCrypto JWK handling and WebKit upgrade land"
excerpt: "Spec-aligned JWK wrap/unwrap plus a major WebKit pin and runtime bug fixes for networking, SQL, and more."
commits: 3
authors: [sosukesuzuki, robobun, Jarred-Sumner]
commit_authors: {"dab3439": sosukesuzuki, "57894d8": robobun, "900bce2": Jarred-Sumner}
---

### **Align JWK wrap/unwrap with the spec** (dab3439)
`wrapKey("jwk")` and `unwrapKey("jwk")` now parse and serialize the JSON in Rust, making the result depend only on the arguments as the WebCrypto spec and Node do. This also moves the JSON-text parsing helper into `bun_core` and updates related crypto/structured-clone plumbing so JWK handling is more deterministic and spec-compliant.

### **Upgrade Bun’s embedded WebKit** (57894d8)
Bun is pinned to a newer WebKit revision and the forked JSC integrations are updated to match the new engine API, including process-wide atom/name handling. This is a large engine sync that affects core internals and the surrounding tooling/docs used to land future WebKit upgrades.

### **Fix lost writes, hangs, and wrong output across runtime and tools** (900bce2)
This PR bundles several substantive bug fixes spanning the runtime, bundler, formatter, linter, and package-manager-adjacent code. Notable behavior changes include networking docs/behavior updates, SQL `COPY` handling on pooled connections, and fixes around HTML/CSS/JS formatting and parsing paths.

### Other misc changes
- BoringSSL patch updates for PEM BOM handling and issuer selection
- Debugger/LLDB and WebKit support docs/printers updated for the new engine layout
- Minor test/baseline and internal build-script tweaks
