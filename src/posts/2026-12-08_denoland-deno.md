---
date: 2026-12-08
repo: denoland/deno
size: M
title: "Fix macOS arm64 lzld release builds"
excerpt: "Deno updated its lzld submodule and forced rebuilds in CI to avoid stale prebuilt artifacts breaking macOS aarch64 release links."
commits: 2
authors: [bartlomieju]
commit_authors: {"2dd4b99": bartlomieju, "2fb3eb1": bartlomieju}
---

### **Rebuild lzld on macOS arm64 release jobs** (2dd4b99)
CI now uses `make -B` for the `tools/lzld` build step on Darwin arm64, forcing a rebuild even when the checked-in prebuilt archive looks up to date. This addresses release-link failures caused by stale `liblzld_arm64.a` artifacts in fresh checkouts.

### **Bump the lzld submodule to fix release linking** (2fb3eb1)
The `tools/lzld` submodule was advanced to a newer commit, which should resolve the macOS aarch64 release build issue at the source. Combined with the CI rebuild change, this makes the linker setup more reliable for arm64 release jobs.

### Other misc changes
- None.
