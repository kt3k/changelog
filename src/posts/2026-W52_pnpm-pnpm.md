---
date: 2026-12-27
repo: pnpm/pnpm
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: L
title: "pnpm hardens installs, permissions, and release tooling"
excerpt: "A week of installer reliability fixes, tighter permissions/access controls, and richer release/SBOM tooling."
commits: 61
---

### Installer reliability and correctness got the biggest attention
**Peer resolution, hoisting, and frozen installs were hardened** — pnpm fixed peers hidden behind dependency cycles, stopped hoisted installs from duplicating peers the project already provides, and made frozen installs preserve missing-lockfile failures instead of recreating state behind the error.

**Install performance and memory usage improved** — the installer now releases memory sooner and keeps less registry metadata resident, cutting peak usage on constrained machines and large/fast-registry installs.

**Cleanup and summary behavior were made more accurate** — `pnpm clean` now removes recursive task-run state, `pnpm store prune` handles damaged local slot cycles, and install summaries no longer count skipped optional dependencies as removed.

### Permissions, registry access, and policy controls were tightened
**pnpr access controls were hardened** — hosted registries now start with no default access, `$anonymous` grants are rejected, and a new `pnpm permissions check` subcommand lets CI enforce pending build approvals and skill approvals without mutating installs.

**Age-based release policy became more expressive** — release-age settings are now grouped under `agePolicy`, with shorthand durations and nested controls for failure handling and excluded packages, while `pnpm update --no-save` now reports the specific immature versions blocking an update.

**More release-age edge cases were corrected** — pnpm now handles partial publish-time maps more safely, avoids surprising prerelease jumps when stable releases are hidden, and improves messaging around extreme or missing timestamps.

### Release, registry, and tooling workflows became more capable
**Mirroring support expanded across pnpr and tool fetchers** — GitHub release mirroring now covers `gh-release:` and `aqua:` tools via GitHub-shaped mirrors, while pnpr also gained general file-mirroring support for upstreams like Node.js and Bun.

**Publishing and package metadata were cleaned up** — `pnpm publish` now records `gitHead`, pack/publish normalize repository URLs, and package-json field deletion preserves key order so `exports` behavior doesn’t change unexpectedly.

**SBOM and audit output gained better fidelity** — `pnpm sbom` now uses real source purls for non-npm tools and can optionally gather CycloneDX license texts, while audit JSON preserves CVSS data.

### Other misc changes
- `pnpm outdated --long` now shows package age and JSON publish timestamps.
- `pnpm run` skips pre/post hooks under `ignoreScripts`.
- Interactive prompts now handle application cursor-mode arrow keys.
- JSON error output includes the underlying failure cause.
- Registry metadata deserialization now tolerates duplicate top-level keys.
- SQLite symbol collision, Cargo 401 challenge, and Deno checksum-fetch fixes landed in pnpr.
- Misc docs, tests, dependency bumps, and workflow maintenance.
