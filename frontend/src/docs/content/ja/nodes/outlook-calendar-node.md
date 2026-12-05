# Outlook Calendar

Outlook.com または Microsoft 365 のカレンダーで利用可能な時間を見つけ、Microsoft Teams のリンク、参加者のメールアドレス、選択した時間を含む会議の招待を作成、更新、削除します。接続された Microsoft アカウントがイベントを所有し、参加者は Outlook の招待をメールで受け取ります。個人の Outlook.com、Hotmail、Live アカウント、および Microsoft 365（Exchange Online）の仕事用または学校用カレンダーで機能します。

## アカウントを接続する

1. [Microsoft Entra admin center](https://entra.microsoft.com) で **App registrations** を開き、[Outlook Mail](outlook-trigger-node.md) に使用しているアプリを選択するか、新しい登録を作成します。接続するユーザーに合ったサポート対象のアカウントの種類を選択します。
2. **Web** リダイレクト URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback` を追加します。ローカル開発では、同じパスを持つブラウザの Heym オリジンを使用します。
3. **API permissions** で、Microsoft Graph の委任されたアクセス許可 `Calendars.ReadWrite`、`User.Read`、`offline_access` を追加します。組織が要求する場合は管理者の同意を付与します。
4. **Certificates & secrets** でクライアントシークレットを作成し、その **Value** をコピーします。
5. **Dashboard → Credentials → New → Outlook Calendar (OAuth2)** を開き、名前、Application (client) ID、クライアントシークレット、テナントを入力してから **接続** をクリックし、カレンダーのアカウントでサインインします。ノードでこの認証情報を選択します。

**Tenant** はデフォルトで `common` で、仕事用、学校用、個人のアカウントを受け入れます。接続できるユーザーを絞り込むには、`organizations`、`consumers`、または組織のテナント ID かドメイン（例: `contoso.com`）を入力します。Token はストレージ内で暗号化され、自動的に更新されます。これは Outlook Mail とは別の認証情報であるため、カレンダーの Workflow がメールボックスにアクセスすることはありません。

## 操作

| 操作 | 動作 | 必須フィールド |
| --- | --- | --- |
| `read` | カレンダーの利用可能な時間と予定ありの間隔を返します | 認証情報 |
| `create` | 時間指定イベントを作成し、Teams 会議を追加して招待をメールで送信します | タイトル、開始時刻、終了時刻 |
| `update` | 指定されたイベントフィールドを更新し、ゲストに通知します | イベント ID と少なくとも 1 つの変更されたフィールド |
| `delete` | イベントを削除し、ゲストにキャンセルを通知します | イベント ID |

## 設定

以下のテキストフィールドは式を受け入れます。2 つのチェックボックスを含むすべてのフィールドは、このノードがツールとして接続されている場合、Agent によって提供されることがあります。

| フィールド | デフォルト | 目的 |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`、接続されたアドレス、いずれかのカレンダー名（`Work` など）、またはカレンダー ID。`read` の場合は、他の人のメールアドレスも指定できます |
| `ocTimeZone` | `UTC` | `Europe/Berlin` のような IANA ゾーン。ローカルの日付と応答時間に使用されます |
| `ocStartDate` | 現在時刻 | 読み取り範囲の開始（ISO 日付または datetime） |
| `ocEndDate` | 翌月 1 日の深夜 0 時 | 読み取り範囲の排他的な終了。最大範囲は 60 カレンダー日です |
| `ocIncludeBusyDetails` | `false` | 読み取り専用: `busy_slots` にイベントのタイトルと参加者を含めることを選択します。boolean であり、式フィールドではありません |
| `ocEventId` | 空 | update/delete 用のイベント ID。Teams リンクではなく、返された `event_id` を使用してください |
| `ocTitle` | 空 | 招待のタイトル。create 時に必須 |
| `ocDescription` | 空 | 招待のテキスト |
| `ocStartTime` | 空 | 会議の開始時刻（例: `2026-11-10T14:00:00+01:00`） |
| `ocEndTime` | 空 | 会議の終了時刻。開始時刻より後である必要があります |
| `ocAttendees` | 空 | カンマ/セミコロン/改行で区切られたメールアドレス、または JSON メール文字列配列 |
| `ocLocation` | 空 | Teams 会議に付随する任意の会議室または住所 |
| `ocTeamsMeeting` | `true` | 作成のみ: カレンダーが許可する場合に Teams 会議を追加します。boolean であり、式フィールドではありません |

### どのカレンダーか

- `primary`（または自分のアドレス）はアカウントのデフォルトカレンダーです。
- `Work` や `Family` のようなカレンダー名は、他のカレンダーの 1 つを選択します。名前は大文字と小文字を区別せずに照合されます。2 つのカレンダーが同じ名前を共有する場合は、代わりにカレンダー ID を使用してください。
- 他の人のメールアドレスは `read` でのみ機能します。Heym は Microsoft の schedule API を通じてその人の空き時間を読み取ります。これは Outlook の Scheduling Assistant と同じビューです。Microsoft 365 では組織内の同僚が対象となり、組織外の場合はその人がカレンダーをあなたと共有している必要があります。イベントは接続されたアカウント自身のカレンダーにのみ作成されます。
- `update` と `delete` は、あなたのいずれかのカレンダー内で ID によってイベントを検索するため、このフィールドは使用しません。

### 利用可能な時間枠

11 月 6 日の場合、デフォルトの読み取りは選択したタイムゾーンで 11 月 6 日の現在時刻から **12 月 1 日 00:00** までを対象とします。7 日間を要求したり、翌月に延長したり、ウィンドウを短縮したりするには `ocEndDate` を渡します。60 日を超える範囲、逆転した範囲、無効な日付は、Microsoft を呼び出す前に拒否されます。

**Busy**、**Tentative**、**Away**（外出中）、または不明なステータスのイベントは時間をブロックします。**Free** と **Working elsewhere** のイベントはブロックせず、キャンセルされた会議も決してブロックしません。定期的な会議は各発生回に展開され、終日イベントは選択したタイムゾーンでその日全体をブロックします。予定ありの間隔はマージされ、要求されたウィンドウから差し引かれます。`available_slots` には、`start` と `end` のタイムスタンプを持つ連続した空き時間が含まれます。会議サイズのスロットに分割したり、就業時間を適用したりはしません。

可用性を読み取れないカレンダーや同僚は、空の予定ありリストではなく、エラーを返します。可用性の読み取りはスロットを予約しません。

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### 予定の詳細情報を含める

**Read Available Time Slots** で **Include Busy Event Details**（`ocIncludeBusyDetails: true`）を有効にすると、各イベントの `title` と `attendees` が予定ありスロットに追加されます。**デフォルトではオフ**です。その場合、イベントのタイトルはまったく要求されず、予定ありスロットは `{start, end}` の形を保ちます。

有効にすると、ブロックする各イベントが `{start, end, title, attendees}` を持つ独自の予定ありスロットになります。重複するイベントは個別のまま保持されるため、それぞれの詳細が保たれます。`attendees` には会議室やその他のリソースを除いたゲストのメールアドレスが一覧表示され、ゲストのいないイベントでは空のリストになります。他の人のカレンダーの場合、`title` はその組織がイベントの件名を共有している場合にのみ表示され、プライベートイベントでは `null` になり、`attendees` は常に `null` です。`available_slots` と `count` はどちらの場合も同じです。

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

公開予約の Workflow では、Workflow の出力と履歴にイベントの詳細を含める意図がない限り、このオプションをオフのままにしてください。

### 会議を予約する

1. Workflow 所有者の認証情報と `ocCalendarId: "primary"` を使用して `read` ノードを実行します。
2. 予約インターフェースに `available_slots` を表示します。訪問者は開始時刻と終了時刻を選択し、メールアドレスを入力します。
3. `email`、`startTime`、`endTime` を Workflow の入力として渡します。可用性が変わっている可能性があるため、イベントを作成する前に選択した範囲を再確認してください。
4. **同じ所有者の認証情報**で `create` を実行します。訪問者は Microsoft アカウントを必要としません。そのメールアドレスが参加者となり、Teams の招待を受け取ります。

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

Outlook は、接続されたアカウントが会議を主催している限り、イベントの作成時に招待を、更新時に変更を、削除時にキャンセルをメールで送信します。他の人が主催した会議を削除すると、このカレンダーから削除されるだけです。空き時間の確認とイベントの作成は別々のリクエストであるため、同時予約には予約アプリケーション側での調整が必要です。

### Teams 会議

**Add Teams meeting** はデフォルトでオンです。仕事用および学校用アカウントは、招待に参加リンクが含まれる Teams 会議を取得します。個人の Outlook.com アカウントは Microsoft Graph を通じて Teams 会議を作成できないため、イベントは Teams 会議なしで作成され、`teams_status` は `unavailable` になります。対面の会議ではこのオプションをオフにしてください。

### Exchange Server（オンプレミス）

`outlook_calendar` 認証情報は、Microsoft アカウントの代わりに組織の Exchange Server にサインインできます（**Sign in with → Exchange Server (on-premises)**: メールアドレスと Windows パスワード。ユーザー名とサーバーは任意）。すべての操作は同じように機能します。同僚の空き時間は Exchange の可用性から取得されます。Exchange Server には Teams がないため、イベントはリンクなしで作成され、`teams_status` は `unavailable` になります。

### 更新

空のフィールドは既存の値を保持します。予定を変更するには、開始時刻と終了時刻の両方を指定します。参加者リストを指定すると現在のゲストが置き換えられます。全員を削除するには、JSON 文字列 `[]` を使用します。Teams 会議は保持されます。Teams 会議の説明を置き換えると、Teams が追加した参加の詳細を含む招待テキストが置き換えられます。`teams_url` は引き続き機能します。

## 出力

| 操作 | 出力フィールド |
| --- | --- |
| `read` | `available_slots`、`busy_slots`、`count`、`calendar_id`、`time_zone`、`start`、`end` |
| `create` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event`、`calendar_id` |
| `update` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event` |
| `delete` | `event_id`、`deleted: true` |

`teams_status` は、参加リンクが利用可能な場合は `ready`、Teams がまだ返していない場合は `pending`、アカウントが Teams 会議を作成できない場合は `unavailable`、イベントに Teams 会議がない場合は `off` です。`web_link` は Outlook on the web でイベントを開きます。イベント ID は、イベントが別のカレンダーに移動しても変わりません。

ダウンストリームのノードでは `$Availability.available_slots` または `$Booking.teams_url` を使用します。各操作は `status: "success"` とその `operation` も返します。

## 関連項目

- [Google Meet](google-meet-node.md)（Google Calendar 用）
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [サードパーティ連携](../reference/integrations.md)
- [認証情報の共有](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
