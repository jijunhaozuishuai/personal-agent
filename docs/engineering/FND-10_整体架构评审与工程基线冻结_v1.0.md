# FND-10 — 整体架构评审与工程基线冻结

**版本：** v1.0  
**项目：** Personal Agent  ￼
**评审范围：** FND-01～FND-09、总体架构、ADR、六个 Slice、工程质量与安全边界  
**文档状态：** 架构评审稿；有条件冻结（Conditional Freeze）  
**适用对象：** 项目负责人、AI 开发助手及后续开发人员

---

## 1. 评审目的

本任务对 Personal Agent 的工程准备成果进行整体审查，确认架构是否自洽、职责边界是否明确、技术决策是否有证据、开发顺序是否可执行，并形成后续开发必须遵守的工程基线。

本评审不代表完整系统已经实现，也不把设计文档上传、项目目录创建或单项工具测试等同于业务功能验收。

评审采用以下状态：

- **已确认：** 有明确项目决策或可见的完成证据。
- **部分完成：** 已完成基础配置或文档，但仍缺少指定验证。
- **待验证：** 方向已提出或已选择，但缺少可追溯的实际 PoC/测试证据。
- **后续实施：** 属于 Slice 开发阶段，不要求在 FND 阶段提前实现。

## 2. 项目目标与范围基线

### 2.1 产品定位

项目定位为个人专属助理（Personal Agent），以 Muse 为对标方向。第一阶段先服务项目创建者本人，长期架构必须支持多用户身份与数据隔离。

核心能力目标：
1. 跨会话长期记忆及来源追溯。
2. 按用户范围检索相关记忆。
3. 基于记忆提供持续、个性化的理解与回答。
4. 在授权和策略约束下调用外部工具。
5. 管理可追踪、可取消、可恢复的任务。
6. 先实现文字交互，再扩展语音输入和输出。

### 2.2 第一阶段边界

- 不一开始开发公众商业化平台。
- 不未经授权采集或使用私人数据。
- 不允许模型自行授予权限。
- 高风险外部操作必须经过用户确认。
- 不把模型推断伪装成用户确认事实。
- 不在早期引入没有负载或可靠性证据支持的复杂基础设施。

## 3. FND-01～FND-09 状态审查

| 任务 | 目标 | 当前评审状态 | 评审意见 / 尚缺内容 |
|---|---|---|---|
| FND-01 | 审查 Python + SQLite MVP 与旧 Eval | 部分完成 | 原始方案记录旧 MVP 已实现、历史 30 项检查通过；仍需确保旧代码、数据和 Eval 可重复运行，并完成与 Java Slice 1 的字段/行为映射。历史结果不能替代本轮复测。 |
| FND-02 | Monorepo、Java/Python 构建与依赖管理 | 部分完成 | GitHub 仓库已建立，Java Core 与 Python 项目目录/构建基础已推进；应在 Slice 1 开发前核对目录、Wrapper、依赖锁定、README、忽略文件及 CI 实际运行路径。 |
| FND-03 | Java 持久层与 Migration PoC | 待验证（关键门槛） | 原始技术决策仍将 JPA vs MyBatis、Flyway vs Liquibase 列为 PoC 决策；当前 FND-09 倾向 Flyway，但缺少可追溯的完整 PoC 对比及执行证据。不得将 FND-03 标记为完全通过。 |
| FND-04 | 统一 API 错误、DTO、trace_id 与日志规范 | 部分完成/需核对 | 已有 API/服务契约设计基础；冻结前需确认错误结构、DTO/schema、trace_id 传播、日志脱敏、超时/重试/幂等规则在文档和代码模板中一致。 |
| FND-05 | Java 测试基架 | 基础验证完成 | 已有 JUnit 5、Spring Boot Test、Testcontainers/PostgreSQL JDBC 基础验证记录；需要保留当前仓库中的测试报告，并在真实业务 Repository/Migration 开发时补充集成测试。 |
| FND-06 | Python 测试与静态质量基架 | 基础验证完成，范围有限 | Pytest、Ruff、Mypy 有基础运行记录；HTTPX 已安装/导入验证，但原记录明确尚未完成真正 API 请求测试。Python AI Service 在 Slice 4 才正式接入。 |
| FND-07 | 双语言 CI 质量门禁 | 已完成基础门禁 | GitHub Actions 的 Automated Tests 已成功运行，Java 与 Python 检查通过。每次修改仍须查看最新运行结果；CI 绿灯不等于业务安全或完整性已验证。 |
| FND-08 | AI 开发规范与人工审查 | 文档已交付 | FND-08 文档已上传 `docs/engineering/`。后续每个模块必须实例化模块说明书，提供测试证据，并人工审查安全、权限、并发、删除、工具执行和跨服务信任边界。 |
| FND-09 | PostgreSQL 数据所有权与 Migration 规范 | 文档已交付，验证未完成 | FND-09 文档已上传。规范明确 Java 管理权威业务数据、Python 默认不直连权威 schema、Migration 流程和恢复要求；但其 DoD 要求补齐 FND-03 决策记录及隔离 PostgreSQL migration 验证。 |

