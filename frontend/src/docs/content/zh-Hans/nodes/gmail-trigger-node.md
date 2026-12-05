# Gmail Trigger

**Gmail Trigger** 节点通过 Gmail API 监视 Gmail 或 Google Workspace 邮箱，并在每封新邮件到达时启动一次工作流。它提供 [IMAP Trigger](./imap-trigger-node.md) 的所有功能以及相同的 `email` 输出，并增加了 Gmail 独有的功能：收件箱标签页（Primary、Promotions 等）、标签、别名，以及运行开始后 Heym 对邮件执行的操作，例如将其标记为已读。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 0 |
| 输出 | 1 |
| 输出内容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 凭据（Google OAuth） |
| `pollIntervalMinutes` | Integer | Heym 检查邮箱的频率。最小值和默认值为 `1` |
| `gmailMailbox` | String | 哪些邮件会启动运行。请参阅[邮箱](#mailboxes)。默认值为 `inbox` |
| `gmailLabelId` | String | 当 `gmailMailbox` 为 `label` 时的 Gmail 标签 ID。`gmailLabelName` 保留其显示名称 |
| `gmailAliases` | String[] | 仅发送至或投递至这些地址之一的邮件才会启动运行。留空表示任意地址 |
| `gmailAfterAction` | String | 运行开始后 Heym 对邮件执行的操作。请参阅[运行开始后](#after-the-run-starts)。默认值为 `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**。在运行期间将每个附件保存到工作流所有者的 Heym Drive。默认关闭 |

这些字段保存普通值而非表达式：轮询器在任何运行存在之前读取它们。

## 设置指南

### 1. 创建 `gmail` 凭证

1. 在 [Google Cloud Console](https://console.cloud.google.com) 中启用 **Gmail API**。
2. 配置 OAuth 同意屏幕并创建 **Web 应用** 类型的 OAuth 客户端。如果应用处于测试模式，请将您的 Google 账号添加为测试用户。
3. 将 `https://your-heym-domain/api/credentials/gmail/oauth/callback` 注册为已获授权的重定向 URI。对于本地开发，请使用浏览器的 Heym 域名和相同路径。
4. 打开 **Dashboard → Credentials → New → Gmail (OAuth2)**，输入名称、Client ID 和 Client Secret，然后点击 **连接** 并使用要监视的 Gmail 账号登录。
5. 允许 Heym 读取、发送和整理您的邮件（`gmail.modify`）。随后凭据会显示已连接的地址。

Token 在存储中加密保存并自动刷新。`gmail.modify` 允许 Heym 读取邮件、更改标签并将邮件移入 Trash，也允许 [Gmail Send](./gmail-send-node.md) 以该账号发送邮件。它无法永久删除邮件。

### 2. 将节点添加到工作流

1. 将 **Gmail Trigger** 拖到画布上，并选择您的 `gmail` 凭据。
2. 选择一个 **Mailbox**。对于 **A label…**，从列表中选择账号的某个标签。
3. 可选：在 **Only email sent to** 下列出地址。账号自身的地址（主地址及其 **Send mail as** 别名）会显示为可点击的标签块。
4. 选择 **After the run starts** 后的操作，并在后续节点需要文件时开启 **Download attachments to Drive**。

## 邮箱

| `gmailMailbox` | 触发运行的邮件 |
|----------------|------------------|
| `inbox` | 收件箱中的每封邮件，无论位于哪个标签页 |
| `primary` | 位于 **Primary** 标签页的收件箱邮件，即不在 Social、Promotions、Updates 或 Forums 中的邮件 |
| `social`、`promotions`、`updates`、`forums` | 该标签页中的收件箱邮件 |
| `important` | Gmail 标记为重要的邮件 |
| `starred` | 您加星标的邮件 |
| `sent` | 账号发送的邮件 |
| `all` | 所有已接收的邮件，包括已归档的邮件（例如被 Gmail 过滤器跳过收件箱的邮件）。账号自身发送的邮件不包括在内 |
| `label` | 带有选定标签的邮件 |

邮件到达邮箱时会启动运行，之后被移入或标记到该邮箱时也会启动：给邮件加星标会启动 `starred` 运行，应用标签的 Gmail 过滤器会启动 `label` 运行。离开邮箱后又返回的邮件会启动新的运行，就像被移回 IMAP 文件夹的邮件一样。草稿、Spam 和 Trash 永远不会启动运行。

## 别名

在 **Only email sent to**（`gmailAliases`）中设置地址后，只有当邮件发往或投递至这些地址之一，即其 `To`、`Cc`、`Delivered-To`、`X-Original-To` 或 `X-Forwarded-To` 地址之一时，才会启动运行。匹配不区分大小写；对于 `gmail.com` 地址，还会忽略 Gmail 所忽略的点号，因此 `jane.doe@gmail.com` 与 `janedoe@gmail.com` 匹配。

适用于：

- **Send mail as** 别名或 Google Workspace 别名，例如 `sales@example.com`
- 加号地址，例如 `me+invoices@gmail.com`。加号地址只与自身匹配：`me@gmail.com` 不匹配发送到 `me+invoices@gmail.com` 的邮件，反之亦然。

## 运行开始后

| `gmailAfterAction` | 在 Gmail 中的效果 |
|--------------------|-----------------|
| `none` | 不做任何操作。邮件保持原样（默认） |
| `markRead` | 将邮件标记为已读 |
| `archive` | 将其从收件箱中移除 |
| `markReadAndArchive` | 同时执行两者 |
| `trash` | 将其移入 Trash，Gmail 会保留 30 天 |

无论运行结果如何，也无论运行是在等待人工审核还是在另一个[实例](../reference/cluster.md)上运行，只要邮件的运行已经开始，Heym 就会应用该操作。如果根本无法启动运行，则邮件保持原样。Gmail 拒绝的操作会被记录，下一封邮件仍会运行。Heym 永远不会永久删除邮件。

如果 Trigger 的操作会将邮件移出邮箱（archive、Trash），那么同一邮箱上的另一个 Gmail Trigger 在稍后轮询时可能会错过该邮件。请为此类工作流使用相同的 Trigger，或改用 `markRead`。

## Trigger 语义

- 首次轮询会记录邮箱的当前位置，**不会**重放较旧的邮件。
- 每封新邮件都会以 `trigger_source = "gmail"` 启动一次单独的运行，最多一次，在多 Worker 和多实例安装中也是如此。
- 一次轮询最多处理 50 封邮件；其余邮件在下次轮询时运行。
- 当凭据重新连接到另一个 Google 账号，或 Gmail 不再保留上次轮询以来的邮箱历史记录时（关闭约一周后），Trigger 会重新记录邮箱的当前位置，而不启动运行。
- 关闭再重新开启 Trigger 后，会从当时的邮箱状态开始。

## 输出字段

`email` Payload 具有与 [IMAP Trigger](./imap-trigger-node.md#output-fields) 相同的字段（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`），但不包含 IMAP 的 `uid`，并额外提供：

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail 邮件 ID |
| `$nodeLabel.email.threadId` | Gmail 会话 ID |
| `$nodeLabel.email.labelIds` | 邮件的 Gmail 标签，例如 `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmail 对正文的简短预览 |
| `$nodeLabel.attachments` | 每个附件一项，按邮件中的顺序排列 |
| `$nodeLabel.file_ids` | 已保存附件的 Drive 文件 ID；开关关闭时为 `[]` |
| `$nodeLabel.triggered_at` | 工作流执行的 ISO 时间戳 |

## Heym Drive 中的附件

**Download attachments to Drive** 的工作方式与 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)相同：使用相同的 `attachments` 项字段和 `skipped_reason` 值，每封邮件最多 10 个附件，每个附件都在 Drive 文件大小限制内。Heym 在运行期间会通过 Gmail ID 重新获取邮件，因此被运行后操作移入 Trash 的邮件仍可读取。这些运行会留在 Drive 文件所在的 [main 实例](../reference/cluster.md)上。

## 示例工作流

**Primary 收件箱 → 摘要 → 标记为已读**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** 标签 `supportGmail`，Mailbox **Primary tab**，After the run starts **Mark as read**
- **LLM** 用户消息：`"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**发票标签 → 读取 PDF → 归档**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** 标签 `invoiceGmail`，Mailbox **A label…** `Invoices`，**Mark as read and archive**
- **Agent** 用户消息：`"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## 注意事项

- 非 Gmail 的邮件提供商请使用 [IMAP Trigger](./imap-trigger-node.md)。
- 附件内容永远不会进入工作流输入或执行历史；只有元数据会进入。
- 监视 `sent` 并通过同一账号发送邮件的工作流会再次启动自身。请先按收件人或主题过滤。

## 相关

- [Triggers](../reference/triggers.md)：每个工作流入口点
- [第三方集成](../reference/integrations.md#gmail-oauth2)：Gmail 凭据设置
- [凭据共享](../reference/credentials-sharing.md#gmail-mailbox-access)：共享 Gmail 凭据允许的内容
- [Gmail Send](./gmail-send-node.md)：从同一个 Gmail 账号回复
- [Send Email](./send-email-node.md)：通过 SMTP 回复或转发收到的邮件
