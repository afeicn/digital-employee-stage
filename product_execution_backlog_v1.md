# 数字员工平台实施 Backlog（V1）

> 日期：2026-02-15  
> 关联文档：`/Users/lianjia/88workspace/75DEP/product_design_full_v1.md`

## 0. 基线约束（执行必须遵守）

- 产品形态：Marketplace First（先闭环，再扩能力）
- 首发场景：招聘初筛专员（唯一 P0 业务技能）
- 计费规则：`1元 = 10积分`
- 套餐策略：不设 Lite，仅 `按量 + Pro + Ultra`
- 订阅护栏：`U`（月畅用触发值）+ `B`（5小时积分桶）+ `T`（月风控阈值）
- API 统一前缀：`/api/v1`

## 1. 发布目标（MVP）

- P0 功能完成率 = 100%
- 计费准确率 >= 99.95%
- 任务失败自动补偿成功率 >= 99%
- 关键链路自动化测试通过率 >= 95%
- 试点客户（5-10家）可连续运行 2 周无 P0 阻断故障

## 2. Epic 优先级（RICE 快速版）

| Epic | Reach | Impact | Confidence | Effort | Score | 优先级 |
|---|---:|---:|---:|---:|---:|---|
| EPIC-03 计费与积分引擎（U/B/T） | 1000 | 3.0 | 0.85 | 6 | 425 | P0 |
| EPIC-02 任务提交与执行闭环 | 900 | 3.0 | 0.80 | 7 | 309 | P0 |
| EPIC-01 市场与雇佣流程 | 1000 | 2.0 | 0.90 | 7 | 257 | P0 |
| EPIC-04 Skill 供应商后台 | 400 | 2.0 | 0.80 | 5 | 128 | P0 |
| EPIC-05 权限、审计与风控 | 1000 | 2.0 | 0.85 | 9 | 189 | P0 |
| EPIC-06 可观测与运营后台 | 600 | 1.5 | 0.80 | 6 | 120 | P1 |

## 3. Epic 拆解（Epic -> Story -> Task）

## 3.1 EPIC-01 市场与雇佣流程（P0）

### User Story

- US-01：作为 HR，我可以浏览和搜索数字员工，快速找到招聘初筛专员。
- US-02：作为 HR，我可以查看详情页价格、能力边界、预估积分消耗并下单雇佣。
- US-03：作为系统，我在雇佣成功后自动生成工号/工卡/形象照。

### Engineering Tasks

- API：
  - `GET /api/v1/skills`
  - `GET /api/v1/skills/:skillId`
  - `POST /api/v1/employments`
  - `GET /api/v1/employments`
- Web：
  - 市场页（列表、筛选、搜索）
  - 详情页（能力卡片、价格明细、预计积分）
  - 雇佣确认弹层与结果页
- 资产服务：
  - 工号生成规则（租户唯一）
  - 工卡模板渲染
  - 默认形象照生成策略

### 验收标准

- 搜索与筛选组合延迟 P95 < 400ms
- 下单后 3 秒内返回雇佣结果
- 工号在同租户内唯一，不可重复

## 3.2 EPIC-02 任务提交与执行闭环（P0）

### User Story

- US-04：作为 HR，我可以上传简历批次并绑定岗位规则创建任务。
- US-05：作为 HR，我可以查看任务进度、失败原因并重试。
- US-06：作为 HR，我可以下载筛选报告（候选人评分与短评）。

### Engineering Tasks

- API：
  - `POST /api/v1/tasks/screening`
  - `GET /api/v1/tasks`
  - `GET /api/v1/tasks/:taskId`
  - `POST /api/v1/tasks/:taskId/retry`
  - `GET /api/v1/tasks/:taskId/export`
- Runtime：
  - 执行链：解析 -> 初筛 -> 短评 -> 报告聚合
  - 幂等任务键：`tenantId + taskId + step`
  - 失败补偿与重试队列
- Web：
  - 任务创建页（上传、规则选择、消耗预估）
  - 任务列表页（状态过滤）
  - 结果页（明细+导出）

