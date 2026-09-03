这里的 **Object-based**，不要简单理解成“使用 C++ class”。在 Windows 驱动语境里，它更接近：

> **把驱动运行过程中需要管理的资源、状态和操作，组织成一个个由框架统一管理的 Object。**

KMDF 尤其明显。

例如：

```text
Driver
  │
  ├── Device
  │
  ├── Queue
  │     ├── Request
  │     ├── Request
  │     └── Request
  │
  ├── Interrupt
  │
  ├── Timer
  │
  └── WorkItem
```

这些都是不同类型的 Framework Object。

### 1. 先从普通 C 的方式看

假设你自己设计一个驱动框架，可能会写：

```cpp
struct DeviceContext
{
    HANDLE device;
    HANDLE interrupt;
    HANDLE queue;
    HANDLE timer;

    bool started;
    bool stopping;
};
```

然后到处管理：

```cpp
CreateDevice();
CreateQueue();
CreateInterrupt();
CreateTimer();

DestroyTimer();
DestroyInterrupt();
DestroyQueue();
DestroyDevice();
```

问题很快就出现了：

```text
谁创建？
谁释放？
什么时候释放？
设备拔掉怎么办？
设备启动失败怎么办？
多个线程同时访问怎么办？
PnP 状态变化怎么办？
电源状态变化怎么办？
```

驱动程序特别容易遇到这些问题，因为它不是普通的：

```text
main()
  ↓
执行
  ↓
return
```

而是长期存在于 Kernel 中，并且受到：

```text
PnP
Power Management
I/O Manager
Interrupt
DMA
IRP
多个线程
Hardware
```

等多个系统组件的异步控制。

------

### 2. Object-based 的核心思想

于是 Framework 可以把资源包装成 Object：

```text
WDFDEVICE
WDFQUEUE
WDFREQUEST
WDFINTERRUPT
WDFTIMER
WDFWORKITEM
```

例如：

```cpp
WDFQUEUE queue;
```

这个 `queue` 不只是一个简单的 `std::queue`。

它代表：

> “KMDF Framework 创建并管理的一个 I/O Queue 对象。”

然后你告诉 Framework：

```cpp
WDF_IO_QUEUE_CONFIG_INIT_DEFAULT_QUEUE(
    &queueConfig,
    WdfIoQueueDispatchSequential
);

queueConfig.EvtIoRead = EvtIoRead;

WdfIoQueueCreate(
    device,
    &queueConfig,
    WDF_NO_OBJECT_ATTRIBUTES,
    &queue
);
```

你主要是在做两件事情：

```text
创建 Object
    +
告诉 Object 遇到某种事件时调用哪个 Callback
```

之后大量工作由 KMDF 完成。

------

### 3. 这和你之前看到的 WDM 有什么区别？

WDM 中：

```cpp
DriverObject->MajorFunction[IRP_MJ_READ]
    = DispatchRead;
```

你实际上是在维护一个：

```text
函数指针表
```

Windows：

```text
IRP
 ↓
DriverObject
 ↓
MajorFunction[]
 ↓
DispatchRead()
```

很多底层细节需要驱动自己处理。

而 KMDF：

```text
                 KMDF Framework
                       │
                       ▼
                    WDFQUEUE
                       │
                 WDFREQUEST
                       │
                       ▼
                  EvtIoRead()
```

Framework 会介入中间。

因此可以把它简单理解成：

```text
WDM：

Windows → IRP → 你的代码

KMDF：

Windows → Framework Object → 你的 Callback
```

这就是为什么 KMDF 的代码看起来不像传统 WDM。

------

### 4. 为什么驱动程序特别适合 Object-based？

因为驱动里面存在大量“生命周期”。

比如一个 USB 设备：

```text
设备插入
   ↓
创建 Device
   ↓
创建 Queue
   ↓
创建 Interrupt
   ↓
设备工作
   ↓
收到 Request
   ↓
处理 Request
   ↓
设备拔出
   ↓
停止 Queue
   ↓
释放 Interrupt
   ↓
释放 Queue
   ↓
释放 Device
```

这实际上就是一个典型的：

```text
Object Lifecycle
```

而不是单纯的函数调用。

Framework 可以把它变成：

```text
WDFDEVICE
    │
    ├── WDFQUEUE
    │      └── WDFREQUEST
    │
    ├── WDFINTERRUPT
    │
    └── WDFTIMER
```

