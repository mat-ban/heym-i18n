# IMAP Trigger

**IMAP Trigger** 节点按固定间隔轮询电子邮件收件箱，每检测到一封新邮件便启动一次工作流。它是一个零输入 Trigger 节点，专为入站电子邮件自动化场景设计，例如支持工单分流、共享邮箱监控和审批邮箱。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 0 |
| 输出 | 1 |
| 输出 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` 凭证，包含服务器、登录信息、邮箱和 SSL 设置 |
| `pollIntervalMinutes` | Integer | Heym 检查邮箱中新邮件的频率 |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**。在运行期间将每个附件保存到 workflow 所有者的 Heym Drive。默认关闭 |

## 设置指南

### 1. 创建 `imap` 凭证

1. 前往 **Settings → Credentials → New Credential**
2. 选择类型 **IMAP Email Inbox**
3. 输入：
   - **IMAP Host**（例如 `imap.gmail.com`）
   - **IMAP Port**（大多数提供商使用 `993` 进行 SSL/TLS 连接）
   - **Username / Email**
   - **Password / App Password**
   - 可选的 **Mailbox**（默认：`INBOX`）
4. 保持 **Use SSL / TLS** 启用，除非你的邮件服务器明确要求非 SSL 的 IMAP
5. 保存凭证

### 2. 将节点添加到工作流

1. 将 **IMAP Trigger** 拖到画布上
2. 选中该节点以打开 Properties 面板
3. 选择你的 `imap` 凭证
4. 设置 **Poll Interval (Minutes)**，填入整数值，例如 `1`、`5` 或 `15`
5. 当后续节点需要附件文件本身而不只是文件名时，开启 **Download attachments to Drive**

## Trigger 语义

- 首次轮询会建立当前邮箱内容的基线，**不会**重放旧邮件。
- 后续轮询会对每封 IMAP UID 比已保存游标更新的邮件触发一次。
- 如果邮箱的 `UIDVALIDITY` 发生变化，Heym 会重置游标并重新建立基线，以避免重复处理。
- 将 Trigger 指向其他邮箱（凭据、主机、用户名或文件夹）会建立新的基线，因此该邮箱中的现有邮件不会被执行。
- 每封新邮件都会启动一次独立的工作流执行，`trigger_source = "imap"`。

## 输出字段

节点触发后，下游节点可以访问：

| 表达式 | 说明 |
|------------|-------------|
| `$nodeLabel.email` | 完整解析后的邮件 Payload |
| `$nodeLabel.email.subject` | 解码后的主题 |
| `$nodeLabel.email.from` | 原始 `From` 标头 |
| `$nodeLabel.email.fromAddresses` | 解析后的发件人列表 |
| `$nodeLabel.email.toAddresses` | 解析后的收件人列表 |
| `$nodeLabel.email.ccAddresses` | 解析后的抄送列表 |
| `$nodeLabel.email.replyToAddresses` | 解析后的回复地址列表 |
| `$nodeLabel.email.text` | 纯文本正文 |
| `$nodeLabel.email.html` | HTML 正文 |
| `$nodeLabel.email.attachments` | 附件元数据数组（`filename`、`content_type`、`size_bytes`） |
| `$nodeLabel.email.headers` | 解码后的标头对象 |
| `$nodeLabel.email.uid` | 用于去重或日志记录的 IMAP UID |
| `$nodeLabel.attachments` | 每个附件一个条目，按邮件中的顺序排列（见下文） |
| `$nodeLabel.file_ids` | 已保存附件的 Drive 文件 ID；开关关闭时为 `[]` |
| `$nodeLabel.triggered_at` | 工作流执行的 ISO 时间戳 |

## Heym Drive 中的附件

开启 **Download attachments to Drive** 后，每个附件都会保存到 workflow 所有者的 [Drive](../tabs/drive-tab.md)，来源为 IMAP Trigger。`$nodeLabel.attachments` 中的每个条目包含：

| 字段 | 说明 |
|-------|-------------|
| `id` | Drive 文件 ID，文件未保存时为 `null` |
| `filename` | 附件的文件名 |
| `content_type` | MIME 类型，例如 `application/pdf` |
| `size_bytes` | 大小（字节） |
| `download_url` | Drive 下载链接，文件未保存时为 `null` |
| `skipped_reason` | 已保存的文件为 `null`，否则为 `too_large`、`too_many` 或 `unavailable` |

`$nodeLabel.file_ids` 的形式与 Slack 节点的 `file_ids` 相同。将其放入 [Agent](./agent-node.md) 节点的用户消息中，agent 会通过文件分析打开这些文件，或将其传递给 [Converter](./converter-node.md) 或 [Drive](./drive-node.md) 节点。

开关关闭时，`$nodeLabel.attachments` 包含与 `$nodeLabel.email.attachments` 相同的元数据（`filename`、`content_type`、`size_bytes`），因此读取 `attachments` 的表达式在两种模式下都能工作。`email.attachments` 永不改变。

**限制：**

- 超过 Drive 文件大小限制的附件会以 `too_large` 跳过；其余附件仍会保存。
- 每封邮件最多保存 10 个附件。其余附件以 `too_many` 列出。
- 运行开始时 Heym 会重新获取邮件。如果邮件已被删除或移动，或邮箱已重建（`UIDVALIDITY` 发生变化），则不会保存任何内容，每个条目都是 `unavailable`。运行会继续使用邮件文本。
- 存储错误（例如磁盘已满）会导致该步骤失败，且不会留下部分文件。
- 邮件保持未读状态：Heym 以只读方式打开邮箱。
- 这些运行会留在[主实例](../reference/cluster.md)上，Drive 文件就存放在那里。

## 示例工作流

**入站支持邮件 → 摘要 → 路由**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** 标签：`supportInbox`
- **LLM** 用户消息：`"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**：`$supportInbox.email.subject.lower().contains("urgent")`

**发票收件箱 → 读取 PDF → 记录**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** 标签：`invoiceInbox`，开启 **Download attachments to Drive**
- **Agent** 用户消息：`"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** 为每张发票插入一行

## 注意事项

- 许多服务商要求使用**应用密码**而不是主账户密码进行 IMAP 访问。
- 附件内容永远不会进入 workflow 输入或运行历史；只有元数据。开启 **Download attachments to Drive** 以处理文件本身。
- 带有文件名的内嵌图片（例如签名中的徽标）也计为附件。
- 在下游使用 [Send Email](./send-email-node.md)、[Telegram](./telegram-node.md)、[Slack](./slack-node.md) 或 [DataTable](./datatable-node.md) 来路由或记录新邮件。

## 相关

- [Triggers](../reference/triggers.md) – 所有工作流入口点概述
- [Third-Party Integrations](../reference/integrations.md) – IMAP 凭证设置
- [Credentials Tab](../tabs/credentials-tab.md) – 添加和管理 `imap` 凭证
- [Send Email](./send-email-node.md) – 回复或转发入站邮件
