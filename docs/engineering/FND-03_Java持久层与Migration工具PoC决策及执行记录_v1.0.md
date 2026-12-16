# FND-03 — Java 持久层与 Migration 工具 PoC 决策及执行记录

**版本：** 1.0  
**项目：** Personal Agent  
**所属阶段：** 工程基础任务（FND-03）  
**依赖：** FND-02  
**关联：** FND-05、FND-09、FND-10、Slice 1  
**文档状态：** 决策方案与可执行 PoC 记录模板已补齐；真实 PoC 尚未在项目仓库和 PostgreSQL 环境中执行，不能标记为技术验证通过。

> 本文将“架构原则已确定”“技术方向已选定”和“实际 PoC 已执行”分开记录。不得将建议、模拟结果或尚未运行的测试写成实测证据。

---

## 1. 任务目标

FND-03 的目标是为 Java Core 确定统一的数据持久层实现方式和数据库迁移工具，避免不同模块各自选择不同框架，并为 FND-05 Java 测试基架、FND-09 PostgreSQL 数据所有权与迁移规范提供依据。

本任务必须回答：

1. Java Repository/Port 的具体实现采用 Spring Data JPA 还是 MyBatis？
2. PostgreSQL schema migration 采用哪一种统一工具？
3. 如何通过可复现的测试证明选择适合本项目？
4. 如何把结果纳入后续 Java Core 的构建、测试和 CI？

## 2. 已确定的架构约束

以下原则来自项目工程方案及架构评审，不属于本次 PoC 的开放选项：

- Java Core 是权威业务数据的唯一管理者，负责用户、记忆、任务、审批、工具执行和审计等权威数据。
- Python AI Service 默认不直接连接或修改 Java 管理的 PostgreSQL 权威业务 schema；通过 Java API 请求业务数据或提交候选结果。
- PostgreSQL 是正式目标主数据库。历史 Python + SQLite MVP 不代表正式目标存储方案。
- Java 采用 Repository/Port 抽象，具体数据库实现放在 Infrastructure/Adapter 层。
- 数据库迁移必须统一管理，不允许各模块自行采用不同 migration 工具。
- Java 测试基架采用 JUnit 5、Spring Boot Test、Testcontainers；数据库集成测试应尽量使用真实 PostgreSQL 容器，而不是仅用 H2 替代。
- Slice 1 的无认证 API 只允许本机 CLI 或 loopback 访问，不得暴露公网或共享网络。

## 3. 当前技术决策状态

| 决策项 | 当前结论 | 状态 | 说明 |
|---|---|---|---|
| 主数据库 | PostgreSQL | 已确定 | 正式目标数据库 |
| 数据所有者 | Java Core | 已确定 | Python 默认无权写权威业务表 |
| Repository 边界 | Java Repository/Port + Infrastructure Adapter | 已确定 | 具体 ORM 实现尚待 PoC |
| ORM | Spring Data JPA / MyBatis | 待实测后冻结 | 不伪造胜出结果 |
| Migration 工具 | Flyway | 方向已确定 | 依据 FND-09；真实迁移验证证据仍待补齐 |
| Liquibase | 不作为当前正式方案 | 已退出首选 | 若未来重新引入，必须提交 ADR 说明原因 |
| 集成测试数据库 | PostgreSQL + Testcontainers | 已确定为测试基线 | 需在 Java 项目中执行验证 |

### 3.1 ORM 的推荐验证方向

本项目建议优先验证 **Spring Data JPA**，同时用同一组用例对照 **MyBatis**。原因不是预先认定 JPA 一定胜出，而是需要比较：

- JPA 对标准 CRUD、实体关系、事务和乐观锁的开发效率；
- MyBatis 对复杂 SQL、查询结果映射和 SQL 可审查性的控制能力；
- 两者在本项目记忆数据访问场景中的代码复杂度、调试难度和维护成本；
- 项目开发者能否理解并长期维护生成 SQL、映射和事务边界。

