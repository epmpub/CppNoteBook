这次 `simd_app` 已经正常执行，并且 `perf stat` 成功采集到了 CPU 性能计数器数据。

从结果看，最值得关注的是：**IPC 约为 0.554，分支预测失败率约为 4.49%，Cache Miss 比例约为 29.38%。**不过，这次程序只运行了约 1 毫秒，采样时间较短，而且部分 PMU 事件存在 multiplexing（复用计数），因此这些指标暂时不能作为稳定的性能结论。

## **1. 逐项分析**

原始数据：

| 事件             | 数值      | 含义               |
| ---------------- | --------- | ------------------ |
| cycles           | 1,744,598 | CPU 周期数         |
| instructions     | 965,699   | 执行的指令数       |
| branches         | 178,407   | 分支指令数         |
| branch-misses    | 8,010     | 分支预测失败次数   |
| cache-references | 82,800    | Cache 访问参考事件 |
| cache-misses     | 24,323    | Cache 未命中次数   |

### **① IPC：每个周期完成多少条指令**

\[ IPC = \frac{Instructions}{Cycles} \]

\[ IPC = \frac{965699}{1744598} \approx 0.554 \]

IPC

# **0.554**

平均每个 CPU 周期完成约 0.554 条指令

IPC 小于 1，表示平均每条指令消耗的 CPU 周期超过 1。

但这不代表 CPU 性能差。SIMD 指令可能一条指令处理多个数据元素，因此不能只通过 IPC 判断 SIMD 性能。

### **② Branch Miss Rate：分支预测失败率**

\[ BranchMissRate = \frac{BranchMisses}{Branches}\times100\% \]

\[ =\frac{8010}{178407}\times100\% \approx 4.49\% \]

Branch Miss Rate

# **4.49%**

意味着每 100 次分支指令中，约有 4.49 次预测失败。

分支预测失败会导致 CPU 流水线恢复执行，可能浪费部分 CPU 周期。

### **③ Cache Miss Rate：Cache 未命中率**

\[ CacheMissRate = \frac{CacheMisses}{CacheReferences}\times100\% \]

\[ =\frac{24323}{82800}\times100\% \approx29.38\% \]

Cache Miss Rate

# **29.38%**

这个数值值得进一步调查，但要注意：`cache-references` 和 `cache-misses` 是通用硬件事件，不等同于某一级缓存的精确访问和未命中统计，也不一定能直接反映 L1、L2、L3 的具体情况。

## **2. 重点问题：PMU 事件复用**

你会发现部分事件后面有百分比：

```
cycles          1,744,598   (65.53%)
cache-misses       24,323   (34.47%)
```

这不是性能指标，而是 **PMU 计数器的运行时间占比（Running Percentage）**。

原因是 CPU 硬件 PMU 的性能计数器数量有限，而你同时请求了 6 个事件。当可用计数器不足时，Linux `perf` 会采用 Multiplexing（事件复用）机制，让不同事件轮流使用硬件计数器。

例如：

- `cycles` 实际运行了约 65.53% 的计数时间。
- `cache-misses` 实际运行了约 34.47% 的计数时间。

`perf` 会根据事件实际运行时间进行计数缩放，但复用后的结果可能存在统计误差。

因此，当前结果可以用于初步观察，但不建议直接拿来做精确性能比较。

## **3. 运行时间太短**

你的程序：

```
0.001041874 seconds time elapsed
```

也就是大约 1 毫秒。

这么短的执行时间会带来几个问题：

1. 程序启动、动态库加载等开销占比较高。
2. CPU 频率变化可能影响测量结果。
3. PMU 事件复用带来的误差可能比较明显。
4. 单次测量的波动可能比较大。

建议让程序重复执行核心计算至少几百次，最好让整个测试持续数秒。

## **4. 建议重新采集数据**

不要一次采集所有事件，可以分组测试。

**第一组：CPU 执行效率**

```
sudo perf stat -r 10 \
    -e cycles,instructions \
    -- ./simd_app
```

**第二组：分支预测**

```
sudo perf stat -r 10 \
    -e branches,branch-misses \
    -- ./simd_app
```

**第三组：Cache**

```
sudo perf stat -r 10 \
    -e cache-references,cache-misses \
    -- ./simd_app
```

其中 `-r 10` 表示重复执行 10 次，并统计平均结果。

## **5. 针对 SIMD 程序，建议进一步分析**

你正在研究 SIMD 优化，我建议后续重点关注以下指标：

| 指标                | 研究目的           |
| ------------------- | ------------------ |
| IPC                 | CPU 指令吞吐效率   |
| Cycles              | 核心计算消耗的周期 |
| Instructions        | 执行指令数量       |
| Branch Misses       | 分支预测效率       |
| Cache Misses        | 内存访问效率       |
| Vector Instructions | SIMD 指令执行情况  |

对于 Intel CPU，还可以使用 `perf list` 查找向量指令相关事件：

```
perf list | grep -Ei 'fp_arith|simd|avx|vector'
```

具体事件名称取决于 CPU 型号和内核支持情况。

**最重要的一点：** 比较 SIMD 优化前后的性能时，应该优先比较相同工作量下的执行时间和 CPU Cycles，再结合 Instructions、IPC、Cache Miss 等指标解释性能变化。不要单独追求更高的 IPC。