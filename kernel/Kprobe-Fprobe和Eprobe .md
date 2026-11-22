在 Linux Kernel Trace 子系统中，Kprobe、Fprobe 和 Eprobe 都属于动态探测（Dynamic Probing）机制，但它们的探测对象、实现方式和适用场景不同。

最核心的区别是：

- Kprobe：在内核函数的指定指令位置设置探测点，可以探测函数内部的执行位置。
- Fprobe：专门针对内核函数入口和返回进行探测，适合高频函数调用跟踪，性能通常优于传统 Kprobe。
- Eprobe：基于已有的 Trace Event 创建探测点，用于复用现有 Trace Event 的数据，而不是直接在任意内核指令位置插入探测。

可以先从探测对象和执行粒度理解它们。

## 1. Kprobe：基于指令地址的动态探测

Kprobe 是三者中探测粒度最细、灵活性最高的一种机制。

它允许在内核代码的特定指令地址上设置探测点。当 CPU 执行到该地址时，触发探测处理逻辑。

例如，假设内核存在以下函数：

```
int do_open(const char *filename)
{
    validate_filename(filename);

    /* 需要探测的位置 */
    check_permissions(filename);

    return open_file(filename);
}
```

Kprobe 不仅可以探测 `do_open()` 的入口，还可以探测函数内部的某条指令。

实现原理：

传统 Kprobe 的基本工作过程是：

1. 找到目标内核指令地址。
2. 将目标指令替换为断点指令（例如 x86 上的 INT3）。
3. CPU 执行到断点时触发异常。
4. 内核 Kprobe 处理程序接管执行，调用用户注册的 pre_handler。
5. 执行原始指令，再恢复正常执行流程。

Kprobe 还支持 Kretprobe，用于探测函数返回。

注意：不同架构以及内核版本可能使用优化型 Kprobe 等实现，不一定都需要通过断点异常完成探测。

主要特点：

- 可以探测函数入口。
- 可以探测函数内部指定指令。
- 可以探测函数返回。
- 可以读取寄存器、栈、函数参数等信息。
- 灵活性高，但探测开销通常高于基于 ftrace 的 Fprobe。

