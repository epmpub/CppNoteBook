这个错误说明 **Termux 里没有 `sshd` 对应的 `termux-services` 服务目录**。`sv-enable` 本身没有问题，通常是 `termux-services` 没有正确初始化，或者 `openssh` 没有提供对应的 service 脚本。

先检查：

```bash
pkg install termux-services openssh
```

然后重新启动 Termux，或者手动启动 `termux-services`：

```bash
source $PREFIX/etc/profile.d/start-services.sh
```

检查服务目录：

```bash
ls -la $PREFIX/var/service/
```

正常情况下应该能看到：

```text
sshd
```

然后：

```bash
sv-enable sshd
sv status sshd
```

如果仍然没有 `sshd` 目录，可以手动创建：

```bash
mkdir -p $PREFIX/var/service/sshd
```

创建 `run`：

```bash
cat > $PREFIX/var/service/sshd/run <<'EOF'
#!/data/data/com.termux/files/usr/bin/sh
exec sshd -D
EOF

chmod +x $PREFIX/var/service/sshd/run
```

然后：

```bash
sv-enable sshd
sv status sshd
```

不过，对于 Termux，建议先确认你安装的 `openssh` 是否已经带 service 脚本：

```bash
find $PREFIX -path '*service*' -o -name 'sshd'
```

以及：

```bash
ls -la $PREFIX/var/service
ls -la $PREFIX/etc/sv
```

### 更简单的方案：Termux:Boot

如果你的真正需求是：

> **Android 开机后自动启动 Termux SSH Server**

那么 `termux-services + sv-enable` 并不是唯一方案。可以使用 **Termux:Boot**，开机时直接执行：

```bash
sshd
```

例如创建：

```text
~/.termux/boot/start-sshd
```

内容：

```bash
#!/data/data/com.termux/files/usr/bin/sh

sshd
```

然后：

```bash
chmod +x ~/.termux/boot/start-sshd
```

这样 Android 启动后，Termux:Boot 会执行这个脚本。

如果你只是想让 **Termux 的 sshd 长期运行并在 Android 重启后自动起来**，我更建议使用 **Termux:Boot + sshd**；如果你还需要管理多个后台服务，再使用 `termux-services`。