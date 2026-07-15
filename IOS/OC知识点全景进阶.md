# Objective-C（OC）知识点全景：进阶分享讲义

> 适用对象：已能读写 ARC 业务代码，准备理解运行时、线程安全、性能、混编与遗留系统治理的开发者。
>
> 进阶原则：动态能力很强，但应以类型安全、可测性和可维护性优先；先用正常设计解决问题，再谨慎使用 Runtime 魔法。

## 1. Runtime 总览：为什么 OC 这么“动态”

```mermaid
flowchart LR
  A[对象 receiver] --> B[selector SEL]
  B --> C[类的方法缓存]
  C -->|命中| D[IMP 实现]
  C -->|未命中| E[方法列表 / 父类]
  E -->|仍未找到| F[动态解析 / 快速转发 / 完整转发]
```

`[receiver doWork]` 在源码层看似普通调用；运行时会根据接收者的真实类和 selector 找到实现（IMP）再执行。它带来多态、分类、KVC/KVO、转发与 swizzling，也意味着“编译通过”不等于运行时一定安全。

![Objective-C 消息派发示意图](OC知识点全景进阶.assets/message-dispatch.png)

图中的闪电代表快速缓存命中，齿轮代表最终方法实现。真实实现细节依平台与 ABI 变化，业务代码不应依赖私有布局或未文档化行为。

## 2. 类、对象、Meta-class 与方法

- 类本身也是对象：实例对象的 `isa` 指向类；类对象的 `isa` 指向 meta-class。类方法定义在 meta-class 的方法表中，因此 `[Person make]` 能像实例方法一样参与消息派发。
- `Class` 是类对象类型，`SEL` 是方法名/选择子，`IMP` 是可调用的函数指针实现。`@selector(viewDidLoad)` 在编译期形成 selector，`respondsToSelector:` 可在运行时检查能力。
- 常用 Runtime API：`objc_getClass`、`class_getInstanceMethod`、`method_getImplementation`、`class_copyIvarList` 等。它们适用于框架、调试、兼容层；业务逻辑直接依赖 ivar 布局通常是脆弱设计。
- `isKindOfClass:` 会沿继承链判断；`isMemberOfClass:` 只判断精确类。优先依赖 protocol 能力而不是到处做具体类判断。

## 3. 消息派发、动态解析与转发

### 3.1 三段式兜底流程

当对象收到找不到的实例方法时，大致按以下顺序处理：

1. **动态方法解析**：`+resolveInstanceMethod:` 有机会在运行时添加实现。
2. **快速转发**：`-forwardingTargetForSelector:` 返回另一个能处理该消息的对象。
3. **完整转发**：`-methodSignatureForSelector:` 提供签名，`-forwardInvocation:` 收到 `NSInvocation` 并决定转给谁/如何处理。

最后仍无人处理，才抛出 `unrecognized selector`。类方法也有对应的 `resolveClassMethod:` 等路径。

### 3.2 何时使用，何时不要使用

- 合理：兼容旧 API、代理多播、动态代理、AOP/埋点框架、mock 工具、消息桥接；每种都应有明确边界和测试。
- 不合理：为了少写一个 `if` 而吞掉未知 selector；把业务分发建立在字符串 selector 上；用完整转发替代正常协议设计。
- `NSInvocation` 需要严格匹配方法签名、参数和返回值生命周期；它灵活但复杂，不是普通业务回调的首选。

## 4. Category、Extension、Associated Object 与 Swizzling

### 4.1 Category 与 Extension

- Category 可以为既有类添加方法，不能直接新增实例变量；适合工具方法、协议实现分组、拆分巨型类。
- Class Extension 常写在 `.m`，可声明私有属性、将 `readonly` 重新声明为 `readwrite`，是隐藏实现的正确工具。
- 分类同名方法会发生覆盖，链接顺序可能影响最终实现；不要在多个分类里重写系统方法，更不要用 category 模拟真正的 override。

### 4.2 Associated Object：给分类“挂属性”

```objc
static const void *kTokenKey = &kTokenKey;

- (void)setToken:(NSString *)token {
    objc_setAssociatedObject(self, kTokenKey, token,
                             OBJC_ASSOCIATION_COPY_NONATOMIC);
}

- (NSString *)token {
    return objc_getAssociatedObject(self, kTokenKey);
}
```

- key 用静态地址保证唯一；策略对应 `strong/copy/weak`（Runtime 没有完全等价的 zeroing weak 关联策略，需谨慎）。
- 适合给系统对象附加小型、明确生命周期的元数据；不适合承载核心业务模型或无边界缓存。

### 4.3 Method Swizzling：最后手段

- 本质是交换两个 selector 的 IMP。典型场景：全局埋点、兼容系统缺陷；风险是影响全局、与其他 SDK 冲突、调用顺序/递归错误、OS 升级行为变化。
- 若确实使用：只做一次（`dispatch_once`）、使用唯一前缀、先 `class_addMethod` 再交换避免继承误伤、保持原实现可调用、加版本范围/开关/回归测试，并记录 ADR。
- 优先替代方案：子类化、包装/组合、协议适配器、显式注入、`UIAppearance`、公开 delegate/API。

