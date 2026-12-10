---
date: 2026-12-09
repo: denoland/deno
size: M
title: "CI fixes and submodule move"
excerpt: "pnpm publish tests now target the npm package explicitly, Windows signing cache is disabled, and lzld now tracks denoland/lzld."
commits: 3
authors: [bartlomieju]
commit_authors: {"cb3de59": bartlomieju, "52b3f87": bartlomieju, "26c11a9": bartlomieju}
---

### **pnpm publish tests now install the npm package explicitly (cb3de59)**
The pnpm smoke tests were updated to use `deno@npm:deno@<version>` instead of a bare `deno@<version>`. This matters because pnpm 12 treats bare `deno` as a runtime dependency and would otherwise download the native binary instead of exercising the npm package under test.

### **Disable trusted-signing dependency caching on Windows (26c11a9)**
The Windows signing workflow now turns off dependency caching for the trusted signing action. The cache was being shared across different Windows architectures and drive layouts, which could restore broken relative paths and cause PowerShell to fail finding the module.

### Other misc changes
- Updated the `tools/lzld` submodule to point at `denoland/lzld` (52b3f87).
