# Objective-C 知识点：原理、机制与源码视角详解

> 前置阅读：[OC知识点全景基础](OC知识点全景基础.md) 与 [OC知识点全景进阶](OC知识点全景进阶.md)。
>
> 阅读目标：能从一行 OC 代码，推到编译器做了什么、Runtime 如何协作、对象何时释放、为什么会发生常见 Bug。本文解释**公开语义**与 Apple/LLVM 开源实现的对应关系；`objc4`、Clang 与系统库的内部布局、优化策略会随 SDK、芯片、编译选项改变，不能作为业务代码依赖。

## 0. 先建立边界：语言保证、编译器策略、运行时实现

同一个问题有三层答案，必须分开：

| 层级 | 可以依赖什么 | 例子 |
| --- | --- | --- |
| 语言/API 契约 | 文档、头文件、ARC 规范 | `weak` 目标销毁后读到 `nil`；`respondsToSelector:` 的语义 |
| 编译器生成代码 | 当前 Clang 在语义约束下的产物 | ARC 在合适位置插入 retain/release；优化可消除冗余操作 |
| Runtime 内部实现 | 某个系统/源码版本的实现细节 | 方法缓存、non-pointer `isa`、side table、弱引用表 |

分享时建议先说“你可以依赖的语义”，再用源码解释“它为什么常常表现为这样”。不要通过读取 `isa` 位、硬编码私有结构偏移、假定缓存大小等方式写业务代码。

## 1. 从源码到可执行文件：OC 代码经历了什么

### 1.1 编译链路

1. 预处理器展开 `#import`、宏、条件编译。
2. Clang 解析 Objective-C 语法，完成类型检查、属性合成、selector/类/协议元数据生成。
3. ARC 语义分析确定各个强/弱/自动释放所有权操作；再生成 LLVM IR/机器码。
4. 链接器把 Mach-O、Objective-C 类列表、方法列表、分类、协议等 section 合并；dyld 装载 image 时 Runtime 注册/realize 这些元数据。

```objc
// 源码
[user greet];
```

概念上会被编译成类似 `objc_msgSend(user, @selector(greet))` 的调用，而不是在编译期把它永久绑定为某一个 `-[User greet]` 的地址。真正的 ABI 调用约定由架构和编译器决定，不要手写错误类型转换的 `objc_msgSend` 调用。

### 1.2 元数据为什么重要

OC 的动态性来自编译产物携带的描述信息：类名、父类、方法 selector 与类型编码、协议、属性、分类等。Runtime 可枚举和修改部分公开元数据，因此才有 `NSClassFromString`、`respondsToSelector:`、KVO、消息转发、关联对象和 swizzling。

代价是：动态调用的错误可能推迟到运行时；分类重名、字符串 key、错误 selector 都不一定能由编译器完全发现。工程上以显式协议、可空性、泛型、单测和静态分析把错误尽量前移。

### 1.3 用一个类看见“数据 + 行为”的分离

```objc
@interface Account : NSObject <NSCopying>
@property (nonatomic, copy) NSString *identifier;
@property (nonatomic) NSInteger balance;
- (BOOL)withdraw:(NSInteger)amount error:(NSError **)error;
@end
```

编译器不会把每个 `Account` 对象塞进 `withdraw:error:` 的代码。每一个实例只保存本实例的 ivar 数据（以及 Runtime 所需对象头）；方法代码只生成一份，记录在类的方法元数据中，实例通过 `isa → Class → 方法查找` 共用它。因此：

- 新增一个实例字段会改变**实例布局**，必须在编译期由类定义决定；这解释了 category 不能安全新增 ivar。
- 新增方法只是在类元数据中追加映射 `SEL → IMP`，Runtime 因而能在加载后添加方法。
- property 声明本身不是存储；它是访问器契约。自动合成时编译器才生成 ivar、getter、setter。

### 1.4 类何时“可用”：装载、realize、`+load` 与 `+initialize`

这几个事件最容易混淆：

| 时机 | 谁触发 | 特性 | 工程建议 |
| --- | --- | --- | --- |
| image 装载 / 类注册 | dyld + Runtime | Runtime 看到编译产物中的类/分类列表 | 不写业务初始化假设 |
| `+load` | Runtime 装载阶段 | 类和分类都有机会执行，顺序复杂、很早、不能失败 | 仅做必须的 Runtime 安装；避免 I/O、单例、`dispatch_sync` |
| 类 realize | 第一次真正需要完整类结构时 | Runtime 补全父类、方法列表、缓存等内部状态 | 实现细节，不直接依赖 |
| `+initialize` | 某类第一次收到消息前 | 懒执行、具继承关系、可能阻塞首次调用 | 现代代码通常用 `dispatch_once`，不要把它当 `+load` 替代 |

`+load` 不能假设其他业务类已准备好；尤其分类的 `+load` 会让全局启动依赖难以推理。若是一次性配置（例如 formatter、静态表），使用 `dispatch_once` 并在真正首次使用时初始化，既线程安全又不拖慢装载。

## 2. 对象、类、meta-class 与 `isa`

### 2.1 概念对象图

```mermaid
flowchart TB
  O[实例对象 user] -->|isa| C[类对象 User]
  C -->|superclass| N[类对象 NSObject]
  C -->|isa| M[meta-class User]
  M -->|superclass| MN[meta-class NSObject]
  M -->|isa| R[根 meta-class 自指]
```

- **实例对象**持有自己的实例数据；向它发送实例消息时，从它的类查找实例方法。
- **类对象**也是对象，持有类方法、实例方法描述、属性/协议等类元数据；`[User new]` 的接收者就是类对象。
- **meta-class** 是类对象的“类”，其方法列表承载类方法；因此类方法与实例方法共享同一套消息派发模型。
- `NSObject` 不是语言关键字，而是 Cocoa 体系中的根类。Runtime 可以存在自定义根类，但 App 代码通常不应这么做。

### 2.2 `isa` 不是“永远只是一个指针”

源码 `objc4/runtime/objc-runtime-new.mm` 含有 **Non-pointer isa decoding** 代码。现代平台常把类信息以位域方式编码在 `isa` 中，可能同时容纳标志、引用计数相关信息或索引；对象若不能使用这种优化，Runtime 会退回辅助表（side table）等路径。

可得出的正确结论是：`object_getClass(obj)`、`[obj class]`、`isKindOfClass:` 是公开且稳定的查询方式；把对象首字直接解释为 `Class` 或按某篇旧文章的位掩码解析，在不同运行时版本上都可能错误。

### 2.3 `class`、`isKindOfClass:` 与 KVO 的现象

- `object_getClass:` 读取运行时实际类；`-[NSObject class]` 是可覆写方法，框架有时可借此维持对外抽象。
- `isMemberOfClass:` 只比较精确类；`isKindOfClass:` 沿 superclass 链查找。
- KVO 会让被观察实例表现出一个运行时派生类；因此调试时实际 class 名可能出现 `NSKVONotifying_...`。这是实现现象，不是业务逻辑应该依赖的判断条件。

### 2.4 分配到初始化：`alloc`、`init`、替换 self 的原因

```objc
- (instancetype)initWithURL:(NSURL *)url {
    self = [super init];
    if (self == nil) return nil;
    _url = [url copy];
    return self;
}
```

`alloc` 负责取得足够容纳该类实例布局的、已清零的对象存储，并设置初始 Runtime 状态；`init` 才负责建立领域不变量。二者分开的关键原因是父类 `init` 理论上可返回一个不同对象或 `nil`，所以必须写 `self = [super init]` 并检查结果。虽然后者在日常 UIKit 代码中少见，但这是 Objective-C 初始化模型的契约。

初始化阶段的规则由此推导：

1. 先初始化父类，后初始化子类自己的 ivar。
2. 不要在 `init` 中发布 `self`（注册通知、启动会回调自己的异步任务、交给外部单例），否则外部可能看到未完成初始化的对象。
3. 不要调用可能被子类覆写的方法；动态派发会落到子类实现，而子类状态可能尚未建立。
4. `dealloc` 是反向过程：先清理子类资源，再由 Runtime/父类完成其部分；ARC 下不写 `[super dealloc]`。

### 2.5 把 objc4 的类结构读成“稳定概念”

`objc4` 不同年代版本中类型命名/字段会变化，但常可看到如下分层思想：类对象有一个稳定的只读描述（名称、实例大小、基础方法/ivar/协议列表等），还有一个可在运行时扩展的可写部分（分类合并后的方法、属性、协议、标志、缓存相关状态）。

这个分层解决了一个矛盾：编译产物的类描述应能被多个进程共享、最好只读；但加载 category、添加方法、realize class 又要求 Runtime 有可变状态。不要把某版 `class_ro_t`/`class_rw_t` 的字段顺序抄进业务，但可以用它解释：

- 为什么 `class_addMethod` 可以生效，而不会改写磁盘中的 Mach-O。
- 为什么 category 的方法会在运行时“看起来像原类的方法”。
- 为什么类加载和方法缓存需要 Runtime 的同步与失效机制。

## 3. 消息派发：`objc_msgSend` 到底做了什么

### 3.1 先用可依赖的模型理解

向对象发送 `[receiver work]`：

1. `receiver == nil` 时，按返回类型得到零值（严格说部分 ABI/复杂返回场景不应把这当作万能规则）；不会进入普通查找。
2. Runtime 根据 receiver 的真实类和 `SEL` 查找对应 `IMP`。
3. 找到后，以 `self` 和 `_cmd` 作为隐藏前两个参数调用 `IMP`；`self` 是 receiver，`_cmd` 是当前 selector。
4. 未找到则进入动态方法解析、快速转发、完整转发；最终才是 does-not-recognize-selector 异常。

一个方法实现概念上接近：

```c
// 只用于理解，真实 ABI 不应照抄
返回类型 implementation(id self, SEL _cmd, 其他显式参数...)
```

这解释了为何在方法里能用 `self` 与 `_cmd`，以及为什么 selector 是消息的一部分而不是 C++ 风格固定的虚函数槽位。

### 3.2 快路径：缓存与方法列表

`objc4` 源码中能看到 `objc-cache.h`、`cacheUpdateLock`、`flushCaches`、`getMethod_nolock` 等实现痕迹。概念流程：

1. 先在类的 method cache 以 selector 查询，命中即可得到 IMP；这是热点调用的快路径。
2. 未命中时扫描本类的方法列表，再向父类链查找。
3. 找到后可把结果填入缓存，后续相同“类 + selector”组合更快。
4. 类加载、添加方法、替换实现等会导致相关缓存失效/刷新，保证语义一致。

