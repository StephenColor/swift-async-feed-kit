# AsyncFeedKit

**UIKit 的零卡顿 Feed 引擎** —— 后台 CoreText 排版、ImageIO 精确下采样、单飞解码池、RunLoop 批量提交 cell 更新。纯 Swift，仅 UIKit，无 SwiftUI，零第三方依赖。

![AsyncFeedKit](assets/banner.svg)

> **价格：$2.90** —— 一次性商业授权，[Gumroad 购买](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit)。

---

## 它解决什么

普通 UIKit Feed cell 在用户拖动时会在主线程做四件昂贵的事：

| 主线程开销 | AsyncFeedKit 的做法 |
|---|---|
| 用 `boundingRect` / `sizeThatFits` 同步量文本 | 在 detached task 里用 CoreText 量好，交付不可变 `FeedLayoutSnapshot` |
| 在 cell 里解 4000 × 3000 JPEG（≈48 MB 位图） | ImageIO 直接产出目标尺寸缩略图，全尺寸位图从不出现 |
| 十个 cell 请求同一张头像 → 解码十次 | 单飞：`(key, pixelSize, scale)` 相同只解一次 |
| 每个回调立刻碰 UIKit | 合并到一轮 RunLoop，并带每轮预算 |

## 四大模块

![架构图](assets/pipeline.png)

**`AsyncLayoutEngine`**（actor）
正文、媒体（按宽高比 + 最大高度钳制）、流式标签、RTL 流式、Dynamic Type（主线程解析字号后传入），再加 generation token：宽度或字号变化后，旧 frame 会被拒绝而不是发布。并发上限 + 快照缓存。

**`ImageDecodePool`**（`@unchecked Sendable` 类，内部 actor 管状态）
`CGImageSourceCreateThumbnailAtIndex` 配合 `kCGImageSourceThumbnailMaxPixelSize` 与 `kCGImageSourceShouldCacheImmediately`；单飞合并；优先级 + 限流；最后一个等待者离开即取消；双层字节预算 LRU，内存警告自动清空。

**`RunLoopTransactionScheduler`**
`CFRunLoopObserver` 监听 `.beforeWaiting`（common modes），每轮把 main-actor 事务一次性提交，按 key 合并，同一 cell 只更新一次。1.1.0 起每轮受条数预算与可选的单调 `timeBudgetPerTurn` 约束，记录 `StopReason`（`.countBudget`、`.timeBudget`、`.empty`、`.cancelled`），keyed 与 unkeyed 按 keyed 优先交替执行、UI 关键的 keyed 更新不会被饿死，并在原有四个计数之外给出拆分指标（`pendingKeyed` / `pendingUnkeyed`、`executedKeyed` / `executedUnkeyed`、`manualFlushes`、`lastStopReason`、`stopReasons`）。

**UIKit 接入层**
`FeedCollectionAdapter`（diffable data source + 预取）、`AsyncFeedCell`（直接套用快照 frame，高度由快照给出）、`FeedFPSMonitor`（`CADisplayLink` + `os_signpost` 掉帧统计）、`FeedShowcaseViewController`（完整纯代码演示页，合成数据，无 storyboard、无网络）。

## 屏幕截图

<table>
<tr>
<td><img src="assets/screen-feed-light.png" width="300" alt="演示 Feed，浅色"></td>
<td><img src="assets/screen-feed-dark.png" width="300" alt="演示 Feed，深色"></td>
</tr>
<tr>
<td align="center"><sub><code>FeedShowcaseViewController</code> —— 浅色</sub></td>
<td align="center"><sub><code>FeedShowcaseViewController</code> —— 深色</sub></td>
</tr>
</table>

两屏均为包内自带演示：合成内容、合成图片，无网络、无 storyboard。底部胶囊是 `FeedFPSMonitor` 输出的帧率、掉帧数与最差帧耗时。

![XCTMetric 基准](assets/benchmarks.png)

## 已在 Apple 工具链上实测

套件在 Codemagic 的 `mac_mini_m2` Mac 上用真实 iOS 模拟器跑 `xcodebuild test`，并开启 `-strict-concurrency=complete` 与警告即错误：

* `XCTest` 覆盖：并发一致性、取消、单飞合并、精确下采样尺寸、LRU 驱逐、内存警告清空、weak 释放、RTL、Dynamic Type、截断、RunLoop 批量、keyed/unkeyed 公平交错、条数与时间预算、停止原因、cell frame、diffable 预取
* `XCTMetric`：`XCTClockMetric` + `XCTMemoryMetric` 基准

### 最近一次实测

| | |
|---|---|
| Build | Codemagic `ios-async-feed-kit` · `6b2b2e01dc17191633db9f97` — `finished` / `TEST SUCCEEDED`（commit `60c9ffc`） |
| 工具链 | Xcode **27.2** · `mac_mini_m2` Mac + iOS Simulator |
| 编译参数 | `SWIFT_STRICT_CONCURRENCY=complete`、`SWIFT_TREAT_WARNINGS_AS_ERRORS=YES` → **Swift 警告 / 错误 0 条** |
| 测试 | **62 个 XCTest 用例，0 失败**，耗时 7.4 秒 |

