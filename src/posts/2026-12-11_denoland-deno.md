---
date: 2026-12-11
repo: denoland/deno
size: M
title: "Stronger EC public-key validation on import"
excerpt: "Deno now validates raw EC public keys during import, tightening WebCrypto EC handling and adding regression coverage."
commits: 1
authors: [panva]
commit_authors: {"cce5534": panva}
---

### **Validate raw EC public keys on import** (cce5534)
Deno now checks imported EC public keys with the curve-specific sec1 parser before accepting them, instead of only parsing the bytes loosely and returning them unchanged. This tightens WebCrypto import handling for P-256, P-384, and P-521 and rejects invalid points earlier.

The change also simplifies the EC import path by centralizing validation for raw and JWK public keys, and adds unit tests to cover the new rejection cases.

### Other misc changes
- None
