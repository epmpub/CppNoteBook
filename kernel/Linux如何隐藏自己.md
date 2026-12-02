这篇 Phrack #73 的文章 **《The Art of Staying Hidden》（隐藏的艺术）**，作者是 MatheuZSecurity，核心讨论的是：

**如何通过 Linux 内核 Rootkit 技术，让一个已经获得 Ring 0（内核态）权限的恶意程序，在操作系统的各种监控、诊断和取证接口中隐藏自己的存在。**

它不是普通的 Linux 权限提升教程，也不是简单地隐藏进程或文件，而是研究一个更深入的问题：

> 当攻击者已经控制 Linux 内核时，能否让操作系统提供给管理员和安全软件的各种观测结果都变成不真实的信息？

文章以一个名为 **Singularity** 的 Linux Kernel Rootkit 项目为例，展示如何利用 Ftrace Hook 等技术，干预 Linux 内核的数据观测路径。

文章的核心思想是：**隐藏不是删除某个对象，而是控制别人观察这个对象时所经过的路径。**

phrack.org

## **一、文章具体研究了什么？**

作者开发的 Singularity 本质上是一个 Linux 内核级 Rootkit。它不是只隐藏一个进程，而是试图同时控制多个内核观测接口。

可以把文章的技术路线分成以下几个部分：

| 章节 | 研究内容                 | 目的                              |
| ---- | ------------------------ | --------------------------------- |
| 0x02 | Ftrace Hooking Framework | 建立内核函数 Hook 框架            |
| 0x03 | Socket 隐藏              | 隐藏 TCP/UDP 网络连接             |
| 0x04 | Procfs                   | 隐藏 `/proc` 中的进程、目录等信息 |
| 0x05 | Direct /proc Probes      | 处理直接访问 Procfs 的检测路径    |
| 0x06 | Stat                     | 隐藏文件及进程的元数据            |
| 0x07 | eBPF                     | 干扰 EDR 的 eBPF 监控数据         |
| 0x08 | io_uring                 | 处理异步 I/O 绕过普通 Hook 的问题 |
| 0x09 | Logs                     | 隐藏内核日志及审计信息            |
| 0x0A | No Listening Port        | 隐藏后门通信入口                  |
| 0x0B | Hiding the Hooks         | 隐藏 Rootkit 自己安装的 Hook      |
| 0x0C | Kernel State             | 修改内核状态、凭据和模块信息      |
| 0x0D | Gaps                     | 讨论隐藏机制的局限性              |

下面挑几个比较有技术价值的部分解释。

## **二、核心技术：Ftrace Hooking**

这是整篇文章的基础。

传统 Linux Rootkit 经常采用以下方法：

- 修改 `sys_call_table`。
- 修改内核函数指令。
- 修改内核数据结构。

但这些方法容易触发内核保护机制，也容易被安全软件发现。

作者采用的是 Linux 内核提供的 Ftrace 机制。

Ftrace 原本是 Linux 内核的函数跟踪框架，主要用于：

- 函数调用跟踪。
- 内核性能分析。
- 函数执行路径分析。
- 内核动态追踪。

但 Ftrace 也可以用于修改函数入口处的执行路径。

文章使用的核心结构是：

```
struct ftrace_ops {
    ftrace_func_t func;
    struct ftrace_ops *next;
    unsigned long flags;
};
```

其主要流程可以理解为：

**原始内核函数**

例如 __x64_sys_getdents64()

**Ftrace 入口拦截**

通过 ftrace_ops 注册回调

**Rootkit Hook 函数**

检查调用参数，决定如何处理

**过滤结果**

返回经过修改的数据

**原始函数**

继续正常执行

文章中有一个值得注意的细节：

```
hook->ops.flags = FTRACE_OPS_FL_SAVE_REGS |
                  FTRACE_OPS_FL_RECURSION |
                  FTRACE_OPS_FL_IPMODIFY;
```

其中：

- `SAVE_REGS`：保存寄存器状态。
- `RECURSION`：处理 Hook 回调递归问题。
- `IPMODIFY`：允许修改指令指针，从而改变执行流。

也就是说，作者并不是简单地修改系统调用表，而是利用 Ftrace 提供的函数入口拦截能力，改变内核函数的执行路径。

参考文章 0x02 节。

phrack.org



## **三、为什么隐藏一个进程这么困难？**

这是文章非常值得研究的部分。

假设攻击者有一个 PID 为 1890 的恶意进程。

最简单的 Rootkit 只需要让：

```
ps aux
```

看不到这个进程。

但实际上 Linux 有很多观察进程的途径：

