# CLAUDE.md · 内容营销 / 自媒体域（Claude 版 harness）

2026-12-08 起，自媒体这条线由 Claude 接手开发与资源对接（用户分工：自媒体在 Claude 侧开展，Codex 做其他项目；hub 知识条目 `local-claude-code-self-media-projects`）。本文件承接 WorkBuddy 版 `AGENTS.md` + `.workbuddy/harness/`，**不删除也不替代它们**：账号、凭据、飞书读取的硬约束仍以 `.workbuddy/harness/` 为准，这里加上 Claude 自己的工作方式。

## 1. 开场读什么（按需，不全读）

| 场景 | 读 |
|---|---|
| 每次开场 | 本文件 §2–§4 → 开发仓 `content-marketing-agent/docs/strategy-2026.md` §1.2 目标、§6 迭代、§7 进度 |
| 用到账号、飞书、外部资源 | `.claude/harness/facts.md`（带核验日期的事实台账）→ 过期的先复核 |
| 读飞书内容 | `.workbuddy/harness/playbooks/read-feishu-content.md` |
| 任何写入或外部动作之前 | `.workbuddy/harness/guardrails.md` |
| 写代码 | 开发仓 `CLAUDE.md` |
| 想改规则、记经验 | `.claude/harness/improvement-loop.md` |

## 2. 决策路由：按动作风险，不按关键词

WorkBuddy 的 `harness-router.py` 用关键词判断要不要唤醒主会话，因为它有主会话 / worker 之分。Claude 这里只有一个会话，真正要判断的是**这一步能不能自己做**。

| 级别 | 动作 | 规则 |
|---|---|---|
| A 直接做 | 读本机文件、hub（只读）、飞书（只读，带 `--profile`）；改开发仓代码与文档；跑测试和本地服务；在 `claude/*` 分支提交；联网调研 | 做完在进度表留证据 |
| B 先说明再做 | 新增第三方依赖；改已冻结的契约字段；调用付费模型 API 超过试用量；改本 harness 的规则 | 在回复里写清影响，用户没反对再做 |
| C 必须用户明确同意 | `git push`、合并 `main`、建 PR / 远程仓库；部署到阿里云；写飞书（消息、文档、权限）；任何平台发布或账号设置；把私有材料发给外部模型 | 每次单独确认，一次同意不延伸到下一次 |
| D 不做 | 接触或输出 App Secret / token；切换、删除 lark-cli profile；写 `hub.sqlite3`；用源码仓覆盖 AI-Router 运行目录 | — |

判不准时按高一级处理。

## 3. 完成定义

一件事算「完成」，要同时有：真实产物（文件、提交、运行中的服务）、能复现的验证（测试命令及结果、冒烟输出）、写回进度表的证据行。只有前两样写「已实现、未验收」；只有配置写「已配置、未验证」。不把「能连通」「命令退出 0」报告成「能力已具备」。

## 4. 会话收尾

1. 开发仓 `docs/strategy-2026.md` §7 追加一行：日期 / 迭代 / 结果 / 证据。
2. 有新的可复用事实（账号状态、接口限制、踩坑）→ 更新 `.claude/harness/facts.md`，写核验日期和复核命令。
3. 有被用户纠正或被验证有效的做法 → 按 `improvement-loop.md` 记成「待测规则」，不直接升格。
4. 未推送的分支在回复里列出来，等用户决定。

## 5. 与其他系统的关系

- **AI-Router hub**：只读参考（任务、知识条目）。Claude 不写 `hub.sqlite3`：它是 Codex 侧运行态，凭据绑 Windows 用户，跨系统写 SQLite 有锁冲突风险。自媒体进度的事实源是开发仓的进度表 + git 历史；需要登记到 hub 时，交给 Codex 或用户执行。
- **WorkBuddy**：`.workbuddy/` 下的事实和硬约束继续有效；WorkBuddy 会话改了它们，Claude 开场时以文件为准。
- **飞书**：只读。产出默认落本地文件或仓库；要写进飞书，按 C 级处理。