**评审结论：** FND-07、FND-08 的基础交付有明确完成证据；FND-05、FND-06 已完成基础工具验证；FND-01、FND-02、FND-04 需要在进入 Slice 1 前核对具体证据；FND-03 是当前最明确的技术验证缺口；FND-09 文档交付不等于其全部 DoD 已完成。

## 4. 总体架构评审结论

### 4.1 目标架构

采用 **Java 模块化核心服务 + 一个独立 Python AI 服务 + PostgreSQL**。初期不拆成大量微服务。

```text
Client（Web / Mobile / Text / Voice）
              |
              v
Java Core（Spring Boot）
  - Public API / Identity / Policy
  - Memory / Retrieval / Orchestrator
  - Tool Gateway / Approval / Task Manager
  - Repository / Audit / Domain Services
              |
       authenticated internal API
              |
              v
Python AI Service（FastAPI）
  - LLM / Structured Extraction
  - Embedding / Reranker Adapters
  - ASR / TTS Adapters（Slice 6）
  - AI Evaluation

Java Core ----------------> PostgreSQL
                         authoritative business data
```

### 4.2 Java Core 职责

Java Core 是系统控制面和权威业务数据管理者，负责：
- 客户端业务 API、身份认证和授权上下文。
- 用户身份映射、权限策略和审计。
- 记忆权威记录、状态、版本、来源、有效期和删除流程。
- 对话编排、检索访问边界和最终结果校验。
- 工具 allowlist、风险判断、审批、执行控制。
- 任务状态、租约、重试、取消和持久化。
- PostgreSQL 事务、Repository 和 Migration 管理。

### 4.3 Python AI Service 职责

Python AI Service 是受限 AI 计算服务，负责：
- LLM Provider Adapter 和结构化输出。
- 记忆候选抽取、Embedding、Reranker。
- Slice 6 的 ASR/TTS Provider Adapter。
- AI 能力评估和模型相关测试。

Python 不负责授予用户权限，不直接执行高风险工具，不默认直接读写 Java 权威业务表。模型输出始终是候选或提议，必须由 Java 校验后才能成为业务事实或触发操作。

### 4.4 数据与信任边界

1. PostgreSQL 保存权威业务数据，Java Core 负责读写和事务。
2. Python 默认不持有权威业务 schema 的数据库凭据。
3. Java 到 Python 使用受认证的内部 API；服务身份与用户身份上下文分别验证。
4. 不信任客户端请求体自报的 `user_id`；用户身份由可信认证上下文映射。
5. Python 收到的用户上下文必须由可信服务端生成、防篡改、限 audience、具备过期时间。
6. AI 派生数据（如 embedding projection）如需独立存储，必须先提交 ADR，定义独立 schema/DB role、用户隔离、删除同步、一致性和安全测试。

### 4.5 内部代码分层

Java 与 Python 均保持清晰职责分层，但不要求目录机械一致：
- API/Controller：协议适配、请求校验、认证上下文接入。
- Application/Service：用例编排、业务规则、事务边界。
- Domain：核心实体、值对象、不变量和状态转换。
- Repository/Adapter：持久化和外部系统适配。
- Infrastructure：数据库、模型供应商及其他基础设施实现。

