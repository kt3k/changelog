---
date: 2026-12-20
repo: denoland/std
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: S
title: "Std hardens CI workflows and clarifies security policy"
excerpt: "GitHub Actions got safer with pinned workflows and a PR-title check fix, while the security policy now clearly states there’s no bug bounty."
commits: 3
---

### CI and workflow security hardening
**Pinned labeler workflow** — The PR labeler now uses a commit-pinned `actions/labeler` release instead of a floating tag, reducing supply-chain risk and documenting why `pull_request_target` is needed for that file.

**Safer PR title validation** — The title check moved from `pull_request_target` to plain `pull_request`, which avoids GitHub’s policy block for public repos and restores the check for forked PRs.

### Security policy update
**Clarified vulnerability reporting terms** — The repository security policy now explicitly says vulnerability reports are not eligible for rewards, and it removes language about guaranteed fast resolution or writeup participation.

### Other misc changes
- No other changes this week.
