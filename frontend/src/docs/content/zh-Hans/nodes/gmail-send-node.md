# Gmail Send

**Gmail Send** 节点使用与 [Gmail Trigger](./gmail-trigger-node.md) 相同的 `gmail` 凭据，通过 Gmail API 从 Gmail 或 Google Workspace 账号发送电子邮件。它具备 [Send Email](./send-email-node.md) 节点的所有字段（To、Cc、Bcc、Subject、Body 和 Drive 附件），并且无需设置 App Password 或 SMTP 服务器。已发送的邮件会显示在账号的 **Sent** 邮件中。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 1 |
| 输出 | 1 |
| 输出内容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from`、`$nodeLabel.message_id`、`$nodeLabel.thread_id` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 凭据（Google OAuth） |
| `fromAddress` | expression | 可选。账号的 **Send mail as** 地址之一。留空时以该账号身份发送，并使用 Gmail 为该账号显示的名称 |
| `to` | expression | 收件人。多个收件人用逗号分隔；`"Doe, John" <john@example.com>` 这类带引号的姓名视为一个收件人 |
| `cc` | expression | 抄送（CC）收件人 |
| `bcc` | expression | 密送（BCC）收件人。对其他收件人不可见 |
| `subject` | expression | 邮件主题 |
| `emailBody` | expression | 邮件正文。包含 `<p>`、`<div>`、`<table>` 或 `<br>` 等 HTML 标签的正文会作为 HTML 发送，并附带纯文本替代版本 |
| `attachments` | expression | 要附加的 [Drive](./drive-node.md) 文件 ID，用逗号分隔。只有工作流所有者拥有或与其某个团队共享的文件才能附加 |

主题或正文留空时会保持为空。每个文本字段都接受 `$` 表达式；当节点作为工具附加时，每个字段都可以交给 [Agent](./agent-node.md) 填写。

## 设置指南

1. 按照 [Gmail Trigger 设置](./gmail-trigger-node.md#setup-guide)中的说明创建 `gmail` 凭据。同一个凭据既可读取邮件也可发送邮件：`gmail.modify` 覆盖两者，因此已在运行 Gmail Trigger 的凭据无需重新连接即可发送。
2. 将 **Gmail Send** 拖到画布上，并选择该凭据。
3. 将 **From** 留空即以账号身份发送，或单击其下方显示的账号地址之一。列表包含主地址以及在 Gmail 设置中配置的 **Send mail as** 别名。
4. 填写 **To**、**Subject** 和 **Body**，并可选填写 **Cc**、**Bcc** 和 **Attachments**。

## 发件地址

Gmail 只能以账号拥有的地址发送：主地址或已验证的 **Send mail as** 别名。当 **From** 指定任何其他地址时，节点会在发送任何内容之前以明确的错误失败，而不是让 Gmail 悄悄从主地址发送。

## 示例

回复由标记为 `supportGmail` 的 Gmail Trigger 启动运行的那封邮件：

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## 注意事项

- Gmail 接受最大 35 MB 的邮件（含附件）。
- `message_id` 和 `thread_id` 是 Gmail 为已发送邮件生成的 ID，可供后续节点添加标签或查询。
- 含附件的运行在集群的 main 实例上执行，Drive 文件存储在该实例上。没有附件时，可在任意实例上运行。
- 其他邮件提供商请使用 [Send Email](./send-email-node.md)。

## 相关

- [Gmail Trigger](./gmail-trigger-node.md)：收到新的 Gmail 邮件时启动工作流
- [Outlook Send](./outlook-send-node.md)：适用于 Outlook 和 Microsoft 365 的同一节点
- [Send Email](./send-email-node.md)：通过任意 SMTP 服务器发送
- [第三方集成](../reference/integrations.md#gmail-oauth2)：Gmail 凭据设置
- [凭据共享](../reference/credentials-sharing.md#gmail-mailbox-access)：共享 Gmail 凭据允许的内容
