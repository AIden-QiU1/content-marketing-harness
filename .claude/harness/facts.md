# 事实台账（带核验日期）

规则：每条事实写「核验日期 + 怎么复核」。超过有效期的事实，用之前先复核；复核不了就当「待核实」用，不当事实用。

| 事实 | 核验日期 | 有效期 | 复核方法 | 状态 |
|---|---|---|---|---|
| 内容营销飞书 profile `content-marketing`（App `cli_ab99705648b85cce`），user 身份，8 个读 scope（im / docx / sheets / base / wiki / drive / search / slides）可用 | 2026-12-05 | 7 天 | `lark-cli --profile content-marketing auth status` 与 `auth check --scope "<空格分隔>"` | 2026-12-12 前有效 |
| **Claude 侧已直连内容营销飞书**：沙箱 lark-cli（`C:\Users\qiushengfeng\.claude-cowork-keys\lark.sh --profile content-marketing`，凭据加密存同目录 `lark-home`），user 身份 邱生峰 `ou_e7cc…`。2026-12-10 按用户要求以 `--recommend` 申请完整权限，现 223 个 scope（含读写），refresh token 到 2026-12-17 23:04；工具上能写，纪律上写入（发消息、改文档、改权限）仍按 C 级逐次确认。实测读群 `oc_a1a352…` 成功，最新消息仍是 2026-11-13 | 2026-12-10 | 7 天 | `lark.sh --profile content-marketing auth status` | 有效 |
| 主账号 profile `cli_aa63df77bc399cfb` 的 refresh token 到期时间 `2026-12-12T18:34:36+08:00` | 2026-12-05 | 到期日 | `lark-cli whoami` 看 `refreshExpiresAt` | **4 天内到期，到期前需用户重新授权**（Claude 不代做） |
| 两个仓库已迁入 GitHub 组织 **`creative-evo`**（`git@github.com:creative-evo/content-marketing-{agent,harness}.git`），旧地址 301 跳转。用户要求组织与仓库**设为 private**；2026-12-10 匿名访问仍返回 200，即**仍是公开**，待改 | 2026-12-10 | 每次推送前 | 匿名打开 `https://github.com/creative-evo/<repo>`，private 应为 404 | **待处理** |
| 两个仓库 `main` 已含 I1、I2（agent `968eeba`，harness 见 git log）；推送用 Claude 专用密钥 `C:\Users\qiushengfeng\.claude-cowork-keys\github_ed25519`（用户 2026-12-08 已加到 GitHub） | 2026-12-08 | 推送前 | `git log origin/main -1` | 有效 |
| 百炼 API Key、OSS 桶与 RAM 子账号 AK：**尚未提供**；I2 的云端适配器只按官方文档 + 假服务测试过 | 2026-12-08 | — | `python -m brandvault_api.admin check --object-key <key>` | **待用户提供凭据** |
| gpu2 的 Qwen3-ASR 是燃言个性化 ASR 生产服务（按账户路由），不用于本产品 | 2026-12-08 | — | hub 知识条目 `gpu2-rtx5090-asr-deployment` | 有效 |
| AI-Router hub：689 个任务、115 条知识；WorkBuddy `AGENTS.md` 写的 57 / 33 是 11-08 的旧数 | 2026-12-08 | 当天 | 只读 `hub.py list`（Windows Python） | 有效 |
| 竞品表基准时间 2026-10，26 个产品；机制拆解补到 2026-12-08 | 2026-12-08 | 每季度 | 开发仓 `docs/research/01-*.md` | 有效 |
| 抖音、视频号无企业代发 API；公众号仅认证号可调发布接口 | 2026-12-08 | 每季度 | 开发仓 `docs/research/02-*.md` §7 的官方链接 | 有效 |
| 《人工智能生成合成内容标识办法》2025-09-01 施行；GB 45438-2025 元数据字段的写法**未读原文** | 2026-12-08 | 写渲染代码前 | 取得标准原文 | 部分待核实 |
| ToB SaaS 是否需要属地网信办登记 / 深度合成算法备案 | — | — | 直接咨询属地网信办 | **待核实** |

## 已更正的旧记录（2026-12-08）

- `.workbuddy/harness/accounts-feishu.md` 写着「缺 slides」：实际 12-05 20:38 已补齐，已改。
- 本仓 `README.md` 写着「飞书账号接入未完成、远程仓库待创建」：均已完成，已改。
