# Vectorstores 分頁

**Vectorstores** 分頁用於管理 [RAG](../nodes/rag-node.md) 節點所使用的向量儲存庫。您可以建立儲存庫、上傳文件，並與您的團隊共享。

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ 觀看 Vectorstores 示範</a></p>

## 建立 Vector Store

1. 點擊 **New Vector Store**
2. 輸入名稱與選填的描述
3. 選擇 vector store **credential** – *RAG: Qdrant + OpenAI*（外部 Qdrant 伺服器）、*RAG: Psql + OpenAI*（Heym 自有、透過 pgvector 的 Postgres 資料庫），或 *RAG: Custom Embeddings*（任何與 OpenAI 相容的 embedding endpoint，可指向上述任一後端）。credential 決定了儲存庫的後端。
4. 選填自訂 collection 名稱（預設為自動產生）
5. 儲存

> 儲存庫的後端在建立時即由其 credential 固定。在 RAG 節點中，**Database** 下拉選單會篩選出後端相符的儲存庫。

## 上傳文件

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word 文件** – 依序讀取本文：段落、表格列、內容控制項和文字方塊。修訂內容視為已接受。頁首、頁尾、註腳和註解會被排除
- **Excel 活頁簿** – 讀取每個工作表。第一個非空白列作為欄名，其後的每一列成為一個 chunk，格式為 `Column: value | Column: value`，與 CSV 列相同。每個 chunk 保留其 `sheet` 和 `row` 編號，與 Excel 顯示的一致。沒有名稱的欄以其字母代替，公式讀取為 Excel 最後儲存的值
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – 選擇覆寫或略過重複的檔名
- **Progress** – 擷取過程中會顯示上傳進度

沒有可讀文字的圖片、沒有文字的 Word 文件或 Excel 活頁簿、沒有語音的音訊檔，以及其他類型的二進位檔，都會被拒絕並顯示訊息。

## 管理內容

- **View items** – 檢視各儲存庫的來源群組與文件數量。上傳的檔案會依其檔名分組；
  [RAG 節點](../nodes/rag-node.md)所儲存、本身沒有 `source` 的文件，則會歸類在
  **Added workflow: _name_** 之下，並標示寫入這些文件的 workflow 名稱
- **Delete sources** – 從儲存庫中移除特定檔案或來源群組，包括某個 workflow 新增的所有內容
- **Edit store** – 變更名稱、描述或 credential
- **Search** – 以 `query`（以及 1 到 20 之間的 `limit`，預設為 5）呼叫 `POST /api/vector-stores/{id}/search`，會回傳 RAG 節點搜尋所會回傳的區塊（chunks），最佳比對排在最前面，每個區塊皆附帶其分數與來源。Heym Work 的 RAG 畫面會使用此功能來測試檢索

## 共享

擁有者可以透過電子郵件或與團隊共用 store，並為每次共用選擇權限：

| 權限 | 使用者可以做什麼 |
|------------|----------------------|
| **Read** | 查看 store 及其文件、搜尋它，並在 RAG `search` 操作中使用它 |
| **Write** | Read 允許的所有操作，外加上傳文件、刪除文件和 chunk、忽略失敗的背景上傳，以及執行 RAG `insert`、`upsert` 和 `delete` 操作 |

在對話方塊的下拉式功能表中變更共用的權限，或移除共用
重新命名、刪除和共用 store 保留給擁有者
在權限功能出現之前建立的共用為 **Read**
透過多個共用存取同一 store 的使用者會取得最強的一項權限
共用的 store 會在卡片上顯示其權限（**Shared · Read** 或 **Shared · Write**）
`POST /api/vector-stores/{id}/shares` 和 `/team-shares` 接受 `permission`（`read` 或 `write`，預設 `read`）；再次張貼現有使用者或團隊會更新其權限

## 從 Chat 和 MCP

[Chat](./chat-tab.md)、Heym Work 的 Chat、`heym_chat` [MCP 工具](./mcp-tab.md)和 [A2A](../reference/a2a.md) 會把你的 vector store 視為知識庫：

- **提問** – 當某個 store 的名稱或描述與問題相符時，例如「我們的退款政策對數位商品是怎麼說的？」，Chat 會先搜尋該 store，再執行 Workflow，並根據相符的 chunk 回答，同時列出所用文件。它可以在一步中搜尋最多五個 store，並在它們都無法涵蓋問題時說明這一點
- **列出 store 和文件** – 詢問你有哪些知識庫，或某個知識庫中有哪些文件；Chat 會列出每個文件及其 chunk 數
- **存取** – Chat 可以存取你擁有的 store，以及直接或透過團隊分享給你的 store，並透過與 Heym Work 相同的 search endpoint 搜尋它們
- **描述很重要** – 每一輪都會向 Chat 顯示最多 50 個 store 的名稱和描述的前 200 個字元（其餘按需列出），因此對 store 內容的簡短描述能幫助它選對

## 在 Workflow 中使用

在 [RAG 節點](../nodes/rag-node.md)中，依名稱選擇 vector store。該節點會擷取相關的 chunk，並將其加入 LLM 的 context 中。

## 相關內容

- [Credentials 分頁](./credentials-tab.md) – Vector store credential 設定（Qdrant、Postgres 或自訂 embeddings）
- [RAG 節點](../nodes/rag-node.md) – 節點參考
- [Workflows 分頁](./workflows-tab.md) – 建立使用 RAG 的 workflow
- [Contextual Showcase](../reference/contextual-showcase.md) – 儀表板介面的精簡頁面指南
