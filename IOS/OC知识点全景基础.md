# Objective-C（OC）知识点全景：基础分享讲义

> 适用对象：有一点编程基础、刚接触 iOS 的同学。目标不是背完语法，而是能读懂并写出安全、可维护的 OC 业务代码。
>
> 分享方式：每节按 **先会用 → 再理解为什么 → 最后避坑** 展开。示例默认 ARC 项目、Foundation/UIKit 环境。

## 0. 为什么今天仍要学 OC

- OC 是“**C + 面向对象 + 动态运行时**”：它保留 C 的类型、指针、结构体和函数，又通过对象、消息、协议、分类等机制构建 Cocoa Touch。
- 新项目通常优先 Swift；但存量 App、SDK、底层系统 API、混编以及面试/维护工作中，读写 OC 仍是核心能力。
- 学习边界：先掌握现代 ARC OC；MRR（手动 `retain/release`）用来理解内存与维护遗留代码，不建议新业务关闭 ARC。

## 1. 一张学习地图

```mermaid
flowchart LR
  A[C 基础与 Xcode] --> B[对象、类、方法、属性]
  B --> C[Foundation 常用类型]
  C --> D[内存管理与 Block]
  D --> E[协议、分类、KVC/KVO]
  E --> F[Runtime、并发、调试]
```

## 2. 文件、编译与最小程序

### 2.1 `.h` 和 `.m` 是什么

- `.h`（header）写“别人可以怎样使用我”：类/协议/方法/属性声明。`#import` 会确保同一头文件只被导入一次。
- `.m`（implementation）写“我具体怎么做”：`@implementation`、私有方法、C 函数。类扩展通常写在 `.m` 顶部以隐藏私有属性。
- `#import <Foundation/Foundation.h>` 是系统框架；`#import "Person.h"` 是工程头文件。避免在头文件引入不必要的重量级依赖，能前置声明 `@class Book;` 时就前置声明。

### 2.2 第一个对象

```objc
// Person.h：对外契约
@interface Person : NSObject
@property (nonatomic, copy) NSString *name;
- (instancetype)initWithName:(NSString *)name;
- (void)sayHelloTo:(NSString *)friendName;
@end

// Person.m：实现细节
@implementation Person

- (instancetype)initWithName:(NSString *)name {
    self = [super init];
    if (self) {
        _name = [name copy]; // 初始化阶段可直接访问 ivar
    }
    return self;
}

- (void)sayHelloTo:(NSString *)friendName {
    NSLog(@"%@：你好，%@！", self.name, friendName);
}
@end
```

读法：`Person : NSObject` 表示继承；`-` 是实例方法，`+` 是类方法；方括号 `[p sayHelloTo:@"小明"]` 是向对象 `p` 发送消息。

### 2.3 C 基础不能跳过

- 标量：`NSInteger`、`CGFloat`、`BOOL`；对象指针如 `NSString *`。`NSInteger`/`CGFloat` 会随平台位宽适配，UI/集合索引优先用它们。
- 指针保存地址，不等于对象本身。`nil` 是对象指针为空，`Nil` 是类指针为空，`NULL` 常用于 C 指针；`NSNull` 是集合里表达“空值”的对象。
- `struct` 是值类型，赋值会复制内容；对象变量通常保存对象地址。不要把未初始化的指针当对象调用。
- `typedef NS_ENUM(NSInteger, DownloadState)` 定义枚举；`NS_OPTIONS` 定义可按位组合的选项。对外 API 选择语义更清楚的一个。

## 3. 对象、类、继承与消息

### 3.1 先建立直觉

- **类**像图纸，**对象**像按图纸造出的具体物品。`Person` 可创建多个对象，每个对象有自己的 `name`。
- **属性/实例变量**保存对象状态；**方法**定义对象收到某种消息后的行为。
- `NSObject` 是绝大多数 OC 类的根类，提供 `init`、`description`、`respondsToSelector:` 等基础行为。

### 3.2 方法的完整读法

```objc
- (NSInteger)sumFrom:(NSInteger)a to:(NSInteger)b;
+ (instancetype)personWithName:(NSString *)name;
```

- `-`/`+`：实例/类方法；括号中是返回类型；方法名由所有“冒号前的片段”组成，前者为 `sumFrom:to:`。
- 每个 `:` 对应一个参数。OC 的命名让调用处像一句话：`[calculator sumFrom:1 to:3]`。
- `instancetype` 表示“当前类的实例”，比具体类名更利于子类继承初始化器。
- `id` 表示任意对象类型；灵活但会失去部分编译检查。业务代码优先写清 `NSString *`、`NSArray<User *> *` 等类型。

