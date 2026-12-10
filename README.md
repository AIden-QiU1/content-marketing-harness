# content-marketing-harness

WorkBuddy 侧「内容营销」域的**简单 Harness**：把「对接哪个账号、怎么调用、边界在哪」这类事实固定下来，让后续会话不用重新摸索。

设计原则（用户 2026-12-05 明确）：

- **慢慢长出来**，不做一次性大搬迁、不做过度设计。
- 本地 AI-Router / codex-router 只作为**指导框架之一**借鉴思路，不迁移运行态、不复制 `hub.sqlite3` / 凭据 / 任务库。
- `.codex` 里已连接的资源只**知道、利用、获取（只读引用）**，不在这里复制副本。
- 事实分层写：已验证 / 待核实 / 推断，不把「可连通」当成「具备能力」。

## 当前状态（2026-12-05）

| 项 | 状态 |
|---|---|
| 内容营销飞书账号接入 | **已完成**（2026-12-05）：profile `content-marketing`，8 个读 scope 实测通过 |
| Harness 目录 | 骨架已建，事实已记录 |
| 远程仓库 | `github.com/creative-evo/content-marketing-harness`（2026-12-10 迁入组织，私有） |
| Claude 接手 | 2026-12-08 起由 Claude 执行自媒体 AI 侧开发；入口 `CLAUDE.md` |

## 怎么用

1. 先读 `AGENTS.md`（本域入口，含必读顺序）。
2. 涉及飞书账号 → `.workbuddy/harness/accounts-feishu.md`。
3. 涉及复用 `.codex` 资源 → `.workbuddy/harness/codex-resources.md`。
4. 动手前扫一眼 `.workbuddy/harness/guardrails.md`。
5. 具体任务流程 → `.workbuddy/harness/playbooks/`。

## 硬性提醒

- 仓库里**不放任何凭据**：appSecret、accessToken、`hub.sqlite3`、`*.dpapi` 一律不进版本库。
- 本目录的 `.workbuddy/` 是 WorkBuddy 项目级约定目录；把本目录作为工作区打开时，WorkBuddy 会按项目级配置读取它。
- 全局入口仍是 `C:/Users/qiushengfeng/.workbuddy/AGENTS.md`，本目录只补「内容营销」这一域，不替代全局规则。
