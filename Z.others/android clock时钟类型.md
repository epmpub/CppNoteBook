时钟类型区别:

```
Sync android monotonic time
```

但从你当前的 Go server：

```
t2 := time.Now().UnixNano()
t3 := time.Now().UnixNano()
```

以及 Android 端之前的实现来看，你现在同步的实际上是：

```
CLOCK_REALTIME
```

而不是：

```
CLOCK_MONOTONIC
```

这两者用途不同：

```
CLOCK_REALTIME
    ↓
Unix wall clock
    ↓
可以和 Go time.Now().UnixNano() 比较


CLOCK_MONOTONIC
    ↓
设备启动后的单调时间
    ↓
适合测量 duration / 音频调度
    ↓
不能直接和另一台机器的 CLOCK_MONOTONIC 比较
```

所以你现在实际上已经完成了第一步：

```
Android CLOCK_REALTIME
          ↕
       UDP/NTP
          ↕
Go CLOCK_REALTIME
```

下一步如果目标是你之前说的**两台 Android 手机同步播放 AAudio 音频**，应该进一步建立：