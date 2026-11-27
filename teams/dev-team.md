# 团队卡：Linger 研发团队（DevScheduler r5 目标态）

> 状态说明：本团队卡记录 r5 目标分工与约束。除 `Dr.Shell` 与原有已建仓库/连接外，`DevScheduler`、`Wiki Bot`、`Jev` 与 `Runner` 当前均处于**待建或待实装**状态，尚未上线运行；`R5-01`–`R5-17` 尚未运行。

团队名称：Linger 研发团队（DevScheduler r5）
负责哪些需求：经 Dr.Shell 汇入且获 Jiachen 明确授权的研发项目需求（按版本化 Spec、固定 SHA、独立测试原证与跨家族验收闭环推进，台账记于 `moretea-egg/linger-hq`，代码与 PR 留在对应业务仓 `biz_repo`）。
不负责哪些需求：未获范围/权限/费用授权的需求；不自动合并 PR、不自动部署发布、不定时轮询工单、不绕过门禁直接接管日常桌面/浏览器。
负责人：Jiachen（最终决策者：决定范围、权限、费用、发布、模型/版本及重大路由调整、合并与关票）；Dr.Shell（唯一需求入口与跨项目总协调，运行中，留在个人侧负责收口与汇报，不直接派单给研发 CLI）；DevScheduler（待建：首版研发线唯一调度 Bot，负责按 r5 管票、经 Jev 裁剪派工、汇总原证、判定阶段达标并呈交人审/升级）。
执行人：
- Jev（待实装组件：按 Spec 结构化特征匹配互斥能力目录并做最小上下文/工具裁剪，首版 `LocalRuleRouter` 影子模式运行）
- Runner（待实装确定性执行组件，**非智能 Bot**：执行白名单校验、进程与 worktree 隔离、120s 看门狗、退出证明取证、4B 零模型额度测试执行与台账幂等回写）
- 阶段 1 只读 `codex`（写 Spec、拆单、解读 Code Analysis 报告，同 `CODEX_HOME` 共享启动锁）
- 阶段 2 `agy acp`（复杂前端实现，本机官方 stdio，与 4A 共用受管池合计硬上限 4，单票与同会话串行）
- 阶段 3 `pi` + 本机 Kapitsa（常规实现，目标默认 4 槽，服从预检与当下空槽，不注入 Code Analysis 报告）
- 阶段 4A `agy acp` 独立新会话（仅在授权范围内写测脚与修红灯，测试与修复变更可分离）
- 阶段 4B 本机 Runner（无头运行仓库白名单确定性测试与 Playwright 专用 profile/端口，零模型调用）
- Code Analysis（Mac Studio 独立 `linger` 账户无头只读扫仓；新仓摸底与架构变更 PR 验收前必跑，报告先落 `03`）
独立验收人：阶段 5 由与「实现作者 + 4A 作者」家族并集互斥的独立只读评审执行（阶段 2 前端票强制使用只读 `codex` 并独立审 4A 测脚；去修复对照须证明同业务断言失败/恢复后绿；无合格评审时升级而不降级）；最终关票由 Jiachen 复核确认并由有权人留回执关闭（现有开放中的 [#1](https://github.com/moretea-egg/linger-hq/issues/1)、[#2](https://github.com/moretea-egg/linger-hq/issues/2) 运行身份单待独立收口）。
输入资料与交付物：输入仅限授权工单、版本化 Spec、固定基准 SHA、Code Analysis 报告（`pi` 禁用）与经 Jev 裁剪的最小上下文块；`02A` 与 `02B` 仅通过 `03` 显式状态与版本化制品交接，禁止跨阶段传递 CLI 对话。交付物包括业务仓分支/PR 与固定候选 SHA、`03` 受控原始测试日志/退出码/截图录屏/退出证明，以及 `linger-hq` 台账状态摘要与受控引用（不含业务代码、完整会话、凭证、登录态或私有 `.env*`）。
需要人工审批的操作：范围/权限/费用/模型版本/重大路由变更；`Jev` 路由出现 `conflict`、`no_match`、`unavailable`、`needs_clarification`；ACP `interaction_*` 或未知交互请求；`liveness = unverifiable` 触发 `frozen` 后的恢复与重试；触及第 3 次基建失败熔断或第 3 轮红灯修复上限；适用且合 `main` 前的 GitHub Actions 终检；实机独占验收；业务仓合 PR、发布部署与 `ready_for_close_review` 到 `closed` 的最终关票。
交接：先更新 `03` 持久状态、退出证明与 `linger-hq` 工单摘要（含固定 SHA 与受控证据引用），再由 DevScheduler 按门禁结果派往下一阶段或经 Dr.Shell 呈交 Jiachen 复核；若停止核验拿不到退出证明，立即冻结工作树与端口占位并升级。

## 角色、组件与当前状态

| 角色 / 组件 | 类型与定位 | 职责与核心限制 | 当前状态 |
| --- | --- | --- | --- |
| Dr.Shell | 协调 Bot（个人侧） | 唯一需求入口、跨项目协调与向 Jiachen 汇报；不切 `linger` Worker，不直派研发 CLI 或替人拍板 | 运行中 |
| DevScheduler | 研发调度 Bot（目标 `linger` 侧） | 研发线唯一调度；管票、经 Jev 裁剪派工、汇总原证、判达标与升级；不写代码、不自验、不关票 | 待建 |
| Jev | 路由与裁剪组件（非独立派单 Bot） | 结构化特征匹配互斥目录并裁剪出站；首版 `LocalRuleRouter` 影子对照，不上 `TypeSafe Choice` | 待实装 |
| Runner | 01 确定性执行组件（非智能 Bot） | 白名单、只读/worktree 沙箱、120s 看门狗、退出证明、4B 零模型跑测、幂等回写 | 待实装 |
| `codex` | CLI 池（阶段 1 / 适用阶段 5） | 只读 Spec/架构审查与前端独立验收；原生会话，同 `CODEX_HOME` 共享启动锁 | 待预检（对应 `#1`） |
| `agy acp` | CLI 池（阶段 2 / 阶段 4A） | 本机官方 stdio JSON-RPC；2 与 4A 受管池合计硬上限 4，单票与同会话串行，禁自更新与宿主 API 注入 | 待预检 |
| `pi` + Kapitsa | CLI 池（阶段 3） | 常规业务编码；目标默认 4 槽（服从预检与空槽）；绝不注入 Code Analysis 报告 | 待预检（对应 `#2`） |
| Code Analysis | 无头只读诊断任务 | `linger` 账户无头只读扫仓；新仓与架构变更 PR 必跑，报告先落 `03` 再由 `codex` 解读 | 待预检 |
| Wiki Bot | 后续协作 Bot | 仅收新仓基线、ADR 与复盘供平台编译；不碰日常工单，不直写 Wiki 正文 | 待建（预留槽位） |
| Dr Eggy / Dr Crane / Grok Bot | 拓扑外角色 | 不参与研发执行流水线 | 不在执行拓扑内 |

## 参考文档

- [研发团队卡模板](./TEMPLATE.md)
- [2026-11-27：DevScheduler r5 研发调度目标基线](../decisions/2026-11-27-devscheduler-r5.md)
- [r5 规则（判定准绳）](../docs/devscheduler-r5/rules.md)
- [r5 装配清单与 System Prompt](../docs/devscheduler-r5/config.md)
- [r5 目标策略 JSON](../docs/devscheduler-r5/policy.json)
