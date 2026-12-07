---
date: 2026-12-06
repo: denoland/deno
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "Deno hardens runtime safety and adapts to V8 15.8"
excerpt: "This week brought memory-safety and permission fixes, plus HMR fallback for V8 15.8 and cleaner lint/logging behavior."
commits: 9
---

### **Runtime safety and permission hardening**
Deno landed two important fixes aimed at preventing subtle security and memory issues. `node:net` now pins `onread.buffer` backing stores and rejects resizable buffers to avoid detached-buffer use-after-free bugs, while source-map resolution now requires read permission before mapping remote or non-`file:` modules to local disk paths.

### **HMR keeps working on V8 15.8**
With V8 15.8, `Debugger.setScriptSource` is no longer available for live edits, so Deno’s hot reload path now detects that protocol failure, warns once, and falls back to a full restart on later changes instead of failing unpredictably.

### **Web streams lifetime handling was tightened**
Readable stream sinks now track resources by `ResourceId` rather than raw external pointers, closing a class of lifetime bugs when read and write sides diverge. The change includes coverage for sink-lifetime edge cases and reduces leak/use-after-free risk in streamed responses.

### **CI, logging, and URL handling cleanup**
The macOS lint job moved to Apple Silicon runners, and the CLI logger now suppresses noisy `notify` INFO logs so routine watcher cleanup no longer clutters output. Deno also updated URL serialization for `npm:/` and `jsr:/` package references to preserve round-tripping behavior, alongside a semver dependency bump.

### **Other misc changes**
- Dependency bumps: `flate2` 1.1.11, `rustls-pemfile` 2.2.0, `deno_semver` 0.10.2
- Test fixture and assertion updates for streams, TLS invalid input, watcher/HMR behavior, and the new permission/safety checks
