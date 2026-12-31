---
date: 2026-12-30
repo: denoland/deno
size: M
title: "Rust toolchain bumps to 1.100.1"
excerpt: "Deno upgrades to Rust 1.100.1 and updates CI/compiler settings to clang 23 to match the newer toolchain."
commits: 1
authors: [crowlKats]
commit_authors: {"c47fc1c": crowlKats}
---

### **Upgrade Rust to 1.100.1** (c47fc1c)
Deno’s Rust toolchain moves from 1.95.0 to 1.100.1, unblocking the oxc port work that requires rustc 1.100. The update also cleans up new deprecation warnings and clippy lints introduced across 1.96–1.100, including Windows-only subprocess fixes, without suppressing anything via new `allow`s.

### Other misc changes
- CI/build workflow updated from clang/lld 22 to 23.
- A number of small Rust source adjustments were made across CLI, LSP, tooling, and desktop code to satisfy newer compiler/lint requirements.