缓存是优化，不是正确性的来源。不要假定“首次调用一定慢”“swizzle 后旧调用永远缓存旧 IMP”或自行修改缓存；Runtime 必须维护并发同步、缓存失效、继承和 image 装载等复杂条件。

### 3.3 `SEL`、`Method`、`IMP` 的职责

| 名称 | 本质 | 用途 |
| --- | --- | --- |
| `SEL` | selector 标识 | 描述“要什么方法”；可由 `@selector` 或 `NSSelectorFromString` 得到 |
| `Method` | 方法元数据句柄 | 查询类型编码、拿/换实现 |
| `IMP` | 函数实现入口 | 真正可被调用的代码地址 |
| type encoding | ABI 类型描述字符串 | Runtime/`NSInvocation` 等需要知道参数/返回布局 |

`SEL` 相同不代表签名一定正确。动态调用前除了 `respondsToSelector:`，还要保证参数/返回类型契约匹配；错误 `IMP` 转型会破坏 ABI，结果可能是随机崩溃而非干净报错。

### 3.4 `nil` 消息为何不崩溃、为何仍危险

Runtime 对空 receiver 走快速返回，因此 `nil` 链式调用常“安全”。风险在于它会把缺失状态变成空/0：例如金额、请求结果、权限对象错误地为 nil 时，程序继续执行却产生错误业务结果。对不可缺少的依赖，初始化时建立不变量、使用 `NSParameterAssert`（开发期）或明确错误返回（生产期）。

### 3.5 从发送到执行：一条消息的伪代码

下面并非 Apple 源码，也不是可编译替代品；它将 `objc4` 中缓存、类方法列表、父类查找和慢路径压缩成可教学的模型：

```c
id send(id receiver, SEL sel, ...) {
    if (receiver == nil) return zero_value_for_return_type();

    Class cls = object_getClass(receiver);
    IMP imp = cache_lookup(cls, sel);
    if (imp == NULL) {
        for (Class c = cls; c != Nil; c = class_getSuperclass(c)) {
            imp = search_method_lists(c, sel);
            if (imp != NULL) {
                cache_insert(cls, sel, imp); // 真实实现需处理同步/失效
                break;
            }
        }
    }
    if (imp != NULL) return imp(receiver, sel, ...);
    return forwarding_slow_path(receiver, sel, ...);
}
```

由此可推导三个常见现象：

- 子类没有实现 `description` 时，沿父类链找到 `NSObject` 的实现；但缓存通常记在**发起查找的子类**，下次无需再次爬链。
- `method_setImplementation`/swizzling 后 Runtime 必须使受影响缓存不再返回旧实现；这也是不要绕开 Runtime 私有接口的原因。
- `super` 不改变 receiver。`[super work]` 仍将当前 `self` 作为 receiver，只是让编译器从“当前类的父类”开始查找；故父类实现内访问的仍是子类实例数据，且继续动态发送的消息仍可回到子类覆盖。

### 3.6 方法类型编码与动态调用为什么常出错

```objc
Method method = class_getInstanceMethod([Account class], @selector(withdraw:error:));
const char *types = method_getTypeEncoding(method);
```

类型编码描述返回值与参数在 ABI 上的布局，例如对象、整数、结构体、指针。`NSInvocation`、`methodSignatureForSelector:` 需要它来分配/搬运正确字节数。若你把返回 `NSInteger` 的 IMP 强转为返回对象，或漏掉隐藏的 `self/_cmd` 参数，寄存器/栈布局就不匹配：有时“看似能跑”，实则是未定义行为。

安全原则：普通调用交给静态类型检查；动态系统优先 protocol；必须使用 `NSInvocation` 时从真实 `Method`/目标对象获取签名，覆盖对象、标量和结构体返回值测试。

## 4. 动态方法解析与消息转发

### 4.1 三层机会的真实职责

```mermaid
flowchart LR
 A[未找到 selector] --> B[resolveInstanceMethod:]
 B -->|已添加 IMP| C[重新派发]
 B -->|未解决| D[forwardingTargetForSelector:]
 D -->|替代接收者| C
 D -->|无替代| E[methodSignatureForSelector:]
 E -->|有效签名| F[forwardInvocation:]
 E -->|nil| G[异常]
 F --> H[转发/默认实现/异常]
```

- `+resolveInstanceMethod:`：适用于“本类知道如何在首次使用时添加实现”。使用 `class_addMethod` 时必须提供正确 type encoding。它适合高度受控的动态 accessor/桥接，不是拼错方法名的容错器。
- `-forwardingTargetForSelector:`：最快的转发，返回一个真正处理该消息的对象。不能返回 self 造成循环，也不要把所有未知方法盲目转发给单例。
- `-methodSignatureForSelector:` + `-forwardInvocation:`：把一次调用包装成 `NSInvocation`。适合代理聚合、透明代理；签名必须存在且完全正确，返回值/参数的对象生命周期和 `invokeWithTarget:` 都要审计。

### 4.2 Proxy 与多播 delegate 的例子思维

一个多播代理可以保存多个弱引用 listener：收到 selector 时筛出能响应的 listener，再转发调用。难点不是让演示跑通，而是：返回值怎样合并？某个 listener 释放/并发移除怎么办？异常如何处理？选择器签名如何获得？如果这些没有契约，显式循环调用 protocol 方法通常更简单、安全、可测试。

### 4.3 完整转发的最小、完整骨架

```objc
- (NSMethodSignature *)methodSignatureForSelector:(SEL)sel {
    NSMethodSignature *signature = [super methodSignatureForSelector:sel];
    if (!signature && [self.target methodSignatureForSelector:sel]) {
        signature = [self.target methodSignatureForSelector:sel];
    }
    return signature;
}

- (void)forwardInvocation:(NSInvocation *)invocation {
    if ([self.target respondsToSelector:invocation.selector]) {
        [invocation invokeWithTarget:self.target];
    } else {
        [self doesNotRecognizeSelector:invocation.selector];
    }
}
```

这段代码还没有解决“target 在调用期间释放”“多个 target 返回值冲突”“并发替换 target”的问题，但刻意展示了不可省略的两步：签名来自真正能处理消息的一方；无法处理时应走标准错误路径。绝不能返回一个与 selector 不匹配的随意签名来吞消息，因为调用者已按原始 ABI 准备好参数。

## 5. ARC：不是 GC，而是编译器所有权系统

### 5.1 ARC 的语义核心

ARC 是 Clang 在 `-fobjc-arc` 下对**可保留对象指针（包括 Block 指针）**的所有权规则和代码生成。它会在满足源代码语义的前提下插入/优化 retain、release、autorelease、weak 操作；它不是追踪式垃圾回收，也**不会**自动打破环。

ARC 规范明确列出 `objc_storeStrong`、`objc_storeWeak`、`objc_loadWeakRetained`、`objc_retainAutoreleasedReturnValue` 等运行时接口，说明“源代码一行赋值”可扩展为多个所有权动作；实际机器码可能内联、合并或省略，不应把某次反汇编当成固定模板。

### 5.2 四种所有权限定符

| 限定符 | 赋值时 | 读取时 | 典型用途 |
| --- | --- | --- | --- |
| `__strong`（默认） | 新值被保活，旧值在适当时机释放 | 得到强对象引用 | 属性、局部对象、集合内容 |
| `__weak` | Runtime 登记弱位置；不持有目标 | 目标已死则得到 `nil`，读取需安全保活 | delegate、反向引用、Block 打环 |
| `__unsafe_unretained` | 不持有、不登记清零 | 可能悬垂 | 极少数互操作/性能边界 |
| `__autoreleasing` | 用于自动释放的传递约定 | 常见于间接参数 | `NSError **` 等 API 边界 |

`strong` 赋值的概念顺序是：保留新值 → 存入位置 → 释放旧值，避免“新旧是同一对象”或 setter 重入时过早销毁。不要自行模仿这个顺序；直接用 ARC 属性/局部变量即可。

### 5.3 `weak` 的内部机制与并发含义

公开语义：目标销毁后，所有 `weak` 引用会变 `nil`。为了做到这一点，Runtime 需要维护“对象 → 所有弱引用存储位置”的关联（常被称为 weak table/side table），对象析构过程中清零这些位置。`objc4` 源码能看到 `weak` 相关的 Runtime 逻辑；具体哈希结构、锁和布局不是稳定 ABI。

因此：

```objc
id object = self.delegate; // 读取一次到强局部变量
if (object) {
    [object didFinish];
}
```

比多次读取 `self.delegate` 更稳健：第一次为非 nil 后，目标可以在下一次读取前释放。ARC 的 weak 读会在必要时完成安全保活/清零检查，但业务仍应接受“对象可能消失”这一语义。

### 5.4 返回值优化与 autoreleasepool

- 传统 Cocoa 的 create/copy/new/mutableCopy 命名约定表达返回对象的所有权；ARC 根据已知签名处理调用端与被调端。
- 为避免“返回 autorelease → 调用方立即 retain”的无意义往返，Clang/Runtime 有 autoreleased return value 协作优化（规范中的 retain/autorelease return value helper）。这是性能优化，不能改变对外所有权契约。
- `@autoreleasepool` 延迟释放池内 autorelease 对象。主线程 RunLoop 通常建立池；大量临时对象的循环可自建局部池降低峰值。它不释放仍被 strong 持有的对象，也不解决引用环。

### 5.5 循环引用的本质

引用计数只看“入边数量”，不从根对象追踪可达性。`A → B → A` 中即使外部都放弃 A，二者的引用计数仍不为 0，所以 ARC 无法自动销毁。解决不是“随便 weak 一个”，而是梳理语义：谁真正拥有谁？delegate/回调方通常不拥有被通知者；短生命周期任务可能需要显式取消/置空 completion；缓存需要淘汰策略。

### 5.6 ARC 对一段代码的概念展开

```objc
@property (nonatomic, strong) Account *account;

- (void)replaceWith:(Account *)newAccount {
    self.account = newAccount;
}
```

自动合成 setter 的**语义等价模型**接近下方，而不是保证逐指令相同：

```objc
// 仅解释所有权顺序；不要在 ARC 文件手写 retain/release
- (void)setAccount:(Account *)value {
    retain(value);             // 先保证新值存活
    Account *old = _account;
    _account = value;
    release(old);              // 后放弃旧值
}
```

为何是此顺序？考虑 `self.account = self.account`：若先 release 旧值，它可能恰好就是唯一对象并被销毁；随后再 retain 已释放对象就会崩溃。也考虑 setter 内会触发 KVO/回调的场景，先保活新值才能建立稳定状态。Clang 还会做逃逸分析、retain/release 合并、返回值协作优化；所以调试看到的 helper 次数会随 Optimization Level 变化，语义不变。

