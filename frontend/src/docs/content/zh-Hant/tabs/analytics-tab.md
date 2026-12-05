# Analytics 分頁

**Analytics** 分頁會顯示您 Workflow 的執行指標與趨勢。您可透過此處監控使用量、效能，並找出瓶頸。

<video src="/features/showcase/analytics.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/analytics.webm">▶ 觀看 Analytics 示範</a></p>

## 摘要統計

- **Total executions** – 所選期間內 Workflow 執行的次數
- **Success rate** – 成功執行的百分比
- **Average duration** – 平均執行時間
- **Time saved** – 預估節省的總時間：每個 Workflow 設定的每次執行節省分鐘數 × 其成功執行次數，並加總所選期間內的數值
- **Trends** – 與前一期間相比的上升／下降指標

## 時間範圍

- **1h**、**3h**、**6h** – 最近 1 小時、3 小時或 6 小時
- **24h** – 過去 24 小時
- **7d** – 過去 7 天
- **30d** – 過去 30 天
- **All** – 所有可用歷史紀錄

統計數據按小時聚合保存，因此每個時間視窗都會完整計入其起始所在的整點小時：在 15:20 查看最近 1 小時，覆蓋範圍為 14:00 至當前時刻；在 15:20 查看 24h，覆蓋範圍為前一天 15:00 至當前時刻。

## Workflow 篩選

- 依特定 Workflow 篩選指標
- **All workflows** – 彙總所有 Workflow 的資料

## 表格

有兩個表格會顯示 Workflow 使用情況：**Most Used**（較寬）與 **Most Failed**。

- **Time Saved** – Most Used 會顯示每個 Workflow 的節省時間加總（每次執行節省分鐘數 × 成功執行次數）。**Not Set** 表示缺少預估值；點擊該處即可在該 Workflow 上開啟對應欄位。
- **可排序欄位** – 點擊欄位標題即可依該欄位排序。再次點擊可切換升冪／降冪。箭頭指標會顯示排序方向。
- **行動裝置標籤** – 在小螢幕上，欄位標籤會縮短（例如「Executions」→「Runs」、「Success」→「OK」、「Error」→「Err」），讓表格無需水平捲動即可完整顯示。

## 圖表

- **Execution Volume Over Time** – 各時間區間執行次數的折線圖
- **Success vs Error Rate** – 比較正常與失敗執行的區域圖
- **Average Latency Over Time** – 顯示回應時間變化的折線圖
- **拖曳選取** – 在任意圖表上點擊並拖曳以聚焦自訂日期範圍。選取範圍必須至少覆蓋圖表上的兩個點；僅按一下不會選取任何內容
- **選取模式** – 選取的範圍會重新整理摘要卡片、圖表與 Workflow 表格，而不會變更基礎預設值
- **Clear Selection** – 深入檢視完畢後，返回預設時間範圍

## 節點類型

在延遲百分位數下方，三張圖表分別展示了所選 Workflow 中各節點類型（Agent、HTTP Request、Code 等）的時間消耗與故障分佈：

- **耗時最多的節點** – 總執行時間排名前 10 的節點類型，以每次呼叫的平均耗時繪製折線。若某一小時內未發生該類型的呼叫，Tooltip 中會顯示 **無呼叫**。
- **故障最多的節點類型** – 發生錯誤次數最多（執行失敗或超時）的前 10 類節點類型，分別按時間區段展示各自的錯誤數。
- **呼叫次數最多的節點類型** – 執行頻率排名前 10 的節點類型，分別按時間區段展示各自的呼叫總數。被略過的節點不計入統計。

將游標懸停在圖表上，即可在指標旁直接檢視對應的節點類型。如果在圖表上某類節點的體量過小（低於圖表中最大項的 1%），則該類型會自動從圖表及其圖例中排除。各圖表完全遵循目前 Workflow 篩選、時間範圍以及您在圖表上手動拖曳選取的區間。節點分析指標自引入該功能之版本開始記錄，執行完成的資料將在約 1 分鐘內呈現。歷史更早的執行記錄不參與統計。

## 自動重新整理

- 啟用自動重新整理，即可讓指標保持更新，無需手動重新載入

## 相關內容

- [Workflows 分頁](./workflows-tab.md) – 受測量的 Workflow
- [Traces 分頁](./traces-tab.md) – 詳細的 Trace 檢視
- [Logs 分頁](./logs-tab.md) – 用於除錯的執行階段日誌
- [Contextual Showcase](../reference/contextual-showcase.md) – 儀表板介面的精簡頁面指南

當圖表顯示出您希望收到通知、而非持續觀察的趨勢時，請將其轉換為 [alert](./alerts-tab.md)：錯誤計數、執行持續時間、LLM 花費與執行次數，皆可設定時間範圍內的閾值。

## Related

- [Operations Runbook (L1): 資源利用](../reference/operations-runbook.md#most-resource-consuming-workflows) - 尋找高容量和長時間執行的工作流程並關聯 CPU、記憶體和 Token
