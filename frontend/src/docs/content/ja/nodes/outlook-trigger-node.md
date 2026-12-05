# Outlook Trigger

**Outlook Trigger** ノードは、Microsoft Graph を通じて Outlook.com または Microsoft 365（仕事用または学校用）のメールボックスを監視し、新着メールごとに 1 回 Workflow を開始します。[IMAP Trigger](./imap-trigger-node.md) のすべての機能を同じ `email` 出力で提供し、さらに Outlook の機能を追加します。Focused と Other の受信トレイ、メールフォルダ、フラグ付きメール、別名、および実行開始後に Heym がメールに対して行うアクション（既読にするなど）です。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 0 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.email`、`$nodeLabel.attachments`、`$nodeLabel.file_ids`、`$nodeLabel.triggered_at` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 認証情報（Microsoft OAuth） |
| `pollIntervalMinutes` | Integer | Heym がメールボックスを確認する頻度。最小値とデフォルトは `1` |
| `outlookMailbox` | String | どのメールで実行を開始するか。[メールボックス](#mailboxes)を参照してください。デフォルトは `inbox` |
| `outlookFolderId` | String | `outlookMailbox` が `folder` の場合のメールフォルダ ID。`outlookFolderName` はパス（`Inbox / Invoices` など）を保持します |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**。メールボックス内のフラグ付きメールのみが実行を開始します。[フラグ付きメール](#flagged-email)を参照してください。デフォルトはオフ |
| `outlookAliases` | String[] | これらのアドレスのいずれかに送信または配信されたメールのみが実行を開始します。空の場合は任意のアドレス |
| `outlookAfterAction` | String | 実行が開始された後に Heym がメールに対して行う操作。[実行開始後](#after-the-run-starts)を参照してください。デフォルトは `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**。実行中に各添付ファイルを Workflow 所有者の Heym Drive に保存します。デフォルトはオフ |

これらのフィールドは式ではなくプレーンな値を保持します。ポーラーは実行が存在する前にそれらを読み取ります。

## セットアップガイド

### 1. `outlook` 認証情報を作成する

