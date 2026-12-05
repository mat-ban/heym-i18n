# Gmail Trigger

**Gmail Trigger** 節點透過 Gmail API 監視 Gmail 或 Google Workspace 信箱，並為每封新電子郵件啟動一次 Workflow。它提供 [IMAP Trigger](./imap-trigger-node.md) 的所有功能以及相同的 `email` 輸出，並新增 Gmail 獨有的功能：收件匣分頁（Primary、Promotions 等）、標籤、別名，以及執行開始後 Heym 對電子郵件採取的動作，例如將其標示為已讀。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 0 |
| 輸出 | 1 |
| 輸出內容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## 參數

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 認證（Google OAuth） |
| `pollIntervalMinutes` | Integer | Heym 檢查信箱的頻率。最小值與預設值為 `1` |
| `gmailMailbox` | String | 哪些郵件會啟動執行。請參閱[信箱](#mailboxes)。預設值為 `inbox` |
| `gmailLabelId` | String | 當 `gmailMailbox` 為 `label` 時的 Gmail 標籤 ID。`gmailLabelName` 會保留其顯示名稱 |
| `gmailAliases` | String[] | 只有傳送至或投遞至這些位址之一的電子郵件才會啟動執行。留空表示任何位址 |
| `gmailAfterAction` | String | 執行開始後 Heym 對電子郵件採取的動作。請參閱[執行開始後](#after-the-run-starts)。預設值為 `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**。在執行期間將每個附件儲存到 Workflow 所有者的 Heym Drive。預設為關閉 |

這些欄位儲存一般值而非運算式：輪詢器在任何執行存在之前會先讀取它們。

## 設定指南

### 1. 建立 `gmail` 認證

1. 在 [Google Cloud Console](https://console.cloud.google.com) 中啟用 **Gmail API**。
2. 設定 OAuth 同意畫面並建立 **Web 應用程式** 類型的 OAuth 用戶端。如果應用程式處於測試模式，請將您的 Google 帳戶新增為測試使用者。
3. 將 `https://your-heym-domain/api/credentials/gmail/oauth/callback` 註冊為已授權的重新導向 URI。對於本機開發，請使用瀏覽器的 Heym 來源與相同路徑。
4. 開啟 **Dashboard → Credentials → New → Gmail (OAuth2)**，輸入名稱、Client ID 和 Client Secret，然後按一下 **連線** 並使用要監視的 Gmail 帳戶登入。
5. 允許 Heym 讀取、傳送和整理您的郵件（`gmail.modify`）。隨後認證會顯示已連線的位址。

Token 在儲存時會加密並自動重新整理。`gmail.modify` 允許 Heym 讀取郵件、變更標籤並將郵件移至 Trash，也允許 [Gmail Send](./gmail-send-node.md) 以該帳戶傳送郵件。它無法永久刪除郵件。

### 2. 將節點新增至您的 Workflow

1. 將 **Gmail Trigger** 拖曳到畫布上，並選取您的 `gmail` 認證。
2. 選擇一個 **Mailbox**。對於 **A label…**，從清單中選擇帳戶的某個標籤。
3. 選填：在 **Only email sent to** 下列出位址。帳戶自身的位址（主要位址及其 **Send mail as** 別名）會顯示為可點擊的標籤塊。
4. 選擇 **After the run starts** 後的動作，並在後續節點需要檔案時開啟 **Download attachments to Drive**。

## 信箱

| `gmailMailbox` | 觸發執行的郵件 |
|----------------|------------------|
| `inbox` | 收件匣中的每封電子郵件，無論位於哪個分頁 |
| `primary` | **Primary** 分頁中的收件匣電子郵件，即不在 Social、Promotions、Updates 或 Forums 中的郵件 |
| `social`、`promotions`、`updates`、`forums` | 該分頁中的收件匣電子郵件 |
| `important` | Gmail 標示為重要的電子郵件 |
| `starred` | 您加上星號的電子郵件 |
| `sent` | 帳戶傳送的電子郵件 |
| `all` | 所有已接收的電子郵件，包括已封存的郵件（例如 Gmail 篩選器略過收件匣的郵件）。帳戶自身傳送的郵件不包括在內 |
| `label` | 帶有選取標籤的電子郵件 |

電子郵件送達信箱時會啟動執行，之後被移入或標記到該信箱時也會啟動：為電子郵件加上星號會啟動 `starred` 執行，套用標籤的 Gmail 篩選器會啟動 `label` 執行。離開信箱後又回來的電子郵件會啟動新的執行，就像被移回 IMAP 資料夾的郵件一樣。草稿、Spam 和 Trash 永遠不會啟動執行。

## 別名

在 **Only email sent to**（`gmailAliases`）中設定位址後，只有當這些位址之一出現在電子郵件的 `To`、`Cc`、`Delivered-To`、`X-Original-To` 或 `X-Forwarded-To` 位址中時，才會啟動執行。比對不區分大小寫；對於 `gmail.com` 位址，還會忽略 Gmail 所忽略的點號，因此 `jane.doe@gmail.com` 會與 `janedoe@gmail.com` 相符。

適用於：

- **Send mail as** 別名或 Google Workspace 別名，例如 `sales@example.com`
- 加號位址，例如 `me+invoices@gmail.com`。加號位址只與自身相符：`me@gmail.com` 不會與傳送至 `me+invoices@gmail.com` 的郵件相符，反之亦然。

## 執行開始後

| `gmailAfterAction` | 在 Gmail 中的效果 |
|--------------------|-----------------|
| `none` | 不做任何事。電子郵件保持原樣（預設） |
| `markRead` | 將電子郵件標示為已讀 |
| `archive` | 將其從收件匣中移除 |
| `markReadAndArchive` | 同時執行兩者 |
| `trash` | 將其移至 Trash，Gmail 會保留 30 天 |

無論執行結果為何，也無論執行是在等待人工審查還是在另一個[執行個體](../reference/cluster.md)上執行，只要電子郵件的執行已經開始，Heym 就會套用該動作。如果完全無法啟動執行，電子郵件會保持原樣。Gmail 拒絕的動作會被記錄，下一封電子郵件仍會執行。Heym 永遠不會永久刪除郵件。

如果 Trigger 的動作會將電子郵件移出信箱（archive、Trash），同一信箱上的另一個 Gmail Trigger 在稍後輪詢時可能會錯過該電子郵件。請為此類 Workflow 使用相同的 Trigger，或改用 `markRead`。

## Trigger 語意

- 首次輪詢會記錄信箱的目前位置，**不會**重播較舊的電子郵件。
- 每封新電子郵件都會以 `trigger_source = "gmail"` 啟動一次個別的執行，最多一次，在多 Worker 和多執行個體安裝中也是如此。
- 一次輪詢最多處理 50 封電子郵件；其餘會在下次輪詢時執行。
- 當認證重新連線至另一個 Google 帳戶，或 Gmail 不再保留上次輪詢以來的信箱記錄時（關閉約一週後），Trigger 會重新記錄信箱的目前位置，而不啟動執行。
- 關閉再重新開啟 Trigger 後，會從當時的信箱狀態開始。

## 輸出欄位

`email` Payload 具有與 [IMAP Trigger](./imap-trigger-node.md#output-fields) 相同的欄位（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`），但不包含 IMAP 的 `uid`，並額外提供：

| 運算式 | 說明 |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail 郵件 ID |
| `$nodeLabel.email.threadId` | Gmail 對話串 ID |
| `$nodeLabel.email.labelIds` | 郵件的 Gmail 標籤，例如 `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmail 對內文的簡短預覽 |
| `$nodeLabel.attachments` | 每個附件一項，依電子郵件中的順序排列 |
| `$nodeLabel.file_ids` | 已儲存附件的 Drive 檔案 ID；開關關閉時為 `[]` |
| `$nodeLabel.triggered_at` | Workflow 執行的 ISO 時間戳記 |

## Heym Drive 中的附件

**Download attachments to Drive** 的運作方式與 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)相同：使用相同的 `attachments` 項目欄位和 `skipped_reason` 值，每封電子郵件最多 10 個附件，每個附件都在 Drive 檔案大小限制內。Heym 在執行期間會透過 Gmail ID 重新擷取電子郵件，因此被執行後動作移至 Trash 的電子郵件仍可讀取。這些執行會留在 Drive 檔案所在的 [main 執行個體](../reference/cluster.md)上。

## 範例 Workflow

**Primary 收件匣 → 摘要 → 標示為已讀**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** 標籤 `supportGmail`，Mailbox **Primary tab**，After the run starts **Mark as read**
- **LLM** 使用者訊息：`"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**發票標籤 → 讀取 PDF → 封存**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** 標籤 `invoiceGmail`，Mailbox **A label…** `Invoices`，**Mark as read and archive**
- **Agent** 使用者訊息：`"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## 備註

- 非 Gmail 的電子郵件供應商請使用 [IMAP Trigger](./imap-trigger-node.md)。
- 附件內容永遠不會進入 Workflow 輸入或執行歷史；只有中繼資料會進入。
- 監視 `sent` 並透過相同帳戶傳送電子郵件的 Workflow 會再次啟動自身。請先依收件者或主旨篩選。

## 相關內容

- [Triggers](../reference/triggers.md)：每個 Workflow 進入點
- [第三方整合](../reference/integrations.md#gmail-oauth2)：Gmail 認證設定
- [憑證共用](../reference/credentials-sharing.md#gmail-mailbox-access)：共用 Gmail 認證允許的內容
- [Gmail Send](./gmail-send-node.md)：從同一個 Gmail 帳戶回覆
- [Send Email](./send-email-node.md)：透過 SMTP 回覆或轉寄內送郵件