**在真实 PoC 执行并记录结果前，不把 JPA 或 MyBatis 标记为最终选型。**

### 3.2 Migration 工具决策

当前统一采用 Flyway 作为 Java Core 的 migration 工具方向。理由：

- FND-09 已规定 Flyway 由 Java Core 统一管理和执行；
- 使用按版本排序的 SQL migration，变更记录清晰，便于人工审查；
- 迁移脚本与应用代码一起进入版本控制和 CI；
- 不同时维护 Flyway 与 Liquibase 两套迁移体系。

但“决定使用 Flyway”不等于“Flyway 已在本项目成功运行”。必须完成第 6 节的真实 PostgreSQL 验证，才可将验证状态改为通过。

---

## 4. ORM 对照 PoC 设计

### 4.1 实验范围

使用相同的 PostgreSQL 表结构和相同业务用例分别实现 JPA、MyBatis 两个小型实验分支或独立 PoC 模块。不得在两个实验中使用不同的业务规则或不同的数据规模来比较。

建议实验实体：`poc_memory`。

建议字段：

| 字段 | 类型 | 约束/用途 |
|---|---|---|
| id | UUID | 主键 |
| user_id | UUID | 用户范围字段，非空 |
| content | TEXT | 记忆内容，非空 |
| category | VARCHAR(40) | 记忆分类 |
| status | VARCHAR(20) | 状态 |
| version | BIGINT | 并发更新版本号 |
| created_at | TIMESTAMPTZ | 创建时间 |
| updated_at | TIMESTAMPTZ | 更新时间 |

### 4.2 必须实现的相同用例

1. **Create：** 创建一条记忆，验证主键、默认值和时间字段。
2. **Read：** 根据 `id + user_id` 读取记录，禁止只按 id 读取后忘记用户归属校验。
3. **Update：** 更新 content/status，并验证更新时间。
4. **Delete：** 按 `id + user_id` 删除或执行本实验定义的删除操作。
5. **Filter：** 按 `user_id + status + category` 过滤。
6. **Pagination：** 按稳定排序字段分页，验证边界和排序一致性。
7. **Transaction rollback：** 在事务中先写入，再主动抛出异常；确认事务回滚后数据不存在。
8. **Optimistic locking：** 两个事务或两个并发更新尝试修改同一版本记录，验证冲突不会被静默覆盖。
9. **Complex query：** 实现一条包含多个过滤条件、排序和分页的查询，检查 SQL 可读性和维护难度。
10. **User isolation：** 使用两个不同 user_id，验证用户 A 的查询、更新、删除不能触及用户 B 的数据。

### 4.3 对照记录表

每项实验均填写真实结果，不得仅凭框架宣传资料评分。

| 维度 | JPA 记录 | MyBatis 记录 | 证据 |
|---|---|---|---|
| CRUD 实现复杂度 | 待执行 | 待执行 | 代码路径/提交 |
| 条件过滤与分页 | 待执行 | 待执行 | 测试报告 |
| 事务回滚 | 待执行 | 待执行 | 测试报告 |
| 乐观锁/并发更新 | 待执行 | 待执行 | 测试报告 |
| 复杂 SQL 可控性 | 待执行 | 待执行 | SQL 与映射文件 |
| SQL 可审查性 | 待执行 | 待执行 | SQL 日志/代码审查 |
| 测试便利性 | 待执行 | 待执行 | 测试代码/报告 |
| 调试难度 | 待执行 | 待执行 | 实验记录 |
| 学习与维护成本 | 待执行 | 待执行 | 人工评审记录 |
| 性能观察 | 待执行 | 待执行 | 同环境运行数据；非必要不做无意义微基准 |

### 4.4 评分方法

每个维度使用 1–5 分：1 表示明显不适合，3 表示可接受，5 表示明显适合。评分必须附一句实测理由和证据位置。建议权重：

- 正确性、事务和并发：30%
- 查询可控性与 SQL 可审查性：25%
- 实现与维护复杂度：20%
- 测试便利性：15%
- 学习成本：10%

