# 内容营销 · 域级指导入口

本文件是「内容营销」域的入口，供 WorkBuddy 会话开场按需读取。全局规则见 `C:/Users/qiushengfeng/.workbuddy/AGENTS.md`，本文件**不替代**全局规则，只补这一域。

## 必读顺序（按需，不要一次全读）

| 触发 | 读什么 |
|---|---|
| 要动飞书（读/写内容营销账号） | `.workbuddy/harness/accounts-feishu.md` |
| 要复用 `.codex` 已连接的资源 | `.workbuddy/harness/codex-resources.md` |
| 准备执行任何写入 / 外部动作 | `.workbuddy/harness/guardrails.md` |
| 具体任务（读内容、写内容、发布前检查） | `.workbuddy/harness/playbooks/` |

## 域目标

把「内容营销」这件事在 WorkBuddy 里做成可重复的流程：明确对接哪个飞书账号、怎么调用、有哪些边界；先能**读**，再谈**写**，最后才谈自动化。

## 当前状态（2026-12-05，已验证）

- 内容营销飞书应用已建好并发布：应用名「qiu」，App ID `cli_ab99705648b85cce`。
- **尚未接入 WorkBuddy**：`lark-cli profile list` 只有主账号 `cli_aa63df77bc399cfb`。
- 接入路线已确定：走 `lark-cli` 的 **profile + Device Flow**，不走 lark-mcp（不需要在开放平台配重定向 URL）。
- profile 名定为 `content-marketing`（用户 2026-12-05 指定）。

## 下一步（按顺序）

1. **用户执行**（需要 App Secret，AI 不接触）：
   `lark-cli profile add --name content-marketing --app-id cli_ab99705648b85cce --app-secret-stdin --brand feishu`
   —— **不要加 `--use`**，主账号必须保持 active。
2. 查应用已开通权限：`lark-cli --profile content-marketing auth scopes`。
3. 发起授权：`lark-cli --profile content-marketing auth login --no-wait --json` → 用户用**内容营销账号**（建议无痕窗口）在浏览器点授权 → `--device-code` 完成。
4. 验收：`lark-cli --profile content-marketing auth status` + 读一条真实内容。
5. 验收通过后，把结果回写 `accounts-feishu.md` 的状态表，并补 `playbooks/`。

## 不要做的事

- 不要为了「配通」去改主账号配置或切换 / 删除 profile。
- 不要把 App Secret、accessToken 贴进聊天、提交进仓库或写进明文文件。
- 不要宣称 Codex ↔ WorkBuddy 已有双向 API（全局 AGENTS.md 1.3：未打通）。
- 不要把 AI-Router 运行态搬进来。
