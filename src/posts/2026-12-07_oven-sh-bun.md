---
date: 2026-12-07
repo: oven-sh/bun
size: L
title: "Big bun day for Windows, builds, and runtime fixes"
excerpt: "Windows compile metadata moves to Rust, build tracking gets smarter, and several runtime bugs and performance issues are fixed."
commits: 12
authors: [sosukesuzuki, dylan-conway]
commit_authors: {"3356674": sosukesuzuki, "922505d": dylan-conway, "276e4a5": dylan-conway, "3996a5a": dylan-conway, "b3072c3": sosukesuzuki, "c63d75d": sosukesuzuki, "e7e9602": sosukesuzuki, "684cf61": sosukesuzuki}
---

**Windows resource editing moves from C++ to Rust** (922505d)
`bun build --compile` now uses a Rust implementation for Windows resource metadata instead of the old C++ editor. That keeps the same resource-update flow while simplifying the build, and the follow-up work also adjusts docs, linked libraries, and compile metadata tests.

**Build system now tracks generator inputs and avoids configure writes** (276e4a5)
Generators will rerun when files they read change, which prevents stale generated code after shared helper edits. The build also stops writing during configure and pins the macOS SDK used for release builds when the local SDK is newer.

**HTTP, sockets, fetch, and build compat fixes** (3996a5a)
This batch fixes a wide set of Node-compatible behavior issues across `node:http`, `net`, `tls`, `child_process`, fetch, and build-related plumbing. Notable corrections include upgrade/body handling, timeout behavior, queued chunk lifetime across `transfer()`, and Windows-specific socket semantics.

**Linux fs.watch now follows inode replacement correctly** (b3072c3)
`fs.watch(path)` no longer gets stuck watching the old inode after a file or directory is replaced. The watcher setup now aligns with inotify’s inode-based behavior, fixing missed change events on Linux.

**YAML.parse speeds up long scalar text** (3356674)
Parsing long scalar values is now much faster by copying runs of ordinary text in larger chunks instead of one character at a time. The change preserves parsing results and errors while reducing work on documents with long strings.

**Spawn no longer lets a chatty child freeze the loop** (c63d75d)
A child process that continuously writes to stdout/stderr can no longer monopolize its parent’s event loop. The reader now enforces per-turn budgeting, which keeps the loop responsive under sustained pipe output.

**Large reads now release loop-buffer memory on idle Linux processes** (e7e9602)
Bun now gives back pages held by large per-loop buffers after they’ve gone idle, instead of keeping them resident for the lifetime of the loop. This should reduce memory footprint after big reads, TLS writes, and similar large transfers.

**TextDecoder streaming now handles split UTF-8 chunks better** (684cf61)
Streamed UTF-8 decoding now preserves incomplete trailing bytes more reliably when a chunk ends mid-character. That improves correctness for `TextDecoder` with `{ stream: true }` and reduces fallback decoding work.

### Other misc changes
- Zip/archive extraction follow-ups and edge-case fixes (1 commit)
- `Response`/`Request` body usage bug fix for missing files (1 commit)
- `fs.watchFile` and async `node:fs` idle-work reduction (1 commit)
- WebKit pinned to a specific revision (1 commit)
