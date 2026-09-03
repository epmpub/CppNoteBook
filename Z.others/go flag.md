## Go 里的 `flag` 包

主要用于处理**命令行参数（command-line flags）**。

如果你从 C++ 的 `argc/argv` 来理解，可以把它看成是对 `argc/argv` 的一层封装。

最基本的使用方式是：

```go
package main

import (
    "flag"
    "fmt"
)

func main() {
    name := flag.String("name", "Andy", "user name")
    age := flag.Int("age", 18, "user age")
    verbose := flag.Bool("verbose", false, "enable verbose mode")

    flag.Parse()

    fmt.Println("name:", *name)
    fmt.Println("age:", *age)
    fmt.Println("verbose:", *verbose)
}
```

运行：

```powershell
go run main.go -name Bob -age 30 -verbose
```

输出：

```text
name: Bob
age: 30
verbose: true
```

### 1. `flag.String`

```go
name := flag.String("name", "Andy", "user name")
```

三个主要参数：

```text
flag.String(
    "name",     // 参数名
    "Andy",     // 默认值
    "user name" // 帮助说明
)
```

所以：

```powershell
program.exe
```

得到：

```go
*name == "Andy"
```

而：

```powershell
program.exe -name Bob
```

得到：

```go
*name == "Bob"
```

注意 `name` 是 `*string`：

```go
fmt.Println(*name)
```

------

### 2. 常用的几种 Flag 类型

`flag` 提供了很多类型。

```go
flag.String()
flag.Int()
flag.Int64()
flag.Uint()
flag.Bool()
flag.Float64()
flag.Duration()
```

例如：

```go
host := flag.String("host", "localhost", "server host")
port := flag.Int("port", 50051, "server port")
debug := flag.Bool("debug", false, "enable debug")
timeout := flag.Duration("timeout", 5*time.Second, "request timeout")
```

启动：

```powershell
client.exe `
    -host 192.168.1.100 `
    -port 50051 `
    -debug `
    -timeout 10s
```

最终：

```go
*host
*port
*debug
*timeout
```

分别是：

```text
192.168.1.100
50051
true
10s
```

------

### 3. `flag.Parse()` 非常重要

通常完整流程就是：

```text
定义 Flag
   ↓
flag.Parse()
   ↓
读取 Flag
```

例如：

```go
func main() {
    name := flag.String("name", "Andy", "user name")

    flag.Parse()

    fmt.Println(*name)
}
```

如果没有：

```go
flag.Parse()
```

命令行传入的参数不会被解析。

所以一般把：

```go
flag.Parse()
```

放在 `main()` 前面。

------

### 4. Flag 可以使用 `--`

Go `flag` 通常支持：

```powershell
program.exe -name Andy
```

也支持：

```powershell
program.exe --name Andy
```

所以这两个通常等价：

```text
-name Andy
--name Andy
```

------

### 5. Bool Flag 比较特殊

例如：

```go
debug := flag.Bool("debug", false, "enable debug")
```

默认：

```text
-debug = false
```

只要命令行出现：

```powershell
program.exe -debug
```

就是：

```text
-debug = true
```

也可以显式指定：

```powershell
program.exe -debug=true
```

或者：

```powershell
program.exe -debug=false
```

------

### 6. Flag 的默认值

例如：

```go
port := flag.Int("port", 50051, "server port")
```

不传：

```powershell
program.exe
```

就是：

```go
*port == 50051
```

传：

```powershell
program.exe -port 8080
```

就是：

```go
*port == 8080
```

这也是你之前 gRPC 示例中：

```go
addr = flag.String(
    "addr",
    "localhost:50051",
    "the address to connect to",
)
```

使用默认地址：

```text
localhost:50051
```

或者运行时覆盖：

```powershell
client.exe -addr 192.168.1.100:50051
```

------

### 7. `flag.Args()`：处理普通参数

这里是一个比较重要的区别。

假设：

```powershell
program.exe -name Andy file1.txt file2.txt
```

那么：

```go
name := flag.String("name", "", "name")

flag.Parse()

fmt.Println(*name)
fmt.Println(flag.Args())
```

得到：

```text
Andy
[file1.txt file2.txt]
```

也就是说：

```text
命令行
│
├── Flag
│    └── -name Andy
│
└── 普通参数
     ├── file1.txt
     └── file2.txt
```

`flag.Args()` 就是获取**没有被 Flag 消费掉的参数**。

------

### 8. `flag.NArg()` 和 `flag.Arg()`

例如：

```powershell
program.exe file1.txt file2.txt
```

可以：

```go
flag.Parse()

fmt.Println(flag.NArg())
fmt.Println(flag.Arg(0))
fmt.Println(flag.Arg(1))
```

结果：

```text
2
file1.txt
file2.txt
```

其中：

```go
flag.NArg()
```

表示剩余参数数量。

```go
flag.Arg(0)
```

表示第一个剩余参数。

------

### 9. `-h` / `-help`

`flag` 自动提供帮助功能。

例如：

```go
port := flag.Int("port", 50051, "server port")
name := flag.String("name", "Andy", "user name")

flag.Parse()
```

运行：

```powershell
program.exe -help
```

通常会显示：

```text
Usage of program.exe:
  -name string
        user name (default "Andy")
  -port int
        server port (default 50051)
```

所以你不需要自己实现：

```text
-help
-h
```

------

### 10. Flag 和函数参数的区别

你之前问：

> flags 是否类似参数列表？

更准确地说：

```text
函数参数：

foo(name, age)
     ↑     ↑
   参数   参数
```

而 Flag：

```text
program.exe -name Andy -age 30
             ↑         ↑
           Flag       Flag
```

它们处于不同层次：

```text
函数调用
    ↓
函数参数

操作系统启动程序
    ↓
命令行参数
    ↓
flag.Parse()
    ↓
Go 程序内部变量
```

所以：

```go
name := flag.String("name", "Andy", "user name")
```

不是给某个 Go 函数定义参数，而是在定义：

> **这个程序支持一个叫 `name` 的命令行选项。**

------

### 11. 结合你现在的 gRPC Client

典型的 gRPC 客户端：

```go
var (
    addr = flag.String(
        "addr",
        "localhost:50051",
        "the address to connect to",
    )

    name = flag.String(
        "name",
        "world",
        "Name to greet",
    )
)

func main() {
    flag.Parse()

    // 使用 *addr
    // 使用 *name

    ...
}
```

运行：

```powershell
client.exe
```

相当于：

```text
addr = localhost:50051
name = world
```

运行：

```powershell
client.exe -addr 192.168.1.100:50051 -name Andy
```

相当于：

```text
addr = 192.168.1.100:50051
name = Andy
```

所以对于你现在学习 Go/gRPC，可以把整个关系记成：

```text
┌─────────────────────────────┐
│     Command Line            │
│                             │
│ client.exe                  │
│   -addr 192.168.1.100:50051 │
│   -name Andy                │
└──────────────┬──────────────┘
               │
               ▼
          flag.Parse()
               │
       ┌───────┴────────┐
       ▼                ▼
    *addr             *name
       │                │
       ▼                ▼
 gRPC Server         RPC Request
 address             name = Andy
```

如果你熟悉 C/C++ 的 `argc/argv`，可以把 Go `flag` 看成：

**`argc/argv` + 参数定义 + 类型转换 + 默认值 + `--help` + 错误检查**。  