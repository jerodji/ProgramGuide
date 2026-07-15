# iOS 全景框架：进阶

> 面向：已经能交付基础 App，目标是承担复杂业务、长期演进、性能与稳定性责任的 iOS 工程师。
>
> 原则：进阶不等于堆技术名词；先建立可测量的质量目标，再在需求复杂度真实出现时引入架构、并发、缓存和基础设施。

## 0. 进阶能力地图

```mermaid
flowchart TB
  P[产品目标与约束] --> A[模块边界 / 架构]
  A --> B[状态与并发安全]
  A --> C[数据、缓存与离线]
  B --> D[性能、稳定性与可观测性]
  C --> D
  D --> E[CI/CD、灰度、运营]
  P --> F[隐私、安全、合规]
  F --> E
```

## 1. 架构、模块化与依赖治理

### 1.1 先定义边界，再选择模式

- 分层不是目的。典型职责：**Presentation**（页面状态/交互）、**Domain**（用例与业务规则）、**Data**（API、数据库、缓存）、**Platform**（系统能力）。依赖应指向稳定抽象，不能让 UI 直接了解 HTTP/数据库细节。
- MVC、MVVM、TCA/Redux 式单向流、Clean Architecture 都可用。选择依据是状态复杂度、团队规模、测试需求与历史包袱；同一项目不必全局强制一种模式。
- ViewModel 的边界：接收用户意图、驱动展示状态、协调用例；不承担通用网络实现、巨大业务规则或全局单例访问。
- 用状态机代替布尔值组合：例如 `idle / loading / content / empty / failed`，并明确每个事件允许的迁移，减少“加载中又弹错误”的非法状态。

### 1.2 模块化

- 目的：缩短构建、隔离依赖、明确所有权、支持并行开发和可替换实现；不是简单按文件夹拆分。
- 可按 Feature（业务能力）+ Core（基础设施）拆分；每个模块暴露最小 public API，内部实现保持 `internal`。
- SPM target 是推荐起点。处理资源、预览、测试 fixtures、编译条件和循环依赖；不要让 `Core` 反向依赖某个 Feature。
- 分层依赖示例：`App → Features → Domain interfaces ← Data implementations → Platform adapters`。组合根（App 层）负责组装具体实现。
- 防止依赖膨胀：定期查看依赖图、限制跨 Feature 直接 import、把共享代码放入“真正通用且稳定”的模块，而不是 `Common` 垃圾场。

### 1.3 依赖注入与可测试性

- 构造器注入优先；协议描述使用方需要的最小能力，例如 `ArticleLoading`，而非笼统 `NetworkManager`。
- 区分 composition root、生产实现、fake/stub/mock：fake 是可工作的内存实现，stub 提供固定回答，mock 用于验证交互。优先断言可见结果，少测内部调用次数。
- 配置分环境（开发、测试、预发布、生产）；端点、功能开关、日志级别通过构建配置/安全服务下发，不让测试代码进入生产路径。

## 2. Swift 深水区与并发正确性

### 2.1 泛型、协议与 API 设计

- 泛型表达“类型关系”，协议表达“能力”；不要为一处调用创建复杂泛型。优先具体类型，重复出现且抽象能降低耦合时再提升。
- `some P`（不透明类型）保留单一具体类型的隐藏实现；`any P`（存在类型）用于运行时容纳不同遵循者。理解 associated type 会限制 `any` 的可用操作。
- 静态派发、虚派发、协议见证表的性能差异不应凭感觉优化；先用 Instruments 证实热点。
- 设计库/模块 API 时考虑 source compatibility、语义化版本、弃用策略、文档注释与可测试扩展点。

### 2.2 Swift Concurrency 完整模型

- **结构化并发**：子任务的生命周期受父任务管理；优先 `async let`、task group。非结构化 `Task` 要有明确持有者、取消时机和错误处理。
- **Actor 隔离**：actor 保护自己的可变状态；跨 actor 调用是潜在 `await`。`@MainActor` 是 UI 状态的主要隔离域，不能用它包住所有重计算。
- **Sendable**：可安全跨并发域传递的值。值类型并不自动等于安全；其成员必须也安全，类通常需要不可变设计、actor 或同步保护。
- **重入（reentrancy）**：actor 在 `await` 处可让出执行权，返回后状态可能已经变化。先读取后 await 再写入时要重新校验不变量；不要将 actor 误当作整段异步事务锁。
- **TaskLocal**：传递请求关联上下文（如追踪 ID），不是全局可变状态容器。
- **桥接旧代码**：将 delegate/callback 封装成 `async` API 时，要保证 continuation 恰好恢复一次，并支持取消；`AsyncSequence` 适合事件流、分页、通知流。