1. [Microsoft Entra admin center](https://entra.microsoft.com) で **App registrations → New registration** を開きます。**Supported account types** で、接続を許可するアカウントを選択します。任意の組織と個人の Microsoft アカウント、または自分の組織のみです。
2. **Web** リダイレクト URI `https://your-heym-domain/api/credentials/outlook/oauth/callback` を追加します。ローカル開発では、同じパスを持つブラウザの Heym オリジンを使用します。
3. **API permissions** で、Microsoft Graph の委任されたアクセス許可 `Mail.ReadWrite`、`Mail.Send`、`User.Read`、`offline_access` を追加します。組織がユーザーによるアプリへの同意を許可していない場合は、管理者が **Grant admin consent** をクリックします。
4. **Certificates & secrets** でクライアントシークレットを作成し、その **Value** をコピーします。
5. **Dashboard → Credentials → New → Outlook Mail (OAuth2)** を開き、名前、**Application (client) ID**、クライアントシークレット、**Tenant** を入力してから **接続** をクリックし、監視するメールボックスでサインインします。

| Tenant | 接続できるアカウント |
|--------|-----------------|
| `common`（デフォルト） | 仕事用、学校用、個人の Microsoft アカウント |
| `organizations` | 任意の仕事用または学校用アカウント |
| `consumers` | Outlook.com、Hotmail、Live アカウントのみ |
| テナント ID またはドメイン（例: `contoso.com`） | その 1 つの組織のアカウント |

Token はストレージ内で暗号化され、自動的に更新されます。`Mail.ReadWrite` により Heym はメールを読み取り、既読にし、フォルダ間で移動でき、`Mail.Send` により [Outlook Send](./outlook-send-node.md) はメールボックスから送信できます。Heym はメールを完全に削除することはありません。認証情報には、接続後に接続済みのアドレスが表示されます。

### 2. ノードをワークフローに追加する

1. **Outlook Trigger** をキャンバスにドラッグし、`outlook` 認証情報を選択します。
2. **Mailbox** を選択します。**A folder…** の場合は、アカウントのフォルダの 1 つをリストから選びます。ネストされたフォルダはパスを表示します。
3. **Flagged email only** をオンにすると、フラグを付けたメールのみで実行を開始します。
4. 必要に応じて **Only email sent to** にアドレスを列挙します。アカウント自身のアドレス（プライマリアドレスとその別名）は、クリックできるチップとして表示されます。
5. **After the run starts** の動作を選択し、後続のノードがファイルを必要とする場合は **Download attachments to Drive** をオンにします。

### Exchange Server（オンプレミス）

Microsoft 365 の代わりに独自の Exchange Server を実行する組織の場合は、`outlook` 認証情報で **Sign in with → Exchange Server (on-premises)** を選択し、メールアドレスと Windows パスワードを入力します。ユーザー名（空欄の場合はメールアドレスでサインイン）とサーバーは任意です。Heym は Exchange Web Services 経由でメールボックスを読み取ります。[Exchange Server のサインイン](../reference/integrations.md#exchange-server-on-premises)を参照してください。**Focused** と **Other** を除くすべてのメールボックスが機能します。これらは Exchange Server にはありません。Exchange がパスワードを拒否した場合、認証情報が更新されるまで Trigger はポーリングを停止します。

## メールボックス

| `outlookMailbox` | 実行を開始するメール |
|------------------|------------------|
| `inbox` | 受信トレイで受信したすべてのメール |
| `focused` | **Focused** の受信トレイメール |
| `other` | **Other** の受信トレイメール |
| `important` | 重要度が高いとマークされたメール（メールを受信する任意のフォルダ内） |
| `sent` | アカウントが送信したメール（Sent Items） |
| `all` | アーカイブおよび整理済みを含む、受信したすべてのメール。Sent Items、Drafts、Deleted Items、Junk Email、Outbox は除外されます |
| `folder` | 選択したフォルダ内のメール（たとえば、Outlook ルールがメールを振り分けるフォルダ） |

メールがメールボックスに受信されると実行が開始されます。Outlook ルールがフォルダに振り分けたメールは、そのフォルダに対してカウントされます。古いメールを手動でフォルダに移動しても実行は開始されません。古いメールを自分で選択したい場合は **Flagged email only** を使用してください。

## フラグ付きメール

**Flagged email only**（`outlookFlaggedOnly`）をオンにすると、選択したメールボックス内のフラグ付きメールのみが実行を開始します:

- メールにフラグを付けると、そのメールがどれほど古くても、次のポーリングで実行が開始されます。
- すでにフラグが付いた状態で到着したメール（たとえばルールによるもの）も実行を開始します。
- Trigger をオンにする前にフラグが付けられていたメールは、実行を開始しません。
- メールのフラグを解除して再度フラグを付けると、別の実行が開始されます。フラグを完了としてマークすることは、フラグの解除とみなされます。

これはすべてのメールボックスと組み合わせられます。**Inbox** と **Flagged email only** は受信トレイのフラグに反応し、**All mail** はどこかのフラグに反応します。Trigger はメールボックスごとに最大 1,000 件のフラグ付きメールを追跡します。

## エイリアス

**Only email sent to**（`outlookAliases`）にアドレスを設定すると、メールの `To`、`Cc`、`Delivered-To`、`X-Original-To`、`X-Forwarded-To` アドレスのいずれかにそれらが含まれる場合にのみ実行が開始されます。照合では大文字と小文字を区別しません。

用途:

- Microsoft 365 の別名（メールボックスの追加アドレス、例: `sales@contoso.com`）
- プラスアドレス（例: `me+invoices@contoso.com`）。プラスアドレスはそれ自体にのみ一致します。

## 実行開始後

| `outlookAfterAction` | Outlook での効果 |
|----------------------|-------------------|
| `none` | 何もしません。メールはそのまま残ります（デフォルト） |
| `markRead` | メールを既読にします |
| `archive` | Archive フォルダに移動します |
| `markReadAndArchive` | 両方を行います |
| `delete` | Deleted Items に移動し、回復可能なまま保持されます |

Heym は、実行の結果に関係なく、また実行が人のレビューを待っている場合や別の[インスタンス](../reference/cluster.md)で実行されている場合でも、メールの実行が開始されるとアクションを適用します。実行をまったく開始できなかった場合、メールはそのまま残されます。Outlook が拒否したアクション（たとえば、Archive フォルダのないメールボックスでの **Archive**）はログに記録され、次のメールは引き続き実行されます。Heym はメールを完全に削除することはありません。

## Trigger の動作仕様

- 最初のポーリングではメールボックスの現在位置を記録し、古いメールを**再生しません**。
- 各新着メールは、マルチワーカーおよびマルチインスタンスのインストールでも、`trigger_source = "outlook"` を持つ別々の実行を最大 1 回開始します。
- 受信後最大 10 分以内にメールボックスに現れたメールも、引き続き実行を開始します。
- 1 回のポーリングで最大 50 件のメールを処理し、残りは次のポーリングで実行されます。
- アカウント、メールボックス、フォルダ、または **Flagged email only** を変更すると、実行を開始せずにメールボックスの現在位置を再度記録します。
- Trigger をオフにして再度オンにすると、その時点のメールボックスから開始します。

## 出力フィールド

`email` Payload は [IMAP Trigger](./imap-trigger-node.md#output-fields) と同じフィールド（`subject`、`from`、`fromAddresses`、`toAddresses`、`ccAddresses`、`replyToAddresses`、`text`、`html`、`attachments`、`headers`、`messageId`、`date`）を持ち、IMAP の `uid` は含まず、さらに次を持ちます:

| 式 | 説明 |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook メッセージ ID（メールがフォルダ間を移動しても変わりません） |
| `$nodeLabel.email.conversationId` | Outlook 会話 ID |
| `$nodeLabel.email.folderId` | メールが存在するフォルダの ID |
| `$nodeLabel.email.categories` | メールの Outlook カテゴリ（例: `["Red category"]`） |
| `$nodeLabel.email.importance` | `low`、`normal`、`high` のいずれか |
| `$nodeLabel.email.inferenceClassification` | `focused` または `other` |
| `$nodeLabel.email.flagged` | メールにフラグが付いているかどうか |
| `$nodeLabel.email.isRead` | ポーリング時にメールが既読だったかどうか |
| `$nodeLabel.email.webLink` | Outlook on the web でメールを開くリンク |
| `$nodeLabel.email.snippet` | Outlook による本文の短いプレビュー |
| `$nodeLabel.attachments` | 添付ファイルごとに 1 項目（メールの順序） |
| `$nodeLabel.file_ids` | 保存された添付ファイルの Drive ファイル ID。トグルがオフの場合は `[]` |
| `$nodeLabel.triggered_at` | Workflow 実行の ISO タイムスタンプ |

## Heym Drive の添付ファイル

**Download attachments to Drive** は [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) と同じように動作します。同じ `attachments` 項目フィールドと `skipped_reason` 値を使用し、メールごとに最大 10 個の添付ファイルを、それぞれ Drive のファイルサイズ制限内で処理します。Heym は実行中に Outlook ID でメールを再取得するため、実行後のアクションで Archive または Deleted Items に移動されたメールも引き続き読み取ることができます。これらの実行は、Drive ファイルが存在する [main インスタンス](../reference/cluster.md)に留まります。

## Workflow の例

**Focused 受信トレイ → 要約 → 既読にする**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** ラベル `supportOutlook`、Mailbox **Focused Inbox**、実行開始後 **Mark as read**
- **LLM** ユーザーメッセージ: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**メールにフラグを付ける → フォローアップタスクを作成する**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** ラベル `flaggedOutlook`、Mailbox **Inbox**、**Flagged email only** オン
- **Agent** ユーザーメッセージ: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**請求書フォルダ → PDF を読み取る → アーカイブ**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** ラベル `invoiceOutlook`、Mailbox **A folder…** `Inbox / Invoices`、**Mark as read and move to Archive**
- **Agent** ユーザーメッセージ: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## 注意事項

- Gmail には [Gmail Trigger](./gmail-trigger-node.md)、その他のメールプロバイダーには [IMAP Trigger](./imap-trigger-node.md) を使用してください。Microsoft 365 は IMAP 経由のパスワードを受け入れなくなったため、Outlook メールボックスにはこのノードを推奨します。
- Trigger はサインインしているユーザー自身のメールボックスを読み取ります。
- 添付ファイルの内容は Workflow の入力や実行履歴に含まれることはなく、メタデータのみが含まれます。
- `sent` を監視し、同じアカウントでメールも送信する Workflow は、自身を再度開始します。先に受信者または件名でフィルターしてください。

## 関連項目

- [Triggers](../reference/triggers.md): すべての Workflow エントリーポイント
- [サードパーティ連携](../reference/integrations.md#outlook-mail-oauth2): Outlook 認証情報のセットアップ
- [認証情報の共有](../reference/credentials-sharing.md#outlook-mailbox-access): Outlook 認証情報の共有で許可される内容
- [Outlook Send](./outlook-send-node.md): 同じ Outlook メールボックスから返信する
- [Send Email](./send-email-node.md): SMTP 経由で受信メールに返信または転送する
