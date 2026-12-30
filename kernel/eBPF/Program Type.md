在 Linux eBPF 中，**Program Types（程序类型）用于定义一个 eBPF 程序的运行场景、挂载位置以及允许使用的内核功能。**

这是 eBPF 编程模型中非常重要的概念。

简单来说，Program Type 决定了：

1. eBPF 程序在什么场景下运行。
2. 什么事件或操作能够触发它。
3. 程序能够访问哪些内核上下文数据。
4. 哪些 BPF Helper Functions 可以被调用。
5. 程序可以挂载到哪些内核 Hook。

例如：

- 想监控系统调用：使用 Tracepoint 类型。
- 想监控内核函数：使用 Kprobe 类型。
- 想处理网络数据包：使用 XDP 类型。
- 想实现安全访问控制：使用 LSM 类型。

官方文档：[Linux Kernel — BPF Program Types](https://docs.kernel.org/bpf/programs.html?utm_source=chatgpt.com)。

## **1. 什么是 Program Type？**

先看一个简单的 eBPF 程序：

```
SEC("tracepoint/syscalls/sys_enter_execve")
int trace_execve(void *ctx)
{
    __u32 pid = bpf_get_current_pid_tgid() >> 32;

    bpf_printk("PID: %d", pid);

    return 0;
}
```

这里：

```
SEC("tracepoint/syscalls/sys_enter_execve")
```

表示程序希望挂载到 `sys_enter_execve` Tracepoint。

它对应的 Program Type 是：

```
BPF_PROG_TYPE_TRACEPOINT
```

也就是说，Program Type 和 ELF Section 是两个相关但不同的概念：

| 概念         | 作用                                           |
| ------------ | ---------------------------------------------- |
| Program Type | 定义程序的类型及其执行环境                     |
| ELF Section  | libbpf 根据 Section 名称识别程序类型和挂载目标 |

最终，内核在加载程序时，会根据指定的 Program Type 执行相应的验证和处理。

## **2. 常见的 BPF Program Types**

Linux 定义了很多 Program Types。可以按照使用场景进行分类。

## **2. 常见的 BPF Program Types**

以下按照实际应用场景分类，而不是按照内核枚举定义的顺序排列。

### **2.1 Tracing：内核行为跟踪**

系统监控核心类型

这类程序主要用于观察 Linux 内核及用户空间程序的运行行为。

| Program Type                   | 作用                         | 典型 Section                          |
| ------------------------------ | ---------------------------- | ------------------------------------- |
| `BPF_PROG_TYPE_TRACEPOINT`     | 监控内核 Tracepoint 事件     | `tracepoint/...`                      |
| `BPF_PROG_TYPE_KPROBE`         | 跟踪内核函数调用             | `kprobe/...`                          |
| `BPF_PROG_TYPE_RAW_TRACEPOINT` | 直接跟踪 Raw Tracepoint      | `raw_tp/...`                          |
| `BPF_PROG_TYPE_TRACING`        | 支持 fentry、fexit、迭代器等 | `fentry/...`、`fexit/...`、`iter/...` |
| `BPF_PROG_TYPE_PERF_EVENT`     | 处理 Perf Event              | `perf_event`                          |

其中几个值得区分：

- Tracepoint：内核预先定义的静态跟踪点。
- Kprobe：可以动态跟踪内核函数。
- fentry/fexit：通过 BPF Trampoline 跟踪函数入口和出口，通常比传统 Kprobe 更高效。
- Raw Tracepoint：提供更接近底层的 Tracepoint 参数访问方式。

例如：

```
SEC("kprobe/do_sys_openat2")
int BPF_KPROBE(trace_open)
{
    bpf_printk("do_sys_openat2 called");
    return 0;
}
```

### **2.2 Networking：网络处理**

高性能网络处理

这类程序允许 eBPF 参与 Linux 网络数据包处理流程。

| Program Type                  | 作用                   | 典型 Section       |
| ----------------------------- | ---------------------- | ------------------ |
| `BPF_PROG_TYPE_XDP`           | 网卡驱动早期处理数据包 | `xdp`              |
| `BPF_PROG_TYPE_SCHED_CLS`     | TC 流量分类            | `tc`、`classifier` |
| `BPF_PROG_TYPE_SCHED_ACT`     | TC 流量动作处理        | `action`           |
| `BPF_PROG_TYPE_SOCKET_FILTER` | Socket 数据包过滤      | `socket`           |
| `BPF_PROG_TYPE_SK_SKB`        | Socket Buffer 处理     | `sk_skb`           |
| `BPF_PROG_TYPE_SOCK_OPS`      | TCP Socket 操作管理    | `sockops`          |
| `BPF_PROG_TYPE_SK_MSG`        | Socket 消息处理        | `sk_msg`           |
| `BPF_PROG_TYPE_SK_LOOKUP`     | Socket 查找与选择      | `sk_lookup`        |

例如，XDP 可以在网络数据包进入常规协议栈之前进行处理：

```
SEC("xdp")
int xdp_firewall(struct xdp_md *ctx)
{
    return XDP_PASS;
}
```

`XDP_PASS` 表示允许数据包继续进入 Linux 网络协议栈。

其他常见返回值包括：

- `XDP_DROP`：丢弃数据包。
- `XDP_TX`：从接收网卡发送出去。
- `XDP_REDIRECT`：重定向数据包。

### **2.3 Security：安全控制**

这类程序主要用于 Linux 内核安全策略执行。

| Program Type                     | 作用                       | 典型 Section         |
| -------------------------------- | -------------------------- | -------------------- |
| `BPF_PROG_TYPE_LSM`              | Linux Security Module Hook | `lsm/...`            |
| `BPF_PROG_TYPE_CGROUP_DEVICE`    | 控制 Cgroup 设备访问       | `cgroup/dev`         |
| `BPF_PROG_TYPE_CGROUP_SKB`       | 控制 Cgroup 网络数据包     | `cgroup_skb/...`     |
| `BPF_PROG_TYPE_CGROUP_SOCK_ADDR` | 控制 Socket 地址操作       | `cgroup/connect4` 等 |
| `BPF_PROG_TYPE_CGROUP_SOCK`      | 控制 Socket 创建等操作     | `cgroup/sock`        |

例如，LSM BPF 可以参与文件访问控制：

```
SEC("lsm/file_open")
int BPF_PROG(check_file_open,
             struct file *file)
{
    bpf_printk("File open event");

    return 0;
}
```

这里使用的是 Linux Security Module Hook，而不是普通的事件跟踪。

LSM BPF 可以参与访问控制决策，例如允许或拒绝某些操作。

### **2.4 其他类型**

还有一些专门用途的 Program Type：

| Program Type                   | 作用                                  |
| ------------------------------ | ------------------------------------- |
| `BPF_PROG_TYPE_STRUCT_OPS`     | 实现或替换部分内核结构操作            |
| `BPF_PROG_TYPE_EXT`            | 扩展或替换已有 BPF 程序中的函数       |
| `BPF_PROG_TYPE_FLOW_DISSECTOR` | 网络流量解析                          |
| `BPF_PROG_TYPE_CGROUP_SYSCTL`  | 控制 Cgroup 中的 Sysctl 访问          |
| `BPF_PROG_TYPE_SK_REUSEPORT`   | SO_REUSEPORT Socket 选择              |
| `BPF_PROG_TYPE_SYSCALL`        | 通过 BPF Syscall 加载并执行的特殊程序 |

完整列表可参考：[Program Types and ELF Sections](https://docs.kernel.org/bpf/libbpf/program_types.html?utm_source=chatgpt.com)。

The Linux Kernel documentation+1



## **3. Program Type 如何影响 eBPF 程序？**

这是最值得深入理解的部分。

Program Type 不只是给程序分类，它实际上会影响内核 Verifier 的验证规则。

主要体现在三个方面。

**① 决定程序上下文（Context）**

不同类型的程序会接收到不同的上下文结构体。

例如：

| Program Type  | Context                            |
| ------------- | ---------------------------------- |
| XDP           | `struct xdp_md`                    |
| Tracepoint    | 对应 Tracepoint 的上下文           |
| Kprobe        | `struct pt_regs`（通常通过宏封装） |
| Socket Filter | `struct __sk_buff`                 |
| LSM           | 对应 LSM Hook 的参数               |

例如 XDP：

```
SEC("xdp")
int xdp_program(struct xdp_md *ctx)
{
    __u32 ingress_ifindex = ctx->ingress_ifindex;

    return XDP_PASS;
}
```

这里的 `ctx` 是 `struct xdp_md`，不是任意指针。

**② 决定允许调用哪些 Helper**

例如：

```
bpf_get_current_pid_tgid();
bpf_map_lookup_elem();
bpf_ktime_get_ns();
```

这些 Helper 并不是所有 Program Type 都能使用。

内核会根据程序类型检查 Helper 的可用性。

**③ 决定 Verifier 使用哪些验证规则**

例如 XDP 程序需要遵守网络数据包访问规则，而 Tracing 程序需要遵守对应内核上下文的访问规则。

Verifier 会检查：

- 内存访问是否合法。
- 指针类型是否正确。
- 是否存在越界访问。
- Helper 参数是否合法。
- 是否满足该程序类型的执行约束。

## **4. Program Type 与 ELF Section 的关系**

建议特别理解这一点，因为实际编写 eBPF 程序时经常会看到 `SEC()`。

例如：

```
SEC("tracepoint/syscalls/sys_enter_execve")
int trace_execve(void *ctx)
{
    return 0;
}
```

libbpf 会根据 Section 名称识别程序类型和挂载目标。

对应关系：

**ELF Section**

```
tracepoint/syscalls/sys_enter_execve
```

libbpf 解析 Section

**Program Type**

```
BPF_PROG_TYPE_TRACEPOINT
```

确定挂载目标

**Attach Target**

```
sys_enter_execve
```

底层使用 BPF Syscall 加载程序时，实际上需要指定：

```
union bpf_attr attr = {};

attr.prog_type = BPF_PROG_TYPE_TRACEPOINT;
```

这里的 `prog_type` 就是告诉内核，这个程序属于哪一种类型。

注意，ELF Section 是 libbpf 的约定，不是内核强制要求的唯一加载方式。使用原生 `bpf()` 系统调用时，可以直接指定 Program Type。

另外，Program Type 和 Attach Type 也不是同一个概念。例如 `BPF_PROG_TYPE_TRACING` 可以通过不同的 Attach Type 实现 `fentry`、`fexit` 和 `iter` 等功能。

## **5. 如何查看 Linux 内核定义的 Program Types？**

在你学习的 Linux 6.17 内核源码中，可以查看：

```
include/uapi/linux/bpf.h
```

搜索：

```
grep -n "enum bpf_prog_type" include/uapi/linux/bpf.h
```

可以看到类似这样的定义：

```
enum bpf_prog_type {
    BPF_PROG_TYPE_UNSPEC,
    BPF_PROG_TYPE_SOCKET_FILTER,
    BPF_PROG_TYPE_KPROBE,
    BPF_PROG_TYPE_SCHED_CLS,
    BPF_PROG_TYPE_SCHED_ACT,
    BPF_PROG_TYPE_TRACEPOINT,
    BPF_PROG_TYPE_XDP,
    BPF_PROG_TYPE_PERF_EVENT,
    BPF_PROG_TYPE_CGROUP_SKB,
    BPF_PROG_TYPE_CGROUP_SOCK,
    BPF_PROG_TYPE_LSM,
    BPF_PROG_TYPE_STRUCT_OPS,
    BPF_PROG_TYPE_SYSCALL,
    ...
};
```

具体枚举内容以你的 Linux 6.17 源码为准。

## **6. 总结：几个重要概念之间的关系**

学习 eBPF 时，我建议建立下面这张知识关系图：

| 概念                 | 解决的问题                         |
| -------------------- | ---------------------------------- |
| BPF Program Type     | 程序属于什么类型、运行环境是什么   |
| BPF Helper Functions | 程序可以调用哪些内核辅助功能       |
| BPF kfunc            | 程序可以调用哪些经过注册的内核函数 |
| BPF Map              | 如何存储和共享数据                 |
| BPF Iterator         | 如何遍历内核数据结构               |
| BPF Attach           | 如何将程序连接到内核 Hook          |
| BPF Verifier         | 如何验证程序安全性                 |

对于你正在学习的 Linux 系统监控和安全审计方向，建议优先深入以下四种 Program Type：

1. `BPF_PROG_TYPE_TRACEPOINT`：监控进程创建、退出、系统调用等事件。
2. `BPF_PROG_TYPE_KPROBE`：跟踪内核函数执行。
3. `BPF_PROG_TYPE_TRACING`：学习 fentry、fexit 和 BPF Iterator。
4. `BPF_PROG_TYPE_LSM`：实现内核安全访问控制。

这四种类型能够覆盖相当多的 Linux 内核监控、运行时行为分析和安全审计场景。