然后建立 **Parent-Child Object Relationship**。

例如可以抽象成：

```text
WDFDEVICE
    │
    ├── Queue
    ├── Interrupt
    └── Timer
```

当 Device 生命周期结束时，Framework 可以按照对象关系进行清理。

这比驱动作者自己到处：

```cpp
free()
delete
IoDeleteDevice()
IoCompleteRequest()
Cancel...
```

更容易控制。

------

### 5. 还有一个非常重要的原因：状态封装

例如一个 `WDFREQUEST`，Framework 内部实际上需要管理很多东西：

```text
WDFREQUEST
    │
    ├── IRP
    ├── Request state
    ├── cancellation state
    ├── queue state
    ├── synchronization
    ├── memory information
    └── completion information
```

你不需要直接操作这些内部状态。

你只需要：

```cpp
WdfRequestComplete(
    Request,
    STATUS_SUCCESS
);
```

Framework 负责剩下的事情。

所以 Object-based 的另一个核心思想是：

> **把复杂的内部状态封装起来，只向驱动暴露稳定的操作接口。**

这和现代软件工程里的 encapsulation 非常类似。

------

### 6. 但是为什么不用 C++ class？

这是理解 Windows Driver 很重要的一点。

KMDF 是 C API：

```cpp
WDFDEVICE
WDFQUEUE
WDFREQUEST
```

看起来不像：

```cpp
class Device {};
class Queue {};
class Request {};
```

实际上 KMDF 内部当然可以实现非常复杂的数据结构，但对驱动作者暴露的是 C 风格接口。

例如：

```cpp
WdfRequestComplete(Request, STATUS_SUCCESS);
```

而不是：

```cpp
Request->Complete(STATUS_SUCCESS);
```

因此：

```text
Object-based
        ≠
C++ Object-oriented
```

更准确地说：

```text
Object-based
    =
资源/状态/生命周期以 Object 为中心进行组织
```

而：

```text
Object-oriented
    =
Object + Encapsulation + Inheritance + Polymorphism ...
```

两者不是完全等价的概念。

------

### 7. 为什么 Windows Kernel 特别喜欢这种设计？

因为 Windows Kernel 本身就是一个巨大的 Object Manager 架构。

你在 Windows Kernel 中会遇到：

```text
Process
Thread
File
Event
Mutex
Semaphore
Section
Token
Device
...
```

很多内核资源都有：

```text
Object
   │
   ├── Type
   ├── State
   ├── Reference Count
   ├── Lifetime
   └── Access
```

例如用户态：

```cpp
HANDLE hFile;
HANDLE hEvent;
HANDLE hThread;
```

这些 HANDLE 背后，本质上也是 Kernel Object。

所以 KMDF 的 Object Model 并不是一个孤立的设计，它和 Windows Kernel 本身的设计思想是非常一致的。

------

### 8. 可以把 WDM → KMDF 的变化理解成这样

这是我认为最适合你目前理解阶段的一张图：

```text
WDM
──────────────────────────────

DriverObject
     │
     └── MajorFunction[]
              │
              ▼
         DispatchXXX()
              │
              ▼
             IRP
              │
              ▼
       驱动自己管理大量状态
       驱动自己管理生命周期
       驱动自己处理很多同步
       驱动自己处理取消
       驱动自己管理队列


                ↓
             KMDF
                ↓


KMDF
──────────────────────────────

                 Framework
                     │
       ┌─────────────┼─────────────┐
       ▼             ▼             ▼
   WDFDEVICE      WDFQUEUE     WDFINTERRUPT
                     │
                     ▼
                 WDFREQUEST
                     │
                     ▼
                 EvtIoRead()
                     │
                     ▼
                  你的代码
```

因此，**KMDF 的最大价值不是“把 WDM API 换了一套名字”，而是改变了驱动开发者需要承担的抽象层次。**

WDM 更接近：

> “Windows 把 IRP 和 Kernel Object 给你，你自己管理。”

KMDF 更接近：

> “我提供一个 Driver/Device/Queue/Request 等 Object Model，生命周期、队列、PnP、Power、同步等大量通用机制由 Framework 管理，你主要实现设备相关的 Callback。”

这也是为什么你之前看到 KMDF 中大量都是 `EvtXXX`：**你的代码从“主动管理整个驱动流程”，逐渐变成“向 Framework 注册事件处理函数”。**