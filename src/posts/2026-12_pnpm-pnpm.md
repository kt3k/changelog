---
date: 2026-12-31
repo: pnpm/pnpm
period: monthly
slug: 2026-12
period_label: "December 2026"
size: L
title: "pnpm hardens installs while expanding tool and registry support"
excerpt: "December brought toolchain installs, stronger security/policy controls, faster resolution, and major pnpr registry upgrades."
commits: 537
---

### Major install, tool, and lockfile expansions
**Tool-first workflows became first-class** — pnpm added `aqua:`, `gh-release:`, `crate:`, and `rustup` tool dependencies, plus `--save-tool`, direct global installs, and better `outdated`/`update --latest` support. Tool archives now preserve links, cache more aggressively, and can be sourced from GitHub tags or mirrors.
**Platform- and policy-aware resolution got much stricter** — `supportedArchitectures` was split into resolve/fetch/required modes, lockfile/runtime selection was fixed across CPUs and architectures, and new age policy grouping (`agePolicy`) plus `minimumReleaseAge` enforcement now apply consistently to runtimes, tools, and package updates.
**Frozen installs and deploys are safer** — lockfile handling tightened around strict peers, missing optional deps, branch lockfiles, outside-workspace publish dirs, and offline deploy/install flows, reducing cases where pnpm would silently accept stale or inconsistent state.

### Security and trust hardening
**Command execution and output are safer** — lifecycle scripts now default to an absolute shell, `pnpm view` strips control characters, bin shims avoid unsafe shebang interpolation, and several terminal/progress paths were hardened against injection or spoofing.
**Permissions and provenance were expanded** — capability-scoped permissions replaced older approval commands, `pnpm permissions check` was added for CI, `allowBuilds`/`permissions` cleanup got prune support, and release provenance / attestation flows were strengthened across pnpm and pnpr.
**Security patching is more declarative** — static `configDependencies` now carry `patchedDependencies` and audit remediations without requiring hooks, while audit/fix flows were improved to rewrite vulnerable overrides, preserve JSON detail, and better classify ignored or unknown advisories.

### pnpr and registry ecosystem growth
**pnpr became a more complete registry platform** — it gained Maven repository support, GitHub-release/file mirroring, Cargo auth challenges, hosted release statements, immutable/cached tarball serving, and stronger access defaults. The web UI and container packaging also moved toward self-contained, production-friendly builds.
**Registry behavior is more compatible and configurable** — repeated packument keys, auth redirects, missing publish timestamps, and GitHub API fallbacks were handled more robustly, while new mirror and trust settings reduced dependency on upstream availability.

### Performance, correctness, and developer ergonomics
**Install and resolver hot paths sped up** — pnpm reduced lockfile verification work, improved packument/version scanning, bounded memory in store writes and override checks, and trimmed redundant metadata requests across installs, fetch, and dlx.
**Common workspace workflows got less brittle** — recursive runs now handle signals and shutdowns better, `pack`/`publish`/`version` fixed several workspace and output edge cases, SBOM output became more accurate, and YAML/manifest editing preserved ordering and comments more reliably.

### Other misc changes
- Global shim repair and doctor checks were added for broken or stale pnpm shims.
- `pnpm clean`, `store prune`, `dlx`, `licenses list`, `why`, `list`, and `dist-tag add` all picked up smaller behavior fixes.
- Windows, WASM/WebContainer, and shell-emulator edge cases were repeatedly hardened.
- Many docs, CI, release, and dependency/toolchain updates landed throughout the month.
