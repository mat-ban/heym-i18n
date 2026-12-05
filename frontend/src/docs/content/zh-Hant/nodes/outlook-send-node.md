# Outlook Send

**Outlook Send** 節點透過 Microsoft Graph 從 Outlook.com 或 Microsoft 365（公司或學校）信箱傳送電子郵件。它具備 [Send Email](./send-email-node.md) 節點的所有欄位（To、Cc、Bcc、Subject、Body 和 Drive 附件），並使用與 [Outlook Trigger](./outlook-trigger-node.md) 相同的 `outlook` 認證。Microsoft 正在淘汰 SMTP 的密碼登入，因此這是從 Microsoft 信箱傳送電子郵件的方式。已傳送的電子郵件會顯示在信箱的 **Sent Items** 中。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 1 |
| 輸出 | 1 |
| 輸出內容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from` |

## 參數

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 認證（Microsoft OAuth） |
| `fromAddress` | expression | 選填。用於傳送的其他位址：帳戶的別名，或它可作為其傳送的共用信箱。留空時以登入的帳戶身分傳送 |
| `to` | expression | 收件者。多個收件者以逗號分隔；`"Doe, John" <john@example.com>` 這類加上引號的姓名視為一位收件者 |
| `cc` | expression | 副本（CC）收件者 |
| `bcc` | expression | 密件副本（BCC）收件者。對其他收件者不可見 |
| `subject` | expression | 電子郵件主旨 |
| `emailBody` | expression | 電子郵件內文。包含 `<p>`、`<div>`、`<table>` 或 `<br>` 等 HTML 標籤的內文會以 HTML 傳送，其他內容則以文字傳送 |
| `attachments` | expression | 要附加的 [Drive](./drive-node.md) 檔案 ID，以逗號分隔。只有 Workflow 所有者擁有或與其某個團隊共用的檔案才能附加 |

主旨或內文留空時會保持空白。每個文字欄位都接受 `$` 運算式；當節點作為工具附加時，每個欄位都可以交給 [Agent](./agent-node.md) 填寫。

## 設定指南

1. 依照 [Outlook Trigger 設定](./outlook-trigger-node.md#setup-guide)中的說明建立 `outlook` 認證。傳送需要 Microsoft Graph 的委派權限 `Mail.Send`，以及 `Mail.ReadWrite`、`User.Read` 和 `offline_access`。
2. 將 **Outlook Send** 拖曳到畫布上，並選取該認證。
3. 將 **From** 留空即以帳戶身分傳送，或輸入其他位址。帳戶自身的位址會顯示在欄位下方。
4. 填寫 **To**、**Subject** 和 **Body**，並視需要填寫 **Cc**、**Bcc** 和 **Attachments**。

### 在 Outlook Send 之前連線的認證

在此節點存在之前連線的 Outlook 認證僅被授予 `Mail.ReadWrite`，無法傳送。其 Trigger 會繼續運作。若要使用它傳送，請將 `Mail.Send` 新增至應用程式的 API 權限，然後在 **Credentials** 中開啟該認證並再次按一下 **連線**。在此之前，節點會在認證下方顯示提醒，執行會在傳送前失敗。

### Exchange Server（內部部署）

登入組織自己的 Exchange Server 的 `outlook` 認證會透過 Exchange Web Services 傳送，並在 Sent Items 中保留副本。不涉及 `Mail.Send` 權限或重新連線；請參閱 [Exchange Server 登入](../reference/integrations.md#exchange-server-on-premises)。

## 寄件者位址

Exchange 決定誰可以以哪個位址傳送。當組織允許時，從別名傳送可行；從共用信箱傳送需要該信箱上的 **Send As** 權限。當 Microsoft 拒絕 From 位址時，節點會以 Microsoft 提供的理由失敗。

## 範例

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

## 備註

- 大型附件（3 MB 及以上）會分段上傳，因此電子郵件可以達到信箱允許的大小（Microsoft 365 中預設為 35 MB）。
- 含附件的執行會在叢集的 main 執行個體上執行，Drive 檔案儲存在該執行個體上。沒有附件時，可在任何執行個體上執行。
- 其他電子郵件供應商請使用 [Send Email](./send-email-node.md)。

## 相關內容

- [Outlook Trigger](./outlook-trigger-node.md)：收到新的 Outlook 電子郵件時啟動 Workflow
- [Gmail Send](./gmail-send-node.md)：適用於 Gmail 的相同節點
- [Send Email](./send-email-node.md)：透過任何 SMTP 伺服器傳送
- [第三方整合](../reference/integrations.md#outlook-mail-oauth2)：Outlook 認證設定
- [憑證共用](../reference/credentials-sharing.md#outlook-mailbox-access)：共用 Outlook 認證允許的內容
