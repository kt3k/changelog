---
date: 2026-11-30
repo: nodejs/node
size: L
title: "Node ships QUIC fix and proxy/socket improvements"
excerpt: "Security-minded QUIC hardening, HTTP proxy fallback/reuse fixes, and new linting for promise helpers headline the day."
commits: 16
authors: [aduh95, LiviaMedeiros, Renegade334, avivkeller, swigger, mcollina, ShogunPanda, bunnysayzz, christianaurichzm, BIGSUS24]
commit_authors: {"1611823": christianaurichzm, "70e1a6a": aduh95, "f3af49d": swigger, "f9257a0": mcollina, "91f8170": ShogunPanda, "eecd2de": bunnysayzz}
---

**QUIC: pin session lifetimes across re-entrant JS** (f9257a0)
This hardens QUIC session/datagram send paths against use-after-free when synchronous JS callbacks destroy the session mid-call. The fix pins the session object during critical methods and adds defensive early returns after status callbacks, backed by a new regression test.

**HTTP: reuse environment proxy settings for custom agents** (f3af49d)
Custom `http(s).Agent` instances now fall back to `process.env` when Node is started with `--use-env-proxy` or `NODE_USE_ENV_PROXY`, unless `proxyEnv` is explicitly set to a falsy value like `null`. This closes a surprising gap between the global agent and user-created agents and updates the docs/tests accordingly.

**HTTP: avoid reusing keep-alive sockets with pending data** (91f8170)
The client now re-checks reused sockets for unread data immediately before flushing a new request, and on Windows named pipes are probed with `PeekNamedPipe()`. This prevents cross-request contamination from late-arriving bytes and tightens the socket-reuse safety check with new regression coverage.

**CLI: remove the `--no-experimental-sqlite` opt-out** (1611823)
`node:sqlite` is now stable enough that the negative flag is gone; the CLI/docs/config schema were updated accordingly. Builds without SQLite support still expose the module, but loading it now throws `ERR_NO_SQLITE` instead of being hidden behind a disable flag.

**Callbackify now tolerates missing `length`/`name` descriptors** (eecd2de)
`util.callbackify()` no longer throws when the original function’s `length` or `name` property has been deleted or manipulated into a null-like descriptor. The behavior is covered with new tests and fixes a real edge-case bug.

**New lint rule enforces `SafePromiseAllReturnArrayLike`** (70e1a6a)
A new ESLint rule catches uses of promise-all patterns that should return an array-like-safe wrapper instead. This is an internal correctness guard for code quality rather than a runtime change.

### Other misc changes
- Release/changelog updates for v24.23.0 and v26.14.0
- Dependency bumps in GitHub Actions workflows (CodeQL, agentscan, install-nix)
- Doc-only updates, including `dgram.Socket` return-value docs and misc API text
- Test cleanup: removed duplicate test files
- Minor module/bootstrap refactors and doc generator migration
