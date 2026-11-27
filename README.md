# linger-hq

Jiachen 和 Dr.Shell 的团队工作记录以这个私有仓库为准。原有的 `moretea-egg/hq` 保持独立；其中的任务和权限不自动沿用。

## 任务记录

在 [Issues](https://github.com/moretea-egg/linger-hq/issues) 用需求单记录目标和验收标准，用关联的子任务单记录负责人、进度、产出和验收结论。交接前先更新任务单。

[状态标签](labels.json)区分排队、执行、待验收、完成、阻塞和待批准。组队时用[团队卡模板](teams/TEMPLATE.md)记录分工；模板本身不代表已经任命成员。

## 已确认的决定

[2026-11-27：DevScheduler r5 研发调度目标基线](decisions/2026-11-27-devscheduler-r5.md)

[2026-11-21：协调者与本地 Worker 的账户验收](decisions/2026-11-21-coordinator-workers.md)

[2026-11-21：何时可以直接开工](decisions/2026-11-21-task-start.md)

[2026-11-21：工作记录存放位置与环境准备](decisions/2026-11-21-setup.md)

## 研发调度基线（DevScheduler r5）

本目录记录首版研发调度的目标架构与门禁基线。当前 `DevScheduler`、`Runner`、`03` 状态层与 `Wiki Bot` 尚未创建或部署，`R5-01`–`R5-17` 试跑对照均未运行（`trial.status = "not_run"`）。

- [r5 规则（判定准绳）](docs/devscheduler-r5/rules.md)
- [r5 装配清单与 System Prompt](docs/devscheduler-r5/config.md)
- [r5 目标策略 JSON](docs/devscheduler-r5/policy.json)
- [研发团队卡（r5 目标态）](teams/dev-team.md)

只记录工作所需的信息。不要上传聊天全文、个人账户资料、密码、访问令牌或登录链接。
