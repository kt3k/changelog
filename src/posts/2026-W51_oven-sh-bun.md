---
date: 2026-12-20
repo: oven-sh/bun
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "Bun 1.5.1 hardens builds, AOT, and runtime compatibility"
excerpt: "A week of production-default builds, AOT/source-import support, QUIC/TLS hardening, and many correctness fixes across bundling, check, and I/O."
commits: 240
---

### Major runtime, build, and AOT shifts
**Production becomes the default** — `bun serve`, `bun build`, `Bun.build()`, and `bun compile`/AOT workflows now default to production behavior unless development is explicitly requested, closing footguns and changing the default output/perf profile for deployed apps.

**AOT and source-import support expands** — `import source`, `import.source()`, and `import.defer()` are now supported across build, dev server, and AOT paths, with broader bundled-wrapper handling and startup improvements for compiled programs.

**Security and platform hardening** — Linux arm64 branch protection/BTI support landed, Windows temp-dir selection was made account-safe, and multiple low-level syscall/FFI paths were reworked to reduce unsafe aliasing and portability crashes.

### Bundler, parser, and checker correctness
**Bundling regressions were a major focus** — fixes landed for IIFE and HTML wrapper execution, CommonJS ordering/hoisting, source maps/metafiles, CSS module chunk isolation, and `--no-bundle` performance/memory behavior.

**`bun check` is closer to `tsc`** — imported generic type arguments, incremental reuse across clones/worktrees, and several stale-result/false-positive cases were corrected, improving trust in type-checking on real projects.

**Parser/minifier semantics were repaired** — several regressions around decorators, unused-expression elimination, constant folding, and malformed CSS formatting were rolled back or corrected to better match JavaScript and TypeScript behavior.

### Runtime, networking, and filesystem fixes
**HTTP/3, QUIC, and TLS got important fixes** — session tickets, Alt-Svc/redirect handling, datagram ordering, socket shutdown/write ordering, and certificate trust rules were tightened for better compatibility and safer networking behavior.

**I/O correctness improved** — `Bun.write()` no longer truncates files in in-place rewrite cases, `fs.promises.writeFile()` stops padding with NUL bytes, shell redirects stream `Response` bodies properly, and stream consumers/reporting paths were corrected.

**Stability and performance tweaks** — idle wakeups were reduced, connection timeout behavior under load improved, Windows memory-pressure events were fixed, and several crash paths in resolver, N-API, stack traces, and test discovery were patched.

### Release and compatibility cleanup
**1.5.1 regression pass** — the week culminated in a broad compatibility sweep for `module.require()`, CJS bundling, mocks, coverage, resolver behavior, and test/dev-server edge cases introduced in recent releases.

### Other misc changes
- More crates marked `#[forbid(unsafe_code)]` and additional `LIFETIME_BOUND` annotations.
- Installer internals continued moving to typed dependency/ID state.
- React Compiler and `bun:test` matcher semantics were corrected.
- Docs, baselines, and assorted test harness/lint/refactor cleanup throughout the tree.