### 验收标准

- 100 份简历批处理交付时长 P95 <= 15 分钟
- 失败任务可一键重试，且不会重复扣费
- 单任务明细可追踪到每份简历结果

## 3.3 EPIC-03 计费与积分引擎（P0）

### User Story

- US-07：作为用户，我可以按量付费且查看实时积分余额与流水。
- US-08：作为订阅用户，我遵循 `U/B/T` 规则，超阈值时系统触发保护策略。
- US-09：作为财务/管理员，我可以按任务对账并导出账单。

### Engineering Tasks

- API：
  - `GET /api/v1/billing/points-account`
  - `GET /api/v1/billing/ledger`
  - `POST /api/v1/billing/recharge`
  - `POST /api/v1/billing/subscriptions`
  - `GET /api/v1/billing/subscriptions/current`
  - `GET /api/v1/billing/statements`
- Billing Core：
  - 任务前预估（估算）
  - 任务后结算（确认扣费）
  - 失败回滚（自动冲正）
  - `B` 速率桶检查、`T` 风控阈值检查
  - `U` 状态机（Metered -> Unlimited -> Guarded）
- Web：
  - 计费中心（余额、流水、订阅、账单）

### 验收标准

- 任意任务有且仅有一条最终扣费记录（冲正单独记录）
- 对同一任务重复回调不重复扣费（幂等）
- 账单总额与流水汇总误差 = 0

## 3.4 EPIC-04 Skill 供应商后台（P0）

### User Story

- US-10：作为供应商，我可以上传 Skill 包并提交审核。
- US-11：作为平台运营，我可以审核上架、驳回并给出原因。
- US-12：作为供应商，我可以回滚到稳定版本。

### Engineering Tasks

- API：
  - `POST /api/v1/provider/skills`
  - `POST /api/v1/provider/skills/:skillId/versions`
  - `POST /api/v1/ops/skills/:skillId/review`
  - `POST /api/v1/provider/skills/:skillId/rollback`
- 数据：
  - Skill 元数据表、版本表、审核记录表
- Web：
  - 供应商工作台（上传、版本、审核状态）
  - 运营审核台（待审、通过、驳回）

### 验收标准

- 每次发布都可追踪到版本号与变更说明
- 回滚操作 1 分钟内生效
- 审核日志完整留痕（操作人、时间、理由）

## 3.5 EPIC-05 权限、审计与风控（P0）

### User Story

- US-13：作为企业管理员，我可管理成员角色与权限。
- US-14：作为平台运营，我可以查看风控命中和处置记录。
- US-15：作为审计角色，我可以查询关键操作日志。

### Engineering Tasks

- 认证与授权：
  - JWT 双 token（沿用既有架构）
  - RBAC（企业管理员、HR 操作员、供应商、运营）
  - 租户隔离策略（所有业务表含 `tenant_id`）
- 风控：
  - `T` 命中策略
  - 异常调用频次检测
  - Guarded 队列与解封流程
- 审计：
  - 关键动作统一记录（雇佣、任务执行、扣费、回滚、审核）

### 验收标准

- 跨租户访问 100% 拦截
- 权限变更实时生效
- 审计日志支持按租户和时间窗口检索

## 3.6 EPIC-06 可观测与运营后台（P1）

### User Story

- US-16：作为运营，我可查看任务成功率、计费争议率、Guarded 命中率。
- US-17：作为工程，我可快速定位任务链路与失败根因。

### Engineering Tasks

- 指标面板：
  - North Star：月有效交付量
  - 质量：任务成功率、结果退回率
  - 商业：按量->Pro、Pro->Ultra 转化
- 可观测：
  - 请求追踪 ID 贯穿 API + Runtime + Billing
  - 关键告警（任务积压、扣费失败、回滚失败）

### 验收标准

- P0 告警可在 5 分钟内触发
- 任意失败任务可在 2 分钟内定位链路节点

## 4. 12 周排期（执行版）

