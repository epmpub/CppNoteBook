可以直接修改 `ScheduledTask` 的 Trigger 的 `Repetition.Interval`，然后通过 `Set-ScheduledTask` 写回。

如果你的目标是：**确保 `inventory` 每 30 分钟执行一次**，可以这样写：

```powershell
$TaskName = "inventory"
$Interval = "PT30M"

$Task = Get-ScheduledTask -TaskName $TaskName

$CurrentInterval = $Task.Triggers.Repetition.Interval

if ($CurrentInterval -eq $Interval) {
    Write-Host "RepetitionInterval is already $Interval. Skip..."
}
else {
    Write-Host "Changing RepetitionInterval from '$CurrentInterval' to '$Interval'..."

    foreach ($Trigger in $Task.Triggers) {
        $Trigger.Repetition.Interval = $Interval
    }

    Set-ScheduledTask -TaskName $TaskName -Trigger $Task.Triggers

    Write-Host "Updated."
}
```

不过这里有一个细节：`Repetition.Interval` 是 ISO 8601 duration，例如：

```text
PT30M    # 30 分钟
PT1H     # 1 小时
PT2H     # 2 小时
PT15M    # 15 分钟
```

你原来的代码：

```powershell
$Interval = ((Get-ScheduledTask -TaskName "inventory").Triggers |
    Select-Object @{
        Name = "RepetitionInterval"
        Expression = { $_.Repetition.Interval }
    }).RepetitionInterval
```

其实可以简化为：

```powershell
$Interval = (Get-ScheduledTask -TaskName "inventory").Triggers.Repetition.Interval
```

所以完整版本我更推荐：

```powershell
$TaskName = "inventory"
$TargetInterval = "PT30M"

$Task = Get-ScheduledTask -TaskName $TaskName
$Interval = $Task.Triggers.Repetition.Interval

if ($Interval -eq $TargetInterval) {
    Write-Host "Task '$TaskName' interval is already 30 minutes. Skip..."
}
else {
    Write-Host "Change interval: $Interval -> $TargetInterval"

    foreach ($Trigger in $Task.Triggers) {
        $Trigger.Repetition.Interval = $TargetInterval
    }

    Set-ScheduledTask `
        -TaskName $TaskName `
        -Trigger $Task.Triggers

    Write-Host "Task '$TaskName' updated."
}
```

如果 `inventory` **只有一个 Trigger**，甚至可以写得更直接：

```powershell
$Task = Get-ScheduledTask -TaskName "inventory"
$Trigger = $Task.Triggers[0]

if ($Trigger.Repetition.Interval -ne "PT30M") {
    $Trigger.Repetition.Interval = "PT30M"

    Set-ScheduledTask `
        -TaskName "inventory" `
        -Trigger $Trigger
}
```

我更推荐最后这种，尤其适合你这种运维脚本。需要注意的是：如果这个任务有多个 Trigger，应该使用前面的 `foreach` 版本，否则可能只修改第一个 Trigger。