### 2.3 并发排错清单

- 开启 Strict Concurrency Checking，逐步收敛警告；不要用 `@unchecked Sendable` 或全局 `nonisolated(unsafe)` 逃避诊断，除非有书面不变量与测试。
- 症状到工具：数据错乱/偶现崩溃 → Thread Sanitizer；死锁/锁竞争 → Instruments；UI 闪动 → MainActor 与状态所有权审计；任务泄漏 → 生命周期与 cancellation 审计。
- 异步测试用 `async` XCTest、可控时钟/依赖，不用任意 `sleep` 猜时序；验证取消、超时、乱序响应和重复点击。

## 3. SwiftUI 性能、复杂界面与 UIKit 互操作

- SwiftUI `View` 是轻量描述；性能关键在状态变化造成的 invalidation、body 计算、布局和绘制。缩小观察范围，让子视图只读取它渲染的状态。
- 稳定 identity：`ForEach` 使用稳定且唯一的 ID；不要用 offset、随机 UUID 或会变化的哈希作为持久列表身份，否则会出现错误动画、状态丢失和复用成本。
- 列表：大量数据用 lazy 容器；行内避免同步图片解码/磁盘读写、复杂 DateFormatter 创建和全局状态观察；预取、分页、缩略图与缓存协同设计。
- 动画：仅动画必要属性；为高频手势/滚动控制状态更新频率；用 transaction 明确禁用不应发生的隐式动画。
- 可复用复杂控件：优先先抽成清晰 data/action 输入的 SwiftUI 组件；需要精细布局、成熟第三方或高性能 collection 能力时再桥接 UIKit。`UIViewRepresentable` 的 `updateUIView` 必须幂等，Coordinator 的 delegate 回调避免反馈循环。
- 使用 SwiftUI Instruments / Time Profiler 测量更新次数与热点。不要仅凭 View body 次数判断问题，测量用户可感知帧率、主线程占用与能耗。

## 4. 数据层、离线优先与网络韧性

### 4.1 Repository 与数据一致性

- Repository 为上层提供领域语义，例如 `loadTimeline`、`saveDraft`，内部协调远端、数据库和缓存；不要把“缓存策略”散落在每个页面。
- 先定义 source of truth：本地数据库优先时，UI 观察本地数据，后台同步更新库；远端优先适用于数据无需离线、冲突成本低的场景。
- 明确 freshness、TTL、缓存 key、失效条件、容量、网络切换、登出清理和版本升级策略；缓存是产品功能的一部分。
- 写入队列：离线操作记录 intent、幂等 key、重试次数与失败原因；恢复网络后按依赖顺序重放。不要因网络中断静默丢失用户输入。

### 4.2 HTTP 与 API 客户端

- 请求中间层负责认证、公共 header、trace ID、编码、状态码映射、重试和日志脱敏；业务层只表达 endpoint 和语义。
- 使用 ETag/`If-None-Match`、分页 cursor、条件请求减少流量；分页需防重、终止条件、乱序、刷新与加载更多并发竞态。
- Retry 仅用于瞬时失败和可重放请求；指数退避加抖动，尊重 `Retry-After`。POST 是否可重试取决于服务端的幂等保障。
- 解码要容忍可选扩展字段，但不应吞掉关键字段的契约破坏；保留原始请求 ID/错误上下文供排查，不记录敏感正文。

### 4.3 SwiftData/Core Data 进阶

- 将 UI 与持久化对象的生命周期、线程/actor 规则分离；大批量导入在后台执行并分批保存，避免一次性 materialize 全量对象。
- 迁移分为轻量和自定义迁移；每次 schema 演进都用旧库 fixture 回归验证。上线前考虑回滚策略和数据修复。
- 建索引服务于真实查询；避免 N+1 关系访问、无界 fetch 和在主线程做大结果映射。分页、批处理、fetched properties 的选择以 trace 为准。

## 5. 性能、能耗与可观测性

### 5.1 性能预算与测量闭环

