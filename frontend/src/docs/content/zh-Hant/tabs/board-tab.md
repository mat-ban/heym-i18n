# Board

**Board** 分頁是一個 agentic kanban board。工作會在各欄之間流動，而每一欄都可以執行 Heym workflows。一張卡片不只是任務——它是一個持續存在的 agentic job，承載著上下文、對話歷史、執行狀態、輸出，以及 workflow runs。

<video src="/features/showcase/board.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/board.webm">▶ Watch Board demo</a></p>
-->

## Boards 與欄

- 您可以依需求建立任意數量的 boards。新的 board 會以預設欄位 **Backlog → Planning → Development → Done** 開始。
- 每個 board 都需要一個 **Agentic Kanban Model**（一組 credential 加上一個 model）。這是強制性的——New board 對話框在沒有它的情況下不會建立 board，而沒有設定它的 board 會使其操作保持停用——因為正是這個 model 將每張卡片對應到其所執行 workflows 的輸入，並將其輸出轉換回可讀的文字。
- board 標題中的齒輪圖示會開啟 board 設定：名稱、描述（顯示於標題下方）以及 Agentic Kanban Model。
- 欄位完全可編輯：可從欄設定中新增、重新命名、變更顏色、重新排序或刪除（欄必須為空才能刪除）。
- 卡片依優先順序垂直排列——拖曳即可重新排序。
- 您也可以從 [Chat 分頁](./chat-tab.md) 以自然語言請求建立卡片。Chat 會在需要時請您選擇一個 board，並一律將卡片加入該 board 的第一欄。

## 分享 board

Board 設定也可將 board 分享給 **users**（依 email）與 **teams**，並具備 `read` 或 `write` 權限：

- **read**——board 及其卡片可被看見，但無法變更任何內容：不能新增卡片、不能移動、不能留言、不能執行。
- **write**——完整使用 board：卡片、移動、留言與執行。
- 只有 **owner** 會看到齒輪與刪除按鈕，且只有 owner 能變更 board 的設定、其 Agentic Kanban Model 或其分享設定。

### 執行使用誰的憑證

chain 以**啟動**它的使用者身分執行：移動卡片、按下 **Run** 或在規劃步驟回答等待中卡片的人。其 Workflow 使用該使用者的憑證和全域變數，就像該使用者從編輯器啟動的執行一樣，無論 board 歸誰所有，也無論誰將 Workflow 加入該欄。Workflow 寫入的全域變數也會儲存到該使用者。

