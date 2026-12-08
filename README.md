# bitchat gold trace examples

<!-- cover:start -->
## The issues in this repository

Each issue has its own folder with its own README and `reproduce.sh`. Pick one, open its folder, and follow "Reproduce it". The pictures are drawn from the recordings in that folder.

### [BitChat: `parseMentions` compiles its regular expression on every incoming message](controls/bitchat-mention-regex-compiled-per-message/)

BitChat is a peer-to-peer messaging app (Bluetooth mesh and Nostr) for iOS and macOS. Every incoming message is scanned for @mentions, and before PR 812 the scan compiled its regular expression again for every message, although the same pattern was already compiled once at startup elsewhere in the app. Wasted work on the busiest path. **Performance, resiliency.** Control case (fixed upstream); captured, not reproduced.

[![What goes wrong](controls/bitchat-mention-regex-compiled-per-message/diagrams/issue-flow.svg)](controls/bitchat-mention-regex-compiled-per-message/)

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix. There is no AppMap recorder for Swift; the README describes how it could be measured on macOS.

Details: [controls/bitchat-mention-regex-compiled-per-message/](controls/bitchat-mention-regex-compiled-per-message/).
<!-- cover:end -->

AppMap gold trace review cases for bitchat: each case folder holds the setup files Devin wrote (appmap.yml, the gold trace manifest, focused tests, setup scripts), the recordings, the review, and a `reproduce.sh` that rebuilds it.

How every case is built is in [PROTOCOL.md](PROTOCOL.md). Folder layout is the same as the original `evlawler/goldtrace-examples` repository, so relative paths in the scripts still work.

## Cases

- [`controls/bitchat-mention-regex-compiled-per-message`](controls/bitchat-mention-regex-compiled-per-message) — from `devin/1790200099-controls-crawl-fix-cases`

Copied from `evlawler/goldtrace-examples` on 2026-11-23. That repository is unchanged and still holds the full history and Devin's original branches.
