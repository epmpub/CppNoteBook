ftrace 是 Linux 内核内置的跟踪框架(Function Tracer 的缩写,但现在功能远不止函数跟踪),用于观察内核内部的运行情况,常用来做性能分析、调试和理解内核行为。

## 核心特点

- **内置于内核**:无需额外安装,只需内核编译时开启 `CONFIG_FTRACE` 等选项
- **开销低**:基于编译时插入的桩点(`mcount` / `fentry`)和动态补丁机制,不开启时几乎零开销
- **通过 tracefs 操作**:接口是文件系统,通常挂载在 `/sys/kernel/tracing`(旧路径 `/sys/kernel/debug/tracing`),用 `echo` 和 `cat` 就能控制

## 主要 tracer

| tracer                   | 作用                             |
| ------------------------ | -------------------------------- |
| `function`               | 记录内核函数调用                 |
| `function_graph`         | 显示函数调用图,含进入/退出和耗时 |
| `irqsoff` / `preemptoff` | 测量关中断/关抢占的最长时间      |
| `wakeup` / `wakeup_rt`   | 测量任务唤醒延迟                 |
| `nop`                    | 不跟踪函数,仅使用事件等功能      |

此外还支持 **tracepoint 事件**(如 `sched:sched_switch`)、**kprobe/uprobe 动态事件**,以及 **trace-cmd**、**perf-tools** 等前端工具。

## 简单使用示例

```bash
cd /sys/kernel/tracing

# 查看可用 tracer
cat available_tracers

# 使用 function_graph 跟踪
echo function_graph > current_tracer

# 只跟踪特定函数(过滤)
echo vfs_read > set_graph_function

# 开始 / 停止
echo 1 > tracing_on
sleep 1
echo 0 > tracing_on

# 查看结果
cat trace

# 恢复
echo nop > current_tracer
```

启用某个事件:

```bash
echo 1 > events/sched/sched_switch/enable
cat trace_pipe   # 实时读取
```

## 常用文件

- `trace`:跟踪结果(读取时静态快照)
- `trace_pipe`:流式读取,读完即消费
- `set_ftrace_filter`:限制跟踪的函数
- `available_filter_functions`:可跟踪的函数列表
- `buffer_size_kb`:缓冲区大小

## 典型用途

- 查看某个系统调用在内核里走了哪些路径、花了多久
- 定位调度延迟、中断延迟问题
- 学习内核代码流程
- 配合 eBPF、perf 做更深入的分析

如果想深入某一部分(比如 function_graph 的输出解读、kprobe 事件用法或 trace-cmd),可以告诉我。