### 3.3 继承、覆盖与 `super`

- 子类继承父类可见能力：`Student : Person`。只在“Student 是一种 Person”的真正 is-a 关系中使用继承；复用代码优先考虑组合。
- 覆盖父类方法时，通常先或后调用 `[super method]`，取决于父类契约。覆盖 `init` 必须先拿到 `[super init]` 的结果并检查 `self`。
- 不要在 `init`/`dealloc` 中随意调用可能被子类覆盖的方法：对象尚未/已经不完整，容易读到未初始化状态。

### 3.4 `nil`：安全但不代表没问题

- 向 `nil` 发消息通常不会崩溃：返回对象为 `nil`、数值为 `0`、结构体为零值。这能减少空指针崩溃。
- 代价是错误可能被静默吞掉。例如网络对象意外为空，页面可能“什么也没发生”。对不允许为空的输入，使用断言、错误处理或显式分支。

## 4. 属性（property）：小白最容易写错的地方

### 4.1 属性是访问器声明

```objc
@property (nonatomic, copy) NSString *title;
@property (nonatomic, strong) NSMutableArray<NSString *> *items;
@property (nonatomic, weak) id<MyCellDelegate> delegate;
@property (nonatomic, assign, getter=isLoading) BOOL loading;
```

编译器通常自动生成实例变量和 getter/setter；点语法 `self.title = @"OC"` 本质是调用 setter，`self.title` 是调用 getter。`_title` 是直接访问 ivar，绕过自定义 setter。

### 4.2 属性关键字速查

| 关键字 | 含义 | 常用场景 |
| --- | --- | --- |
| `strong` | 强持有对象，使其存活 | 默认对象属性、模型、子视图 |
| `weak` | 不持有；对象销毁后自动置 `nil` | delegate、反向引用、避免循环 |
| `copy` | 保存副本 | `NSString`、Block、对外暴露的不可变值 |
| `assign` | 直接赋值，不管理对象生命周期 | `NSInteger`、`BOOL`、`CGRect` 等非对象 |
| `nonatomic` | 不保证单个访问的原子性，性能较好 | iOS 绝大多数 UI/业务属性 |
| `readonly`/`readwrite` | 控制 setter 的可见性 | 对外只读、类扩展内可写 |

### 4.3 为什么 `NSString` 常用 `copy`

```objc
NSMutableString *source = [@"初始值" mutableCopy];
self.title = source;       // copy：self.title 保存独立不可变副本
[source appendString:@"被修改"];
// self.title 仍是“初始值”
```

若用 `strong` 持有外部传入的可变字符串，外部修改会意外改变你的属性。`copy` 是“值语义”防线；Block 同理，属性通常写 `copy`。

### 4.4 常见陷阱

- `weak` 不是“省内存”：若没有其他强引用，对象会立刻变 `nil`。新建子视图后只放 weak 属性而未添加到视图层级，会消失。
- `assign` 不能用于普通对象指针：对象释放后它会成为野指针；ARC 下对象用 `strong/weak/copy`。
- `atomic` 只保证一次 getter/setter 的某些原子性，不让“读-改-写”线程安全；并发一致性仍需串行化/锁/actor。

## 5. Foundation：对象世界的常用积木

### 5.1 字符串与数字

- 字面量：`@"文本"`、`@42`、`@YES`；格式化 `stringWithFormat:`。比较字符串内容用 `isEqualToString:`，不要用 `==` 比较两个对象地址。
- `NSNumber` 把标量装箱为对象，便于放进集合；取回时用 `integerValue`、`boolValue` 等。
- `NSDate` 是时间点，`NSDateFormatter` 用于展示/解析。格式器创建昂贵，不要在 cell 每次刷新时创建；网络日期格式指定 locale/timezone。

### 5.2 集合与泛型

```objc
NSArray<NSString *> *names = @[@"Ada", @"Lin"];
NSDictionary<NSString *, NSNumber *> *scores = @{ @"Ada": @100 };
NSSet<NSString *> *uniqueNames = [NSSet setWithArray:names];
```

- `NSArray` 有序；`NSDictionary` 键值映射；`NSSet` 无序且适合去重/成员判断。
- 不可变集合以 `NS` 开头，可变版本为 `NSMutable...`。不要在 fast enumeration 中修改同一集合，应先复制、倒序删除或收集待删除项。
- 轻量泛型 `<NSString *>` 主要带来编译器提示，运行时不会自动验证所有元素类型。

