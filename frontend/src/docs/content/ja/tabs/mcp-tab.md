# MCP / A2Aタブ

**MCP**タブでは、Model Context Protocol（MCP）連携を設定します。MCPを利用すると、AIクライアント（Claude、ChatGPT、Gemini、Cursor、その他MCP互換ツール）からHeymのWorkflowをツールとして呼び出せるようになります。、および他のエージェントがタスクを委任できる [Agent2Agent](https://github.com/google/A2A) (A2A 1.0) サーバーとして公開できます。

Heymは2つのモードをサポートしています。すべてのMCP対応Workflowを単一のEndpointで公開する**デフォルトサーバー**と、Workflowの論理的なグループごとに専用のURLとAPIキーを割り当てる**名前付きサーバー**です。

どちらのモードでも、2種類のツールを公開できます。個別の**Workflow**と、**Heymチャットツール**（[Chatタブ](./chat-tab.md)のエンジン全体を単一の`heym_chat`ツールとして提供するもの）です。

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ MCPデモを見る</a></p>

## デフォルトMCPサーバー

デフォルトサーバーは常に`{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`で利用できます。MCPを有効にしたすべてのWorkflowが、ここにツールとして表示されます。

### MCP APIキー

- キーはSHA-256ダイジェストとして保存されるため、Heymから既存のキーを表示することはできません。タブにはキーが設定済みかどうかのみが表示され、内容は表示されません。
- **Generate** / **Regenerate** – 新しいキーは作成直後に一度だけ表示されます。そのときにコピーしてください。タブを再読み込みすると完全に非表示になります。
- Claude Desktop、Cursor、その他のMCPクライアントをHeymに接続する際にこのキーを使用します
- キーを紛失した場合は再生成してください。以前のキーは即座に無効になります。

### 接続方法

- **API Key** – プログラムによる接続にはMCP APIキーを使用します。タブではすぐに使えるJSON設定をコピーでき、Cursorをワンクリックでセットアップする**Add to Cursor**ボタンも用意されています。
- **Claude** – タブにはMCPサーバーのURLとClaude向けのセットアップ手順が表示されます。OAuth Client IDとSecretは空欄のままにしてください。Claudeは自動的に登録され、Heym OAuth経由で認証されます。
- **ChatGPT** – タブには ChatGPT アプリ用の MCP サーバー URL とセットアップ手順が表示されます。開発者モード（Developer mode）をオンにし、URL を指定してアプリを作成し、OAuth を選択すると、ChatGPT が自動的に登録されます。
- **Gemini** – タブには Gemini カスタムアプリ用の MCP サーバー URL とセットアップ手順が表示されます。gemini.google.com で **Settings → Connected Apps → Add a custom app** を開き、URL を貼り付けて **Advanced features** は閉じたままにします。Gemini が自動的に登録され、Heym OAuth 経由で認証されます。一度接続すると、Gemini モバイルアプリでも Heym が機能します。

### WorkflowのMCPトグル

各WorkflowはMCPツールとして公開できます。

- **Enable** – そのWorkflowのツールが、デフォルトサーバーに接続しているすべてのクライアントから利用可能になります
- **Disable** – そのWorkflowは公開されません

Workflowカードには説明と入力フィールド名のプレビューが表示されるため、有効化する前に各ツールが何を期待するかを確認できます。

Workflow のツール名は、その名前を小文字にし、スペースとハイフンをアンダースコアに変え、その他の句読点を除去したものです。「Invoice sync」は `invoice_sync` になります。公開された 2 つの Workflow が同じ名前になった場合でも、それぞれに専用のツールが割り当てられます。1 つはそのままの名前を保ち、残りは `_2`、`_3` などの連番が付きます。自分の Workflow は自分と共有された Workflow より優先され（名前付きサーバーではサーバー所有者の Workflow）、各グループ内では最も古いものが先になります。上位の Workflow であっても、その名前を引き継ぐ場合があります。たとえば、自分が所有する古い Workflow がその名前に変更された場合や、その名前が別の共有 Workflow にあったときに、より古い共有 Workflow が優先される場合です。名前が Heym 独自のツールである `heym_chat` または `heym_execution_status` になる Workflow は、`_2` から始まります。クライアントが名前で呼び出す場合は、公開する Workflow に別々の名前を付けてください。

### キューイングされた実行と heym_execution_status

[同時実行制限](../reference/webhooks.md#concurrency-limit-and-queued-runs)が設定された Workflow は、クライアントが呼び出したときにビジー状態になる場合があります。その場合、呼び出しはエラーではない結果を直ちに返します：

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

クライアントはその `execution_id` を指定して `heym_execution_status` ツールをポーリングします。[ステータス URL](../reference/webhooks.md#status-url) と同じボディを返します：現在のキュー位置を示す `queued`、`running`、そして出力を含む `success` または `error` です。[暗号化された実行履歴](../reference/run-history-encryption.md)を持つ Workflow では、キューイング結果に `run_token` も含まれます。これを `run_token` として `heym_execution_status` に渡すと出力を取得できます。渡さない場合、出力は `encrypted: true` とともに `null` で返ります。同じサーバーが公開している Workflow の実行のみを検索します。このツールは、デフォルトサーバーおよび各名前付きサーバーにおいて、少なくとも1つの Workflow に同時実行制限が設定されている間のみ一覧に表示されます。キューがいっぱいの場合、呼び出しは "Concurrency queue is full" エラーを返します。
## Heym Agent

**Heym Capabilities**セクションでは、Chatタブのエンジンを`heym_chat`という単一のMCPツールに変換します。デフォルトサーバー、任意の名前付きサーバー、またはその両方で有効化できます。それぞれのサーフェスが独自のトグルとモデル選択を保持します。

有効にすると、`heym_chat`はWorkflowツールと並んで`tools/list`に表示されます。MCPクライアントが自然言語のメッセージを1つ送信すると、Heymエンジンが以降を処理します。Chatタブと同じ機能を備えています。

- Workflow を構築し、サンプル入力でテスト実行し、修正して、実行が成功したら完了する（[ビルドモード](#build-mode)を参照）
- 既存の Workflow を検査・実行する
- 分析情報、最近の実行、今後のCronスケジュールのレポート
- ワークフローがどこで失敗し、なぜ遅いのかを説明: 最も多く実行され、最も多く失敗し、最も遅いワークフロー、および過去1時間、3時間、6時間、24時間、7日間、30日間、または全期間において最も時間、エラー、呼び出しが多かったノードタイプ
- 1つのWorkflowの実行履歴のレポート：実行回数、ステータス別の件数、実行日時、およびリクエストに応じて単一実行の入力・出力・ノードごとのエラー
- 現在実行中の内容のレポート：アクティブな実行数、Workflow名、各実行の経過時間、現在処理中のノード、ライブ実行へのリンク
- board ツールで Board、列、カードの詳細を直接読み取り、要求に応じてカードを作成します。詳しくは [Board タブ](./board-tab.md) を参照してください。
- ダッシュボード（Heym Workのページ）とそのウィジェットの一覧表示、ワークフローがどのダッシュボードにあるかの確認、新しいウィジェットの追加とそのワークフローの構築、既存のワークフローのウィジェット配置、ウィジェットの名前変更や削除、レイアウトの整理（[Dashboard › ChatとMCPから](./dashboard-tab.md#from-chat-and-mcp) を参照）
- データテーブルと行の検査、テーブルの作成、列の追加や削除、行の挿入、更新、削除、およびテーブルのワークフローへの組み込み
- ナレッジベース（[vector stores](./vectorstores-tab.md)）と各ベース内のドキュメントを一覧表示し、その内容から出典ドキュメントを添えて質問に回答します。ナレッジベースの名前または説明が質問に合う場合、`heym_chat` は Workflow を実行する前にそこを検索します
- プロンプトおよびエージェントの評価スイート（[Eval suites](./evals-tab.md#from-chat-and-mcp)）の作成、編集、実行（エージェントのベースラインを含む: 報告された値、実行から構築された値、または数値で指定された値）。結果には、保存された各スイートのEvalsリンクが一覧表示されます。
- Heym 専用ページで Credential を作成または更新する（[Credentials](#credentials) を参照）
- チームとグローバル変数の読み取り、およびドキュメントの検索
- [Heym Work](../reference/heym-work.md) が接続されている場合、あなたとしてそこから回答します。世界のコーナーとそのデータテーブル、所有する flow の数と最後の実行状況、skill の数と詳細、Discover 検索とその結果、新しい Discover 検索の開始、Heym Work のドキュメント検索などです（[Chat › Heym Work について質問する](./chat-tab.md#heym-work-について質問する) を参照）
- 保留中のhuman-in-the-loopレビューの承認、編集、拒否

Chatタブに後から追加された機能は、自動的に`heym_chat`から利用可能になります。機能ごとに同期が必要なトグルはありません。

これらの機能は `heym_chat` の内部で実行されます: `tools/list` は `heym_chat` とワークフローツールを表示しますが、評価スイート用などのチャット内部ツールは一切表示しません。

### ビルドモード

`heym_chat` は常にビルドモード（build mode）で Chat エンジンを実行します。1 回の呼び出しで、アシスタントは新しい Workflow を保存し、現実的なサンプル入力で実行し、実行レポートを読み取り、失敗した箇所を修正して再実行するプロセスを、1 回の呼び出しにつき最大 5 回のテスト実行まで行えます。最新の保存に対する最新の実行が成功すると、1 文の要約で締めくくり、返信の末尾は `Verified: the latest test run of the saved workflow passed.` となります。

呼び出しによって Workflow が作成または編集されると、返信には `https://heym.example.com/workflows/<id>` などの完全なエディタリンク付きで各 Workflow が一覧表示され、アシスタントの回答内のリンクも完全なリンクになります。これらは設定された Heym アドレス (`FRONTEND_URL`) を使用し、Heym にログインしていてその Workflow にアクセスできるユーザー向けに開きます。

- テスト実行は実際の実行です。副作用も実際に発生し、他の実行と同様に Workflow の実行履歴に表示されます。
- 保存はエディターの経路を通ります。グラフを変更すると、以前のグラフは Workflow の **Edit History** に保持されます。
- 以前に構築した Workflow を変更するには、同じ `conversation_id` でスレッドを続行してください。アシスタントは新しい Workflow を作成する代わりにその Workflow を更新し、あなたが編集可能な Workflow のみを変更します。
- 5 回のテスト実行を使い切ると、アシスタントは停止し、何がまだ失敗しているかを説明します。

`heym_chat` はテーブルと行の検査、テーブルの作成、列の追加や削除、行の挿入、更新、削除を行うことができます。テーブル名、UUID、またはDataTableリンクを指定します（例: 「https://heym.example/?tab=datatable/<table-id> に氏名の2つの文字列列を追加して」）。テーブルを直接変更し、列を追加する際も既存の列と値を保持します。

`heym_chat` はテーブルと行の検査、テーブルの作成、列の追加や削除、行の挿入、更新、削除を行うことができます。テーブル名、UUID、またはDataTableリンクを指定します（例: 「https://heym.example/?tab=datatable/<table-id> に氏名の2つの文字列列を追加して」）。テーブルを直接変更し、列を追加する際も既存の列と値を保持します。

書き込みには、直接共有またはチーム共有による所有権または**書き込み**アクセス権が必要です。読み取り専用アクセスでは検査のみが許可されます。行の書き込みにはDataTableタブの型、デフォルト値、必須、および一意性のチェックが適用され、部分的なインポートでは拒否された行が報告されます。列を削除すると、すべての行からその値が消去されます。DataTableタブと同様に、列の削除やすべての行の消去には事前の確認が必要です。確認するには同じ `conversation_id` で返信してください。選択した行の削除には追加の確認は不要です。


### Credentials

`heym_chat` は、Chat タブと同様に、自身が所有する Credential および共有された Credential を名前とタイプで認識します。構築する Workflow が Credential を必要とする場合、結果内の質問としてどれを使用するかを尋ねます。同じ `conversation_id` で回答してください。

Credential を追加するか、所有しているものを更新する場合、アシスタントは Heym ページ `/credentials/setup/<id>` で Credential フォームを開きます。そこで Heym にサインインし、キーを入力するかアカウントを接続して保存をクリックします。値は Heym に直接送信されます。MCP クライアントとそのモデルは Credential の名前とタイプのみを認識します。MCP クライアントにキーを貼り付けないでください。代わりにフォームをリクエストしてください。

| クライアント | 動作 |
|------------|------|
| MCP URL エリシテーションに対応 | クライアントが Heym ページを開くよう促します。フォームを入力する間、最大10分間待機し、新しい Credential で処理を続行します。 |
| それ以外 | 結果にリンクが含まれ、`wait_for_credential_form` を指定して再度 `heym_chat` を呼び出すようクライアントに要求します。その呼び出しはフォーム入力中に最大5分間待機し、その後会話を再開します。クライアントが待機しない場合は、フォームを保存してから同じ `conversation_id` で返信してください。次の呼び出しでフォームが保存されたことと作成された Credential が認識されます。 |

ページはリクエストを開始した Heym アカウント専用に開くため、転送されたリンクは他の誰にも使用できません。フォームは24時間有効で、ページから辞退することもできます。保存または辞退すると、Chat タブの会話内のステップに結果が表示されます。


### Agent メモリ

`heym_chat` に Agent への知識追加を依頼します。例：「これらの製品情報をサポート Agent のメモリに追加して：…」。テキストは、グラフエディタの **AI insert** と同じ方法で、その Agent 自身の Credential とモデルを使って Agent の[永続メモリグラフ](../reference/agent-persistent-memory.md)に挿入されます。1 回の挿入は最大 24,000 文字です。Agent の永続メモリがオフの場合、同じ手順で通常の保存としてオンになり、Workflow の Edit History に保持されます。

メッセージにすでに知識が含まれている場合は、すぐに挿入されます。含まれていない場合、たとえば「サポート Agent のメモリをオンにして、いくつか情報を追加したい」と伝えると、Heym が何を挿入するか尋ねます：

| クライアント | 動作 |
|--------|--------------|
| MCP フォーム elicitation に対応 | クライアントは、Workflow、Agent、メモリをオンにするかどうかを示すフリーテキスト欄を表示します。呼び出しは最大 5 分間待機し、入力した内容が挿入されます。拒否または空欄のままにしても何も変わりません。 |
| それ以外 | 結果に質問が含まれます。テキストと同じ `conversation_id` で返信すると、アシスタントが挿入します。 |

挿入には Workflow への書き込みアクセスが必要で、Agent には Credential とモデルが必要です。

### Credentialとモデル

`heym_chat`はあなたのHeymアカウント上でエンジンを実行するため、専用のLLM Credentialが必要です。

| フィールド | 動作 |
|-------|----------|
| **Credential** | アクセス可能なOpenAI、Google、またはCustomのCredentialを選択します。未選択の場合、[Settings](../reference/user-settings.md)の優先Credentialから事前入力されます。 |
| **Model** | 選択したCredentialから読み込まれます。Credentialが一致する場合、優先モデルから事前入力されます。 |

いずれかが欠けている場合でも、ツールは`tools/list`に表示されますが、各呼び出しはこのタブでセットアップを完了するよう促すエラーを返します。


`heym_chat` が構築する Workflow 内の LLM ノードおよび Agent ノードは、共有 Credential を含め、この Credential とモデルで実行されるため、追加のセットアップ手順なしでテスト実行が機能します。`heym_chat` が Workflow を編集する場合、すでに Credential を持つ LLM ノードおよび Agent ノードは、モデルとともにそれを維持します。
### 引数と履歴

| 引数 | 必須 | 説明 |
|----------|----------|-------------|
| `message` | はい | 自然言語による指示または質問。 |
| `conversation_id` | いいえ | 以前の`heym_chat`の結果から得た`conversation_id`。そのスレッドを継続するために使用します。 |
| `wait_for_credential_form` | いいえ | `conversation_id` と共に指定：スレッドが開いた Credential フォームをユーザーが保存または辞退するまで待機してから `message` を送信します。 |

すべての呼び出しは、通常の会話として[Chatタブ](./chat-tab.md)の履歴に記録され、会話一覧ではプラグアイコンで示されます。メッセージ、ツールカード、確認のための一時停止は、自分で開始した会話とまったく同じように表示され、スレッドを開いてブラウザ上で会話を続けることもできます。各結果は`conversation_id`を返すため、MCPクライアントは呼び出しごとに新しいスレッドを開くのではなく、同じスレッドを継続できます。

アシスタントが確認を必要とする場合、一時停止してその旨を伝えます。同じ`conversation_id`を使用して回答を返信してください。

### A2Aを有効化

Heym Agentがオンの間、カードに **A2Aを有効化** チェックボックスが表示されます。チェックを入れると、他のエージェントがAgent2Agentプロトコル (A2A 1.0) 経由でHeym Agentにタスクを送信できるようになります。カードには **Agent Card** のURLと **JSON-RPC endpoint**（それぞれにコピーボタン付き）、およびカードを取得する `curl` コマンドが表示されます。A2AはMCPと同じキーとOAuthサインインを使用します。エージェントをオフにすると、A2Aもオフになります。メソッド、タスクの状態、および例については [A2A](../reference/a2a.md) を参照してください。

### 進行状況

長時間の `heym_chat` 呼び出しは、エージェントの処理内容をChatタブに表示される文言でMCP進行状況（`notifications/progress`）として報告します（例: `ワークフローをテスト中 · 試行 2/5`）。進行状況の受信時にタイムアウトをリセットするクライアントは、エージェントの作業中も待機を継続します。

## 名前付き MCP サーバー

名前付きサーバーを使用すると、Workflow を分離された MCP Endpoint にセグメント化できます。各サーバーは独自の URL と API Key を持つため、異なる AI クライアント、チーム、ユースケースが、必要な Workflow に正確に接続できます。

### 名前付きサーバーの作成

1. MCP タブの下部にある入力フィールドに名前を入力します（例: **CRM Tools**）
2. **Create** をクリックすると、新しいサーバーカードがすぐに表示されます
3. カードをクリックして展開します

### サーバーごとの設定

各サーバーカードには以下が表示されます：

| 設定 | 説明 |
|---------|-------------|
| **SSE Endpoint** | 一意の URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | 独立したキー。生成時または再生成時に一度だけ表示されます。すぐにコピーしてください。ハッシュ化して保存されるため、後から表示することはできません |
| **How to connect** | **Copy JSON** はすぐに貼り付けられる MCP 設定をコピーします。**Add to Cursor** はワンクリックでインストールします |
| **Heym Capabilities** | このサーバーのHeym Agent (`heym_chat`) を切り替え、そのcredentialとモデルを選択します |
| **A2Aを有効化** | `{origin}/api/a2a/servers/{uuid}/agent-card.json` に独自のAgent Cardを持つ、このサーバー専用のA2Aスイッチ |
| **A2Aを有効化** | `{origin}/api/a2a/servers/{uuid}/agent-card.json` に独自のAgent Cardを持つ、このサーバー専用のA2Aスイッチ |
| **Assigned Workflows** | このサーバーが公開する Workflow を切り替えます |

### Workflow の割り当て

Workflow の割り当てはサーバーごとに行われ、デフォルトサーバーの切り替えとは独立しています。1 つの Workflow をデフォルトサーバーと複数の名前付きサーバーで同時に有効にすることも、どのサーバーでも有効にしないこともできます。

Workflow を切り替えると、その Workflow は割り当てリストの先頭に移動するため、変更した行がスクロールして見えなくなることなく、表示されたままになります。

### 認証

名前付きサーバーは、デフォルトサーバーと同じ認証方式をサポートしています：

- **X-MCP-Key header** – サーバーの API Key を直接渡します（API クライアント、Cursor）。Header のみ：キーは `?key=` クエリパラメータとして受け付けられません。URL はアクセスログ、プロキシログ、ブラウザ履歴に残るためです。
- **Claude、ChatGPT、Gemini の OAuth** – クライアントのコネクタまたはカスタムアプリにサーバー URL を追加します。credential を空のままにすると、クライアントが OAuth 経由で自動的に登録します。bearer token は `?token=` ではなく、`Authorization` header で送信する必要があります。
- **Session token** – SSE ハンドシェイク中に発行されます。特定のサーバーにスコープされるため、ある名前付きサーバーの token が別のサーバーにアクセスすることはできません。この短命な `?session=` パラメータは影響を受けません。

### 名前付きサーバーの削除

サーバーカードのヘッダーにある **X** アイコンをクリックします。削除すると、サーバーとそのすべての Workflow 割り当てが削除されますが、Workflow 自体は影響を受けません。

## SSE Endpoint

| サーバー | Endpoint |
|--------|----------|
| デフォルト | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| 名前付き | `{origin}/api/mcp/servers/{server-uuid}/sse` |

どちらの Endpoint も SSE トランスポート（GET、MCP 仕様 2024-11-05）と Streamable HTTP トランスポート（POST、MCP 仕様 2025-03-26）をサポートしています。Claude、ChatGPT、Gemini はどちらでも安全なサインインのために OAuth 2.1 / PKCE を使用します。

## 関連項目

- [Why Heym](../getting-started/why-heym.md) – Heym における MCP の第一級プリミティブとしての位置づけ
- [Agent Node](../nodes/agent-node.md) – MCP ツールをサポートする Agent ノード
- [Agent Architecture](../reference/agent-architecture.md) – MCP クライアント、ツールディスパッチ、オーケストレーター
- [Triggers](../reference/triggers.md) – Workflow のエントリーポイントとしての MCP
- [Chat Tab](./chat-tab.md) – `heym_chat` ツールの背後にあるエンジン
- [Workflows Tab](./workflows-tab.md) – Workflow の作成と管理
- [Node Types](../reference/node-types.md) – AI ノードの概要
- [Contextual Showcase](../reference/contextual-showcase.md) – ダッシュボード画面のコンパクトなページガイド

### Memory tools: get_user_memory and set_user_memory

The default server always lists two more tools, with or without `heym_chat`, so any MCP client shares one memory with Heym's Chat and Heym Work. The memory is your [User Rules](../reference/user-settings.md#user-rules-as-memory).

| Tool | Arguments | Returns |
|------|-----------|---------|
| `get_user_memory` | none | `content` (your User Rules), `revision`, `length`, `max_length` |
| `set_user_memory` | `mode` (`append` or `replace`), `content`, `revision` (required for `replace`) | `status` (`added`, `replaced`, `unchanged`, `conflict`, `refused`) and the memory after the write |

- `append` adds one line.
- `replace` rewrites the whole text and only lands when `revision` matches the stored text. On `conflict`, the result carries the current text and revision to merge and retry.
- Text that looks like an API key, token, password or other credential is refused, and nothing is saved.
- Named servers do not list these tools. A workflow named `get_user_memory` or `set_user_memory` is not listed on the default server.
