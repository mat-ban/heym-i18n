# Gmail Send

**Gmail Send** ノードは、[Gmail Trigger](./gmail-trigger-node.md) と同じ `gmail` 認証情報を使用して、Gmail または Google Workspace アカウントから Gmail API 経由でメールを送信します。[Send Email](./send-email-node.md) ノードのすべてのフィールド（To、Cc、Bcc、Subject、Body、Drive の添付ファイル）を備え、App Password や SMTP サーバーを設定する必要はありません。送信したメールはアカウントの **Sent** に表示されます。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 1 |
| 出力 | 1 |
| 出力内容 | `$nodeLabel.status`、`$nodeLabel.to`、`$nodeLabel.cc`、`$nodeLabel.bcc`、`$nodeLabel.subject`、`$nodeLabel.attachment_count`、`$nodeLabel.from`、`$nodeLabel.message_id`、`$nodeLabel.thread_id` |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` 認証情報（Google OAuth） |
| `fromAddress` | expression | 任意。アカウントの **Send mail as** アドレスのいずれか。空欄の場合はアカウントとして送信され、Gmail がそのアカウントに表示する名前が使用されます |
| `to` | expression | 受信者。複数の場合はカンマ区切りで指定します。`"Doe, John" <john@example.com>` のように引用符で囲んだ名前は 1 件として扱われます |
| `cc` | expression | カーボンコピー（CC）の受信者 |
| `bcc` | expression | ブラインドカーボンコピー（BCC）の受信者。他の受信者には表示されません |
| `subject` | expression | メールの件名 |
| `emailBody` | expression | メール本文。`<p>`、`<div>`、`<table>`、`<br>` などの HTML タグを含む本文は、プレーンテキストの代替版を伴う HTML として送信されます |
| `attachments` | expression | 添付する [Drive](./drive-node.md) ファイル ID をカンマ区切りで指定します。添付できるのは、Workflow の所有者が所有するファイル、または所有者がいずれかのチームと共有しているファイルのみです |

Subject または Body が空欄の場合は、空欄のまま送信されます。すべてのテキストフィールドは `$` 式を受け入れ、ノードがツールとして接続されている場合は各フィールドを [Agent](./agent-node.md) に任せることもできます。

## セットアップガイド

1. [Gmail Trigger のセットアップ](./gmail-trigger-node.md#setup-guide)の手順に従って `gmail` 認証情報を作成します。同じ認証情報でメールの読み取りと送信の両方を行えます。`gmail.modify` が両方をカバーするため、すでに Gmail Trigger を実行している認証情報は再接続なしで送信できます。
2. **Gmail Send** をキャンバスにドラッグし、認証情報を選択します。
3. **From** を空欄にするとアカウントとして送信されます。または、その下に表示されるアカウントのアドレスをクリックします。リストにはプライマリアドレスと、Gmail の設定で構成した **Send mail as** 別名が表示されます。
4. **To**、**Subject**、**Body** を入力し、必要に応じて **Cc**、**Bcc**、**Attachments** も入力します。

## 送信元アドレス

Gmail は、アカウントが所有するアドレス（プライマリアドレス、または確認済みの **Send mail as** 別名）からのみ送信できます。**From** にそれ以外のアドレスを指定すると、Gmail が黙ってプライマリアドレスから送信するのではなく、何も送信される前にノードが明確なエラーで失敗します。

## 例

Gmail Trigger（ラベル `supportGmail`）が実行を開始したメールに返信します:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## 注意事項

- Gmail は添付ファイルを含めて最大 35 MB のメッセージを受け付けます。
- `message_id` と `thread_id` は送信したメールに対する Gmail の ID で、後続のノードでラベル付けや検索に使用できます。
- 添付ファイルを含む実行は、Drive ファイルが保存されている Cluster の main インスタンスで実行されます。添付ファイルがなければ、どのインスタンスでも実行できます。
- 他のメールプロバイダーには [Send Email](./send-email-node.md) を使用してください。

## 関連項目

- [Gmail Trigger](./gmail-trigger-node.md): 新しい Gmail メールで Workflow を開始する
- [Outlook Send](./outlook-send-node.md): Outlook と Microsoft 365 向けの同じノード
- [Send Email](./send-email-node.md): 任意の SMTP サーバー経由で送信する
- [サードパーティ連携](../reference/integrations.md#gmail-oauth2): Gmail 認証情報のセットアップ
- [認証情報の共有](../reference/credentials-sharing.md#gmail-mailbox-access): Gmail 認証情報の共有で許可される内容
