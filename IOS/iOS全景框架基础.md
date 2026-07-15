# iOS 全景框架：基础

> 面向：从零到能够独立交付中小型 iPhone/iPad 应用的开发者。
>
> 主线：**Swift → UI → 状态与数据 → 系统能力 → 工程质量 → 上架**。先能正确交付，再追求抽象与性能。
> 版本意识：iOS API 与审核规则持续演进；落地功能前，以文末 Apple 官方文档及当前 SDK 的 Availability 为准。

## 0. 全景与学习顺序

```mermaid
flowchart LR
  A[Swift 语言与工具链] --> B[UI: SwiftUI / UIKit]
  B --> C[状态、导航、数据流]
  C --> D[网络、持久化、系统能力]
  D --> E[测试、调试、可访问性]
  E --> F[签名、隐私、上架、运营]
```

建议按以下闭环学习：用 SwiftUI 做一个本地 CRUD App → 接 REST API → 加入错误/空态/无网处理 → 编写测试与无障碍标签 → 真机调试 → TestFlight。UIKit 不应跳过：大量存量项目、复杂组件与部分系统集成仍依赖它。

## 1. 平台、工程与开发环境

### 1.1 iOS 心智模型

- **应用不是常驻服务**：系统决定进程何时启动、挂起或终止；应保存可恢复状态，不把 `applicationWillTerminate` 当作唯一保存点。
- **沙盒**：App 只能访问自己的容器与经授权的用户数据。常用目录：`Documents`（用户内容）、`Library/Application Support`（可重建性较低的应用数据）、`Library/Caches`（可清除缓存）、`tmp`（临时文件）。不要写入 App Bundle。
- **能力由声明与授权共同决定**：Capabilities/Entitlements、`Info.plist` 用途说明、运行时授权、用户系统设置缺一不可。
- **前台体验优先**：主线程负责 UI、事件和布局；耗时 I/O、解析、图像处理必须避开主线程，完成后回到主执行环境更新界面。

### 1.2 Xcode 项目结构

- Target、Scheme、Build Configuration（通常 Debug/Release）、Build Settings、Build Phases 的职责；用 Scheme 切换运行、测试、性能分析和归档。
- Bundle Identifier 唯一标识 App；Version（面向用户）与 Build（内部递增）分开管理。
- `Info.plist`：名称、方向、URL Scheme、权限用途说明等。敏感权限文案必须真实说明目的，不能笼统写“需要权限”。
- 资源目录 `Assets.xcassets`：App Icon、颜色集、图片集；优先使用系统符号（SF Symbols）和动态颜色，适配深色模式、缩放与无障碍。
- 本地化：`Localizable.xcstrings`/String Catalog、`String(localized:)`；不要拼接可翻译句子，考虑复数、日期、从右到左语言与文本膨胀。

### 1.3 Git 与依赖

- 版本控制：提交源代码、项目配置和锁定文件；忽略 `DerivedData`、用户私有设置、密钥和本机证书。
- Swift Package Manager（SPM）：在 Package Dependencies 中声明依赖，锁定版本，优先小而可信、维护活跃的依赖。理解 `Package.swift`、产品、target、测试 target 与语义化版本。
- 不把 API Key、私钥或生产配置写进仓库/客户端。客户端内的任何“秘密”都可能被提取；高风险能力应由服务端保护。

## 2. Swift 语言基础

### 2.1 类型、值与可选

- 基本类型：`Int`、`Double`、`Bool`、`String`、`Character`；集合 `Array`、`Dictionary`、`Set`。选用 `Set` 做成员判断，选用 `Dictionary` 做键查找，避免无意识的线性扫描。
- `let` 不可重新绑定、`var` 可变；优先不可变值以缩小状态空间。
- **值类型**（`struct`、`enum`、集合）赋值时具有独立值语义；**引用类型**（`class`）共享对象身份。UI 状态和 DTO 常用 `struct`，需要身份、继承或 Objective-C 互操作时才考虑 `class`。
- `Optional<Wrapped>` 表示“可能没有”：`if let`/`guard let` 解包，`?.` 链式访问，`??` 提供默认值。禁止用强制解包 `!` 掩盖不确定性；仅在可由不变量严格证明时使用。

### 2.2 控制流、函数与闭包

