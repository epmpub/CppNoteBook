## WDM vs KMDF的区别

可以把 Windows 驱动模型大致理解成：

```text
Windows 早期
    │
    ├── VxD
    │     └── Windows 9x/ME 时代的重要驱动模型
    │
    └── NT Driver Model
          │
          └── WDM
                │
                ├── WDM/WDM-like driver
                │
                ├── KMDF
                │
                └── UMDF
```

### 1. WDM 不是 Windows 98/ME 的主要驱动模型

这里是最容易混淆的地方。

Windows 98/ME 属于 **Windows 9x** 系列，它们主要使用：

```text
VxD
Virtual Device Driver
```

例如：

```text
Windows 95
Windows 98
Windows ME
       │
       └── VxD 驱动模型
```

而：

```text
Windows NT
Windows 2000
Windows XP
Windows Vista
Windows 7
...
       │
       └── NT Kernel Driver Model
              │
              └── WDM
```

所以如果你说：

> WDM 可以为 Windows 98/ME 设计驱动

这个说法是不准确的。

WDM 的目标实际上是统一 **Windows 98/ME 和 Windows 2000** 的部分设备驱动模型，使厂商能够尽可能共享驱动代码。

但 Windows 9x 本身仍然有它自己的 VxD 架构，而且 WDM 在 9x 上有很多限制。

因此从今天学习 Windows 驱动的角度，最好直接把：

```text
Windows 9x → VxD
Windows NT 系列 → WDM → KMDF
```

作为主要认知框架。

------

### 2. WDM 的核心思想

你上一条问到：

```cpp
DriverObject->MajorFunction[IRP_MJ_READ] = DDDispatchRead;
DriverObject->MajorFunction[IRP_MJ_WRITE] = DDDispatchWrite;
```

这正是 WDM 的典型思想。

WDM 大量暴露 Windows 内核对象和底层机制：

```text
DriverObject
    │
    ├── MajorFunction[]
    │
    ├── DriverUnload
    │
    └── DriverStartIo

DeviceObject
    │
    ├── DeviceExtension
    └── ...
    
IRP
    │
    ├── MajorFunction
    ├── Parameters
    ├── UserBuffer
    └── ...
```

驱动开发者需要自己处理很多事情：

```text
IRP
 ↓
Dispatch Routine
 ↓
检查 IRP
 ↓
获取参数
 ↓
同步
 ↓
队列
 ↓
设备状态
 ↓
完成 IRP
 ↓
IoCompleteRequest()
```

因此 WDM 给你的感觉会非常“底层”。

------

### 3. KMDF 确实是在 WDM 之上提供 Framework

这个理解是正确的。

可以把关系简单理解成：

```text
              User Application
                     │
                     ▼
              Windows I/O Manager
                     │
                     ▼
                   WDM
                     │
          ┌──────────┴──────────┐
          │                     │
       WDM Driver             KMDF
                                │
                                ▼
                         KMDF Driver
```

KMDF 并没有消灭 WDM。

相反：

> **KMDF 本质上是建立在 WDM/I/O Manager 机制之上的驱动框架。**

KMDF 帮你封装了大量 WDM 中繁琐的生命周期、队列、同步、PnP、电源管理等逻辑。

------

### 4. KMDF 的 Object Model

你说的：

> KMDF 做了框架，采用了 Object-based 设计理念

这个理解非常重要。

例如 WDM 中，你可能直接操作：

```text
DEVICE_OBJECT
IRP
DRIVER_OBJECT
```

而 KMDF 中大量使用：

```text
WDFDEVICE
WDFQUEUE
WDFREQUEST
WDFMEMORY
WDFTIMER
WDFWORKITEM
WDFDPC
WDFINTERRUPT
```

例如：

```cpp
WDFDEVICE device;
WDFQUEUE queue;
WDFREQUEST request;
```

它们实际上代表 KMDF Framework 管理的对象。

于是你的程序模型从：

```text
WDM

DriverObject
    ↓
DeviceObject
    ↓
IRP
    ↓
Dispatch Function
```

变成：

```text
KMDF

Driver
  │
  └── Device
        │
        ├── Queue
        │     └── Request
        │
        ├── Interrupt
        │
        ├── Timer
        │
        └── WorkItem
```

这就是 KMDF 的核心思想之一。

------

### 5. 但这里的 Object 不完全等于 C++ Object

这一点非常值得注意。

你看到：

```cpp
WDFDEVICE
WDFQUEUE
WDFREQUEST
```

很容易产生：

```text
WDFDEVICE ≈ C++ class
```

这样的理解，但并不准确。

KMDF 本身是 **C API**，例如：

```cpp
WdfIoQueueCreate(...)
WdfRequestComplete(...)
WdfDeviceCreate(...)
```

这些对象由 **KMDF Framework** 管理。

所以更准确的理解是：

```text
WDM

你直接管理大量 Kernel Object
        ↓
你自己处理生命周期/同步/队列/IRP


KMDF

Framework Object Model
        ↓
KMDF Framework 管理对象生命周期
        ↓
你通过 WDF API 操作这些对象
```

也就是说，KMDF 的重要变化不是：

> “把 C 改成了 C++”

而是：

> **把复杂的 WDM 驱动状态和资源管理，抽象成由 Framework 管理的对象。**

------

### 6. 这也解释了为什么 KMDF 有大量 `EvtXXX`

你之前问过：

```cpp
EvtDevicePrepareHardware
EvtDeviceReleaseHardware
EvtIoRead
EvtIoWrite
EvtIoDeviceControl
EvtDriverContextCleanup
```

现在就可以把它们串起来理解了。

WDM 更像：

```text
Windows
   │
   ▼
IRP
   │
   ▼
DriverObject->MajorFunction[]
   │
   ▼
你的 DispatchXXX()
```

而 KMDF 更像：

```text
Windows
   │
   ▼
KMDF Framework
   │
   ├── Device
   ├── Queue
   ├── Request
   ├── Interrupt
   └── ...
          │
          ▼
       EvtXXX()
```

所以：

```cpp
config.EvtIoRead = MyEvtIoRead;
```

本质上仍然是**函数指针注册**，只是你注册的是 KMDF Framework 定义的 callback，而不是直接操作：

```cpp
DriverObject->MajorFunction[IRP_MJ_READ]
```

------

### 7. 可以用一个非常直观的层次来理解

如果你正在学习 Windows Driver，我建议脑子里保持这个模型：

```text
                 Windows Kernel
                       │
              I/O Manager / PnP
                       │
              ┌────────┴────────┐
              │                 │
             WDM               KMDF
              │                 │
       DriverObject          WDFDRIVER
       DeviceObject          WDFDEVICE
       IRP                   WDFREQUEST
       MajorFunction[]       WDFQUEUE
       DispatchXXX()         EvtIoXXX()
              │                 │
              └────────┬────────┘
                       │
                  Hardware
```

所以一句话总结：

**WDM 是 NT 系列 Windows 的经典底层驱动模型；Windows 9x/ME 主要是 VxD。KMDF 则是在 WDM/Windows Kernel I/O 基础设施之上建立的现代驱动 Framework，通过 Object Model、Queue、Request、Device 等抽象，把大量 WDM 的底层管理工作交给 Framework。**

而你现在正在理解的 `DriverObject → MajorFunction[] → DispatchXXX`，正好就是**理解 WDM，再理解为什么 KMDF 要这么设计**的最佳切入点。