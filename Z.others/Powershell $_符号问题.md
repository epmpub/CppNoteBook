Powershell $_符号问题

这里要特别纠正一个容易混淆的点：

```powershell
$r | Sort-Object -Property $_.priority
```

和：

```powershell
$r | Sort-Object -Property priority
```

**不是推荐的两种等价写法。**

### 1. 推荐：`-Property priority`

```powershell
$r | Sort-Object -Property priority
```

意思是：

> 对管道中的每个对象，取它的 `priority` 属性作为排序 Key。

例如：

```text
$r
 ↓
对象1 → priority = 3
对象2 → priority = 1
对象3 → priority = 2
 ↓
Sort-Object
 ↓
1, 2, 3
```

这里 `Sort-Object` 自己会遍历 `$r` 中的对象。

------

### 2. `-Property $_.priority` 是什么？

```powershell
$r | Sort-Object -Property $_.priority
```

这里的 `$_` **不是 `Sort-Object` 正在处理的对象**。

这是关键。

`$_` 只有在 ScriptBlock 等上下文中才具有“当前管道对象”的意义，例如：

```powershell
$r | ForEach-Object {
    $_.priority
}
```

或者：

```powershell
$r | Where-Object {
    $_.priority -gt 1
}
```

但是：

```powershell
Sort-Object -Property $_.priority
```

中的 `$_` 并不是 `Sort-Object` 用来逐个取属性的机制。

因此不要写这种形式。

------

### 3. 真正需要 `$_` 的写法

如果你的排序规则比较复杂，可以使用 ScriptBlock：

```powershell
$r | Sort-Object -Property { $_.priority }
```

这里才是正确使用 `$_`。

它表示：

```text
Sort-Object
    ↓
拿到对象 A
    ↓
执行 { $_.priority }
    ↓
得到 A.priority

拿到对象 B
    ↓
执行 { $_.priority }
    ↓
得到 B.priority
```

所以：

```powershell
$r | Sort-Object -Property priority
```

和：

```powershell
$r | Sort-Object -Property { $_.priority }
```

在这个例子中效果基本相同。

------

### 4. 为什么你之前的命令看起来也能工作？

你之前用了：

```powershell
$r | Sort-Object $_.priority
```

这容易产生误解。

PowerShell 的参数绑定和表达式求值机制会让这种写法在某些情况下看起来“能用”，但它不是你应该依赖的写法。

应该建立这个规则：

```text
简单属性排序：

Sort-Object priority


复杂表达式排序：

Sort-Object { $_.priority }


不要写：

Sort-Object $_.priority
```

例如：

```powershell
# priority 升序
$r | Sort-Object priority

# priority 降序
$r | Sort-Object priority -Descending

# 复杂排序
$r | Sort-Object { $_.priority * 10 }

# 按多个属性排序
$r | Sort-Object priority, name
```

最后一个特别重要：

```powershell
$r | Sort-Object priority
```

可以理解成 PowerShell 内部帮你做了类似：

```text
for each item in $r:
    sortingKey = item.priority
```

而：

```powershell
$r | Sort-Object { $_.priority }
```

则是你明确告诉 `Sort-Object`：

```text
对于每一个 item：
    执行这个表达式
    $_ = 当前 item
    返回 item.priority
```

所以 **`$_` 的真正价值是在 `{ ... }` ScriptBlock 里面，而不是简单的 `-Property priority` 后面。**