- 自動推進保持同一使用者：一個人移動的卡片，其後每一欄的 chain 都以該人的身分執行。
- [審查或 Codex 問題](#human-in-the-loop-and-codex-questions)獲得回答後，chain 的其餘部分仍以啟動它的使用者身分執行，而不是以回答者的身分執行。
- chain 中的 Workflow 必須**分享給**啟動該次執行的使用者（或歸其所有）。如果沒有，該步驟不會執行：卡片顯示「*Workflow* did not run: it is not shared with the user who started the run」，變成紅色，並略過剩餘步驟。
- 讀取 `$credentials.<name>` 或在節點中使用所選憑證的 Workflow，僅對可以使用該憑證的協作者有效：請與他們分享該憑證，或讓每位協作者新增自己同名的憑證。
- Agentic Kanban Model 仍是 board 設定：卡片對應和輸出摘要對所有人使用擁有者的模型。

## 卡片附件

開啟一張卡片並使用 **Attach file** 為其新增檔案——將檔案拖放到方框中，或使用按鈕選取，並可從同一份清單中移除。附件會儲存於 [Drive](./drive-tab.md)。

每次執行都會**在 workflows 開始前解析附件**，依類型處理：

- **Documents**（pdf、markdown、csv、json、text）會被擷取為文字，每個檔案上限為 20,000 個字元，存放於附件的 `text` 欄位。
- **Images** 會以 `url` 形式交付，由 vision 路徑直接載入（LLM 節點的 image 輸入可直接接受它）。
- **其他任何內容**則以單純的參照形式傳遞（`name`、`url`、`mime_type`）。

Workflows 可於 `$input.card.attachments` 讀取它們（且無論 mapper 對應了什麼，一律可於 `$input.board.attachments` 讀取）。Agentic Kanban Model 也會看到擷取出的文字與 image URLs，因此它可以將附件直接對應到 workflow 所預期的欄位。

## 欄的 workflow chains

每一欄都可以設定一個**有序的 workflows 清單**（即 chain）。當卡片移入具有 chain 的欄時：

1. chain 會在背景自動開始——移動本身永遠不會等待。
2. Workflows 會**依序**執行。每個 workflow 的輸出會在下一個開始前附加到卡片上下文。
3. 若某個 workflow 失敗，chain 會停止：剩餘的環節會被略過，且卡片會轉為**紅色**。
4. 當每個環節都成功時，卡片會轉為**綠色**。當 chain 正在執行時，卡片會以**琥珀色**脈動；若某次執行因人工審核而暫停，則會顯示靜態的琥珀色狀態。

執行會以 `board` trigger source 記錄於 [Execution History](../reference/execution-history.md)，且每張卡片會保留自己的執行清單，包含各 workflow 的輸出與錯誤。在 workflow 執行期間開啟卡片，並在該次執行旁選擇 **Open live**，即可將編輯器附加到該次確切的執行。相同的 canvas 動畫、增量 Debug logs 與最終結果會隨之出現，而不會啟動第二次執行。

## Workflow 會接收什麼

鏈會傳遞一個標準 payload 作為 Workflow 的輸入。使用一般的
[表達式](../reference/expression-dsl.md)（例如 `$input.card.title`）來讀取它：

```json
{
  "triggered_by": "board",
  "rerun": false,
  "card": {
    "id": "…",
    "title": "Write launch email",
    "content": "Draft the launch email for the beta",
    "metadata": { "attachments": [{ "name": "brief", "url": "…" }] },
    "comments": [{ "author": "user", "content": "…", "created_at": "…" }],
    "history": [{ "kind": "event", "content": "…", "created_at": "…" }],
    "previous_outputs": [{ "workflow_name": "…", "output": {}, "finished_at": "…" }]
  },
  "board": { "id": "…", "name": "…" },
  "move": { "from_column": "Backlog", "to_column": "Planning" },
  "chain": { "position": 0, "length": 2, "previous_workflow_outputs": [] }
}
```

- `comments` — 卡片上的每一則留言，最舊的排在最前面。
- `history` — 完整的活動時間軸（留言、移動、輸出），上限為最近 200 筆。
- `previous_outputs` — 先前已完成執行的輸出（先前的欄位與後續回合）。
- `chain.previous_workflow_outputs` — *當前*鏈中較早環節的輸出。
- 在後續回合中，`move` 為 `null`，且 `rerun` 為 `true`。

## 規劃迴圈（後續回合）

常見的模式是將規劃 Workflow 放在**第二個欄位**（預設名稱為 Planning — 名稱不重要，位置才是關鍵）。該 Workflow 會豐富卡片內容並提出後續問題：

1. 將卡片移入第二個欄位 — 該 Workflow 會撰寫一份豐富的計畫，並將其問題作為輸出寫回卡片。
2. 在卡片的留言串中回答。該回答會釋放卡片：它會前進到下一個欄位，該欄位會在上下文中帶著該回答接手處理。第二個欄位的鏈不會再次執行。
3. 若要在原地改進計畫，請按下 **Run follow-up round**。同一條鏈會帶著所有累積的上下文再次執行，接著卡片會在該欄位中等待，直到您新增留言來釋放它。

規劃閘門是基於位置，而非名稱：最左側的欄位及其正右方的欄位永遠不會自行前進 — 它們會執行其鏈並在該處等待您（一則留言會釋放第二個欄位）。從第三個欄位起，成功的鏈會自行將卡片向右推進，一路前進到最後一個欄位。重新命名或移除預設的「Planning」標籤並不會改變哪個位置是閘門。一張卡片一次只能有一個進行中的執行。

## Human-in-the-Loop 與 Codex 問題

如果鏈中的 Workflow 暫停 — 在 [Human-in-the-Loop](../reference/human-in-the-loop.md)
節點上、在 agent 的 HITL 工具上，或因為 [Codex](../nodes/codex-node.md) 節點需要
更多資訊 — 該次執行會以待處理狀態被持久化，且卡片會顯示琥珀色的待處理狀態。每次暫停都會保留各自的回答介面：HITL 使用 HITL 審查連結，Codex 使用 Codex 後續畫面。

一旦您回答，鏈會自行恢復：暫停的 Workflow 會完成，其輸出會落到卡片上，該欄位鏈的其餘部分會執行，且卡片會照常前進。如果恢復的執行失敗，卡片會轉為紅色，且其餘環節會被略過。

## 相關內容

- [Workflows](./workflows-tab.md)
- [Execution History](../reference/execution-history.md)
- [Expression DSL](../reference/expression-dsl.md)
- [Human-in-the-Loop](../reference/human-in-the-loop.md)

- **Advance cards automatically** in the board settings is on by default. Turn it off for
  a plain team task board: cards then stay in the column people put them in, and column
  workflows still run when a card enters their column.
- You can also manage the board from the [Chat tab](./chat-tab.md) or any MCP client; see
  [From Chat and MCP](#from-chat-and-mcp).

## Card details

Card details open in a wide dialog on desktop and fit the viewport on phones.

開啟卡片會將位址更新為 `/b/<board-id>/cards/<card-id>`。複製該 URL 即可返回該卡片，或將其分享給有權存取 board 的人。最後一段是 [Heym 節點](../nodes/heym-node.md#board-reads)在 **Get Board Card by ID** 中使用的 UUID。
Use **Preview** beside **Description** to view Markdown formatting, including unsaved
edits. Choose **Edit** to return to the source text, then **Save description** to keep
your changes. Label chips use brighter text in dark mode; hover over a shortened label
to read its full name.

Open a card to set its **Details**:

- **Assignee** — anyone who can open the board: its owner, and the people and team
  members it is shared with.
- **Priority** — Urgent, High, Medium or Low.
- **Due date** — the card shows it as a chip, amber when it is due today and red when it
  is overdue.
- **Labels** — up to ten short labels, such as a client or a project.

Column workflows receive these fields in the card's `metadata` (`assignee_user_id`,
`priority`, `due_date`, `labels`).

If someone else changes the card while you edit it, saving shows a notice and loads their
version instead of overwriting it. An open board checks for changes made elsewhere (by a
teammate, in Heym Work, from Chat or MCP) every few seconds and redraws.

Moving a card that waits for a review asks first: the move cancels that review. A move
never approves a review; reviews are approved only from the review itself.

## From Chat and MCP

The [Chat tab](./chat-tab.md), Heym Work's chat, and any MCP client through `heym_chat`
can manage boards in plain language, with the same permissions as the Board tab:

- list boards, read a board's columns and cards, and list cards across boards filtered by
  assignee ("my tasks"), column, priority, due date (overdue, today, this week), label or
  review state;
- create a board (Chat turns off automatic advancing for a plain task board), rename it or
  change its settings, and delete it after you confirm its name (owner only). A board Chat
  creates uses the chat's credential and model as its Agentic Kanban Model; ask Chat to
  give its model to one of your boards that has none, such as a board made before this;
- add, rename, reorder and delete columns;
- add, edit, assign, move, reorder and delete cards;
- comment on a card, as you. A comment on a card waiting at the planning step answers its
  agent's questions, and the card moves on, as in the card's own comment box. A comment
  never approves a review.