| 周 | 目标 | 交付物 |
|---|---|---|
| W1 | 需求冻结 + 技术方案冻结 | API 草案、数据模型草案、任务状态机 |
| W2 | 交互冻结 + 测试计划冻结 | 页面原型、测试矩阵、验收清单 |
| W3 | EPIC-01 开发 | 市场页+详情页+雇佣 API |
| W4 | EPIC-02 开发（1） | 任务创建、任务列表、执行主流程 |
| W5 | EPIC-02 开发（2） | 结果页、导出、重试与补偿 |
| W6 | EPIC-03 开发（1） | 积分账户、流水、充值 |
| W7 | EPIC-03 开发（2） | `U/B/T` 状态机、订阅结算 |
| W8 | EPIC-04 开发 | Skill 上传、审核、版本回滚 |
| W9 | EPIC-05 开发 | RBAC、审计日志、风控队列 |
| W10 | 集成联调 + 修复 | 端到端链路演练、性能调优 |
| W11 | 试点灰度 | 5-10 家客户试点，问题闭环 |
| W12 | 公测发布 | 价格页、帮助中心、运营看板 |

## 5. MVP 最小 API 清单（供 OpenAPI 初始化）

### Marketplace / Employment

- `GET /api/v1/skills`
- `GET /api/v1/skills/:skillId`
- `POST /api/v1/employments`
- `GET /api/v1/employments`

### Task Runtime

- `POST /api/v1/tasks/screening`
- `GET /api/v1/tasks`
- `GET /api/v1/tasks/:taskId`
- `POST /api/v1/tasks/:taskId/retry`
- `GET /api/v1/tasks/:taskId/export`

### Billing

- `GET /api/v1/billing/points-account`
- `GET /api/v1/billing/ledger`
- `POST /api/v1/billing/recharge`
- `POST /api/v1/billing/subscriptions`
- `GET /api/v1/billing/subscriptions/current`
- `GET /api/v1/billing/statements`

### Provider / Ops

- `POST /api/v1/provider/skills`
- `POST /api/v1/provider/skills/:skillId/versions`
- `POST /api/v1/provider/skills/:skillId/rollback`
- `POST /api/v1/ops/skills/:skillId/review`

## 6. 数据模型增量（Prisma 草案）

- `tenant`
- `user`
- `role_binding`
- `skill`
- `skill_version`
- `skill_review_log`
- `employment`
- `screening_task`
- `screening_task_item`
- `screening_result`
- `points_account`
- `points_ledger`
- `subscription`
- `billing_statement`
- `risk_event`
- `audit_log`

关键要求：

- 全业务表必须带 `tenantId`
- 软删除统一 `isDeleted + deletedAt`
- 所有金钱/积分字段统一 decimal 或 bigint（避免浮点误差）
- 所有任务结算动作必须支持幂等键

## 7. 测试矩阵（首版）

- 单元测试（API/Service/Billing Core）：覆盖计费、风控状态机、回滚逻辑
- 集成测试（API + DB + Runtime Mock）：覆盖雇佣、任务、账单链路
- E2E 测试（Web + API）：覆盖“雇佣 -> 提交任务 -> 查看结果 -> 对账”
- 压测：100 份简历批任务并发场景，验证 P95
- 安全测试：租户隔离、越权访问、敏感字段脱敏、审计留痕

## 8. DoD（Definition of Done）

- 每个 Story 具备：
  - 业务验收标准
  - API 文档与错误码
  - 自动化测试
  - 观测指标与日志
  - 回滚策略
- 所有 P0 Story 通过 UAT 后才可进入发布候选版本

## 9. 下一步建议（直接可执行）

1. 基于本文件建立 Jira/Linear：先建 6 个 Epic，再按 Story 拆任务。
2. 先落 `EPIC-03`（计费核心）与 `EPIC-02`（执行闭环）的技术 Spike。
3. 在 `/apps/api` 建 OpenAPI 草稿与 Prisma schema 草稿，作为 W1 交付物。
