# Outlook Trigger

**Outlook Trigger** 节点通过 Microsoft Graph 监视 Outlook.com 或 Microsoft 365（工作或学校）邮箱，并为每封新邮件启动一次工作流。它提供 [IMAP Trigger](./imap-trigger-node.md) 的所有功能以及相同的 `email` 输出，并增加了 Outlook 特有的功能：Focused 和 Other 收件箱、邮件文件夹、标记的邮件、别名，以及运行开始后 Heym 对邮件执行的操作，例如将其标记为已读。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 0 |
| 输出 | 1 |
| 输出内容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 凭据（Microsoft OAuth） |
| `pollIntervalMinutes` | Integer | Heym 检查邮箱的频率。最小值和默认值为 `1` |
| `outlookMailbox` | String | 哪些邮件会启动运行。请参阅[邮箱](#mailboxes)。默认值为 `inbox` |
| `outlookFolderId` | String | 当 `outlookMailbox` 为 `folder` 时的邮件文件夹 ID。`outlookFolderName` 保留其路径，例如 `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**。只有邮箱中已标记的邮件才会启动运行。请参阅[标记的邮件](#flagged-email)。默认关闭 |
| `outlookAliases` | String[] | 仅发送至或投递至这些地址之一的邮件才会启动运行。留空表示任意地址 |
| `outlookAfterAction` | String | 运行开始后 Heym 对邮件执行的操作。请参阅[运行开始后](#after-the-run-starts)。默认值为 `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**。在运行期间将每个附件保存到工作流所有者的 Heym Drive。默认关闭 |

这些字段保存普通值而非表达式：轮询器在任何运行存在之前读取它们。

## 设置指南

### 1. 创建 `outlook` 凭证

1. 在 [Microsoft Entra admin center](https://entra.microsoft.com) 中打开 **App registrations → New registration**。在 **Supported account types** 下，选择允许连接的账号：任意组织加个人 Microsoft 账号，或仅您的组织。
2. 添加 **Web** 重定向 URI：`https://your-heym-domain/api/credentials/outlook/oauth/callback`。对于本地开发，请使用浏览器的 Heym 域名和相同路径。
3. 在 **API permissions** 下，添加 Microsoft Graph 委派权限 `Mail.ReadWrite`、`Mail.Send`、`User.Read` 和 `offline_access`。如果您的组织不允许用户向应用授予同意，则由管理员点击 **Grant admin consent**。
4. 在 **Certificates & secrets** 下创建客户端密钥，并复制其 **Value**。
5. 打开 **Dashboard → Credentials → New → Outlook Mail (OAuth2)**，输入名称、**Application (client) ID**、客户端密钥和 **Tenant**，然后点击 **连接** 并使用要监视的邮箱登录。

| Tenant | 可以连接的账号 |
|--------|-----------------|
| `common`（默认） | 工作、学校和个人的 Microsoft 账号 |
| `organizations` | 任意工作或学校账号 |
| `consumers` | 仅 Outlook.com、Hotmail 和 Live 账号 |
| 租户 ID 或域名，例如 `contoso.com` | 该单个组织的账号 |

Token 在存储中加密保存并自动刷新。`Mail.ReadWrite` 允许 Heym 读取邮件、将其标记为已读并在文件夹之间移动，`Mail.Send` 允许 [Outlook Send](./outlook-send-node.md) 从该邮箱发送邮件。Heym 永远不会永久删除邮件。连接后，凭据会显示已连接的地址。

### 2. 将节点添加到工作流

1. 将 **Outlook Trigger** 拖到画布上，并选择您的 `outlook` 凭据。
2. 选择一个 **Mailbox**。对于 **A folder…**，从列表中选择账号的某个文件夹；嵌套文件夹会显示其路径。
3. 开启 **Flagged email only** 以仅为您标记的邮件启动运行。
4. 可选：在 **Only email sent to** 下列出地址。账号自身的地址（主地址及其别名）会显示为可点击的标签块。
5. 选择 **After the run starts** 后的操作，并在后续节点需要文件时开启 **Download attachments to Drive**。

### Exchange Server（本地部署）

对于运行自己的 Exchange Server 而不是 Microsoft 365 的组织，请在 `outlook` 凭据中选择 **Sign in with → Exchange Server (on-premises)**，并输入电子邮件地址和 Windows 密码；用户名（留空则使用电子邮件地址登录）和服务器为可选项。Heym 通过 Exchange Web Services 读取邮箱；请参阅 [Exchange Server 登录](../reference/integrations.md#exchange-server-on-premises)。除 **Focused** 和 **Other** 之外，所有邮箱都可使用，Exchange Server 没有这两种邮箱。如果 Exchange 拒绝密码，Trigger 会停止轮询，直到更新凭据。

## 邮箱

| `outlookMailbox` | 触发运行的邮件 |
|------------------|------------------|
| `inbox` | 收件箱中收到的每封邮件 |
| `focused` | **Focused** 中的收件箱邮件 |
| `other` | **Other** 中的收件箱邮件 |
| `important` | 标记为高重要性的邮件，位于任何接收邮件的文件夹中 |
| `sent` | 账号发送的邮件（Sent Items） |
| `all` | 所有已接收的邮件，包括已归档和已分类的邮件。Sent Items、Drafts、Deleted Items、Junk Email 和 Outbox 不包括在内 |
| `folder` | 所选文件夹中的邮件，例如 Outlook 规则将邮件归入的文件夹 |

邮件被接收进入邮箱时会启动运行。Outlook 规则归入文件夹的邮件会计入该文件夹。手动将较旧的邮件移入文件夹不会启动运行；如果您想自己挑选较旧的邮件，请使用 **Flagged email only**。

## 标记的邮件

开启 **Flagged email only**（`outlookFlaggedOnly`）后，只有所选邮箱中已标记的邮件才会启动运行：

- 为邮件添加标记会在下次轮询时启动其运行，无论邮件有多旧。
- 到达时已被标记的邮件（例如由规则标记）也会启动运行。
- 在开启 Trigger 之前已标记的邮件不会启动运行。
- 取消邮件标记后再次标记会启动另一次运行。将标记标记为完成等同于取消标记。

它可以与每个邮箱组合使用：**Inbox** 加 **Flagged email only** 会对收件箱中的标记做出反应，**All mail** 会对任何位置的标记做出反应。Trigger 会跟踪每个邮箱最多 1,000 封已标记的邮件。

## 别名

在 **Only email sent to**（`outlookAliases`）中设置地址后，只有当这些地址之一出现在邮件的 `To`、`Cc`、`Delivered-To`、`X-Original-To` 或 `X-Forwarded-To` 地址中时，才会启动运行。匹配不区分大小写。

适用于：

- Microsoft 365 别名（邮箱的额外地址），例如 `sales@contoso.com`
- 加号地址，例如 `me+invoices@contoso.com`。加号地址只与自身匹配。

## 运行开始后

| `outlookAfterAction` | 在 Outlook 中的效果 |
|----------------------|-------------------|
| `none` | 不做任何操作。邮件保持原样（默认） |
| `markRead` | 将邮件标记为已读 |
| `archive` | 将其移动到 Archive 文件夹 |
| `markReadAndArchive` | 同时执行两者 |
| `delete` | 将其移动到 Deleted Items，仍可恢复 |

无论运行结果如何，也无论运行是在等待人工审核还是在另一个[实例](../reference/cluster.md)上运行，只要邮件的运行已经开始，Heym 就会应用该操作。如果根本无法启动运行，则邮件保持原样。Outlook 拒绝的操作（例如在没有 Archive 文件夹的邮箱上执行 **Archive**）会被记录，下一封邮件仍会运行。Heym 永远不会永久删除邮件。

## Trigger 语义

- 首次轮询会记录邮箱的当前位置，**不会**重放较旧的邮件。
- 每封新邮件都会以 `trigger_source = "outlook"` 启动一次单独的运行，最多一次，在多 Worker 和多实例安装中也是如此。
- 在收到后最多 10 分钟内出现在邮箱中的邮件仍会启动其运行。
- 一次轮询最多处理 50 封邮件；其余邮件在下次轮询时运行。
- 更改账号、邮箱、文件夹或 **Flagged email only** 会重新记录邮箱的当前位置，而不启动运行。
- 关闭再重新开启 Trigger 后，会从当时的邮箱状态开始。

## 输出字段

`email` Payload 具有与 [IMAP Trigger](./imap-trigger-node.md#output-fields) 相同的字段（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`），但不包含 IMAP 的 `uid`，并额外提供：

| 表达式 | 描述 |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook 邮件 ID（邮件在文件夹之间移动时保持不变） |
| `$nodeLabel.email.conversationId` | Outlook 会话 ID |
| `$nodeLabel.email.folderId` | 邮件所在文件夹的 ID |
| `$nodeLabel.email.categories` | 邮件的 Outlook 类别，例如 `["Red category"]` |
| `$nodeLabel.email.importance` | `low`、`normal` 或 `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` 或 `other` |
| `$nodeLabel.email.flagged` | 邮件是否已标记 |
| `$nodeLabel.email.isRead` | 轮询看到邮件时它是否已读 |
| `$nodeLabel.email.webLink` | 在 Outlook on the web 中打开邮件的链接 |
| `$nodeLabel.email.snippet` | Outlook 对正文的简短预览 |
| `$nodeLabel.attachments` | 每个附件一项，按邮件中的顺序排列 |
| `$nodeLabel.file_ids` | 已保存附件的 Drive 文件 ID；开关关闭时为 `[]` |
| `$nodeLabel.triggered_at` | 工作流执行的 ISO 时间戳 |

## Heym Drive 中的附件

**Download attachments to Drive** 的工作方式与 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)相同：使用相同的 `attachments` 项字段和 `skipped_reason` 值，每封邮件最多 10 个附件，每个附件都在 Drive 文件大小限制内。Heym 在运行期间会通过 Outlook ID 重新获取邮件，因此被运行后操作移入 Archive 或 Deleted Items 的邮件仍可读取。这些运行会留在 Drive 文件所在的 [main 实例](../reference/cluster.md)上。

## 示例工作流

**Focused 收件箱 → 摘要 → 标记为已读**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** 标签 `supportOutlook`，Mailbox **Focused Inbox**，After the run starts **Mark as read**
- **LLM** 用户消息：`"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**标记邮件 → 创建跟进任务**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** 标签 `flaggedOutlook`，Mailbox **Inbox**，**Flagged email only** 开启
- **Agent** 用户消息：`"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**发票文件夹 → 读取 PDF → 归档**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** 标签 `invoiceOutlook`，Mailbox **A folder…** `Inbox / Invoices`，**Mark as read and move to Archive**
- **Agent** 用户消息：`"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## 注意事项

- Gmail 请使用 [Gmail Trigger](./gmail-trigger-node.md)，其他邮件提供商请使用 [IMAP Trigger](./imap-trigger-node.md)。Microsoft 365 已不再接受通过 IMAP 使用密码，因此 Outlook 邮箱应优先使用此节点。
- Trigger 读取已登录用户自己的邮箱。
- 附件内容永远不会进入工作流输入或执行历史；只有元数据会进入。
- 监视 `sent` 并通过同一账号发送邮件的工作流会再次启动自身。请先按收件人或主题过滤。

## 相关

- [Triggers](../reference/triggers.md)：每个工作流入口点
- [第三方集成](../reference/integrations.md#outlook-mail-oauth2)：Outlook 凭据设置
- [凭据共享](../reference/credentials-sharing.md#outlook-mailbox-access)：共享 Outlook 凭据允许的内容
- [Outlook Send](./outlook-send-node.md)：从同一个 Outlook 邮箱回复
- [Send Email](./send-email-node.md)：通过 SMTP 回复或转发收到的邮件
