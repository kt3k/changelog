---
date: 2026-12-21
repo: vitejs/vite
size: M
title: "Vite patches wasm, resolve, and build edge cases"
excerpt: "Reserved wasm exports, browser-field false resolution, license detection, and build/env hook handling were tightened, plus a few releases and deps bumps."
commits: 16
authors: [sapphi-red, btea, abinrajmk8, hktitof, DevModee, danielroe, MFA-G, okxint]
commit_authors: {"52ae00d": abinrajmk8, "3a69deb": btea, "7cd712c": hktitof, "530dcb2": DevModee, "13e0aba": danielroe, "e7606b8": MFA-G, "4fb505c": okxint}
---

### **Reserved wasm export names now work** (52ae00d)
Vite’s WASM plugin now treats `arguments`, `await`, and `eval` as reserved export names so they can be imported safely from `.wasm` modules. The new playground coverage verifies these exports resolve and run correctly.

### **Build hook environment injection got faster and more robust** (13e0aba)
`injectSsrFlag` no longer clones hook options unnecessarily, reducing overhead in the build pipeline. The added tests cover in-place mutation for eligible cases, fallback cloning for frozen objects, and the future-facing warning path for `options.ssr` access.

### **CSS URL rebasing now hits the same-directory fast path on Windows** (3a69deb)
`rebaseUrls` now normalizes the file directory before comparing it to the root directory, so same-folder assets are detected correctly on Windows too. That avoids unnecessary URL rebasing in a common cross-platform edge case.

### **Browser-field `false` exclusions are resolved as externals** (4fb505c)
Package entry resolution now returns the browser external stub when a package’s `browser` field maps the entry to `false`, instead of trying to resolve it as a file. This fixes a correctness gap in `resolvePackageEntry` and adds direct test coverage for the behavior.

### **License scanning skips directories instead of misidentifying them** (e7606b8)
The license plugin now checks directory entries with `withFileTypes` and only accepts actual files as license matches. This prevents directory names like `LICENSES` from being mistaken for license files and fixes the associated build output.

### **CSS target support expanded to ES2026** (530dcb2)
Lightning CSS now recognizes `es2026` as a valid build target, mapping it to the corresponding modern browser baseline. This lets users opt into the latest syntax/feature target without workaround config.

### **Dynamic import vars sourcemaps are enabled in dev** (7cd712c)
The native dynamic import vars plugin now emits sourcemaps outside build mode as well, instead of only when `build.sourcemap` is enabled. That should improve debugging in dev and other non-build environments.

### **Other misc changes**
- Release bumps: `vite@8.4.5`, `create-vite@9.4.2`, `plugin-legacy@8.2.6`
- TypeScript updated to 7.1.2; create-vite templates updated to TypeScript 7.1
- Rolldown-related dependency updates
- Internal resolver refactor/removal of unused parameters/functions
- Workspace and CI/dependency maintenance tweaks
