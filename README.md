# Agent Communication RPC

面向多 Agent 系统的 C++ 通信框架，统一 gRPC、A2A、MCP/RAG 与 Agent 路由能力。

## 特性

- gRPC 与 Protocol Buffers 类型安全通信
- A2A 请求、响应、任务与错误适配
- MCP 工具调用与 RAG 工具检索
- Agent 信息建模与路由策略
- 服务端、客户端和分层测试套件

## 架构

```text
rpc_client → gRPC → rpc_server → A2A Adapter → 外部 Orchestrator / Agent
                                           ↘ MCP Client → 外部 MCP Server
```

| 模块 | 职责 |
| --- | --- |
| `proto` | RPC 消息与服务定义 |
| `common` | 日志、序列化、消息转换与指标 |
| `a2a` / `a2a_adapter` | A2A 协议与 gRPC 适配 |
| `orchestrator` | Agent 信息与路由 |
| `mcp` | MCP 客户端、工具管理与 RAG 检索 |
| `server` / `client` | RPC 服务端与客户端 |

本仓库提供通信框架与命令行端点，不包含可独立部署的 Orchestrator、Agent 或 MCP Server 实现。

## 环境要求

- Linux（推荐 Ubuntu 22.04 或更高版本）
- CMake 3.20+
- 支持 C++20 的编译器
- gRPC、Protocol Buffers、libcurl、jsoncpp、nlohmann/json、libuuid
- GoogleTest 与 RapidCheck（启用测试时）

Ubuntu/Debian 可安装：

```bash
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  build-essential cmake pkg-config \
  libgrpc++-dev libprotobuf-dev protobuf-compiler protobuf-compiler-grpc \
  libcurl4-openssl-dev libjsoncpp-dev nlohmann-json3-dev uuid-dev \
  libgtest-dev rapidcheck-dev
```

## 构建

```bash
cmake -S . -B build -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

## 测试

```bash
ctest --test-dir build --output-on-failure
```

测试使用本地对象和示例凭据，不应访问真实付费 API。

## 运行

先确保配置的 A2A Orchestrator 地址可访问，再运行：

```bash
./build/server/rpc_server --orchestrator http://localhost:5000
./build/client/rpc_client localhost:50051
```

使用 `--help` 查看完整参数。默认 gRPC 地址为 `localhost:50051`。

## API Key 配置

仅在启用相应 AI 与 RAG 功能时设置：

```bash
export QWEN_API_KEY=sk-your-key
export DASHSCOPE_API_KEY=sk-your-key
```

不要把真实凭据写入仓库、命令历史、日志或问题报告。

## 项目结构

```text
proto/          gRPC / Protocol Buffers 定义
common/         公共基础设施
a2a/            A2A 协议模型与客户端
a2a_adapter/    gRPC ↔ A2A 适配
orchestrator/   Agent 路由库
mcp/            MCP / RAG 客户端能力
server/         RPC 服务端
client/         RPC 客户端
tests/          自动化测试
docs/           架构与使用文档
```

## 文档

- [架构](docs/architecture.md)
- [部署](docs/deployment.md)
- [A2A 协议](docs/a2a-protocol.md)
- [RAG-MCP](docs/rag-mcp-guide.md)

## 许可证

[MIT](LICENSE) © 2026 CHAO
