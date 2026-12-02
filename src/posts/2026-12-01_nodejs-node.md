---
date: 2026-12-01
repo: nodejs/node
size: L
title: "Signals, HTTP fixes, and major deps refresh"
excerpt: "Node --run now propagates signals and exit codes; HTTP/2 compat, dotenv parsing, QUIC reset handling, and several core deps were updated."
commits: 15
authors: [nodejs-github-bot, Renegade334, araujogui, christianaurichzm, panva, lazerg, jasnell, inoway46, aduh95]
commit_authors: {"020cb3c": araujogui, "0298e45": christianaurichzm, "dc09712": lazerg, "925b0fa": jasnell, "408fdc5": inoway46}
---

### **node --run now forwards signals and preserves exit status** (020cb3c)
`node --run` now forwards SIGINT, SIGTERM, SIGHUP, and SIGQUIT to the script on POSIX and waits for it to exit, matching `npm run`-style behavior more closely. It also returns the script's real exit code or re-raises the terminating signal instead of flattening failures into `1`, which makes shell-script orchestration and Ctrl+C handling much more reliable.

### **http2 compat request destroy now tears down the stream** (408fdc5)
Destroying an `Http2ServerRequest` before it has been fully read now destroys the underlying `Http2Stream`, so the response can no longer be sent after the request is explicitly aborted. The compat layer also avoids double-close behavior, and the docs/tests were updated to match the more http1-like semantics.

### **dotenv parsing correctly handles empty values and indented comments** (0298e45)
`util.parseEnv()` now treats `KEY=` with trailing spaces/tab characters as an empty value without accidentally consuming the next line, and it normalizes `export KEY=` correctly. It also consistently ignores comments indented with spaces after any line type, fixing several edge cases in environment-file parsing.

### **QUIC stateless reset tokens no longer outlive their session** (925b0fa)
Locally generated stateless reset tokens are no longer registered in the endpoint's peer-token map, which prevents dangling pointers after session teardown. This closes a correctness and safety hole where packets for unknown connection IDs could be misrouted to a destroyed session instead of triggering a proper stateless reset.

### **DNS resolve now reports unwritable reply failures** (dc09712)
`ares_dns_write()` failures are now propagated instead of being dropped on the floor. That means DNS resolution can surface write-path failures correctly rather than masking them as success.

### **Other misc changes**
- V8 patched to 15.8.62.81.
- Simdjson updated to 5.3.0.
- Undici updated to 8.14.0 with docs/API refreshes.
- Zlib updated to 1.4-02826db.
- OpenSSL CLI header copy logic fixed for newer OpenSSL.
- libffi vendored docs/testsuite removed.
- NSS repository location updated in cert tooling.
- Nixpkgs and WPT data refreshed.
- Minor GCC warning and dependency-version maintenance updates.
