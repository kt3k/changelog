---
date: 2026-12-20
repo: pnpm/pnpm
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "pnpm adds tool installs, speeds installs, and hardens edge cases"
excerpt: "New tool/runtime installs, faster lockfile and resolver paths, plus fixes for deploy, offline installs, git hashes, shims, and security-sensitive flows."
commits: 197
---

### **Tool and runtime installs get first-class support**
pnpm now supports marking dev dependencies as `tool`s and installing npm packages or runtimes with `--save-tool`, linking only their commands instead of exposing full package trees. The same model was extended across runtime dependencies and protocol-based tools, with lockfile and virtual-store handling updated so project-local installs still share runtimes correctly.

### **Install, resolver, and lockfile performance improved**
A series of hot-path optimizations landed across verification, merging, resolution, and storage: lockfile verification skips dead work, branch lockfile merging folds in place, metadata and semver caches avoid redundant parsing, and store-index writes now apply backpressure. pnpr search/publication also gained bounded-concurrency I/O, trimming memory use and improving throughput on large or warm installs.

### **Deploy, offline, and dry-run behavior is tightened**
pnpm deploy now respects frozen lockfiles and dry-run before touching the target directory, and offline installs can resolve locked optional dependencies even when the current platform skips them and the store is missing metadata. Dry-run installs also stay read-only on repeat runs, while `run`/`exec` no longer trigger reinstall churn just because a scoped registry changed.

### **Resolver correctness and package edge cases were fixed**
This week fixed a broad set of resolution bugs: git dependencies now work with SHA-256 repositories and uppercase hashes, loose manifest versions and git tags are rejected instead of normalized, peer-range parsing handles explicit comparators, aliased peers resolve correctly under hoisted layouts, and tarball/file handling was improved for plain `.tar` archives and multi-member `.tgz` files. Auto-dedupe now covers peer-reachable deps too.

### **Security and shell-safety hardening**
Several sensitive paths were hardened, including same-origin HTTPS redirects preserving auth headers, stricter registry/API URL matching, safer bin shim generation when shebangs contain shell metacharacters, and fixes around Windows shim/path handling. Security patching also moved to the shared `@pnpm/security-patches` config dependency, reducing local patch drift.

### **Other misc changes**
- `pnpm pack` no longer includes its previous output tarball.
- Signal handling was fixed so foreground `pnpm run` scripts receive `SIGTERM` on Unix.
- YAML and manifest editing got more accurate handling for comments, booleans, and escaped content.
- `aqua:`/GitHub-tag tool resolution, licenses listing, SBOM output, and versioning behavior all saw smaller correctness fixes.