### 5.7 `__autoreleasing` 与 `NSError **` 的真实边界

```objc
- (BOOL)withdraw:(NSInteger)amount error:(NSError * __autoreleasing *)error;

NSError *error = nil;
BOOL ok = [account withdraw:100 error:&error];
```

`&error` 传的是“可写的指针槽位”，不是 `NSError` 对象。ARC 为兼容 Cocoa 传统约定，会在必要时创建临时 `__autoreleasing` 槽，方法写入错误对象后再把所有权正确转回调用方强变量。实现方只应在失败时写 `*error`（并先检查 `error != NULL`）；调用方应以返回值/错误契约判断成功，不要把 error 是否为 nil 当唯一依据。

### 5.8 `dealloc` 时的关键时序

概念时序是：最后一个强引用释放 → Runtime 开始析构 → `dealloc` 执行 → 清理关联对象、弱引用登记等 Runtime 状态（精确内部顺序不可依赖）→ 内存回收或复用。可依赖的工程规则是：

- 进入 `dealloc` 表示没有外部强持有保证；不要重新把 self 注册到可能长期持有它的对象。
- `weak` 清零与析构是并发协作过程；不要在 `dealloc` 里假设别的线程刚读到的 weak 一定还能回调。
- 通知、KVO token、timer、C 回调、文件/网络资源应尽可能在更早的显式 `stop`/`invalidate` 阶段取消；`dealloc` 只是最后保险。

### 5.9 引用计数存在哪里：inline、side table 与 Tagged Pointer

“对象有一个 retainCount 整数”只是入门模型。`objc4` 的 non-pointer `isa` 与 side-table 代码表明，现代 Runtime 为常见对象做了优化：部分状态/引用计数信息可在对象头编码，溢出、弱引用或无法使用该布局的对象再走辅助表；小型不可变值还可能是 Tagged Pointer，根本没有普通堆对象存储。

这带来三条工程结论：

1. `retainCount` 不能用于判断对象何时该释放。临时 autorelease、框架内部持有、优化和辅助表都会改变观察值；它从来不是生命周期 API。
2. `dealloc` 执行与“某次 release 后立刻可见”不应被业务时序依赖。ARC 可移动/合并操作，跨线程还存在调度差异。
3. 不要假设 `NSNumber`、短 `NSString` 一定有可读的堆内存，或拿对象地址做持久化 key。对象身份只在它存活的那段时间内有意义。

### 5.10 Core Foundation 桥接逐笔记账

```objc
CFStringRef cf = CFStringCreateWithCString(NULL, "abc", kCFStringEncodingUTF8);
NSString *s = CFBridgingRelease(cf); // 所有权：Create 得到 +1，交给 ARC

NSString *name = @"Ada";
CFStringRef borrowed = (__bridge CFStringRef)name; // 只转换类型，不转移 +1
```

每次桥接按下表推理，不凭“看起来像对象”：

| 形式 | 转移了谁的所有权 | 后续谁负责释放 |
| --- | --- | --- |
| `__bridge` | 不转移 | 原持有者不变 |
| `__bridge_transfer` / `CFBridgingRelease` | CF 的 +1 交 ARC | ARC |
| `__bridge_retained` / `CFBridgingRetain` | ARC 对象交出一个 CF +1 | CF 侧 `CFRelease` |

`Create`/`Copy` Rule 是 CF API 的所有权契约。`__bridge` 的借用值不能在 Foundation 对象可能释放后继续使用；`__bridge_transfer` 之后也不能再 `CFRelease` 同一个 +1，否则是双重释放。

### 5.11 autorelease pool 的页栈模型

语义上，向对象发送 `autorelease` 就是“把未来的一次 release 登记到当前线程最近的 pool”。Runtime 实现常以按线程维护的 pool page/栈保存这些待释放对象；`@autoreleasepool` 进入时压入边界标记，退出时从栈顶依次向下 release，直到该标记。实现页大小、TLS、嵌套细节是私有的，但以下行为可依赖：

```objc
for (NSURL *url in urls) {
    @autoreleasepool {
        NSData *data = [NSData dataWithContentsOfURL:url];
        // data 若只在本轮使用，池结束时可更早释放临时对象
    }
}
```

- 内层 pool 只排空内层之后登记的对象，外层对象仍存活。
- pool 是**线程局部**的；后台 pthread 若使用 Foundation 并产生 autorelease 对象，应由其任务/RunLoop 建立合适 pool。
- pool 排空时释放对象，释放又可能触发 `dealloc` 和任意用户代码；不要把 pool 排空放在持锁临界区中，避免重入/死锁。

## 6. Block：数据结构、捕获与循环引用

### 6.1 Block 不是普通函数指针

Block 可以携带“执行代码 + 捕获的上下文”。LLVM Blocks Runtime 的公开/开源头文件（如 `Block_private.h`）能看到概念字段：`isa`、flags、invoke 函数指针、descriptor，以及在需要时用于复制和销毁捕获对象的 helper。实际字段和 flags 是内部 ABI 细节，不应用于业务代码解析。

按存储位置可理解为：没有捕获的全局 Block、初始的栈 Block、复制后在堆上可长期持有的 Block。ARC 下将 Block 赋给 `copy` 属性、集合或逃逸回调时，编译器/Runtime 负责正确复制与捕获对象所有权。

### 6.2 捕获规则

```objc
NSInteger count = 0;
id item = self.item;
void (^block)(void) = ^{
    NSLog(@"%ld %@", (long)count, item);
};
```

- 普通局部标量按值捕获；Block 内不能修改它。
- `__block NSInteger count` 将变量放入可共享的 byref storage，允许 Block 内外修改。ARC 下 `__block id` 并不天然等于 weak；若其被堆 Block 捕获，仍需按所有权规则理解。
- 对对象的普通捕获通常是强捕获；捕获 `self` 就是强持有 self。Block 被谁持有、持续多久，才是是否构成环的决定因素。

### 6.3 weak-strong dance 的准确目的

```objc
__weak typeof(self) weakSelf = self;
self.task.completion = ^{
    __strong typeof(weakSelf) self = weakSelf;
    if (!self) return;
    [self updateUI];
};
```

- 弱捕获：打断 `self → task → completion → self` 的环。
- 强化为局部变量：一旦回调开始，本次同步使用期间保持对象存活，避免多次弱读出现不一致。
- 不要教成“所有 Block 都写这段”。若控制器并不持有 Block，或任务必须在控制器离开后仍完成，弱化会改变产品语义；此时应重新设计任务所有者/取消策略。

### 6.4 `__block` 的 byref 转发单元

```objc
__block NSInteger retryCount = 0;
void (^retry)(void) = ^{ retryCount += 1; };
```

普通捕获是把值复制进 Block；`__block` 则让 Block 捕获一个“可转发存储单元”。当 Block 从栈复制到堆时，这个单元也可迁移到堆，栈上的旧单元通过 forwarding 指针指向新位置，使 Block 内外看到同一逻辑变量。它解决的是“可修改性”，不是自动所有权策略。

对于对象：ARC 下 `__block id object` 在 Block 逃逸后通常仍按强语义管理。历史 MRR 文章中“`__block` 不 retain 对象”的结论不可直接搬到 ARC 项目；必须以当前 ARC 规范和实际生命周期判断。

### 6.5 Block 循环的三种不同图

| 图 | 是否泄漏 | 正确处理 |
| --- | --- | --- |
| `VC → task → completion → VC` 且 completion 长期保存 | 是，强环 | weak capture 或在完成/取消时清空 completion |
| `VC → task`，task 短暂执行 Block 后立即释放 Block，Block 捕获 VC | 通常不会长期泄漏 | 不必机械弱化；确认 task 真会结束 |
| 全局队列暂存 Block，Block 捕获 VC | 不一定是环，但会让 VC 延长到任务结束 | 产品决定是否允许；需要则显式取消/弱化 |

“会不会泄漏”和“页面能不能及时消失”是两个问题。即使不是环，长网络任务强捕获 VC 也可能让用户离开后页面迟迟不释放；这是生命周期设计问题。

## 7. Property、ivar、`copy` 与方法访问器

### 7.1 点语法不是字段访问

`self.title = value` 编译为 setter 消息；`self.title` 是 getter 消息。自定义 setter 能做校验、KVO 通知、缓存失效或线程同步。`_title = value` 是直接 ivar 访问，绕过这些副作用。

初始化器内常直接给 ivar 赋值，原因是对象尚未完成初始化，调用可被子类覆盖的 setter 可能依赖未建立的不变量。普通业务更新则应明确选择 accessor 还是 ivar，不能无意绕过逻辑。

### 7.2 `copy` 保护的是什么

`copy` 的目的不是“更安全的 strong”，而是把传入对象的可变性边界变成自己的值。对外部传入 `NSMutableString` 使用 `strong`，外部可以后来修改它，改变本对象观察到的 title；`copy` 则通常得到独立不可变 `NSString`。但 copy 默认不意味着深拷贝：集合 copy 往往只复制容器，元素仍可能共享。

### 7.3 `atomic` 不等于线程安全

`atomic` 只涉及单次 accessor 的有限原子性；`if (!self.token) self.token = create();` 是多步复合操作，仍可竞争。真正的线程安全需要定义不变量和线性化点，再采用串行队列、锁、不可变快照或其他同步方案。

### 7.4 自动合成、手写访问器与 KVO

自动合成 property 时，编译器通常生成 `_property` 和访问器；只要 setter 按 KVC/KVO 约定被调用，自动 KVO 可以拦截它。以下写法会产生不同语义：

```objc
self.balance = 100;  // 发送 setter 消息：可触发自定义 setter/KVO
_balance = 100;      // 直接写 ivar：绕开 setter，通常也绕开自动 KVO
```

不要为“性能”随意用 ivar 替换 property。只有在初始化、析构或明确需要绕开副作用时才直接访问；否则调用访问器让状态变更路径统一。若必须手动 KVO，使用 `willChangeValueForKey:` / 写入 / `didChangeValueForKey:` 成对包裹，并避免嵌套/异常路径漏配对。

## 8. Category、Extension、Associated Object 与 Swizzling

### 8.1 Category 在加载时发生了什么

分类编译后携带“要追加到某类的方法/协议/属性描述”。Runtime 装载 image 时把它们整合进目标类的可见方法集合；这也是为什么分类不能可靠新增实例变量——既有对象的内存布局已由原类决定。