- `if`、`guard`、`switch`、`for-in`、`while`；`switch` 要穷尽，适合状态机与枚举建模。
- 函数标签、默认参数、可变参数、`inout`；函数应有单一职责，副作用明确。
- 闭包：捕获外部变量；用尾随闭包提升可读性。理解 `@escaping`（闭包在函数返回后仍会被保存）和 `@Sendable`（并发可安全传递）的含义。
- 高阶操作：`map`（一对一转换）、`compactMap`（转换并丢弃空值）、`flatMap`（展平）、`filter`、`reduce`、`sorted`。不要为了“函数式”牺牲可读性。

### 2.3 自定义类型与协议

- `struct`：属性、初始化器、计算属性、属性观察器、`mutating` 方法；`enum` 与关联值适合 `loading / loaded / failed` 等状态。
- `class`：初始化/析构、继承、`final`（禁止继承并有利于优化）、引用身份 `===`；避免深继承树，优先组合与协议。
- `protocol` 定义能力契约；协议扩展提供默认实现；`associatedtype`/泛型用于表达类型关系。依赖面向协议而非具体网络/存储实现，可替换、可测试。
- 扩展（`extension`）用于按能力组织代码；访问控制从小到大：`private`、`fileprivate`、`internal`、`public`、`open`。默认 `internal`，不要无意义公开 API。

### 2.4 错误、内存与 ARC

- `throws`/`try`/`do-catch` 处理可预期失败；用领域错误枚举携带可操作的上下文，UI 不应直接展示底层错误原文。
- ARC 自动管理类实例生命周期。循环引用常见于“对象强持有闭包，闭包又强捕获对象”。在异步回调中按需要用 `[weak self]`，进入闭包后先确认 `self` 仍存在。
- `weak` 只能用于类引用且自动置 `nil`；`unowned` 假设对象始终存在，假设不成立会崩溃。Delegate 通常是 `weak`。
- 验收：能解释一个 ViewModel、其任务和回调的所有权；用 Memory Graph 找出循环引用；页面反复进入退出后实例数量不持续增长。

## 3. UI：SwiftUI 与 UIKit

### 3.1 SwiftUI：声明式界面

- `App` 是 SwiftUI App 入口；`Scene` 描述窗口/场景，`WindowGroup` 承载内容。视图是状态到 UI 的函数，而非长期持有的控制器。
- 基础布局：`VStack`、`HStack`、`ZStack`、`Spacer`、`Grid`、`ScrollView`、`List`；理解提议尺寸、布局与绘制的基本过程。用 `LazyVStack`/`LazyHStack` 承载长列表。
- 常用控件：`Text`、`Image`、`Button`、`TextField`、`Toggle`、`Picker`、`Slider`、`ProgressView`、`Form`、`Section`、`Alert`、`sheet`。优先采用系统语义与控件样式。
- 修饰器有顺序：`padding`、`background`、`frame` 的先后会改变作用范围。将复杂视图拆成有清晰输入的子视图，避免 `body` 变成业务逻辑容器。

### 3.2 SwiftUI：状态与数据流

- `@State`：视图私有、由视图拥有的轻量值；不要从外部初始化后期待它持续同步。
- `@Binding`：子视图对父视图状态的可写投影；只传递子视图实际需要的绑定。
- `@Observable` / `@State`（持有可观察模型）与 `@Bindable`：新项目优先使用 Observation；对旧代码理解 `ObservableObject`、`@StateObject`、`@ObservedObject`、`@Published`。
- `@Environment` 注入系统值或跨层依赖；不要把高频变化的大对象放入全局环境，避免过大范围刷新。
- `@AppStorage` 适合少量偏好设置；不适合大型数据、敏感数据或复杂查询。
- 单向数据流：用户事件 → Intent/Action → 更新状态或发起副作用 → 新状态驱动视图。将网络/数据库调用留在模型或服务层，避免直接塞进 `body`。

### 3.3 SwiftUI：导航、生命周期与适配

- `NavigationStack` + 类型化 `navigationDestination` 建立可恢复、可测试的导航；路径应是模型值，不把导航建立在随机布尔变量堆叠上。
- Tab、sheet、popover、confirmation dialog 的适用场景；展示态与业务态分离，关闭弹层要取消相关任务或恢复焦点。
- `.task` 可随视图出现执行异步工作，也会在视图消失时自动取消；使用 `.task(id:)` 让输入变化驱动重取；处理取消而不是忽略。
- 适配：Dynamic Type、深色/浅色、高对比度、横竖屏、iPad 多尺寸与分屏。用 Preview 覆盖关键状态、语言和字体大小，但以真机为最终准绳。

### 3.4 UIKit：必须掌握的基础

