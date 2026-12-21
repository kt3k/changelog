---
date: 2026-12-20
repo: jsr-io/jsr
period: weekly
slug: 2026-W51
period_label: "Dec 14–20, 2026"
size: L
title: "JSR shifts security reporting and Cloudflare runtime"
excerpt: "Private vuln disclosure, safer PR title checks, and a major move of background jobs to Cloudflare while dropping edge rate limits."
commits: 4
---

### **Security and PR workflows hardened**
JSR updated its vulnerability reporting path to use private GitHub security advisories for registry, API, and website issues, replacing the old public disclosure page and clarifying confidentiality expectations. In parallel, the PR title validation workflow was moved off `pull_request_target` and onto `pull_request`, avoiding GitHub’s public-repo Actions policy block while still supporting reopened PRs.

### **Major Cloudflare backend migration**
Background processing was reworked to run on Cloudflare queues, cron triggers, and a dedicated tasks worker instead of Cloud Tasks, Cloud Scheduler, and Cloud Run. This is a substantial infrastructure shift that changes how jobs are dispatched, built, and monitored, and it came with CI/build updates plus dependency and config cleanup for the new worker split.

### **Edge traffic controls were loosened**
The load balancer no longer enforces per-IP frontend rate limits, including the stricter limit previously applied to docs/diff/source routes. The related route-detection and guard code was removed, materially changing how anonymous traffic is throttled at the edge.

### Other misc changes
- FAQ security-reporting guidance was updated to match the new advisory policy.
- Small docs, test, and workflow cleanups accompanied the Cloudflare migration.
