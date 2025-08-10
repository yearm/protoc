# protoc

## 概述​

提供预编译的 Protocol Buffers (protoc) 编译器及常用插件，支持多平台（Linux/macOS/Windows）和指定版本。

## ​目录结构​

```
├── protoc                  # 协议缓冲区编译器
│   └── [版本号]             # 如 3.4.0
│       ├── darwin/         # macOS 可执行文件
│       ├── linux/          # Linux 可执行文件
│       └── windows/        │ Windows 可执行文件 (.exe)
│
├── protoc-gen-doc          # 文档生成插件
├── protoc-gen-go           # Go 代码生成器
├── protoc-gen-go-grpc      # Go 版 gRPC 代码生成器
├── protoc-go-inject-tag    # Go 结构体标签注入工具
│
└── README.md               # 本说明文件
```

