# Outlook Send

**Outlook Send** ノードは、Outlook.com または Microsoft 365（仕事用または学校用）のメールボックスから Microsoft Graph 経由でメールを送信します。[Send Email](./send-email-node.md) ノードのすべてのフィールド（To、Cc、Bcc、Subject、Body、Drive の添付ファイル）を備え、[Outlook Trigger](./outlook-trigger-node.md) と同じ `outlook` 認証情報を使用します。Microsoft は SMTP のパスワードサインインを廃止予定であるため、Microsoft のメールボックスから送信するにはこの方法を使用します。送信したメールはメールボックスの **Sent Items** に表示されます。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 1 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` 認証情報（Microsoft OAuth） |
| `fromAddress` | expression | 任意。送信元として使用する別のアドレス: アカウントの別名、または送信者として使用できる共有メールボックス。空欄の場合はサインインしているアカウントとして送信されます |
| `to` | expression | 受信者。複数の場合はカンマ区切りで指定します。`"Doe, John" <john@example.com>` のように引用符で囲んだ名前は 1 件として扱われます |
| `cc` | expression | カーボンコピー（CC）の受信者 |
| `bcc` | expression | ブラインドカーボンコピー（BCC）の受信者。他の受信者には表示されません |
| `subject` | expression | メールの件名 |
| `emailBody` | expression | メール本文。`<p>`、`<div>`、`<table>`、`<br>` などの HTML タグを含む本文は HTML として送信され、それ以外はテキストとして送信されます |
| `attachments` | expression | 添付する [Drive](./drive-node.md) ファイル ID をカンマ区切りで指定します。添付できるのは、Workflow の所有者が所有するファイル、または所有者がいずれかのチームと共有しているファイルのみです |

Subject または Body が空欄の場合は、空欄のまま送信されます。すべてのテキストフィールドは `$` 式を受け入れ、ノードがツールとして接続されている場合は各フィールドを [Agent](./agent-node.md) に任せることもできます。

## セットアップガイド

1. [Outlook Trigger のセットアップ](./outlook-trigger-node.md#setup-guide)の説明に従って `outlook` 認証情報を作成します。送信には、Microsoft Graph の委任されたアクセス許可 `Mail.Send` が `Mail.ReadWrite`、`User.Read`、`offline_access` とともに必要です。
2. **Outlook Send** をキャンバスにドラッグし、認証情報を選択します。
3. **From** を空欄にするとアカウントとして送信されます。または別のアドレスを入力します。アカウント自身のアドレスはフィールドの下に表示されます。
4. **To**、**Subject**、**Body** を入力し、必要に応じて **Cc**、**Bcc**、**Attachments** も入力します。

### Outlook Send より前に接続された認証情報

このノードが存在する前に接続された Outlook 認証情報には `Mail.ReadWrite` のみが付与されており、送信できません。その Trigger は引き続き動作します。送信に使用するには、アプリの API のアクセス許可に `Mail.Send` を追加し、**Credentials** で認証情報を開いて **接続** を再度クリックします。それまでは、ノードが認証情報の下にリマインダーを表示し、実行は送信前に失敗します。

### Exchange Server（オンプレミス）

組織の Exchange Server にサインインする `outlook` 認証情報は、Exchange Web Services 経由で送信し、Sent Items にコピーを保持します。`Mail.Send` のアクセス許可や再接続は必要ありません。[Exchange Server のサインイン](../reference/integrations.md#exchange-server-on-premises)を参照してください。

## 送信元アドレス

Exchange が誰がどのアドレスとして送信できるかを決定します。別名からの送信は組織が許可している場合に機能し、共有メールボックスからの送信にはそのメールボックスに対する **Send As** のアクセス許可が必要です。Microsoft が From アドレスを拒否した場合、ノードは Microsoft の理由を表示して失敗します。

## 例

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## 注意事項

- 大きな添付ファイル（3 MB 以上）は分割してアップロードされるため、メッセージはメールボックスが許可する最大サイズ（Microsoft 365 ではデフォルトで 35 MB）まで大きくできます。
- 添付ファイルを含む実行は、Drive ファイルが保存されている Cluster の main インスタンスで実行されます。添付ファイルがなければ、どのインスタンスでも実行できます。
- 他のメールプロバイダーには [Send Email](./send-email-node.md) を使用してください。

## 関連項目

- [Outlook Trigger](./outlook-trigger-node.md): 新しい Outlook メールで Workflow を開始する
- [Gmail Send](./gmail-send-node.md): Gmail 向けの同じノード
- [Send Email](./send-email-node.md): 任意の SMTP サーバー経由で送信する
- [サードパーティ連携](../reference/integrations.md#outlook-mail-oauth2): Outlook 認証情報のセットアップ
- [認証情報の共有](../reference/credentials-sharing.md#outlook-mailbox-access): Outlook 認証情報の共有で許可される内容
