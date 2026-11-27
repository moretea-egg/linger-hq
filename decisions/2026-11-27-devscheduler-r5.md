# DevScheduler r5 研发调度目标基线

Jiachen 与 Dr.Shell 确认以 r5 作为首版研发调度的目标基线，待 Jiachen 审阅后纳入 `moretea-egg/linger-hq`。本文界定目标职责、执行边界与验收门禁，不代表对应 Bot、Runner 或能力已在当前环境创建或部署；原有[#1](https://github.com/moretea-egg/linger-hq/issues/1)与[#2](https://github.com/moretea-egg/linger-hq/issues/2)开放中的运行身份验收单不因本文件入仓而关闭或视为通过。

## 目标基线口径

- **Dr.Shell（唯一需求入口与总协调）**：保留在个人侧承担需求接收、跨项目协调与向 Jiachen 汇报，不切到 `linger` Worker，也不绕开 DevScheduler 直派研发工单或替 Jiachen 批准。
- **DevScheduler（待建 / 首版唯一研发调度 Bot）**：目标部署于 Mac Studio 专用普通账户 `linger` 侧，负责按授权建票、更新台账摘要、裁剪最小上下文派工、汇总原始证据、判定阶段达标并提交人工复核或升级；不写业务代码、不自验、不自行关票、合并或发布。
- **Jev（待实装 / 路由与裁剪组件）**：按已批准 Spec 的结构化特征匹配互斥能力目录，裁剪本阶段必需工具与制品并记录路由回执。首版先用 `LocalRuleRouter` 跑影子模式对照，不开启自动派单，暂不上线 `TypeSafe Choice`。出现 `conflict`、`no_match`、`unavailable` 或 `needs_clarification` 时停止派工并进入 `awaiting_human`。
- **Runner（待实装 / 01 域确定性执行组件，非智能 Bot）**：作为唯一执行入口执行白名单校验、只读沙箱与 worktree 隔离、120 秒原生会话看门狗、进程树退出证明取证及幂等回写；不做业务判断或编写业务代码。

## 四域与五阶段护栏

- **四域分离**：`01`（Bot 编排与受控执行）、`02A`（分析与编码）、`03`（显式状态与版本化制品）、`02B`（测试与独立验收）。`02A` 与 `02B` 只通过 `03` 交接版本化 Spec、Code Analysis 报告、固定 SHA 与原始证据，CLI 不直连其他 CLI、不跨阶段共享对话；`linger-hq` 只存工单状态摘要与受控证据引用，业务代码、分支与 PR 留在业务仓 `biz_repo`。
- **五阶段路由**：阶段 `1` 使用只读 `codex` 写 Spec 与审架构；实现阶段在 `2`（`agy acp`，复杂前端）与 `3`（`pi` 加本机 Kapitsa，常规实现）之间互斥二选一；随后依次进入 `4A`（`agy acp` 独立新会话写测或修红灯，测试与修复变更分离）、`4B`（本机 Runner 零模型额度跑白名单命令及 headless Playwright）、`5`（跨实现与 `4A` 作者家族并集的独立只读验收；阶段 `2` 强制使用 `codex`）。
- **硬限制与状态门禁**：
  - `agy acp` 只走本机官方 stdio JSON-RPC，设 `AGY_CLI_DISABLE_AUTO_UPDATE=true`，剥离宿主 `GEMINI_API_KEY` 与 `GOOGLE_*`，固定本机官方登录态，禁止 OAuth 提取、反代、`/logout`、换号或自动切 API；`Failed to rebuild agent:` 一律判失败；`interaction_*` 与未知交互进入 `awaiting_human` 且回执严格绑定原请求。阶段 `2` 与 `4A` 共用 Runner 受管池，跨票合计硬上限 **4**（不另设软上限 2），同票与同会话串行。
  - 同一 `CODEX_HOME` 由 Runner 共享启动锁串行化 `codex` 启动与初始化；连续 120 秒无有效协议帧触发停止核验，拿不到进程树退出证明即标为 `liveness = unverifiable` 与 `status = frozen`，保留租约、端口和占位并立即升级 Jiachen，不等三次失败。
  - 每票独占分支、worktree、工作目录与端口；`.env*` 仅做 APFS CoW 私有拷贝且不进入台账与证据；禁用 `git worktree remove --force`。
  - `infra_failure_count`（第 3 次熔断）与 `fix_round_count`（最多 3 轮，第 3 轮仍红暂停）各自按票独立去重计数；新增或补写的回归测试须在隔离副本中证明去修复后同业务断言失败、恢复后通过。
  - 仅在已过 4B/5、准备合入 `main` 且获批适用时，才可运行 GitHub Actions 干净环境终检；CI 通过与合 PR 均不替代阶段 5 或关票验收。证据齐全后仅记为 `ready_for_close_review`，待 Jiachen 确认并由有权人实际关票留证后才记为 `closed`。

## 延后与排除项

- **Wiki Bot**：延后至 `DevScheduler` 在隔离试跑验证通过后再另行建设，届时仅接收新仓 Code Analysis 基线、ADR 与里程碑复盘作为原始资料，由平台编译，不处理日常工单，也不作为直写 Wiki 正文的入口。
- **拓扑外角色**：`Dr Eggy`、`Dr Crane` 与 `Grok Bot` 不在研发执行拓扑内。
- **自动操作边界**：首版不自动合并、不自动部署、不定时轮询工单、不自动引入外部工具、账号或额度。

## 当前落地状态

| 项目 | 当前状态 | 说明 |
| --- | --- | --- |
| r5 文档基线 | 目标设计定稿，待入仓 | 规则、装配清单与目标策略 JSON 已对齐并等待 Jiachen 审阅提交。 |
| `DevScheduler` Bot | 未创建 | 需在 Linger 界面选定 `linger` 侧 Computer 后创建并完成配置核对。 |
| `linger` 侧 CLI 与 Code Analysis 预检 | 待执行 | `codex`、`agy acp`、`pi` + Kapitsa 与无头只读 Code Analysis 均须按装配清单逐项实测留证。 |
| `03` 状态层、Runner 与 Jev `LocalRuleRouter` | 未实装 | 属核心硬边界工程项，缺任一硬边界前不启动自动调度。 |
| `R5-01`–`R5-17` 最小试跑对照 | 未运行（`not_run`） | 共 17 项验收对照用例，当前仅作验收规约，尚无运行通过证据。 |
| `Wiki Bot` | 预留槽位，暂缓建设 | 须待 `DevScheduler` 试通后再启动。 |

## 配套文档

- [r5 规则（判定准绳）](../docs/devscheduler-r5/rules.md)
- [r5 装配清单与 System Prompt](../docs/devscheduler-r5/config.md)
- [r5 目标策略 JSON](../docs/devscheduler-r5/policy.json)
- [研发团队卡（r5 目标态）](../teams/dev-team.md)
- [2026-11-21：协调者与本地 Worker 的账户验收](./2026-11-21-coordinator-workers.md)
