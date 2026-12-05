# Gmail Trigger

**Gmail Trigger** ノードは、Gmail API を通じて Gmail または Google Workspace のメールボックスを監視し、新着メールごとに 1 回 Workflow を開始します。[IMAP Trigger](./imap-trigger-node.md) のすべての機能を同じ `email` 出力で提供し、さらに Gmail だけが持つ機能を追加します。受信トレイのタブ（Primary、Promotions など）、ラベル、エイリアス、および実行開始後に Heym がメールに対して行うアクション（既読にするなど）です。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 0 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 認証情報（Google OAuth） |
| `pollIntervalMinutes` | Integer | Heym がメールボックスを確認する頻度。最小値とデフォルトは `1` |
| `gmailMailbox` | String | どのメールで実行を開始するか。[メールボックス](#mailboxes)を参照してください。デフォルトは `inbox` |
| `gmailLabelId` | String | `gmailMailbox` が `label` の場合の Gmail ラベル ID。`gmailLabelName` は表示名を保持します |
| `gmailAliases` | String[] | これらのアドレスのいずれかに送信または配信されたメールのみが実行を開始します。空の場合は任意のアドレス |
| `gmailAfterAction` | String | 実行が開始された後に Heym がメールに対して行う操作。[実行開始後](#after-the-run-starts)を参照してください。デフォルトは `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**。実行中に各添付ファイルを Workflow 所有者の Heym Drive に保存します。デフォルトはオフ |

これらのフィールドは式ではなくプレーンな値を保持します。ポーラーは実行が存在する前にそれらを読み取ります。

## セットアップガイド

### 1. `gmail` 認証情報を作成する

1. [Google Cloud Console](https://console.cloud.google.com) で **Gmail API** を有効にします。
2. OAuth 同意画面を構成し、**Web アプリケーション** タイプの OAuth クライアントを作成します。アプリがテストモードの場合は、Google アカウントをテストユーザーとして追加します。
3. `https://your-heym-domain/api/credentials/gmail/oauth/callback` を承認済みのリダイレクト URI として登録します。ローカル開発では、同じパスを持つブラウザの Heym オリジンを使用します。
4. **Dashboard → Credentials → New → Gmail (OAuth2)** を開き、名前、クライアント ID、クライアントシークレットを入力してから **接続** をクリックし、監視する Gmail アカウントでサインインします。
5. Heym にメールの読み取り、送信、整理（`gmail.modify`）を許可します。認証情報には、接続後に接続済みのアドレスが表示されます。

Token はストレージ内で暗号化され、自動的に更新されます。`gmail.modify` により Heym はメールを読み取り、ラベルを変更し、メールを Trash に移動でき、[Gmail Send](./gmail-send-node.md) はアカウントから送信できます。メールを完全に削除することはできません。

### 2. ノードをワークフローに追加する

1. **Gmail Trigger** をキャンバスにドラッグし、`gmail` 認証情報を選択します。
2. **Mailbox** を選択します。**A label…** の場合は、アカウントのラベルをリストから選択します。
3. 必要に応じて **Only email sent to** にアドレスを列挙します。アカウント自身のアドレス（プライマリアドレスとその **Send mail as** 別名）は、クリックできるチップとして表示されます。
4. **After the run starts** の動作を選択し、後続のノードがファイルを必要とする場合は **Download attachments to Drive** をオンにします。

## メールボックス

| `gmailMailbox` | 実行を開始するメール |
|----------------|------------------|
| `inbox` | 受信トレイのすべてのメール（タブに関係なく） |
| `primary` | **Primary** タブの受信トレイメール。つまり、Social、Promotions、Updates、Forums にないもの |
| `social`、`promotions`、`updates`、`forums` | そのタブの受信トレイメール |
| `important` | Gmail が重要とマークしたメール |
| `starred` | スターを付けたメール |
| `sent` | アカウントが送信したメール |
| `all` | アーカイブを含む、受信したすべてのメール（たとえば、Gmail フィルターが受信トレイをスキップしたメール）。アカウント自身が送信したメールは除外されます |
| `label` | 選択したラベルが付いたメール |

メールがメールボックスに届いたときに実行が開始され、後からメールボックスに移動またはラベル付けされたときにも開始されます。メールにスターを付けると `starred` の実行が開始され、ラベルを適用する Gmail フィルターは `label` の実行を開始します。メールボックスから離れて戻ってきたメールは、IMAP フォルダに戻されたメッセージと同様に、新しい実行を開始します。下書き、Spam、Trash は実行を開始しません。

## エイリアス

**Only email sent to**（`gmailAliases`）にアドレスを設定すると、メールの `To`、`Cc`、`Delivered-To`、`X-Original-To`、`X-Forwarded-To` アドレスのいずれかにそれらが含まれる場合にのみ実行が開始されます。照合では大文字と小文字を区別せず、`gmail.com` のアドレスでは Gmail が無視するドットも無視されるため、`jane.doe@gmail.com` は `janedoe@gmail.com` に一致します。

用途:

- **Send mail as** 別名または Google Workspace の別名（例: `sales@example.com`）
- プラスアドレス（例: `me+invoices@gmail.com`）。プラスアドレスはそれ自体にのみ一致します。`me@gmail.com` は `me+invoices@gmail.com` に送信されたメールに一致せず、その逆も同様です。

## 実行開始後

| `gmailAfterAction` | Gmail での効果 |
|--------------------|-----------------|
| `none` | 何もしません。メールはそのまま残ります（デフォルト） |
| `markRead` | メールを既読にします |
| `archive` | 受信トレイから削除します |
| `markReadAndArchive` | 両方を行います |
| `trash` | Trash に移動し、Gmail は 30 日間保持します |

Heym は、実行の結果に関係なく、また実行が人のレビューを待っている場合や別の[インスタンス](../reference/cluster.md)で実行されている場合でも、メールの実行が開始されるとアクションを適用します。実行をまったく開始できなかった場合、メールはそのまま残されます。Gmail が拒否したアクションはログに記録され、次のメールは引き続き実行されます。Heym はメールを完全に削除することはありません。

アクションによってメールがメールボックスから移動される Trigger（archive、Trash）では、同じメールボックス上の別の Gmail Trigger が後でポーリングすると、そのメールを見逃す可能性があります。そのような Workflow には同じ Trigger を設定するか、代わりに `markRead` を使用してください。

## Trigger の動作仕様

- 最初のポーリングではメールボックスの現在位置を記録し、古いメールを**再生しません**。
- 各新着メールは、マルチワーカーおよびマルチインスタンスのインストールでも、`trigger_source = "gmail"` を持つ別々の実行を最大 1 回開始します。
- 1 回のポーリングで最大 50 件のメールを処理し、残りは次のポーリングで実行されます。
- 認証情報が別の Google アカウントに再接続された場合、または Gmail が最後のポーリングからのメールボックス履歴を保持しなくなった場合（約 1 週間オフにした後）、Trigger は実行を開始せずにメールボックスの現在位置を再度記録します。
- Trigger をオフにして再度オンにすると、その時点のメールボックスから開始します。

## 出力フィールド

`email` Payload は [IMAP Trigger](./imap-trigger-node.md#output-fields) と同じフィールド（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`）を持ち、IMAP の `uid` は含まず、さらに次を持ちます:

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail メッセージ ID |
| `$nodeLabel.email.threadId` | Gmail スレッド ID |
| `$nodeLabel.email.labelIds` | メッセージの Gmail ラベル（例: `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]`） |
| `$nodeLabel.email.snippet` | Gmail による本文の短いプレビュー |
| `$nodeLabel.attachments` | 添付ファイルごとに 1 項目（メールの順序） |
| `$nodeLabel.file_ids` | 保存された添付ファイルの Drive ファイル ID。トグルがオフの場合は `[]` |
| `$nodeLabel.triggered_at` | Workflow 実行の ISO タイムスタンプ |

## Heym Drive の添付ファイル

**Download attachments to Drive** は [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) と同じように動作します。同じ `attachments` 項目フィールドと `skipped_reason` 値を使用し、メールごとに最大 10 個の添付ファイルを、それぞれ Drive のファイルサイズ制限内で処理します。Heym は実行中に Gmail ID でメールを再取得するため、実行後のアクションで Trash に移動されたメールも引き続き読み取ることができます。これらの実行は、Drive ファイルが存在する [main インスタンス](../reference/cluster.md)に留まります。

## Workflow の例

**Primary 受信トレイ → 要約 → 既読にする**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** ラベル `supportGmail`、Mailbox **Primary tab**、実行開始後 **Mark as read**
- **LLM** ユーザーメッセージ: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**請求書ラベル → PDF を読み取る → アーカイブ**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** ラベル `invoiceGmail`、Mailbox **A label…** `Invoices`、**Mark as read and archive**
- **Agent** ユーザーメッセージ: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## 注意事項

- Gmail 以外のメールプロバイダーには [IMAP Trigger](./imap-trigger-node.md) を使用してください。
- 添付ファイルの内容は Workflow の入力や実行履歴に含まれることはなく、メタデータのみが含まれます。
- `sent` を監視し、同じアカウントでメールも送信する Workflow は、自身を再度開始します。先に受信者または件名でフィルターしてください。

## 関連項目

- [Triggers](../reference/triggers.md): すべての Workflow エントリーポイント
- [サードパーティ連携](../reference/integrations.md#gmail-oauth2): Gmail 認証情報のセットアップ
- [認証情報の共有](../reference/credentials-sharing.md#gmail-mailbox-access): Gmail 認証情報の共有で許可される内容
- [Gmail Send](./gmail-send-node.md): 同じ Gmail アカウントから返信する
- [Send Email](./send-email-node.md): SMTP 経由で受信メールに返信または転送する