如果分类与原类/另一分类实现同 selector，最终谁赢不是应依赖的稳定契约；它会导致不可预测覆盖。分类适合命名空间明确的新增方法（如 `UIView+Layout`），不适合覆写系统行为。

### 8.2 Associated Object 的代价

关联对象通过 Runtime 为“宿主对象 + 唯一 key”维护附加存储，释放宿主时遵循关联策略清理。它让分类拥有“伪属性”，但这份状态不在类声明、构造器、线程模型中显式出现：可发现性差、可能增加关联存储开销、容易把大对象/缓存悄悄绑在长生命周期对象上。

仅在给系统类附加小型元数据且不能包装/子类化时使用；key 用静态地址，策略选 `RETAIN_NONATOMIC` 或 `COPY_NONATOMIC` 等公开常量，生命周期写进文档和测试。

### 8.3 Swizzling 为什么危险

交换 IMP 改变的是一个类上所有后续消息派发的行为，影响面远大于调用点。常见失败：

- 只交换继承而来的方法，意外改到父类/其他子类；
- 新实现调用“交换后的 selector”时递归；
- 多 SDK 对同一方法 swizzle，加载顺序导致行为链不同；
- 新系统改变内部调用路径，埋点失效或重复。

如不可避免：在 `+load`/受控单次入口处理、先 `class_addMethod` 确保本类有原实现、使用唯一命名、建立 OS/SDK 回归测试与远程关闭开关。首选方案仍是公开 API、组合、代理和显式注入。

### 8.4 安全 swizzle 的“父类方法”陷阱

设 `Child` 没有实现 `viewDidAppear:`，直接取 `class_getInstanceMethod(Child, sel)` 得到的可能是父类 `UIViewController` 的 Method。若直接交换，影响可能扩散到全部控制器。受控实现通常遵循：

1. 使用 `class_addMethod(Child, originalSEL, replacementIMP, types)` 尝试在 `Child` 自己的方法表复制原实现。
2. 若添加成功，说明原方法来自父类；再以 `class_replaceMethod(Child, replacementSEL, originalIMP, types)` 补齐替换 selector。
3. 若添加失败，说明 `Child` 已有原实现，才在 `Child` 范围内交换两个 Method 的 IMP。

这只是降低继承误伤，不消除多 SDK 冲突、私有实现变化和全局副作用，因此依然是最后手段。

## 9. KVC、KVO：字符串 API 背后的查找与动态子类

### 9.1 KVC 查找模型

`valueForKey:`/`setValue:forKey:` 不是简单字典访问。它会按约定查找 getter/setter、布尔 getter、access instance variables 等；集合运算符还会把 key path 扩展成批量操作。具体查找细节遵从 Foundation 文档，不能把“某个 ivar 恰好被访问”当接口。

KVC 适用于 Cocoa 绑定、序列化/映射等通用场景；业务核心若把 key 写成裸字符串，会失去重构检查。集中定义 key、校验输入、在 `setValue:forUndefinedKey:` 中诊断契约不匹配。

### 9.2 KVO 的动态机制与正确使用

传统自动 KVO 可理解为 Runtime 动态生成/切换一个派生类，拦截被观察属性的 setter，在变更前后通知观察者。它解释了 class 名变化、手动 setter 绕过/直接改 ivar 可能不触发通知等现象。

可依赖的正确做法不是利用派生类，而是：

- 只观察 KVO-compliant 的 key path；对手动通知按 API 成对调用。
- 使用基于 token 的 `observeValueForKeyPath:options:changeHandler:`，持有 token；生命周期结束令 token 释放/失效。
- 明确通知线程、初始值和新旧值选项；回调中避免再次无控制修改同一状态造成反馈环。
- 对 UI 状态，优先使用更清晰的 delegate/Block/显式状态模型；KVO 适合系统框架或真正需要观察的对象属性。

### 9.3 KVC 的具体搜索顺序（教学简化版）

以 key `name` 为例，getter 的常见查找优先级是 `getName`、`name`、`isName`、`_getName` 等访问器形式，找不到后若 `+accessInstanceVariablesDirectly` 允许，才会尝试 `_name`、`_isName`、`name`、`isName` 这类 ivar。setter 也优先 `setName:`，再根据 ivar 规则兜底。精确细节以 Foundation 的 KVC 文档为准。

这意味着 `valueForKey:@"name"` 可能不是简单读 `_name`：它可能执行有副作用的 getter；同一个 key 在子类覆盖访问器后行为也可变化。核心业务模型不要依赖这种隐式查找，映射层则应对未知 key、nil 标量赋值和类型不符建立明确错误处理。

### 9.4 KVO 一次赋值的通知时序

自动 KVO 的教学模型：setter 前发 will-change → 执行原 setter → setter 后发 did-change → 观察者收到 change 字典。`NSKeyValueObservingOptionPrior` 请求前置通知，`Initial` 在注册时先给当前值，`Old/New` 决定 change 中包含哪些值。

常见错误不是“没写 observe”，而是：

- 在通知回调里同步写回同一属性，造成递归或状态震荡；应比较新旧值或建立单向数据流。
- 在后台线程修改被 UI 观察的属性，回调通常也在那个线程；UI 更新必须切主线程。
- 观察对象先于 token/观察者销毁的旧式 API 时序错误；新 token API 降低但不替代生命周期设计。

## 10. GCD、RunLoop、Timer：并发和事件为何会卡顿/死锁

### 10.1 GCD 是任务调度，不是线程所有权

dispatch queue 表达任务的提交与顺序约束；系统决定实际线程和调度。串行队列保证提交到该队列的任务不并行执行，但不自动让对象线程安全（别的队列仍可直接访问它）。并发队列允许多个任务并行；barrier 仅对自己创建的并发队列构成写屏障。

`dispatch_sync` 的本质是“提交并等待任务结束”。若当前任务已经占着同一串行队列，再 sync 提交一个必须等当前任务结束的任务，就形成等待环，即死锁。主队列 sync 主队列是最典型案例。

### 10.2 内存可见性与状态封装

“用了异步队列”不等于状态正确。多个线程同时读改写 `NSMutableDictionary`，可能出现数据竞争、崩溃或逻辑丢失。将可变状态只封装在一条串行队列内，或用锁保护所有访问；读取值时可返回不可变快照，避免把内部可变容器泄出。

### 10.3 RunLoop 与 Timer

RunLoop 是线程处理输入源、timer 和观察者的事件循环。主线程 RunLoop 负责触摸、布局、绘制等；主线程长任务让它无法进入下一轮循环，用户看到的就是卡顿。

`NSTimer` 被 RunLoop 保持，同时可能强持有 target/block；target 又强持有 timer 时形成环。应在语义结束时 `invalidate`，并置空强引用。Timer 所在 mode 会影响滚动时是否触发；需求是“滚动也要连续刷新”才考虑 common modes，且每帧工作必须极轻。

### 10.4 RunLoop 的 mode 为什么影响滚动

RunLoop 每轮以某个 mode 处理注册在该 mode 的 source/timer。用户拖动 scroll view 时主 RunLoop 常进入 tracking mode；只被注册在 default mode 的 timer 不会在该 mode 被处理，因此“滚动时暂停”。把 timer 加入 common modes 是让它同时参与一组常用 mode，并不是让它脱离主线程；若回调做重活，仍会抢走滑动/绘制时间。

### 10.5 线程安全缓存：给出完整不变量

```objc
// 不变量：storage 只在 stateQueue 内读写；对外永不返回内部 NSMutableDictionary。
- (NSDictionary<NSString *, id> *)snapshot {
    __block NSDictionary *result;
    dispatch_sync(_stateQueue, ^{
        result = [_storage copy];
    });
    return result;
}

- (void)setObject:(id)obj forKey:(NSString *)key {
    dispatch_barrier_async(_stateQueue, ^{
        if (obj) self->_storage[key] = obj;
        else [self->_storage removeObjectForKey:key];
    });
}
```

关键不是 `barrier` 这个词，而是边界：所有路径都必须经由 `stateQueue`；对外返回 copy，调用者不能在队列外突变内部数据；调用 `snapshot` 时不能已经在同一串行队列里 sync。若无法保证最后一点，提供异步读取 API，或用队列特定值识别重入并改用内部无锁版本。

### 10.6 QoS、取消与队列饥饿

GCD 任务继承或显式指定 QoS（用户交互、用户发起、默认、utility、background 等）。QoS 是调度意图，不是执行保证：把耗时 CPU 解码放到高 QoS 队列可能压制 UI/系统工作；把用户点击的短任务放 background 又会显得迟钝。按工作对用户体验的紧迫性选 QoS，并用 Instruments 验证。

`dispatch_block_cancel`/`NSOperation.cancel` 都是协作式取消：已开始的 C/OC 代码不会神奇停止，任务内部必须在阶段边界检查取消、停止 I/O 并且不再提交 UI 结果。取消后仍可能有已排队回调到达，业务状态机必须能安全忽略过期结果（例如用 request ID 或 generation）。

### 10.7 锁不是“加上就安全”：不变量、死锁与优先级反转

- `os_unfair_lock`、`NSLock`、`@synchronized` 都只能保护**所有访问路径都遵守同一把锁**的状态；漏掉一个读写路径，安全性即失效。
- 两把锁若以不同顺序获取会死锁；建立全局锁顺序，或将状态缩回一个队列/一个锁。
- 锁内不要执行未知 Block、delegate 或外部回调：它们可能重入、耗时或再取锁。先在锁内复制必要状态，解锁后再回调。
- 优先级反转发生在高优先级任务等待低优先级持锁者时。缩短临界区、避免锁内 I/O、利用系统同步原语的优先级继承特性，而不是无限提高队列 QoS。

## 11. Protocol、Delegate、Notification：通信机制的底层取舍

### 11.1 Protocol 在编译期和运行时分别做什么

```objc
@protocol PaymentAuthorizing <NSObject>
- (void)authorizeAmount:(NSDecimalNumber *)amount completion:(void (^)(BOOL))completion;
@optional
- (BOOL)canAuthorizeCurrency:(NSString *)currency;
@end
```

Protocol 在编译期提供“对象应具备哪些 selector”的类型检查，也以元数据形式在运行时存在，故 `conformsToProtocol:`、`respondsToSelector:` 可工作。`id<PaymentAuthorizing>` 表达的是能力集合，不等于某个具体类；这使实现可以替换、测试可以注入 fake。

`@optional` 并不是调用时自动安全：编译器允许该 selector 不被实现，所以调用前仍要 `respondsToSelector:`。若某能力是业务必需，请保持 `@required`，不要把“必须实现”伪装成 optional 再到处写 if。

### 11.2 Delegate 的对象图与回调时序

