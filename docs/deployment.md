# 部署指南

## 部署边界

本仓库构建两个命令行端点：

- `rpc_server`：提供 gRPC 服务，并把 AI 查询转发到 A2A Orchestrator。
- `rpc_client`：连接 `rpc_server` 的交互式客户端。

部署方需要另行提供与 A2A 兼容的 Orchestrator/Agent 运行时；使用 MCP 时还需提供 MCP Server。本仓库不包含这些外部进程。

## 构建

Ubuntu/Debian：

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake pkg-config \
  libgrpc++-dev libprotobuf-dev protobuf-compiler protobuf-compiler-grpc \
  libcurl4-openssl-dev libjsoncpp-dev nlohmann-json3-dev uuid-dev \
  libgtest-dev rapidcheck-dev

cmake -S . -B build -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
ctest --test-dir build --output-on-failure
```

生产镜像可使用 `-DBUILD_TESTING=OFF` 跳过测试目标，但发布前必须在启用测试的构建中通过 CTest。

## 配置

RPC Server 支持以下环境变量：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `RPC_SERVER_PORT` | `50051` | gRPC 监听端口 |
| `ORCHESTRATOR_URL` | `http://localhost:5000` | 外部 A2A Orchestrator 地址 |

RPC Client 支持：

| 变量 | 默认值 | 说明 |
| --- | --- | --- |
| `RPC_SERVER_ADDRESS` | `localhost:50051` | RPC Server 地址 |

可选 AI/RAG 功能使用：

| 变量 | 说明 |
| --- | --- |
| `QWEN_API_KEY` | Qwen 模型访问凭据 |
| `DASHSCOPE_API_KEY` | Embedding 服务访问凭据 |

所有凭据应由部署平台的 Secret 管理功能注入，不能写入镜像、仓库、服务文件或日志。

## 启动

先确认外部 A2A Orchestrator 可访问，再启动服务端：

```bash
./build/server/rpc_server \
  --port 50051 \
  --orchestrator http://orchestrator.internal:5000 \
  --timeout 60
```

连接客户端：

```bash
./build/client/rpc_client rpc.internal:50051
```

使用 `--help` 查看参数。建议由 systemd、容器编排平台或同类进程管理器负责重启、资源限制和日志收集。

## 健康与安全

- 仅向可信网络暴露 gRPC 与 Orchestrator 端点。
- 在生产入口前配置 TLS、身份认证和速率限制。
- 不记录请求中的凭据或敏感上下文。
- 对 A2A 与 MCP 外部依赖设置明确超时。
- 发布前执行完整 CTest 与仓库敏感信息扫描。

## 故障定位

| 现象 | 检查项 |
| --- | --- |
| 客户端无法连接 | `RPC_SERVER_ADDRESS`、端口监听和防火墙 |
| 查询转发失败 | `ORCHESTRATOR_URL`、A2A 兼容性和超时 |
| MCP/RAG 不可用 | 外部 MCP Server、`DASHSCOPE_API_KEY` 和网络策略 |
| gRPC 协议错误 | 客户端与服务端是否使用同一版本的 Proto 定义 |
