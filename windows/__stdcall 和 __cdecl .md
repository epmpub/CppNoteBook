本质上，`__stdcall` 和 `__cdecl` 都是“调用约定（Calling Convention）”，它们规定的是：

> **函数调用时，参数如何传递、谁负责清理栈、符号如何命名，以及调用方/被调用方如何协作。**

在 Windows C/C++ 中，最核心的区别其实就是：**栈由谁清理参数。**

### 1. 最核心区别：谁清理栈

假设：

```cpp
int __cdecl foo(int a, int b);
int __stdcall bar(int a, int b);
```

调用：

```cpp
foo(1, 2);
bar(1, 2);
```

在传统 **x86 32 位** 下，可以粗略理解为：

```text
__cdecl
调用方 caller                     被调用函数 callee
    │                                  │
    │ push 2                           │
    │ push 1                           │
    │ call foo ──────────────────────> │
    │                                  │
    │ add esp, 8   ← caller 清理       │
    │                                  │
```

而 `__stdcall`：

```text
__stdcall
调用方 caller                     被调用函数 callee
    │                                  │
    │ push 2                           │
    │ push 1                           │
    │ call bar ──────────────────────> │
    │                                  │
    │ <────── ret 8  ← callee 清理      │
```

所以：

```text
__cdecl      caller 清理栈
__stdcall    callee 清理栈
```

这是两者最重要的本质区别。

------

## 2. 为什么需要两种方式？

主要是为了处理不同的函数调用场景。

### `__cdecl`

典型用途：

```cpp
int __cdecl add(int a, int b);
```

特别适合 **C 风格的可变参数函数**：

```cpp
printf("%d %d %d", 1, 2, 3);
```

因为 `printf` 并不知道到底传了多少个参数。

例如：

```cpp
int __cdecl printf(const char* format, ...);
```

调用：

```cpp
printf("%d %d", 10, 20);
```

参数数量是由调用者知道的，因此只能让：

```text
caller
  ↓
负责清理自己压入的参数
```

这也是为什么：

> **变参函数通常必须使用 `__cdecl`。**

------

## 3. `__stdcall` 为什么不能很好地支持 `...`

例如：

```cpp
void __stdcall foo(const char* format, ...);
```

问题在于：

```text
callee foo
```

并不知道调用者到底压入了多少参数。

如果让 callee 清理：

```asm
ret ??? 
```

它需要知道 `???` 是多少。

但是：

```cpp
foo("%d", 10);
foo("%d %d", 10, 20);
foo("%d %d %d", 10, 20, 30);
```

每次参数数量都不同。

所以传统 x86 下：

```text
__cdecl    → 支持变参
__stdcall  → 参数数量固定
```

------

## 4. 你代码里的宏是什么意思？

你贴的：

```cpp
#define CALLBACK    __stdcall
#define WINAPI      __stdcall
#define WINAPIV     __cdecl
#define APIENTRY    WINAPI
#define APIPRIVATE  __stdcall
#define PASCAL      __stdcall
```

实际上 Windows API 中大量使用这些宏，是为了隐藏具体调用约定。

例如：

```cpp
WINAPI CreateThread(
    ...
);
```

展开以后相当于：

```cpp
__stdcall CreateThread(
    ...
);
```

而：

```cpp
WINAPIV wsprintf(
    ...
);
```

则相当于：

```cpp
__cdecl wsprintf(
    ...
);
```

原因就是 `wsprintf` 是变参函数。

------

## 5. `CALLBACK` 为什么经常是 `__stdcall`

例如 Windows 线程函数：

```cpp
DWORD WINAPI ThreadProc(
    LPVOID lpParameter
);
```

实际上：

```cpp
DWORD __stdcall ThreadProc(
    LPVOID lpParameter
);
```

窗口过程也是类似：

```cpp
LRESULT CALLBACK WndProc(
    HWND   hWnd,
    UINT   uMsg,
    WPARAM wParam,
    LPARAM lParam
);
```

就是：

```cpp
LRESULT __stdcall WndProc(...);
```

这里非常重要：

> **Windows 不仅规定了“你这个函数返回什么”，还规定了“Windows 调用你的函数时必须遵守什么调用约定”。**

例如 Windows 内部执行：

```cpp
WndProc(hwnd, WM_PAINT, ...);
```

系统假定你的 `WndProc` 是指定的 calling convention。

如果你自己声明成了不匹配的调用约定，在传统 x86 下可能直接导致栈损坏。

------

## 6. `__cdecl` 还有一个很重要的特点：链接符号

在 x86 MSVC 下，调用约定还会影响函数符号名。

例如：

```cpp
void __cdecl foo(int a);
```

可能生成类似：

```text
_foo
```

而：

```cpp
void __stdcall foo(int a);
```

可能生成：

```text
_foo@4
```

这里：

```text
@4
```

表示参数总共占 4 字节。

例如：

```cpp
void __stdcall foo(int a, int b);
```

两个 `int`：

```text
4 + 4 = 8 bytes
```

可能是：

```text
_foo@8
```

这也是为什么 Windows DLL 导出、链接时经常会看到：

```text
FunctionName@16
```

这种名字。

------

# 7. 那 x64 Windows 呢？

这是现代 Windows 开发中非常重要的一点。

如果你现在主要使用：

```text
Windows 10/11
x64
MSVC
```

那么 `__cdecl` 和 `__stdcall` 的实际机器级差异已经**大幅消失**。

Windows x64 使用统一的 ABI / calling convention。

例如：

```cpp
void __cdecl foo(int);
void __stdcall bar(int);
void __fastcall baz(int);
```

在 MSVC x64 下，这些关键字通常不会产生传统 x86 那种不同的调用序列。

也就是说：

```text
x86 Windows：

__cdecl    ≠ __stdcall
              ↑
        真正影响 ABI


x64 Windows：

__cdecl
__stdcall
__fastcall
    ↓
基本统一到 Windows x64 ABI
```

但这些关键字仍然存在，因为：

1. Windows 头文件需要兼容 x86。
2. 源代码需要跨 x86/x64。
3. DLL ABI / API 声明需要保持兼容。
4. 某些工具链仍然识别这些关键字。

------

## 8. 可以这样记

最简单的记忆方式：

```text
__cdecl
    caller 清理栈
    支持 ...
    C/C++ 默认常见

__stdcall
    callee 清理栈
    参数数量固定
    Windows API 大量使用
    CALLBACK / WINAPI 常见

__cdecl
    ↓
printf(...)

__stdcall
    ↓
Win32 API / Windows callback
```

而你看到：

```cpp
#define CALLBACK __stdcall
#define WINAPI   __stdcall
#define WINAPIV  __cdecl
```

其实就是 Windows SDK 在告诉编译器：

```text
普通 Windows API：
    按 __stdcall 规则调用

Windows API 的变参版本：
    按 __cdecl 规则调用
```

**因此从 ABI 的角度看，`__stdcall` / `__cdecl` 不是“函数类型上的修饰符”这么简单，而是函数调用双方必须共同遵守的 ABI 契约。** 尤其在 x86 下，如果函数指针的 calling convention 不匹配，调用结果可能直接导致栈破坏。