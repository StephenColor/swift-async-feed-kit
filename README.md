# AsyncFeedKit

**A zero-hitch feed engine for UIKit** — background CoreText layout, ImageIO downsampling, single-flight decode pooling and run-loop batched cell updates. Pure Swift, UIKit only, no SwiftUI, no dependencies.

![AsyncFeedKit](assets/banner.svg)

> **$2.90** — one-time commercial license. [Buy on Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit).

---

## What it solves

A UIKit feed cell normally does four expensive things on the main thread while the user is dragging:

| Main-thread cost | What AsyncFeedKit does instead |
|---|---|
| Text measured with `boundingRect` / `sizeThatFits` | Measured with CoreText in a detached task, delivered as an immutable `FeedLayoutSnapshot` |
| 4000 × 3000 JPEG decoded in the cell (≈48 MB bitmap) | ImageIO produces an exact-size thumbnail; the full bitmap never exists |
| Ten cells requesting the same avatar → ten decodes | Single-flight: one decode per `(key, pixelSize, scale)` |
| Every completion touches UIKit immediately | Coalesced into one run-loop turn with a per-turn budget |

## The four modules

![Architecture](assets/pipeline.png)

**`AsyncLayoutEngine`** (actor)
CoreText measurement for text, media frames from the aspect ratio (with a max-height clamp), flowing tag chips, RTL flow, Dynamic Type resolved on the main actor before layout, plus generation tokens that reject stale frames after a width or font-size change. Bounded parallelism and a snapshot cache.

**`ImageDecodePool`** (`@unchecked Sendable` class, actor-backed state)
`CGImageSourceCreateThumbnailAtIndex` with `kCGImageSourceThumbnailMaxPixelSize` and `kCGImageSourceShouldCacheImmediately`; single-flight request coalescing; priority-ordered, bounded decoding; cancellation when the last waiter leaves; two-tier byte-budget LRU that purges itself on memory warnings.

**`RunLoopTransactionScheduler`**
A `CFRunLoopObserver` on `.beforeWaiting` (common modes) that drains main-actor transactions once per turn, coalescing by key so one cell gets one update. Since 1.1.0 each turn is bounded by a count budget and an optional monotonic `timeBudgetPerTurn`, records a `StopReason` (`.countBudget`, `.timeBudget`, `.empty`, `.cancelled`), interleaves keyed and unkeyed work keyed-first so UI-critical keyed updates cannot be starved, and reports split metrics (`pendingKeyed` / `pendingUnkeyed`, `executedKeyed` / `executedUnkeyed`, `manualFlushes`, `lastStopReason`, `stopReasons`) alongside the original four counters.

**UIKit integration**
`FeedCollectionAdapter` (diffable data source + prefetching), `AsyncFeedCell` (renders snapshot frames, reports height from the snapshot), `FeedFPSMonitor` (`CADisplayLink` + `os_signpost` dropped-frame statistics), and `FeedShowcaseViewController` — a complete pure-code demo screen with generated content, no storyboard and no network.

## Screenshots

<table>
<tr>
<td><img src="assets/screen-feed-light.png" width="300" alt="Demo feed, light mode"></td>
<td><img src="assets/screen-feed-dark.png" width="300" alt="Demo feed, dark mode"></td>
</tr>
<tr>
<td align="center"><sub><code>FeedShowcaseViewController</code> — light</sub></td>
<td align="center"><sub><code>FeedShowcaseViewController</code> — dark</sub></td>
</tr>
</table>

Both screens are the bundled demo: generated content, generated photos, no network,
no storyboard. The pill at the bottom is `FeedFPSMonitor` reporting frames per second,
dropped frames and the worst frame duration.

![XCTMetric baselines](assets/benchmarks.png)

## Verified on Apple tooling

The package is built and tested on a Codemagic `mac_mini_m2` Mac with a real iOS Simulator and `xcodebuild test`, using `-strict-concurrency=complete` and warnings as errors:

* `XCTest` suite covering concurrency determinism, cancellation, single-flight collapse, exact downsample sizes, LRU eviction, memory-warning purge, weak teardown, RTL, Dynamic Type, truncation, run-loop batching, fair keyed/unkeyed interleaving, count and time budgets, stop reasons, cell frames and diffable prefetching
* `XCTMetric` baselines with `XCTClockMetric` and `XCTMemoryMetric`

### Latest verified run