| `XCTMetric` 基准 | 实测（5 次） |
|---|---|
| 150 条内容、4 路并行排版 | 平均 **15 ms**（10.7–21.5 ms），内存峰值 29.0 MB |
| 4000 × 2000 → 900 px ImageIO 解码 | 平均 **13 ms**（10.1–18.1 ms），内存峰值 31.1 MB |

以上为 Codemagic `mac_mini_m2` runner 上的模拟器实测，用于回归对比，不代表任意真机表现。


## 环境要求

* iOS 15.0+
* Swift 5.9+（兼容 Xcode 16 与 Swift 6 编译器）
* 仅 UIKit —— 本套件刻意**不含 SwiftUI**
* 零第三方依赖

## 交付内容

* Swift 包源码（`Sources/AsyncFeedKit`，16 个文件）
* 62 个 XCTest 用例 + 性能基准
* 中英文文档
* 商业授权

## 授权与价格

[Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) **$2.90**，或 [Codester](https://www.codester.com/items/78752/) **$15**，一次性商业授权：可嵌入你自己拥有或为客户开发的任意数量 App；不得转售或再分发源码，也不得作为模板/套件/SDK 重新打包出售。


详见 [`LICENSE-COMMERCIAL.md`](LICENSE-COMMERCIAL.md)。

---

本仓库是公开展示页，只包含文档、架构图与营销素材，**不含任何 `.swift` 源码**。源码通过购买链接交付。

## 同系列套件

十款 UIKit 套件同一套规则：纯 Swift、不用 SwiftUI、零第三方依赖，每个数字都由 `macos-latest` 上的 `XCTMetric` 实测；Gumroad 各 `$2.90`，前三款另有 Codester `$15`：

| 套件 | 是什么 | 购买 |
| --- | --- | --- |
| **AsyncFeedKit**（本套件） | 后台 CoreText 排版、ImageIO 降采样与单飞解码池，让信息流不卡顿。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-async-feed-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/78752/) |
| **TokenFlightKit** | 一个 actor 掌管 token、刷新航班与钥匙串，一百个并发 `401` 只换一次 token。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-token-flight-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/78753/) |
| **StreamTextKit** | 面向逐 token AI 文本的 TextKit 2 增量排版：一个块重解析、一次写进文本存储。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-stream-text-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) · [Codester](https://www.codester.com/items/79097/) |
| **SyncQueueKit** | 离线优先的 iOS REST 写入队列：WAL 持久化、幂等重放、合并、退避与 409 冲突处理。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sync-queue-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **VoiceSessionKit** | iOS 实时语音会话引擎：会话状态机、打断策略、零分配 PCM 环形缓冲、vDSP 频谱、能量 VAD 与 UIKit 控件。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-voice-session-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **ResumableUploadKit** | 经得起断网与 App 被杀的大文件断点续传：actor 协调器拒绝陈旧结果、流式分片 SHA-256/MD5/CRC-32、自适应分片、双槽位防崩溃清单与 UIKit 进度中心。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-resumable-upload-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **SheetPhysicsKit** | 物理驱动的底部弹窗：闭式解弹簧、带精确反解的橡皮筋、UIScrollView 同款投影与 `snapBias`、带 generation 令牌的状态机、嵌套滚动仲裁器、键盘 + intrinsic 档位、Reduce Motion / VoiceOver 与纯 UIKit 转场层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-sheet-physics-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **AgendaGridKit** | 扛得住夏令时、重叠与真实拖拽的日历时间轴：显式 Calendar 时间轴（23 h / 25 h 日）、带列宽扩展的重叠簇、带 `+N more` 的全天横幅、O(log N + K) 区间索引、吸附策略、generation 令牌异步提交 + 撤销/重做、可回收的可访问 UIKit 层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-agenda-grid-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **TileCropKit** | 大图分片：EXIF 感知金字塔 + 缩放滞回、旋转视口 SAT 分片选择、带字节上限 LRU 与 generation 令牌的 actor 解码池、闭式内接裁剪几何、拖动合并撤销、分条带 PNG/JPEG/HEIC 导出与纯 UIKit 裁剪层。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-tile-crop-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |
| **BiometricLockKit** | 像系统那样锁住 App：Face ID / Touch ID 与录入变更检测、加盐 150,000 轮 PBKDF2 PIN 与常数时间比对、无视改时钟的退避限制器、generation 令牌锁状态、切后台隐私遮罩与可访问的纯 UIKit 锁屏（200 项测试、0 警告）。 | [Gumroad](https://stephencolor.gumroad.com/l/swift-biometric-lock-kit?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit) |

> **想要全部 10 款？** 直接入手 **[Swift/UIKit 10-in-1 全家桶 — US$19.90](https://stephencolor.gumroad.com/l/swift-uikit-10-in-1-bundle?utm_source=github&utm_medium=repo&utm_campaign=swift-async-feed-kit-bundle)**（单买合计 $29.00，立省 $9.10 / 31% · 2,133 项测试、0 失败、0 警告 · 30 天退款）。
