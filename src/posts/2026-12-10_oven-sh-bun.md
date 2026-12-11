---
date: 2026-12-10
repo: oven-sh/bun
size: L
title: "Bun lands AOT, allocator, and release fixes"
excerpt: "Major allocator work, AOT and bundler improvements, new keyed Promise APIs, and release/Windows crash-report fixes."
commits: 17
authors: [Jarred-Sumner, sosukesuzuki, dylan-conway, alii, robobun]
commit_authors: {"5449051": Jarred-Sumner, "aa7a9a7": dylan-conway, "71d6998": Jarred-Sumner, "cf6c714": alii, "5c59d76": Jarred-Sumner, "fdefac4": sosukesuzuki, "8999b59": dylan-conway, "8fb87df": Jarred-Sumner, "77c5b8e": sosukesuzuki, "364cd6b": sosukesuzuki, "299bb1c": robobun, "bb4576b": Jarred-Sumner, "b1bb44b": sosukesuzuki, "f94a7b2": sosukesuzuki, "3dd184c": Jarred-Sumner, "3519f56": dylan-conway}
---

**Allocator overhaul keeps fixing memory, CPU, and deadlocks** (71d6998, 5c59d76, fdefac4, 3dd184c)
Bun’s new malloc implementation got a large round of correctness and performance fixes: remote frees, idle sweeping, lazy zeroing, out-of-memory recovery, and several deadlock/regression cases. The changes also tighten platform-specific behavior on Linux, macOS, and Windows, with new tests covering allocator state, memory accounting, and process behavior.

**`--library` now carries Are the Types Wrong metadata through the bundler** (cf6c714)
Library builds now propagate ATW information into bundling, resolution, and generated declarations, so the compiler can validate package types more accurately. This is a public-facing build pipeline change that should improve type/package interoperability for consumers.

**Structured clone, Workers, and WebSocket moved to Rust** (8999b59)
A major port shifts structured clone and the features built on it from C++ into Rust, including events, abort signals, message ports, Worker, the WebSocket client, performance, and the execution context. The serialization and IPC format stay compatible, but this is still a substantial internal refactor with broad runtime impact.

**AOT Windows builds now report crashes in DLLs correctly** (bb4576b)
Windows `--compile --aot` executables now include unwind info for compiled code, so crashes inside DLLs called from AOT code produce proper crash reports instead of terminating silently. This fixes an important observability gap for shipped binaries.

**Promise.allKeyed and Promise.allSettledKeyed are enabled** (299bb1c)
Bun now exposes keyed promise combinators in the runtime and type definitions, matching the Stage 3 await-dictionary proposal. Enabling `JSC::Options::useAwaitDictionary()` makes the APIs available by default, with tests covering both runtime behavior and AOT cases.

**`Promise.all` gains keyed-object support in Bun’s public types** (299bb1c)
The `Promise` typings now include `allKeyed` and `allSettledKeyed`, making the new APIs discoverable to TypeScript users. This pairs the runtime change with the public surface area developers will consume.

**Bundler metafile and namespace ordering fixes** (77c5b8e, 364cd6b, f94a7b2)
The bundler now deduplicates shared inputs correctly in metafiles, orders module namespace keys by UTF-16 code units, and names split AOT `import()` entries deterministically. These are correctness and reproducibility fixes that affect build output and tooling.

**Windows VPN crash workaround in socket setup** (8fb87df)
Bun avoids a crash path triggered by some VPN clients hooking `SetFileCompletionNotificationModes` by calling the lower-level syscall directly. This removes a real startup crash on affected Windows machines without changing socket behavior.

**Release workflow restores Sentry notification** (aa7a9a7)
The release pipeline once again notifies Sentry for stable releases, with logic to compute the correct release name and commit range. This restores production crash-report attribution that had been removed accidentally.

### Other misc changes
- Bun version bump to 1.5.0 (5449051)
- Rust symbol naming/build cache tweak for dependency changes (3519f56)
- Auto-install resolver closes directory FDs (b1bb44b)
- Minor docs, test, and workflow updates