依赖原则上由外向内；禁止 Controller 堆积业务逻辑、Controller 直接写 SQL、循环依赖或 Adapter 越权决定业务政策。

## 5. 技术基线与决策状态

| 领域 | 基线/方向 | 冻结状态 |
|---|---|---|
| 核心业务后端 | Java + Spring Boot | 架构方向确认；具体版本需核对仓库配置及兼容性 |
| AI 能力后端 | Python + FastAPI + Pydantic | 架构方向确认；Slice 4 正式接入 |
| 主数据库 | PostgreSQL | 已确认 |
| 数据权威所有者 | Java Core | 已确认 |
| Java 持久层 | Spring Data JPA 或 MyBatis | 待 FND-03 PoC 证据和 ADR 冻结 |
| Migration | Flyway 为当前选定方向 | 方向已确认；PoC/迁移测试证据待补齐；不引入第二套工具 |
| Java 测试 | JUnit 5、Spring Boot Test、Testcontainers | 基础验证完成；业务测试随 Slice 建立 |
| Python 测试 | Pytest、HTTPX | 基础工具验证完成；真实 AI API 测试在 Slice 4 建立 |
| Python 静态检查 | Ruff、Mypy（当前项目已有配置） | 基础验证完成；需保持 CI 与本地配置一致 |
| 身份认证 | OIDC Authorization Code + PKCE | 架构决策方向确认；具体 Provider 和实现待 Slice 2 评估 |
| Java-Python 通信 | 内部 HTTPS REST + OpenAPI/JSON Schema | 契约方向确认；服务身份方案需安全 PoC/评审 |
| 检索 | PostgreSQL FTS + pgvector + RRF 候选方案 | 待 Slice 4 中文检索/召回质量 PoC；不得提前宣称已验证 |
| 模型接入 | Provider Adapter | 架构方向确认；具体供应商待评估 |
| 后台任务 | PostgreSQL 持久任务表 + Worker | 初期方向确认；Slice 5 实施并验证 |
| 语音 | ASR/TTS Provider Adapter | Slice 6 实施前做供应商 PoC |
| 容器化 | Docker / Docker Compose | 用于开发、测试和集成；按 Slice 需要逐步完善 |
| CI | GitHub Actions | 基础门禁已运行成功；后续增加受影响测试和安全扫描 |
| 可观测性 | 结构化日志、统一 trace_id、OpenTelemetry 兼容追踪 | 规范方向确认；随 Slice 逐步落地 |

### 5.1 暂不引入的基础设施

在没有负载、可靠性或团队协作证据前，暂不默认引入 Redis、Celery、Kubernetes、独立向量数据库、复杂微服务网格。需要新增时必须提交 ADR，说明实际问题、收益、成本和运维影响。

## 6. ADR 架构决策基线

以下决策作为当前架构基线；标注待验证的 ADR 不得伪装成已验证：

| ADR | 决策 | 状态 |
|---|---|---|
| ADR-001 | Java + Python 双后端 | 有条件冻结；需持续控制双服务复杂度 |
| ADR-002 | Java 模块化单体 + 独立 Python AI 服务，不提前拆微服务 | 冻结 |
| ADR-003 | Java API 使用 Spring Boot；Controller 与业务层分离 | 冻结方向；MVC/WebFlux 不提前锁定 |
| ADR-004 | Python AI API 使用 FastAPI + Pydantic | 冻结方向，Slice 4 落地 |
| ADR-005 | PostgreSQL 为主数据库，Java 管理权威业务数据 | 冻结 |
| ADR-006 | Java Repository 与 Migration 工具 | 暂缓冻结；完成 JPA/MyBatis 与 Flyway/Liquibase PoC 后补 ADR 证据 |
| ADR-007 | 检索先建立可对照基线，候选为 FTS + pgvector + RRF | 暂缓冻结，Slice 4 PoC 后决定 |
| ADR-008 | LLM/Embedding/Reranker/ASR/TTS 采用 Provider Adapter | 冻结方向 |
| ADR-009 | OIDC，不自研完整身份系统 | 冻结方向；Provider 与实际验证待 Slice 2 |
| ADR-010 | Java-Python 内部通信必须可信、有契约 | 冻结安全原则；具体服务身份机制待 PoC |
| ADR-011 | 工具执行由 Java Policy/Tool Gateway 控制，高风险操作需用户确认 | 冻结 |
| ADR-012 | 初期使用 PostgreSQL 持久任务表 + Worker | 冻结方向，Slice 5 验证 |
| ADR-013 | 双语言及跨服务测试纳入 CI | 冻结原则；覆盖范围随 Slice 扩展 |
| ADR-014 | AI 辅助开发必须遵守模块规范和人工审查 | 冻结 |

