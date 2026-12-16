---
date: 2026-12-15
repo: nodejs/node
size: L
title: "DTLS hardening, OpenSSL guardrails, perfetto"
excerpt: "DTLS got a major reliability and API pass, plus a Perfetto source update and a few performance/security fixes across core subsystems."
commits: 44
authors: [jasnell, aduh95, nodejs-github-bot, rozzilla, IlyasShabi, avivkeller, ychuhai, pimterry, ShogunPanda, arturgawlik, kethinov, joyeecheung, magurotuna]
commit_authors: {"9580161": jasnell, "634383c": jasnell, "625c9fe": jasnell, "26fc1ca": jasnell, "6a2ad7d": jasnell, "e883d07": jasnell, "9212e7e": jasnell, "1055fb0": rozzilla, "9ecd452": ychuhai, "b4cd1fd": rozzilla, "64e95d5": rozzilla, "a9a1bbb": ShogunPanda, "d6ece8c": aduh95, "fcdb92d": aduh95, "e0979b9": aduh95, "d3d3584": aduh95, "a81eb43": magurotuna}
---

### **DTLS becomes stricter, safer, and version-aware** (634383c, 9212e7e, 9580161, 625c9fe, e883d07, 6a2ad7d, 26fc1ca)
Node's DTLS support now checks for OpenSSL 4.1.1 when DTLS 1.3 is requested, falls back to DTLS 1.2 when needed, and documents the OpenSSL handshake ACK defect and other known issues in detail. The runtime behavior also changed: handshake/client-start timing was adjusted, failures now reject `closed` instead of pretending to end cleanly, and callback/microtask draining was fixed so DTLS work settles promptly after each datagram or timeout.

### **Permission-model filesystem recursion now checks every path** (a9a1bbb)
Recursive `cp`, `rm`, and `mkdir` operations now validate each source, destination, and ancestor path under the permission model instead of relying on broader native shortcuts. That closes gaps where recursive operations could skip checks on descendants or parent directories.

### **HTTP, URL, zlib, and http2 avoid prototype-sensitive array mutations** (a81eb43, 9ecd452, b4cd1fd, 64e95d5, 1055fb0)
Several hot paths stopped using mutable `.push()` or redundant URL search-params updates in ways that could be influenced by userland prototypes, and one URL search-param path was made lazy again. These changes remove surprising behavior and, in HTTP's header removal path, preserve fast-property performance.

### **Perfetto is enabled by default and vendored to 59.2** (fcdb92d, e0979b9, d3d3584, d6ece8c)
Node's Perfetto integration was promoted to default, the embedded source was refreshed, and CI/build plumbing was updated to support cross-building and platform exclusions. This is a substantial diagnostics tooling upgrade, even though much of the diff is build and vendoring churn.

### Other misc changes
- Updated root certificates to NSS 3.134.
- Bumped sqlite, acorn, merve, and nixpkgs.
- Added `--without-yaml` configure support.
- Updated WPT URL fixtures and a few test-only harness tweaks.
- Fixed assorted smaller net, stream, module, crypto, sqlite, wasi, and build issues.
