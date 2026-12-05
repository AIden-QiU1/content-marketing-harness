# 硬约束（内容营销域）

动手前扫一眼。这里的每一条都来自实际踩过的坑或用户明确要求。

## 账号与凭据

1. **不动主账号**：不改 `~/.lark-cli/config.json` 里主账号条目；不执行 `lark-cli profile use / remove / rename`（`profile` 帮助里明确写着「AI agents: Do NOT switch or remove profiles unless the user explicitly asks」）。新建 profile 时**不加 `--use`**。
2. **密钥不外泄**：appSecret、accessToken 不打印明文、不进聊天、不进版本库。Secret 只走 `--app-secret-stdin` 或终端不回显输入。
3. **不搬运运行态**：`hub.sqlite3`、`*.dpapi`、`profiles.json` 不复制进工作区、仓库或聊天上下文（DPAPI 绑定当前 Windows 用户）。
4. **Codex 侧文件不擅改**：`~/.codex/` 下的配置与脚本属于 Codex；需要时只读，修改前先说明并留还原路径。

## 外部动作

5. **先确认再执行**：push、创建远程仓库、发飞书消息、写飞书文档、删除文件 —— 一律先说明影响范围并取得同意。
6. **高风险写要显式确认**：`lark-cli` 退出码 10 是高风险确认门禁（`risk: "high-risk-write"`），不是错误；必须先向用户展示 `action` / `risk` / 关键参数，取得同意后再把确认 flag 追加到原 argv 末尾重试，**绝不静默绕过**。

## 事实与表达

7. **事实分层**：已验证事实 / 待核实 / 推断分开写。不把「可连通」当成「具备能力」，不把「配置存在」当成「验收通过」。
8. **不夸大互通**：Codex ↔ WorkBuddy 目前**不是**双向 API，也没有后台自治服务；可用方式是共享同一份磁盘状态 + 用户级入口（见全局 `AGENTS.md` 1.3）。

## 写入飞书的边界（沿用全局规则）

9. 运行状态、模型可用性、任务进度、配置偏好、评分与验收日志**只留本地**；飞书只沉淀对复用有价值的研究、方法、结论、实践经验。
10. 读飞书内容要核 `truncated` 字段并逐段读回 —— 曾经因为只看 500 字摘要而误验收。
11. 私有 / 内部 / 人事材料无外传授权不发供应商；`--share-approved` 不是隐私过滤。

## 环境细节

12. Windows 读 Markdown / 技能文件用明确 UTF-8（PowerShell `Get-Content -Encoding utf8`，或既定 Python），避免编码误判。
13. `lark-cli` 的文件路径参数（`--file`、`--output`、`@file` 等）**只接受 cwd 下的相对路径**，传绝对路径会报 `unsafe file path`；大 JSON 优先走 stdin。
14. `lark-cli` 判断成功看 `ok == true`（或退出码 0），**不要**用 `code == 0` —— 成功信封没有顶层 `code`。