## 7. 六个 Slice 开发顺序与边界

必须按顺序逐个交付。新 Slice 不得破坏已完成 Slice；每个 Slice 都要运行自身测试和之前 Slice 的回归测试。

### Slice 1 — 记忆最小闭环（Java 主责，不接 Python）

范围：旧 MVP 行为盘点与兼容映射、Java Memory Domain、Repository、PostgreSQL migration、MemoryService CRUD、关键词检索、受控 API/CLI、跨进程持久化与回归。

验收重点：
- 旧 MVP 的既有行为和 30 项 Eval 完成映射，不丢失核心验收场景。
- Java 记忆 CRUD、输入校验、事务、错误码和确定性关键词排序符合契约。
- PostgreSQL 空库迁移、Repository 集成、重启后持久化测试通过。
- 未完成 Slice 2 身份认证前，不得把无保护 API 暴露公网。
- Slice 1 不引入 LLM、Embedding、pgvector、Redis、Celery 或 Python AI 运行链路。

### Slice 2 — 身份与多用户隔离（Java 主责）

范围：OIDC Provider Adapter、token 验证、issuer+subject 到内部 user_id 映射、可信 request context、Repository tenant scope、401/403/404、审计和脱敏。

验收重点：A/B 用户读、改、删隔离；IDOR、伪造 user_id、过期/错误 token、并发上下文串线测试；Slice 1 回归通过。

### Slice 3 — 记忆生命周期（Java 主责）

范围：记忆状态机、证据/版本/supersession/有效期、重复与冲突处理、过期 worker、删除/遗忘、派生索引清理接口、乐观锁、幂等和审计。

验收重点：冲突、纠正、过期、删除、并发更新和恢复测试；Slice 1–2 回归通过。

### Slice 4 — LLM 记忆抽取与个性化（Java + Python）

范围：冻结 Java-Python OpenAPI/JSON Schema 与服务身份；Java Orchestrator/Memory Policy/结果校验；Python FastAPI Provider Adapter、LLM 结构化输出、记忆候选抽取、Embedding/Reranker；检索执行边界 PoC。

验收重点：契约测试、Java-Python 集成、服务身份伪造/过期测试、AI Eval、模型故障降级、抽取/召回/误召回指标和 Slice 1–4 回归。

### Slice 5 — 工具网关与任务管理（Java 控制执行）

范围：Tool Manifest/Registry/Allowlist、参数 schema、Policy Engine、风险分级、审批状态机、参数 hash、Tool Executor、幂等、审计、Task API、PostgreSQL Worker、租约/重试/取消/恢复。Python 只能返回工具提议。

验收重点：未注册、无权限、未审批操作拒绝；重放、重复执行、worker 故障、Prompt Injection 测试；Slice 1–5 回归。

### Slice 6 — 语音（Java 管授权与流程，Python 提供适配）

范围：Voice API、授权、上传限制、音频保留与清理；Python ASR/TTS Provider Adapter；转写文本进入统一文本 Agent 流程并标记来源。

验收重点：未授权、撤回、低置信度、误识别、高风险命令确认、故障回退和全量系统 E2E；Slice 1–6 回归。

## 8. 工程质量与变更控制基线

### 8.1 每个模块编码前必须具备

1. 模块说明书（使用统一模板）。
2. 明确职责、禁止事项和上下游依赖。
3. 输入/输出契约及数据 schema。
4. 正常、异常、边界和安全验收条件。
5. 单元、集成、契约、回归测试计划。
6. 人工审查点和测试证据要求。

