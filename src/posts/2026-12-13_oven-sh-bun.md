---
date: 2026-12-13
repo: oven-sh/bun
size: L
title: "Major Bun day: safety, speed, and stability"
excerpt: "Big refactors to reduce unsafe code, several parser/runtime bug fixes, and widespread test hardening plus performance wins."
commits: 55
authors: [alii, sosukesuzuki, dylan-conway, Jarred-Sumner]
commit_authors: {"5031162": sosukesuzuki, "5759881": alii, "9895332": alii, "3ebc4ca": dylan-conway, "8d61da1": dylan-conway, "d3a87f2": alii, "a3eb139": alii, "a8b4058": alii, "7f3d761": alii, "c87f97d": alii, "60014cc": sosukesuzuki, "f770433": sosukesuzuki, "ad7cf4d": sosukesuzuki, "cda477b": sosukesuzuki, "56684d3": sosukesuzuki, "5e41730": sosukesuzuki, "c2e4f28": sosukesuzuki, "88620bf": sosukesuzuki, "0652902": sosukesuzuki, "9f36d4b": sosukesuzuki, "b7f66e2": sosukesuzuki, "619c9ce": sosukesuzuki, "a553fb5": sosukesuzuki, "e635d25": alii, "d4fa386": alii, "f994e22": alii, "238f88b": Jarred-Sumner, "6565ba5": alii, "eb60744": alii, "1c40d13": alii}
---

### **Bun lands major safety refactors across AOT, bundler, runtime, and more** (3ebc4ca, 8d61da1)
The codebase replaces a lot of raw pointers and ad-hoc mutable state with borrows, owned values, and typed callbacks, cutting unsafe usage and simplifying contracts. This touches AOT compilation, dependency scanning, the resolver, event loop, install code, and the AOT engine ABI, so it’s a broad internal hardening pass.

### **Performance work removes quadratic paths in linting, formatting, install, and parsing** (d3a87f2, f770433, 56684d3, a3eb139, a8b4058, 238f88b)
Several hot paths are rewritten to avoid quadratic behavior or shave repeated work: TOML parsing now uses hashed table lookups, sourcemap sorting uses an index-based merge sort, and lint/format logic gets faster in multiple places. The AOT engine also gets faster object/number handling, and fetch on keep-alive connections now makes fewer system calls.

### **bun check and lint behavior moves closer to tsc and avoids false reports** (0652902, 9f36d4b, b7f66e2, 619c9ce, a553fb5, c87f97d)
Type-checking output is tightened to better match TypeScript around duplicated declarations, isolated declarations, unused-name detection, type printing, and duplicate file names. These fixes reduce confusing false positives and make `bun check` more predictable for large projects.

### **Image, HTTP, URLPattern, cron, JSON5, and source-map bugs fixed** (60014cc, ad7cf4d, cda477b, 88620bf, 5e41730, 5031162, c2e4f28, 56684d3)
Notable runtime fixes include correct JSON5 parsing for huge hex values, better cron job updates, cleaner image placeholder/ICC handling, and corrected HTTP response framing and headers. URLPattern also now preserves literal `?` and `#` inside search/hash text.

### **Mordant gets a major analysis expansion and baseline cleanup** (e635d25, 1c40d13, 5759881, 7f3d761, d4fa386, f994e22, eb60744, 6565ba5, 9895332)
The mordant tooling grows a workspace-wide call graph, re-entry analysis, and additional bool/enum finding logic, while also tightening baseline handling. CI is adjusted to skip Buildkite for mordant-only changes, which should reduce noise for future lint-only work.

### Other misc changes
- Large test stabilization sweep: fewer flaky network-dependent tests, fewer race conditions, and several Windows ARM/native-addon fixes.
- More enum-based internal refactors across runtime, HTTP, formatter, parser, install, AOT, and lint code.
- Minor shell/test harness tweaks, CI image pin checks, and assorted cleanup/refactors.