| 观察方式          | 相关机制       |
| ----------------- | -------------- |
| `ps`              | `/proc`        |
| `ls /proc`        | `getdents64()` |
| `kill -0 1890`    | 进程存在性检查 |
| `stat /proc/1890` | 文件元数据查询 |
| TaskStats         | Netlink        |
| SysRq             | 内核任务列表   |
| eBPF              | 内核事件追踪   |

因此，仅仅隐藏 `/proc/1890` 是不够的。

作者需要针对不同的内核接口进行处理。

例如：

**1. Procfs**

通过 Hook `getdents64()`，过滤目录枚举结果，让用户空间无法看到特定 PID 对应的目录。

**2. Stat**

通过干预相关元数据查询路径，让针对隐藏进程的 `stat` 查询返回不存在。

**3. TaskStats**

处理 TaskStats 通过 Netlink 提供的进程统计信息。

这里体现了一个重要的内核设计思想：

Linux 内核中的同一个对象，可能通过不同的子系统向用户空间暴露。

隐藏对象，就必须考虑所有这些暴露路径。

phrack.org+1

## **四、网络连接隐藏：不仅仅是 /proc/net/tcp**

这是文章另一个很有价值的研究方向。

例如，Rootkit 有一个连接到远程 C2（Command and Control，命令与控制服务器）的 TCP 连接。

普通管理员可能使用：

```
netstat -ant
```

或者：

```
ss -ant
```

如果 Rootkit 仅仅过滤 `/proc/net/tcp`，就会出现问题。

因为：

- `netstat` 可以通过 Procfs 获取信息。
- `ss` 可以通过 SOCK_DIAG Netlink 获取信息。
- tcpdump 可以通过 AF_PACKET 获取数据包。
- Conntrack 可以通过连接跟踪子系统获取连接状态。
- Audit 可以记录相关操作。

这些是不同的观测路径。

文章通过 Hook 不同内核函数，对这些路径分别进行处理。

例如：

```
tcp4_seq_show()
```

负责 `/proc/net/tcp` 的输出。

而：

```
tpacket_rcv()
```

涉及 AF_PACKET 的数据包接收路径。

这意味着即使 `ss` 和 `netstat` 都看不到连接，也不代表 tcpdump 无法发现相关流量。

作者试图解决的正是这种多路径观测问题。

phrack.org



## **五、为什么文章还要研究 eBPF？**

这一部分与你之前研究的 Linux eBPF、ftrace、kprobe 有直接关联。

现代 Linux EDR（Endpoint Detection and Response）经常使用 eBPF 监控系统行为。

例如：

- 进程创建。
- 文件访问。
- 网络连接。
- 系统调用。
- 内核事件。

传统 Rootkit 只需要绕过 Procfs 和系统调用层面的检测。

但是 eBPF 可以从内核内部的其他位置获取事件。

因此，作者进一步研究了 eBPF 的数据传递路径：

- `bpf_iter_run_prog()`
- `bpf_ringbuf_output()`
- `perf_event_output()`
- `bpf_map_lookup_elem()`
- `bpf_seq_write()`

这里有一个关键区别：

**eBPF 程序的执行与 eBPF 监控数据的交付，是两个不同的问题。**

即使 eBPF 监控程序正常运行，Rootkit 仍然可能尝试干扰监控数据的传递或读取，使用户空间的 EDR 得到不完整的信息。

这就是文章所谓的 eBPF Telemetry Evasion。

phrack.org

## **六、为什么还要研究 io_uring？**

这是文章比较有意思的地方。

传统的文件 I/O 通常是：

```
应用程序
   |
   v
write()
   |
   v
内核
   |
   v
文件系统
```

Rootkit 可以尝试 Hook `write()`，检查用户是否正在修改某些受保护的文件。

但是 Linux 的 `io_uring` 提供了异步 I/O 机制。

应用程序可以提交 I/O 请求，后续由内核异步处理。

因此，某些操作不一定经过 Rootkit 已经 Hook 的普通 `write()` 路径。

这就形成了一个监控盲区。

文章专门讨论了这个问题。

它也说明一个重要事实：

**只理解传统系统调用，并不足以理解现代 Linux 内核的完整 I/O 执行路径。**

phrack.org

## **七、Rootkit 如何隐藏自己？**

即使 Rootkit 已经隐藏了进程、网络连接和文件，它自己仍然可能被发现。

例如：

```
lsmod
```

可以看到已加载的内核模块。

此外还有：

- `/sys/module`
- `/proc/modules`
- Ftrace 的函数列表。
- Kernel Taint 状态。
- 内核日志。
- 内存取证工具。

作者因此又研究了 Rootkit 自身的隐藏问题。

其中包括：