## 5. KVC 与 KVO：强大但要尊重边界

### 5.1 KVC

- KVC 用 key 字符串读写值：`[book valueForKey:@"title"]`、`setValue:forKey:`。它会按 getter/setter/ivar 的规则查找，支持集合运算符。
- 适合序列化、通用表单/映射、系统框架约定；不适合核心业务到处字符串化，因为重构工具无法可靠改 key。
- `setValue:forUndefinedKey:` 可用于诊断未知字段；对标量设 `nil` 会触发 `setNilValueForKey:`，不要静默吞掉数据契约错误。

### 5.2 KVO

- KVO 观察符合 KVC 的属性变化，底层会在运行时创建派生子类并覆盖 setter 等路径。不要依赖这一实现细节，只理解它解释了某些调试现象。
- 使用现代 token API：

```objc
self.observation = [model observeValueForKeyPath:@"progress"
                                          options:NSKeyValueObservingOptionInitial |
                                                  NSKeyValueObservingOptionNew
                                    changeHandler:^(id object, NSDictionary *change) {
    // 根据 new 值刷新；明确所在队列与对象生命周期
}];
```

- 保存 observation token，适时置空失效；不要混用旧 `addObserver/removeObserver` 与 token API。多线程变化、手动 KVO、对象销毁时序都要有测试。

## 6. 内存管理进阶：ARC 不是 GC

### 6.1 所有权规则与 Core Foundation 桥接

- ARC 管理 Objective-C 对象所有权；它不会管理 C 的 `malloc/free`、文件描述符、`CGPathRef` 等资源。每类资源都要遵循其创建/释放规则。
- toll-free bridging 类型在 CF 与 Foundation 间可桥接。`__bridge` 不转移所有权；`__bridge_transfer`/`CFBridgingRelease` 将 CF 所有权交给 ARC；`__bridge_retained`/`CFBridgingRetain` 将 ARC 对象所有权交给 CF。每次桥接前问：**谁现在拥有它，谁最终释放它？**
- 不确定时不要凭记忆施加强制桥接；查对应 Create/Copy Rule 文档，用 Instruments/静态分析验证。

### 6.2 `weak` 的现实语义

- `weak` 是 zeroing weak：目标销毁时自动清零，避免野指针；读取弱引用在并发情况下也可能立刻变空，因此应一次读取到局部强变量再使用。
- `unsafe_unretained` 不清零，适合极少数性能/互操作边界；使用后对象销毁会成为悬垂指针，新业务不要使用。
- Block、timer、display link、dispatch source、通知 token、CADisplayLink 等都可能形成“逻辑保活”。内存审计不只看属性，还要看注册与取消的配对。

### 6.3 排查路线

- 页面不释放：Memory Graph 看强引用环 → 找 Block/delegate/timer/缓存/单例 → 改变所有权或在语义结束时取消。
- 访问已释放对象：开启 Zombies 定位最后消息；不要把 Zombies 当常开性能模式。
- 峰值过高：Allocations 记录增长轨迹，检查图像解码、临时对象、大循环 autoreleasepool、缓存容量。

## 7. GCD、Operation 与线程安全

### 7.1 GCD 基本选择

- 主队列：UI 和主线程串行工作；全局并发队列：短小、无状态的后台工作；自建串行队列：保护一份可变状态或按序执行任务。
- `dispatch_async` 不阻塞当前线程；`dispatch_sync` 会等待。**绝不能在主队列中 sync 到主队列**，会死锁；也要警惕同一串行队列重入 sync。
- `dispatch_after` 只是延迟提交，不是可取消定时器；可取消/可管理的重复任务考虑 `dispatch_source_t` 或更高层封装。

### 7.2 并发读写与屏障

```objc
@property (nonatomic) dispatch_queue_t stateQueue;

- (id)valueForKey:(NSString *)key {
    __block id value;
    dispatch_sync(self.stateQueue, ^{ value = self.storage[key]; });
    return value;
}

- (void)setValue:(id)value forKey:(NSString *)key {
    dispatch_barrier_async(self.stateQueue, ^{ self.storage[key] = value; });
}
```

- barrier 只对**自己创建的并发队列**有效，不能指望它在全局并发队列实现独占。
- 这段代码演示思路，不可机械复制：若调用者已经在同一队列，`sync` 仍可能死锁。更稳妥的是封装访问边界或用串行队列。

### 7.3 NSOperation

- `NSOperation`/`NSOperationQueue` 提供依赖、取消、优先级、KVO 可观测状态和并发数控制，适合多任务编排。
- 取消是协作式的：检查 `isCancelled`，尽快停止并收敛状态；不要把取消当作线程被强杀。
- 共享可变对象（如 `NSMutableArray`）默认不线程安全。`atomic` 属性不解决复合操作；用串行队列、锁或不可变快照维护不变量。

