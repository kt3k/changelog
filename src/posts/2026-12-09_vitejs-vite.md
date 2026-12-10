---
date: 2026-12-09
repo: vitejs/vite
size: M
title: "Vite tightens preview, HMR, and error reporting"
excerpt: "Preview now cleans up on startup failures, WASM ?init HMR works, CSS bunded-dev is fixed, and glob parse errors point to the right spot."
commits: 6
authors: [Flaybe, hktitof, h-a-n-a, btea, hyfdev]
commit_authors: {"f640954": hktitof, "61ee118": h-a-n-a, "6f76348": btea, "ca32469": hyfdev}
---

### **Preview server now cleans up if startup fails** (f640954)
`vite preview` now closes its server if `configurePreviewServer` throws, a post-hook fails, or strict-port binding can’t be satisfied. That prevents dangling preview processes and makes startup failures behave like a real teardown instead of a half-open server.

### **CSS ?url handling works correctly in bundled dev** (ca32469)
Bundled dev now treats `*.css?url` as a transform-only CSS request instead of routing it through the old dev-only asset path, so plugin transforms and sourcemaps are preserved correctly. This fixes a class of bundled-dev CSS URL regressions, including cases like `?url`-imported CSS and Tailwind/source-map flows.

### **WASM ?init imports now hot-reload when the file changes** (61ee118)
Vite now watches the underlying `.wasm` file for `?init` imports, so changing the binary triggers updates instead of leaving stale output behind. The playground adds a regression test showing the module swapping from `42` to `24` after replacement.

### **`import.meta.glob` parse errors now point at the offending argument** (6f76348)
Glob syntax errors now carry a more precise `pos`, making editor and tooling feedback land on the bad token instead of the callsite. The change covers several malformed cases, including too many args, non-literals, and bad option shapes.

### Other misc changes
- Docs: updated a backend integration module-preload link and documented `preview.headers` default.
