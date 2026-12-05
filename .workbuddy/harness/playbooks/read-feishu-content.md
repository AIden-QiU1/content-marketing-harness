# Playbook：读内容营销飞书内容

**前置条件**：`content-marketing` profile 已创建且已完成 Device Flow 授权（见 `../accounts-feishu.md`）。没授权前，任何读取都会失败或返回空 —— 不要把「空结果」当成「没有内容」。

## 步骤

### 1. 确认身份与 token

```bash
lark-cli --profile content-marketing auth status
```

看 `identity` 是否为 `user`、`tokenStatus` 是否 valid。身份决定你能看到什么：

- `--as user`：代表用户本人，能读其云空间 / 知识库 / 日历等个人资源。
- `--as bot`：应用自己，只能访问 bot 自己的资源；**bot 查用户资源会返回空成功而非报错** —— 这是最容易误判的地方。

### 2. 确认权限范围

```bash
lark-cli --profile content-marketing auth scopes        # 应用开通了哪些 scope
lark-cli --profile content-marketing auth check --scope <scope>   # 当前 token 是否含某个 scope
```

缺 scope 时不要硬试，先去开放平台「权限管理」申请并发布版本。

### 3. 找到内容在哪

```bash
lark-cli --profile content-marketing wiki +space-list          # 知识库空间
lark-cli --profile content-marketing drive +file-list          # 云空间根目录
```

先列结构，再按需取正文；不要一上来就猜文档 token。

### 4. 读正文并校验完整性

用对应的 `lark-doc` / `lark-wiki` / `lark-sheets` / `lark-base` 技能，命令统一带 `--profile content-marketing`。

**必须核 `truncated` 字段并逐段读回** —— 历史上有过只看 500 字摘要就误验收的事故。

## 注意事项

- 所有命令都要带 `--profile content-marketing`；不带就是主账号，会读错账号。
- 判断成功看 `ok == true` 或退出码 0，**不要**看 `code == 0`。
- 文件路径参数只接受 cwd 下的相对路径；大 JSON 走 stdin。
- 只读操作风险等级是 `read`；一旦要写入 / 删除，先回到 `../guardrails.md` 过一遍确认流程。
- 读到的内容若要沉淀，遵守写入边界：运行状态留本地，飞书只留可复用的方法 / 结论 / 经验。