- 隐藏内核模块信息。
- 清理或过滤内核日志。
- 隐藏 Ftrace Hook 的相关信息。
- 修改内核模块状态。
- 处理模块加载顺序。

这形成了一种递归关系：

隐藏进程需要 Hook 内核接口；隐藏 Hook 又需要 Hook 监控 Hook 的接口。

这也是文章标题 The Art of Staying Hidden 的真正含义。

## **八、这种技术是否真的能够做到完全隐身？**

不能。

作者在 0x0D Gaps 中专门讨论了局限性。

最重要的一点是：

**如果攻击者控制了操作系统内核，那么依赖这个内核提供监控数据的安全软件，就不能再被视为独立可信的观察者。**

但这不意味着攻击者能够控制所有观察渠道。

例如：

| 检测方式                    | 是否受内核 Rootkit 直接控制        |
| --------------------------- | ---------------------------------- |
| `ps`、`ss`                  | 是，依赖被控制的内核               |
| `/proc`                     | 是                                 |
| 内核日志                    | 是                                 |
| 内核态 eBPF 监控            | 是，执行环境也在被控制的内核中     |
| Hypervisor VMI              | 不直接依赖 Guest 内核              |
| Intel PT                    | 可以从更外部的硬件执行跟踪角度观察 |
| 外部网络 TAP                | 不依赖 Guest 内核提供的数据        |
| Secure Boot / Measured Boot | 可用于建立启动完整性信任           |

因此，真正有效的防御需要引入内核之外的可信观测机制。

作者也明确承认，Singularity 存在 Hook 安装不完整、内核版本兼容性、加载时序以及外部取证等限制。

phrack.org



## **九、从 Linux 内核开发角度，应该如何理解这篇文章？**

我认为这篇文章真正有价值的地方，不是 Rootkit 本身，而是它把 Linux 内核多个原本相对独立的子系统串联了起来。

如果以 Linux Kernel Developer 的视角来看，可以重点关注以下知识体系：

**1. 内核函数跟踪与执行流控制**

- Ftrace

- Ftrace Ops

- Kprobe

- 函数入口与 Trampoline

- `pt_regs` 与寄存器上下文

  **2. 进程管理与内核数据结构**

- `task_struct`

- `struct cred`

- PID 管理

- Procfs

- TaskStats

  **3. Linux 网络子系统**

- `struct sock`

- `sk_buff`

- Netlink

- SOCK_DIAG

- Conntrack

- AF_PACKET

  **4. Linux I/O 子系统**

- VFS

- `getdents64`

- `stat`

- `write`

- io_uring

  **5. Linux 可观测性与安全**

- eBPF

- Ring Buffer

- Perf Events

- Audit

- LKRG

- Kernel Taint

  **6. 内核取证与完整性**

- Kernel Module 管理

- 内核符号表

- 内存取证

- Hypervisor VMI

- Intel PT

## **十、我的建议：重点研究三个问题**

结合你之前研究过的 ftrace、kprobe、eBPF、LSM 和 Linux 内核数据结构，我建议不要一开始就逐行阅读 Rootkit 的所有代码。

先理解三个核心问题：

**问题 1：Linux 内核的观测路径是什么？**

例如，一个进程创建后，为什么它会出现在 `/proc`、TaskStats、调度器以及 eBPF 事件中？

理解同一个内核对象如何被不同子系统观察，是理解这篇文章的基础。

**问题 2：Ftrace 为什么能够改变内核函数的执行路径？**

重点研究：

- `ftrace_ops`
- `FTRACE_OPS_FL_IPMODIFY`
- `register_ftrace_function()`
- `ftrace_set_filter_ip()`
- `regs->ip`

这是文章的核心技术基础。

**问题 3：为什么内核态 EDR 无法完全信任自己所在的内核？**

这涉及操作系统安全中的一个经典问题：Trust Boundary（信任边界）。

如果监控程序和被监控对象处于同一个已经被攻陷的内核，那么监控程序的数据来源本身就可能不可信。

**最后总结：**

这篇文章实际上是在研究 Linux Kernel Rootkit 与 EDR 之间的攻防关系。

它通过一个完整的 Rootkit 项目，展示了 Linux 内核的进程管理、网络协议栈、文件系统、Ftrace、eBPF、io_uring 和内核取证机制之间的关系。

我认为它是一篇很好的 Linux 内核综合性学习材料，尤其适合从内核机制、内核安全和系统可观测性三个角度阅读。

原文及项目：

- [Phrack #73 - The Art of Staying Hidden](https://phrack.org/issues/73/the-art-of-staying-hidden_md?utm_source=chatgpt.com#article)
- [Singularity - GitHub 源码](https://github.com/MatheuZSecurity/Singularity?utm_source=chatgpt.com)