分数只作为决策辅助，不替代安全、用户隔离、事务正确性等硬性门槛。任一方案未通过用户隔离或事务回滚测试，不得因总分较高而选用。

---

## 5. Flyway PoC 设计

### 5.1 目录与命名

建议 Java Core migration 目录：

```text
java-core/src/main/resources/db/migration/
```

版本命名：

```text
V1__create_poc_memory_table.sql
V2__add_memory_status_index.sql
```

约束：

- 每个 schema 变更创建新的版本脚本；
- 已在共享环境执行过的脚本不得修改；
- 历史脚本错误通过新增版本迁移修复；
- migration 由 Java Core 的 Flyway 配置统一执行；
- migration 账号与 Java runtime 账号分离；
- 不允许 Python AI Service 使用 migration 账号或 Java 权威业务数据库凭据。

### 5.2 最小迁移实验

实验至少包含以下阶段：

**V1：** 创建 `poc_memory` 表、主键、非空约束和必要字段。  
**V2：** 增加一个索引或新增字段，验证后续版本迁移。  
**V3（失败实验，仅隔离测试数据库）：** 有意构造一个会失败的迁移，验证 Flyway 和发布流程的失败行为；失败脚本不得进入正常主分支发布序列。

### 5.3 必须验证的行为

1. 空 PostgreSQL 数据库启动时，Flyway 自动执行 V1。
2. 再次启动时，已执行的 V1 不会重复执行。
3. 增加 V2 后，数据库从 V1 正确升级到 V2。
4. Flyway schema history 记录版本、脚本和执行状态。
5. V3 失败时，应用启动/迁移流程按预期失败，不继续执行后续版本。
6. 检查失败后的真实数据库状态和 schema history；不能假设所有数据库 DDL 都能回滚。
7. 使用独立 migration 账号执行 DDL；Java runtime 账号只能执行业务所需 DML，不能随意创建/修改表结构。
8. 从干净数据库重新执行全部 migration，结果可重复。

### 5.4 失败处理原则

- 迁移失败立即停止后续迁移和发布。
- 保留错误日志和 Flyway schema history，检查数据库实际状态。
- 不得为了“让程序启动”直接删除 schema history 或手工篡改迁移记录。
- 不修改已经在共享环境执行过的历史版本脚本。
- 优先新增前向修复 migration；破坏性变更必须有备份和恢复方案。
- 紧急手工 SQL 必须记录操作者、时间、原因、SQL、影响范围和后续校准迁移，并补自动化验证。

---

## 6. PoC 执行环境与步骤

### 6.1 环境

- Java 版本：以仓库当前 Java toolchain 配置为准，不在本文虚构具体版本。
- 构建：沿用仓库已建立的 Gradle 构建体系。
- 数据库：PostgreSQL Testcontainers 容器；本地开发可使用独立 Docker PostgreSQL。
- 测试：JUnit 5、Spring Boot Test、Testcontainers。
- Migration：Flyway。
- 所有实验只使用合成测试数据，不使用真实用户数据。

### 6.2 执行步骤

1. 从项目 Git 仓库当前 `main` 拉取最新代码或下载 ZIP。
2. 在 `java-core` 中创建独立 PoC 包/模块，避免污染正式 Memory 业务模块。
3. 建立同一份 `poc_memory` schema 和测试数据。
4. 实现 JPA 版本的 10 项用例并运行测试。
5. 实现 MyBatis 版本的同样 10 项用例并运行测试。
6. 导出两套测试结果、关键 SQL、代码路径和人工维护性评价。
7. 配置 Flyway migration，使用 Testcontainers PostgreSQL 执行 V1、V2、失败迁移和干净库重建。
8. 验证 migration 与 runtime 数据库账号权限隔离。
9. 汇总结果，完成 ORM ADR 和 Flyway 验证记录。
10. 将 PoC 代码、测试报告和 ADR 一并提交 GitHub，供 FND-10 复核。

