---
date: 2026-12-10
repo: denoland/deno
size: L
title: "Deno publish/pack hands off to JSR CLI"
excerpt: "`deno publish` and `deno pack` now delegate publishing and packaging to the external jsr CLI, decoupling release behavior from Deno releases."
commits: 1
authors: [crowlKats]
commit_authors: {"e931a3e": crowlKats}
---

### **Deno publish and pack now use the jsr CLI** (e931a3e)
`deno publish` and `deno pack` now run the external jsr CLI for the actual publishing and packing work, while Deno still handles its existing flags and type-checking. This is a major architecture shift: JSR can now change publish behavior independently of Deno releases, and the command implementation was substantially reworked to support that handoff.

### Other misc changes
- CI updated to install the jsr CLI in relevant integration/spec jobs.
