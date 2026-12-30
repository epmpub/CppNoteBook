查看 CPU 温度

```

sudo apt update
sudo apt install lm-sensors
```

```
sensors
```

Intel CPU 通常会显示类似：

```
coretemp-isa-0000
Adapter: ISA adapter
Package id 0:  +45.0°C
Core 0:        +42.0°C
Core 1:        +43.0°C
Core 2:        +41.0°C
Core 3:        +44.0°C
```

主要关注：

| 传感器       | 含义             |
| ------------ | ---------------- |
| Package id 0 | CPU 整体封装温度 |
| Core 0       | CPU 核心 0 温度  |
| Core 1       | CPU 核心 1 温度  |
| Core n       | 其他核心温度     |

### **4. 实时监控温度**

每秒刷新一次：

```
watch -n 1 sensors
```