- 为核心体验定义预算：冷启动、首屏、滚动帧、搜索响应、图片首显、内存峰值、后台能耗、网络流量、崩溃率。不同设备与网络分别建立基线。
- 工作流：复现 → 记录 trace → 定位瓶颈（CPU 忙 / 等待 I/O 或锁 / GPU 绘制 / 内存抖动）→ 最小修复 → 对照测量 → 回归监控。
- Instruments：Time Profiler（CPU 热点）、Allocations/Leaks（内存）、SwiftUI（更新/布局）、Network、Core Animation、Points of Interest、System Trace、Energy/Power。选择与症状匹配的工具。
- `os_signpost` 标记业务区间（启动阶段、首屏、请求、解码）；名称稳定、参数脱敏，才能关联 trace 与业务场景。

### 5.2 常见问题模式

- 启动慢：主线程同步 I/O、过早初始化 SDK、一次性解码/数据库迁移、阻塞锁。按“首屏必须 / 可延迟 / 用户触发”拆分，不是简单把所有东西扔到后台。
- 掉帧：主线程布局/解码、过度视图刷新、昂贵阴影/离屏渲染、图片尺寸不匹配、频繁状态变化。先在真机录制并找到帧区间。
- 内存暴涨：大图全尺寸解码、缓存无上限、闭包循环引用、列表保留对象、autorelease 峰值。按像素尺寸下采样，缓存可清除并设上限。
- 耗电：高频定位、轮询、无节制动画、频繁唤醒网络、后台解析；使用系统调度，批量处理并按可见性暂停。

### 5.3 线上质量

- MetricKit 提供设备端汇总的性能指标和诊断，适合发现真实用户问题；与自有日志、崩溃平台、版本/设备/功能开关维度关联，但遵守隐私最小化。
- 可观测性三件套：结构化日志（发生了什么）、指标（发生多少）、追踪/Signpost（在哪里耗时）。每个关键流程带匿名关联 ID，禁止记录密码、token、精确敏感位置等。
- 告警要围绕用户影响（崩溃、启动、支付失败、错误率），设置基线和发布后的观察窗口，避免噪声淹没真正回归。

## 6. 安全、隐私与合规工程化

- 威胁建模：列出资产（账户、内容、支付）、攻击面（客户端、网络、深链接、文件、第三方 SDK）、攻击者能力和缓解措施；安全不是“加密一个字段”。
- 身份：优先 Passkeys、Sign in with Apple、系统 Password AutoFill；令牌短生命周期、可撤销、服务端校验。生物识别用于本地解锁/授权，不替代服务端身份验证。
- 本地保护：凭据放 Keychain；文件选择正确 Data Protection；敏感页面在 app switcher 截图、日志、剪贴板、通知中避免泄露。永不明文保存密码。
- 网络保护：TLS、服务端证书和授权校验；验证深链接/Universal Link 的参数和来源，文件导入当作不可信输入。不要信任客户端做金额、权限或风控判定。
- 隐私工程：数据清单 → 最小收集 → 明确用途 → 权限按需请求 → 保留/删除策略 → App Privacy 披露。更新 SDK 后重新审计其收集和追踪行为。
- 合规依赖当前规则：隐私清单（Privacy Manifest）、Required Reason API、第三方 SDK 签名/清单、账户删除与数据请求等，均应在发版 checklist 中以最新 Apple 文档复核。

## 7. 测试策略与交付流水线

### 7.1 测试金字塔

- 单元测试：领域规则、状态机、映射器、缓存与重试策略；快、确定、数量最多。
- 集成测试：真实编码/解码、数据库迁移、Repository 与本地 HTTP stub；验证模块边界契约。
- UI/E2E：少而关键，覆盖注册/登录、主任务、支付或内容创建、失败恢复；使用稳定 test IDs 和隔离测试账户。
- 性能测试：`XCTMetric`、启动/滚动/关键算法基准；设合理阈值和多次测量，避免对共享 CI 噪声过拟合。
- 无障碍测试：自动检查辅助元素 + 人工 VoiceOver、最大字体、Reduce Motion、不同语言与 RTL 走查。

### 7.2 CI/CD

- 每个变更：格式/静态检查 → 构建 → 单测 → 关键 UI 测试 → 产物与报告；PR 必须可复现，依赖版本锁定。
- 主干保持可发布；短分支、小 PR、代码审查关注正确性、并发、失败路径、可访问性和隐私，而非纯格式偏好。
- 签名与密钥存放在受控 CI secret；日志脱敏、最小权限、证书轮换。不要把 `.p12`、API key 写入仓库。
- 发版：自动递增 build、生成 release notes、上传 TestFlight、内部验证、分批发布/功能开关、监控指标、明确回滚与止损条件。