delegate 本质上是一次或多次的动态消息发送。典型对象图应为：拥有者（如 table view）强持有内部状态，外部控制器强持有 table view，table view **weak** 指向控制器 delegate。若 delegate 反向 strong，形成 `VC → tableView → VC` 环。

delegate API 设计还要写清：回调是否在主线程、是否允许在回调中改变 owner、回调中对象是否可能被释放、是否会重入。例如 `scrollViewDidScroll:` 是高频回调，不能做同步网络/布局；`should...` 类回调是同步决策，不能异步以后再给答案。

### 11.3 Notification 的同步广播与可见性

`NSNotificationCenter` 的常规 `postNotification:` 是同步分发：发布者在当前线程、当前调用栈内依次调用观察者。它并不天然切换主线程，也不意味着观察者之间有固定顺序。因此发布一个“状态已改变”通知前，应先把状态更新到一致；观察者若修改同一状态，可能重入发布逻辑。

通知适合“一件已经发生的事”被多个独立模块关注；不适合请求返回值、顺序决策和核心状态同步。通知名/`userInfo` key 要当作公共 API 集中定义，payload 进行类型校验；token 观察者在不再需要时释放或移除，避免长生命周期中心保留无意义订阅。

## 12. Foundation 容器、复制与可变性：看起来简单，边界很多

### 12.1 不可变容器不是深不可变

```objc
NSMutableString *city = [@"Shanghai" mutableCopy];
NSArray *cities = @[city];        // NSArray 不可变，但元素仍是可变对象
[city appendString:@"! "];
// cities[0] 也反映变化
```

`NSArray` 的不可变性只保证容器的元素槽位不能增删替换；它不冻结元素对象。`[array copy]` 通常也是浅复制，元素仍共享。若要值快照，需要对元素逐个 copy/转换为不可变 DTO；若要线程安全，快照创建与发布也必须遵循同步边界。

### 12.2 `isEqual:` 与 `hash` 的数学契约

集合查找大致是先按 `hash` 定位桶，再用 `isEqual:` 确认。因此必须满足：若 `a isEqual:b`，则 `a.hash == b.hash`；对象参与 `NSSet`/字典 key 期间，影响 hash/equality 的字段不能改变。

错误例子：以可变 `identifier` 计算 hash，把对象放入 `NSSet` 后修改 identifier。对象仍在旧桶，但用新 hash 查找时找不到，表现像“集合丢数据”。解决：key 模型不可变，或不以可变对象作 hash key。

### 12.3 Fast Enumeration 的并发修改异常

`for (id x in array)` 并非普通下标循环。容器会提供 mutation 计数等状态，枚举期间若检测到结构性修改会抛出“mutation while enumerating”。这是为了阻止迭代器失效，不是线程安全承诺；另一个线程修改同一数组仍是未受同步保护的竞争。

安全做法：先在受保护边界内取 immutable snapshot，再枚举；或收集待删除项、枚举后统一修改。不要通过 catch 异常掩盖并发设计错误。

## 13. OC/Swift 混编的 ABI 与可表达性边界

- Swift 暴露给 OC 时，只有能映射到 Objective-C runtime 的声明才可用；常要求 `NSObject` 继承、`@objc` 暴露以及 ObjC 可表示的参数/返回类型。
- `Target-Swift.h` 是由编译器生成的桥，不应把它反向 import 到公共 OC header；否则易产生循环依赖。OC 头通过 bridging header 暴露给 Swift 也应最小化。
- 可空性不仅是注释：`NS_ASSUME_NONNULL_BEGIN`、`nullable`、`nonnull` 会影响 Swift 将 OC API 导入为 Optional 还是非 Optional，直接影响调用端正确性。
- 泛型只在一定程度上传递静态信息；字典/数组、NSError、Block、id/protocol 是跨边界更稳定的契约。把复杂 Swift 专有类型强行暴露给 OC，通常应改为 facade/DTO。

## 14. 源码阅读路线与验证方法

### 14.1 建议的阅读顺序

1. 先读 Clang 的 ARC 规范，理解“必须成立的语义”。
2. 再读 Apple Runtime 的公开文档，理解 message、forwarding、Runtime API。
3. 最后查看 `opensource-apple/objc4`：从 `objc-runtime-new.mm` 的类 realize、方法查找、weak/side-table 相关代码，到 `objc-cache.h` 的缓存实现。只做机制印证。
4. Block 机制查看 LLVM Blocks Runtime 的 `Block_private.h`，再用小 demo 验证捕获、copy、析构行为。

### 14.2 不要只靠“看源码”

- 编译器：在本机用 Xcode/Clang 查看 `-rewrite-objc`、LLVM IR 或汇编，比较 ARC 前后的概念产物；不要将调试输出提交生产逻辑。
- Runtime：用 `class_copyMethodList`、`object_getClass`、`method_getImplementation` 写隔离实验；释放 `copy` 出来的列表，避免示例自己泄漏。
- 内存：Memory Graph 证明是否存在强环；Allocations/Leaks 看增长；Zombies 定位释放后消息。
- 并发：Thread Sanitizer、Main Thread Checker、可控队列/压力测试。不要用 `sleep` 偶然“复现”就宣称线程安全。

### 14.3 可复现实验：把概念变为证据

以下实验应放在独立 Demo/测试 target，不能以输出顺序作为生产逻辑依据。

**实验 A：看编译器如何改写 OC。** 对一个小 `.m` 文件执行 Xcode 所带 Clang 的 `-rewrite-objc`（仅用于教学），观察方括号消息变为消息发送、类/selector 元数据的 C 形式；再以 `-emit-llvm -S` 查看 ARC helper 出现在何处。优化级别不同输出会不同，结论应是“ARC 保证语义”，而不是“必定调用某函数 N 次”。

**实验 B：证实 `super` 的 receiver。** 在 `Child` 覆盖 `work`，父类 `work` 内打印 `self` 的动态类；子类调用 `[super work]`。会发现父类实现收到的 `self` 仍是 Child 实例。这能纠正“super 是另一个对象”的误解。

**实验 C：证明 Block 不是天然泄漏。** 分别让一个 Block 被短期 `dispatch_async` 持有和被对象 property 长期持有，循环进入/退出控制器，使用 Memory Graph 对比。只在后者形成 `self → owner → block → self` 时泄漏；然后在完成时置空 property 或弱捕获，复测 `dealloc`。

**实验 D：KVO 的线程与 ivar。** 观察 `balance`，在后台 setter 修改，记录回调队列；再直接写 `_balance`，比较是否有自动通知。实验结论应是“通知跟随修改发生的线程，直接 ivar 会绕开自动通知”，而不是“任何属性变化都会通知”。

**实验 E：队列死锁。** 在自建串行 queue 的 block 内再 `dispatch_sync` 同一 queue，程序会等待环；将内层改为 async 或重构为内部同步函数，解释为什么解决。这比背“sync 会死锁”更准确：是**等待自己正在占用的串行资源**才死锁。

## 15. 常见误解纠正

| 误解 | 正确理解 |
| --- | --- |
| ARC 会自动解决内存问题 | ARC 管理单条所有权，不收集环、不管理所有 C 资源，也不替你设计生命周期 |
| `weak` 一定不会崩 | 它会清零，但业务可能因对象提前消失而失效；多线程下读取仍需接受变化 |
| OC 方法调用就是 C 函数调用 | 最终会执行 IMP，但前面有动态派发、缓存、继承和转发语义 |
| `atomic` 属性线程安全 | 只覆盖有限单次访问，不能保护复合不变量 |
| Block 一定在堆上 | 是否在栈/堆、何时 copy 由捕获和逃逸/持有方式决定；对外 Block 属性用 `copy` |
| KVO 就是通知 | KVO 观察属性变更，涉及合规 key path 和生命周期；通知是显式广播，两者的模型不同 |
| Swizzling 是通用扩展办法 | 它是全局侵入性补丁，应有明确不可替代理由和严格回归保护 |

## 16. 源码精读一：对象到底占多少内存

### 16.1 `sizeof`、`class_getInstanceSize` 与 `malloc_size` 回答不同问题

先看一个只含一个 ivar 的类：

```objc
@interface TinyObject : NSObject {
    char _flag;
}
@end

TinyObject *object = [TinyObject new];
NSLog(@"pointer=%zu", sizeof(object));
NSLog(@"layout=%zu", class_getInstanceSize(TinyObject.class));
NSLog(@"allocation=%zu", malloc_size((__bridge const void *)object));
```

三个值不能混为一谈：

- `sizeof(object)` 是局部变量本身的大小。`object` 是指针，在 64 位进程通常为 8 字节；它没有测量对象。
- `class_getInstanceSize` 是 Runtime 眼中实例布局需要的字节数：对象头、父类 ivar、当前类 ivar以及对齐后的结果。
- `malloc_size` 是 allocator 实际分配的内存块大小。分配器按 size class 和对齐规则取整，可能大于实例布局。

“OC 对象为什么常看到 16 字节”通常是两件事叠加：最小对象需要 `isa`/对象头；分配器按其粒度和对齐返回内存块。它不是语言保证，不同运行时、架构、Tagged Pointer、allocator 都可不同。

### 16.2 ivar 偏移与继承布局

子类实例必须能被父类方法当作父类对象访问，所以父类 ivar 位于子类对象的前部，子类 ivar 追加在父类实例布局之后。编译器生成或 Runtime 修正 ivar offset，方法通过 offset 访问字段，而不是假定某个手写常数。

```objc
Ivar ivar = class_getInstanceVariable(TinyObject.class, "_flag");
ptrdiff_t offset = ivar_getOffset(ivar);
```

Runtime API 可以用于调试/框架实验，但业务不能把 offset 持久化：类演进、父类布局和运行时优化都可能改变它。Category 无法新增 ivar，根本原因也在这里——已有类的实例已经按旧布局分配，运行时追加字段会让所有既有 offset 和对象大小失效。

### 16.3 Tagged Pointer 为什么“看起来是对象”却没有堆地址

普通对象指针保存堆地址；Tagged Pointer 利用对齐后空闲的指针位，把小值及类型标记直接编码在指针值里。向它发消息时，Runtime 识别 tag，找到对应类并正常派发，所以调用方仍把它当 `NSNumber *`/`NSString *` 使用。

其收益是避免堆分配、引用计数和一次内存间接访问。由此也能解释：

- 对 Tagged Pointer 做 retain/release 通常不需要改变普通堆引用计数。
- 打印出来的“地址”不应被解读为普通可访问内存。
- 哪些值采用 Tagged Pointer 属于实现选择，不能写进业务判断。

