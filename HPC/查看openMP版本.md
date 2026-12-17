GCC 提供了一个标准预定义宏：`_OPENMP`。可以通过它查看当前编译器启用 OpenMP 后所声明支持的规范版本。

## **1. 方法一：查看** `_OPENMP` **宏（推荐）**

在 Ubuntu 26 / GCC 环境中执行：

```
echo | g++ -fopenmp -dM -E -x c++ - | grep _OPENMP
```

例如输出：

```
#define _OPENMP 202111
```

其中 `202111` 对应 OpenMP 5.2。

常见版本对应关系：

| `_OPENMP` 数值 | OpenMP 版本         |
| -------------- | ------------------- |
| 201511         | 4.5                 |
| 201811         | 5.0                 |
| 201912         | 5.0（修订版本标识） |
| 202011         | 5.1                 |
| 202111         | 5.2                 |
| 202411         | 6.0                 |

注意：OpenMP 6.1 于 2026 年 10 月发布，但不能仅根据 `_OPENMP` 判断 GCC 是否实现了某些较新特性。

## **2. 方法二：在 C++ 程序中查询**

```
#include <iostream>

int main() {
#ifdef _OPENMP
    std::cout << "OpenMP version: " << _OPENMP << '\n';
#else
    std::cout << "OpenMP is not enabled\n";
#endif
}
```

编译：

```
g++ -std=c++23 -fopenmp main.cpp -o main
```

运行：

```
./main
```

## **3. 方法三：查看 GCC 对 OpenMP 规范的具体实现情况**

这一点非常重要。

`_OPENMP` 只提供规范版本标识，并不意味着 GCC 完整实现了该版本的所有功能。

GCC 官方提供了一个非常有价值的页面：

[GNU Offloading and Multi-Processing Project — OpenMP Implementation Status](https://gcc.gnu.org/projects/gomp/?utm_source=chatgpt.com)

该页面逐项列出了：

- OpenMP 5.0 的功能实现情况。
- OpenMP 5.1 的功能实现情况。
- OpenMP 5.2 的功能实现情况。
- OpenMP 6.0 的功能实现情况。
- OpenMP 6.1 的功能实现情况。

截至目前，官方状态页面显示：

| GCC 版本 | OpenMP 支持情况                |
| -------- | ------------------------------ |
| GCC 14   | 大量 OpenMP 5.x 特性，部分 6.0 |
| GCC 15   | 继续增加 5.1、6.0 特性         |
| GCC 16   | 继续完善 5.2、6.0 和部分 6.1   |
| GCC 17   | 继续增加 6.0、6.1 特性         |

特别注意：GCC 官方目前仍将大部分 OpenMP 实现描述为 OpenMP 5.2，部分较新版本的功能已经提前实现。

GNU Project+1



## **4. 另外一个实用方法：查看 OpenMP Runtime 环境**

OpenMP 提供了 `omp_display_env()`：

```
#include <omp.h>

int main() {
    omp_display_env(1);
}
```

编译：

```
g++ -fopenmp main.cpp -o main
```

输出中会包含：

```
OPENMP DISPLAY ENVIRONMENT BEGIN
 _OPENMP = '202111'
 ...
OPENMP DISPLAY ENVIRONMENT END
```

它还能显示 OpenMP 运行时环境变量，例如线程数量、线程绑定策略等。

gcc.gnu.org



**我的建议：** 你学习 OpenMP 时，最好采用以下方式：

1. 使用 `_OPENMP` 确认编译器声明的规范版本。
2. 使用 GCC 官方 Implementation Status 页面确认具体功能是否实现。
3. 对于 OpenMP 6.0 / 6.1 的新功能，单独编写最小 C++ 测试程序验证。

因为 HPC 编程中，**支持某个 OpenMP 规范版本，不等于支持该规范中的全部功能。** 这一点对 GCC、Clang 和 Intel 编译器都值得注意。