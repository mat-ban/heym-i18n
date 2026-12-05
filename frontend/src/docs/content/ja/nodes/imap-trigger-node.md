# IMAP Trigger

**IMAP Trigger** ノードは、一定間隔でメールの受信トレイをポーリングし、新しく検出されたメッセージごとにワークフローを1回起動します。これはゼロ入力の Trigger ノードであり、サポートトリアージ、共有メールボックスの監視、承認用メールボックスなど、受信メールの自動化を目的として設計されています。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 0 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | サーバー、ログイン情報、メールボックス、SSL 設定を含む `imap` 認証情報 |
| `pollIntervalMinutes` | Integer | Heym が新着メールをチェックする間隔（分） |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**。実行中に各添付ファイルを workflow 所有者の Heym Drive に保存します。デフォルトはオフ |

## セットアップガイド

### 1. `imap` 認証情報を作成する

1. **Settings → Credentials → New Credential** に移動します
2. 種類として **IMAP Email Inbox** を選択します
3. 以下を入力します：
   - **IMAP Host**（例：`imap.gmail.com`）
   - **IMAP Port**（ほとんどのプロバイダーでは SSL/TLS 用に `993`）
   - **Username / Email**
   - **Password / App Password**
   - 任意で **Mailbox**（デフォルト：`INBOX`）
4. メールサーバーが明示的に非 SSL の IMAP を要求しない限り、**Use SSL / TLS** は有効のままにしてください
5. 認証情報を保存します

### 2. ノードをワークフローに追加する

1. **IMAP Trigger** をキャンバスにドラッグします
2. ノードを選択して Properties パネルを開きます
3. `imap` 認証情報を選択します
4. **Poll Interval (Minutes)** に `1`、`5`、`15` などの整数値を設定します
5. 後続のノードで添付ファイルそのものが必要な場合（ファイル名だけでなく）は **Download attachments to Drive** をオンにします

## Trigger の動作仕様

- 最初のポーリングでは、現在のメールボックスの内容を基準として確立し、過去のメールを**再処理しません**。
- 以降のポーリングでは、保存されたカーソルより新しい IMAP UID を持つメッセージごとに1回起動します。
- メールボックスの `UIDVALIDITY` が変更された場合、Heym は重複処理を避けるためにカーソルをリセットし、再度ベースラインを確立します。
- Trigger を別のメールボックス（認証情報、ホスト、ユーザー名、またはフォルダー）に向けると、新しいベースラインが確立され、そのメールボックス内の既存のメールは実行されません。
- 新着メールごとに、`trigger_source = "imap"` を持つ個別のワークフロー実行が開始されます。

## 出力フィールド

ノードが起動した後、下流のノードは以下にアクセスできます：

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.email` | パース済みの完全なメール Payload |
| `$nodeLabel.email.subject` | デコードされた件名 |
| `$nodeLabel.email.from` | 生の `From` ヘッダー |
| `$nodeLabel.email.fromAddresses` | パース済みの送信者リスト |
| `$nodeLabel.email.toAddresses` | パース済みの受信者リスト |
| `$nodeLabel.email.ccAddresses` | パース済みの CC リスト |
| `$nodeLabel.email.replyToAddresses` | パース済みの reply-to リスト |
| `$nodeLabel.email.text` | プレーンテキスト本文 |
| `$nodeLabel.email.html` | HTML 本文 |
| `$nodeLabel.email.attachments` | 添付ファイルメタデータの配列（`filename`、`content_type`、`size_bytes`） |
| `$nodeLabel.email.headers` | デコードされたヘッダーオブジェクト |
| `$nodeLabel.email.uid` | 重複排除やログ記録に使用する IMAP UID |
| `$nodeLabel.attachments` | 添付ファイルごとに 1 項目、メール内の順序（下記参照） |
| `$nodeLabel.file_ids` | 保存された添付ファイルの Drive ファイル ID。スイッチがオフの場合は `[]` |
| `$nodeLabel.triggered_at` | ワークフロー実行の ISO タイムスタンプ |

## Heym Drive の添付ファイル

**Download attachments to Drive** がオンの場合、各添付ファイルは IMAP Trigger をソースとして workflow 所有者の [Drive](../tabs/drive-tab.md) に保存されます。`$nodeLabel.attachments` の各項目には以下が含まれます：

| フィールド | 説明 |
|-------|-------------|
| `id` | Drive ファイル ID。ファイルが保存されなかった場合は `null` |
| `filename` | 添付ファイルのファイル名 |
| `content_type` | MIME タイプ（例：`application/pdf`） |
| `size_bytes` | サイズ（バイト） |
| `download_url` | Drive のダウンロードリンク。ファイルが保存されなかった場合は `null` |
| `skipped_reason` | 保存されたファイルは `null`、それ以外は `too_large`、`too_many`、`unavailable` のいずれか |

`$nodeLabel.file_ids` は Slack ノードの `file_ids` と同じ形式です。[Agent](./agent-node.md) ノードのユーザーメッセージに入れると、agent がファイル分析でファイルを開きます。または [Converter](./converter-node.md) ノードや [Drive](./drive-node.md) ノードに渡してください。

スイッチがオフの場合、`$nodeLabel.attachments` には `$nodeLabel.email.attachments` と同じメタデータ（`filename`、`content_type`、`size_bytes`）が含まれるため、`attachments` を読む式はどちらのモードでも動作します。`email.attachments` は決して変わりません。

**制限：**

- Drive のファイルサイズ上限を超える添付ファイルは `too_large` としてスキップされます。それ以外は保存されます。
- メールごとに最大 10 個の添付ファイルが保存されます。残りは `too_many` として一覧表示されます。
- 実行開始時に Heym はメールを再取得します。メールが削除または移動された場合、またはメールボックスが再構築された場合（`UIDVALIDITY` が変更）、何も保存されず、各項目は `unavailable` になります。実行はメール本文で続行されます。
- ディスク容量不足などのストレージエラーが発生すると、そのステップは失敗し、部分的なファイルは残りません。
- メールは未読のままです。Heym はメールボックスを読み取り専用で開きます。
- これらの実行は Drive ファイルがある[メインインスタンス](../reference/cluster.md)に留まります。

## ワークフロー例

**受信サポートメール → 要約 → ルーティング**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** のラベル：`supportInbox`
- **LLM** のユーザーメッセージ：`"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**：`$supportInbox.email.subject.lower().contains("urgent")`

**請求書の受信トレイ → PDF を読む → 記録する**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** ラベル：`invoiceInbox`、**Download attachments to Drive** オン
- **Agent** ユーザーメッセージ：`"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** は請求書ごとに 1 行を挿入します

## 注意事項

- 多くのプロバイダーは IMAP アクセスにメインアカウントのパスワードではなく**アプリパスワード**を要求します。
- 添付ファイルの内容が workflow の入力や実行履歴に入ることはありません。入るのはメタデータのみです。ファイル自体を扱うには **Download attachments to Drive** をオンにしてください。
- 署名のロゴなど、ファイル名を持つインライン画像も添付ファイルとしてカウントされます。
- 新しいメールをルーティングまたは記録するには、下流で [Send Email](./send-email-node.md)、[Telegram](./telegram-node.md)、[Slack](./slack-node.md)、[DataTable](./datatable-node.md) を使用してください。

## 関連項目

- [Triggers](../reference/triggers.md) – すべてのワークフローエントリーポイントの概要
- [Third-Party Integrations](../reference/integrations.md) – IMAP 認証情報のセットアップ
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` 認証情報の追加と管理
- [Send Email](./send-email-node.md) – 受信メッセージへの返信または転送