## 17. 源码精读二：类与 Category 如何进入 Runtime

### 17.1 编译器为 Category 生成什么

```objc
@implementation User (Logging)
- (void)logSummary { /* ... */ }
@end
```

Clang 不会在编译时改写 `User.m`。概念上，它为分类生成：

```c
struct category_description {
    const char *name;
    Class targetClass;
    method_list_t *instanceMethods;
    method_list_t *classMethods;
    protocol_list_t *protocols;
    property_list_t *properties;
};
```

并把该描述的地址放到 Mach-O 的 Objective-C category section（传统资料常展示为 `__DATA,__objc_catlist`）。方法条目包含 selector、type encoding、IMP。分类 property 只有元数据/访问器声明，不会自动获得 ivar 与访问器实现。

### 17.2 从 dyld 到 attach 的调用链

依据 Edge 收藏中的美团 Category 源码分析和 objc4 旧版本，教学调用链可表示为：

```text
dyld 映射 Mach-O image
  └─ Runtime 的 _objc_init 注册 image 回调
      └─ map_images / _read_images 读取 Objective-C sections
          └─ 遍历 category list
              ├─ 目标类未 realize：记录为 unattached category
              └─ 目标类已 realize：remethodize / attach categories
                  ├─ 实例方法列表加入 Class
                  ├─ 类方法列表加入 meta-class
                  ├─ 协议/属性元数据合并
                  └─ 刷新受影响的方法缓存
```

函数名随 objc4 版本演进，但数据流的关键不变：编译器产出独立分类元数据，Runtime 在 image 装载/类 realize 时合并；类方法要合并到 meta-class，因为类对象发送消息时从 meta-class 查找。

### 17.3 同名方法为何像“覆盖”但不是 override

旧 objc4 的 attach 逻辑会把较新的分类方法列表置于查找顺序前部，原类方法依然留在后部。消息查找遇到第一个匹配 selector 即停止，于是调用表现为分类实现“覆盖”原实现。

这不同于继承 override：

- 没有一个受支持的 `[super method]` 语义可从分类实现回到原类同名实现。
- 多个分类同名时，最终顺序会受链接/image 装载等因素影响，不能作为业务契约。
- 缓存必须在方法列表变化后失效，否则消息仍可能命中旧 IMP。

因此 Category 新增方法必须加项目/SDK 前缀，禁止覆写系统方法。方法交换也不应把“能找到旧 IMP”误当成稳定扩展点。

### 17.4 `+load` 为什么不走普通消息派发

Runtime 需要保证类与每个分类自己的 `+load` 都能执行。若用普通消息派发，多个同名 `+load` 最终只会命中方法查找顺序中的一个。objc4 因而会从类/分类元数据中直接取得各自的 load IMP 并调用。

这解释了：

- 类与分类的 `+load` 都能运行，即使 selector 相同。
- `+load` 是装载协议，不等于普通可覆盖类方法。
- `+load` 的执行处在 Runtime/应用极早阶段，任何锁、I/O 或复杂依赖都会放大启动风险。

## 18. 源码精读三：ARM64 消息发送快慢路径

### 18.1 为什么 `objc_msgSend` 用汇编

消息函数面对任意方法签名。调用者已根据 ABI 把对象、整数、浮点数、结构体等参数放入约定寄存器/栈；`objc_msgSend` 找到 IMP 后应尽量保持这些参数原位并直接跳转。若先进入普通 C 函数序言、重新包装可变参数，既增加成本也可能破坏调用约定。

所以不同架构的 `objc-msg-*.s` 实现快路径：检查 receiver、提取 class、查询 cache、命中后 tail-call/jump 到 IMP。现代 ABI 对结构体返回的具体入口和规则可变化，应以当前 SDK 头文件/编译产物为准，而不是套用旧 x86 文档中的所有 `stret` 结论。

### 18.2 CacheLookup 的数据结构思路

`cache_t` 可抽象成“selector → IMP”的开放寻址哈希表：

```text
index = hash(selector) & mask
读取 bucket[index]
  selector 相同 -> 命中 IMP
  bucket 为空   -> cache miss
  发生冲突     -> 按规则探测下一个 bucket
```

之所以用 selector 做键，是因为同一类下 selector 唯一决定应调用的方法；之所以每个类有自己的 cache，是因为相同 selector 在不同类可对应不同 IMP。缓存只保存已解析的热点结果，并非完整方法表。

快路径必须处理并发读与 Runtime 更新。具体 objc4 版本会使用原子读写、特殊空桶/掩码、预优化缓存等不同技术；业务只应依赖“修改方法实现后使用公开 Runtime API 维护一致性”。

### 18.3 cache miss 后的 `lookUpImpOrForward` 路径

Edge 收藏的消息发送文章基于旧 objc4 展示了典型慢路径。按现代教学模型展开：

1. 确保类已 realize；需要时触发类初始化语义。
2. 在同步保护下再次检查 cache，防止刚才其他线程已填充。
3. 查本类 method lists：列表可能按 selector 排序而二分，或线性查找，取决于内部格式。
4. 沿 superclass 链依次查父类 cache 和 method lists。
5. 找到 IMP 后填入最初接收者 class 的 cache，后续子类实例可直接命中。
6. 未找到且允许 resolver，则解开相关 Runtime 锁，调用动态方法解析；因为用户代码可能再次进入 Runtime，不能持内部锁执行。
7. 解析结束重新从头查找，以处理解析函数刚添加的方法和并发修改。
8. 仍未找到则缓存/返回 forwarding 标记，进入消息转发链。

这里“解锁后调用 resolver，再重查”非常重要：动态解析是用户代码，可能 `class_addMethod`、触发其他类初始化甚至递归发送消息。持 Runtime 写锁调用它会导致重入死锁或破坏全局状态。

### 18.4 `super` 的真实编译模型

```objc
- (void)work {
    [super work];
}
```

概念上传递的是一个 `objc_super` 描述：receiver 仍是当前 self，另一个字段告诉 Runtime 从指定 superclass 开始查找。找到父类 IMP 后，调用仍是 `imp(self, @selector(work))`。

因此父类方法：

- 读到的是同一个子类实例；
- 调用 `[self anotherMethod]` 时重新从子类实际 class 动态派发；
- 直接访问父类 ivar 时按父类 ivar offset 读取该子类对象前部的父类布局。

### 18.5 消息转发为什么需要 `NSMethodSignature`

进入完整转发时，Runtime/Foundation 需要把仍在寄存器和栈中的调用保存为 `NSInvocation`。没有签名就不知道每个参数占几字节、对象还是标量、返回值放哪里。因此 `methodSignatureForSelector:` 不是形式检查，而是重建调用帧的 ABI 描述。

签名错误的后果不是简单返回 nil：可能复制错字节数、错误管理对象参数、写坏返回区域。转发代理必须从实际 target 获取签名，并对结构体、浮点/整数、对象返回分别测试。

## 19. 源码精读四：retain、release 与 SideTable

### 19.1 先区分快路径与溢出路径

旧 objc4 源码及 Edge 收藏的引用计数分析展示了两级策略：

```text
retain(object)
  ├─ Tagged Pointer：通常无需普通引用计数
  ├─ non-pointer isa 可用且计数未溢出：原子更新 isa 中的 extra_rc
  └─ 无法内联/发生溢出：在对象对应的 SideTable 中增加计数

release(object)
  ├─ 内联/SideTable 中仍有计数：递减并返回
  └─ 最后一个所有权被释放：标记 deallocating，进入析构
```

实际位域名称、位数、溢出策略随版本变化。稳定原理是：把绝大多数 retain/release 留在对象头快路径，只有特殊情况访问带锁的全局辅助表，以降低高频引用计数成本。

### 19.2 为什么 SideTable 要分片

若全进程所有对象的额外引用计数和 weak 信息都放在一张表、一把锁下，多线程 retain/release 会严重争用。实现通常按对象地址 hash 到若干 SideTable/stripe，每个分片有自己的锁、引用计数表和 weak table，使无关对象大概率并行。

抽象结构可理解为：

```c
struct SideTableConcept {
    Lock lock;
    Map<ObjectAddress, ExtraRefcountAndFlags> refcnts;
    WeakTable weakTable;
};
```

地址在表中可能经过 disguised pointer 等处理，避免内存分析器把内部 key 误认为强引用。不要依赖具体 map、锁类型或分片数；老文章中出现的自旋锁已不代表当前所有系统实现。

### 19.3 `release` 到 `dealloc` 不是简单 `count--`

最后一次 release 必须与并发 retain、weak 读取、关联对象清理协调。概念状态机：

```text
Alive
  ├─ retain/release 保持计数 > 0 -> Alive
  └─ release 使强所有权归零
       -> 原子标记 Deallocating（阻止重新获得普通所有权）
       -> 调用对象 dealloc 链
       -> 清理 weak / associated objects / C++ ivar 等 Runtime 管理内容
       -> 释放实例内存
       -> Dead
```

因此“在 dealloc 中让 self 复活”会破坏析构假设；“读 retainCount 再决定 release”也存在检查与操作之间的竞态。所有权必须由程序结构决定，而不是运行时猜计数。

## 20. 源码精读五：weak 从赋值到清零

### 20.1 `objc_storeWeak` 做的不是普通赋值

```objc
__weak id weakObject = object;
```

概念步骤是：

1. 找到 weak 存储位置 `&weakObject` 当前登记的旧目标。
2. 对相关旧/新对象的 SideTable 按稳定顺序加锁，避免两个线程交叉换引用造成死锁。
3. 从旧对象的 weak entry 移除这个存储位置。
4. 检查新对象是否允许建立 weak（例如不能已进入 deallocating）。
5. 将 `&weakObject` 登记到新对象对应的 weak entry/referrer 集合。
6. 把新对象地址写入 weak 存储并解锁。

表里保存的是“weak 变量的地址”，而不只是 weak 指向的对象。只有知道所有 referrer 的存储地址，对象析构时才能逐个写 nil。

### 20.2 weak table 的两级关系

```text
WeakTable
  object A -> WeakEntry { &owner1->_delegate, &blockByref->weakObject, ... }
  object B -> WeakEntry { &localWeakSlot, ... }
```

对象是 key，weak entry 保存所有指向该对象的弱存储地址。实现可能对少量 referrer 使用内联数组，数量增加后切到哈希集合，以平衡小对象开销与大集合查找。

### 20.3 析构时如何 zeroing

对象进入析构后，Runtime 找到它的 weak entry，遍历每个 referrer：若该位置仍指向当前对象，写为 nil；若位置已不一致，说明内部登记被破坏，Debug Runtime 可能报错。完成后移除 weak entry。

