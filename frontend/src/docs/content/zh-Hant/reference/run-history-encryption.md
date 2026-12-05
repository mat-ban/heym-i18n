# 執行歷史加密

執行歷史加密會在靜態儲存時加密 Workflow 執行的輸入、輸出和節點結果。預設情況下，包括 Workflow 所有者和執行個體管理員在內，沒有人能看見它們。當有人需要查看某次執行時，他們會在[執行歷史](./execution-history.md)中解鎖，伺服器會為該單次請求解密，解鎖動作會寫入[稽核記錄](./audit.md)。

## 何時使用

用於執行會攜帶人們不應瀏覽之資料的生產 Workflow：來自表單、聊天和收件匣的個人資料，人力資源和薪資步驟，病患或客戶記錄，付款詳細資訊。Workflow 會繼續執行並保留其歷史；只有內容會被密封，開啟它是一項經記錄的決定，而不是任何人都能做出的點擊。

[Workflow 分析](./workflow-analysis.md)報告會在 Workflow 似乎處理個人資料或與其他人共用時，建議開啟此功能。

## 啟用

開啟 Workflow，取消選取所有節點，然後在 Workflow 層級的 **Properties** 面板中開啟 **Encrypt run history**。只有 Workflow 所有者可以變更它；協作者可以看到其狀態。每次變更都會以 `workflow.run_history_encryption` 記錄，並帶有 `enabled=true` 或 `enabled=false`。

該設定從那一刻起生效：

- 在開啟期間寫入的執行都會被加密，無論由什麼啟動：Webhook、Trigger、Cron、MCP、Portal、看板、儀表板小工具，以及畫布上的編輯器測試執行。
- 由加密執行啟動的子 Workflow 執行也會被加密。
- 關閉它不會解密任何內容。在開啟期間記錄的執行會保持加密。

## 儲存的內容

| 執行的部分 | 儲存方式 |
|-----------------|-----------|
| 輸入、輸出 | 加密 |
| 節點輸出、錯誤、工具呼叫、審查詳細資訊 | 加密 |
| 執行過哪些節點、其狀態和持續時間 | 明文，以便時間軸、分析和警示繼續運作 |
| 狀態、開始時間、持續時間、Trigger、執行個體 | 明文，與所有執行相同 |

當執行仍在進行時，其他執行個體讀取的登錄資料列會以相同方式密封保存其輸入和節點結果。

在[並行佇列](./webhooks.md#concurrency-limit-and-queued-runs)中等待或經過[負載平衡](./cluster.md)的執行也會留下佇列資料列。其輸入及其結果的輸出部分會以相同的金鑰密封，執行它的執行個體會在記憶體中解密它們。

該設定涵蓋執行歷史。LLM 和 Agent 呼叫也會記錄為 [Traces](../tabs/traces-tab.md)，它們與執行歷史分開保存。

加密採用 AES-256-GCM。每次執行都會以屬於 Workflow 所有者、由為該使用者保存的隨機密鑰衍生出的金鑰密封。該密鑰會使用伺服器的 `ENCRYPTION_KEY` 包裝，絕不會由任何 API 傳回，並像認證一樣透過[金鑰輪換](./security.md#rotating-the-key)重新加密。每個密文都繫結至其自身的執行，因此無法複製到另一次執行上。

## 解鎖執行

加密的執行會在兩個歷史記錄對話框中顯示鎖定圖示。選取其中一項時，會在其資料的位置顯示 **Encrypted run**。

1. 按一下 **Unlock**。
2. 在對話框中確認。它會告訴您：您的帳戶、Workflow、執行和時間將寫入稽核記錄。
3. 該執行會在本次工作階段的剩餘時間內開啟，並顯示其輸入、輸出和節點結果。

歷史記錄對話框在解鎖之前絕不會收到加密執行的資料，因此資料不會事先透過網路傳輸。解鎖需要至少對 Workflow 具有讀取權限，並且無論所有者、協作者或管理員，都會以 `workflow.history_unlock` 記錄，並帶有 `permission` 和 `owned` 欄位。被拒絕的解鎖會以 `outcome=denied` 記錄。

在解鎖之前，鎖定的執行無法透過 **Bring to Canvas** 或按兩下帶到畫布上。指向鎖定執行的執行連結會先詢問 **Open this encrypted run?**，確認後就是同一次受稽核的解鎖。

歷史記錄搜尋在伺服器上執行，對於加密執行，僅依 Workflow、狀態和 Trigger 比對。您在本次工作階段中已解鎖的執行還會在兩個歷史記錄對話框中於瀏覽器內依內容比對。

## 觀看執行中的執行

當畫布透過 **Open live**、執行連結或追蹤某人而連接到此類 Workflow 的仍在進行或等待[審查](./human-in-the-loop.md)的執行時，它會先詢問 **Watch this encrypted run?**（對於已暫停的執行則詢問 **Open this encrypted run?**）。您在編輯器中啟動並因審查而暫停的執行，也會在畫布繼續追蹤之前詢問。在您確認之前，不會串流任何內容。確認會以 `workflow.live_run_unlock` 記錄，隨後執行會串流其輸入和節點結果，包括最終結果。在編輯器中啟動執行的人可以直接觀看它。

[Heym Work](./heym-work.md) 在 Activity 和 Quick Drawer 中以相同方式顯示加密執行，並透過相同的受稽核步驟解鎖它們。

## 哪些內容會略過加密的執行

所有其他讀取執行內容的功能都會排除加密執行，並說明排除了多少個：

| 讀取者 | 行為 |
|--------|----------|
| Chat `get_workflow_run_history`（以及透過 MCP 的 `heym_chat`） | 列出執行但不包括加密執行，並新增 `encrypted_runs_skipped`；拒絕提供加密執行的詳細資訊 |
| Chat `get_recent_executions` | 排除加密執行，新增 `encrypted_runs_skipped` |
| [Heym 節點](../nodes/heym-node.md)的 **Get Execution History** | 從 `executions` 中排除加密執行，新增 `encrypted_skipped` |
| 執行狀態 URL 和 MCP `heym_execution_status` | 僅向啟動該執行、並持有其佇列回應所傳回之 `status_token`（MCP：`run_token`）的呼叫者傳回輸出；其他所有人只會收到帶有 `encrypted: true` 的狀態，而沒有輸出 |
| [Evals](../tabs/evals-tab.md) 範例輸入 | 使用最新的未加密執行 |
| 歷史記錄搜尋 | 比對加密執行的 Workflow 名稱、狀態和 Trigger，絕不比對其內容 |

計數和持續時間仍包括加密執行，因此 [Analytics](../tabs/analytics-tab.md)、[Alerts](../tabs/alerts-tab.md) 和狀態細分保持不變。繼續已暫停執行的工作，例如 [Human-in-the-Loop](./human-in-the-loop.md) 恢復或[看板](../tabs/board-tab.md)鏈，會在伺服器上解密以繼續，並且絕不會顯示資料。

## 相關內容

- [執行歷史](./execution-history.md)
- [稽核記錄](./audit.md)
- [安全性](./security.md)
- [Workflow 分析](./workflow-analysis.md)
