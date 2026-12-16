# TECH_DECISIONS.md — 技术选型决策记录（v0.2）

## ADR-001：采用 Java + Python 双后端

**状态：** 新决策，待架构师评审与 PoC；替代旧版“Python 为唯一主语言、不采用 Java”的 ADR-001。

**决定：** Java + Spring Boot 承担核心业务与系统控制；Python + FastAPI 承担 AI 能力。Java 是身份、权限、记忆权威数据、任务、审批和审计的系统记录所有者。Python 默认不直接读写权威业务表。

**理由：** 项目方希望在真实项目中强化 Java；Spring Boot 适合承载业务 API、权限、事务和任务管理；Python 的模型、Embedding、Reranker、ASR/TTS 生态适合 AI 能力。双后端允许两类职责清晰分工。

**代价/风险：** 两套语言/构建链、服务通信、契约版本、身份传递、日志追踪、部署和集成测试复杂度上升；必须严格控制边界，不能为了分工过度拆服务。

**约束：** 采用模块化单体 Java 核心服务 + 一个独立 Python AI 服务；不提前拆成大量微服务。跨服务通过有版本的内部 API；AI 输出必须经 Java 业务规则校验。

**重新评估条件：** 双服务维护成本明显超过收益、AI 服务不再需要独立 Python 生态，或实测证明更简单的单后端能满足目标。

## ADR-002：模块化单体 + 独立 AI 服务，不提前拆微服务

Java 核心业务内部按 Identity、Memory、Retrieval、Orchestration、Tools、Tasks、Audit 划分；Python 服务内部按 API、AI Application、Provider Adapters、Evaluation 划分。部署边界目前只设 Java 核心服务、Python AI 服务、PostgreSQL 和必要 Worker。

## ADR-003：Java API 使用 Spring Boot

**决定：** Java Spring Boot 提供客户端业务 API 和内部服务 API。Controller 只做协议适配、校验和认证上下文接入；业务逻辑放 Service/Application。

**待确认：** Spring MVC/WebFlux 根据同步阻塞模型、团队能力和负载 PoC 决定；初期不因“异步”标签盲目选择 WebFlux。

## ADR-004：Python FastAPI 作为 AI 服务 API

**决定：** FastAPI + Pydantic 提供 AI 能力内部 API。Python 负责模型调用、结构化抽取、Embedding、Reranker、ASR/TTS Adapter；不得自行授予权限或执行高风险工具。

## ADR-005：PostgreSQL 为主数据库，Java 管理权威业务数据

**决定：** PostgreSQL 保存用户、身份映射、记忆、任务、审批、工具执行和审计等权威业务数据。数据库访问由 Java 核心服务管理。Python 默认不直接连接权威业务 schema。

**例外流程：** 如需 AI 派生数据（如独立 embedding projection），必须单独 ADR，定义独立 schema/DB role、租户隔离、删除同步、数据一致性和安全测试。

## ADR-006：Java Repository 与迁移工具待 PoC 冻结

**候选：** Spring Data JPA 或 MyBatis；Flyway 或 Liquibase。必须选定一套统一方案，比较查询可控性、学习成本、迁移审查、测试与团队维护，不允许模块各自随意选择。

## ADR-007：检索先建立可对照基线

**候选：** PostgreSQL FTS + pgvector + RRF；Reranker 为可插拔后处理。中文检索必须以标注数据集做 PoC。检索质量、延迟、成本没有实测前，不宣称方案已验证。

## ADR-008：模型服务采用 Provider Adapter

LLM、Embedding、Reranker、ASR、TTS 通过内部接口隔离供应商。结构化输出需 schema 校验；模型输出不可信；工具调用由 Java Policy/Tool Gateway 重新授权。

## ADR-009：身份认证采用 OIDC，不自研完整身份系统

使用 OIDC Authorization Code + PKCE；后端验证 issuer、audience、signature、expiry 等声明；将外部 subject 映射为内部稳定 user_id。客户端提交的 user_id 不作为授权依据。

## ADR-010：Java-Python 内部通信必须可信且有契约

- 内部 API 使用 TLS；服务身份采用经评审的服务令牌/签名 JWT 或 mTLS。
- Java 传给 Python 的用户上下文必须由可信服务端生成并防篡改，包含 audience、过期时间、request/trace id；Python 必须验证，不信任任意 body 字段。
- 请求/响应 schema、错误码、超时、重试、幂等和版本策略写入 `SERVICE_API_CONTRACT.md`。
- 禁止把客户端 access token 或长期凭据无差别转发给 Python。

## ADR-011：工具执行由 Java 服务端 Policy 控制

LLM 只能提出 tool proposal。Java Tool Gateway 检查 allowlist、参数 schema、用户权限、风险级别、审批状态、参数摘要和幂等键后才执行。高风险动作必须用户确认。

## ADR-012：持久任务先用 PostgreSQL + Worker

Java 任务服务管理任务状态、租约、重试、取消和幂等；初期不引入 Redis/Celery，待吞吐和调度证据证明必要时升级。

## ADR-013：测试与质量门禁覆盖双语言和跨服务

Java：JUnit 5、Spring Boot Test、Testcontainers；Python：Pytest、HTTPX；跨服务：契约测试、集成测试和 E2E；CI 同时执行两套静态检查、单元测试、集成测试、受影响 Slice 回归和依赖安全扫描。

## ADR-014：AI 辅助开发必须遵循模块规范与人工审查

每个模块编码前必须有模块说明书、接口契约、验收标准、测试用例和人工审查点。AI 生成代码不等于验收通过；安全、权限、并发、数据删除、工具执行和跨服务信任边界必须人工审查。