- 生命周期：`UIViewController` 的加载视图、`viewDidLoad`、布局回调、显示/消失回调；不要把一次性初始化与每次显示刷新混淆。
- `UIView`、`UIViewController`、`UIWindow`、`UIResponder`、事件响应链；理解触摸命中测试与手势冲突。
- Auto Layout：约束描述关系，不是绝对坐标；优先布局锚点、内容拥抱/压缩优先级、Safe Area。能定位“约束冲突”和“模糊布局”。
- `UITableView`/`UICollectionView`：复用、数据源、代理、Diffable Data Source；列表 cell 不应在复用后保留旧异步图片或订阅。
- UIKit 与 SwiftUI 互操作：`UIHostingController` 承载 SwiftUI，`UIViewControllerRepresentable`/`UIViewRepresentable` 包装既有组件。桥接边界由一方拥有状态，避免双向失真。

## 4. 应用生命周期、场景与导航

- 进程状态：Not running、Inactive、Active、Background、Suspended；Scene 也有独立的活跃状态。不要假设后台一定有执行时间。
- SwiftUI 使用 `@Environment(\.scenePhase)` 响应场景变化；UIKit 使用 App/Scene delegate 及通知。进入非活跃/后台时及时保存可恢复状态、暂停动画和非必要任务。
- 冷启动、温启动、深链接/Universal Links、推送点击都可能成为入口。将入口解析为统一 Route，再由导航层消费，避免在各处硬编码跳转。
- 状态恢复：恢复的是用户任务（当前文档、筛选、位置），而不是盲目序列化整个视图树；敏感内容应按隐私要求处理。

## 5. 并发与异步（入门）

- Swift Concurrency：`async` 表示可挂起，`await` 是潜在挂起点；它不等同于“自动新线程”。挂起后恢复在哪个线程没有保证。
- `Task {}` 创建非结构化任务；优先让任务具有清晰父子关系。耗时但不支持 async 的计算可使用 `Task.detached`，但必须显式处理数据隔离与取消，慎用。
- `@MainActor` 隔离 UI 及其状态；不要用 `DispatchQueue.main.async` 到处修补并发问题。网络、解码、文件 I/O 与 UI 更新分层。
- 取消是协作式的：检查 `Task.isCancelled` 或调用 `try Task.checkCancellation()`；URLSession 等 API 通常可传播取消。
- `async let` 适合同一作用域中少量独立并行任务；`withTaskGroup` 适合动态数量。并发前先确认任务之间无共享可变状态。
- 验收：搜索建议输入快速变化时，旧请求取消或结果被忽略；离开页面后不会再更新已销毁页面；UI 更新始终在 MainActor。

## 6. 网络、模型与持久化

### 6.1 网络

- `URL`、`URLComponents` 构造 URL，避免字符串拼接；`URLRequest` 放 method、headers、body、timeout。
- `URLSession` + `async/await`：发起请求 → 验证 HTTP status/MIME type → `JSONDecoder` 解码 → 转换为领域模型 → 映射用户可理解的错误。
- `Codable`：DTO 与 UI/领域模型不必一一相同；日期、snake_case、可空字段和后端演进要显式配置/测试。
- 错误分层：网络不可达、超时、HTTP 4xx/5xx、解码、业务错误、取消。对可重试请求采用退避；避免对非幂等写操作盲目重试。
- 网络安全：仅 HTTPS；遵守 App Transport Security。证书固定是高风险设计，除非服务端运维、轮换与故障策略完整，否则不要自行实现。

### 6.2 本地存储

- `UserDefaults`：小型、非敏感的偏好或开关；不要用于 token、大对象或频繁写入的数据表。
- Keychain：密码、刷新令牌等凭据；理解 accessibility 属性和设备锁定后的访问行为。
- 文件：适合文档、导出、图片等；原子写入、缓存淘汰、磁盘空间与备份属性都要考虑。
- SwiftData/Core Data：适合结构化、可查询、有关联的数据。学习 Model、Context、Fetch、保存时机、迁移与后台访问规则；不要从任意线程/Actor 同时使用同一 context。
- 缓存策略：内存缓存快但易丢失，磁盘缓存慢但可跨启动；明确 key、过期、容量、清除与离线行为。

## 7. 常见系统能力

