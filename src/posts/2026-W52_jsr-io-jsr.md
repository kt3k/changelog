---
date: 2026-12-27
repo: jsr-io/jsr
period: weekly
slug: 2026-W52
period_label: "Dec 21–27, 2026"
size: M
title: "Publish reliability and caching get a practical cleanup"
excerpt: "Large publishes stop hitting worker OOMs, anonymous pages cache correctly again, and a dead Cloud Run OG stub is removed."
commits: 3
---

### **Publishing worker now handles large packages more reliably**
A memory optimization in the publish pipeline drops parsed ASTs for self-typed JS modules once banned-syntax checks finish, letting docs and fast-check rely on the generated `.d.ts` instead. This should keep very large publishes under the worker limit and avoid the repeated OOM/retry loop that was stalling them for hours.

### **Static and anonymous pages cache properly again**
Frontend and load balancer caching behavior was corrected so anonymous responses remain cacheable while authenticated pages are explicitly marked `private, no-store`. The fix removes the `Vary: Cookie`/`__cf_bm` regression, adds long-lived caching for `/assets/*`, and comes with tests to lock in the public vs authenticated split.

### **Dead Cloud Run OG stub removed**
The Cloud Run-specific `/og` stub and its Dockerfile were deleted after being identified as a hidden route shadowing the real endpoint and returning 503s. With the frontend no longer running on Cloud Run, this cleanup restores the actual OG route and removes the conflict.

### Other misc changes
- Cache-header plumbing refactor across frontend and LB
- Terraform and proxy header handling updates
