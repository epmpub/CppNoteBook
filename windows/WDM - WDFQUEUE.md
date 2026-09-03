WDFQUEUE

> `WDFQUEUE` 是 KMDF 管理的 **I/O Request Queue（I/O 请求队列）**，里面管理的是 `WDFREQUEST`，而不是简单地缓存 IRP；KMDF 根据你配置的 dispatch policy 决定什么时候把请求交给 `EvtIoXXX()`。

可以先用你熟悉的 C++ 思维理解：

```text
std::queue<Request>
```

大致类似：

```text
User
 │
 │ ReadFile()
 ▼
Windows I/O Manager
 │
 │ IRP
 ▼
KMDF
 │
 │ 转换/包装
 ▼
WDFREQUEST
 │
 ▼
WDFQUEUE
 │
 ├── Request A
 ├── Request B
 ├── Request C
 └── Request D
```

但这里的 `WDFQUEUE` 不只是：

```cpp
std::queue<WDFREQUEST>
```

它还负责**调度、并发控制、同步以及请求生命周期管理**。

### 关键在于 Dispatch Mode

例如：

```c
WDF_IO_QUEUE_CONFIG_INIT_DEFAULT_QUEUE(
    &queueConfig,
    WdfIoQueueDispatchSequential
);
```

这里的：

```text
WdfIoQueueDispatchSequential
```

意味着：

```text
Request A ────────→ EvtIoRead()
Request B ──┐
Request C ──┤ 等待
Request D ──┘
```

假设用户连续发送：

```text
ReadFile()
ReadFile()
ReadFile()
ReadFile()
```

那么可能形成：

```text
              WDFQUEUE
                 │
       ┌─────────┼─────────┐
       ▼         ▼         ▼
      A          B         C
       │
       ▼
 EvtIoRead(A)
       │
       │ 完成
       ▼
 EvtIoRead(B)
       │
       │ 完成
       ▼
 EvtIoRead(C)
```

因此你说的：

> “把 KMDF 发送的请求 IRP 缓存到 queue 里面，再执行”

对于 `Sequential` 模式来说，可以这么理解。

不过更准确地说：

> **请求进入 WDFQUEUE 后，如果当前不能立即 dispatch，KMDF 就让它处于队列中；当 Framework 判断可以处理时，再调用你的 `EvtIoRead/EvtIoWrite/EvtIoDeviceControl`。**

------

### 如果是 Parallel 呢？

KMDF 还可以：

```c
WdfIoQueueDispatchParallel
```

这时候就不是：

```text
A → EvtIoRead
      ↓
      完成
      ↓
B → EvtIoRead
```

而可能是：

```text
             WDFQUEUE
          /      |      \
         A       B       C
         ↓       ↓       ↓
      EvtIo    EvtIo    EvtIo
       Read     Read     Read
         ↓       ↓       ↓
       CPU1    CPU2     CPU3
```

也就是说多个 Request 可以同时交给你的 callback。

所以 `WDFQUEUE` 不应该简单理解为：

```cpp
std::queue
```

更准确的类比是：

```text
std::queue
      +
任务调度器
      +
并发控制
      +
Request 生命周期管理
```

------

还有一个非常重要的概念：**不是所有 Request 都一定会在 WDFQUEUE 里“排队等待”。**

例如：

```text
User
 │
 │ DeviceIoControl()
 ▼
KMDF
 │
 ▼
WDFQUEUE
 │
 ├── 当前可以处理 ──→ EvtIoDeviceControl()
 │
 └── 当前不能处理 ──→ 等待在 Queue 中
```

所以 Queue 更像一个**调度入口**。

------

### 最后区分 IRP 和 WDFREQUEST

这是学习 KMDF 时非常重要的一层：

```text
User
 │
 │ ReadFile()
 ▼
I/O Manager
 │
 ▼
IRP
 │
 ▼
KMDF Framework
 │
 ▼
WDFREQUEST
 │
 ▼
WDFQUEUE
 │
 ▼
EvtIoRead()
```

所以不要把：

```text
WDFQUEUE = IRP queue
```

理解得太绝对。

更准确的是：

```text
IRP
 ↓
KMDF Framework
 ↓
WDFREQUEST
 ↓
WDFQUEUE
 ↓
EvtIoXXX
```

**KMDF 在一定程度上把你从直接操作 IRP 的模型中抽离出来了。** 这也是 KMDF 相比 WDM 最核心的设计变化之一。