---
date: 2026-11-29
repo: denoland/deno
size: M
title: "Tokio 1.54 brings async fd handling updates"
excerpt: "Deno updates tokio and adjusts uv_compat code to use the newer AsyncFd registration API, plus a small TCP linger fix."
commits: 1
authors: [bartlomieju]
commit_authors: {"7d6595b": bartlomieju}
---

### **Tokio 1.54 update with AsyncFd API adjustments** (7d6595b)
Deno bumps tokio to 1.54 and updates several uv_compat paths to use `AsyncFd::register` instead of `AsyncFd::new`, with comments clarifying fd lifetime assumptions. That keeps pipe/stream/tty readiness tracking aligned with the newer API and avoids subtle ownership issues.

### **TCP reset now uses zero-linger helper** (7d6595b)
`uv_tcp_reset` now calls `set_zero_linger()` instead of manually setting a zero-duration linger option. This is a small but meaningful cleanup that makes the intent explicit and may better match platform-specific socket handling.

### Other misc changes
- Test expectation updates for permission/pledge and unit tests
- Cargo.lock refreshed for tokio 1.54