参考：[Kprobe-based Event Tracing](https://www.kernel.org/doc/html/latest/trace/kprobetrace.html?utm_source=chatgpt.com)。

## 2. Fprobe：基于 ftrace 的函数入口/出口探测

Fprobe 是专门针对函数入口和出口设计的动态探测机制。

它底层基于 ftrace 的 function-graph tracing 能力，而不是传统 Kprobe 的指令断点机制。

例如：

```
int do_open(const char *filename)
{
    validate_filename(filename);
    check_permissions(filename);
    return open_file(filename);
}
```

Fprobe 可以探测：

- 进入 `do_open()` 时。
- `do_open()` 返回时。

但是不能像 Kprobe 一样直接探测 `check_permissions()` 这一行内部的指令位置（除非它本身是独立函数）。

实现原理：

Fprobe 利用 ftrace 的函数跟踪基础设施，在目标函数入口和返回时执行回调。

其主要优势是：

- 不需要为每个函数单独使用 Kprobe 断点机制。
- 可以使用一个 Fprobe handler 跟踪多个函数。
- 适合大量函数的入口和出口跟踪。
- 相比 Kprobe/Kretprobe，在同时跟踪多个函数时通常有更好的性能。

一个简单的内核 API 示例：

```
#include <linux/fprobe.h>

static void entry_handler(
    struct fprobe *fp,
    unsigned long entry_ip,
    unsigned long ret_ip,
    struct ftrace_regs *fregs,
    void *entry_data)
{
    pr_info("Function entered: %pS\n", (void *)entry_ip);
}

static void exit_handler(
    struct fprobe *fp,
    unsigned long entry_ip,
    unsigned long ret_ip,
    struct ftrace_regs *fregs,
    void *entry_data)
{
    pr_info("Function exited: %pS\n", (void *)entry_ip);
}

static struct fprobe fp = {
    .entry_handler = entry_handler,
    .exit_handler = exit_handler,
};

/* 注册 */
register_fprobe(&fp, "do_open", NULL);

/* 卸载时注销 */
unregister_fprobe(&fp);
```

这里有两个重要的回调：

| 回调          | 触发时机     |
| ------------- | ------------ |
| entry_handler | 进入目标函数 |
| exit_handler  | 目标函数返回 |

Fprobe 也支持通过函数匹配模式跟踪多个函数。

参考：[Fprobe - Function entry/exit probe](https://origin.kernel.org/doc/html/latest/trace/fprobe.html?utm_source=chatgpt.com)。

## 3. Eprobe：基于已有 Trace Event 的探测

Eprobe 与前面两种机制有本质区别。

Kprobe 和 Fprobe 主要解决的是：

在哪里设置探测点？

而 Eprobe 主要解决的是：

如何利用已经产生的 Trace Event，重新提取、转换或过滤其中的数据？

假设内核已经存在一个 Trace Event：

```
sched:sched_switch
```

它包含以下字段：

```
prev_comm
prev_pid
prev_prio
prev_state

next_comm
next_pid
next_prio
```

现在我们只想记录：

```
prev_pid
next_pid
```

不需要记录其他字段。

这时可以使用 Eprobe。

Eprobe 附着在已经存在的 Trace Event 上，从原始事件中读取字段，再生成一个新的动态事件。

例如：

```
cd /sys/kernel/tracing

echo 'e:my_events/sched_switch_min sched/sched_switch prev=prev_pid next=next_pid' \
    >> dynamic_events

echo 1 > events/my_events/sched_switch_min/enable
```

这个例子创建了一个新的 Eprobe 事件：

```
my_events:sched_switch_min
```

它从原来的：

```
sched:sched_switch
```

读取 `prev_pid` 和 `next_pid` 两个字段。

Eprobe 的主要特点：

- 不需要重新探测内核函数。
- 依赖已经存在的 Trace Event。
- 可以读取原始事件的字段。
- 可以对事件中的指针字段进行解引用。
- 可以限制新事件记录的字段。
- 可以附着到普通 Trace Event，也可以附着到 Kprobe、Fprobe、Synthetic Event 等动态事件。

Eprobe 本身不能像 Kprobe 一样读取 CPU 寄存器、栈和函数参数。它的数据来源是被附着事件中的字段。

参考：[Eprobe - Event-based Probe Tracing](https://www.kernel.org/doc/html/latest/trace/eprobetrace.html?utm_source=chatgpt.com)。

## 4. 三者的核心差异对比

| 对比维度         | Kprobe       | Fprobe             | Eprobe             |
| ---------------- | ------------ | ------------------ | ------------------ |
| 探测对象         | 内核指令地址 | 内核函数           | 已有 Trace Event   |
| 探测入口         | 支持         | 支持               | 依赖原事件         |
| 探测函数出口     | Kretprobe    | 支持               | 依赖原事件         |
| 探测函数内部指令 | 支持         | 不支持             | 不支持             |
| 读取寄存器       | 支持         | 通过回调上下文     | 不支持             |
| 读取函数参数     | 支持         | 支持（受条件限制） | 读取事件字段       |
| 读取返回值       | Kretprobe    | 支持（受条件限制） | 读取事件字段       |
| 底层机制         | Kprobes      | ftrace             | Trace Event        |
| 主要用途         | 精确位置探测 | 函数调用跟踪       | 事件数据复用和过滤 |

这里需要注意：Fprobe 的参数和返回值访问也存在 ABI、寄存器以及 BTF 等方面的限制，并不是所有参数类型都能无条件读取。

## 5. 三者之间的关系

可以用下面的结构理解：

Linux Kernel Trace

内核跟踪框架

Kprobe

指令级探测

Fprobe

函数级探测

Eprobe

事件级探测

统一的动态事件管理接口

tracefs / dynamic_events

创建、删除和管理动态事件

Trace Event / Ring Buffer

事件记录与数据分析

概念关系示意图。Eprobe 消费已有事件；Kprobe 和 Fprobe 则可以产生新的动态事件。

注意，这张图表达的是功能关系，不代表三者完全处于相同的底层实现层次。

## 6. 实际应该如何选择？

结合内核开发和性能分析场景：

| 需求                                 | 推荐机制        |
| ------------------------------------ | --------------- |
| 想知道某个内核函数是否被调用         | Fprobe          |
| 想统计某个函数的执行次数             | Fprobe          |
| 想分析函数执行耗时                   | Fprobe          |
| 想探测函数内部某条指令               | Kprobe          |
| 想分析函数参数和返回值               | Fprobe / Kprobe |
| 想过滤已有调度事件的数据             | Eprobe          |
| 想从已有事件的指针字段提取结构体成员 | Eprobe          |

还有一个值得关注的地方：Kprobe、Fprobe 和 Eprobe 都有对应的动态事件跟踪接口，不一定需要自己编写内核模块。

例如，可以直接在：

```
/sys/kernel/tracing/dynamic_events
```

创建事件。

对应的语法：

```
# Kprobe
p:my_group/my_event do_sys_openat2

# Fprobe：函数入口
f:my_group/my_event do_sys_openat2

# Fprobe：函数出口
f:my_group/my_event_exit do_sys_openat2%return

# Eprobe：附着到已有事件
e:my_group/my_event sched/sched_switch prev=prev_pid
```

具体函数和事件是否存在，需要以当前运行内核的符号表及 Trace Event 列表为准。

## 7. 推荐的官方文档阅读顺序

建议按照下面的顺序学习：

1. [Kprobe-based Event Tracing](https://www.kernel.org/doc/html/latest/trace/kprobetrace.html?utm_source=chatgpt.com)：理解动态指令探测、参数提取和返回探测。
2. [Fprobe-based Event Tracing](https://www.kernel.org/doc/html/latest/trace/fprobetrace.html?utm_source=chatgpt.com)：理解基于 ftrace 的函数入口和出口探测。
3. [Eprobe - Event-based Probe Tracing](https://www.kernel.org/doc/html/latest/trace/eprobetrace.html?utm_source=chatgpt.com)：理解事件复用、字段提取和指针解引用。
4. [Fprobe - Function entry/exit probe](https://origin.kernel.org/doc/html/latest/trace/fprobe.html?utm_source=chatgpt.com)：进一步学习 Fprobe 的内核 C API。

我的建议： 如果你正在研究 Linux 内核跟踪机制，可以把这三种机制放在三个层次理解：

- Kprobe：观察 CPU 执行到了哪里。
- Fprobe：观察内核函数什么时候进入、什么时候返回。
- Eprobe：观察已有事件中包含什么数据。

这样就不会把它们误认为是三种功能完全相同、仅仅性能不同的 Hook 技术。