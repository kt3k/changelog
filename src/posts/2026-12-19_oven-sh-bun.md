---
date: 2026-12-19
repo: oven-sh/bun
size: L
title: "Bun 1.5.1 lands a wave of fixes"
excerpt: "Major regression fixes across bundling, runtime I/O, test/lint behavior, and Node compatibility; plus several memory and correctness patches."
commits: 23
authors: [sosukesuzuki, Jarred-Sumner, robobun, alii]
commit_authors: {"7651582": alii, "74abad8": Jarred-Sumner, "5b147ae": robobun, "acb5cf5": Jarred-Sumner, "3f36615": Jarred-Sumner, "e839547": sosukesuzuki, "c929efe": sosukesuzuki, "696fecd": sosukesuzuki, "d91bc8a": sosukesuzuki, "a0cd9c2": sosukesuzuki, "2d31917": sosukesuzuki, "a3924e2": sosukesuzuki, "dcc990c": sosukesuzuki, "c3e2f05": sosukesuzuki, "a3362f0": sosukesuzuki, "ff0e99b": sosukesuzuki, "5685e8d": sosukesuzuki, "cca3b52": sosukesuzuki, "d1412c8": sosukesuzuki, "1e5e000": sosukesuzuki}
---

### **Bun 1.5.1: broad regression and compatibility fix pass** (3f36615)
Bun bumps to 1.5.1 and fixes a serious in-place write bug where `Bun.write()` could truncate or empty files it was rewriting, including HTMLRewriter and self-streaming cases. The patch also changes file I/O ordering so the full source is read before opening the destination, avoiding silent data loss.

### **Bundler and resolver regressions from 1.4 are patched** (74abad8, dcc990c, e839547, d91bc8a, c929efe, 7651582)
Several fixes tighten module resolution and CommonJS handling, including cases where newly written files, package `imports`, `module.require()`, and `require()` fallbacks were mis-resolved. The bundler also restores correct function naming/hoisting behavior in tricky block and `switch` cases, reducing `SyntaxError`s and mismatches versus Node/esbuild.

### **Test, lint, and dev-server behavior gets correctness fixes** (acb5cf5, 696fecd, 1e5e000, a0cd9c2, c3e2f05, d1412c8, cca3b52)
`bun check`/`bun lint` now load the whole project when given filenames, and the `prefer-optional-chain` and `no-duplicates` rules stop suggesting unsafe or invalid rewrites. The dev server and test runner also get fixes for re-export reads, import-cycle defaults, changed-file detection, and happy-dom isolation teardown.

### **Runtime compatibility and resource-leak fixes** (2d31917, 5685e8d, a3924e2, a3362f0, ff0e99b)
These changes address async-local-storage retention after fetch timeouts, improve uncaught-exception reporting for `node:net`/`Bun.SQL`, and make `Bun.write()` create empty files for empty inputs and copy devices as empty files. Mock factories can now `require()` builtins more flexibly.

### Other misc changes
- JSON5 stringify quoting fix for non-ASCII keys (5b147ae)
- `fs.cp` device-copy behavior aligned with Node (a3362f0)
- Minor docs updates and internal refactors across parser, I/O, and tests
- Package/version bump and latest release metadata updates
