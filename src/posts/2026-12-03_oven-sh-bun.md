---
date: 2026-12-03
repo: oven-sh/bun
size: L
title: "Bun gets DNS parity and Windows/AOT fixes"
excerpt: "Major DNS compatibility work lands alongside Windows input/path fixes, AOT startup corrections, and a compile→build CLI change."
commits: 17
authors: [dylan-conway, alii, robobun, sosukesuzuki]
commit_authors: {"2388093": dylan-conway, "c41ecd0": dylan-conway, "7a30511": dylan-conway, "40846e1": alii, "f9e3a65": dylan-conway, "db34a30": dylan-conway, "9b9b478": dylan-conway, "75c2fc7": dylan-conway, "9ad3191": dylan-conway}
---

**node:dns gains Node.js 26 parity** (2388093)
Bun’s DNS layer was substantially expanded to match Node.js 26.12.1, including new APIs like `resolveTlsa()`, broader record/value handling, and tighter validation/error behavior. The change also updates types, docs, and the resolver-backed implementation so `node:dns` behaves more like upstream and is easier to test and stub.

**`bun build --library` replaces `bun compile --library`** (40846e1)
The library packaging workflow moved from `bun compile` to `bun build`, with CLI flags, completions, docs, and tests updated accordingly. This is a user-facing command-line change that shifts where package builds are configured and makes the library mode part of the build command rather than the compiler.

**Windows stdin now handles sockets, pipes, and console input correctly** (db34a30, 75c2fc7, 9ad3191, f9e3a65)
A set of Windows fixes restores stdin behavior for sockets and disconnected pipes, improves raw-mode console reads so queued input is delivered promptly, and fixes surrogate-pair path handling in Windows file APIs. These are practical regressions from the Rust-on-Windows rewrite that affected real input and filesystem workflows.

**AOT startup and WebKit pin update for Linux and Windows** (7a30511, c41ecd0)
Bun advanced its WebKit dependency to newer upstream commits and pulled in the corresponding engine changes, including AOT fixes for Windows memory behavior. The AOT runtime also got Linux startup corrections for systemd syscall filtering, SELinux, and execute-only binaries, making compiled executables more reliable across environments.

**`get_fd_path` is being removed from install and bundler flows** (9b9b478)
The code now carries known paths forward instead of asking the OS for the path of an already-open file or directory, which avoids failures on systems without `/proc` or drive-letter mappings. This is a significant internal refactor for install and bundler plumbing that removes a fragile platform dependency.

### Other misc changes
- Test race fixes across bake/watch/worker/socket/timing/CLI suites (6 commits)
- More Windows AOT/compile test coverage and cleanup
- PM diff formatting tweak for carriage returns
- DNS docs and type updates
- WebKit pin metadata refresh
- Minor internal refactors and test adjustments
