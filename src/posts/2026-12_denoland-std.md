---
date: 2026-12-31
repo: denoland/std
period: monthly
slug: 2026-12
period_label: "December 2026"
size: S
title: "Workflow hardening and security policy cleanup"
excerpt: "Pinned a privileged GitHub Action, restored PR title checks for forks, and clarified the repo’s security reporting policy."
commits: 3
---

### Security and CI hardening
**Pinned labeler workflow** — The PR labeler workflow now uses a commit-pinned `actions/labeler` release instead of a floating tag, reducing supply-chain risk. The docs also spell out why `pull_request_target` is required and that its use is narrowly allowed for this file.

**PR title validation moved to safer trigger** — Title checks now run on `pull_request` rather than `pull_request_target`, which avoids GitHub’s public-repo policy restriction while still validating titles for forked PRs.

### Security policy updates
**Clarified vulnerability handling** — The repository security policy was updated to explicitly state that vulnerability reports do not qualify for rewards. It also removed language implying fast resolution guarantees or writeup participation.

### Other misc changes
- No other notable code or documentation changes this month.
