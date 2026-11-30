---
date: 2026-11-29
repo: pnpm/pnpm
period: weekly
slug: 2026-W48
period_label: "Nov 23–29, 2026"
size: L
title: "pnpm expands Rust support while hardening installs and trust"
excerpt: "This week adds global crate/toolchain workflows, sharper audit/approve UX, and a long list of install, tarball, and security fixes."
commits: 134
---

### **Rust and crate workflows land in pnpm**
pnpm added first-class support for Cargo crates as global packages and runnable specs: `pnpm add -g crate:<name>` can build and link crate executables, `pnx crate:<name>` can fetch and run them offline, and global crate installs can bundle `rustup` for portability. Rust support also improved around toolchain handling, update automation, and shim resolution, including honoring `+toolchain`/`RUSTUP_TOOLCHAIN` overrides and bumping pinned `rust-toolchain.toml` files during `update --latest`.

### **Installs, manifests, and lockfile checks got much stricter and more reliable**
pnpm tightened a lot of core correctness paths: frozen installs now tolerate equivalent local override paths, install verification records the exact manifests/settings it used, filtered fetch/install flows respect shared lockfiles, and workspace/local manifest handling now consistently recognizes `package.yaml` and `package.json5`. The lockfile and package-ID logic also got harder to spoof, with tarball/git/directory names no longer forgeable into registry-style IDs.

### **Tarball handling and package trust were hardened**
Several changes brought tarball parsing and download behavior closer to npm/node-tar: malformed archive shapes are now handled or rejected consistently, `store add` copes with legacy metadata and symlinked tarballs, and package tarball downloads now honor explicit HTTP registry credentials safely. The week also added support for tarball trust/policy edge cases, including safer SHASUM parsing, improved unpublished-package handling in `view/info`, and a security fix removing an AI-based issue triage workflow that had unnecessary credential exposure.

### **Audit, approve, and install output became more useful**
pnpm expanded its audit surface with `audit engines` and `audit deprecations`, while `pnpm approve` got more granular interactive permission selection and repository-scoped Git approvals. Install output was also cleaned up substantially: summaries are shorter, warnings and script output moved into a footer, and first-run summaries now only list actual changes.

### **Store, runtime, and config fixes reduce footguns**
The runtime workflow gained `runtime unset`, downloaded runtimes now carry license metadata, `pnpm view node` resolves against the Node release index, and `config set` can update nested YAML fields while preserving quote style and special characters. Store pruning, bin linking, binary patching, interrupted atomic writes, CA config display, and several workspace/deploy edge cases were all fixed to make day-to-day operations more predictable.

### **Other misc changes**
- pnpr gained better routing/cache metrics, more reliable port-zero handling, and fewer connection races.
- `pnpm pack` now accepts package specs, and SBOM output is deterministic.
- Shared-store bin shims, rebuild behavior, and catalog updates were corrected.
- Miscellaneous dependency bumps, docs updates, and test/CI refactors landed throughout the repo.
