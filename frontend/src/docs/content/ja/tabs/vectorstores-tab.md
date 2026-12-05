# Vectorstoresタブ

**Vectorstores**タブでは、[RAG](../nodes/rag-node.md)ノードで使用するベクターストアを管理します。ストアの作成、ドキュメントのアップロード、チームメンバーとの共有が可能です。

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Vectorstoresのデモを見る</a></p>

## ベクターストアの作成

1. **New Vector Store** をクリックします
2. 名前と任意の説明を入力します
3. ベクターストアの **credential** を選択します – *RAG: Qdrant + OpenAI*（外部Qdrantサーバー）、*RAG: Psql + OpenAI*（pgvector経由のHeym独自のPostgresデータベース）、または *RAG: Custom Embeddings*（OpenAI互換のembedding Endpoint。いずれかのバックエンドを対象とします）。credentialによってストアのバックエンドが決まります。
4. 任意でカスタムコレクション名を設定します（デフォルトでは自動生成されます）
5. 保存します

> ストアのバックエンドは作成時にcredentialによって固定されます。RAGノードでは、**Database** ドロップダウンが一致するバックエンドのストアに絞り込みます。

## ドキュメントのアップロード

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word 文書** – 本文を順番に読み取ります：段落、表の行、コンテンツ コントロール、テキスト ボックス。変更履歴は承諾済みとして扱われます。ヘッダー、フッター、脚注、コメントは除外されます
- **Excel ブック** – すべてのワークシートを読み取ります。最初の空でない行が列名になり、それ以降の各行が CSV 行と同様に 1 つの chunk（`Column: value | Column: value`）になります。各 chunk は Excel に表示される `sheet` と `row` 番号を保持します。名前のない列はその列文字で呼ばれ、数式は Excel が最後に保存した値として読み取られます
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **重複の処理** – 重複するファイル名を上書きするかスキップするかを選択します
- **進捗** – 取り込み中はアップロードの進捗が表示されます

読み取り可能なテキストのない画像、テキストのない Word 文書または Excel ブック、音声のない音声ファイル、および別の種類のバイナリファイルは、メッセージとともに拒否されます。

## コンテンツの管理

- **アイテムの表示** – ストアごとのソースグループとドキュメント数を確認できます。アップロードされたファイルはそのファイル名の下にグループ化されます。`source` を自身で持たない状態で [RAGノード](../nodes/rag-node.md) が保存したドキュメントは、**Added workflow: _name_** の下にグループ化され、書き込んだWorkflowの名前が付けられます
- **ソースの削除** – 特定のファイルまたはソースグループをストアから削除します。1つのWorkflowが追加したすべての内容も含まれます
- **ストアの編集** – 名前、説明、credentialを変更します
- **検索** – `POST /api/vector-stores/{id}/search` に `query`（および 1〜20 の `limit`、デフォルトは 5）を指定すると、RAG ノードの検索が返すチャンクを一致度の高い順に、それぞれのスコアとソース付きで返します。Heym Work の RAG 画面ではこれを使用して検索（Retrieval）をテストします

## 共有

所有者は、ユーザーまたはチームとストアを共有し、共有ごとに権限を選択します：

| 権限 | ユーザーにできること |
|------------|----------------------|
| **Read** | ストアとそのドキュメントを表示し、検索し、RAG の `search` 操作で使用する |
| **Write** | Read で許可されるすべてに加え、ドキュメントのアップロード、ドキュメントと chunk の削除、失敗したバックグラウンド アップロードの無視、RAG の `insert`、`upsert`、`delete` 操作の実行 |

ダイアログのドロップダウンから共有の権限を変更するか、共有を削除します
ストアの名前変更、削除、共有は所有者のみが行えます
権限機能の導入前に作成された共有は **Read** です
複数の共有を通じてストアにアクセスするユーザーには、最も強い権限が適用されます
共有ストアはカードに権限を表示します（**Shared · Read** または **Shared · Write**）
`POST /api/vector-stores/{id}/shares` と `/team-shares` は `permission`（`read` または `write`、既定は `read`）を受け付けます。既存のユーザーまたはチームを再投稿すると、その権限が更新されます

## Chat と MCP から

[Chat](./chat-tab.md)、Heym Work の Chat、`heym_chat` [MCP ツール](./mcp-tab.md)、[A2A](../reference/a2a.md) は、vector store をナレッジベースとして扱います：

- **質問する** – store の名前または説明が質問に合う場合、たとえば「デジタル商品に関する返金ポリシーはどうなっていますか？」、Chat は Workflow を実行する前にその store を検索し、一致する chunk から回答して、使用したドキュメントを明示します。1 つのステップで最大 5 つの store を検索でき、どれも質問をカバーしない場合はその旨を伝えます
- **store とドキュメントの一覧表示** – どのナレッジベースがあるか、またはあるナレッジベースにどのドキュメントがあるかを尋ねてください。Chat は各ドキュメントを chunk 数とともに一覧表示します
- **アクセス** – Chat は所有している store と、直接またはチーム経由で共有されている store にアクセスし、Heym Work と同じ search endpoint で検索します
- **説明が重要** – 各ターンで Chat には最大 50 の store の名前と説明の最初の 200 文字が表示されます（残りは要求に応じて一覧表示されます）。そのため、store の内容を短く説明すると、正しいものを選びやすくなります

## Workflowでの使用

[RAGノード](../nodes/rag-node.md)で、名前を指定してベクターストアを選択します。ノードは関連するチャンクを取得し、それらでLLMコンテキストを拡張します。

## 関連項目

- [Credentialsタブ](./credentials-tab.md) – ベクターストアのcredential設定（Qdrant、Postgres、またはカスタムembedding）
- [RAGノード](../nodes/rag-node.md) – ノードリファレンス
- [Workflowsタブ](./workflows-tab.md) – RAGを使用するWorkflowの作成
- [Contextual Showcase](../reference/contextual-showcase.md) – ダッシュボード画面のコンパクトなページガイド
