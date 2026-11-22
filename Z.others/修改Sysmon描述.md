## Changing the Sysmon.exe Service Description

The Sysmon service description is stored in the Windows registry and can be changed a few ways:

------

### Method 2: Edit the Registry Directly

The description lives at:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Sysmon64
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\SysmonDrv
```

Under each key, edit the `Description` value (REG_SZ).

**Via `reg.exe`:**

```cmd
reg add "HKLM\SYSTEM\CurrentControlSet\Services\Sysmon64" /v Description /t REG_SZ /d "My Custom Description" /f
reg add "HKLM\SYSTEM\CurrentControlSet\Services\SysmonDrv" /v Description /t REG_SZ /d "My Custom Description" /f
```

------

