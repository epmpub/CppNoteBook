**Windows Kernel Programming 中，Kernel API 通常使用什么前缀**，核心是：

Windows 内核 API 最典型的前缀是 **`Zw` / `Nt`**，但不同类型的 Kernel API 还有不同命名约定。

例如：

```cpp
NTSTATUS status = ZwCreateFile(...);
NTSTATUS status = ZwReadFile(...);
NTSTATUS status = ZwClose(...);
```

常见前缀大致如下：

| 前缀    | 含义                                 | 示例                        |
| ------- | ------------------------------------ | --------------------------- |
| `Nt`    | Native API，系统调用接口             | `NtCreateFile`              |
| `Zw`    | Kernel-mode 对 Native API 的调用接口 | `ZwCreateFile`              |
| `Ke`    | Kernel Executive / Kernel 核心功能   | `KeWaitForSingleObject`     |
| `Ex`    | Executive 支持函数                   | `ExAllocatePool2`           |
| `Ps`    | Process / Thread                     | `PsCreateSystemThread`      |
| `Ob`    | Object Manager                       | `ObReferenceObjectByHandle` |
| `Mm`    | Memory Manager                       | `MmGetSystemRoutineAddress` |
| `Io`    | I/O Manager                          | `IoCreateDevice`            |
| `Rtl`   | Runtime Library                      | `RtlCopyMemory`             |
| `Hal`   | Hardware Abstraction Layer           | `HalGetBusData`             |
| `FsRtl` | File System Runtime Library          | `FsRtlIsNameInExpression`   |
| `Wdf`   | KMDF                                 | `WdfRequestComplete`        |

所以可以简单记成：

```text
Windows Kernel
│
├── Ke*       Kernel
├── Ex*       Executive
├── Ps*       Process / Thread
├── Ob*       Object Manager
├── Mm*       Memory Manager
├── Io*       I/O Manager
├── Rtl*      Runtime
├── Zw*       Native API - Kernel Mode
└── Wdf*      KMDF
```

其中你如果正在学习 **Windows Driver / Kernel Programming**，最重要的是理解：

```text
User Mode
    │
    │ Win32 API
    ▼
kernel32 / advapi32 / etc.
    │
    ▼
NT Native System Call
    │
    ▼
Windows Kernel
```

而驱动程序通常直接使用：

```cpp
IoCreateDevice(...)
IoCreateSymbolicLink(...)
PsCreateSystemThread(...)
KeWaitForSingleObject(...)
ExAllocatePool2(...)
ZwCreateFile(...)
```

另外一个容易混淆的点是：**`NtXxx` 和 `ZwXxx` 并不是简单的两个不同名字**。在 Kernel Mode 下，两者在参数探测（尤其是 user-mode 地址/`PreviousMode`）方面存在重要区别。

如果你是在从 **Win32 → Native API → WDM → KMDF** 这条路线学习 Windows Kernel Programming，我建议重点掌握这几个 Manager：`Io / Ps / Mm / Ob / Ke / Ex`。它们基本构成了 Windows 驱动开发的核心 API 体系。