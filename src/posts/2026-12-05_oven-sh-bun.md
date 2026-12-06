---
date: 2026-12-05
repo: oven-sh/bun
size: L
title: "Bun lands major build and runtime cleanup"
excerpt: "Build system removal, AOT simplification, worker fixes, archive semantics, and several performance/safety refactors landed in one busy day."
commits: 27
authors: [dylan-conway, alii, robobun, sosukesuzuki, Jarred-Sumner]
commit_authors: {"67ca0d8": dylan-conway, "7c6916d": dylan-conway, "2c6e291": dylan-conway, "87cb532": robobun, "626d013": sosukesuzuki, "5557d1c": dylan-conway, "426e90f": dylan-conway, "bbc1045": dylan-conway}
---

**Build system drops Ninja and switches to Bun-native graph execution** (7c6916d)
The build no longer writes `build.ninja` or depends on the pinned ninja fork; it now drives its own dependency graph and build log. That changes scheduling, up-to-date checks, and mid-build graph remakes, so it’s a foundational build pipeline rewrite.

**Worker startup now reports loop-creation failures as errors instead of killing the process** (626d013)
Starting a Worker without enough file descriptors now emits an `error` event and exits the worker cleanly instead of terminating the whole process. This matches Node’s behavior more closely and makes worker startup failures catchable.

**Bun.Archive extraction semantics are expanded and documented more precisely** (5557d1c)
`extract()` now restores modification times, unifies tarball and zip extraction rules, and changes how paths, permissions, links, and replacement behavior are handled. This is a user-visible API/behavior change for archive extraction and matters for build tools, installers, and reproducible unpacking.

**Bun compiled module source handling is tightened and made safer** (426e90f)
Several AOT and source-text paths were refactored to pass owned buffers, ranges, and borrows instead of raw pointers, reducing `unsafe` and reshaping internal data flow. This is mostly internal, but it’s a substantial correctness/safety refactor in core compilation machinery.

**Bun now uses slices instead of raw pointers for blob bytes** (bbc1045)
Blob and FFI plumbing were updated so bytes are passed as slices or owned storage rather than `*mut [u8]`, with more precise FFI types in a few places. That lowers `unsafe` usage and reduces the chance of lifetime and aliasing bugs in webcore/FFI paths.

**Bun removes the old `--aot=off` configuration path** (2c6e291)
The build/config system, AOT crates, and related bindings were simplified around the assumption that Bun always ships with the AOT compiler. This is a breaking build/config change that removes an obsolete mode and trims a lot of conditional code.

**Worker messaging fix restores compilation after loop-kind removal** (87cb532)
A small but important follow-up fixes a compile break in `WorkerMessagingProxy.cpp` caused by earlier event-loop refactors. It’s a targeted build fix that unblocks the main branch.

**`inspector.open()` now prints its listening line immediately** (67ca0d8)
The inspector startup message bypasses `process.stderr` and writes directly to stderr, matching Node’s behavior and avoiding the line being delayed behind a queued pipe. This fixes a real observability bug for inspector users.

### Other misc changes
- Test-only flake fixes across networking, workers, watch mode, install, fs, SQL, and AOT tests.
- Event-loop/macro cleanup and related docs updates.
- Several documentation rewrites and clarifications.
- Build script and workflow maintenance, including lint setup and warning cleanup.
- Additional internal refactors to pointer/borrow handling, timer handles, and linked-signature typing.