### 5.3 模型、相等性与复制

- 模型类需要区分“同一实例”（`==`）和“内容相等”（`isEqual:`）。若重写 `isEqual:`，也要重写 `hash`；否则放入 `NSSet`/作为字典 key 会出错。
- `NSCopying` 表示可复制，常见实现 `copyWithZone:`；可变/不可变类要明确 copy 返回的类型与深浅复制边界。
- `NSCoding`/`NSSecureCoding` 用于归档。新代码优先安全编码；任何解档数据都应视为外部输入，限制允许的类。

## 6. ARC、对象所有权与生命周期

### 6.1 ARC 到底做了什么

ARC（自动引用计数）由编译器在合适位置插入 `retain/release` 等操作。你不手写它们，但仍要设计好**谁强持有谁**。对象没有强引用后会被销毁，随后调用 `dealloc`。

![ARC 对象所有权与循环引用示意图](OC知识点全景基础.assets/arc-ownership.png)

图中：实线可理解为强引用；虚线代表应使用的弱引用；橙色闭环是“双方都强持有导致都不能释放”的风险。图片只表达关系，实际代码仍以对象图为准。

### 6.2 强、弱与循环引用

```objc
@interface DetailViewController ()
@property (nonatomic, strong) DataLoader *loader;
@end

// DataLoader 的 delegate 反向指回控制器，应为 weak
@property (nonatomic, weak) id<DataLoaderDelegate> delegate;
```

- **正向拥有**：控制器拥有 loader，`strong` 合理。
- **反向通知**：loader 只通知控制器、不拥有控制器，`weak` 合理。
- 排查顺序：画出“谁能拥有谁”；若出现强引用环，任选语义上不拥有对方的一边改弱；确认弱引用不会过早变空。

### 6.3 `dealloc` 和资源清理

- `dealloc` 说明对象正在销毁。ARC 下不要写 `[super dealloc]`，也通常不手动 `release` ivar。
- 它适合移除通知观察、取消不自动解绑的 C API/监听、关闭文件描述符等；但更好的策略是在生命周期更早、语义明确的位置主动 `invalidate`/`stop`。
- 验证泄漏：反复进入退出页面，在 `dealloc` 打断点；配合 Xcode Memory Graph、Instruments Leaks/Allocations。

### 6.4 autoreleasepool（理解即可）

- `@autoreleasepool { ... }` 将临时 autorelease 对象延迟释放到池排空时。主线程 RunLoop 通常已提供池。
- 大循环创建大量临时对象时可加局部池降低峰值：`for (...) { @autoreleasepool { ... } }`。
- 它不是替代 `strong/weak` 的万能“内存回收”；ARC 下仍要先修好持有关系。

## 7. Block：把一段代码当作值

### 7.1 最小用法

```objc
typedef void (^DownloadCompletion)(NSData * _Nullable data, NSError * _Nullable error);

- (void)loadDataWithCompletion:(DownloadCompletion)completion {
    // 异步结束后：必须在所有路径回调一次
    completion(data, nil);
}

[client loadDataWithCompletion:^(NSData *data, NSError *error) {
    if (error) { return; }
    // 更新结果
}];
```

- `^` 表示 Block；它可以捕获定义处的外部变量，稍后执行。常用作回调、动画、枚举和 GCD 任务。
- 回调设计应明确：在哪个队列调用、是否必定回调、`data/error` 是否互斥、是否支持取消。不要让调用方猜。

### 7.2 捕获与 `__block`

- 普通捕获的局部变量在 Block 中只读；要在 Block 内修改外部变量，使用 `__block`。但 `__block` 不等于自动避免循环引用。
- Block 属性使用 `copy`；当 Block 逃离当前作用域时，需要其在堆上保持有效，`copy` 表达这个所有权契约。

### 7.3 Block 循环引用：最常见的内存题

![Block 异步回调与打破循环引用示意图](OC知识点全景基础.assets/block-lifecycle.png)

当 `self` 强持有一个对象/任务，而任务强持有 completion，completion 又强捕获 `self`，就形成环。常用写法：

```objc
__weak typeof(self) weakSelf = self;
[self.loader loadDataWithCompletion:^(NSData *data, NSError *error) {
    __strong typeof(weakSelf) self = weakSelf;
    if (!self || error) { return; }
    [self render:data];
}];
```

这里 `weakSelf` 不延长控制器寿命；进入回调后短暂 `strong` 化，保证本次渲染过程中对象不突然释放。不是所有 Block 都必须弱化：若 Block 不被 `self` 所拥有，或需要任务期间强保活，盲目 weak 反而会丢工作。

