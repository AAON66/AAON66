<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/night.jpg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/day.jpg">
  <img src="./assets/day.jpg" width="100%" alt="Hello, I’m Aaron. 书桌旁，戴着金铃铛的灰虎斑猫正仰头看一架纸飞机。">
</picture>

### AI Agent 工程师 · AI Agent Engineer

我负责企业 **AI Agent 与 SaaS** 的端到端交付。把业务流程、角色权限和审批规则梳理成系统需求，再完成 Agent 编排、系统集成、全栈开发与验收。

<p lang="en">I design and deliver <strong>enterprise AI agents and SaaS</strong>, from mapping business processes and defining acceptance criteria to full-stack development, integration, and testing.</p>

<details lang="en">
<summary>English · Delivery and technical skills</summary>

#### What I’ve delivered

**Business workflows.** Defined roles, business rules, approval steps, and exceptions, then implemented them as workflows with explicit state transitions and testable acceptance criteria.

**Agents that carry out business tasks.** Combined knowledge retrieval, tool calls, and authorization in the same conversation. Users can query business data and submit requests, confirm key actions before execution, and trace the result afterward.

**Enterprise SaaS.** Built workspaces for multiple user roles, operational dashboards, and third-party integrations. Implemented conflict previews and idempotent batch updates, plus background jobs with visible status and retries for failed work.

#### Technical architecture

- **Agent runtime and controlled execution** · Persist run state and events in PostgreSQL, dispatch jobs through a transactional outbox and Redis/ARQ, and support cancellation and event replay over SSE. Separate write proposals from execution, recheck permissions and object scope before applying changes, and record individual results for batch operations.
- **Knowledge and model governance** · Version agent configurations, skills, and published knowledge. Scope retrieval to authorized sources and attach citations. Test provider capabilities and bind models by task. Support evaluation, release, withdrawal, and rollback.
- **Ranking and real-time voice** · Build ranking pipelines with rule-based screening, semantic matching, model reranking, and listwise calibration. Connect speech recognition and synthesis to WebSocket sessions, then generate versioned assessments with supporting evidence for human review.
- **Multi-tenant SaaS and AI billing** · Bind tenant context to database transactions, enforce access with RBAC and PostgreSQL row-level security on selected tables, and separate customer workspaces from platform operations. Use versioned pricing to reserve funds before a call, settle against actual usage, and reconcile exceptions against the ledger.
- **Workflow and integration design** · Model stage transitions, approval prerequisites, and data scope in the backend. Track third-party synchronization through Webhook deliveries and asynchronous jobs with statuses, receipts, and retries.
- **Full-stack delivery and operations** · Use FastAPI and async SQLAlchemy for backend services, and React, TypeScript, and TanStack Router/Query for workspaces. Verify frontend, API, worker, and schema changes with regression tests, smoke checks, and documented rollback procedures.

</details>

#### 落地成果

**把业务规则变成可执行流程**  
梳理角色职责、业务规则、审批节点和异常分支，将它们落实为明确的系统状态与流转条件，并把验收标准写进测试用例。

**让 Agent 参与业务办理**  
把知识检索、工具调用和权限校验接进同一条对话流程。用户可以在会话中查询业务数据、发起申请，关键操作经确认后再执行，结果可追溯。

**构建企业级 SaaS**  
实现多角色工作台、管理看板与第三方系统集成。批量导入支持冲突预览和幂等更新，后台任务支持进度查询与失败重试。

<details>
<summary>技术能力 · AI 与系统架构</summary>

- **Agent 运行时与受控执行** · 用 PostgreSQL 持久化运行状态和事件，基于事务 Outbox 与 Redis/ARQ 分发任务，支持取消和 SSE 事件回放。将写入拆成提案与执行，提交前复核权限和操作对象，批量操作返回逐项回执。
- **知识与模型治理** · 对 Agent 配置、技能和知识快照做版本管理，按权限检索并附上来源引用。按任务绑定模型，探测供应商能力，支持评测、发布、撤回和回滚。
- **多阶段排序与实时语音** · 实现规则筛选、语义匹配、模型重排和列表校准组成的排序管线。用 WebSocket 串联语音识别、语音合成与会话状态，异步生成评估，保留证据和历史版本供人工复核。
- **多租户 SaaS 与 AI 计费** · 在数据库事务中绑定租户上下文，用 RBAC 和关键表的 PostgreSQL 行级安全（RLS）控制访问，区分企业工作台与平台运营端。按定价版本预占额度，根据实际用量结算，保留账本供异常对账。
- **业务流程与系统集成** · 在服务端建模状态流转、审批前置条件和数据范围。通过 Webhook 与异步任务同步外部系统，记录投递状态与回执，并支持失败重试。
- **全栈交付与运维** · 用 FastAPI 和 SQLAlchemy Async 构建服务，用 React、TypeScript 和 TanStack Router/Query 构建工作台。对前端、API、Worker 和数据库变更做回归与冒烟验证，并维护回滚方案。

</details>