这解释了两个实践：

- 不能通过 `memcpy`、裸指针写入等方式绕过 `objc_storeWeak` 操纵 weak 变量，否则表与存储不一致。
- weak 访问有 Runtime 和锁/原子协作成本，高频数据结构不应无脑把所有边都改 weak；weak 是所有权语义，不是性能优化。

### 20.4 weak 读取为何常见 `loadWeakRetained + autorelease`

读取 weak 时，对象可能正被另一个线程释放。只做一次普通 load 会出现“读到非 nil，下一条指令对象已销毁”。Runtime 需要在表锁/析构状态协调下，尝试把目标临时保活；成功后返回一个保证本次表达式可安全使用的对象，再按 ARC 约定平衡这次临时所有权。

因此多次读取 weak 属性可能得到不同结果。将其读入局部强变量，是把“本次操作期间必须存活”的语义写清，而不是一种神秘固定模板。

## 21. 源码精读六：Block ABI、copy/dispose 与 byref

### 21.1 一个捕获 Block 的概念布局

```objc
NSInteger count = 3;
id object = self.model;
void (^block)(void) = ^{
    NSLog(@"%ld %@", (long)count, object);
};
```

编译器可把它概念化为：

```c
struct BlockLiteralConcept {
    void *isa;                    // global / stack / malloc Block 类型
    int flags;
    void (*invoke)(void *block);  // Block 主体编译出的函数
    BlockDescriptor *descriptor;  // size、签名、copy/dispose helper 等
    NSInteger captured_count;     // 按值捕获
    id captured_object;           // 对象捕获
};
```

`invoke` 只生成一份代码，捕获值存在每个 Block 实例尾部。调用 `block()` 时，隐藏的第一个参数是 Block 自身，主体函数据此读取捕获字段。这与 OC 方法的隐藏 self 有相似之处。

### 21.2 Stack Block 复制到堆时发生什么

栈 Block 只在当前栈帧有效。若它被返回、保存到 strong/copy 属性、传给需要逃逸的 API，ARC/Blocks Runtime 将它复制到堆：

1. 按 descriptor 中 size 分配堆空间并复制 Block 字节。
2. 将 isa/flags 改为堆 Block 状态。
3. 若存在对象、Block 或 `__block` 捕获，调用编译器生成的 copy helper。
4. copy helper 按捕获类型执行 strong retain、Block copy、byref forwarding 等动作。
5. 堆 Block 引用归零时执行 dispose helper，逆向释放捕获。

所以 Block property 写 `copy` 是在接口层明确“它会逃逸并被长期保存”。ARC 下 strong 通常也能触发必要复制，但 `copy` 更准确表达历史和语义契约。

### 21.3 `__block` 变量为什么有 forwarding 指针

栈帧中的变量地址会在函数返回后失效，但逃逸 Block 仍需读写同一逻辑变量。编译器将 `__block` 变量包装为 byref 结构：

```c
struct ByrefConcept {
    void *isa;
    ByrefConcept *forwarding;
    int flags;
    int size;
    // 对象类型需要 keep/dispose helper
    NSInteger value;
};
```

Block 和原作用域访问变量时都经过 `byref->forwarding->value`。复制到堆前 forwarding 指向自己；逃逸时创建堆 byref，并让栈/堆 forwarding 都指向堆版本。这样原作用域与所有 Block 最终访问同一份值。

### 21.4 捕获 self 的发生点

```objc
^{ NSLog(@"%@", self.title); }
```

虽然源码写的是 `self.title`，编译器必须让 Block 主体稍后仍拿到 self，于是把 self 当对象捕获。Block copy helper 会按 strong 捕获保活 self，除非捕获的是显式 `__weak` 变量。真正的环来自所有权图：

```text
self --strong--> request
request --copy/strong--> completion block
block --captured strong--> self
```

只看 Block 源码而不找“谁保存 Block”，无法判断是否成环。

## 22. 源码精读七：Associated Object 的全局旁路存储

### 22.1 为什么它不在对象内部

Category 不能改变实例大小，关联对象只能存到 Runtime 维护的旁路表。Edge 收藏的美团文章基于旧 objc4 展示了两级 map：

```text
全局 Associations 管理器
  disguised(object address)
      -> ObjectAssociationMap
           key1 -> { policy, value1 }
           key2 -> { policy, value2 }
```

第一层以宿主对象身份定位其关联字典；第二层用调用方提供的唯一 key 定位 value 与策略。key 比较的是指针身份，所以推荐静态变量地址或 selector，不用内容可能相同的临时 C 字符串。

### 22.2 set 的锁内外时序

受控实现会先在锁外按 policy acquire/copy 新值，再持锁查找/替换 map，最后在锁外 release 旧值。原因是 retain/release/copy 可能执行用户代码或触发 dealloc；若在全局 association 锁内执行，会造成重入、长临界区甚至死锁。

```text
acquire(newValue)       // 锁外
lock associations
old = map[object][key]
map[object][key] = new
unlock
release(oldValue)       // 锁外
```

这是一条通用并发设计经验：锁内只维护数据结构不变量，可能回调未知代码的动作放锁外，但要先通过所有权保证对象在锁外仍有效。

### 22.3 宿主释放时如何清理

Runtime 会记录某类/对象曾有 association，在对象析构路径移除该对象的关联 map，并按每个 policy 释放 value。于是关联对象会延长 value 生命周期到宿主析构或显式设置 nil。

如果把大型缓存、timer、Block 附着到 `UIViewController`，完全可能形成隐蔽强环。Memory Graph 会显示强边，但源码里没有 property，排查难度更高；因此关联对象只适合小型、局部、文档化的扩展状态。

## 23. 源码精读八：KVO 的动态子类完整过程

### 23.1 注册观察时发生什么

传统自动 KVO 的概念流程：

1. 首次观察 `Person` 实例时，Foundation 查找/创建名似 `NSKVONotifying_Person` 的动态子类。
2. 为被观察 key 的 setter 添加覆盖实现。
3. 覆盖 `class` 等方法，让普通业务仍看起来像原类；可能覆写 dealloc 等以管理观察关系。
4. 将**该实例**的 isa 指向动态子类。其他未观察的 Person 实例仍是原类。
5. 后续 `person.name = ...` 按正常消息派发命中动态子类 setter。

这种 per-instance isa-swizzling 解释了为什么 KVO 不需要修改原类，也解释了调试器看到动态子类的现象。

### 23.2 动态 setter 怎样包裹原 setter

概念实现不是简单在 setter 后 post notification：

```objc
- (void)kvo_setName:(NSString *)value {
    [self willChangeValueForKey:@"name"];
    // 以 super 语义调用原 Person 的 setName:
    [super setName:value];
    [self didChangeValueForKey:@"name"];
}
```

`will/did` 管理嵌套变更、旧值/新值、prior 通知及观察者分发。真实 Foundation 实现私有且更复杂，但这条时序解释了：直接写 `_name` 绕开 setter不会触发自动 KVO；手动 KVO 必须严格成对。

### 23.3 依赖 key 与集合 KVO

若 `fullName` 由 `firstName + lastName` 计算，只观察 fullName 的 setter没有意义，因为它可能没有 setter。可通过 `keyPathsForValuesAffectingFullName` 声明依赖：firstName/lastName 变化时，KVO 将 fullName 视为变化。

对 to-many relationship，直接突变内部 `NSMutableArray` 也可能绕开 KVO。应使用 KVC mutable proxy（如 `mutableArrayValueForKey:`）或正确的集合访问器，使插入/删除携带 index/change kind 通知。

### 23.4 KVO 最危险的重入

KVO 通常同步发生在 setter 调用栈中。观察者 A 在回调里再次写该属性，会嵌套进入 setter；观察者 B 可能在外层/内层不同阶段看到状态。多观察者之间也不应依赖通知顺序。

解决思路：把被观察状态视作 source of truth；回调只派生展示，不反写源状态；必须纠正值时先比较、设置重入 guard 或把修正调度到下一事件循环，并对多线程变更串行化。

## 24. 源码精读九：RunLoop 一轮到底做什么

### 24.1 RunLoop 不是 while(true) 空转

Core Foundation 的 RunLoop 机制本质是“处理就绪事件，没有事件时让线程睡眠”。教学时序：

```text
进入某个 mode
  -> 通知 observers：entry
  -> 处理待执行 blocks
  -> 通知：before timers
  -> 通知：before sources
  -> 处理 Source0（应用显式 signal 的非端口源）
  -> 若有 Source1/端口消息已就绪，处理它
  -> 通知：before waiting
  -> 通过内核等待机制休眠线程
  -> 被端口、timer、手动唤醒或超时唤醒
  -> 通知：after waiting
  -> 处理唤醒原因对应的 Source1/timer/block
  -> 判断退出、超时或继续下一轮
```

真实 `CFRunLoop.c` 分支和顺序更多；稳定理解是：mode 决定当前轮可见的 sources/timers/observers，内核等待避免空耗 CPU，回调都在运行该 RunLoop 的线程执行。

### 24.2 Source0 与 Source1 的差别

- Source0 没有关联内核端口。调用方改变其 signal 状态后，还需主动唤醒 RunLoop；触摸事件后续处理、`performSelector` 等机制可涉及这一类概念。
- Source1 关联 Mach port/内核消息，消息到达可以直接唤醒正在等待的 RunLoop；系统事件、跨进程/线程端口通信常经此路径。

它们不是业务 API 分类，而是理解“为什么只 signal 不 wake 不执行”“为什么端口消息能唤醒线程”的机制模型。

### 24.3 Timer 为什么不保证准点

Timer 设置的是“不早于某个 fire date 才有资格处理”。若 RunLoop 正在执行耗时回调、处于不包含该 timer 的 mode、线程未获得调度，触发就会延后。RunLoop 不会倒退时间补齐所有错过次数。

因此 timer 不适合作精确计时源；倒计时 UI 应用 `targetDate - currentDate` 计算剩余时间，而不是每 tick 简单减一。高精度音视频调度使用更合适的系统时钟/音视频 API。

### 24.4 Autorelease pool 与主 RunLoop 的关系

UIKit/AppKit 通常在主事件循环边界设置 autorelease pool：一轮事件期间创建的临时 autorelease 对象，在合适的循环边界集中释放。这解释了为何短时间大量创建临时对象时内存可能先上升、下一轮再下降。

它不是“每条语句后立即释放”。若一轮回调自身有十万次循环，必须在循环内部建立局部 `@autoreleasepool`，否则要等整轮回调返回才能排空。

## 25. 源码精读十：Property 从声明到访问器

