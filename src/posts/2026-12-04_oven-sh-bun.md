---
date: 2026-12-04
repo: oven-sh/bun
size: L
title: "Zip archives, TLS fixes, and test isolation"
excerpt: "Bun adds native zip archive support, fixes a test runner context bug, and lands several performance and networking improvements."
commits: 23
authors: [alii, dylan-conway, Jarred-Sumner, sosukesuzuki]
commit_authors: {"b9196e5": dylan-conway, "5cd9e20": alii, "062de20": Jarred-Sumner, "bc97b3a": dylan-conway, "05c7ade": dylan-conway, "2802fca": dylan-conway, "39b4945": Jarred-Sumner, "081b8f2": sosukesuzuki, "e2b81b6": sosukesuzuki, "c2d9784": alii, "01eb3a2": alii, "17a3dc9": alii, "88adb7b": alii, "6ad8f6a": alii, "45d5103": sosukesuzuki, "97931a5": alii, "3eeb4bc": alii, "df9499b": alii, "070c32a": Jarred-Sumner, "136e99b": Jarred-Sumner}
---

**Bun.Archive now supports zip, alongside tar/tar.gz** (bc97b3a)
Bun’s native archive API can now create and extract zip files in addition to tar formats. The change adds a new `src/zip` crate, updates the public types/docs, and wires `bun upgrade` and `node:zlib` into the new archive implementation.

**`bun test` no longer leaks a `Bun.ModuleGraph` context into the next test** (2802fca)
The runner now clears any entered module-graph context before starting the next test turn, preventing cases where the next test was skipped or ran with the wrong ownership/context. This fixes a real correctness issue where tests could appear to pass without actually running.

**`Bun.spawn({ cgroup })` returns faster on cgroup v1** (45d5103)
On cgroup v1, the child now joins the cgroup without blocking the parent in `vfork` for several milliseconds. That reduces latency for spawned processes on Linux systems using older cgroup semantics.

**`accept()` failures on busy listeners now back off instead of spinning a core** (081b8f2)
When a listener keeps failing to accept connections, usockets now mutes the poller briefly and retries after 10 ms instead of being immediately re-notified forever. This prevents a server at its file-descriptor limit from burning CPU while clients remain queued.

**Fetch and TLS streaming work got cheaper** (e2b81b6)
`fetch` now releases a lock before waking the JS thread, and `node:tls` avoids turning the full certificate chain into objects on every handshake. Both changes shave off per-chunk/per-handshake overhead in hot paths.

**Sourcemap writing was sped up** (5cd9e20)
The sourcemap code path now writes mappings and columns more efficiently. It’s a focused performance improvement for tooling and build output generation.

**`zlib` now matches Node.js on headers that declare a smaller window than their matches use** (136e99b)
Bun’s inflate path now accepts streams that Node decodes successfully instead of rejecting them as “invalid distance too far back.” This removes a compatibility gap in `zlib` handling.

### Other misc changes
- Consolidated long-running HTTP/network/tls compatibility work and related docs/type updates (062de20)
- More zlib/Brotli/zstd performance work and fuzzing harness updates (39b4945)
- `pm diff` reads internal sourcemaps and does less parsing/printing/sorting (c2d9784, df9499b)
- Error-message and hint wording cleanup across CLI/runtime/bundler code (01eb3a2, 3eeb4bc)
- Docs rewrites for package manager and compiler pages (17a3dc9, 88adb7b, 6ad8f6a)
- CI and release pipeline tweaks, including pinned sentry-cli and lane balancing (b9196e5, 070c32a)
- Test-only fixes and small expectation updates (05c7ade, 97931a5)
