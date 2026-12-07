---
date: 2026-12-06
repo: jsr-io/jsr
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: M
title: "Runtime leak fix and tarball packaging refactor land"
excerpt: "A worker leak was fixed, provenance errors were tightened, and npm tarball generation was split into a reusable crate."
commits: 4
---

### **Stability fix for request runtimes**
A leaked `JsFuture` state could keep worker runtimes alive indefinitely when a promise never settled, eventually exhausting Tokio handles and file descriptors. The fix uses weak references for promise callbacks so dropped futures no longer pin request resources.

### **Packaging logic split into its own crate**
The npm tarball generator was extracted from `api/src/npm` into a new `jsr_npm_tarball` crate. This refactor makes `jsr pack` share the same tarball implementation as the registry and updates the workspace/build dependency graph accordingly.

### **API errors and provenance handling improved**
The API worker now returns a clear 400 for unverifiable provenance bundles instead of surfacing them as internal failures. Related cleanup also reduces panics and noisy error logging during package graph generation and docs processing.

### Other misc changes
- Synced SPDX license list data upstream, refreshing cross-reference URLs, timestamps, and ordering
- Bumped `deno_graph` to 0.111.1 and added a workspace `sha1` dependency
- Updated Docker/build config and added tests/scaffolding for the new tarball crate