## 8. 复杂系统能力专题索引

- **推送与实时性**：APNs、通知权限、可变内容、通知服务扩展、静默推送的不确定性；实时 UI 用合适连接策略并适应断线/后台。
- **Widget / Live Activities**：时间线、刷新预算、App Group 数据共享、隐私展示边界；不要把 Widget 当作无限后台执行器。
- **Share / Action / Notification Service Extension**：扩展进程、内存/时间限制、共享容器与失败降级；主 App 与扩展共用代码需严格控制依赖。
- **StoreKit 2**：产品、购买、交易验证、恢复购买、订阅状态、服务端通知；交易可信判断必须有服务端/Apple 验证策略。
- **CloudKit / iCloud**：账户不可用、同步延迟、冲突、schema 环境（development/production）；对用户展示同步状态与可恢复错误。
- **MapKit / Core Location**：精度、授权等级、后台资格、地理围栏/持续定位的电量预算；位置数据高度敏感。
- **AVFoundation**：相机/音频会话、权限、中断、后台播放、编解码和媒体内存；覆盖来电、耳机、路由切换等系统事件。
- **Core Bluetooth / Nearby**：状态机、配对、权限、连接丢失、后台限制；协议设计要可重放、可超时、可恢复。
- **Metal / ARKit / ML**：GPU/热管理、资源生命周期、帧预算、模型大小与隐私；先确认产品必要性和设备能力，再投入专项优化。

## 9. 设计系统与大型团队协作

- 设计 token：颜色、字体、间距、圆角、阴影以语义命名，支持深色、高对比度和品牌演进；不要让业务页复制十几组魔法数。
- 组件 API 以意图命名，暴露少量稳定配置；建立组件预览、无障碍验收和变更日志。组件不能强行覆盖所有业务差异。
- Figma/设计稿是输入，不是像素对齐唯一标准；最终以 HIG、真实内容、辅助功能、动态字体和多语言验证。
- ADR（Architecture Decision Record）记录关键选择的背景、方案、取舍、后果和复审日期，避免团队只留下“为什么这样写”的口口相传。
- Code ownership、模块负责人、API 评审、弃用计划和迁移期共存策略，是代码库规模增长后的必要机制。

## 10. 进阶项目验收：可离线内容客户端

建议实现一个“离线优先的文章/任务客户端”，并以此验证全景能力：

- Feature 模块、Domain 接口、Data 实现分离；App 层集中装配依赖，禁止 Feature 直接依赖具体 HTTP 客户端。
- 本地数据库为 UI source of truth；分页、刷新、缓存过期、离线创建和恢复网络后的幂等同步可用。
- `@MainActor` 页面状态 + actor 管理共享缓存；严格并发检查无新增警告；搜索和页面离开具备取消与乱序结果保护。
- 覆盖数据库迁移、缓存策略、同步状态机的单/集成测试；关键 UI 与无障碍回归自动化。
- 对首屏、列表滚动、图片加载建立 Instruments 基线；以 Signpost/MetricKit 或等效线上指标观察发布回归。
- 发版 checklist 包含隐私清单、权限、第三方 SDK 审计、崩溃符号、TestFlight 回归、回滚开关与监控面板。

## 11. 权威资料与持续更新入口

- [Apple Developer Documentation](https://developer.apple.com/documentation/)：框架、API 可用性和示例的首要依据。
- [The Swift Programming Language：Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)：结构化并发、actor、Sendable 与数据竞争的语言级语义。
- [Swift Evolution](https://www.swift.org/swift-evolution/)：理解已接受与演进中的 Swift 语言变化；实践时以所用 Xcode/Swift 版本为准。
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)：跨尺寸、组件、交互和可访问性设计准则。
- [Accessibility](https://developer.apple.com/accessibility/)：辅助技术与测试资源。
- [Instruments](https://developer.apple.com/xcode/instruments/)：性能、能耗、内存与响应性分析工具入口。
- [MetricKit](https://developer.apple.com/documentation/metrickit)：线上性能度量与诊断 API。
- [App security overview](https://developer.apple.com/security/)：Apple 平台安全能力与设计资源。
- [App privacy details](https://developer.apple.com/app-store/app-privacy-details/)：数据披露与隐私实践。
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)：上架与审核的动态规则。
- [WWDC Videos](https://developer.apple.com/videos/)：按当前 SDK、框架与性能议题追踪最新官方实践；观看后应以对应文档 API 为准。
