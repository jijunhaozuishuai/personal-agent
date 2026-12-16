# SYSTEM_DESIGN.md — 系统工程设计（Java + Python 双后端）

## 1. 系统级架构

```text
Client (Web / Mobile / Text / Voice)
              |
      Java Core Backend (Spring Boot)
  +-----------+-------------+------------------+
  | Identity & Policy       | Public API       |
  | Memory / Retrieval      | Orchestrator     |
  | Tool Gateway / Approval | Task Manager     |
  | Audit / Repository      | Domain Services  |
  +-----------+-------------+------------------+
              | authenticated internal API
              v
      Python AI Service (FastAPI)
  +-----------+-------------+------------------+
  | LLM / Structured Output | Embedding Adapter|
  | Reranker Adapter        | ASR / TTS Adapter|
  | AI extraction helpers   | AI Eval Harness  |
  +-------------------------+------------------+
              |
       PostgreSQL (authoritative data)
       Java-owned business schema
```

**边界说明：** Java 是客户端入口和权威业务控制面；Python 是受限 AI 能力服务。Python 默认不直接读写 Java 管理的权威业务表。Java 通过可信内部 API 请求 Python 能力，再由 Java 验证 AI 结果、执行记忆策略和权限策略。

检索的具体执行位置（Java 查询 PostgreSQL、Python 提供 embedding/rerank）在 Slice 4 PoC 后冻结；不得在 PoC 前允许两个服务各自直接改写同一份记忆数据。

## 2. 服务内部代码分层

### Java 核心服务
- **Controller/API：** HTTP 路由、DTO 校验、认证上下文接入；不放核心业务逻辑、不直接访问数据库。
- **Application/Service：** 用例编排、事务边界、业务流程；不处理底层 HTTP 细节。
- **Domain：** 用户、记忆、任务、审批等核心规则和状态机；不依赖 Spring Web 或供应商 SDK。
- **Repository/Port：** 声明数据访问抽象；业务层不拼接任意 SQL。
- **Infrastructure/Adapter：** JPA/MyBatis、PostgreSQL、OIDC、HTTP client、Worker 等具体实现。

### Python AI 服务
- **API/Router：** 内部 HTTP 接口、请求响应 schema、服务身份验证；不承载长段业务规则。
- **Application：** AI 用例编排、模型调用流程、超时/降级策略。
- **Domain/Contracts：** AI 任务输入输出、候选记忆结构、评估规则；不包含用户授权决策。
- **Adapters：** LLM、Embedding、Reranker、ASR/TTS 供应商适配器。
- **Evaluation：** 固定数据集、模型/Prompt 版本和 AI Eval 报告。

两种语言遵循同样的职责分离原则，但不要求相同目录结构。依赖原则上由外向内；禁止循环依赖、Controller 直接写 SQL、AI Adapter 直接操作权威业务表。

## 3. 核心模块职责与禁止事项

| 模块 | 应该做 | 不应该做 |
|---|---|---|
| Identity | 验证身份、映射内部 user_id、建立可信上下文 | 接受客户端自报 user_id 作为身份 |
| Policy | 做资源和动作授权决策 | 代替具体业务执行或由 LLM 授权 |
| Memory | 记忆校验、CRUD、生命周期、来源追溯 | 绕过用户范围直接访问数据 |
| Retrieval | 按授权用户范围召回、过滤、排序 | 自行扩大数据访问范围 |
| Orchestrator | 编排一次请求/对话状态流 | 直接写任意表或绕过 Policy |
| Python LLM Adapter | 调用模型并规范化结果 | 自行执行工具或写权威记忆 |
| Tool Gateway | allowlist、参数校验、权限、审批、审计和执行控制 | 执行未经授权的模型提议 |
| Task Manager | 任务状态、租约、重试、取消 | 忽略幂等和权限 |
| Repository | 数据访问、事务和持久化 | 决定业务策略 |
| Voice | 授权后的 ASR/TTS 处理 | 后台未授权采集或自行固化记忆 |

## 4. 一次文本请求主流程

1. Java API 接收请求并验证用户 access token。
2. Identity 将外部 subject 映射为内部 user_id，建立服务端可信 request context。
3. Java Orchestrator 创建 trace_id，按当前用户加载允许访问的会话状态。
4. Java Retrieval 在用户范围内取得候选记忆；具体 keyword/vector 组合由 Slice 4 PoC 冻结。
5. Java 调用 Python AI 服务，传递最小必要上下文及短时、受众限制的可信服务身份断言。
6. Python 验证服务身份，调用 LLM/Embedding/Reranker 等能力，返回结构化结果或候选提议。
7. Java 校验响应 schema、来源、置信度、业务规则和权限；AI 输出不直接成为事实或权限。
8. 若模型提出工具调用，Java Policy/Tool Gateway 重新授权；必要时等待用户审批。
9. Java 保存经策略允许的记忆候选/结果，管理任务与审计。
10. Java 返回最终响应，并记录 trace_id、引用 memory IDs 和 task/tool IDs。

## 5. 内部服务通信要求

- Java-Python 内部 API 使用 HTTPS/TLS、版本化路径和 OpenAPI/JSON Schema 契约。
- 必须验证服务身份和受众；不得只凭请求体中的 user_id 识别用户。
- 传递最小必要数据；不传长期用户 token、数据库凭据或无关聊天全文。
- 每个请求有 request_id/trace_id、超时和最大载荷限制。
- 重试仅限可重试错误；非幂等请求必须有 idempotency key 或禁止自动重试。
- 错误码、重试语义、schema 兼容策略见 `SERVICE_API_CONTRACT.md`。

## 6. 横切技术要求

### 配置与密钥
- 配置与密钥分离；`.env` 不提交仓库；生产密钥放 Secret Manager。
- API Key 不进入日志、异常文本或模型上下文。
- Java 和 Python 使用独立最小权限运行身份。

### 超时、重试和降级
- 所有跨服务、模型、工具、语音请求设置连接/总超时。
- 有限指数退避；非幂等操作不盲目重试。
- Python 不可用时，Java 返回明确可恢复错误或安全降级；不得伪报成功。

### 幂等、事务与并发
- 任务创建、工具执行和需防重复的写操作使用幂等键。
- 记忆状态变更使用事务和 version/乐观锁策略。
- 不在数据库事务中等待长时间模型请求。
- request context 必须 request-scoped，禁止线程/协程间用户上下文串线。

### 可观测性
- trace_id 从客户端 API 贯穿 Java、Python、数据库操作、Worker 和外部 Provider。
- 日志记录 module、operation、duration、result、error_code；不记录敏感原文、token、API Key。
- 监控内部 API 延迟/失败率、模型延迟/成本、数据库连接池、任务积压和安全拒绝事件。

## 7. 部署拓扑（初期）

- Java Core API 容器。
- Python AI Service 容器（Slice 4 起）。
- Java Worker（Slice 5 起，可先同一部署单元不同进程）。
- PostgreSQL；必要时对象存储用于用户明确要求保留的附件。
- TLS 入口、Secret Manager、备份和监控。
- 初期不默认部署 Kubernetes、Redis、独立向量数据库或服务网格。

## 8. 版本兼容

- 客户端 API 与内部服务 API 使用版本前缀；契约变更先兼容新增，再迁移删除。
- OpenAPI/JSON Schema 纳入版本控制并做契约测试。
- 数据库 migration 由 Java 数据所有者统一管理。
- Prompt、模型、Embedding、Reranker 和 Eval 数据集单独版本化。
