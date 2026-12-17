这个 Warning 的原因是：**你链接的** `libbenchmark` **库是 DEBUG 版本，而你的测试程序使用** `-O3 -DNDEBUG` **编译为 Release 版本。**

仅修改 `g++` 编译参数无法解决，需要重新安装 Release 版本的 Google Benchmark。

## **1. 卸载 Ubuntu APT 版本**2

```
sudo apt remove libbenchmark-dev
```

## **2. 从源码重新编译 Release 版本**

```
git clone https://github.com/google/benchmark.git
cd benchmark

cmake -S . -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DBENCHMARK_ENABLE_TESTING=OFF \
    -DBENCHMARK_ENABLE_GTEST_TESTS=OFF

cmake --build build -j$(nproc)

sudo cmake --install build
sudo ldconfig
```

关键参数：

```
-DCMAKE_BUILD_TYPE=Release
```

它确保 Google Benchmark 库本身以 Release 模式编译。

## **3. 重新编译你的程序**

```
g++ -O3 -DNDEBUG -std=c++23 main.cpp \
    -lbenchmark -lpthread -o main
```

运行：

```
./main
```

## **4. 检查实际链接的库**

如果仍然出现 Warning，检查动态链接路径：

```
ldd ./main | grep benchmark
```

查看系统中有哪些 benchmark 库：

```
ldconfig -p | grep benchmark
```

如果存在多个版本，可能是程序仍然链接到了旧的 DEBUG 库。

**建议：** Google Benchmark 本身也应该使用 Release 模式编译。基准测试程序和 Benchmark 库都使用 Release 构建，才能避免 DEBUG 构建对计时结果的干扰。