# A2A 协议支持

## 范围

`a2a` 模块提供 A2A 的核心 JSON-RPC 模型、HTTP 客户端和任务状态抽象；`a2a_adapter` 模块负责在项目的 gRPC/Protobuf 类型与 A2A 类型之间转换。

本仓库不包含 Agent 注册中心、Redis Task Store 或独立 A2A Orchestrator 进程。

## 核心类型

| 类型 | 路径 | 用途 |
| --- | --- | --- |
| `JsonRpcRequest` / `JsonRpcResponse` | `a2a/core` | JSON-RPC 载体 |
| `AgentCard` | `a2a/models` | Agent 能力描述 |
| `AgentMessage` / `MessagePart` | `a2a/models` | 消息与内容分片 |
| `AgentTask` / `TaskStatus` | `a2a/models` | 长任务与状态 |
| `Artifact` | `a2a/models` | 任务产物 |
| `A2AClient` | `a2a/client` | HTTP/JSON-RPC 调用 |
| `MemoryTaskStore` | `a2a/server` | 进程内任务存储 |

## 适配流程

```text
AIQueryRequest
  ↓ RequestAdapter
MessageSendParams / JsonRpcRequest
  ↓ A2AClient (HTTP)
外部 A2A Orchestrator
  ↓ JsonRpcResponse
A2A Response
  ↓ ResponseAdapter / ErrorMapper
AIQueryResponse / grpc::Status
```

## 配置

服务端通过 `A2AConfig` 指定外部端点与超时：

```cpp
#include "agent_rpc/a2a_adapter/a2a_config.h"

agent_rpc::a2a_adapter::A2AConfig config;
config.orchestrator_url = "http://localhost:5000";
config.request_timeout_seconds = 60;
config.max_retries = 3;
```

随后把配置交给 RPC Server：

```cpp
server.setA2AConfig(config);
```

## 错误映射

`ErrorMapper` 把 A2A/JSON-RPC 错误转换为 gRPC 状态。调用方应保留原始错误上下文用于诊断，同时避免在客户端响应或日志中泄露凭据。

常见边界包括：

- 无效请求与参数错误
- 外部 Orchestrator 不可达
- 请求超时与重试耗尽
- Agent 返回任务失败或取消
- 响应缺少预期字段

## 任务存储

当前内置 `MemoryTaskStore` 仅适合单进程和测试场景。需要持久化或分布式任务状态时，应在应用层实现 `TaskStore` 接口并由部署方维护其基础设施。

## 测试

相关测试包括：

- `test_a2a_integration`
- `test_adapter_properties`
- `test_task_manager_properties`
- `test_ai_query_integration`

运行：

```bash
ctest --test-dir build --output-on-failure
```
