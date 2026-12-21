---
date: 2026-12-20
repo: oven-sh/bun
size: M
title: "Bun fixes CJS require and mock regressions"
excerpt: "A single release-critical commit restores several Bun 1.5.0-era CommonJS, mock, coverage, and file-slice behaviors."
commits: 1
authors: [Jarred-Sumner]
commit_authors: {"bf19610": Jarred-Sumner}
---

### **Fix regressions in `module.require()`, CJS bundling, mocks, and coverage** (bf19610)
Bun fixes seven regressions that appeared after 1.5.0, including `module.require()` being hidden incorrectly when a file reassigns `module`, mock factories dropping fields from the original module's default export, and coverage misreporting rerun CommonJS lines. The patch also repairs `module.exports.default` behavior and related file-slice handling so CommonJS output matches the source more closely.

### Other misc changes
- Versioned the runtime transpiler cache to account for the new `module.require()` printing behavior.
- Additional internal runtime/syscall updates and test adjustments tied to the regression fix.
