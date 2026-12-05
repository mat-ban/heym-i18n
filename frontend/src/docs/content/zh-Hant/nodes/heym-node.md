# Heym

**Heym** 節點會讀取 Workflow、執行歷史與[看板](../tabs/board-tab.md)，並將訊息傳送至 [Heym Chat](../tabs/chat-tab.md)。你可以用它建立執行個體清冊、執行摘要，或關於看板上卡片的報告，也可以從 Workflow 將任務交給 Heym 助理。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 1 |
| 輸出 | 1，或在使用 Send Chat Message 等待回覆並儲存 Chat 歷史時為 2（OUT 與 QUESTION） |
| 操作 | `listWorkflows`、`getWorkflow`、`getExecutionHistory`、`getBoard`、`getBoardColumn`、`getBoardCardId`、`sendChatMessage` |
| Credential | 不需要 |

## 參數

| 參數 | 類型 | 說明 |
|-----------|------|-------------|
| `heymOperation` | Select | 要執行哪一項讀取 |
| `heymWorkflowId` | UUID | 目標 Workflow。`getWorkflow` 與 `getExecutionHistory` 必填。在 `getExecutionHistory` 中將其設為 `all`，即可讀取你能觸及的所有 Workflow。支援表達式。 |
| `heymLimit` | String | 要回傳的最大列數。**留空或輸入 `0` 即回傳全部**——這是預設值。支援表達式。 |
| `heymStatus` | String | `getExecutionHistory` 的選用狀態篩選條件。支援表達式。 |
| `heymSinceDays` | String | `getExecutionHistory` 的選用回溯天數。支援表達式。 |
| `heymBoardId` | UUID | `getBoard` 的 **Board ID**。請使用 Board 分頁 URL 中的 Board UUID。 |
| `heymBoardColumnId` | UUID | `getBoardColumn` 的 **Column ID**。請使用 `getBoard` 傳回的欄 UUID。 |
| `heymBoardCardId` | UUID | `getBoardCardId` 的 **Card ID**。請使用 `getBoardColumn` 傳回的卡片 UUID，或卡片 URL 的最後一段。 |
| `heymChatMessage` | String | `sendChatMessage` 的 **Message**。必填，最多 20,000 個字元。支援表達式。 |
| `heymChatNoHistory` | Boolean | **不儲存 Chat 歷史**。預設關閉。 |
| `heymChatContinue` | Boolean | **繼續對話**。預設關閉。不能與**不儲存 Chat 歷史**同時開啟。 |
| `heymChatConversationId` | UUID | 要繼續的 **Conversation ID**。開啟**繼續對話**時顯示。支援表達式。 |
| `heymChatFireAndForget` | Boolean | **不等待回覆**。預設關閉。 |

Workflow 選擇器是一個可搜尋的下拉式選單，列出你能觸及的每一個 Workflow。在 Get Execution History 中，它的第一個項目是 **All workflows**。

使用可搜尋的選擇器依名稱選取可存取的 Board。若要選取欄或卡片，請先選擇其 Board，再依名稱選擇欄，或依標題選擇卡片。選取結果會填入對應的 ID 欄位。你也可以直接在該欄位中輸入 UUID 或表達式。當 Heym 以 Agent 工具的形式連線時，請使用 ID 旁的 Agent 圖示，讓 Agent 在執行階段提供該值。

## 存取範圍

結果的範圍以**該次執行所屬的使用者**為界，也就是其 Credential 與全域變數所解析的同一名使用者：

- **有人執行該 Workflow。** 從畫布、API、執行 Token、Chat 或 MCP 啟動的執行，會以啟動該次執行者的觸及範圍讀取。執行共用 Workflow 的協作者，會看到他們自己能夠開啟的 Workflow，而不是擁有者的。
- **沒有人執行它。** Cron、入口網站、平台事件、匿名 Webhook 與其他觸發執行，都屬於 **Workflow 擁有者**，因此節點會以擁有者的觸及範圍讀取。

對該使用者而言，可見的集合為：

