---
date: 2026-12-22
repo: oven-sh/bun
size: L
title: "Bun tightens tests, CI, and export handling"
excerpt: "Performance and correctness work across bun build, dev server HMR, cron/timers, and CI parallelism, plus a Windows exe speedup."
commits: 9
authors: [alii, sosukesuzuki]
commit_authors: {"eb769f9": alii, "89af191": alii, "fd9346e": alii, "278d9a7": alii, "a4f705d": alii, "6e2fd6b": alii, "1be6586": sosukesuzuki, "fdc3231": sosukesuzuki}
---

### **Fix export handling in `bun build` for `exports`-using bundles** (1be6586)
Bun now distinguishes `--aot` behavior from regular `bun build`, repairing regressions where bundles that use `exports` were rewritten incorrectly. The fix also expands coverage around barrel files, CommonJS interop, and compile/AOT bundle cases.

### **Make dev server namespace re-exports behave correctly during top-level await** (fdc3231)
The bake runtime now preserves the namespace object for `export * as ns`/default namespace re-exports when a module is still pending or stale, instead of exposing `null` too early. This closes a subtle HMR timing bug that could surface during top-level `await` cycles.

### **Speed up Windows executable generation** (278d9a7)
The PE/standalone graph code was refactored to write Windows executables faster. This should reduce bundling time for Windows standalone builds without changing output.

### **Fix `bun init`/`bun create` so failures don’t wipe user files** (a4f705d)
The init/create flow now handles extraction and resource errors more carefully, preserving existing files and surfacing failures instead of hiding them. That’s a user-facing safety fix for scaffolding commands that can otherwise destroy work.

### **Improve cron timer control for tests and internal use** (eb769f9)
Bun adds a new internal `setCronClock` timer binding so cron jobs can read a mocked wall clock while their timers continue to run on real time. The same change also tightens debug checks in the Highway scanner and trims repeated work from slow tests.

### **Run dev-server cases in smaller batches** (89af191)
The bake harness now starts dev-server cases three at a time, which should reduce contention and make the suite more predictable. It also adds better cleanup and naming for spawned clients.

### **Parallelize check/lint/format work in CI** (fd9346e)
Buildkite/runner orchestration now runs more test classes in parallel and adds crash parsing so worker failures are reported more accurately. This is mostly a CI throughput and diagnostics improvement, but it affects how failures are retried and surfaced.

### **Make TypeScript conformance tests reuse parsed libraries** (6e2fd6b)
The sema baseline runner can now share parsed/bound TypeScript libraries across many tests, cutting repeated setup work. That should materially speed up large conformance runs when the new sharing mode is enabled.

### Other misc changes
- Test suite optimizations and duration updates across multiple files.
- Internal timer, parser, and doc comment adjustments.
- Minor refactors and test harness cleanup in archive/scan/runtime code.
