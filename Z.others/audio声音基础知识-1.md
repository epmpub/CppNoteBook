有直接关系。对于你这个 PCM：

```text
channels  = 2
sampleRate = 44100
bits      = 16
pcmSize   = 2718908 bytes
frames    = 679727
```

核心公式是：

```text
frameSize = channels × bits / 8
```

你的情况：

```text
frameSize = 2 × 16 / 8
          = 4 bytes
```

也就是说：

```text
1 frame = 4 bytes
```

因为一个 frame 同时包含：

```text
Frame N
├── Left  : 16 bit = 2 bytes
└── Right : 16 bit = 2 bytes
```

所以：

```text
pcmSize / frameSize
= 2718908 / 4
= 679727 frames
```

正好就是你的：

```text
679727 frames
```

所以两者关系可以记成：

```text
frames = pcmSize / (channels × bitsPerSample / 8)
```

反过来：

```text
pcmSize = frames × channels × bitsPerSample / 8
```

代入你的数据：

```text
pcmSize
= 679727 × 2 × 16 / 8
= 2718908 bytes
```

### 和 sampleRate 的关系

这三个概念最好分开：

```text
pcmSize
    ↓
frames
    ↓
sampleRate
    ↓
duration
```

你的数据：

```text
PCM Size = 2,718,908 bytes
     │
     │ ÷ 4 bytes/frame
     ▼
679,727 frames
     │
     │ ÷ 44,100 frames/sec
     ▼
15.4133 seconds
```

所以：

```text
pcmSize    = 2,718,908 bytes
frames     = 679,727
sampleRate = 44,100 frames/s
duration   ≈ 15.4133 s
```

这里特别要注意：**`sampleRate` 和 `pcmSize` 没有直接决定关系。**

例如同样是：

```text
679727 frames
```

如果：

```text
sampleRate = 44100
```

播放约：

```text
15.4133 s
```

如果：

```text
sampleRate = 48000
```

则播放约：

```text
14.1610 s
```

但是 PCM 数据大小仍然是：

```text
679727 × 4
= 2718908 bytes
```

因为 PCM 大小由：

```text
frames × channels × bytesPerSample
```

决定。

而播放时长由：

```text
frames / sampleRate
```

决定。

这对你后面做 `play_at()` 非常重要：

```text
PCM:
frame 0
frame 1
frame 2
...
frame 679726

        ↓

Clock:

T
T + 1/44100
T + 2/44100
...
T + 679726/44100
```

因此 **`frameIndex` 是连接 PCM 和 Clock 的那个关键变量**。