---
date: 2026-12-01
repo: denoland/deno
size: S
title: "Deno bumps semver and URL handling"
excerpt: "A dependency update to deno_semver 0.10.2 also tweaks URL serialization around npm/jsr refs and adjusts URL tests."
commits: 1
authors: [bartlomieju]
commit_authors: {"ed6ff86": bartlomieju}
---

### Other misc changes
- Dependency bump: deno_semver to 0.10.2 (ed6ff86)
- URL serialization tweak for `npm:/` and `jsr:/` package refs to preserve unencoded references when round-tripping (ed6ff86)
- URL test expectation updates for changed parsing/serialization behavior (ed6ff86)
