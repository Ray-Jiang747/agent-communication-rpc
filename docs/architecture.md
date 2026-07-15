# 系统架构

## 设计目标

Agent Communication RPC 将面向客户端的 gRPC 接口、面向 Agent 的 A2A 协议以及 MCP 工具调用分隔为独立模块。各模块通过公开头文件和 CMake target 组合，外部 Orchestrator、Agent 与 MCP Server 不属于本仓库的运行时实现。

## 组件关系

```text
┌────────────┐      gRPC       ┌────────────┐
│ rpc_client │ ──────────────→ │ rpc_server │
└────────────┘                 └─────┬──────┘
                                    │
                            ┌───────▼────────┐
                            │  A2A Adapter   │
                            └───────┬────────┘
                                    │ HTTP / JSON-RPC
                 ┌──────────────────▼──────────────────┐
                 │ 外部 Orchestrator 与 Agent 运行时   │
                 └──────────────────┬──────────────────┘
                                    │
                            ┌───────▼────────┐
                            │ MCP / RAG Client│
                            └───────┬────────┘
                                    │
                            ┌───────▼────────┐
                            │ 外部 MCP Server│
                            └────────────────┘
```

## 模块边界

### `proto`

定义公共消息、Agent 服务和 AI 查询服务，并在构建目录生成 C++ gRPC/Protobuf 源码。其他模块通过 `proto_lib` 使用生成类型。

### `common`

提供日志、指标、序列化和消息转换。该模块不负责网络拓扑或具体 Agent 行为。

### `a2a`

实现 A2A JSON-RPC 请求/响应、Agent Card、Message、Task、Artifact、HTTP 客户端和内存任务存储。

### `a2a_adapter`

负责 gRPC/Protobuf 与 A2A 模型之间的转换、错误码映射、任务包装、重试配置和适配指标。

### `orchestrator`

提供 `AgentInfo` 和 `AgentRouter` 库，用于在调用方已经掌握的 Agent 集合中进行筛选与路由；不提供独立 Orchestrator 进程或注册中心。

### `mcp`

提供 MCP 客户端、工具管理、Agent 集成以及 Embedding、缓存、向量索引、工具检索和验证能力。MCP Server 由部署方提供。

### `server` 与 `client`

`rpc_server` 接收 gRPC 请求并通过 A2A Adapter 转发；`rpc_client` 提供交互式同步/流式查询入口。

## 请求数据流

1. 客户端构造 Protobuf 请求并通过 gRPC 发送。
2. RPC Server 校验请求并交给相应服务实现。
3. A2A Adapter 把请求转换为 A2A JSON-RPC 消息。
4. A2A Client 调用配置的外部 Orchestrator 地址。
5. 外部运行时选择 Agent，并可使用本项目的 MCP/RAG 库连接 MCP Server。
6. 响应沿相反路径转换为 gRPC 状态和 Protobuf 消息。

## 错误边界

- gRPC 输入错误在服务层返回明确状态。
- A2A JSON-RPC 错误通过 `ErrorMapper` 转换。
- 超时与重试由 A2A 配置控制，不隐藏最终失败。
- MCP/RAG 缺少 API Key 时沿用模块的离线回退或明确错误，不注入默认凭据。

## 构建顺序

```text
proto_lib
  ├─ agent_rpc_common
  ├─ a2a → a2a_adapter → orchestrator
  ├─ agent_rpc_mcp
  └─ agent_rpc_server / agent_rpc_client
```

测试目标在上述库之后构建，并通过 CTest 统一执行。
