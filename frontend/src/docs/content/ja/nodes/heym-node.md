# Heym

**Heym** ノードは Workflow、実行履歴、[かんばんボード](../tabs/board-tab.md) を読み取り、[Heym Chat](../tabs/chat-tab.md) にメッセージを送信します。インスタンスのインベントリ、実行ダイジェスト、ボード上のカードに関するレポートを構築したり、Workflow から Heym アシスタントにタスクを渡したりするために使用します。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 1 |
| 出力 | 1、または Send Chat Message が返信を待ち Chat 履歴を保存している間は 2（OUT と QUESTION） |
| 操作 | `listWorkflows`、`getWorkflow`、`getExecutionHistory`、`getBoard`、`getBoardColumn`、`getBoardCardId`、`sendChatMessage` |
| Credential | 不要 |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `heymOperation` | Select | 実行する読み取り操作 |
| `heymWorkflowId` | UUID | 対象の Workflow。`getWorkflow` と `getExecutionHistory` で必須です。`getExecutionHistory` では `all` に設定すると、アクセスできるすべての Workflow を読み取ります。式を使用できます。 |
| `heymLimit` | String | 返す最大行数。**空のままにするか `0` を入力すると、すべてを返します**——これがデフォルトです。式を使用できます。 |
| `heymStatus` | String | `getExecutionHistory` の任意のステータスフィルター。式を使用できます。 |
| `heymSinceDays` | String | `getExecutionHistory` の任意の遡及日数。式を使用できます。 |
| `heymBoardId` | UUID | `getBoard` の **Board ID**。Board タブの URL にあるボード UUID を使用します。 |
| `heymBoardColumnId` | UUID | `getBoardColumn` の **Column ID**。`getBoard` で取得したカラム UUID を使用します。 |
| `heymBoardCardId` | UUID | `getBoardCardId` の **Card ID**。`getBoardColumn` で取得したカード UUID、またはカード URL の最後のセグメントを使用します。 |
| `heymChatMessage` | String | `sendChatMessage` の **Message**。必須で、最大 20,000 文字です。式を使用できます。 |
| `heymChatNoHistory` | Boolean | **Chat 履歴を保存しない**。デフォルトはオフです。 |
| `heymChatContinue` | Boolean | **会話を続ける**。デフォルトはオフです。**Chat 履歴を保存しない** と同時にオンにはできません。 |
| `heymChatConversationId` | UUID | 続ける **Conversation ID**。**会話を続ける** がオンのときに表示されます。式を使用できます。 |
| `heymChatFireAndForget` | Boolean | **返信を待たない**。デフォルトはオフです。 |

Workflow ピッカーは、アクセス可能なすべての Workflow を一覧表示する検索可能なドロップダウンです。Get Execution History では、最初の項目が **All workflows** です。

検索可能なピッカーを使用して、アクセス可能なボードを名前で選択します。カラムまたはカードを選ぶには、まずそのボードを選択し、次にカラムを名前で、またはカードをタイトルで選択します。選択内容は対応する ID フィールドに入力されます。そのフィールドに UUID や式を直接入力することもできます。Heym が Agent ツールとして接続されている場合は、ID の横にある Agent アイコンを使用して、実行時に Agent から値を供給できます。

## アクセススコープ

結果は、**実行が属するユーザー**（その Credential とグローバル変数が解決されるのと同じユーザー）にスコープされます：

- **誰かが Workflow を実行する場合。** キャンバス、API、実行 Token、Chat、または MCP から開始された実行は、開始した人のアクセス範囲で読み取ります。共有 Workflow を実行したコラボレーターには、所有者の Workflow ではなく、自分が開ける Workflow が表示されます。
- **誰も実行しない場合。** Cron、ポータル、プラットフォームイベント、匿名 Webhook、その他のトリガーによる実行は **Workflow の所有者** に属するため、ノードは所有者のアクセス範囲で読み取ります。

そのユーザーにとって、表示されるセットは次のとおりです：

