# TECH_STACK.md — 技术栈基线（v0.2）

## 1. 总体技术原则

- 采用 **Java + Python 双后端**：Java 承担核心业务与系统控制，Python 承担 AI 能力；不是把同一业务逻辑重复实现两遍。
- 初期采用**模块化单体 + 一个独立 AI 服务**：Java 后端内部模块化；Python AI 服务内部模块化。暂不拆成大量微服务。
- Java 是用户身份、权限、记忆权威数据、任务和工具审批的系统记录所有者（system of record）。Python AI 服务默认无权直接读写权威业务表。
- 两个服务通过有版本的内部 HTTP API 通信；接口契约先于实现。
- 模型、Embedding、Reranker、ASR/TTS 供应商可替换；不在业务层写死供应商 SDK。
- 所有用户数据操作都必须处于可信认证上下文范围；客户端自报 user_id 不能作为授权依据。
- 技术版本在开工时选择仍受支持的稳定版本并锁定；本文件不声称已完成 PoC 或性能验证。

## 2. 推荐技术栈

| 层次                     | 选型                                              | 主要职责                                            | 引入阶段                 |
| ---------------------- | ----------------------------------------------- | ----------------------------------------------- | -------------------- |
| 核心业务后端                 | Java（受支持 LTS）+ Spring Boot                      | API、身份/权限、记忆业务、任务、工具策略、审计                       | Slice 1 起            |
| Java API/DTO           | Spring Web + Bean Validation                    | HTTP 接口、参数校验、响应契约                               | Slice 1 起            |
| Java 持久化               | Spring Data JPA 或 MyBatis（二选一，PoC 后冻结）          | Repository、事务、数据库访问                             | Slice 1 起            |
| Java 数据库迁移             | Flyway 或 Liquibase（二选一，PoC 后冻结）                 | schema 版本管理                                     | Slice 1 起            |
| Java 测试                | JUnit 5、Spring Boot Test、Testcontainers         | 单元、API、集成、数据库测试                                 | Slice 1 起            |
| Java 静态质量              | Checkstyle/Spotless + SpotBugs 或 Sonar 规则（组合待定） | 格式、静态缺陷检查                                       | Slice 1 起            |
| AI 服务                  | Python 3.12+ + FastAPI                          | LLM、Agent 推理、Embedding、Reranker、ASR/TTS Adapter | Slice 4 起；Slice 6 语音 |
| Python 校验              | Pydantic 2.x                                    | AI 服务请求/响应及结构化输出校验                              | Slice 4 起            |
| Python 测试              | Pytest、HTTPX                                    | 单元、API、Adapter、AI 服务测试                          | Slice 4 起            |
| Python 静态质量            | Ruff、mypy 或 Pyright（二选一）                        | lint、格式、类型检查                                    | AI 服务建立时             |
| 主数据库                   | PostgreSQL                                      | 用户、记忆、任务、审批、审计及检索数据                             | Slice 1 起逐步迁移        |
| 检索                     | PostgreSQL FTS + pgvector + RRF 候选方案            | 关键词/向量检索和融合                                     | Slice 4 PoC 后        |
| LLM/Embedding/Reranker | Provider Adapter + 官方 SDK                       | 模型能力接入                                          | Slice 4              |
| 身份认证                   | OIDC Authorization Code + PKCE                  | 用户登录和可信身份验证                                     | Slice 2              |
| 后台任务                   | PostgreSQL 持久任务表 + Worker                       | 长任务、重试、状态跟踪                                     | Slice 5              |
| 语音                     | ASR/TTS Provider Adapter                        | 语音输入输出                                          | Slice 6              |
| 服务通信                   | 内部 HTTPS REST + OpenAPI 契约                      | Java/Python 服务间调用                               | Slice 4              |
| 容器化                    | Docker、Docker Compose                           | 开发/测试/部署环境                                      | 集成阶段                 |
| CI                     | GitHub Actions 或代码托管平台 CI                       | 双语言质量门禁与回归                                      | Slice 1 起            |
| 可观测性                   | 结构化日志、OpenTelemetry 兼容追踪                        | trace、指标、错误定位                                   | Slice 1 起逐步完善        |

