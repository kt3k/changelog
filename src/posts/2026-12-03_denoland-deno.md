---
date: 2026-12-03
repo: denoland/deno
size: M
title: "V8 15.8 lands with HMR fallback and stream fix"
excerpt: "Deno updates to V8 15.8 and hardens readable-stream sink lifetimes, with HMR now falling back cleanly when live edit disappears."
commits: 2
authors: [bartlomieju]
commit_authors: {"61c773e": bartlomieju, "83291dd": bartlomieju}
---

### **Readable stream sinks now track resource IDs correctly** (61c773e)
The web streams implementation was changed to close and use sink resources by `ResourceId` instead of a raw external pointer, avoiding lifetime bugs when the read side and write side diverge. This also adds coverage for the sink lifetime case, reducing the risk of leaks or use-after-free behavior in streamed responses.

### **HMR now degrades gracefully on V8 15.8** (83291dd)
Deno’s hot-module-reload path was updated for V8 15.8, where `Debugger.setScriptSource`/live edit is no longer available. Instead of silently dropping edits or failing mysteriously, HMR now detects the protocol error, warns once, and falls back to a full restart on subsequent changes.

### Other misc changes
- V8 runtime update and related compatibility tweaks.
- Minor test and internal cleanup around watcher/HMR behavior.
