---
date: 2026-12-13
repo: pnpm/pnpm
period: weekly
slug: 2026-W50
period_label: "Dec 7–13, 2026"
size: L
title: "pnpm broadens toolchain support and hardens install correctness"
excerpt: "Major new support for Maven, Rustup, and saved tools lands alongside a wave of resolver, lockfile, audit, and release-flow fixes."
commits: 122
---

### **Toolchain support expands across ecosystems**
This week pnpm made a big push toward becoming a general toolchain manager, not just a Node package manager. `crate:` devDependencies now build into `node_modules/.bin`, `rustup@tool:*` is supported as a tool dependency, and `pnpm add --save-tool` can persist `crate:`, `aqua:`, and `gh-release:` selectors directly. `pnpr` also added Maven registry support, while its hosted-registry story grew with signed publication statements and immutable cached tarballs.

### **Install, resolver, and lockfile correctness tightened**
Several fixes targeted subtle install-state bugs that could produce misleading or stale lockfiles. pnpm now refuses to persist state after strict peer failures, handles interrupted installs more safely, trusts symlinked workspace projects in frozen mode, and catches nested peer requirements during upgrades. Frozen installs also became stricter about missing optional deps and normalized override paths, while catalog and git dependency resolution was made more consistent. Resolver behavior was improved for wildcard ranges, stale workspace links, and empty integrity values.

### **Performance and policy improvements**
Resolution got faster for version-heavy packages by ranking packument versions once instead of repeatedly rescanning them. The override staleness check now uses less memory, and lockfiles/freshness checks skip some unnecessary `configDependencies` patch hashes. On the policy side, `minimumReleaseAge` now applies to crate tools too, and `allowBuilds` understands crate-specific approvals.

### **Audit, SBOM, and release workflows improved**
Audit and remediation flows were strengthened in multiple places: `audit --fix=override` now rewrites vulnerable overrides, hyphen-range advisories can be auto-fixed, and static security-patch config works without `pnpmfile.mjs` hooks. SBOM output was corrected for both global virtual store and per-project lockfile layouts so metadata is reported from the right install state. Release automation also got sturdier with provenance retry handling, better intent-file cleanup, and a macOS release workflow switch away from `cross`.

### **Shell, Windows, and CI reliability fixes**
Windows placeholder shims, MSYS entry paths, atomic-write temp handling, shell-emulator dotfile globbing, and recursive script stdin behavior all received fixes. There were also improvements to `pnpm deploy`, `pnpm pack/publish`, `dlx` cache keying, `pipeline` caching, and `pnpm sbom --split`, plus assorted CI and documentation updates.

### Other misc changes
- Release metadata, changelog, and docs refreshes
- Dependency and toolchain version bumps
- Minor test coverage and flake-reduction work
- Small internal refactors and lint cleanups
