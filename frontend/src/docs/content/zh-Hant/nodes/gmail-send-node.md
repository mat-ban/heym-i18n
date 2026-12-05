# Gmail Send

**Gmail Send** 節點使用與 [Gmail Trigger](./gmail-trigger-node.md) 相同的 `gmail` 認證，透過 Gmail API 從 Gmail 或 Google Workspace 帳戶傳送電子郵件。它具備 [Send Email](./send-email-node.md) 節點的所有欄位（To、Cc、Bcc、Subject、Body 和 Drive 附件），且無需設定 App Password 或 SMTP 伺服器。已傳送的電子郵件會顯示在帳戶的 **Sent** 郵件中。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 1 |
| 輸出 | 1 |
| 輸出內容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from`、`$nodeLabel.message_id`、`$nodeLabel.thread_id` |

## 參數

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 認證（Google OAuth） |
| `fromAddress` | expression | 選填。帳戶的 **Send mail as** 位址之一。留空時以帳戶身分傳送，並使用 Gmail 為該帳戶顯示的名稱 |
| `to` | expression | 收件者。多個收件者以逗號分隔；`"Doe, John" <john@example.com>` 這類加上引號的姓名視為一位收件者 |
| `cc` | expression | 副本（CC）收件者 |
| `bcc` | expression | 密件副本（BCC）收件者。對其他收件者不可見 |
| `subject` | expression | 電子郵件主旨 |
| `emailBody` | expression | 電子郵件內文。包含 `<p>`、`<div>`、`<table>` 或 `<br>` 等 HTML 標籤的內文會以 HTML 傳送，並附上純文字替代版本 |
| `attachments` | expression | 要附加的 [Drive](./drive-node.md) 檔案 ID，以逗號分隔。只有 Workflow 所有者擁有或與其某個團隊共用的檔案才能附加 |

主旨或內文留空時會保持空白。每個文字欄位都接受 `$` 運算式；當節點作為工具附加時，每個欄位都可以交給 [Agent](./agent-node.md) 填寫。

## 設定指南

1. 依照 [Gmail Trigger 設定](./gmail-trigger-node.md#setup-guide)中的說明建立 `gmail` 認證。同一個認證既可讀取郵件也可傳送郵件：`gmail.modify` 涵蓋兩者，因此已在執行 Gmail Trigger 的認證無需重新連線即可傳送。
2. 將 **Gmail Send** 拖曳到畫布上，並選取該認證。
3. 將 **From** 留空即以帳戶身分傳送，或按一下其下方顯示的帳戶位址之一。清單包含主要位址以及在 Gmail 設定中設定的 **Send mail as** 別名。
4. 填寫 **To**、**Subject** 和 **Body**，並視需要填寫 **Cc**、**Bcc** 和 **Attachments**。

## 寄件者位址

Gmail 只能以帳戶擁有的位址傳送：主要位址或經驗證的 **Send mail as** 別名。當 **From** 指定任何其他位址時，節點會在傳送任何內容之前以明確的錯誤失敗，而不是讓 Gmail 悄悄從主要位址傳送。

## 範例

回覆由標記為 `supportGmail` 的 Gmail Trigger 啟動執行的那封電子郵件：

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

## 備註

- Gmail 接受最大 35 MB 的電子郵件（含附件）。
- `message_id` 和 `thread_id` 是 Gmail 為已傳送電子郵件產生的 ID，可供後續節點加上標籤或查詢。
- 含附件的執行會在叢集的 main 執行個體上執行，Drive 檔案儲存在該執行個體上。沒有附件時，可在任何執行個體上執行。
- 其他電子郵件供應商請使用 [Send Email](./send-email-node.md)。

## 相關內容

- [Gmail Trigger](./gmail-trigger-node.md)：收到新的 Gmail 電子郵件時啟動 Workflow
- [Outlook Send](./outlook-send-node.md)：適用於 Outlook 和 Microsoft 365 的相同節點
- [Send Email](./send-email-node.md)：透過任何 SMTP 伺服器傳送
- [第三方整合](../reference/integrations.md#gmail-oauth2)：Gmail 認證設定
- [憑證共用](../reference/credentials-sharing.md#gmail-mailbox-access)：共用 Gmail 認證允許的內容
