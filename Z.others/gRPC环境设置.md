### gRpc环境



如果你是在 Windows + Go 环境下，可以这样处理。

先安装：

```
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest
```

同时建议把 Protobuf 的 Go 插件也安装：

```
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
```

这样你最终应该有两个程序：

```

protoc-gen-go.exe
protoc-gen-go-grpc.exe
```

安装Protoc:

```powershell
winget install --id  Google.Protobuf
```