## 8. Protocol、Delegate、Notification 与 KVO

### 8.1 Protocol：能力契约

```objc
@protocol LoginViewDelegate <NSObject>
- (void)loginViewDidTapSubmit:(id)sender;
@optional
- (void)loginViewDidTapHelp:(id)sender;
@end
```

- Protocol 只约定“能做什么”，不关心具体类；`<NSObject>` 表示具备 NSObject 常见行为。
- 必须实现的方法默认 `@required`；可选方法调用前要 `respondsToSelector:`。Delegate 属性通常 `weak`，避免被控件反向持有。
- Delegate 适合一对一、需要返回决策或顺序清晰的通信。

### 8.2 三种通信方式怎么选

| 方式 | 适合 | 注意 |
| --- | --- | --- |
| Delegate | 一对一、行为决策 | `weak`，职责单一 |
| Block | 一次性结果、就地回调 | 生命周期、循环引用、队列 |
| Notification | 一对多、弱耦合广播 | 名称/载荷契约、及时移除/生命周期 |
| KVO | 观察某个属性变化 | 只用于合规 key path，严格管理观察关系 |

### 8.3 Notification 与 KVO

- Notification 是“广播一条发生过的事”，如登录状态变化；payload 放在 `userInfo`，键应集中定义，监听者要能处理重复和乱序通知。
- KVO 是“观察一个属性值”，常见于 Cocoa 体系。现代业务中应优先更明确的回调/状态机制；维护 KVO 时使用基于 token 的 API、在正确生命周期失效，避免重复移除或对象已销毁仍回调。
- 二者都不是跨模块万能总线。若调用关系明确，优先协议或 Block；若状态很重要，提供可查询的 source of truth。

## 9. UIKit 入门中的 OC 实践

- `UIViewController`：在 `viewDidLoad` 做一次性初始化；在 `viewWillAppear:`/`viewDidAppear:` 做需要随展示刷新/开始的工作；不要把网络请求、无限循环或繁重计算放主线程。
- `UITableView`/`UICollectionView`：cell 可被复用。配置 cell 时必须覆盖所有展示状态；异步图片要校验当前 model/id，防止旧请求回填到新 cell。
- Target-Action：按钮把事件发送给 target 的 selector，本质仍是动态消息。selector 的参数签名必须符合控件约定。
- UI 只能在主线程更新：异步回调中使用 `dispatch_async(dispatch_get_main_queue(), ^{ ... })` 回主队列。

## 10. 小白必会调试清单

- 编译报错先看最早一条：类型不匹配、未声明 selector、空安全标注、头文件循环依赖最常见。
- `NSLog(@"%@", object)` 看对象描述；`po object` 在 LLDB 打印对象；断点查看调用栈，不要只靠猜。
- 崩溃“unrecognized selector”：对象没有这个方法，检查拼写、实际类型、分类是否链接、selector 是否正确。
- `EXC_BAD_ACCESS`：常见为访问已释放对象/野指针；开启 Zombies、Address Sanitizer（适用时）与 Memory Graph。
- `__NSCF...` 类型转换崩溃：服务端字段类型与预期不一致；先校验 JSON 类型，不要强转。

## 11. 基础练习与验收

完成一个“图书清单”页面：模型 `Book`、增删改查、table view、delegate 回调、异步模拟加载、错误态。验收：

- 能解释每个对象属性为何是 `strong/weak/copy/assign`；页面退出 `dealloc` 会执行。
- Block 回调不产生循环引用，且 UI 回主线程更新。
- 能用 protocol、Block、notification 分别实现一个合理的通信需求并说明取舍。
- 在 Dynamic Type 下文本不截断；列表复用后内容正确。

## 12. 资料来源与延伸阅读

- [Apple：Programming with Objective-C](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ProgrammingWithObjectiveC/)：对象、类、属性、协议、Block 等语言基础。
- [Apple：Advanced Memory Management Programming Guide](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/MemoryMgmt/Articles/MemoryMgmt.html)：引用计数、所有权规则、弱引用和 autorelease pool。
- [Apple：The Objective-C Programming Language](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjectiveC/)：语言对象模型、消息、分类等资料。
- [Apple：Archives and Serializations](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/Archiving/Archiving.html)：`NSCoding`、对象图与安全归档。
- [Apple：Xcode Instruments](https://developer.apple.com/xcode/instruments/)：内存、性能和泄漏定位入口。