- 所有している Workflow、
- 直接共有された Workflow、
- 所属するチームに共有された Workflow、
- [インスタンス管理者](../tabs/workflows-tab.md#instance-administration) の場合は、インスタンス上のすべての Workflow。

したがって、同じ Workflow でも実行者によって異なる結果を返すことがあります。このノードで構築されたスケジュールレポートは、Cron 実行のたびに所有者のビューを返しますが、エディターからテストするチームメイトには自分のビューが表示されます。

> **Write アクセスはトリガー実行にも及びます。** Workflow への **Write** 権限を持つ人は誰でも、Heym ノードの前に Cron やその他の Trigger を配置できます。その実行は所有者に属するため所有者のアクセス範囲で読み取り、その出力はコラボレーターが開ける Workflow の実行履歴に入ります。自分がアクセスできる範囲にすべきでない人には **Read** を付与してください。[Workflow の共有](../reference/workflow-organization.md#sharing-workflows) を参照してください。Workflow の実行データをすべての Heym ノードから除外するには、[実行履歴の暗号化](../reference/run-history-encryption.md) をオンにします。暗号化された実行はカウントされますが、一覧には表示されません。シークレットはノードのフィールドに貼り付けるのではなく Credential に保存してください。**Get Workflow** は保存時点のノード設定を返すためです。

アクセスできない Workflow と存在しない Workflow は同じエラーメッセージを生成するため、このノードを使って Workflow id を探ることはできません。

ボード操作にはボードの権限が使用されます。実行のユーザーは、自分が所有するボード、または直接もしくはチームを通じて共有されたボードを読み取ることができます。カラムとカードは親ボードのアクセス権を継承します。

**Send Chat Message** も同じルールに従います。メッセージは Workflow を実行した人の Chat に送信され、Cron、ポータル、イベント、その他のトリガー実行では Workflow 所有者の Chat に送信されます。共有 Workflow を実行したコラボレーターは、所有者の Chat ではなく、自分のデフォルトモデルで自分の Chat に書き込みます。**Write** 権限を持つコラボレーターはノードの前に Trigger を配置できるため、トリガー実行が所有者の Credential を使うのと同じように、所有者の Chat に Workflow の構築を含むアクションを実行させることができます。適切でない人には **Read** を共有してください。

## 操作

### List Workflows

実行のユーザーがアクセスできるすべての Workflow を、最終更新が新しい順に返します。

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow サマリーの配列 |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow 名 |
| `$nodeLabel.workflows[0].description` | 説明、または `null` |
| `$nodeLabel.workflows[0].active` | Workflow がアクティブかどうか |
| `$nodeLabel.workflows[0].folder_id` | フォルダー UUID、または `null` |
| `$nodeLabel.workflows[0].updated_at` | 最終保存の ISO タイムスタンプ |
| `$nodeLabel.workflows[0].node_count` | Workflow に含まれるノード数 |
| `$nodeLabel.total` | 制限が適用される**前**の、アクセス可能な完全な件数 |

`total` は意図的に無制限の件数とされているため、返される行数を制限しても `$inventory.total` は実際のサイズを報告します。**Limit** をクリアするか `0` に設定すると、すべての Workflow を返します——これがデフォルトです。

### Get Workflow

1 つの Workflow の識別情報と構造を返します。

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.id`、`$nodeLabel.name`、`$nodeLabel.description` | Workflow の識別情報 |
| `$nodeLabel.active`、`$nodeLabel.folder_id`、`$nodeLabel.updated_at` | Workflow のメタデータ |
| `$nodeLabel.node_count` | ノード数 |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }` の配列 |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }` の配列 |

`data` は**完全なノード設定**です——保存されたとおりのすべてのフィールドです。これにより監査が可能になります。ノードがフィールドの表示を拒否する場合、誰かがフィールドに貼り付けた API キーを Workflow からスキャンすることはできません。

これは、実行のユーザーが既に持っていないアクセス権を付与するものではありません。このノードは、そのユーザーがエディターで開くことができる Workflow（トリガー実行では所有者）にスコープされており、保存された Credential のシークレットはここには含まれません。ノードデータが保持するのは Credential の **ID** のみであり、シークレット自体は Credential テーブルに暗号化されて保存されています。

### ハードコードされたシークレットのスキャン

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

エージェントに `$detail.nodes` を渡し、有効なキーや Token のように見える `data` 値をフラグ付けするよう依頼します。注意すべきフィールドはフリーテキストのフィールドです——HTTP ノードの `curl`、LLM ノードおよび Agent ノードの `userMessage` と `systemInstruction`、および Python ツールの本体です。Credential ID は無害な UUID ですが、貼り付けられた `sk-…` はそうではないからです。

### Get Execution History

1 つの Workflow の実行履歴エントリを、**All workflows** を選択した場合はアクセス可能なすべての Workflow について、新しい順に返します。

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.executions` | 履歴エントリの配列 |
| `$nodeLabel.executions[0].id` | 実行 UUID |
| `$nodeLabel.executions[0].status` | `success`、`error` など |
| `$nodeLabel.executions[0].started_at` | ISO タイムスタンプ |
| `$nodeLabel.executions[0].execution_time_ms` | 実時間の所要時間 |
| `$nodeLabel.executions[0].trigger_source` | 実行を開始したもの（例：`cron` や `heym_event`） |
| `$nodeLabel.executions[0].recovered` | クラッシュ後に実行が復旧されたかどうか |
| `$nodeLabel.executions[0].inputs` | 実行が受け取った内容 — Trigger の Payload または呼び出し元の入力 |
| `$nodeLabel.executions[0].outputs` | その実行における Workflow の出力 |
| `$nodeLabel.workflow_id`、`$nodeLabel.workflow_name` | 履歴が属する Workflow。**All workflows** の場合は `null` |
| `$nodeLabel.executions[0].workflow_id`、`$nodeLabel.executions[0].workflow_name` | **All workflows** の場合、各実行が属する Workflow |
| `$nodeLabel.total` | 制限を適用する**前**の、一致する実行の総数 |
| `$nodeLabel.by_status` | ステータスをキーとした件数（例：`{ "success": 41, "error": 3 }`） |
| `$nodeLabel.since` | 対象期間の開始、または全履歴の場合は `null` |
| `$nodeLabel.encrypted_skipped` | Workflow が[実行履歴を暗号化](../reference/run-history-encryption.md)しているために `executions` から除外された実行 |

エントリには `inputs` と `outputs`（実行が受け取った内容と返した内容）の両方が含まれますが、`node_results` は含まれません。ノード単位のトレースはテーブル内で最も大きなカラムであり、下流のすべてを圧倒してしまうためです。完全なトレースが必要な場合は、API を通じて単一の実行を取得してください。

`total` と `by_status` は、**Limit** が返されるエントリを制限している場合でも、常に一致する履歴の**全体**を表します。したがって、直近 5 件の実行を取得しつつ、正確な失敗件数を報告できます。

**Since (days)** を空にするとすべてが対象となり、**Status filter** を空にするとすべてのステータスが含まれ、**Limit** を空または `0` にするとすべてのエントリが返されます。

**All workflows** は [List Workflows](#list-workflows) と同じセットを対象とし、`total` と `by_status` はその全体にわたる実行を数えます。Workflow リストを先にループすることなく、過去 1 日間に失敗した実行数など、インスタンス全体の質問に 1 つのノードで回答できます。

### ボードの読み取り

| 操作 | 結果 |
|-----------|--------|
| **Get Board**（`getBoard`） | ボードの `id`、`name`、`description`、`auto_advance`、およびボード順に並んだ `columns`。各カラムには `id`、`board_id`、`name`、`position`、`color` があります。 |
| **Get Board Column**（`getBoardColumn`） | カラムのフィールド、`ai_instructions`、およびカラム順に並んだ `cards`。各カードには `id`、`board_id`、`column_id`、`title`、`position`、`run_status`、`path` があります。空のカラムは `cards: []` を返します。 |
| **Get Board Card by ID**（`getBoardCardId`） | カードのフィールドに加えて `content`、`card_metadata`、`created_at`、`updated_at`。`fields` オブジェクトには `assignee_user_id`、`priority`、`due_date`、`labels` が含まれます。 |

たとえば、`board` というラベルのノードで **Board ID** を `$input.board_id` に設定します。次に `column` というラベルの Heym ノードで **Column ID** を `$board.columns[0].id` に設定します。カラムにカードがあれば、`$column.cards[0].id` を **Get Board Card by ID** に渡します。返された `path` を Heym アドレスと組み合わせて、カードへ直接リンクします。

カラム名には `$board.columns[0].name`、カードの表示名には `$column.cards[0].title` を使用します。

### Send Chat Message

[Heym Chat](../tabs/chat-tab.md) に 1 つのメッセージを送信します。これは Chat タブ、MCP の `heym_chat`、A2A と同じアシスタントです。回答したり、ツールを使用したり、Workflow を実行・構築したりできます。具体的には、Workflow の保存・テスト・完成、およびスキルの作成です。ターンは実行が属するユーザーの **Chat default model** を使用するため、ノードにモデルや Credential のフィールドはありません。そのモデルは Chat タブで選択します。モデルがない場合、ノードは失敗し、その旨を通知します。

| スイッチ | オフ（デフォルト） | オン |
|--------|---------------|----|
| **Chat 履歴を保存しない** | ターンは Chat タブの会話として保存され、Workflow アイコンとともに表示されます | ターンは一時的な会話で実行され、一覧には表示されず、ターンの終了時に削除されます |
| **会話を続ける** | 新しい会話が開始されます | メッセージは **Conversation ID** の会話に書き込まれます |
| **返信を待たない** | ノードは返信を待ちます | ノードはメッセージが受け付けられるとすぐに戻ります。ターンはバックグラウンドで完了します |

**Chat 履歴を保存しない** と **会話を続ける** は同時にオンにできません。続けられる会話は保存されるためです。

**会話を続ける** では、削除された、存在しない、または他の人に属する会話を指定すると、ノードは `Conversation not found or not accessible` で失敗します。ノードが代わりに新しい会話を開始することはありません。まだ実行中の会話もノードを失敗させます。**返信を待たない** の場合も、これらのチェックはノードが戻る前に行われます。

**出力。** ノードが返信を待ち、Chat 履歴を保存している間は、2 つの出力があります：

| ターンの終了方法 | 出力 | `status` |
|--------------------|--------|----------|
| 返信 | OUT | `completed` |
| ノードの待機中に Chat タブで停止 | OUT | `canceled` |
| 明確化のための質問 | QUESTION | `input_required` |
| 入力が必要な Credential フォーム | QUESTION | `auth_required` |

QUESTION 出力は実行を一時停止しません。これを Slack やメールなど人に尋ねるノードに接続し、後の実行で **会話を続ける** と同じ `conversation_id` を使って回答します。

**返信を待たない** の場合、返信はノードに届かず、**Chat 履歴を保存しない** の場合、会話は削除されるため、質問に後から回答することはできません。どちらの場合もノードの出力は OUT のみです。待たない場合は `status: "started"` で、履歴がない場合は `input_required` を含むすべての `status` で発火します。いずれかのスイッチをオンにすると、QUESTION から出ていたエッジが削除されます。

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.conversation_id` | メッセージの送信先の会話。履歴がない場合は `null` |
| `$nodeLabel.status` | `completed`、`canceled`、`input_required`、`auth_required`、または `started` |
| `$nodeLabel.reply` | アシスタントの返信 |
| `$nodeLabel.questions` | QUESTION の場合、アシスタントが行った明確化の質問。各項目には `id`、`text`（質問そのもの）、`type` があり、選択肢を提示する場合は `options` も含みます。それ以外は `[]` |
| `$nodeLabel.tool_names` | ターンで使用されたツール |
| `$nodeLabel.verified` | ターンが保存した Workflow の最新テスト実行が成功した場合は `true` |
| `$nodeLabel.workflow_links` | ターンが保存した各 Workflow の `{ name, url }` |
| `$nodeLabel.eval_suite_links` | ターンが保存した各 eval suite の `{ name, url }` |
| `$nodeLabel.credential_form_urls` | `auth_required` の場合に Heym で開く Credential フォーム |

待たない場合、出力は `conversation_id` と `status: "started"` のみです。

**停止とタイムアウト。** ノードの待機中に実行を停止するか、Workflow のタイムアウトに達すると、Chat ターンも停止します。**返信を待たない** で開始されたターンは、Workflow の終了後も実行を続けます。Chat 履歴が保存されている場合は、Chat タブで停止します。そこに会話が表示されます。**Chat 履歴を保存しない** もオンの場合、会話は一覧に表示されないため、ターンは最後まで実行されます。

**ループ。** Chat ターンは、再び Chat メッセージを送信する Workflow を実行できます。そのようなホップごと、およびサブ Workflow 呼び出しごとに上限 5 としてカウントされ、次のメッセージは `Max Heym Chat call depth exceeded` で失敗します。

**クラスター。** この操作を含む Workflow はメインインスタンスで実行されます。

## Workflow の例

**日次インスタンスダイジェスト**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** の `listWorkflows` に `inventory` というラベルを付与
- `$inventory.workflows` に対する **Loop**
- **Heym** の `getExecutionHistory` で、`heymWorkflowId` にループ項目の `id`、`heymSinceDays` に `1`、`heymLimit` に `5` を設定
- **LLM** が収集した実行とステータス件数を読みやすいサマリーに変換

## 注意事項

- Credential は不要です。このノードは Heym が動作しているのと同じデータベースを読み取ります。Send Chat Message は実行ユーザーの Chat デフォルトモデルを使用します。
- **Limit** は両方のリスト操作で同じフィールドであり、意味も同じです。空または `0` を指定するとすべてが返されます。
- このノードは通常の入力を受け取り、Agent ノードにツールとして接続できます。これにより、Agent が Heym インスタンスに関する質問に回答したり、監査したりできます。
- `getWorkflow` の Payload は Workflow とともに大きくなります。長い Prompt や Python ツールの本体はすべて `data` 内を移動します。
- [Heym Trigger](./heym-trigger-node.md) と組み合わせることで、スケジュールでポーリングする代わりに、Workflow の変更が発生した際にリアクションできます。

## 関連項目

- [Heym Trigger](./heym-trigger-node.md) – プラットフォームのイベントから Workflow を開始する
- [Execute](./execute-node.md) – Workflow を説明するのではなく、別の Workflow を実行する
- [Loop](./loop-node.md) – 返された Workflow リストを反復処理する
