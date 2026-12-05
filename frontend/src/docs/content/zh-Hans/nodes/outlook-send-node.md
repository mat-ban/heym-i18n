# Outlook Send

**Outlook Send** 节点通过 Microsoft Graph 从 Outlook.com 或 Microsoft 365（工作或学校）邮箱发送电子邮件。它具备 [Send Email](./send-email-node.md) 节点的所有字段（To、Cc、Bcc、Subject、Body 和 Drive 附件），并使用与 [Outlook Trigger](./outlook-trigger-node.md) 相同的 `outlook` 凭据。Microsoft 正在停用 SMTP 的密码登录，因此这是从 Microsoft 邮箱发送邮件的方式。已发送的邮件会显示在邮箱的 **Sent Items** 中。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 1 |
| 输出 | 1 |
| 输出内容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 凭据（Microsoft OAuth） |
| `fromAddress` | expression | 可选。用于发送的其他地址：账号的别名，或它可作为其发送的共享邮箱。留空时以登录的账号身份发送 |
| `to` | expression | 收件人。多个收件人用逗号分隔；`"Doe, John" <john@example.com>` 这类带引号的姓名视为一个收件人 |
| `cc` | expression | 抄送（CC）收件人 |
| `bcc` | expression | 密送（BCC）收件人。对其他收件人不可见 |
| `subject` | expression | 邮件主题 |
| `emailBody` | expression | 邮件正文。包含 `<p>`、`<div>`、`<table>` 或 `<br>` 等 HTML 标签的正文会作为 HTML 发送，其他内容作为文本发送 |
| `attachments` | expression | 要附加的 [Drive](./drive-node.md) 文件 ID，用逗号分隔。只有工作流所有者拥有或与其某个团队共享的文件才能附加 |

主题或正文留空时会保持为空。每个文本字段都接受 `$` 表达式；当节点作为工具附加时，每个字段都可以交给 [Agent](./agent-node.md) 填写。

## 设置指南

1. 按照 [Outlook Trigger 设置](./outlook-trigger-node.md#setup-guide)中的说明创建 `outlook` 凭据。发送需要 Microsoft Graph 的委派权限 `Mail.Send`，以及 `Mail.ReadWrite`、`User.Read` 和 `offline_access`。
2. 将 **Outlook Send** 拖到画布上，并选择该凭据。
3. 将 **From** 留空即以账号身份发送，或输入其他地址。账号自身的地址会显示在字段下方。
4. 填写 **To**、**Subject** 和 **Body**，并可选填写 **Cc**、**Bcc** 和 **Attachments**。

### 在 Outlook Send 之前连接的凭据

在此节点存在之前连接的 Outlook 凭据仅被授予 `Mail.ReadWrite`，无法发送。其 Trigger 会继续工作。要使用它发送，请将 `Mail.Send` 添加到应用的 API 权限，然后在 **Credentials** 中打开该凭据并再次点击 **连接**。在此之前，节点会在凭据下方显示提醒，运行会在发送前失败。

### Exchange Server（本地部署）

登录组织自己的 Exchange Server 的 `outlook` 凭据通过 Exchange Web Services 发送，并在 Sent Items 中保留副本。不涉及 `Mail.Send` 权限或重新连接；请参阅 [Exchange Server 登录](../reference/integrations.md#exchange-server-on-premises)。

## 发件地址

Exchange 决定谁可以以哪个地址发送。当组织允许时，从别名发送可行；从共享邮箱发送需要该邮箱上的 **Send As** 权限。当 Microsoft 拒绝 From 地址时，节点会以 Microsoft 给出的原因失败。

## 示例

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## 注意事项

- 大附件（3 MB 及以上）会分部分上传，因此邮件可以达到邮箱允许的大小（Microsoft 365 中默认 35 MB）。
- 含附件的运行在集群的 main 实例上执行，Drive 文件存储在该实例上。没有附件时，可在任意实例上运行。
- 其他邮件提供商请使用 [Send Email](./send-email-node.md)。

## 相关

- [Outlook Trigger](./outlook-trigger-node.md)：收到新的 Outlook 邮件时启动工作流
- [Gmail Send](./gmail-send-node.md)：适用于 Gmail 的同一节点
- [Send Email](./send-email-node.md)：通过任意 SMTP 服务器发送
- [第三方集成](../reference/integrations.md#outlook-mail-oauth2)：Outlook 凭据设置
- [凭据共享](../reference/credentials-sharing.md#outlook-mailbox-access)：共享 Outlook 凭据允许的内容