### 6.3 建议的测试命令

以下命令以仓库实际 Gradle wrapper 和模块目录为准；若项目目录名称不同，按现有 `settings.gradle`/`build.gradle` 调整，不要另建第二套构建体系。

```bash
./gradlew test
```

Windows PowerShell：

```powershell
.\gradlew.bat test
```

如果 Testcontainers 无法启动，必须记录 Docker/容器运行环境错误；不能把跳过集成测试视为通过。

---

## 7. 验收标准（Definition of Done）

### 7.1 ORM 验收

- [ ] JPA 与 MyBatis 使用同一 schema、同一业务用例完成对照。
- [ ] CRUD、过滤、分页测试通过。
- [ ] 事务回滚测试通过。
- [ ] 乐观锁/并发更新行为有测试证据。
- [ ] 用户范围隔离测试通过。
- [ ] 复杂查询 SQL 可审查，结果正确。
- [ ] 记录两种方案的实现复杂度、调试难度、测试便利性和维护成本。
- [ ] 由 PoC 结果选定唯一 ORM，并更新 ADR-006。

### 7.2 Flyway 验收

- [ ] 空库 migration 成功。
- [ ] 重复启动不重复执行历史版本。
- [ ] 新版本 migration 升级成功。
- [ ] 失败 migration 会阻止后续流程。
- [ ] 检查并记录失败后的实际数据库状态和 schema history。
- [ ] migration 与 runtime 账号权限隔离测试通过。
- [ ] 从空库重建成功。
- [ ] migration 脚本经人工审查，历史脚本不可变规则写入仓库规范。

### 7.3 交付物

- [ ] PoC 源码和可复现运行说明。
- [ ] JPA/MyBatis 对照表与测试报告。
- [ ] Flyway migration 脚本和测试报告。
- [ ] ORM 最终 ADR。
- [ ] Flyway 验证记录。
- [ ] FND-09 中对应“待补齐证据”更新为有证据的状态。
- [ ] FND-05 与 FND-10 的依赖状态同步更新。

**只有上述硬性验收项全部完成，FND-03 才能标记为“完成”。**

---

## 8. 与其他任务的关系

- **FND-02：** 提供 monorepo、Java Gradle 构建和依赖锁定基础。
- **FND-03：** 本文任务；产出 ORM 选择与 Flyway 验证证据。
- **FND-05：** 在 ORM 和数据库方案确定后，建立正式 Java 单测/集成测试基架。
- **FND-09：** 已确定 Java 数据所有权与 Flyway 管理原则；本任务补充实际运行证据。
- **FND-10：** 复核本任务的 PoC 报告和 ADR，关闭架构风险后再无条件冻结相关基线。
- **Slice 1：** 使用最终选定的 ORM 与 Flyway 实现最小记忆保存/读取闭环。

---

## 9. 当前结论与状态声明

### 已完成的文档决策

- PostgreSQL 为目标主数据库。
- Java Core 是权威业务数据唯一管理者。
- Repository/Port 与具体持久层 Adapter 分离。
- Flyway 是当前统一 migration 工具方向；不并行引入 Liquibase。
- ORM 必须经过 JPA/MyBatis 同场景 PoC 后再冻结。
- Testcontainers PostgreSQL 是集成测试基线。

### 尚未完成的实际验证

- JPA 与 MyBatis 的真实代码对照和测试运行。
- Flyway 在本项目 Java Core 中的真实 migration 执行。
- migration/runtime 数据库账号权限隔离测试。
- 失败迁移后的真实数据库状态检查。

**因此，本文件是完整的 FND-03 决策与执行规范，不是 PoC 已通过的证明。** 当前 FND-03 状态应记录为：`设计与执行方案已补齐 / PoC 待执行 / 暂不可关闭`。

完成真实执行后，必须把命令、运行环境、测试结果、失败记录、Git commit 和报告链接补入本文件第 4、5、7 节，再将状态改为“已完成”。