## 3. 尚未冻结的技术选择

以下不能仅凭偏好直接定案，必须做小型 PoC 并记录结果：

- Java 持久层：Spring Data JPA vs MyBatis；比较复杂查询可控性、学习成本、迁移与测试便利。
- Java migration：Flyway vs Liquibase；选定一种后全项目统一。
- Java 质量工具：确定格式化、静态分析、依赖漏洞扫描组合。
- Python 类型检查器：mypy vs Pyright。
- Java-Python 服务认证：短期服务令牌或签名 JWT/mTLS 方案；必须校验 issuer/audience/expiry，并防止客户端伪造 user context。
- 中文全文检索、Embedding、pgvector、RRF、Reranker 的实际效果与成本。
- OIDC、LLM、语音供应商和部署区域。

## 4. 服务边界

### Java 核心业务服务

- 拥有用户身份映射、授权策略、记忆权威记录、记忆生命周期、任务、审批、工具执行策略和审计记录。
- 提供面向客户端的业务 API，以及受认证保护的内部 API。
- 对数据库事务、用户范围过滤、数据迁移和业务不变量负责。

### Python AI 服务

- 提供 LLM、结构化抽取、Embedding、Reranker、ASR/TTS 等 AI 能力。
- 作为无状态或尽量无状态的计算服务；不得自行授予用户权限或直接执行高风险工具。
- 默认不直接连接权威业务表；如后续确需独立 AI 派生数据存储，必须单独 ADR、独立 DB schema/账号、租户过滤、删除同步和安全测试。
- 模型输出始终是不可信的候选/提议，需由 Java 业务规则再次校验。

## 5. 内部代码分层

Java 与 Python 都应有清晰分层，但不要求目录和框架机械一致：

- Controller / API：协议适配、请求校验、认证上下文接入；不堆业务逻辑。
- Service / Application：用例编排、业务规则、事务边界；不直接处理 HTTP 细节。
- Domain：核心实体、值对象、规则和状态转换；不依赖具体 Web 框架或供应商 SDK。
- Repository / Adapter：持久化和外部系统适配；不决定业务政策。
- Infrastructure：数据库、模型供应商、消息/文件存储等实现。

依赖方向原则上由外向内：接口层调用应用层，应用层依赖领域规则和抽象端口，基础设施实现端口。禁止随意跨层访问、循环依赖和 Controller 直接写 SQL。

## 6. 版本与工程结构

- Java 使用受支持 LTS；Spring Boot 选与该 Java 版本兼容的受支持稳定版，依赖锁定并定期升级。
- Python 使用受支持的 3.12+ 稳定版本；依赖通过 lock 文件固定。
- OpenAPI 契约纳入版本控制；数据库变更必须有 migration 和回滚/前向修复方案。
- 推荐仓库采用 monorepo，便于统一契约、CI 与跨服务回归：

```text
personal-agent/
  services/
    core-java/
      src/main/java/.../{api,application,domain,infrastructure}
      src/test/java/...
      build.gradle 或 pom.xml
    ai-python/
      app/{api,application,domain,adapters}
      tests/{unit,api,integration,evals}
      pyproject.toml
  contracts/
    openapi/                 # 客户端 API 与内部 Java-Python 契约
    schemas/                 # 共享 JSON Schema / 示例
  database/
    migrations/              # 由选定的 Java migration 工具统一管理
  tests/
    e2e/
    security/
    performance/
  docs/
  compose.yaml
```

目录是目标结构，不要求第一天全部创建。实际包名、构建工具和依赖版本在 PoC 后冻结。

## 7. 暂不引入

Redis、Celery、Kubernetes、独立向量数据库、复杂微服务网格暂不默认引入；只有负载、团队协作或可靠性数据证明有必要时才通过 ADR 引入。
