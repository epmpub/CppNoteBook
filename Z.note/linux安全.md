### 1. Linux Kernel 本身：先建立内核基础

**Linux Foundation / Linux Kernel 官方内容**

这是最值得长期关注的会议和技术演讲来源之一。尤其是 Kernel Security、LSM、eBPF、KSPP 等主题。

[Linux Foundation YouTube](https://www.youtube.com/@LinuxfoundationOrg?utm_source=chatgpt.com)

推荐搜索：

```text
Linux Kernel
Linux Security
LSM
eBPF
Kernel Self Protection
KSPP
seccomp
```

例如 Kees Cook 关于 Kernel Self-Protection Project 的演讲，非常适合你目前这个阶段。KSPP 本身关注的就是“如何让 Kernel 从设计层面降低漏洞和漏洞利用的影响”，包括 UAF、heap overflow、kernel pointer leak 等。([Linux Kernel Self-Protection Project](https://kspp.github.io/?utm_source=chatgpt.com))

官方 Kernel 文档的 **Kernel Self-Protection** 也建议直接读，它把 kernel hardening 的目标、攻击面缩减、内存权限等问题串起来了。([Kernel.org](https://www.kernel.org/doc/html/next/security/self-protection.html?utm_source=chatgpt.com))

[Linux Kernel 官方文档：Kernel Self-Protection](https://docs.kernel.org/security/self-protection.html?utm_source=chatgpt.com)

另外还有中文翻译：

[Linux Kernel 官方中文：内核自我保护](https://docs.kernel.org/translations/zh_CN/security/self-protection.html?utm_source=chatgpt.com)

------

### 2. Kernel Security / Hardening：Kees Cook

如果只让我给你推荐一个“Kernel Security 专门方向”的人，我会首先推荐 **Kees Cook**。

他长期参与 Linux kernel hardening / Kernel Self-Protection Project。KSPP 的目标不是单纯“发现漏洞”，而是：

```text
发现 bug
    ↓
消灭 bug class
    ↓
限制 exploitation technique
    ↓
让 kernel 即使存在 bug 也更难被利用
```

KSPP 官方资料里面就明确列出了：

```text
Stack overflow
Integer overflow
Heap overflow
Format string injection
Kernel pointer leak
Uninitialized variables
Use-after-free
```

以及：

```text
Function pointer overwrite
Kernel location
Text overwrite
Userspace execution
Code reuse
```

等方向。([Linux Kernel Self-Protection Project](https://kspp.github.io/Work?utm_source=chatgpt.com))

[KSPP — Linux Kernel Self-Protection Project](https://kspp.github.io/?utm_source=chatgpt.com)

YouTube 上建议直接搜：

```text
Kees Cook Linux kernel security
Kees Cook kernel hardening
Kees Cook KSPP
```

有一场 Linux Foundation 的 KSPP 演讲尤其适合你现在看，内容覆盖 kernel hardening、漏洞类型和 exploitation mitigation。([Class Central](https://www.classcentral.com/course/youtube-the-state-of-kernel-self-protection-project-by-kees-cook-google-221999?utm_source=chatgpt.com))

------

### 3. Kernel Exploitation：Andrey Konovalov / xairy

如果你以后想进入：

```text
Linux Kernel
    ↓
Memory corruption
    ↓
Kernel vulnerability
    ↓
Exploit
```

这一条线，那么 **Andrey Konovalov（xairy）** 的资料非常值得收藏。

他的 GitHub 有一个长期维护的：

**Linux Kernel Exploitation**

里面按照：

```text
Books
Techniques
Vulnerabilities
Finding Bugs
Defensive
Exploits
Tools
Fuzzers
Practice
CTF
```

进行整理，而且会持续更新。([GitHub](https://github.com/xairy/linux-kernel-exploitation?utm_source=chatgpt.com))

[xairy/linux-kernel-exploitation](https://github.com/xairy/linux-kernel-exploitation?utm_source=chatgpt.com)

这个资源我尤其推荐你收藏，因为它不是一本“从头讲 Linux”的教材，而是一个 **Linux Kernel Security Research 知识地图**。

你以后看到：

```text
KASAN
KFENCE
SLUB
UAF
KASLR
heap exploitation
syzkaller
KVM
LPE
```

都可以从这里继续向下挖。

------

### 4. eBPF / LSM：这是我比较建议你重点投入的方向

你之前已经看过：

```text
LSM
prog_lsm
eBPF
```

所以这条路线与你现在的学习进度非常匹配。

最推荐：

**eBPF Foundation / eBPF.io**

[eBPF.io](https://ebpf.io/?utm_source=chatgpt.com)

[eBPF Blog](https://ebpf.io/blog/?utm_source=chatgpt.com)

它的 Blog 比较适合了解真实生产环境里的 eBPF。例如近期内容涉及：

```text
Cloudflare
LinkedIn
GitHub
Datadog
AWS
Linux networking
Runtime security
BPF LSM
```

而不是只停留在“hello world eBPF”。([eBPF](https://ebpf.io/zh-hans/blog/?utm_source=chatgpt.com))

对于你来说，特别值得关注：

```text
BPF LSM
Runtime Security
CO-RE
BTF
libbpf
Tracepoints
Kprobes
LSM hooks
```

------

### 5. LWN：Linux Kernel 深度文章非常重要

**LWN.net** 我强烈建议你收藏。

[LWN.net](https://lwn.net/?utm_source=chatgpt.com)

它不是传统意义上的“教程 Blog”，而是 Linux kernel development 的技术媒体。

很多 Kernel 开发者讨论：

```text
LSM
eBPF
VFS
MM
Scheduler
Security
Kernel API
Filesystem
Networking
```

都可以在 LWN 找到背景和技术讨论。

例如关于 **eBPF + LSM / KRSI** 的文章，可以看到为什么安全策略适合放在 LSM hook，而不仅仅是 syscall interception。([LWN.net](https://lwn.net/Articles/798157/?utm_source=chatgpt.com))

对于你这种已经开始看 Kernel source code 的人，LWN 的价值通常比“Linux 教程网站”高。

------

### 6. LiveOverflow：学习漏洞利用思维

YouTube：

[LiveOverflow](https://www.youtube.com/@LiveOverflow?utm_source=chatgpt.com)

这个更偏：

```text
Reverse Engineering
CTF
Binary Exploitation
Exploit Development
Browser Security
Memory Corruption
```

它不是专门的 Linux Kernel channel，但对于理解：

```text
漏洞
 ↓
primitive
 ↓
memory corruption
 ↓
control flow
 ↓
exploit
```

非常有帮助。

如果以后学习 Kernel exploit，这些基础概念会反复出现。

不过建议你不要把它作为第一阶段的 Kernel 学习资源，而是作为“漏洞利用视角”的补充。

------

### 7. Gynvael Coldwind：低层安全 + Reverse Engineering

[Gynvael Coldwind YouTube](https://www.youtube.com/@GynvaelEN?utm_source=chatgpt.com)

他比较适合：

```text
C/C++
Assembly
Reverse Engineering
Binary
Operating System
Security
Exploit
```

如果你本身有 C++ 背景，这类内容比较容易产生迁移。

------

### 8. Alexander Popov：Linux Kernel Security 非常值得关注

这个人我也建议你关注。

他长期研究 Linux kernel security，尤其是：

```text
Linux Kernel
Kernel Exploitation
io_uring
KASLR
Kernel hardening
Control-flow integrity
```

他的研究和演讲比较贴近真正的 Linux kernel security research。

xairy 的资源列表中目前也收录了 Alexander Popov 的 Kernel Hack Drill 等资料。([GitHub](https://github.com/xairy/linux-kernel-exploitation?utm_source=chatgpt.com))

[Alexander Popov 的个人网站 / Kernel Security 资料](https://a13xp0p0v.github.io/?utm_source=chatgpt.com)

------

### 9. 如果你想走“防御型 Kernel Security”

那么可以重点看：

```text
LSM
SELinux
AppArmor
seccomp
Capability
Namespace
cgroup
eBPF
BPF LSM
KSPP
KASLR
KASAN
KFENCE
```

这一条路线最后会进入：

```text
Container Security
Runtime Security
Linux Hardening
EDR
Cloud Security
```

而不是传统的：

```text
CTF
Binary Exploit
Kernel Exploit
```

例如 eBPF Blog 目前已经有不少实际 runtime security 内容，包括 workload protection 和 BPF LSM。([eBPF](https://ebpf.io/zh-hans/blog/?utm_source=chatgpt.com))

------

### 10. 如果你想走“Kernel 漏洞研究”

路线则完全不同：

```text
C
 ↓
Linux Kernel
 ↓
Memory Management
 ↓
SLAB/SLUB
 ↓
Kernel Object
 ↓
KASAN
 ↓
syzkaller
 ↓
UAF / OOB / race
 ↓
Kernel Exploitation
```

这时：

```text
xairy
Alexander Popov
LiveOverflow
KSPP
Linux Kernel
LWN
```

会比普通的网络安全频道更有价值。

KSPP 官方资料本身也把 syzkaller、KASAN、静态检查器等列为发现和防御 kernel bugs 的重要工具。([Linux Kernel Self-Protection Project](https://kspp.github.io/?utm_source=chatgpt.com))

------

### 我比较建议你的学习顺序

结合你现在已经在看 **Linux Core API、LSM、eBPF、Android/Termux、Kernel 文档**，不要一开始就跳到 Kernel Exploit。

可以按这个顺序：

```text
① Linux Kernel
   │
   ├── Process
   ├── syscall
   ├── VFS
   ├── MM
   ├── Network
   └── Driver
          ↓
② Linux Security primitives
   │
   ├── UID/GID
   ├── Capability
   ├── Namespace
   ├── cgroup
   └── seccomp
          ↓
③ LSM
   │
   ├── SELinux
   ├── AppArmor
   └── BPF LSM
          ↓
④ eBPF
   │
   ├── tracepoint
   ├── kprobe
   ├── BTF
   ├── CO-RE
   └── libbpf
          ↓
⑤ Kernel Hardening
   │
   ├── KASLR
   ├── KASAN
   ├── KFENCE
   ├── CFI
   └── KSPP
          ↓
⑥ Kernel Vulnerability Research
   │
   ├── syzkaller
   ├── UAF
   ├── OOB
   ├── race
   └── exploitation
```

如果只让我给你建立一个“订阅列表”，我会选：

| 资源                 | 主要方向                                     |
| -------------------- | -------------------------------------------- |
| **Linux Foundation** | Kernel / Security / eBPF                     |
| **Kees Cook / KSPP** | Kernel Hardening                             |
| **LWN**              | Kernel 内部机制和开发讨论                    |
| **eBPF.io**          | eBPF / BPF LSM / Runtime Security            |
| **xairy**            | Kernel Exploitation / Vulnerability Research |
| **Alexander Popov**  | Linux Kernel Security                        |
| **LiveOverflow**     | Exploit Development                          |
| **Gynvael Coldwind** | Reverse Engineering / Low-level Security     |

其中对你目前最值得投入的其实是 **KSPP + LWN + eBPF.io + xairy**。它们可以形成一个非常完整的链条：

```text
Linux Kernel
     ↓
Kernel Security Model
     ↓
LSM
     ↓
eBPF / BPF LSM
     ↓
Kernel Hardening
     ↓
Kernel Vulnerability
     ↓
Kernel Exploitation
```

这条路线比单独学习“网络安全”更适合已经有 C/C++ 和 Linux Kernel 兴趣的人。