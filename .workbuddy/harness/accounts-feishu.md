# 对接哪个飞书账号

本文件回答一件事：**内容营销这件事，WorkBuddy 该用哪个飞书身份去操作，以及现在接通到哪一步。**

## 账号对照表

| | WorkBuddy 主账号（**不动**） | 内容营销账号（**已接入 2026-12-05**） |
|---|---|---|
| 用途 | 通用 / 燃言相关既有工作 | 内容营销 |
| 工具 | `lark-cli`（官方 `feishu` 连接器） | `lark-cli` 的独立 profile |
| profile 名 | `cli_aa63df77bc399cfb` | `content-marketing`（用户 2026-12-05 指定） |
| App ID | `cli_aa63df77bc399cfb` | `cli_ab99705648b85cce` |
| 应用名 | 「邱生峰的飞书 CLI」 | 「qiu」（截图核实） |
| 授权方式 | 已授权，token 有效 | Device Flow，**已于 2026-12-05 20:30 授权完成** |
| 授权用户 | 邱生峰 | 邱生峰 `ou_e7cc299c15b0489a9b26a66d84987a60` |
| 已授权域 | 全域 | `im,docs,drive,wiki,base,sheets,slides`（slides 于 2026-12-05 20:38 补齐） |
| 调用时 | 默认（不加参数） | 必须加 `--profile content-marketing` |
| 配置文件 | `~/.lark-cli/config.json` | 同一个文件内的另一个 profile 条目 |

## 接入结果（2026-12-05 20:30，已验证）

- `lark-cli --profile content-marketing whoami` → `identity: user`、`tokenStatus: ready`、onBehalfOf 邱生峰。bot 身份也 ready。
- 主账号未受影响：`profile list` 里主账号仍 `active: true`、`tokenStatus: valid`。
- **已授权 scope 实测清单**（节选）：`im:message:readonly`、`im:message.group_msg:get_as_user`、`im:chat:read`、`im:chat.members:read`、`docx:document:readonly`、`docs:document.content:read`、`drive:drive.metadata:readonly`、`drive:file:download`、`wiki:node:read`、`wiki:space:read`、`base:app:read`、`base:record:read`、`base:table:read`、`sheets:spreadsheet:read`、`search:docs:read`、`search:message`。
- ~~缺口：`slides:presentation:read` 未授权~~ → **已于 2026-12-05 20:38 补齐**，8 个读 scope 逐项 `auth check` 通过（见工作区 `INDEX.md` §四）。补授权时要把原有域一起带上，否则新 token 会覆盖旧权限。
- **实测能力**（群 `oc_a1a352c92f0b1cc94fa720def7f9edcb`「蔡永茂, 邱生峰, 用户678713」）：
  - `im +chat-search --query <群名/成员名>` → 拿到 chat_id；
  - `im +chat-messages-list --chat-id <oc_> --order asc --page-all` → 29 条消息，`has_more=false`；
  - `docs +search --filter '{"chat_ids":["oc_..."]}'` → 枚举该群「云文档」标签页关联文档（**注意 `--query` 必填，需多关键词交叉去重**，单个关键词会漏）；
  - 消息里引用的**外租户**文档（`mty39zblm6.feishu.cn`）用 `drive +inspect` / `docs +fetch` / `sheets +csv-get` 均可访问（账号本身有权限）。

## 已验证事实（2026-12-05）

- 主账号现状：`lark-cli whoami` → profile `cli_aa63df77bc399cfb`、identity `user`（邱生峰）、`tokenStatus: valid`、`expiresAt 2026-12-05T20:34:36+08:00`、`refreshExpiresAt 2026-12-12T18:34:36+08:00`；scope 覆盖 docs / drive / base / sheets / slides / wiki / im / calendar / mail / task / okr / minutes / vc。
- `lark-cli profile list` 只有主账号一个 profile，且 `active: true`。
- 内容营销应用：飞书开放平台 `https://open.feishu.cn/app/cli_ab99705648b85cce/baseinfo`，页面显示「当前修改均已发布」。
- `lark-cli auth login` 是 **Device Flow**（设备码），**不需要**在开放平台配置重定向 URL；支持 `--no-wait --json` + `--device-code` 两段式。
- `lark-cli profile add` 支持 `--app-secret-stdin`（从 stdin 读 Secret，不进进程列表、不回显）。
- `lark-cli` 只在 WorkBuddy 注入的 PATH（bash 会话）里可用；普通 PowerShell / cmd 会 `CommandNotFound`。shim 位于 `~/.workbuddy/binaries/node/cli-connector-packages/lark-cli`，等价调用方式是 `node ~/.workbuddy/binaries/node/cli-connector-packages/node_modules/@larksuite/cli/scripts/run.js <args>`（实测 `lark-cli version 1.0.100`）。
- Codex 侧**没有** lark-mcp：`~/.codex/config.toml` 的 `mcp_servers` 只有 `openaiDeveloperDocs`、`node_repl`。Codex 访问燃言飞书走浏览器会话白名单（`~/.codex/browser/sessions/*.toml` 内 `https://zcn9w258tyh7.feishu.cn`）。

## 接入步骤（Secret 那一步必须由用户执行）

```bash
# 1) 建 profile（不加 --use，主账号保持 active）
lark-cli profile add --name content-marketing --app-id cli_ab99705648b85cce --app-secret-stdin --brand feishu

# 2) 看应用已开通哪些权限
lark-cli --profile content-marketing auth scopes

# 3) 发起授权（拿到验证链接后交给用户）
lark-cli --profile content-marketing auth login --no-wait --json

# 4) 用户在浏览器授权完成后，收尾
lark-cli --profile content-marketing auth login --device-code <code>

# 5) 验收
lark-cli --profile content-marketing auth status
```

## 能力边界（重要，别误判）

**「给了 App ID + App Secret 就能读全部内容」是不成立的。** 还需要：

1. **一次用户授权**：App ID / Secret 只是「应用身份」（tenant_access_token）。要读个人 / 团队内容必须拿 `user_access_token`，靠上面第 3–4 步的 Device Flow 授权。
2. **应用权限已申请并发布**：开放平台「权限管理」里没申请的 scope 调不动；用 `auth scopes` 查应用已启用范围，用 `auth check` 查当前 token 是否含指定 scope。
3. **内容自身的权限**：飞书文档 / 知识库有协作者权限体系，token 再有效也只能读该账号**有权访问**的内容。「全部」取决于可见范围，不是给了密钥就全库可读。

## 串号风险（唯一真正危险的地方）

授权页面使用**浏览器当前登录的飞书账号**。如果浏览器还挂着主账号，授权会把主账号身份授给内容营销应用，两边就串了。

- 做法：用无痕窗口打开验证链接，或先退出主账号，再登录内容营销账号点授权。
- 补充：lark-cli 的 token 按 profile / App ID 隔离，主账号 token 不会被这次授权影响。

## 待核实

- 内容营销应用实际开通了哪些 scope（需 profile 建好后 `auth scopes` 才能查）。
- 内容营销账号下有哪些知识库空间 / 文档（需授权后 `wiki +space-list` 等实测，不预先假设）。
- `auth login` 不带 `--domain` 时默认请求全部业务域的 scope，若应用未开通对应权限是否会导致授权失败（失败则改用 `--domain docs,drive,wiki,base,sheets,im` 收窄）。
