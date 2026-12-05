# IMAP Trigger

**IMAP Trigger** 節點會以固定間隔輪詢電子郵件信箱，並針對每個新偵測到的郵件啟動一次 Workflow。它是一個零輸入的 Trigger 節點，專為 inbound 電子郵件自動化而設計，例如支援案件分類、共用信箱監控，以及簽核信箱。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 0 |
| 輸出 | 1 |
| 輸出 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## 參數

| 參數 | 類型 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` 認證，包含伺服器、登入資訊、信箱及 SSL 設定 |
| `pollIntervalMinutes` | Integer | Heym 檢查信箱是否有新電子郵件的頻率 |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**。在執行期間將每個附件儲存到 workflow 擁有者的 Heym Drive。預設關閉 |

## 設定指南

### 1. 建立 `imap` 認證

1. 前往 **Settings → Credentials → New Credential**
2. 選擇類型 **IMAP Email Inbox**
3. 輸入：
   - **IMAP Host**（例如 `imap.gmail.com`）
   - **IMAP Port**（多數供應商使用 SSL/TLS 時為 `993`）
   - **Username / Email**
   - **Password / App Password**
   - 選填 **Mailbox**（預設：`INBOX`）
4. 除非您的郵件伺服器明確要求使用非 SSL 的 IMAP，否則請保持 **Use SSL / TLS** 為啟用狀態
5. 儲存認證

### 2. 將節點新增至您的 Workflow

1. 將 **IMAP Trigger** 拖曳至畫布上
2. 選取該節點以開啟 Properties 面板
3. 選擇您的 `imap` 認證
4. 將 **Poll Interval (Minutes)** 設定為整數值，例如 `1`、`5` 或 `15`
5. 當後續節點需要附件檔案本身而不只是檔案名稱時，開啟 **Download attachments to Drive**

## Trigger 語意

- 第一次輪詢會建立目前信箱內容的基準，且**不會**重播較舊的電子郵件。
- 之後的輪詢會針對 IMAP UID 比已儲存游標更新的每封郵件觸發一次。
- 若信箱的 `UIDVALIDITY` 變更，Heym 會重設游標並重新建立基準，以避免重複處理。
- 將 Trigger 指向其他信箱（認證、主機、使用者名稱或資料夾）會建立新的基準，因此該信箱中現有的郵件不會被執行。
- 每封新電子郵件都會以 `trigger_source = "imap"` 啟動一次獨立的 Workflow 執行。

## 輸出欄位

節點觸發後，下游節點可以存取：

| 運算式 | 說明 |
|------------|-------------|
| `$nodeLabel.email` | 完整解析後的電子郵件 Payload |
| `$nodeLabel.email.subject` | 解碼後的主旨 |
| `$nodeLabel.email.from` | 原始 `From` 標頭 |
| `$nodeLabel.email.fromAddresses` | 解析後的寄件者清單 |
| `$nodeLabel.email.toAddresses` | 解析後的收件者清單 |
| `$nodeLabel.email.ccAddresses` | 解析後的副本清單 |
| `$nodeLabel.email.replyToAddresses` | 解析後的回覆位址清單 |
| `$nodeLabel.email.text` | 純文字內文 |
| `$nodeLabel.email.html` | HTML 內文 |
| `$nodeLabel.email.attachments` | 附件中繼資料的陣列（`filename`、`content_type`、`size_bytes`） |
| `$nodeLabel.email.headers` | 解碼後的標頭物件 |
| `$nodeLabel.email.uid` | 用於去重或記錄的 IMAP UID |
| `$nodeLabel.attachments` | 每個附件一個項目，依郵件中的順序排列（見下文） |
| `$nodeLabel.file_ids` | 已儲存附件的 Drive 檔案 ID；開關關閉時為 `[]` |
| `$nodeLabel.triggered_at` | Workflow 執行的 ISO 時間戳記 |

## Heym Drive 中的附件

開啟 **Download attachments to Drive** 後，每個附件都會儲存到 workflow 擁有者的 [Drive](../tabs/drive-tab.md)，來源為 IMAP Trigger。`$nodeLabel.attachments` 中的每個項目包含：

| 欄位 | 說明 |
|-------|-------------|
| `id` | Drive 檔案 ID，檔案未儲存時為 `null` |
| `filename` | 附件的檔案名稱 |
| `content_type` | MIME 類型，例如 `application/pdf` |
| `size_bytes` | 大小（位元組） |
| `download_url` | Drive 下載連結，檔案未儲存時為 `null` |
| `skipped_reason` | 已儲存的檔案為 `null`，否則為 `too_large`、`too_many` 或 `unavailable` |

`$nodeLabel.file_ids` 的形式與 Slack 節點的 `file_ids` 相同。將其放入 [Agent](./agent-node.md) 節點的使用者訊息中，agent 會透過檔案分析開啟這些檔案，或將其傳遞給 [Converter](./converter-node.md) 或 [Drive](./drive-node.md) 節點。

開關關閉時，`$nodeLabel.attachments` 包含與 `$nodeLabel.email.attachments` 相同的中繼資料（`filename`、`content_type`、`size_bytes`），因此讀取 `attachments` 的運算式在兩種模式下都能運作。`email.attachments` 永不改變。

**限制：**

- 超過 Drive 檔案大小限制的附件會以 `too_large` 略過；其餘附件仍會儲存。
- 每封郵件最多儲存 10 個附件。其餘附件以 `too_many` 列出。
- 執行開始時 Heym 會重新取得郵件。如果郵件已被刪除或移動，或信箱已重建（`UIDVALIDITY` 發生變化），則不會儲存任何內容，每個項目都是 `unavailable`。執行會繼續使用郵件文字。
- 儲存錯誤（例如磁碟已滿）會導致該步驟失敗，且不會留下部分檔案。
- 郵件保持未讀狀態：Heym 以唯讀方式開啟信箱。
- 這些執行會留在[主執行個體](../reference/cluster.md)上，Drive 檔案就存放在那裡。

## 範例 Workflow

**Inbound 支援電子郵件 → 摘要 → 路由**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** 標籤：`supportInbox`
- **LLM** 使用者訊息：`"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**：`$supportInbox.email.subject.lower().contains("urgent")`

**發票收件匣 → 讀取 PDF → 記錄**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** 標籤：`invoiceInbox`，開啟 **Download attachments to Drive**
- **Agent** 使用者訊息：`"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** 為每張發票插入一列

## 備註

- 許多服務供應商要求使用**應用程式密碼**而不是主帳戶密碼進行 IMAP 存取。
- 附件內容永遠不會進入 workflow 輸入或執行歷史；只有中繼資料。開啟 **Download attachments to Drive** 以處理檔案本身。
- 帶有檔案名稱的內嵌圖片（例如簽名中的標誌）也計為附件。
- 在下游使用 [Send Email](./send-email-node.md)、[Telegram](./telegram-node.md)、[Slack](./slack-node.md) 或 [DataTable](./datatable-node.md) 來路由或記錄新郵件。

## 相關資訊

- [Triggers](../reference/triggers.md) – 所有 Workflow 進入點的概觀
- [Third-Party Integrations](../reference/integrations.md) – IMAP 認證設定
- [Credentials Tab](../tabs/credentials-tab.md) – 新增及管理 `imap` 認證
- [Send Email](./send-email-node.md) – 回覆或轉寄 inbound 訊息