### 25.1 `@property` 不是一个字段

```objc
@property (nonatomic, copy) NSString *name;
```

property 声明至少表达三类信息：

1. 编译期访问器接口：`-name` 与 `-setName:`。
2. 属性元数据：类型、copy/strong/weak、nonatomic、readonly 等编码，供 Runtime 反射。
3. 在允许自动合成时，编译器生成 `_name` ivar 和访问器实现。

如果只在 Category 声明 property，通常只有前两项；没有 ivar，编译器也不会替 Category 合成访问器。所以运行时调用 setter 会因未实现而崩溃，除非手写访问器并把值存在关联对象或其他位置。

### 25.2 `@synthesize` 与 `@dynamic`

- `@synthesize name = _backingName;` 明确由编译器生成访问器并使用指定 ivar。现代编译器通常能自动合成，手写只在特殊命名/兼容场景需要。
- `@dynamic name;` 告诉编译器“不要合成，也不要因当前类缺实现而警告；实现会在运行时提供”。Core Data 的动态属性、消息转发/动态方法解析可使用它。

`@dynamic` 不会自动生成任何实现。若 Runtime/框架最终没提供，消息发送仍会走转发并以 unrecognized selector 结束。

### 25.3 `strong` setter 的自赋值安全

语义上必须先保活新值，再释放旧值：

```text
newValue = retain(value)
oldValue = _name
_name = newValue
release(oldValue)
```

若反过来且 `value == _name`，唯一强引用可能先被释放。Clang 常使用 `objc_storeStrong` 或经优化的等价代码完成这组操作；不能根据某次反汇编断言它必定调用具体 helper。

### 25.4 `copy` setter 调用了谁

```text
newValue = [value copy]
oldValue = _name
_name = newValue
release(oldValue)
```

动态派发决定真实 copy 行为：不可变 `NSString` 的 `copy` 可能返回自身并增加/转移所有权；`NSMutableString` 的 `copy` 通常得到不可变独立对象；`mutableCopy` 则要求可变结果。容器 copy 通常只复制容器结构，不递归 copy 元素。

这说明 `copy` 属性的核心不是“每次一定分配新内存”，而是要求对象提供符合 `NSCopying` 的值边界。

### 25.5 atomic 访问器内部保证了什么

自动合成 atomic 对象 getter/setter 需要对单次读取/写入建立同步，使 getter 不返回“写到一半”的对象值，并在返回时保持结果有效。Runtime/Foundation 可能使用锁和 retain/autorelease 协作；具体实现不是 API。

但以下仍不安全：

```objc
if (self.items.count == 0) { // 第一次 getter
    self.items = buildItems(); // 另一次 setter；中间状态可变化
}
```

atomic 没有把两条消息包成同一事务，也没有保护 `NSMutableArray` 内部突变。线程安全必须围绕完整不变量选择锁/队列。

## 26. 源码精读十一：Foundation 类簇与集合枚举

### 26.1 为什么打印出的类名不是 `NSArray`

Foundation 大量使用 Class Cluster：公开的 `NSArray`/`NSString` 是抽象门面，实际根据元素数量、可变性、存储方式返回私有具体子类。空数组、单元素数组、多元素不可变数组可能是不同具体类。

类簇的价值：保持 API 稳定，内部可针对常见情况优化内存和算法；代价是业务不能依赖私有类名。正确判断用公开抽象（`isKindOfClass:NSArray.class`）和能力，不对 `__NSArrayI` 等私有名称写分支。

### 26.2 字面量如何落到工厂方法

```objc
NSArray *array = @[a, b];
NSDictionary *dict = @{key: value};
```

字面量是编译器语法糖，概念上构造对象指针 C 数组并调用 Foundation 工厂方法。数组/字典不能直接包含 nil，因为 nil 在传统可变参数/C 数组语义中代表缺失或终止；字面量中某元素为 nil 会抛异常。用 `NSNull` 显式表示集合中的“空值”，但消费方必须识别它不是 nil。

### 26.3 Fast Enumeration 协议怎样批量取元素

`for (id obj in collection)` 会调用 `countByEnumeratingWithState:objects:count:`。集合向编译器提供：

- 一批对象地址 buffer，减少每个元素一次消息发送；
- 当前位置 state，支持分批继续；
- mutation 指针/计数，用于检测枚举期间结构改变。

概念循环：

```text
while ((count = collection 提供下一批对象) > 0) {
    检查 mutation 标记是否改变
    for batch 中每个对象：执行循环体
}
```

这通常比反复 `objectAtIndex:` 更适合通用集合，并允许自定义集合遵循 `NSFastEnumeration`。mutation 检测是 fail-fast 调试机制，不提供多线程同步。

### 26.4 NSDictionary 的 hash/equality 查找链

插入 key 时字典获取 `hash` 定位候选桶，再用 `isEqual:` 区分哈希冲突。查找时重复同样过程。因此 key 必须遵守：

```text
[a isEqual:b] == YES  =>  a.hash == b.hash
```

反向不要求成立，不同对象可以 hash 相同，字典会继续 equality 比较。key 通常会被 copy；可变对象作 key 后再改变参与 hash 的字段，会使其逻辑位置和当前 hash 不一致，出现无法查找等破坏。

## 27. 源码精读十二：Protocol、Selector 与类型系统的真实边界

### 27.1 Protocol 元数据不等于实现

编译器为 protocol 生成名称、继承的 protocols、required/optional 的实例/类方法描述、属性描述等元数据。`class_conformsToProtocol`/`conformsToProtocol:` 检查声明关系，不会逐个动态验证所有 required 方法真的有可执行 IMP。

类声明遵循协议但漏实现 required 方法，编译器通常警告；动态生成/转发场景也可能使实现到运行时才出现。所以：

- `conformsToProtocol:` 回答“声明上是否遵循”。
- `respondsToSelector:` 回答“当前对象是否能处理某个具体消息”。
- 真正调用仍经过正常消息派发/转发。

### 27.2 `id`、`Class`、`instancetype` 的区别

- `id` 是任意 Objective-C 对象引用；编译器缺少具体静态类信息，但运行时仍有真实 class。
- `Class` 是类对象引用；向它发的是类消息，查找从 meta-class 开始。
- `instancetype` 只能用于方法返回类型，表达“返回接收者动态类型的实例”。它让 `[Subclass factory]` 静态推断为 Subclass，比返回 `id` 更安全。

`instancetype` 不保证运行时一定返回新对象或同一具体类；初始化器仍可返回类簇中的私有子类。它是静态类型关系，不是对象分配规则。

### 27.3 轻量泛型为什么不改变 Runtime 容器

```objc
NSArray<NSString *> *names;
```

轻量泛型主要进入 Clang 类型系统和头文件/module 信息，帮助编译器检查、改善 Swift 导入；`NSArray` 运行时仍可被不安全代码塞入其他对象，通常不会为每个插入自动生成泛型类型检查。

因此外部 JSON、`id`、反射或旧 API 的数据仍要运行时校验。轻量泛型提高的是静态可信度，不是 Java/C++ 式独立的参数化运行时类。

### 27.4 nullability 的跨语言意义

`nonnull`/`nullable` 不改变对象指针的机器表示，也通常不会自动插入 nil 崩溃检查；它们让编译器发出诊断，并决定 Swift 导入为非 Optional/Optional。错误标注会把风险转嫁给 Swift：把实际可 nil 标成 nonnull，Swift 调用方可能在没有显式解包的位置遇到运行时问题。

标注 API 应从真实契约出发：参数 nil 是否有语义、失败是否返回 nil、completion 是否可能缺字段。`NS_ASSUME_NONNULL_BEGIN` 只减少书写，不能替代逐个审计 nullable 边界。

## 28. 基于 Edge 收藏资料的讲解索引

以下条目来自 Microsoft Edge 的 iOS 收藏夹，只用于只读参考；文章可能基于较旧 objc4/Xcode，文中内部字段必须与当前 Apple/Clang 资料交叉验证：

- [深入理解 Objective-C：Category（美团技术团队）](https://tech.meituan.com/2015/03/03/diveintocategory.html)：Category 编译产物、`__objc_catlist`、attach、`+load`、关联对象。
- [Objective-C 引用计数原理（yulingtianxia）](https://yulingtianxia.com/blog/2015/12/06/The-Principle-of-Refenrence-Counting/)：旧 objc4 的 non-pointer isa、SideTable、weak table、retain/release 路径。
- [Objective-C 消息发送与转发机制原理（yulingtianxia）](https://yulingtianxia.com/blog/2016/06/15/Objective-C-Message-Sending-and-Forwarding/)：架构汇编入口、cache lookup、`lookUpImpOrForward`、forwarding。
- [2015 Objective-C 新特性（Sunnyxx）](https://blog.sunnyxx.com/2015/06/12/objc-new-features-in-2015/)：轻量泛型、协变/逆变、nullability、`__kindof` 等现代 OC API 表达能力。
- [从预编译角度理解 Swift 与 Objective-C 及混编机制](https://juejin.cn/post/6934555287978409991)：头文件、module、桥接与混编编译链路的补充视角。

## 29. 参考资料（优先级从规范到实现）

- [Clang：Objective-C Automatic Reference Counting 规范](https://clang.llvm.org/docs/AutomaticReferenceCounting.html)：ARC 限定符、运行时 helper、桥接与语义的首要来源。
- [Apple：Objective-C Runtime API](https://developer.apple.com/documentation/objectivec/objective-c-runtime)：公开 Runtime API 参考。
- [Apple：Objects, Classes, and Messaging](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjectiveC/Chapters/ocObjectsClasses.html)：对象、类、消息与点语法。
- [Apple：`forwardInvocation:`](https://developer.apple.com/documentation/objectivec/nsobject-swift.class/forwardinvocation%3A)：完整消息转发的公开契约。
- [Apple Open Source：objc4 `objc-runtime-new.mm`](https://github.com/opensource-apple/objc4/blob/master/runtime/objc-runtime-new.mm)：类、方法查找、non-pointer `isa` 等实现阅读入口；注意仓库版本与本机系统可不同。
- [LLVM Blocks Runtime：`Block_private.h`](https://llvm.googlesource.com/llvm-project/+/refs/tags/llvmorg-20.1.4/compiler-rt/lib/BlocksRuntime/Block_private.h)：Block 内部结构的开源阅读入口。
- [Apple：Advanced Memory Management Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html)：对象图、所有权和 autoreleasepool。
- [Apple：Concurrency Programming Guide](https://developer.apple.com/library/archive/documentation/General/Conceptual/ConcurrencyProgrammingGuide/)：队列与并发设计原则。
