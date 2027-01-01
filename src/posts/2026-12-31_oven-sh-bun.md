---
date: 2026-12-31
repo: oven-sh/bun
size: M
title: "Bun adds prover-backed lint coverage"
excerpt: "New prover support landed with nine lints, mostly reflected in updated Mordant baselines across bundler, resolver, runtime, and install code."
commits: 1
authors: [alii]
commit_authors: {"2d6f191": alii}
---

### **Prover support and nine new lints in Mordant** (2d6f191)
Bun added a prover plus nine new lint checks, with baseline updates touching bundler, resolver, runtime, archive, AOT, exe format, and install paths. This expands static coverage over a broad slice of the codebase and should help catch more regressions before they ship.

### Other misc changes
- Baseline updates for dropped-by-default and error-taken-as-absent cases across multiple modules.
