---
date: 2026-12-13
repo: denoland/deno
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "Deno offloads publish flow to JSR and tightens runtime fixes"
excerpt: "Publish/pack now delegate to the JSR CLI, while net/fs, WebCrypto, and build pipeline fixes landed across the week."
commits: 12
---

### **Publish and packaging now delegate to JSR CLI**
Deno’s `publish` and `pack` commands now hand off the actual work to the external JSR CLI, while Deno keeps its existing flags and type-checking. This is the week’s biggest architectural change: publish behavior can now evolve independently of Deno releases, and the command implementation was reworked to support that boundary.

### **Runtime correctness and safety fixes in node and serde paths**
Several subtle low-level bugs were fixed in core runtime integrations. `node:net` now retains backing stores for zero-copy writes to avoid detached buffers or use-after-free style issues, `node:fs.access` now follows symlinks and checks the target file’s permissions, and `serde_v8` now measures `V8Slice` bounds from the backing store byte length so resizable buffers are handled correctly.

### **WebCrypto import validation is stricter for EC keys**
Imported raw EC public keys are now validated with the curve-specific sec1 parser before acceptance, covering P-256, P-384, and P-521. This rejects malformed points earlier and centralizes EC public-key validation for both raw and JWK imports.

### **Release and CI/build reliability improved**
The week also brought a new 2.9.9 release bump plus several pipeline fixes. macOS arm64 release jobs now force a rebuild of `tools/lzld` and the submodule was updated to address stale archive/linking failures; Windows trusted-signing caching was disabled to avoid broken paths; and pnpm publish smoke tests now explicitly install the npm package under test.

### Other misc changes
- rustls dependency bump
- `tools/lzld` submodule updated to a newer upstream commit
