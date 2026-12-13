---
date: 2026-12-12
repo: nodejs/node
size: L
title: "Node adds jsonc and speeds up internals"
excerpt: "A major day of new experimental JSONC support plus broad AbortSignal hardening and performance work across JSON and FFI paths."
commits: 22
authors: [jasnell, trivikr, marco-ippolito, aduh95, IlyasShabi, pimterry, inoway46]
commit_authors: {"9790125": jasnell, "21450ed": marco-ippolito, "a047f8a": aduh95, "8e01330": IlyasShabi, "47471bc": pimterry, "a71feac": jasnell, "db40dce": jasnell, "d7dbd74": jasnell, "53e56fe": jasnell, "e0bdc4e": jasnell, "51647dd": inoway46, "a8b5a64": trivikr, "b2a2a24": trivikr, "cc34e8c": trivikr, "ffbf2e3": jasnell, "cdbb3f7": jasnell, "2ae645c": jasnell, "6e70b8b": jasnell, "617f8be": jasnell, "a262b0a": jasnell}
---

### **Experimental `node:formats/jsonc` lands** (53e56fe)
Node now ships an experimental `node:formats/jsonc` module behind `--experimental-jsonc`. Its `parse()` accepts JSON with comments and trailing commas, strips them, and then delegates to `JSON.parse()`, with docs, CLI wiring, and tests added.

### **JSONC stripping gets a big SIMD performance pass** (9790125, db40dce, d7dbd74, a71feac, e0bdc4e)
The comment-stripping implementation was added and then aggressively optimized: the code now preserves error offsets, skips unchanged blocks, uses SSE2/NEON and AVX2 where available, and handles comments/trailing commas within SIMD blocks instead of falling back early. Benchmarks were added to track sparse JSONC cases, making this a substantial parsing/perf improvement.

### **AbortSignal internals are hardened and made more compatible** (617f8be, 6e70b8b, a262b0a, 2ae645c, cdbb3f7, ffbf2e3)
Abort handling was refactored to use internal abort algorithms and private AbortSignal state instead of public getters/events, reducing opportunities for userland interference and fixing retention issues around `AbortSignal.any()` and timeouts. The APIs now also accept AbortSignal-like polyfills in several places, broadening compatibility while tightening internals.

### **FFI Fast API wrappers get major call-path optimizations** (a8b5a64, b2a2a24, cc34e8c)
Fast API wrapper code was streamlined by resolving argument types once, using exact-arity wrappers, and avoiding dictionary-mode state objects. These changes reduce per-call overhead and should improve hot FFI call performance.

### **OpenSSL ECC acceleration enabled for supported builds** (47471bc)
Node now enables OpenSSL’s `ec_nistp_64_gcc_128` path on supported 64-bit little-endian GCC/Clang builds. That significantly speeds up large-key ECC operations such as P-224, P-384, and P-521.

### Other misc changes
- CodeQL workflow timeout fix and cache handling updates (51647dd)
- `gh` made optional in `review_backport.sh` (a047f8a)
- VFS Dirent type fix in composable provider (8e01330)
- GPG key rotation entry for Marco Ippolito (21450ed)
