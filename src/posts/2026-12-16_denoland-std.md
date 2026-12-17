---
date: 2026-12-16
repo: denoland/std
size: M
title: "GitHub Actions tightened, security policy clarified"
excerpt: "CI workflows were adjusted for GitHub’s new public-repo policy restrictions, and the security policy now explicitly says there’s no bug bounty."
commits: 3
authors: [piscisaureus]
commit_authors: {"e2aa1cc": piscisaureus, "77b2eff": piscisaureus, "caf2d63": piscisaureus}
---

### **Pin labeler workflow to a commit and document its privileged trigger** (e2aa1cc)
The PR labeler now uses a commit-pinned `actions/labeler` release instead of a floating tag, reducing supply-chain risk. The workflow also explains why `pull_request_target` is required here and notes the org-level policy that allows it only for this file.

### **Move PR title validation off `pull_request_target`** (caf2d63)
The title check now runs on plain `pull_request`, which is enough because it only reads the PR title. This avoids GitHub’s public-repo `pull_request_target` policy block and restores the check for forked PRs.

### **Security policy now states there is no bug bounty** (77b2eff)
The repository security policy was updated to explicitly say vulnerability reports do not qualify for rewards. It also removed language promising fast resolution and writeup participation.

### Other misc changes
- None.
