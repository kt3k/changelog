---
date: 2026-12-18
repo: oven-sh/bun
size: L
title: "Big fixes for build, runtime, and AOT"
excerpt: "Windows temp dirs, build defaults, idle CPU wakeups, parser/bundler regressions, and several correctness fixes landed today."
commits: 34
authors: [alii, Jarred-Sumner, dylan-conway, robobun, sosukesuzuki]
commit_authors: {"086e159": Jarred-Sumner, "9749a87": Jarred-Sumner, "611a1b8": alii, "495f52a": robobun, "ec0f14b": alii, "41a9fc4": alii, "d4cd817": alii, "ab25280": dylan-conway, "6bdc464": dylan-conway, "462b40d": dylan-conway, "0b3bf48": dylan-conway, "1b153f2": dylan-conway, "74b0379": Jarred-Sumner, "d64c813": Jarred-Sumner, "a82a897": alii, "420020c": Jarred-Sumner, "3ac5b9d": Jarred-Sumner, "070881a": Jarred-Sumner, "0cebdb1": Jarred-Sumner, "084c01e": dylan-conway, "bd19847": sosukesuzuki}
---

### **build: default `bun build` to production** (a82a897)
`bun build` and `Bun.build()` now produce production builds unless you opt into development explicitly. This fixes cases where React’s development build leaked into output and could even break runtime execution when packages were externalized.

### **runtime: cut idle wakeups and fix connection timeout behavior** (3ac5b9d, 070881a, 420020c)
The event loop no longer wakes every second just to service idle sockets, and the accept loop no longer times out new connections under CPU pressure. There’s also a small build fix for the affected usockets C code on Linux/FreeBSD.

### **AOT and parser fixes across `--aot`, streams, and `bun check`** (086e159, 74b0379, 0cebdb1)
Multiple correctness fixes landed in ahead-of-time compilation and type checking, including `--aot` parsing edge cases, stream/file handling, and Windows abort exit codes. The AOT metafile now more accurately records every file that influenced the executable, and `bun check` moves to TypeScript 7.1.2.

### **Bundler and parser regressions fixed, with major plugin behavior changes** (ec0f14b, 084c01e, bd19847, 611a1b8, 1b153f2, d4cd817, 9749a87)
A set of high-impact fixes landed for bundling, transpilation, import resolution, plugin handling, and memory growth during failed `require()` calls. These address both correctness and performance regressions, including cases where bundler tests could not fail, class-field lowering bugs, and file/connection data loss issues.

### **Windows temp file handling is now account-safe** (d64c813)
Bun now avoids using a temporary directory on Windows unless it belongs to the current account, falling back to a safer per-user location otherwise. This matters for security and for embedded executables/addons running in restricted environments.

### **Test/runtime isolation and DOM compatibility improvements** (462b40d, 0b3bf48, 41a9fc4, 495f52a)
`bun test --isolate` now handles happy-dom more cleanly across files, tty prompts preserve typed input, and stdin text reads correctly on terminal hangup. There’s also a fix for a PTY hangup race in file-fd reading tests.

### **Brotli and zstd compression regressions fixed** (ab25280, 6bdc464)
Compression quality/size regressions in Brotli and Zstd were corrected, restoring much smaller outputs when dictionaries are involved. These are important for real-world payload size and compatibility with Node’s behavior.

### Other misc changes
- JS printer source map/memory regression fixes.
- Multiple test-only fixes and flaky test adjustments.
- Rust/internal cleanup in Mordant and slice-pattern refactors across parser/install/CSS/check code.
- Documentation updates for bundler plugins, temp dirs, test isolation, and runtime behavior.
- Minor dependency/version bumps and lockfile updates.
