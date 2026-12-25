---
date: 2026-12-24
repo: nodejs/node
size: L
title: "Hashing, dispatch, and IPC fixes land"
excerpt: "Big buffer hashing additions headline a day of correctness fixes across events, child process IPC, tracing, and V8 updates."
commits: 21
authors: [Renegade334, anonrig, ShogunPanda, jasnell, ychuhai, legendecas, JuHyeong424, vincentKiee, daniellockyer, tamird, inoway46, mcollina, nodejs-github-bot, lightning4747, yohannesjoya, dsanders11, mbaizhakyp, avivkeller]
commit_authors: {"2315006": nodejs-github-bot, "5654763": dsanders11, "da77de9": jasnell, "dfcaaf3": Renegade334, "116e784": ychuhai, "49fb88f": legendecas, "c497492": JuHyeong424, "d58f642": vincentKiee, "10d0e7f": daniellockyer, "bf47c33": Renegade334, "3bbf2ae": tamird, "c3c9fcd": inoway46, "c9599ee": anonrig, "41f0a34": mcollina, "e576460": anonrig, "22ab4e2": lightning4747, "b806222": yohannesjoya, "6eff5d6": ShogunPanda, "bc07811": ShogunPanda, "57c7794": mbaizhakyp, "e50f85f": avivkeller}
---

**buffer gets fast one-shot rapidhash and siphash APIs** (da77de9)
Node now exposes `buffer.rapidHash()`, `buffer.sipHash13()`, and `buffer.sipHash24()` for TypedArray and UTF-8 string inputs. The new APIs are positioned as fast non-crypto hashing primitives for hash tables, with docs, benchmarks, and tests covering behavior and tampering cases.

**EventTarget now keeps events dispatching across all listeners** (116e784)
The internal dispatch loop no longer clears the dispatching flag after the first listener, which had broken `currentTarget`, `eventPhase`, `composedPath()`, and re-dispatch behavior for later listeners. The fix also makes cleanup `try/finally`-safe so the flag is cleared even if a listener throws.

**Advanced child process serialization no longer crashes on index keys** (b806222)
Host objects sent with `serialization: 'advanced'` now request own property names as strings, matching JS object spread semantics. This fixes a process crash when a host object such as `MessagePort` has numeric index properties.

**Sparse array partial deep equality now handles extra properties correctly** (d58f642)
`assert.partialDeepStrictEqual()` was comparing non-index sparse-array properties in the wrong place, which could both accept mismatches and reject equivalent arrays with different insertion order. The comparison logic now separates index entries from other own properties and adds coverage for sparse-array edge cases.

**Perfetto tracing teardown waits for the final read to finish** (49fb88f)
The tracing agent now waits until the session has stopped and no read is in progress before tearing down the reader, preventing dropped final trace chunks and use-after-free risk. A new cctest exercises the stop/read race explicitly.

**Repl default commands can now be suppressed** (e50f85f)
The REPL gains support for disabling its built-in default commands, with docs and tests updated accordingly. This is a user-visible behavior change for REPL customization.

### Other misc changes
- V8 patched to 15.9.128.73 (2315006)
- SQLite limit config adds `SQLITE_LIMIT_CTES` (dfcaaf3)
- zlib build enables x64 deflate optimizations (10d0e7f)
- Stream abort helper now rejects `null` signals cleanly (22ab4e2)
- Perfetto tracing reader teardown race fix support code and test (49fb88f)
- CLI/doc link and API wording updates for HTTPS, TLS, crypto, diagnostics_channel, errors, and test docs (6eff5d6, bc07811, 57c7794, 5654763)
- Several test-only deflakes and maintenance tweaks, including DNS timeout, HTTPS agent, SBOM, tick-processor, mock restore, and clang workflow cleanup (c9599ee, 41f0a34, e576460, bf47c33, 3bbf2ae, c497492, c3c9fcd)
