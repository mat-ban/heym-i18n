# Outlook Trigger

**Outlook Trigger** 節點透過 Microsoft Graph 監視 Outlook.com 或 Microsoft 365（公司或學校）信箱，並為每封新電子郵件啟動一次 Workflow。它提供 [IMAP Trigger](./imap-trigger-node.md) 的所有功能以及相同的 `email` 輸出，並新增 Outlook 特有的功能：Focused 和 Other 收件匣、郵件資料夾、標記的電子郵件、別名，以及執行開始後 Heym 對電子郵件採取的動作，例如將其標示為已讀。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 0 |
| 輸出 | 1 |
| 輸出內容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## 參數

| 參數 | 型別 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 認證（Microsoft OAuth） |
| `pollIntervalMinutes` | Integer | Heym 檢查信箱的頻率。最小值與預設值為 `1` |
| `outlookMailbox` | String | 哪些郵件會啟動執行。請參閱[信箱](#mailboxes)。預設值為 `inbox` |
| `outlookFolderId` | String | 當 `outlookMailbox` 為 `folder` 時的郵件資料夾 ID。`outlookFolderName` 會保留其路徑，例如 `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**。只有信箱中已標記的電子郵件才會啟動執行。請參閱[標記的電子郵件](#flagged-email)。預設為關閉 |
| `outlookAliases` | String[] | 只有傳送至或投遞至這些位址之一的電子郵件才會啟動執行。留空表示任何位址 |
| `outlookAfterAction` | String | 執行開始後 Heym 對電子郵件採取的動作。請參閱[執行開始後](#after-the-run-starts)。預設值為 `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**。在執行期間將每個附件儲存到 Workflow 所有者的 Heym Drive。預設為關閉 |

這些欄位儲存一般值而非運算式：輪詢器在任何執行存在之前會先讀取它們。

## 設定指南

### 1. 建立 `outlook` 認證

1. 在 [Microsoft Entra admin center](https://entra.microsoft.com) 中開啟 **App registrations → New registration**。在 **Supported account types** 下，選擇允許連線的帳戶：任何組織加個人 Microsoft 帳戶，或僅您的組織。
2. 新增 **Web** 重新導向 URI：`https://your-heym-domain/api/credentials/outlook/oauth/callback`。對於本機開發，請使用瀏覽器的 Heym 來源與相同路徑。
3. 在 **API permissions** 下，新增 Microsoft Graph 委派權限 `Mail.ReadWrite`、`Mail.Send`、`User.Read` 和 `offline_access`。如果您的組織不允許使用者對應用程式表示同意，則由管理員按一下 **Grant admin consent**。
4. 在 **Certificates & secrets** 下建立用戶端密碼，並複製其 **Value**。
5. 開啟 **Dashboard → Credentials → New → Outlook Mail (OAuth2)**，輸入名稱、**Application (client) ID**、用戶端密碼和 **Tenant**，然後按一下 **連線** 並使用要監視的信箱登入。

| Tenant | 可以連線的帳戶 |
|--------|-----------------|
| `common`（預設） | 公司、學校和個人的 Microsoft 帳戶 |
| `organizations` | 任何公司或學校帳戶 |
| `consumers` | 僅 Outlook.com、Hotmail 和 Live 帳戶 |
| 租用戶 ID 或網域，例如 `contoso.com` | 該單一組織的帳戶 |

Token 在儲存時會加密並自動重新整理。`Mail.ReadWrite` 允許 Heym 讀取郵件、將其標示為已讀並在資料夾之間移動，`Mail.Send` 允許 [Outlook Send](./outlook-send-node.md) 從該信箱傳送電子郵件。Heym 永遠不會永久刪除郵件。連線後，認證會顯示已連線的位址。

### 2. 將節點新增至您的 Workflow

1. 將 **Outlook Trigger** 拖曳到畫布上，並選取您的 `outlook` 認證。
2. 選擇一個 **Mailbox**。對於 **A folder…**，從清單中選擇帳戶的某個資料夾；巢狀資料夾會顯示其路徑。
3. 開啟 **Flagged email only** 以僅為您標記的電子郵件啟動執行。
4. 選填：在 **Only email sent to** 下列出位址。帳戶自身的位址（主要位址及其別名）會顯示為可點擊的標籤塊。
5. 選擇 **After the run starts** 後的動作，並在後續節點需要檔案時開啟 **Download attachments to Drive**。

### Exchange Server（內部部署）

對於執行自己的 Exchange Server 而非 Microsoft 365 的組織，請在 `outlook` 認證中選擇 **Sign in with → Exchange Server (on-premises)**，並輸入電子郵件地址和 Windows 密碼；使用者名稱（留空則使用電子郵件地址登入）和伺服器為選填。Heym 透過 Exchange Web Services 讀取信箱；請參閱 [Exchange Server 登入](../reference/integrations.md#exchange-server-on-premises)。除了 **Focused** 和 **Other** 之外，所有信箱都可使用，Exchange Server 沒有這兩種信箱。如果 Exchange 拒絕密碼，Trigger 會停止輪詢，直到更新認證。

## 信箱

| `outlookMailbox` | 觸發執行的郵件 |
|------------------|------------------|
| `inbox` | 收件匣中收到的每封電子郵件 |
| `focused` | **Focused** 中的收件匣電子郵件 |
| `other` | **Other** 中的收件匣電子郵件 |
| `important` | 標示為高重要性的電子郵件，位於任何接收郵件的資料夾中 |
| `sent` | 帳戶傳送的電子郵件（Sent Items） |
| `all` | 所有已接收的電子郵件，包括已封存和已分類的郵件。Sent Items、Drafts、Deleted Items、Junk Email 和 Outbox 不包括在內 |
| `folder` | 所選資料夾中的電子郵件，例如 Outlook 規則將郵件歸入的資料夾 |

電子郵件被接收進入信箱時會啟動執行。Outlook 規則歸入資料夾的郵件會計入該資料夾。手動將較舊的電子郵件移入資料夾不會啟動執行；如果您想自行挑選較舊的電子郵件，請使用 **Flagged email only**。

## 標記的電子郵件

開啟 **Flagged email only**（`outlookFlaggedOnly`）後，只有所選信箱中已標記的電子郵件才會啟動執行：

- 為電子郵件加上標記會在下次輪詢時啟動其執行，無論電子郵件有多舊。
- 到達時已標記的電子郵件（例如由規則標記）也會啟動執行。
- 在開啟 Trigger 之前已標記的電子郵件不會啟動執行。
- 取消電子郵件標記後再次標記會啟動另一次執行。將標記標示為完成等同於取消標記。

它可以與每個信箱組合使用：**Inbox** 加 **Flagged email only** 會對收件匣中的標記做出反應，**All mail** 會對任何位置的標記做出反應。Trigger 會追蹤每個信箱最多 1,000 封已標記的電子郵件。

## 別名

在 **Only email sent to**（`outlookAliases`）中設定位址後，只有當這些位址之一出現在電子郵件的 `To`、`Cc`、`Delivered-To`、`X-Original-To` 或 `X-Forwarded-To` 位址中時，才會啟動執行。比對不區分大小寫。

適用於：

- Microsoft 365 別名（信箱的額外位址），例如 `sales@contoso.com`
- 加號位址，例如 `me+invoices@contoso.com`。加號位址只與自身相符。

## 執行開始後

| `outlookAfterAction` | 在 Outlook 中的效果 |
|----------------------|-------------------|
| `none` | 不做任何事。電子郵件保持原樣（預設） |
| `markRead` | 將電子郵件標示為已讀 |
| `archive` | 將其移至 Archive 資料夾 |
| `markReadAndArchive` | 同時執行兩者 |
| `delete` | 將其移至 Deleted Items，仍可復原 |

無論執行結果為何，也無論執行是在等待人工審查還是在另一個[執行個體](../reference/cluster.md)上執行，只要電子郵件的執行已經開始，Heym 就會套用該動作。如果完全無法啟動執行，電子郵件會保持原樣。Outlook 拒絕的動作（例如在沒有 Archive 資料夾的信箱上執行 **Archive**）會被記錄，下一封電子郵件仍會執行。Heym 永遠不會永久刪除郵件。

## Trigger 語意

- 首次輪詢會記錄信箱的目前位置，**不會**重播較舊的電子郵件。
- 每封新電子郵件都會以 `trigger_source = "outlook"` 啟動一次個別的執行，最多一次，在多 Worker 和多執行個體安裝中也是如此。
- 在收到後最多 10 分鐘內出現在信箱中的電子郵件仍會啟動其執行。
- 一次輪詢最多處理 50 封電子郵件；其餘會在下次輪詢時執行。
- 變更帳戶、信箱、資料夾或 **Flagged email only** 會重新記錄信箱的目前位置，而不啟動執行。
- 關閉再重新開啟 Trigger 後，會從當時的信箱狀態開始。

## 輸出欄位

`email` Payload 具有與 [IMAP Trigger](./imap-trigger-node.md#output-fields) 相同的欄位（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`），但不包含 IMAP 的 `uid`，並額外提供：

| 運算式 | 說明 |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook 郵件 ID（電子郵件在資料夾之間移動時保持不變） |
| `$nodeLabel.email.conversationId` | Outlook 對話 ID |
| `$nodeLabel.email.folderId` | 電子郵件所在資料夾的 ID |
| `$nodeLabel.email.categories` | 電子郵件的 Outlook 類別，例如 `["Red category"]` |
| `$nodeLabel.email.importance` | `low`、`normal` 或 `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` 或 `other` |
| `$nodeLabel.email.flagged` | 電子郵件是否已標記 |
| `$nodeLabel.email.isRead` | 輪詢看到電子郵件時它是否已讀 |
| `$nodeLabel.email.webLink` | 在 Outlook on the web 中開啟電子郵件的連結 |
| `$nodeLabel.email.snippet` | Outlook 對內文的簡短預覽 |
| `$nodeLabel.attachments` | 每個附件一項，依電子郵件中的順序排列 |
| `$nodeLabel.file_ids` | 已儲存附件的 Drive 檔案 ID；開關關閉時為 `[]` |
| `$nodeLabel.triggered_at` | Workflow 執行的 ISO 時間戳記 |

## Heym Drive 中的附件

**Download attachments to Drive** 的運作方式與 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)相同：使用相同的 `attachments` 項目欄位和 `skipped_reason` 值，每封電子郵件最多 10 個附件，每個附件都在 Drive 檔案大小限制內。Heym 在執行期間會透過 Outlook ID 重新擷取電子郵件，因此被執行後動作移至 Archive 或 Deleted Items 的電子郵件仍可讀取。這些執行會留在 Drive 檔案所在的 [main 執行個體](../reference/cluster.md)上。

## 範例 Workflow

**Focused 收件匣 → 摘要 → 標示為已讀**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** 標籤 `supportOutlook`，Mailbox **Focused Inbox**，After the run starts **Mark as read**
- **LLM** 使用者訊息：`"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**標記電子郵件 → 建立後續追蹤工作**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** 標籤 `flaggedOutlook`，Mailbox **Inbox**，**Flagged email only** 開啟
- **Agent** 使用者訊息：`"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**發票資料夾 → 讀取 PDF → 封存**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** 標籤 `invoiceOutlook`，Mailbox **A folder…** `Inbox / Invoices`，**Mark as read and move to Archive**
- **Agent** 使用者訊息：`"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## 備註

- Gmail 請使用 [Gmail Trigger](./gmail-trigger-node.md)，其他電子郵件供應商請使用 [IMAP Trigger](./imap-trigger-node.md)。Microsoft 365 已不再接受透過 IMAP 使用密碼，因此 Outlook 信箱應優先使用此節點。
- Trigger 會讀取已登入使用者自己的信箱。
- 附件內容永遠不會進入 Workflow 輸入或執行歷史；只有中繼資料會進入。
- 監視 `sent` 並透過相同帳戶傳送電子郵件的 Workflow 會再次啟動自身。請先依收件者或主旨篩選。

## 相關內容

- [Triggers](../reference/triggers.md)：每個 Workflow 進入點
- [第三方整合](../reference/integrations.md#outlook-mail-oauth2)：Outlook 認證設定
- [憑證共用](../reference/credentials-sharing.md#outlook-mailbox-access)：共用 Outlook 認證允許的內容
- [Outlook Send](./outlook-send-node.md)：從同一個 Outlook 信箱回覆
- [Send Email](./send-email-node.md)：透過 SMTP 回覆或轉寄內送郵件