- 他們擁有的 Workflow，
- 直接分享給他們的 Workflow，
- 分享給他們所屬團隊的 Workflow，
- 當他們是[執行個體管理員](../tabs/workflows-tab.md#instance-administration)時，執行個體上的每一個 Workflow。

因此，同一個 Workflow 可能因執行者不同而傳回不同的結果。以此節點建置的排程報告，在每次 Cron 執行時都會傳回擁有者的檢視，而從編輯器測試它的隊友則會看到自己的檢視。

> **Write 權限會影響觸發執行。** 任何對 Workflow 具有 **Write** 權限的人，都可以在 Heym 節點前放置 Cron 或其他 Trigger。該次執行屬於擁有者，因此會以擁有者的觸及範圍讀取，而其輸出會落在 Workflow 的執行歷史中，協作者可以開啟。對於不應觸及你所能觸及內容的人，請給予 **Read** 權限，參閱[分享 Workflow](../reference/workflow-organization.md#sharing-workflows)。若要讓 Workflow 的執行資料不進入任何 Heym 節點，請開啟[加密執行歷史](../reference/run-history-encryption.md)：加密的執行會被計數，但絕不會被列出。請將機密保存在 Credential 中，而不是貼上節點欄位，因為 **Get Workflow** 會傳回節點設定儲存時的內容。

你無法觸及的 Workflow 與不存在的 Workflow 會產生相同的錯誤訊息，因此此節點無法被用來探測 Workflow id。

Board 操作使用 Board 權限。執行所屬的使用者可以讀取他們擁有的 Board，或直接分享給他們、或透過團隊分享給他們的 Board。欄與卡片會從其父 Board 繼承存取權。

**Send Chat Message** 也遵循相同的規則：訊息會傳送至執行該 Workflow 者的 Chat；而在 Cron、入口網站、事件或其他觸發執行中，則傳送至 Workflow 擁有者的 Chat。執行共用 Workflow 的協作者，會以自己的預設模型寫入自己的 Chat，絕不會寫入擁有者的 Chat。由於具有 **Write** 權限的協作者可以在節點前放置 Trigger，他們可以讓擁有者的 Chat 採取動作，包括建置 Workflow，就像觸發執行會使用擁有者的 Credential 一樣。對於不應如此的人，請分享 **Read** 權限。

## 操作

### List Workflows

回傳該次執行所屬使用者能觸及的每一個 Workflow，最近更新的排在最前面。

| Expression | 說明 |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow 摘要的陣列 |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow 名稱 |
| `$nodeLabel.workflows[0].description` | 說明，或 `null` |
| `$nodeLabel.workflows[0].active` | Workflow 是否為啟用狀態 |
| `$nodeLabel.workflows[0].folder_id` | 資料夾 UUID，或 `null` |
| `$nodeLabel.workflows[0].updated_at` | 最後一次儲存的 ISO 時間戳 |
| `$nodeLabel.workflows[0].node_count` | Workflow 包含多少個節點 |
| `$nodeLabel.total` | 套用限制**之前**的完整可觸及數量 |

`total` 刻意採用未受限的計數，因此當你限制回傳的列數時，`$inventory.total` 仍會回報真實的規模。清空 **Limit**，或將其設為 `0`，即會回傳每一個 Workflow——這是預設值。

### Get Workflow

回傳單一 Workflow 的身分與結構。

| Expression | 說明 |
|------------|-------------|
| `$nodeLabel.id`、`$nodeLabel.name`、`$nodeLabel.description` | Workflow 身分 |
| `$nodeLabel.active`、`$nodeLabel.folder_id`、`$nodeLabel.updated_at` | Workflow 中繼資料 |
| `$nodeLabel.node_count` | 節點數量 |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }` 的陣列 |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }` 的陣列 |

`data` 是**完整的節點設定**——每一個欄位都與儲存時一模一樣。這正是讓稽核得以實現的關鍵：如果節點拒絕顯示某個欄位，你就無法掃描 Workflow 找出有人貼進欄位裡的 API key。

這並未授予該次執行所屬使用者原本沒有的任何觸及範圍。此節點的範圍以該使用者在編輯器中本來就能開啟的 Workflow 為界（觸發執行時則為擁有者），而儲存的 Credential 機密仍然不在這裡：節點資料只保留 Credential 的 **id**，機密本身則加密存放在 credentials 資料表中。

### 掃描硬編碼的機密

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

將 `$detail.nodes` 交給 Agent，並請它標記任何看起來像有效金鑰或 Token 的 `data` 值。值得留意的欄位是自由文字欄位——HTTP 節點上的 `curl`、LLM 與 Agent 節點上的 `userMessage` 與 `systemInstruction`，以及 Python 工具主體——因為 Credential id 是無害的 UUID，但貼上的 `sk-…` 可不是。

### Get Execution History

回傳單一 Workflow 的執行歷史項目；當你選擇 **All workflows** 時，則回傳你能觸及的每一個 Workflow 的項目，最新在前。

| Expression | 說明 |
|------------|-------------|
| `$nodeLabel.executions` | 歷史記錄項目的陣列 |
| `$nodeLabel.executions[0].id` | 執行 UUID |
| `$nodeLabel.executions[0].status` | `success`、`error` 等 |
| `$nodeLabel.executions[0].started_at` | ISO 時間戳記 |
| `$nodeLabel.executions[0].execution_time_ms` | 實際經過時間 |
| `$nodeLabel.executions[0].trigger_source` | 啟動該次執行的來源，例如 `cron` 或 `heym_event` |
| `$nodeLabel.executions[0].recovered` | 該次執行是否在當機後被復原 |
| `$nodeLabel.executions[0].inputs` | 該次執行所接收的內容——Trigger 的 Payload 或呼叫方的輸入 |
| `$nodeLabel.executions[0].outputs` | 該次執行的 Workflow 輸出 |
| `$nodeLabel.workflow_id`、`$nodeLabel.workflow_name` | 此歷史記錄所屬的 Workflow；使用 **All workflows** 時為 `null` |
| `$nodeLabel.executions[0].workflow_id`、`$nodeLabel.executions[0].workflow_name` | 使用 **All workflows** 時，每筆執行所屬的 Workflow |
| `$nodeLabel.total` | 在限制**之前**符合條件的執行總數 |
| `$nodeLabel.by_status` | 依狀態分類的計數，例如 `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | 時間範圍的起點；若為完整歷史記錄則為 `null` |
| `$nodeLabel.encrypted_skipped` | 因 Workflow [加密其執行歷史](../reference/run-history-encryption.md) 而未列入 `executions` 的執行 |

歷史記錄項目同時帶有 `inputs` 與 `outputs`——該次執行接收了什麼、回應了什麼——但絕不包含 `node_results`：逐節點的追蹤記錄是資料表中最大的欄位，會讓下游所有內容相形見絀。當你需要完整追蹤記錄時，請透過 API 取得單一執行。

`total` 與 `by_status` 一律描述**整個**符合條件的歷史記錄，即使 **Limit** 限制了傳回的項目數量——因此你可以取出最近五次執行，同時仍能回報準確的失敗次數。

將 **Since (days)** 留空以涵蓋所有內容，**Status filter** 留空以包含所有狀態，**Limit** 留空或設為 `0` 以傳回每一筆項目。

**All workflows** 涵蓋與 [List Workflows](#list-workflows) 相同的集合，此時 `total` 與 `by_status` 會計算其中所有執行。它能在單一節點中回答整個執行個體的問題，例如過去一天有多少次執行失敗，而不必先逐一巡覽 Workflow 清單。

### 讀取 Board

| 操作 | 結果 |
|-----------|--------|
| **Get Board**（`getBoard`） | Board 的 `id`、`name`、`description`、`auto_advance`，以及依 Board 順序排列的 `columns`。每個欄都有 `id`、`board_id`、`name`、`position` 與 `color`。 |
| **Get Board Column**（`getBoardColumn`） | 欄的欄位、`ai_instructions`，以及依欄順序排列的 `cards`。每張卡片都有 `id`、`board_id`、`column_id`、`title`、`position`、`run_status` 與 `path`。空欄會傳回 `cards: []`。 |
| **Get Board Card by ID**（`getBoardCardId`） | 卡片的欄位，加上 `content`、`card_metadata`、`created_at` 與 `updated_at`。`fields` 物件包含 `assignee_user_id`、`priority`、`due_date` 與 `labels`。 |

例如，在標記為 `board` 的節點上，將 **Board ID** 設為 `$input.board_id`。在下一個標記為 `column` 的 Heym 節點上，將 **Column ID** 設為 `$board.columns[0].id`。若該欄有卡片，請將 `$column.cards[0].id` 傳給 **Get Board Card by ID**。將傳回的 `path` 與你的 Heym 位址搭配使用，即可直接連結至該卡片。

使用 `$board.columns[0].name` 取得欄名稱，使用 `$column.cards[0].title` 取得卡片的顯示名稱。

### Send Chat Message

將一則訊息傳送至 [Heym Chat](../tabs/chat-tab.md)，也就是與 Chat 分頁、MCP `heym_chat` 及 A2A 相同的助理。它可以回答、使用其工具、執行 Workflow 及進行建置：儲存、測試與完成 Workflow，以及建立技能。該回合會使用執行所屬使用者的 **Chat default model**，因此此節點沒有模型或 Credential 欄位。請在 Chat 分頁中選擇該模型；若未設定，節點會失敗並說明原因。

| 開關 | 關閉（預設） | 開啟 |
|--------|---------------|----|
| **不儲存 Chat 歷史** | 該回合會儲存為 Chat 分頁中的對話，並以 Workflow 圖示顯示 | 該回合會在暫存對話中執行，該對話永遠不會列出，並在回合結束時刪除 |
| **繼續對話** | 開始新的對話 | 訊息會寫入 **Conversation ID** 中的對話 |
| **不等待回覆** | 節點會等待回覆 | 節點會在訊息被接受後立即傳回；該回合會在背景完成 |

**不儲存 Chat 歷史**與**繼續對話**不能同時開啟：被繼續的對話一定會儲存。

使用**繼續對話**時，若對話已刪除、不存在，或屬於其他人，節點會以 `Conversation not found or not accessible` 失敗。節點絕不會改為開始新的對話。仍在執行中的對話也會使節點失敗。使用**不等待回覆**時，這些檢查仍會在節點傳回之前進行。

**輸出。** 當節點等待回覆並儲存 Chat 歷史時，它具有兩個輸出：

| 回合的結束方式 | 輸出 | `status` |
|--------------------|--------|----------|
| 收到回覆 | OUT | `completed` |
| 節點等待期間在 Chat 分頁中按下停止 | OUT | `canceled` |
| 提出釐清問題 | QUESTION | `input_required` |
| 需要填寫的 Credential 表單 | QUESTION | `auth_required` |

QUESTION 輸出不會暫停執行。請將它連接到會詢問人員的節點，例如 Slack 或電子郵件，並在之後的執行中使用**繼續對話**與相同的 `conversation_id` 來回答。

使用**不等待回覆**時，回覆永遠不會到達節點；使用**不儲存 Chat 歷史**時，對話會被刪除，因此之後無法回答問題。在這兩種情況下，節點只有 OUT：不等待時以 `status: "started"` 觸發；不儲存歷史時則以任何 `status`（包括 `input_required`）觸發。開啟任一開關都會移除原本離開 QUESTION 的邊。

| Expression | 說明 |
|------------|-------------|
| `$nodeLabel.conversation_id` | 訊息所前往的對話；若未儲存歷史則為 `null` |
| `$nodeLabel.status` | `completed`、`canceled`、`input_required`、`auth_required` 或 `started` |
| `$nodeLabel.reply` | 助理的回覆 |
| `$nodeLabel.questions` | 在 QUESTION 時，它提出的釐清問題，每項包含 `id`、`text`（問題本身）與 `type`，並在提供選項時包含 `options`；其他情況為 `[]` |
| `$nodeLabel.tool_names` | 該回合使用的工具 |
| `$nodeLabel.verified` | 當該回合儲存了最新測試執行通過的 Workflow 時為 `true` |
| `$nodeLabel.workflow_links` | 該回合儲存的每個 Workflow，格式為 `{ name, url }` |
| `$nodeLabel.eval_suite_links` | 該回合儲存的每個 eval suite，格式為 `{ name, url }` |
| `$nodeLabel.credential_form_urls` | 在 `auth_required` 時，可在 Heym 中開啟的 Credential 表單 |

不等待時，輸出只有 `conversation_id` 與 `status: "started"`。

**停止與逾時。** 節點等待期間停止執行，或達到 Workflow 逾時，也會停止 Chat 回合。以**不等待回覆**啟動的回合，會在 Workflow 結束後繼續執行。若已儲存 Chat 歷史，請在 Chat 分頁中停止它，其對話會顯示在那裡。若同時開啟**不儲存 Chat 歷史**，該對話永遠不會列出，因此回合會執行到結束。

**迴圈。** Chat 回合可以執行會再次傳送 Chat 訊息的 Workflow。每一次這樣的跳轉，以及每一次子 Workflow 呼叫，都會計入上限 5 次；下一則訊息會以 `Max Heym Chat call depth exceeded` 失敗。

**叢集。** 具有此操作的 Workflow 會在主要執行個體上執行。

## 範例 Workflow

**每日執行個體摘要**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows`，標記為 `inventory`
- **Loop** 逐一處理 `$inventory.workflows`
- **Heym** `getExecutionHistory`，將 `heymWorkflowId` 設為迴圈項目的 `id`、`heymSinceDays` 設為 `1`、`heymLimit` 設為 `5`
- **LLM** 將收集到的執行與狀態計數轉換為易讀的摘要

## 備註

- 不需要 Credential；此節點讀取 Heym 執行時所使用的同一個資料庫。Send Chat Message 會使用執行使用者的 Chat 預設模型。
- **Limit** 是兩個清單操作共用的同一個欄位，且在兩者中意義相同：留空或設為 `0` 會傳回所有內容。
- 此節點接受一般輸入，並可掛載至 Agent 節點作為工具，因此 Agent 可以回答關於你的 Heym 執行個體的問題——或對其進行稽核。
- `getWorkflow` 的 Payload 會隨 Workflow 成長：冗長的 Prompt 與 Python 工具主體全都會在 `data` 內傳輸。
- 將其與 [Heym Trigger](./heym-trigger-node.md) 搭配使用，即可在 Workflow 變更發生時立即反應，而不必依排程輪詢。

## 相關內容

- [Heym Trigger](./heym-trigger-node.md) – 從平台事件啟動 Workflow
- [Execute](./execute-node.md) – 執行另一個 Workflow，而非描述它
- [Loop](./loop-node.md) – 逐一處理傳回的 Workflow 清單
