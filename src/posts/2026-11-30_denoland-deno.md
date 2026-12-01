---
date: 2026-11-30
repo: denoland/deno
size: M
title: "Lint runner switch and a quieter logger"
excerpt: "macOS lint moves to arm64, notify logs are downgraded, and a few dependency/test fixtures were refreshed."
commits: 4
authors: [bartlomieju]
commit_authors: {"b964626": bartlomieju, "5b0eb7f": bartlomieju}
---

### **macOS lint now runs on arm64** (5b0eb7f)
The lint job switches from Intel to Apple Silicon on macOS, and the workflow now installs the aarch64 linker setup it needs. This should better match current macOS infrastructure and avoid runner-specific lint issues.

### **Suppress noisy notify logs in the CLI logger** (b964626)
Deno now filters `notify` logs down to warn level after the updated crate started emitting INFO messages for benign inotify-watch cleanup. That keeps routine file-watcher churn from cluttering user logs.

### Other misc changes
- Dependency bumps: `flate2` to 1.1.11 and `rustls-pemfile` to 2.2.0
- Test fixture / assertion updates for streams and TLS invalid input handling
