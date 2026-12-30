CPU Microarchitecture（微架构）是影响 CPU 实际执行性能的核心因素之一。即使两款 CPU 具有相同的主频、核心数量和指令集架构（ISA），由于内部微架构设计不同，它们的实际性能也可能存在明显差异。

从 C++ 高性能编程（High Performance Computing）的角度来看，CPU 微架构主要通过以下几个方面影响程序性能。

# **一、CPU 微架构的主要性能因素**

[[📚세미피디아\] 집적회로설계란? Integrated circuit design — SEMI X DATA](https://images.openai.com/static-rsc-4/IkpQuHFhNYIlDrrkOsnb2qN0-QXZzgPKk2m5R4-lNkZ1Ssbiov1PgpfYArF2no53pGC9r42PClzJmFYMjxBQtL9wpRGHqQ4g0go8L1eliRQeyC2ftaQr58tduV8SyCimIrVFqn14naSmuQ1Z9DUUJKVfbbAgJ2FCZ2m9smqeTo8?purpose=inline)

[semi52.tistory.com](https://semi52.tistory.com/66?utm_source=chatgpt.com)

可以把 CPU 微架构对性能的影响归纳为以下 10 个方面：

| 微架构组件             | 主要作用     | 对性能的影响                 |
| ---------------------- | ------------ | ---------------------------- |
| Pipeline               | 指令流水线   | 提高指令执行吞吐量           |
| Superscalar            | 超标量执行   | 每个时钟周期执行多条指令     |
| Out-of-Order Execution | 乱序执行     | 隐藏指令执行延迟             |
| Branch Prediction      | 分支预测     | 减少分支跳转造成的流水线停顿 |
| Cache Hierarchy        | 多级缓存     | 降低内存访问延迟             |
| Prefetcher             | 硬件预取     | 提前加载数据                 |
| SIMD / Vector Units    | 向量执行单元 | 提高数据并行计算能力         |
| Execution Ports        | 执行端口     | 决定指令并行执行能力         |
| TLB                    | 地址转换缓存 | 降低虚拟地址转换开销         |
| Memory Controller      | 内存控制器   | 影响内存带宽和访问延迟       |

下面分别介绍。

# **二、Pipeline（流水线）**

[x86 Assembly Series Part 2: x86 CPU Architecture Overview - Wasil Zafar](https://images.openai.com/static-rsc-4/oOTc79ylkjRIdh9fDeeHCxZAYYKuOEslzIosoiV8b8XkroNSN-JCiM306Ihq1bQiay5u5lYt47cOvIqtoZ0-MpWijqjI7UPSydShpYkciD3B1Qk3gBx32kHEpsDDPrk8WMOtVm8JrdNyCESsDe-nCvv10F-yE5RYAAhnBLVuNTw?purpose=inline)

[wasilzafar.com](https://www.wasilzafar.com/pages/series/assembly-mastery/asm-part02-cpu-architecture.html?utm_source=chatgpt.com)

Pipeline 是 CPU 提高指令执行效率的基础设计。

例如，一条指令可以分为以下阶段：

1. Fetch：获取指令。
2. Decode：解码指令。
3. Execute：执行指令。
4. Memory：访问内存。
5. Writeback：写回结果。

假设每个阶段需要一个 CPU Cycle。

没有流水线时：

```
Instruction 1: F D E M W
Instruction 2:           F D E M W
Instruction 3:                     F D E M W
```

有流水线时：

```
Cycle 1: I1-F
Cycle 2: I1-D  I2-F
Cycle 3: I1-E  I2-D  I3-F
Cycle 4: I1-M  I2-E  I3-D
Cycle 5: I1-W  I2-M  I3-E
```

流水线的主要收益是提高 Instruction Throughput（指令吞吐量）。

注意：流水线并不意味着单条指令的延迟一定降低。

# **三、Superscalar（超标量架构）**

[PPT - x 8 6 Architecture & Its Assembly language programming PowerPoint Presentation - ID:5672591](https://images.openai.com/static-rsc-4/z0Ii6O8wKxwbG4q4Y7JuvPv_aB_5cfqGQa5HrJcXv4rHeCsvYDK5m3ZffnKrj7jLZ42J3pVuVoDGp1lGnqHYR2rkJMu6ZEOly2cb4ceu--Rzytazux2kbuLxl7csoej_jiy3L7M5__be-G4IEBvByYxOYS-fYszSDvbbfYROMH0?purpose=inline)

[slideserve.com](https://www.slideserve.com/elisa/x-8-6-architecture-its-assembly-language-programming?utm_source=chatgpt.com)

传统流水线可以每个 Cycle 发射一条指令。

Superscalar 则允许 CPU 在一个 Cycle 内发射多条指令。

例如：

```
int a = x + y;
int b = p * q;
int c = m - n;
int d = k / j;
```

这些计算之间没有数据依赖关系。

CPU 如果具有足够的执行资源，就可能同时执行多条指令。

假设：

- CPU A：每 Cycle 最多发射 2 条指令。
- CPU B：每 Cycle 最多发射 6 条指令。

在指令级并行（Instruction-Level Parallelism，ILP）充分的情况下，CPU B 有更高的理论吞吐能力。

这里有一个重要概念：

**IPC（Instructions Per Cycle）**

表示 CPU 平均每个时钟周期执行多少条指令。

\[ IPC = \frac{Instructions}{CPU\ Cycles} \]

IPC 越高，通常意味着 CPU 的指令执行效率越高，但不同指令的工作量不同，因此 IPC 不能单独代表实际性能。

# **四、Out-of-Order Execution（乱序执行）**

[The 101 of Instruction-level Parallelism | by Advait Kumar | Medium](https://images.openai.com/static-rsc-4/yJdIBZ0kkCFSzRMLehjxorlTVJ4t7_HWFeTxB3msC5Ga83WA2VYmH7Dn6y9eQ5WIcj0rjKC4PtaFGjISTG_mkMkrNwZt_3Mu9tiSJjI4PD1cllsNNUyAOBW6cTw9BwgYqQAA3jX32q2gdVBWm1mJW2kLg-iMMl59ikGlu8KvV0I?purpose=inline)

[advaitkumar430367.medium.com](https://advaitkumar430367.medium.com/the-101-of-instruction-level-parallelism-a1685bd699ff?utm_source=chatgpt.com)

这是现代高性能 CPU 非常重要的设计。

考虑下面的代码：

```
int a = load_data();  // 需要等待内存
int b = x + y;
int c = p * q;
int d = m - n;
```

假设 `load_data()` 需要访问 DRAM，延迟可能达到数百个 CPU Cycle。

如果 CPU 严格按照程序顺序执行，那么后面的计算可能被阻塞。

乱序执行允许 CPU：

1. 发现第一条指令正在等待内存。
2. 检查后续指令是否存在数据依赖。
3. 如果没有依赖关系，就先执行后面的计算。
4. 等待第一条指令的数据返回。
5. 最终按照程序规定的顺序提交执行结果。

相关硬件组件包括：

- Reorder Buffer（ROB）
- Reservation Stations
- Register Renaming
- Scheduler

**对 C++ 性能的影响：**

如果代码具有大量相互独立的计算，CPU 就有机会利用乱序执行隐藏指令延迟。

反过来，如果代码存在大量串行依赖，例如：

```
for (int i = 0; i < 1000000; ++i) {
    x = x * 3 + 1;
}
```

每次循环都依赖上一次的 `x`，CPU 很难充分利用指令级并行。

# **五、Branch Prediction（分支预测）**

[Branch prediction : an insight into CPU performance | by Antoine Rqe | Rustaceans | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/inOtiJ_JrmBA425kpCqm6T3Inw3QAsvrNugyZ1K0KCK3am7F2W0sx0SzgtdIfj7-pWJyxaQEbk6DzpK118GT_Gl8b-F1KOOLsw2NXO1vNkgGN3FBFaJc6KaP8Ecx0rP8GGBniaLsqotMpQVMrHnTh_NWa0f1Y2CGKEXhEuRGQYI?purpose=inline)

[medium.com](https://medium.com/rustaceans/branch-prediction-an-insight-into-cpu-performance-3e7c4a6b6b23?utm_source=chatgpt.com)

分支预测用于提前预测条件跳转的执行方向。

例如：

```
for (int i = 0; i < 1000000; ++i) {
    if (data[i] > 100) {
        sum += data[i];
    }
}
```

CPU 不希望每次都等待 `if` 判断结果出来后才继续取指令，因此会尝试预测分支结果。

如果预测正确：

- CPU 可以继续执行预测路径。
- 减少流水线停顿。

如果预测错误：

- 丢弃错误路径上的推测执行结果。
- 重新从正确路径执行。
- 产生 Branch Misprediction Penalty。

这也是为什么下面两种数据分布可能产生不同性能：

```
// 数据基本有序
{1, 2, 3, 4, 5, 101, 102, 103}

// 数据随机
{101, 2, 103, 4, 5, 1, 102, 3}
```

对于某些分支密集型算法，数据分布会显著影响性能。

你之前研究过的 `perf` 中：

```
perf stat -e branches,branch-misses ./program
```

就可以观察分支预测相关的性能表现。

# **六、Cache Hierarchy（多级缓存）**

[willrosenbaum.com](https://willrosenbaum.com/teaching/2023s-cosc-273/slides/lec07/?utm_source=chatgpt.com)

Cache 是影响 CPU 性能最重要的因素之一。

现代 CPU 通常具有三级缓存：

| 缓存 | 特点                             | 典型延迟（仅作参考） |
| ---- | -------------------------------- | -------------------- |
| L1   | 容量小，速度最快                 | 约 1 ns              |
| L2   | 容量中等                         | 数 ns                |
| L3   | 容量较大，多个核心共享或部分共享 | 数 ns 至十余 ns      |
| DRAM | 容量大，速度相对较慢             | 数十至百余 ns        |

实际延迟取决于 CPU 型号、频率、访问模式和内存配置。

举个例子：

```
std::vector<int> data(1000000);

long long sum = 0;

for (auto x : data) {
    sum += x;
}
```

CPU 访问数据时，如果数据已经位于 Cache 中，就不需要每次都访问 DRAM。

这里涉及几个重要概念：

- Cache Hit：缓存命中。
- Cache Miss：缓存未命中。
- Cache Line：缓存行。
- Cache Locality：缓存局部性。
- False Sharing：伪共享。

特别值得研究的是：

**Spatial Locality（空间局部性）**

连续访问内存通常比随机访问内存更容易利用 Cache Line。

这也是为什么 C++ 中 `std::vector` 在遍历场景下通常比 `std::list` 更有优势。

# **七、SIMD / Vector Execution Units**

[Cassyni | Research talks](https://images.openai.com/static-rsc-4/5MOlKdrIsz3Lb0J2fRDGcuHSdqTNVnKjGcb9bYScPUjEe9Ac6B_oDkc4AeV1QxzCraQ8W1ubtdxfX4mrYHQL_JY3VA7axPT5Z8Dbm2AZGOf8TEidOzf6vsf2a5LyOSiXm-bqQZiKIFIeqFcxkV8Y6pBi7lazkExC1laZsYfjCAY?purpose=inline)

[cassyni.com](https://cassyni.com/slides/UeoLmLYou2uV9rHGQqhFsE?utm_source=chatgpt.com)

SIMD（Single Instruction Multiple Data）允许一条指令同时处理多个数据。

例如：

普通标量计算：

```
for (int i = 0; i < 8; ++i) {
    c[i] = a[i] + b[i];
}
```

使用 AVX2：

```
__m256 va = _mm256_loadu_ps(a);
__m256 vb = _mm256_loadu_ps(b);

__m256 vc = _mm256_add_ps(va, vb);

_mm256_storeu_ps(c, vc);
```

一条 256-bit AVX2 浮点加法指令可以同时处理：

- 8 个 float。
- 或 4 个 double（使用对应的 double 指令）。

CPU 微架构会影响：

- SIMD 指令吞吐量。
- SIMD 指令延迟。
- 向量执行单元数量。
- 向量执行单元的端口分配。
- AVX 指令对 CPU 频率的影响。

因此，即使两款 CPU 都支持 AVX2，其实际 SIMD 性能也可能不同。

# **八、Execution Ports（执行端口）**

[x86 - Can execution units belong to same port work simultaneously? - Stack Overflow](https://images.openai.com/static-rsc-4/CkXC0ix7vCG1S125ZHbchiaCSq2hVpvLZYdvKVo2qz86pQjj7AHX7KJgq1_qcl1cklknbUcsRpHpfh5fJpq6gL8lSpthNtQjNSAZ-PnWfcAl7musmL12utuMHF3WkXpYGPfhwydkzCNjzMkUV42DsOfkwb_A3eQUw_n12Ifw4_Q?purpose=inline)

[stackoverflow.com](https://stackoverflow.com/questions/76953816/can-execution-units-belong-to-same-port-work-simultaneously?utm_source=chatgpt.com)

这是一个非常值得深入研究的微架构概念。

现代 CPU 内部具有多个 Execution Ports（执行端口）。

不同端口连接不同的执行单元，例如：

- Integer ALU
- Floating Point Units
- Load Units
- Store Units
- Branch Units
- Vector Units

例如，假设某款 CPU 有多个执行端口：

```
Port 0 -> ALU / FMA
Port 1 -> ALU / FMA
Port 2 -> Load
Port 3 -> Load
Port 4 -> Store
Port 5 -> ALU / Vector
```

上面只是示意，并非某款 CPU 的准确端口配置。

假设程序大量执行整数加法：

```
for (int i = 0; i < N; ++i) {
    a[i] = b[i] + c[i];
}
```

即使 CPU 有多个执行端口，如果相关指令只能在少数端口执行，也会产生 Port Contention（端口竞争）。

因此，CPU 的理论执行能力不仅取决于核心数量，也取决于内部执行资源的分配。

# **九、TLB 和 Memory Controller**

还有两个经常被忽略的微架构因素。

**1. TLB（Translation Lookaside Buffer）**

TLB 缓存虚拟地址到物理地址的转换结果。

C++ 程序使用虚拟内存，CPU 每次访问内存都需要完成地址转换。

如果 TLB 命中，可以快速获得地址转换结果。

如果发生 TLB Miss，就可能需要进行多级 Page Table Walk。

对于大型内存数据结构、随机内存访问和数据库应用，TLB 性能可能非常重要。

**2. Memory Controller**

内存控制器负责协调 CPU 与 DRAM 之间的数据传输。

它影响：

- 内存带宽（Memory Bandwidth）。
- 内存访问延迟（Memory Latency）。
- 内存通道数量。
- 内存访问并行度。
- 内存调度效率。

对于 HPC、矩阵计算、大型数据处理程序，Memory Bandwidth 可能成为主要性能瓶颈。

# **十、如何使用工具研究 CPU 微架构？**

结合你之前使用的 `perf`、Google Benchmark 和 Intel Intrinsics，可以建立下面这套研究体系。

| 工具             | 主要用途                            |
| ---------------- | ----------------------------------- |
| Google Benchmark | 测量程序执行性能                    |
| Linux perf       | 观察硬件 PMU 事件                   |
| Intel VTune      | 分析 CPU Pipeline、微架构瓶颈       |
| uops.info        | 查询 x86 指令延迟、吞吐量、端口占用 |
| Agner Fog Tables | 查询指令延迟和微架构信息            |
| llvm-mca         | 静态分析指令吞吐量和执行资源压力    |

其中，我建议重点研究三个工具：

**1. perf**

```
perf stat \
    -e cycles,instructions \
    -e branches,branch-misses \
    -e cache-references,cache-misses \
    ./program
```

可以观察：

- IPC
- Branch Misprediction
- Cache Miss

**2. llvm-mca**

它可以根据汇编指令和目标 CPU 微架构，估算：

- Instruction Latency
- Instruction Throughput
- Resource Pressure
- Dispatch Stalls

例如：

```
clang++ -O3 -S -masm=intel main.cpp -o main.s

llvm-mca -mcpu=skylake main.s
```

注意：llvm-mca 是静态模型分析工具，不是真实硬件测量工具。

**3. uops.info**

[uops.info](https://uops.info/?utm_source=chatgpt.com) 可以查询不同 Intel、AMD CPU 微架构下的 x86 指令：

- Latency
- Throughput
- µOps
- Port Usage

对于研究 `_mm256_add_ps`、`_mm256_mul_ps`、`_mm256_fmadd_ps` 等 SIMD 指令非常有价值。

# **十一、建议建立的 CPU 微架构知识体系**

如果目标是掌握 C++ 高性能编程，我建议按照以下顺序深入研究：

## **CPU Microarchitecture Learning Path**

1. **Instruction Pipeline**

   流水线、Pipeline Hazards、Superscalar、IPC。

2. **Out-of-Order Execution**

   ROB、Register Renaming、Scheduler、ILP。

3. **Branch Prediction**

   Branch Predictor、Speculative Execution、Misprediction。

4. **Cache & Memory Hierarchy**

   L1/L2/L3、Cache Line、Prefetch、TLB、NUMA。

5. **Execution Units**

   ALU、FPU、SIMD、FMA、Execution Ports。

6. **Performance Analysis**

   PMU、IPC、perf、VTune、llvm-mca。

**我认为最值得优先掌握的是三个核心问题：**

1. 为什么 CPU 主频相同，IPC 却可能相差很大？
2. 为什么两款 CPU 都支持 AVX2，SIMD 计算性能却可能相差一倍甚至更多？
3. 为什么一段 C++ 代码理论上只需要几条指令，实际运行却可能消耗大量 CPU Cycles？

这三个问题分别对应指令级并行、执行资源和内存层次结构，是理解现代 CPU 微架构与 C++ 性能优化之间关系的关键。