### 8.2 每次变更的最低流程

提出变更 → 说明影响范围 → 编码/配置 → 运行针对性测试 → 运行受影响模块回归 → 人工审查 → CI 检查 → 合并 → 更新文档和证据。

CI 必需检查失败不得合并。测试报告必须来自真实执行，不得伪造、猜测或把 mock 结果冒充真实供应商验证。

### 8.3 必须人工审查的内容

- 身份认证、授权、user scope 和跨租户访问。
- 数据库 schema、Migration、数据回填、删除和恢复。
- 并发、事务、幂等、重试和任务租约。
- Java-Python 服务身份、token、信任上下文和契约。
- 工具执行、审批、外部副作用和 Prompt Injection 防护。
- 密钥、日志脱敏、隐私和数据保留。

### 8.4 测试原则

测试通过只证明已覆盖场景符合预期，不代表不存在缺陷。必须特别关注未覆盖路径、安全、并发、异常、极端输入和真实外部依赖行为。

## 9. 风险与未决事项清单

| ID | 风险/未决事项 | 处理要求 | 阻断级别 |
|---|---|---|---|
| R-01 | FND-03 JPA/MyBatis、Flyway/Liquibase PoC 证据不完整 | 完成最小对照 PoC、测试记录和 ADR；Flyway 选型须有真实迁移验证 | Slice 1 数据持久化正式实施前阻断 |
| R-02 | FND-09 migration 验证尚未完成 | 使用隔离 PostgreSQL 完成至少一次 migration 验证，保留结构/数据/测试证据 | Slice 1 数据迁移验收前阻断 |
| R-03 | FND-01 旧 MVP 与 Eval 的可重复性 | 重新运行旧 Eval，完成旧字段/行为到 Java Slice 1 的映射 | Slice 1 验收前阻断 |
| R-04 | FND-02 仓库结构和依赖锁定核验 | 核对仓库目录、构建脚本、Wrapper、依赖锁文件、README 和 CI 路径 | Slice 1 开始编码前核验 |
| R-05 | FND-04 API/日志契约一致性 | 核对错误格式、DTO、trace_id、脱敏、超时/重试/幂等规则 | Slice 1/4 对外或跨服务接口前 |
| R-06 | OIDC Provider 和部署地区未最终确定 | 根据实际部署地区、隐私要求和成本选择；不自研完整身份系统 | Slice 2 开发前 |
| R-07 | Java-Python 服务身份机制未完成 PoC | 评估签名服务令牌/JWT 或 mTLS；验证 issuer、audience、expiry、伪造和重放 | Slice 4 联调前 |
| R-08 | 中文检索、Embedding、pgvector、RRF、Reranker 质量未知 | 建立标注 query set，比较 Recall@K、MRR/nDCG、延迟和成本 | Slice 4 检索方案冻结前 |
| R-09 | LLM/ASR/TTS 供应商政策与成本未知 | 核对数据处理、留存、训练使用、地区和价格；建立 Provider Adapter | 对应 Slice 接入前 |
| R-10 | 备份、恢复、RPO/RTO 未定 | 部署前制定保留策略并进行真实恢复演练 | 真实部署前阻断 |
| R-11 | AI 派生索引与权威记忆删除一致性 | 设计删除同步、索引失效和重建流程并测试 | Slice 4 语义检索上线前 |

## 10. 有条件冻结结论

### 10.1 可以冻结的架构原则

1. Java Core 是系统控制面和权威业务数据管理者。
2. Python AI Service 是受限 AI 计算服务，不直接授予权限、不直接执行高风险工具、不默认写权威业务表。
3. 采用 Java 模块化核心服务 + 一个 Python AI 服务，不提前拆成大量微服务。
4. PostgreSQL 是权威业务主数据库。
5. 所有用户数据访问必须在服务端可信身份上下文中执行。
6. AI 输出是候选/提议，最终由 Java 业务规则与权限策略校验。
7. 工具执行必须由 Java Policy/Tool Gateway 控制，高风险操作需用户确认。
8. 每个模块先写说明书，测试和人工审查随变更执行；新 Slice 必须保留旧 Slice 回归。
9. 未经 PoC 验证的性能、检索质量、安全和供应商能力不得标记为已验证。

