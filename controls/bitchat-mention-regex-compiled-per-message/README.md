# BitChat: `parseMentions` compiles its regular expression on every incoming message

<!-- cover:start -->
## At a glance

BitChat is a peer-to-peer messaging app (Bluetooth mesh and Nostr) for iOS and macOS. Every incoming message is scanned for @mentions, and before PR 812 the scan compiled its regular expression again for every message, although the same pattern was already compiled once at startup elsewhere in the app. Wasted work on the busiest path. **Performance, resiliency.** Control case (fixed upstream); captured, not reproduced.

![What goes wrong](diagrams/issue-flow.svg)

## Recordings

This case was captured from the upstream fix and has not been reproduced or recorded with AppMap yet. The issue graph is drawn from the code at the commit before the fix. There is no AppMap recorder for Swift; the README describes how it could be measured on macOS.

How it could be recorded: [Recording](#recording).

## Where to look

The defect and the fix are quoted from the code in the sections below; the fix itself is in [`files/fix.diff`](files/fix.diff).

---
<!-- cover:end -->

upstream       permissionlesstech/bitchat
    what it is     Peer to peer messaging app over Bluetooth mesh and Nostr, for iOS and
                   macOS. Every incoming message is scanned for `@nickname` mentions
    stack          Swift, SwiftUI, Foundation `NSRegularExpression`
    BASE           eb35608fa1b3bb4367514ab829163c65341d0885   parent of the fix
    HEAD           fb43a8b0f50ee033d838a1dda0596d5534ba9d66   "Reuse cached mention regex in
                                                              parseMentions (#812)", 2025-10-17
    pull request   https://github.com/permissionlesstech/bitchat/pull/812
    taxonomy       AI-Q14  startup work moved into the request path, a compile or load runs
                           on every call
    crawl record   files/crawl-record.json (agent: OpenAI_Codex, kind: fixes, confidence: medium)
    status         captured, not reproduced
    recordable     not on Linux. Swift app, no AppMap agent. See "Recording" below

HEAD is the fix. The defect is on BASE.

## The defect, read from the code at BASE

`bitchat/ViewModels/ChatViewModel.swift`:

```swift
private func parseMentions(from content: String) -> [String] {
    let pattern = "@([\\p{L}0-9_]+(?:#[a-fA-F0-9]{4})?)"
    let regex = try? NSRegularExpression(pattern: pattern, options: [])
    let nsContent = content as NSString
    let nsLen = nsContent.length
    let matches = regex?.matches(in: content, options: [], range: NSRange(location: 0, length: nsLen)) ?? []
    ...
```

`NSRegularExpression(pattern:)` compiles the pattern each time it is called.
`parseMentions` runs on the receive path for every message, and the same pattern is
already compiled once at type load as `Regexes.mention` in
`bitchat/Services/MessageFormattingEngine.swift` (`static let mention = SafeRegex.compile(...)`).
So the receive path pays a compile per message for a value that exists as a static. The
shape is the taxonomy's: one-time work sitting inside a per-call function, with the
one-time version of the same work present elsewhere in the program (a duplicate path).

## The fix

The two lines become `let regex = Regexes.mention` and the optional chaining goes away.
The same PR also rewrites an LRU trim in `GeoRelayDirectory.swift`, which the crawl
record does not cover. Full diff in `files/fix.diff` (ChatViewModel.swift only).

## Why nothing names it

CWE-1050 ("excessive platform resource consumption within a loop") is the nearest and
is a class-level match at best. Profilers see the cost, not the duplication. In a trace
it is the shape: `NSRegularExpression.init` as a child of `parseMentions` on every message
on BASE, and never on HEAD, with `Regexes.mention` initialised once per process on both.

## Recording

There is no AppMap agent for Swift. What could be done later:

1. On a macOS machine, an XCTest that feeds N messages through `parseMentions` (it is
   `private` at BASE, so through the public receive path or with `@testable import`) under
   Instruments' Time Profiler or `os_signpost`. Count `NSRegularExpression.init` samples.
   BASE: N. HEAD: 0 in the test, 1 at type load.
2. A `measure {}` XCTest block gives wall time only, which is a count in disguise and not
   the shape.

Both need Xcode. This case is documented for the taxonomy and is not part of the Linux
recording set.

## What is in this folder

    README.md                 this file
    files/crawl-record.json   the AI-Q14 crawl record, verbatim
    files/fix.diff            the fix, bitchat/ViewModels/ChatViewModel.swift only
