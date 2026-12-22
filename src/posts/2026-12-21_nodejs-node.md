---
date: 2026-12-21
repo: nodejs/node
size: L
title: "QUIC hardening and test runner repeat mode"
excerpt: "QUIC gets a raft of default-limit and anti-spoofing changes, plus the test runner gains experimental repeat support."
commits: 27
authors: [jasnell, inoway46, nodejs-github-bot, Uziniii, aduh95, bmuenzenmeyer, farisbasha, hanityx, gurgunday, anshulsharma0707, islandryu, atlowChemi, ShogunPanda, avivkeller, WevertonCouto]
commit_authors: {"d70fbd6": jasnell, "e4e2bb3": jasnell, "dd34b57": jasnell, "914a668": jasnell, "eeaf962": jasnell, "376df4a": jasnell, "23af895": jasnell, "f83d199": jasnell, "681aee1": jasnell, "df1bc02": nodejs-github-bot, "191b858": inoway46, "c0aa0e2": inoway46, "469d603": aduh95, "27b3282": bmuenzenmeyer, "4038de0": farisbasha, "63a7a52": hanityx, "4eb2555": gurgunday, "6a4dc1a": anshulsharma0707, "85d992e": islandryu, "bcc01ea": atlowChemi, "86c68e6": ShogunPanda, "a24a9e0": inoway46, "eedb6cb": avivkeller, "386e957": WevertonCouto}
---

### **Experimental test repetition lands across the runner** (bcc01ea)
Node’s test runner now supports an experimental `repeat` option on `test()`, `it()`, `suite()`, `describe()` and `run()`, plus a new `--experimental-test-repeat` flag. Each repetition is reported separately with its own hooks and subtests, which is useful for surfacing flaky behavior.

### **QUIC defaults shift toward safer, less disruptive behavior** (dd34b57, e4e2bb3, 376df4a, f83d199)
QUIC’s address validation is now `'auto'` by default, only sending Retry packets under load, and the session-creation rate limit is disabled by default to avoid rejecting legitimate shared-IP traffic. The per-host model was also reworked to key limits by host rather than socket address, with updated docs and tests to match the new behavior.

### **QUIC gets stronger anti-spoofing and reflection defenses** (914a668, d70fbd6, eeaf962)
The endpoint now drops packets from common reflection-attack source ports, adds a dedicated stats counter for blocked reflection packets, and refines which responses are governed by per-host versus global limits. It also fixes a DoS edge case where unvalidated spoofed sessions could consume `maxConnectionsPerHost` before handshake validation, closing a gap that could let attackers pin host quota with dead sessions.

### **QUIC hashing and debug-build stability are hardened** (681aee1, 85d992e, 23af895)
Peer-controlled QUIC CIDs and stateless session tokens move to keyed SipHash, reducing the risk of hash-collision performance attacks. The day also includes a small debug-build crash fix in QUIC and a build-system change to compile Abseil with `NDEBUG` to match V8 and avoid ODR issues.

### **Crypto now rejects unauthenticated OCB/SIV decryptions** (86c68e6)
`Decipher.final()` now explicitly fails when OCB or AES-SIV decryption is attempted without an auth tag, instead of relying on OpenSSL’s inconsistent behavior. That makes the error deterministic across OpenSSL versions and closes a correctness hole in authenticated crypto handling.

### **Stream writable nextTick scheduling is corrected** (4eb2555)
A precedence bug in `Writable` caused the destroyed-state check to test the wrong bit, which could schedule `process.nextTick()` incorrectly for object-mode writes. The fix preserves expected scheduling for destroyed byte-mode streams and avoids spurious async work.

### **Permission heap-profile restore handling is fixed** (191b858)
Heap-limit restoration for deferred heap-profile write failures now happens at the right time so the process reports `ERR_ACCESS_DENIED` instead of aborting early with OOM. The regression test covers the error path and the GC/restore ordering.

### **HTTP proxy HTTPS requests now send SNI** (6a4dc1a)
HTTPS proxy connections now include SNI, which improves compatibility with TLS endpoints behind proxies. The change is small but important for correctness with modern virtual-hosted TLS setups.

### **More direct SBOM dependencies are recorded** (27b3282)
The SBOM generator now pulls in more direct dependencies, and its test data was updated accordingly. This improves supply-chain metadata completeness without changing runtime behavior.

### **Docs and tooling cleanup** (4038de0, 63a7a52, a24a9e0, eedb6cb, 386e957, 469d603, c0aa0e2, df1bc02)
Documentation was updated for new errors, module hook examples, collaborator guidance, and the new documentation index. CI/workflow tweaks, fixture refreshes, and a few test-only updates round out the day.
