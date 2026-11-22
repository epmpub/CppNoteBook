remember



因为 **Composable 会反复执行（recomposition）**。如果不使用 `remember`，每次重组都会重新创建一个 `Channel`，导致你的 `send` 和 `receive` 可能操作的不是同一个 Channel。

你现在这样写：

```kotlin
val channel = remember {
    Channel<Int>()
}
```

核心作用就是：

> 第一次进入 Composition 时创建 Channel；之后发生 recomposition 时继续使用原来的 Channel。

可以把它理解成：

```text
第一次执行 MyChannel()
        │
        ├── 创建 Channel A
        │
        └── remember 保存 Channel A

Button 点击
        │
        ▼
counter 改变
        │
        ▼
触发 recomposition
        │
        ▼
再次执行 MyChannel()
        │
        └── remember → 返回 Channel A
```

所以整个过程中都是：

```text
send() ──────→ Channel A ──────→ receive()
```

### 如果去掉 `remember`

变成：

```kotlin
val channel = Channel<Int>()
```

第一次执行：

```text
MyChannel()
   ↓
Channel A
   ↓
LaunchedEffect
   ↓
等待 Channel A
```

点击按钮：

```text
counter++
   ↓
触发 recomposition
   ↓
MyChannel() 再次执行
   ↓
创建 Channel B
```

然后你的 Button 里的：

```kotlin
channel.send(counter)
```

可能已经是在：

```text
Channel B
```

发送。

但是之前的：

```kotlin
LaunchedEffect(Unit) {
    for (value in channel) {
        message = value
    }
}
```

仍然在等待：

```text
Channel A
```

于是就可能出现：

```text
                 Channel A
                    ↑
                    │
              LaunchedEffect
                    │
                    │ 等待
                    │
                    X

Button
   │
   ▼
Channel B
   │
   └── send(1)
```

**消息就“发丢”了。**

### 为什么 `counter` 也需要 remember？

你这里：

```kotlin
var counter by remember {
    mutableIntStateOf(0)
}
```

也是同样的原因。

如果写：

```kotlin
var counter = 0
```

那么：

```text
第一次执行
counter = 0

点击
counter++
counter = 1

状态改变 → recomposition

再次执行
counter = 0   ← 又初始化了
```

所以需要：

```kotlin
remember { mutableIntStateOf(0) }
```

让 Compose 保存这个 State。

### `message` 也是一样

```kotlin
var message by remember {
    mutableStateOf(0)
}
```

因为 `LaunchedEffect` 收到消息后：

```kotlin
message = value
```

会触发 UI 更新。

所以你这个完整代码实际上有三个需要跨 recomposition 保持的东西：

```text
remember
├── counter
│     └── UI 当前计数
│
├── channel
│     └── 消息通道对象
│
└── message
      └── UI 当前收到的消息
```

不过它们为什么需要 `remember`，原因略有区别：

```text
counter
    → 状态需要保存

message
    → 状态需要保存

channel
    → 对象实例需要保持不变
```

这是 Compose 中一个非常重要的概念：

> **Composable 函数不是“只执行一次的初始化函数”，而是可以被反复执行的 UI 描述函数。**

因此，不应该在 Composable 里面随意写：

```kotlin
val channel = Channel<Int>()
val list = mutableListOf<Int>()
val object = SomeObject()
```

如果这个对象需要在 recomposition 之间保持同一个实例，通常需要考虑：

```kotlin
remember { ... }
```

所以你的代码：

```kotlin
val channel = remember {
    Channel<Int>()
}
```

可以直接理解成：

> **这个 Channel 属于当前 Composition，我需要它在 recomposition 过程中保持同一个实例。**

另外，你这个例子已经很接近实际 Android 开发了。下一步你可以继续理解一个很重要的问题：**为什么 Channel 放到 ViewModel 以后，通常就不需要在 Composable 里 `remember { Channel() }` 了。**这正好能把 `remember` 和 `ViewModel` 的职责区分开。

```kotlin
@Composable
fun MyChannel() {
    val scope = rememberCoroutineScope()
    var counter by remember { mutableIntStateOf(0) }


    val channel = remember {
        Channel<Int>()
    }

    var message by remember {
        mutableStateOf(0)
    }

    LaunchedEffect(Unit) {
        for (value in channel) {
            message = value
        }
    }


    Column {
        Button(
            onClick = {
                scope.launch {
                    counter ++
                    channel.send(counter)
                }
            }
        ) {
            Text("Send")
        }

        Text("Received: $message")
    }
}
```

