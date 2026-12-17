Google Sanitizers 的核心代码已经迁移到 LLVM 项目的 **Compiler-RT（compiler-rt）** 子项目中。

具体仓库：

**LLVM Compiler-RT**

当前维护位置

[llvm-project/compiler-rt](https://github.com/llvm/llvm-project/tree/main/compiler-rt?utm_source=chatgpt.com)

LLVM 项目中的编译器运行时库，包含 Sanitizer 的运行时实现。

## **1. 具体源码目录**

在 LLVM 仓库中，主要目录如下：

| Sanitizer | LLVM 源码路径                      | 用途                     |
| --------- | ---------------------------------- | ------------------------ |
| ASan      | `compiler-rt/lib/asan`             | 内存越界、Use-after-free |
| LSan      | `compiler-rt/lib/lsan`             | 内存泄漏                 |
| TSan      | `compiler-rt/lib/tsan`             | 多线程数据竞争           |
| MSan      | `compiler-rt/lib/msan`             | 未初始化内存读取         |
| UBSan     | `compiler-rt/lib/ubsan`            | 未定义行为               |
| HWASan    | `compiler-rt/lib/hwasan`           | 硬件辅助内存错误检测     |
| Common    | `compiler-rt/lib/sanitizer_common` | Sanitizer 公共基础设施   |

源码入口：

- [ASan](https://github.com/llvm/llvm-project/tree/main/compiler-rt/lib/asan?utm_source=chatgpt.com)
- [LSan](https://github.com/llvm/llvm-project/tree/main/compiler-rt/lib/lsan?utm_source=chatgpt.com)
- [TSan](https://github.com/llvm/llvm-project/tree/main/compiler-rt/lib/tsan?utm_source=chatgpt.com)
- [MSan](https://github.com/llvm/llvm-project/tree/main/compiler-rt/lib/msan?utm_source=chatgpt.com)

这些目录也可以从 GCC 的 libsanitizer 同步说明中得到印证。

GitHub+1



## **2. Sanitizer 在 LLVM 中的架构位置**

这里需要区分两个部分：

- **Compiler Instrumentation**：编译器在编译过程中插入检测代码。
- **Runtime Library**：程序运行时负责维护检测状态、发现错误并输出报告。

整体架构：

**C++ Source Code**

应用程序源代码

**Clang / LLVM**

编译器 Instrumentation

**Instrumented Executable**

插入内存访问检查代码

**Compiler-RT Runtime**

ASan

LSan

TSan

MSan

UBSan

HWASan

LLVM 官方文档：[Assembling a Complete Toolchain - Sanitizer Runtime](https://clang.llvm.org/docs/Toolchain.html?utm_source=chatgpt.com)。

Clang



## **3. 如何查看和使用？**

如果你使用 Clang，不需要单独下载 Google Sanitizers 仓库。

例如：

```
clang++ -std=c++23 \
    -g -O1 \
    -fsanitize=address \
    -fno-omit-frame-pointer \
    main.cpp -o app
```

Clang 会自动链接对应的 Compiler-RT Runtime。

**建议：** 如果你想深入学习 Sanitizer 的实现原理，推荐阅读 `compiler-rt/lib/asan` 和 `compiler-rt/lib/sanitizer_common`，这比只研究使用参数更有价值。尤其 ASan 涉及 Shadow Memory、Poisoning、Redzone 等机制，值得单独研究。