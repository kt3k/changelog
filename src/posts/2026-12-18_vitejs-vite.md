---
date: 2026-12-18
repo: vitejs/vite
size: M
title: "Vite hardens watch-mode cleanup"
excerpt: "A build watch fix ensures closeBundle still runs after output-hook failures, while tests were updated to use simpler waitFor timeouts."
commits: 2
authors: [btea, purnendu-rai]
commit_authors: {"3626087": purnendu-rai, "e89f649": btea}
---

### **Watch builds now close bundles even when output hooks fail** (3626087)
Vite’s watch mode now guarantees `closeBundle` runs when a build hits a `generateBundle`/output-hook error, preventing cleanup from being skipped on failed rebuilds. The added tests also check that async `closeBundle` is awaited to avoid unhandled rejections during watch events.

### Other misc changes
- Test cleanup: updated `vi.waitFor` calls to use numeric timeouts in two specs (e89f649)
