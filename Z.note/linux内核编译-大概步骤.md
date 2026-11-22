可以。下面这套流程以 **Ubuntu 22.04/24.04 x86_64** 为例，目标非常明确：

```
Linux Kernel 源码
    ↓
make defconfig
    ↓
编译 bzImage
    ↓
BusyBox
    ↓
制作 initramfs
    ↓
QEMU
    ↓
自己编译的 Linux Kernel
    ↓
/init
    ↓
BusyBox /bin/sh
    ↓
/ #
```

先不要引入 VMware、磁盘、网络等复杂因素。这个版本只验证 **Kernel 能否独立启动到 Shell**。

### 1. 安装工具

```
sudo apt update

sudo apt install -y \
    build-essential \
    bc \
    bison \
    flex \
    libelf-dev \
    libssl-dev \
    libncurses-dev \
    dwarves \
    cpio \
    gzip \
    wget \
    qemu-system-x86
```

检查：

```
gcc --version
make --version
qemu-system-x86_64 --version
```

### 2. 下载 Linux Kernel

这里使用一个明确的版本，例如 Linux 6.17：

```
cd ~
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.17.tar.xz

tar -xf linux-6.17.tar.xz
cd linux-6.17
```

确认：

```
make kernelversion
```

应该得到：

```
6.17
```

### 3. 创建一个独立的构建目录

建议不要把 `.o`、`.config` 等东西全部放在源码目录。

```
mkdir -p ~/kernel-build
```

然后：

```
make O=~/kernel-build defconfig
```

这里的：

```
O=~/kernel-build
```

意味着：

```
~/linux-6.17/          ← Kernel 源码
~/kernel-build/        ← 编译结果
```

检查：

```
ls ~/kernel-build/.config
```

### 4. 看一下 Kernel 配置

可以：

```
make O=~/kernel-build menuconfig
```

第一次其实不需要修改任何东西，直接：

```
Exit
→ Yes
```

`defconfig` 已经给我们提供了一个可以用于 x86_64 的基础配置。

### 5. 编译 Kernel

```
make -j$(nproc) O=~/kernel-build
```

编译时间取决于 CPU。

完成后：

```
ls -lh ~/kernel-build/arch/x86/boot/bzImage
```

你应该看到类似：

```
-rw-r--r-- ... bzImage
```

这就是我们要交给 QEMU 的 Kernel。

可以检查：

```
file ~/kernel-build/arch/x86/boot/bzImage
```

------

## 6. 编译 BusyBox

Kernel 启动之后还需要一个用户空间。

我们使用 BusyBox，因为它可以把很多 Unix 工具集中到一个很小的可执行文件里。

回到 home：

```
cd ~
```

下载 BusyBox：

```
wget https://busybox.net/downloads/busybox-1.37.0.tar.bz2
tar -xf busybox-1.37.0.tar.bz2

cd busybox-1.37.0
```

配置：

```
make defconfig
```

然后：

```
make -j$(nproc)
```

检查：

```
file busybox
```

我们希望看到类似：

```
ELF 64-bit LSB executable, x86-64
```

### 7. 制作 root filesystem

建立目录：

```
mkdir -p ~/initramfs/{bin,sbin,etc,proc,sys,dev,tmp}
```

复制 BusyBox：

```
cp busybox ~/initramfs/bin/
```

BusyBox 支持通过 symlink 提供：

```
/bin/sh
/bin/ls
/bin/cat
/bin/mount
...
```

执行：

```
cd ~/initramfs
bin/busybox --install -s bin
```

现在：

```
ls -l bin
```

应该能看到：

```
sh -> busybox
ls -> busybox
cat -> busybox
mount -> busybox
...
```

### 8. 创建 `/init`

这是整个实验非常关键的一步。

```
cat > ~/initramfs/init <<'EOF'
#!/bin/sh

mount -t devtmpfs devtmpfs /dev
mount -t proc proc /proc
mount -t sysfs sysfs /sys

echo
echo "================================"
echo " Hello from my Linux Kernel!"
echo "================================"
echo

echo "Kernel:"
uname -a

echo
echo "Available commands:"
echo "  ls"
echo "  cat"
echo "  ps"
echo "  mount"
echo

exec /bin/sh
EOF
```

然后：

```
chmod +x ~/initramfs/init
```

此时 filesystem：

