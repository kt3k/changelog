---
date: 2026-12-04
repo: nodejs/node
size: M
title: "Permissions, HTTP/2, and AbortSignal fixes"
excerpt: "Audit-mode sqlite extension loading, HTTP/2 timeout/dispose fixes, and a few correctness fixes across inspector and AbortSignal."
commits: 9
authors: [RafaelGSS, Renegade334, LiviaMedeiros, Pushkar236, VirajMishra1, joyeecheung, o-, inoway46, mcollina]
commit_authors: {"0610a76": RafaelGSS, "aafad90": Pushkar236, "f97d451": VirajMishra1, "c87d92c": inoway46, "0c5be9d": mcollina}
---

### **sqlite extensions can load in permission audit mode** (0610a76)
Node now allows `allowExtension`/`loadExtension()` to work under `--permission-audit` instead of rejecting them outright. The permission docs and tests were updated to reflect that audit mode still publishes the filesystem-read diagnostic while allowing the extension load attempt.

### **HTTP/2 compat now destroys timed-out streams without a timeout handler** (0c5be9d)
When an HTTP/2 compat request times out and neither the request nor response handles `'timeout'`, Node now destroys the underlying stream, matching HTTP/1 behavior and preventing late responses after timeout. The change also routes `setTimeout()` callbacks through the request/response event emitters so userland handlers are registered consistently.

### **AbortSignal.any() keeps timeout sources alive until abort** (aafad90)
Removing the last listener from a timeout signal no longer lets it be garbage-collected while another composite signal still depends on it. This fixes a race where `AbortSignal.any()` could miss the timeout entirely, and the new test covers the listener-removal case explicitly.

### **HTTP/2 async disposal closes idle sessions correctly** (c87d92c)
`Http2Server[Symbol.asyncDispose]()` now closes via the server’s own `close()` implementation instead of the parent method, ensuring disposal waits for existing HTTP/2 sessions to shut down. The added test verifies that an idle connected client is closed as part of async disposal.

### **Inspector session-id parsing avoids UB and overflow issues** (f97d451)
Session-id parsing now uses safer primitives: `isdigit` gets an unsigned-char cast, `std::stoi` is replaced with `std::from_chars`, and the merged session-id shift is done on an unsigned value. That removes undefined behavior and avoids exception-dependent overflow handling in a build that disables exceptions.

### Other misc changes
- Removed obsolete V8 `minor mark-sweep` tests (2 commits).
- Updated an ARM V8 gypfile condition to remove armv6 artifacts.
- Refreshed a TLS CA-list documentation link.
- Dropped a leftover `--harmony-import-attributes` test flag.