## 8. RunLoop、Timer 与事件循环

- RunLoop 让线程等待输入源（触摸、端口、timer）并分发事件；主线程 RunLoop 是 UI 响应的核心。主线程执行长任务会造成掉帧/卡顿。
- `NSTimer` 被 RunLoop/target 保持，target 又持有 timer 易形成环；离开页面 `invalidate` 并置空。滚动时默认 mode 下的 timer 可能暂停，需求不同要明确 mode。
- `CADisplayLink` 每帧回调，必须轻量，离开时 `invalidate`；它不是普通轮询工具。
- 后台线程需要 RunLoop 时要主动配置并保持；不要为一个异步任务随意常驻线程。

## 9. 性能与诊断

- 先测量再优化：建立启动、首屏、滚动、图片、网络、内存、耗电等用户体验指标和复现步骤。
- Time Profiler 找 CPU 热点；Main Thread Checker 检 UI 线程违规；Thread Sanitizer 找数据竞争；Address Sanitizer 辅助内存越界；Zombies 查过度释放；Memory Graph 查持有环。
- 高发性能坑：主线程 JSON/图片解码、cell 内创建格式器、重复布局/测量、无上限缓存、过度日志、锁竞争、频繁跨队列切换。
- 优化后用同一场景复测；不要为了微小 runtime 派发开销牺牲可读性。算法、I/O、图像、布局通常才是热点。

## 10. OC 与 Swift 混编

- Swift 暴露给 OC 的类型要继承 `NSObject`（或符合可桥接要求），成员用 `@objc`/`@objcMembers` 暴露；Swift 的泛型、struct、复杂 enum、async/await 等不一定可直接表示。
- OC 使用自动生成的 `Target-Swift.h`；Swift 使用 bridging header 引入 OC 头。只让 App target 的 Swift 文件看到该生成头，避免在 OC header 里直接 import 产生循环。
- 边界设计：用 `NSString`/`NSNumber`/`NSArray`/`NSDictionary`、`NSError **` 风格或明确包装对象表达稳定契约；可空性标注 `NS_ASSUME_NONNULL_BEGIN`、`nullable`、`nonnull` 对 Swift 调用体验至关重要。
- 逐步迁移：先迁移低耦合叶子模块、补测试、保持协议/API 稳定；不要一次性重写大型稳定业务。

## 11. 设计与遗留项目治理

- 依赖倒置：业务模块依赖 protocol，不依赖单例/具体网络类；在 composition root 注入实现，便于 fake 测试和替换。
- 把巨型控制器按展示、业务、数据、路由拆分；Category 只做有限职责分组，真正的状态和依赖应回到独立对象。
- 明确错误模型、线程语义、回调次数、取消语义、缓存所有权；这比“把 OC 改成 Swift”更能降低线上风险。
- 引入 lint、静态分析、单元测试、崩溃/性能监控和渐进式重构。每次 runtime/线程/内存改动都应有可复现 case 与回归保护。

## 12. 进阶分享练习

1. 实现 `MessageRouter`：先用 protocol/组合完成，再说明何时需要转发；未知 selector 必须可诊断，不能静默吞掉。
2. 为图片下载器写取消、缓存和主线程回调；用 Memory Graph 证明页面退出后没有 Block 环。
3. 给线程安全缓存设计串行队列或并发+barrier 方案，写并发压力测试；解释为何属性 `atomic` 不够。
4. 写一个最小 OC/Swift 混编模块，补全 `nullable` 标注，并在 Swift 侧体验 API 是否自然。
5. 仅在隔离 demo 中实现一次 swizzling，写出风险、替代方案与回归测试；生产业务默认不用。

## 13. 权威资料与高质量延伸阅读

- [Apple：Programming with Objective-C](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/)：语言对象模型与 Cocoa 编程基础。
- [Apple：Objective-C Runtime Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjCRuntimeGuide/)：消息、动态解析、转发、Runtime API 的官方背景。
- [Apple：Objective-C Runtime Reference](https://developer.apple.com/documentation/objectivec/objective-c-runtime)：公开运行时 API 的当前参考入口。
- [Apple：Advanced Memory Management Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html)：所有权、弱引用、autoreleasepool、分析工具。
- [Apple：Concurrency Programming Guide](https://developer.apple.com/library/archive/documentation/General/Conceptual/ConcurrencyProgrammingGuide/)：GCD/Operation 与并发设计原则。
- [Apple：Threading Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Multithreading/)：线程、RunLoop 与同步概念。
- [Apple：Transitioning to ARC Release Notes](https://developer.apple.com/library/archive/releasenotes/ObjectiveC/RN-TransitioningToARC/)：ARC 规则及与 Core Foundation/Block 的桥接边界。
- [WWDC Videos](https://developer.apple.com/videos/)：搜索 Instruments、Memory、Performance、Objective-C interoperability 等主题，结合当前 Xcode/SDK 验证实践。
