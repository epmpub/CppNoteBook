找到原因了,这也解释了为什么 `/bin/sh` 和 `/init` 都报 `-2 (ENOENT)`。

## 为什么会这样

`busybox --install -s` 创建软链接时,链接目标用的是 busybox 在宿主机上的**绝对路径**(来自 `/proc/self/exe`)。所以你的 `bin/sh` 实际是:

```
bin/sh -> /home/ubuntu/initramfs/bin/busybox
```

这个路径在宿主机上有效,但在 initramfs 里并不存在。内核执行 `/bin/sh` 时,顺着软链接找不到目标,就返回 ENOENT。文件"看起来在",实际是悬空链接。

可以这样确认:

```bash
ls -l ~/initramfs/bin/sh
```

## 修复:改成相对链接

```bash
cd ~/initramfs/bin
# 删掉旧的绝对路径链接(只删软链接,保留 busybox 本体)
find . -type l -delete

# 重新建立相对链接
for applet in $(./busybox --list); do
    ln -sf busybox "$applet"
done
```

再检查一下:

```bash
ls -l sh      # 应显示 sh -> busybox
```

如果还有 `sbin`、`usr/bin` 等目录,同样要处理。最稳妥的办法是在 busybox 源码目录执行 `make CONFIG_PREFIX=~/initramfs install`,它生成的就是相对链接(`/bin/sh -> busybox`,`/sbin/xxx -> ../bin/busybox`),不会有这个问题。

## 重新打包并启动

```bash
cd ~/initramfs
find . -print0 | cpio --null -ov --format=newc | gzip -9 > ../initramfs.cpio.gz
```

之后用 `rdinit=/init` 启动即可。





Busybox 要静态链接:

```shell
cd ~/initramfs

rm -f bin/*

cp ~/busybox-1.37.0/busybox bin/busybox


cd ~/initramfs

find . -print0 | \
cpio --null -ov --format=newc | \
gzip -9 > ~/initramfs.cpio.gz
```



```
qemu-system-x86_64 \
    -kernel ~/kernel-build/arch/x86/boot/bzImage \
    -initrd ~/initramfs.cpio.gz \
    -append "console=ttyS0" \
    -nographic
```

