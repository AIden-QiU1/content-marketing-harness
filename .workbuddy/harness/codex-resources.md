# 复用 `.codex` 已连接的资源

用户 2026-12-05 明确：WorkBuddy 需要**知道、利用、获取** `.codex` 里那一套已经连接好的资源，用来改变指导方式；但**只借鉴，不搬迁**。

## 三条原则

1. **只读引用**：知道路径与用法，需要时去读；不在本仓库复制副本。
2. **不搬运行态**：`hub.sqlite3`、`*.dpapi`、任务库、凭据一律不复制进工作区 / 仓库 / 聊天。
3. **不覆盖运行目录**：源码仓库版本可能比运行目录旧（例如运行目录 `ai.py` 有热修），禁止用仓库覆盖运行目录。

## 资源清单（路径 → 用途 → 怎么用）

| 路径 | 是什么 | WorkBuddy 怎么用 |
|---|---|---|
| `~/.codex/AGENTS.md` | Codex 全局入口（跨会话总纲） | 需要了解 Codex 侧约定时读；不复制 |
| `~/.codex/config.toml` | model / plugins / `mcp_servers` / apps 配置 | 想知道 Codex 具备哪些能力时读；**不改** |
| `~/.codex/skills/` | `codex-connections`、`local-codex-control`、`server-project-navigation` 等 | 需要 Codex 侧连接知识时读对应 SKILL.md |
| `~/.codex/browser/sessions/*.toml` | 浏览器会话白名单（含燃言飞书 `https://zcn9w258tyh7.feishu.cn`） | 用来判断「Codex 是怎么连到某个站点的」 |
| `~/.codex/automations/` | `codex-router`、`clear-vox` 等自动化定义 | 了解已有自动化，避免重复造 |
| `~/.codex/memories/` | rollout summaries / raw memories | 查历史决策与教训 |
| `~/.codex/feishu-mcp-setup.ps1` | lark-mcp 一次性接入脚本（Codex 侧） | 内容营销**不走**这条路线（见 `accounts-feishu.md`） |
| `~/.workbuddy/AGENTS.md` | WorkBuddy 全局入口 | 本域规则的上位规则，冲突时以它为准 |
| `~/.workbuddy/skills/ai-router/SKILL.md` | AI-Router 技能入口 | 需要跨会话任务账本 / dispatch 时加载 |

## 已验证事实（2026-12-05）

- `~/.codex/config.toml` 的 `mcp_servers` 只有 `openaiDeveloperDocs`（`https://developers.openai.com/mcp`）和 `node_repl`；**没有** lark-mcp / 飞书 MCP。
- 同一文件里 `[apps._default] enabled = false`，注释写明「当前网络无法稳定连接 ChatGPT Apps 服务，禁止每次启动等待 30 秒」。所以 Codex 的「能跑很多应用」主要来自本地 `plugins.*` 与 `mcp_servers.*`，不是 ChatGPT Apps/Connectors。
- Codex 访问燃言飞书走浏览器会话白名单，而非 MCP。
- `lark-cli` 是 WorkBuddy 提供的连接器 CLI（`~/.workbuddy/binaries/node/cli-connector-packages/`，`@larksuite/cli` 1.0.100），**不是** Codex 的资源。

## 关于 AI-Router（用户明确边界）

- 本地 AI-Router / codex-router **只作为 WorkBuddy 的指导框架之一**：借鉴思路（任务账本、状态刷新、跨会话交接），**不迁移运行态**。
- 不在本仓库重建任务库、不复制 `hub.sqlite3`、不重放未决调用。
- 真正要查「之前进展」时，按全局 `AGENTS.md` 的入口去读 hub 实际数据，而不是在这里维护第二套索引。

## 互通的真实状态（别夸大）

全局 `AGENTS.md` 1.3 记录：Codex ↔ WorkBuddy **不是双向 API，也没有后台自治服务**；曾尝试经官方 Buddy 应用 API 打通，卡在平台应用创建审核（`unauthorized_client / client not found`），**无令牌、无业务 API 验收**。当前可用方式是共享同一份磁盘状态 + 用户级入口。