| | |
|---|---|
| Build | Codemagic `ios-async-feed-kit` · `6b2b2e01dc17191633db9f97` — `finished` / `TEST SUCCEEDED` (commit `60c9ffc`) |
| Toolchain | Xcode **27.2** · `mac_mini_m2` Mac + iOS Simulator |
| Compiler flags | `SWIFT_STRICT_CONCURRENCY=complete`, `SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` → **0 Swift warnings / errors** |
| Tests | **62 XCTest cases, 0 failures** in 7.4 s |

| `XCTMetric` baseline | Measured (5 runs) |
|---|---|
| 150 items, 4-way parallel layout | **15 ms** average (10.7–21.5 ms), peak memory 29.0 MB |
| 4000 × 2000 → 900 px ImageIO decode | **13 ms** average (10.1–18.1 ms), peak memory 31.1 MB |

Simulator measurements on a Codemagic `mac_mini_m2` runner: useful for regression tracking, not a promise for every device.


## Requirements

* iOS 15.0+
* Swift 5.9+ (works with Xcode 16 and the Swift 6 compiler)
* UIKit — this kit deliberately contains **no SwiftUI**
* No third-party dependencies

## What you get

* Swift package source (`Sources/AsyncFeedKit`, 16 files)
* 62 XCTest cases and performance benchmarks
* English + Chinese documentation
* Commercial license

## License & pricing

**$2.90** on [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) or **$15** on [Codester](https://www.codester.com/items/78752/), one-time, commercial license: ship it inside unlimited apps you own or build for clients. No resale or redistribution of the source itself, and it may not be repackaged as a template, kit or SDK.


See [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md).

---

This repository is the public showcase. It contains documentation, diagrams and marketing material — **no `.swift` source files**. The source ships through the purchase link.

## The series

Ten UIKit kits, same rules — pure Swift, no SwiftUI, no third-party dependencies, every number measured by `XCTMetric` on `macos-latest`, `$2.90` each on Gumroad, the first three also on Codester at `$15`:

| Kit | What it is | Buy |
| --- | --- | --- |
| **AsyncFeedKit** *(this kit)* | Background CoreText layout, ImageIO downsampling and a single-flight decode pool for feeds that must not hitch. | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | One actor owns the token, the refresh flight and the keychain, so a hundred colliding `401`s cost one refresh. | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | Incremental TextKit 2 layout for token-by-token AI text: one block re-parsed, one write into the text storage. | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | Offline-first write queue for iOS REST apps: WAL durability, idempotent replay, coalescing, backoff and 409 conflicts. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **VoiceSessionKit** | Real-time voice session engine for iOS: session state machine, barge-in policies, zero-allocation PCM ring buffer, vDSP spectrum, energy VAD and UIKit controls. | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **ResumableUploadKit** | Resumable uploads that survive the network and the app being killed: actor coordinator with stale-result rejection, streaming chunk SHA-256/MD5/CRC-32, adaptive part sizing, dual-slot crash-safe manifests and a UIKit progress center. | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **SheetPhysicsKit** | Physics-driven bottom sheets: closed-form spring, rubber band with exact inverse, UIScrollView-style projection and `snapBias`, generation-tokened state machine, nested-scroll arbiter, keyboard + intrinsic detents, Reduce Motion / VoiceOver and a pure-UIKit presentation layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **AgendaGridKit** | Calendar timelines that survive DST, overlaps and real drags: explicit-Calendar time axis (23 h / 25 h days), overlap clusters with column-span expansion, all-day banners with `+N more`, O(log N + K) interval index, snapping policy, generation-tokened async commits with undo/redo, recycled accessible UIKit layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **TileCropKit** | Big images, tiled: EXIF-aware pyramid with zoom hysteresis, rotated viewport SAT tile selection, actor decode pool with byte-bounded LRU and generation tokens, closed-form inscribed crop geometry, coalescing undo, strip-sampled PNG/JPEG/HEIC export and a pure-UIKit crop layer. | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **BiometricLockKit** | Lock it like the system does: Face ID / Touch ID with enrolment-change detection, salted 150,000-round PBKDF2 PIN with constant-time compare, backoff that ignores clock changes, generation-tokened lock state, app-switcher privacy curtain and an accessible pure-UIKit lock screen (200 tests, 0 warnings). | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |

> **Want all 10 kits?** Get the **[Swift/UIKit 10-in-1 Bundle — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit-bundle)** (vs $29.00 individually · save $9.10 / 31% · 2,133 tests, 0 failures, 0 warnings · 30-day refund).
