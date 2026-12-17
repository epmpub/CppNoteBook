在 Ubuntu 26.04 上安装 GCC 16.2，建议先检查 Ubuntu 官方 APT 源是否已经提供对应版本。

需要注意：`gcc-16` 和 `gcc-16.2` 不是同一个包名。通常通过 `gcc-16` 安装，具体小版本由软件仓库决定。

**结论：Ubuntu 26.04 LTS 目前的官方仓库没有提供 GCC 16.2.0，而是提供 GCC 16 的开发快照。** GCC 16.2.0 已经正式发布，但不要将 Ubuntu 26.10 的软件源直接混入 26.04。

Package Search Results -- gcc-16+2



## **1. 先检查当前仓库**

```
sudo apt update

apt-cache policy gcc-16 g++-16
```

如果只是需要 GCC 16：

```
sudo apt install gcc-16 g++-16

gcc-16 --version
g++-16 --version
```

## **2. 安装精确版本 GCC 16.2.0（推荐）**

如果你明确需要 GCC 16.2.0，可以从 GCC 官方源码编译，安装到独立目录，不覆盖系统 GCC。

首先安装依赖：

```
sudo apt install -y \
    build-essential \
    wget \
    flex \
    bison \
    texinfo \
    libgmp-dev \
    libmpfr-dev \
    libmpc-dev \
    libisl-dev
```

下载 GCC 16.2.0：

```
cd /tmp

wget https://ftp.gnu.org/gnu/gcc/gcc-16.2.0/gcc-16.2.0.tar.xz

tar -xf gcc-16.2.0.tar.xz
```

创建独立构建目录：

```
mkdir -p /tmp/gcc-build
cd /tmp/gcc-build
```

配置：

```
../gcc-16.2.0/configure \
    --prefix=/opt/gcc-16.2 \
    --enable-languages=c,c++ \
    --disable-multilib \
    --enable-checking=release
```

编译：

```
make -j$(nproc)
```

安装：

```
sudo make install
```

## **3. 配置环境变量**

```
echo 'export PATH=/opt/gcc-16.2/bin:$PATH' >> ~/.bashrc

source ~/.bashrc
```

验证：

```
gcc --version
g++ --version
```

预期：

```
gcc (GCC) 16.2.0
g++ (GCC) 16.2.0
```

## **4. 测试 C++23 / C++26**

```
#include <print>

int main()
{
    std::println("GCC version: {}", __VERSION__);
}
```

编译：

```
g++ -std=c++23 -O2 main.cpp -o main
./main
```

也可以测试：

```
g++ -std=c++26 -O2 main.cpp -o main
```

注意：C++26 的支持程度取决于 GCC 16.2 对具体语言特性的实现情况。

参考资料：

- [GCC 官方网站及版本信息](https://gcc.gnu.org/?utm_source=chatgpt.com)
- [GCC 编译依赖](https://gcc.gnu.org/install/prerequisites.html?utm_source=chatgpt.com)
- [GCC Configure 文档](https://gcc.gnu.org/install/configure.html?utm_source=chatgpt.com)
- [GCC Build 文档](https://gcc.gnu.org/install/build.html?utm_source=chatgpt.com)

**我的建议：** 保留 Ubuntu 自带 GCC，将 GCC 16.2 安装到 `/opt/gcc-16.2`。这样可以在同一台机器上维护多个 GCC 版本，方便测试 C++23、C++26，以及 Boost 等 C++ 库的兼容性。