### 10.2 暂缓冻结的具体实现选择

- Java ORM：JPA 或 MyBatis，待 FND-03 PoC。
- Migration：Flyway 当前为选定方向，但须补齐 PoC 和隔离 PostgreSQL migration 证据。
- Java-Python 服务认证的具体机制，待安全 PoC。
- 中文检索/向量检索/RRF/Reranker 的执行边界，待 Slice 4 PoC。
- 具体 OIDC、LLM、ASR/TTS 供应商和部署地区，按相应 Slice 与外部约束确认。

### 10.3 最终评审意见

**批准总体架构原则有条件冻结；不批准将所有技术实现细节视为已验证，也不批准在 FND-03/FND-09 关键证据缺失时宣称 FND 阶段全部验收通过。**

后续开发可以继续准备 Slice 1 的模块说明书和非破坏性工作；在正式确定 Repository/Migration 实现并进行数据库迁移验收前，不得将该技术选型描述为已完成 PoC。

## 11. FND-10 验收清单

- [x] 明确 Personal Agent 产品定位和第一阶段范围。
- [x] 明确 Java Core 与 Python AI Service 的职责边界。
- [x] 明确 PostgreSQL 权威数据所有权原则。
- [x] 明确内部 API、身份信任和 AI 输出校验原则。
- [x] 明确工具审批与执行控制原则。
- [x] 明确六个 Slice 的顺序和边界。
- [x] 明确模块说明书、测试、CI、回归和人工审查规则。
- [x] 列出 FND-01～FND-09 当前状态及风险。
- [x] 区分已确认决策、待 PoC 决策和后续 Slice 决策。
- [ ] 补齐 FND-03 Java Repository/Migration PoC 证据与 ADR。
- [ ] 完成 FND-09 隔离 PostgreSQL migration 验证并留存证据。
- [ ] 核对 FND-01、FND-02、FND-04 的最终交付证据。
- [ ] 项目负责人确认部署地区、数据保留和供应商等外部约束的后续决策责任。

## 12. FND-10 完成定义

当本文件纳入 `docs/engineering/`，且关键未决项被明确记录、架构原则完成评审后，可将 FND-10 文档交付标记为完成；但工程基础阶段只有在 FND-03/FND-09 所需验证证据补齐、FND-01/02/04 的交付核对完成后，才能标记为完整验收通过。

**本文件的状态是“架构原则有条件冻结”，不是“整个系统已实现”或“所有 PoC 已通过”。**

---

## 附录 A：后续执行顺序

1. 补齐 FND-03：Repository 与 Migration 最小 PoC、对比记录、ADR。
2. 补齐 FND-09：隔离 PostgreSQL migration 验证、测试报告和 CI 证据。
3. 核对 FND-01、FND-02、FND-04 的文档、仓库和测试证据。
4. 为 Slice 1 编写并评审 Memory Domain、Repository、MemoryService、Migration、API/CLI、Test Harness 模块说明书。
5. 开始 Slice 1：先完成现有 MVP/Eval 兼容映射，再实现 Java 记忆最小闭环。
6. Slice 1 验收后进入 Slice 2，之后依次推进 Slice 3～6。

## 附录 B：评审依据

本评审依据项目工程实施前总方案 v0.2（包含 PROJECT_DELIVERY_v1.1、TECH_STACK、TECH_DECISIONS、SYSTEM_DESIGN、SERVICE_API_CONTRACT、DATA_AND_API_DESIGN、SLICE_TECHNICAL_DESIGN、TASK_BREAKDOWN、TEST_AND_QUALITY_PLAN、SECURITY_AND_OPERATIONS、AI_DEVELOPMENT_STANDARD、MODULE_SPEC_TEMPLATE、OPEN_DECISIONS_AND_RISKS）、FND-09 PostgreSQL 数据所有权与 Migration 规范，以及项目推进过程中已确认的仓库、CI 和文档交付情况。
