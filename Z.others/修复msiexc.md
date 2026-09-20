> **Windows 无法打开此类型的文件 (.msi)**

这通常说明 **`.msi` 文件关联被破坏**，或者 Windows Installer 注册/服务出现问题。

建议按下面顺序处理。

### 1. 先直接测试 MSI 是否能运行

不要双击，打开 **CMD（管理员）**：

```cmd
msiexec /i "C:\你的路径\MyService.msi"
```

例如：

```cmd
msiexec /i "C:\Users\Andy\Desktop\SysmonInstaller.msi"
```

如果这样能够启动安装程序，那么基本可以确定：

> MSI 本身没问题，是 `.msi` 的文件关联有问题。

------

### 2. 重新注册 Windows Installer

管理员 CMD 执行：

```cmd
msiexec /unregister
msiexec /regserver
```

然后重启 Windows。

这是我最建议先做的一步。

------

### 3. 检查 Windows Installer 服务

管理员 CMD：

```cmd
sc query msiserver
```

正常情况下应该看到：

```text
STATE              : 1  STOPPED
```

这里 **STOPPED 不代表有问题**，Windows Installer 默认并不需要一直运行。

可以测试启动：

```cmd
net start msiserver
```

如果成功：

```text
Windows Installer 服务正在启动...
Windows Installer 服务已经启动成功。
```

然后再双击 MSI。

也可以 PowerShell：

```powershell
Get-Service msiserver
```

如果服务被禁用了：

```powershell
Set-Service msiserver -StartupType Manual
```

然后：

```powershell
Start-Service msiserver
```

Windows Installer 正常情况下建议是 `Manual`，不需要设置成 `Automatic`。

------

### 4. 检查 `.msi` 文件关联

管理员 CMD 执行：

```cmd
assoc .msi
```

正常应该类似：

```text
.msi=Msi.Package
```

然后：

```cmd
ftype Msi.Package
```

正常应该类似：

```text
Msi.Package=%SystemRoot%\System32\msiexec.exe /i "%1" %*
```

如果：

```cmd
assoc .msi
```

没有结果，执行：

```cmd
assoc .msi=Msi.Package
```

然后检查：

```cmd
ftype Msi.Package
```

如果没有结果，可以设置：

```cmd
ftype Msi.Package="%SystemRoot%\System32\msiexec.exe" /i "%1" %*
```

然后：

```cmd
assoc .msi=Msi.Package
```

再尝试双击 MSI。

------

### 5. 用注册表确认 MSI 关联

可以检查：

```cmd
reg query "HKCR\.msi"
```

正常应该能看到：

```text
HKEY_CLASSES_ROOT\.msi
    (Default)    REG_SZ    Msi.Package
```

再检查：

```cmd
reg query "HKCR\Msi.Package\shell\open\command"
```

应该存在类似：

```text
(Default)    REG_EXPAND_SZ    %SystemRoot%\System32\msiexec.exe /i "%1" %*
```

如果这里完全不存在，说明 MSI 的 Shell Association 确实被破坏了。

------

### 6. 如果 `msiexec /i xxx.msi` 也失败

这时候就不是 `.msi` 文件关联的问题了。

先检查：

```cmd
where msiexec
```

正常应该得到：

```text
C:\Windows\System32\msiexec.exe
```

以及：

```cmd
C:\Windows\System32\msiexec.exe /?
```

如果能够显示 Windows Installer 的帮助信息，说明 `msiexec.exe` 本身存在。

然后执行系统文件检查：

```cmd
sfc /scannow
```

完成后：

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
```

然后重新：

```cmd
msiexec /unregister
msiexec /regserver
```

最后重启。

------

### 7. 还要注意一个问题：你刚刚自己用 WiX 生成的 MSI

如果这是你刚才制作的 WiX MSI，我建议**先不要修改 Windows 10**。

直接执行：

```cmd
msiexec /i "你的MSI路径"
```

如果出现安装界面，那么：

```text
WiX MSI       OK
Windows Installer  OK
MSI 文件关联   有问题
```

如果 `msiexec /i` 本身报错，则需要检查你生成的 MSI。

尤其可以运行：

```cmd
msiexec /i "MyService.msi" /l*v "C:\Temp\msi.log"
```

然后查看：

```text
C:\Temp\msi.log
```

这个日志对于你现在这个 **WiX + Sysmon CustomAction** 的项目非常有价值，因为它可以直接看到：

```text
InstallFiles
    ↓
CustomAction
    ↓
Sysmon.exe -i -accepteula
```

到底在哪一步失败。

**建议你现在先执行这两个命令：**

```cmd
assoc .msi
ftype Msi.Package
```

把输出贴给我。如果输出正常，再执行：

```cmd
msiexec /i "你的MSI文件"
```

我可以继续判断到底是 **Windows 10 的 MSI 关联问题**，还是你这个 **WiX 生成的 MSI 本身有问题**。