`llvm-mca` 中的 **MCA 是 Machine Code Analyzer 的缩写**，即机器代码分析器。

它是 LLVM 项目提供的一个静态性能分析工具，主要用于分析 x86 等目标架构上的汇编指令执行情况。

它的核心作用是：**根据目标 CPU 的微架构模型，估算一段汇编代码的执行吞吐量、指令延迟和执行资源占用情况。**

例如：

```
llvm-mca -mcpu=skylake main.s
```

其中：

- `llvm-mca`：Machine Code Analyzer。
- `-mcpu=skylake`：指定目标 CPU 微架构为 Intel Skylake。
- `main.s`：输入的汇编文件。

它主要分析以下指标：

| 指标              | 含义                    |
| ----------------- | ----------------------- |
| IPC               | 每个 Cycle 执行的指令数 |
| Block RThroughput | 基本块的理论倒数吞吐量  |
| Instruction Info  | 每条指令的延迟和吞吐量  |
| Resource Pressure | 执行资源占用压力        |
| Dispatch Stalls   | 指令分发阶段的停顿      |

**与 uops.info 的关系：**

- uops.info：提供实际 CPU 测量得到的指令微架构数据。
- llvm-mca：利用 LLVM 的目标微架构模型，对一段汇编代码进行静态性能分析。

两者结合，可以从单条指令一直分析到整个基本块的执行性能。