- 权限：相机、相册、定位、通知、蓝牙、麦克风、通讯录等。先解释价值，再在用户动作触发时请求；拒绝后提供不骚扰的设置入口和降级体验。
- 照片/相机：PhotosPicker 优先于自行管理相册权限；相机、媒体处理要注意内存和隐私。
- 定位：选择合适精度和时机；前后台定位必须有明确用户价值，停止不必要更新。
- 通知：本地通知与远程推送；推送 token 会变化，服务端需更新；通知只是唤起/提醒，不保证后台执行。
- 后台任务：使用系统的 Background Tasks 等 API，提交的是“可延后执行的请求”，不是定时器保证；任务必须可中断、幂等、可重试。
- 分享、文件导入/导出、剪贴板、URL Scheme、Universal Links：用系统控制器/安全作用域 API，验证外部输入。

## 8. 设计、可访问性与国际化

- 遵循 HIG：清晰层级、直接操作、反馈、系统一致性；不要为“像素一致”破坏原生行为。
- Dynamic Type：使用语义字体（如 `.body`），避免固定字号/高度截断；在最大辅助字号下实际检查。
- VoiceOver：为图标按钮提供明确 label/hint；装饰元素隐藏；合理组织阅读顺序与 group；不要把关键信息只放在颜色或图片里。
- 颜色与对比度：支持深色模式、高对比度，语义色优先；状态不只靠红绿区分。
- 动效：尊重 Reduce Motion；动画不应阻碍操作、引发眩晕或影响读屏焦点。
- 键盘、焦点与触控：可点区域足够、文本输入不被键盘遮挡、错误消息可感知且可修正。

## 9. 测试、调试与质量

- 单元测试：测试纯业务规则、编码解码、错误映射、ViewModel 状态转移；依赖通过协议/注入替身，不依赖真实网络。
- UI 测试：覆盖关键用户旅程（首启、登录、核心任务、异常态）；使用 accessibility identifier 定位，不依赖文案和坐标。
- 快照/预览：覆盖 loading、empty、error、长文本、超大字体、深色模式；不能替代交互测试。
- 调试：断点、异常断点、LLDB、View Debugger、Console；用 `Logger`/OSLog 分级记录，避免记录用户隐私与 token。
- 崩溃与异常：首先复现并保留符号文件；将 crash、ANR/卡顿、请求失败分别观察。修复要附回归测试或明确复现步骤。
- Definition of Done：功能、错误态、无障碍、关键测试、隐私文案、真机网络/低电量/深色模式检查都完成。

## 10. 签名、发布与合规基础

- 签名链：开发证书用于调试，发布证书/配置用于分发；Provisioning Profile 将 App ID、证书和设备（开发/Ad Hoc）关联。使用 Xcode 自动签名可降低入门复杂度，但仍要理解其产物。
- TestFlight：内测/外测、构建号管理、测试说明、崩溃反馈；上架前使用 Archive → Validate → Upload。
- App Store Connect：元数据、截图、隐私政策 URL、年龄分级、App Privacy 问卷、审核备注与演示账户。
- App Review：功能可用、无占位内容、账号删除/恢复等要求按业务类型核对当前规则；审核规则高频更新，提交当日复查。
- 隐私：最小化收集；权限请求与实际功能一致；第三方 SDK 的数据实践也由 App 负责。敏感数据使用 Keychain/系统 API，传输采用 TLS。

## 11. 基础项目毕业清单

选择“待办 / 阅读清单 / 记账”之一实现，并满足：

- SwiftUI 列表、详情、编辑、删除、搜索、类型化导航；iPad 与动态字体可用。
- 数据本地持久化；网络同步可选，但要有加载、空态、失败和重试。
- 使用 `async/await`，页面离开取消任务；没有主线程阻塞。
- 至少 10 个单测、3 条 UI 测试路径；关键控件有无障碍标识。
- 不提交密钥；权限用途说明完整；能在真机 Archive 并通过 Validate。

## 12. 权威资料与持续更新入口

- [Apple Developer Documentation](https://developer.apple.com/documentation/)：框架 API 的最终依据。
- [SwiftUI apps](https://developer.apple.com/documentation/technologyoverviews/swiftui)：SwiftUI App、场景和应用组织方式。
- [The Swift Programming Language：Concurrency](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)：`async/await`、任务、actor 与数据竞争模型。
- [Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)：iOS 设计、组件、输入、布局和可访问性。
- [Accessibility](https://developer.apple.com/accessibility/)：VoiceOver、Dynamic Type、辅助功能测试入口。
- [App Store Review Guidelines](https://developer.apple.com/app-store/review/guidelines/)：审核与功能、隐私、商业模式边界。
- [App privacy details](https://developer.apple.com/app-store/app-privacy-details/)：隐私问卷与数据披露。
- [Xcode help](https://developer.apple.com/xcode/)：构建、测试、签名、调试与 Instruments 的官方入口。
