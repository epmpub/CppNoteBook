`perf c2c record` 是 Linux `perf` 提供的一个专门用于分析 **Cache-to-Cache（C2C）数据竞争和缓存行争用（Cache Line Contention）** 的性能分析命令。

它主要用于分析多线程程序中的两个问题：

1. **False Sharing（伪共享）**：多个 CPU Core 修改不同变量，但这些变量位于同一个 Cache Line，导致缓存一致性协议频繁传递缓存行。
2. **True Sharing（真实共享）**：多个 CPU Core 确实访问或修改同一个变量，导致缓存行在不同 Core 之间传递。

它与普通的 `perf record` 有明显区别：

| 命令              | 主要分析目标                         |
| ----------------- | ------------------------------------ |
| `perf record`     | CPU 周期、指令、Cache Miss、函数热点 |
| `perf c2c record` | 多核之间缓存行共享、传递和 HITM 事件 |

其中 HITM 是 *Hit Modified*，表示某个 CPU Core 请求的数据在另一个 Core 的缓存中处于 Modified 状态，需要通过缓存一致性机制获得数据。

## **2. 为什么 Cache-to-Cache 会影响性能？**

先看一个典型的 False Sharing 场景。

假设 CPU 有两个 Core，每个 Core 都运行一个线程：

```
struct Counters {
    int counter1;
    int counter2;
};

Counters counters{};

void thread1() {
    for (int i = 0; i < 10000000; ++i)
        counters.counter1++;
}

void thread2() {
    for (int i = 0; i < 10000000; ++i)
        counters.counter2++;
}
```

假设 CPU Cache Line 大小为 64 Bytes：

**一个 Cache Line（64 Bytes）**

## **counter1**

Thread 1

## **counter2**

Thread 2

4 Bytes4 Bytes

两个变量虽然不同，但位于同一个 Cache Line。

问题在于 CPU Cache Coherence Protocol（例如 MESI）。

当 Core 0 修改 `counter1` 时，需要获得对应 Cache Line 的独占修改权限。

Core 1 修改 `counter2` 时，也需要获得同一 Cache Line 的独占修改权限。

于是两个 Core 不断发生缓存行所有权转移（Cache Line Ownership Transfer）。

结果是：

- Cache Line 不断在 Core 之间传递。
- 其他 Core 的缓存副本可能被 Invalidated。
- 产生额外的缓存一致性通信。
- 多线程性能下降。

这就是 False Sharing。

## **3. 如何使用 perf c2c？**

假设你有一个 C++ 测试程序 `false_sharing`。

执行：

```
sudo perf c2c record -- ./false_sharing
```

分析结果：

```
sudo perf c2c report
```

如果不需要 TUI 交互界面：

```
sudo perf c2c report --stdio
```

`perf c2c` 会采集内存访问地址、Load/Store 类型、访问延迟以及相关 CPU 信息，然后按照发生争用的 Cache Line 进行统计。

Linux manual page+1



## **4. perf c2c 重点关注哪些指标？**

| 指标          | 意义                                     |
| ------------- | ---------------------------------------- |
| Cacheline     | 发生共享或争用的缓存行地址               |
| RmtHitm       | 远端 CPU 的 Modified Cache Line 命中情况 |
| LclHitm       | 本地 CPU 的 Modified Cache Line 命中情况 |
| LLC Load Hitm | LLC 访问中涉及 HITM 的统计               |
| Total HITMs   | HITM 事件总数                            |
| CPU cnt       | 涉及的 CPU 数量                          |

特别关注 `RmtHitm` 和 `LclHitm`。

- Local HITM：通常表示同一 Socket 内不同 Core 之间的缓存行传递。
- Remote HITM：通常表示跨 Socket 或 NUMA 节点的缓存行传递。

具体定义和可用事件取决于 CPU 微架构。

Debian Manpages+1



## **5. 如何修复 False Sharing？**

C++ 可以使用 `alignas`：

```
struct alignas(64) Counter {
    std::atomic<int> value{0};
};

Counter counter1;
Counter counter2;
```

这样两个 Counter 会分别按 64 Bytes 对齐，避免它们落在同一个 64 Bytes Cache Line 中（假设 Cache Line 确实为 64 Bytes）。

也可以使用：

```
std::hardware_destructive_interference_size
```

它是 C++17 提供的常量，用于表示避免 False Sharing 的推荐最小间隔。

## **6. 与其他性能分析工具的关系**

| 工具             | 解决的问题                            |
| ---------------- | ------------------------------------- |
| Google Benchmark | 测量代码执行性能                      |
| perf record      | 找出 CPU 热点函数                     |
| perf stat        | 统计 CPU、Cache、Branch 等硬件事件    |
| perf c2c         | 分析多核缓存行争用                    |
| Intel VTune      | 分析 CPU 微架构、线程竞争、内存访问等 |

对于 C++ 多线程性能优化，`perf c2c` 非常有价值，尤其是 OpenMP、TBB、MPI 多线程计算程序中的共享数据优化。

**官方文档：** [perf-c2c Linux Manual](https://man7.org/linux/man-pages/man1/perf-c2c.1.html?utm_source=chatgpt.com)。

建议下一步编写一个包含 False Sharing 和 Padding 两种实现的 C++ Benchmark，然后使用 `perf c2c` 对比两种实现的 HITM 数量。这是理解 Cache Coherence 和 False Sharing 最直接的实验。