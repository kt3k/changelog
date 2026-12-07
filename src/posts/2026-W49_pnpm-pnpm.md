---
date: 2026-12-06
repo: pnpm/pnpm
period: weekly
slug: 2026-W49
period_label: "Nov 30 – Dec 6, 2026"
size: L
title: "pnpm sharpens platform-aware installs and hardens tooling"
excerpt: "A week of new tool-install flows, tighter platform/runtime selection, and multiple security and install reliability fixes."
commits: 78
---

### **New tool installation flows expand pnpm’s reach**
This week added first-class support for installing external CLI tools from publisher releases and GitHub release assets. The new `aqua:` protocol and `gh-release:` tooling let pnpm manage more non-Node utilities end-to-end, with global installs now able to expose them through `pnpm add -g` as well.

### **Platform and runtime selection got much more precise**
pnpm now separates supported architectures for lockfile resolution, downloads, and required tooling, giving workspaces finer control over which platform variants are kept and fetched. Runtime selection also got several fixes: Node.js release-age policy is respected during `devEngines.runtime` selection, archive CPU aliases are matched correctly across ARM, Windows, and POWER, and host detection is more accurate for floor-based platform entries.

### **Security hardening across scripts, web containers, and metadata output**
Several important security fixes landed. Lifecycle scripts now default to an absolute `/bin/sh` to prevent PATH hijacking, `pnpm view` strips control characters from registry output, and WebContainer permission handling was hardened with race-safe directory grant flows. The WebContainer bridge also gained binary payload support, plus patch-commit support for limited edits.

### **Installs, lockfiles, and caches became more reliable**
pnpm tightened a lot of install edge cases: missing package names from file/git/tarball inputs now fail with a clear error, remote tarballs without names are handled consistently, and peer-driven installs can now upgrade locked direct dependencies when a safe match exists. Cache behavior also improved with project-defined side-effects cache keys, more aggressive aqua artifact reuse, and fixes for pinned pnpm installs leaking unrelated project config.

### **Workspace and release workflows were cleaned up**
Workspace mutations now preserve missing projects instead of dropping their lockfile entries, filtered installs account for catalog/override changes more correctly, and recursive pack/publish/version commands now validate workspace requirements before doing work. Release tooling also got better handling for private packages that are actually published, plus clearer OIDC/web-auth notices during publish-related commands.

### Other misc changes
- `pnpm audit --ignore` now still prints the full audit report.
- Catalog pruning preserves surrounding comments in `pnpm-workspace.yaml`.
- `get-pnpm` warning and compatibility checks were improved for Windows PATH and arm64 musl.
- `store prune`, `dedupe`, and reporter/progress output saw assorted fixes and cleanup.
- Dependency bumps, docs updates, CI tweaks, and internal refactors throughout the week.