```
~/initramfs/
├── bin/
│   ├── busybox
│   ├── sh -> busybox
│   ├── ls -> busybox
│   ├── cat -> busybox
│   └── ...
├── dev/
├── etc/
├── proc/
├── sys/
├── tmp/
└── init
```

### 9. 制作 initramfs

进入目录：

```
cd ~/initramfs
```

执行：

```
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ~/initramfs.cpio.gz
```

检查：

```
ls -lh ~/initramfs.cpio.gz
```

------

# 10. 第一次启动自己的 Kernel

现在我们已经拥有：

```
~/kernel-build/arch/x86/boot/bzImage
~/initramfs.cpio.gz
```

执行：

```
qemu-system-x86_64 \
    -kernel ~/kernel-build/arch/x86/boot/bzImage \
    -initrd ~/initramfs.cpio.gz \
    -append "console=ttyS0" \
    -nographic
```

如果一切正常，你会看到大量 Kernel 启动信息，最后类似：

```
Linux version 6.17 ...
...
================================
 Hello from my Linux Kernel!
================================

Kernel:
Linux ... x86_64 ...

Available commands:
  ls
  cat
  ps
  mount

/ #
```

现在这个：

```
/ #
```

非常重要。

**你现在已经进入了自己编译的 Linux Kernel 所运行的用户空间。**

可以测试：

```
ls
cat /proc/cpuinfo
cat /proc/meminfo
ps
mount
```

例如：

```
/ # ps
PID   USER     COMMAND
    1 0        init
   ...
```

这里的 `PID 1` 就是我们自己写的：

```
/init
```

------

# 11. 这套系统实际上发生了什么？

你刚才执行：

```
qemu-system-x86_64 \
    -kernel bzImage \
    -initrd initramfs.cpio.gz
```

实际上建立了这样一个完整链路：

```
                    QEMU
                     │
                     ▼
             x86_64 virtual CPU
                     │
                     ▼
              bzImage
                     │
                     ▼
        Linux Kernel initialization
                     │
                     ▼
              unpack initramfs
                     │
                     ▼
                  /init
                     │
                     ▼
               BusyBox
                     │
                     ▼
                /bin/sh
                     │
                     ▼
                   / #
```

所以你之前问的：

> Linux kernel 有大量代码，最终都要编译成二进制文件才能加载运行吗？

现在可以实际观察这个过程了。

例如：

```
kernel source
     │
     ├── kernel/
     ├── mm/
     ├── fs/
     ├── net/
     ├── drivers/
     └── arch/x86/
             │
             ▼
           *.o
             │
             ▼
          vmlinux
             │
             ▼
          bzImage
             │
             ▼
           QEMU
             │
             ▼
         CPU executes
```

------

# 12. 你现在可以开始修改 Kernel 了

例如：

```
cd ~/linux-6.17
```

找到：

```
init/main.c
```

里面有非常重要的：

```
start_kernel()
```

你可以搜索：

```
grep -n "start_kernel" init/main.c
```

这就是 Linux Kernel 非常核心的启动入口之一。

你可以在里面增加：

```
pr_info("===== MY KERNEL STARTING =====\n");
```

然后重新编译：

```
make -j$(nproc) O=~/kernel-build
```

再次：

```
qemu-system-x86_64 \
    -kernel ~/kernel-build/arch/x86/boot/bzImage \
    -initrd ~/initramfs.cpio.gz \
    -append "console=ttyS0" \
    -nographic
```

你就会在 QEMU 的启动日志里看到自己的：

```
===== MY KERNEL STARTING =====
```

这时候你已经进入了一个非常有价值的 Linux Kernel 学习循环：

```
修改 C 代码
    ↓
重新编译
    ↓
bzImage
    ↓
QEMU
    ↓
观察 printk
    ↓
理解 Kernel 源码
    ↓
继续修改
```

而且这个循环**完全不需要 VMware，也不需要实体 Linux 机器**。

下一步最值得做的是把这个实验升级成：

```
Linux Kernel
   ↓
QEMU
   ↓
GDB
   ↓
在 start_kernel() 设置断点
   ↓
单步执行 Linux Kernel
```

这样你就可以真正用类似调试普通 C/C++ 程序的方式，进入 `start_kernel()`、`rest_init()`、`kernel_init()`、`sched_init()`、`mm_init()` 等内核启动路径。