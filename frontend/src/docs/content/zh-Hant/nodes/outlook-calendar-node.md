# Outlook Calendar

在 Outlook.com 或 Microsoft 365 行事曆中尋找可用時間，並建立、更新或刪除包含 Microsoft Teams 連結、參與者電子郵件和所選時間的會議邀請。已連線的 Microsoft 帳戶擁有事件；參與者會透過電子郵件收到 Outlook 邀請。它適用於個人 Outlook.com、Hotmail 和 Live 帳戶，以及 Microsoft 365（Exchange Online）中的公司或學校行事曆。

## 連線您的帳戶

1. 在 [Microsoft Entra admin center](https://entra.microsoft.com) 中開啟 **App registrations**，選取您用於 [Outlook Mail](outlook-trigger-node.md) 的應用程式，或建立新的註冊。選擇與將要連線的使用者相符的支援帳戶類型。
2. 新增 **Web** 重新導向 URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`。對於本機開發，請使用瀏覽器的 Heym 來源與相同路徑。
3. 在 **API permissions** 下，新增 Microsoft Graph 委派權限 `Calendars.ReadWrite`、`User.Read` 和 `offline_access`。如果組織要求，請授予管理員同意。
4. 在 **Certificates & secrets** 下建立用戶端密碼，並複製其 **Value**。
5. 開啟 **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**，輸入名稱、Application (client) ID、用戶端密碼和租用戶，然後按一下 **連線** 並使用行事曆的帳戶登入。在節點上選取此認證。

**Tenant** 預設為 `common`，接受公司、學校和個人的帳戶。輸入 `organizations`、`consumers` 或您組織的租用戶 ID 或網域（例如 `contoso.com`）以縮小可連線的使用者範圍。Token 在儲存時會加密並自動重新整理。這是獨立於 Outlook Mail 的認證，因此行事曆 Workflow 永遠不會存取信箱。

## 操作

| 操作 | 行為 | 必填欄位 |
| --- | --- | --- |
| `read` | 傳回行事曆的可用與忙碌時間間隔 | 認證 |
| `create` | 建立定時事件、新增 Teams 會議並傳送電子郵件邀請 | 標題、開始時間、結束時間 |
| `update` | 修補提供的事件欄位並通知受邀者 | 事件 ID 以及至少一個變更的欄位 |
| `delete` | 刪除事件並通知受邀者取消 | 事件 ID |

## 設定

下列文字欄位接受運算式。當此節點作為工具附加時，所有欄位（包括兩個核取方塊）都可以由 Agent 提供。

| 欄位 | 預設值 | 用途 |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`、已連線的位址、您的行事曆名稱之一（例如 `Work`）或行事曆 ID。對於 `read`，也可以使用其他人的電子郵件地址 |
| `ocTimeZone` | `UTC` | IANA 時區，例如 `Europe/Berlin`，用於本機日期和回應時間 |
| `ocStartDate` | 目前時間 | 讀取範圍開始，格式為 ISO 日期或日期時間 |
| `ocEndDate` | 下個月第一天的午夜 | 讀取範圍的排除結束時間；最大範圍為 60 個行事曆日 |
| `ocIncludeBusyDetails` | `false` | 僅供讀取：選擇在 `busy_slots` 中包含事件標題和參與者；布林值，不是運算式欄位 |
| `ocEventId` | 空 | 用於 update/delete 的事件 ID；使用傳回的 `event_id`，而非 Teams 連結 |
| `ocTitle` | 空 | 邀請標題；建立時必填 |
| `ocDescription` | 空 | 邀請文字 |
| `ocStartTime` | 空 | 會議開始時間，例如 `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | 空 | 會議結束時間；必須晚於開始時間 |
| `ocAttendees` | 空 | 以逗號/分號/換行分隔的電子郵件，或電子郵件字串的 JSON 陣列 |
| `ocLocation` | 空 | Teams 會議旁選填的會議室或地址 |
| `ocTeamsMeeting` | `true` | 僅供建立：在行事曆允許時新增 Teams 會議；布林值，不是運算式欄位 |

### 選擇哪個行事曆

- `primary`（或您自己的位址）是帳戶的預設行事曆。
- 行事曆名稱（例如 `Work` 或 `Family`）會選取您的其他行事曆之一；名稱比對不區分大小寫。當兩個行事曆同名時，請改用行事曆 ID。
- 其他人的電子郵件地址僅適用於 `read`。Heym 會透過 Microsoft 的 schedule API 讀取其空閒/忙碌資訊，這與 Outlook 的 Scheduling Assistant 檢視相同。在 Microsoft 365 中，這涵蓋您組織內的同事；在組織外，對方必須與您共用其行事曆。事件只會在已連線帳戶自己的行事曆中建立。
- `update` 和 `delete` 會依 ID 在您的任何行事曆中尋找事件，因此不使用此欄位。

### 可用時段

在 11 月 6 日，預設讀取範圍涵蓋所選時區中 11 月 6 日的目前時間至 **12 月 1 日 00:00**。傳入 `ocEndDate` 可要求七天、延長至下個月或縮短視窗。超過 60 天的範圍、反向範圍或無效日期會在呼叫 Microsoft 之前被拒絕。

顯示為 **Busy**、**Tentative**、**Away**（外出）或具有未知狀態的事件會佔用時間。**Free** 和 **Working elsewhere** 事件不會，已取消的會議也絕不會佔用時間。週期性會議會展開為其各次發生，全天事件會在所選時區中佔用其整天。忙碌時間間隔會合併並從要求的視窗中減去。`available_slots` 包含帶有 `start` 和 `end` 時間戳記的連續空檔；它不會將其分割為會議大小的時段，也不會套用工作時間。

無法讀取可用性的行事曆或同事會傳回錯誤，而不是空的忙碌清單。讀取可用性不會保留時段。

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

### 包含忙碌事件詳細資訊

在 **Read Available Time Slots** 下，啟用 **Include Busy Event Details**（`ocIncludeBusyDetails: true`），將每個事件的 `title` 和 `attendees` 新增至忙碌時段中。它**預設為關閉**：此時完全不會要求事件標題，忙碌時段會保持 `{start, end}` 結構。

啟用後，每個佔用時間的事件都會變成其自己的忙碌時段，結構為 `{start, end, title, attendees}`；重疊的事件會保持分開，以便各自保留詳細資訊。`attendees` 會列出受邀者的電子郵件地址，不包含會議室和其他資源；沒有受邀者的事件則為空清單。對於其他人的行事曆，只有在組織共用事件主旨時才會顯示 `title`，私人事件則為 `null`，且 `attendees` 一律為 `null`。無論是否啟用，`available_slots` 和 `count` 都相同。

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

對於公開預訂 Workflow，請保持此選項關閉，除非您打算在 Workflow 的輸出和歷史記錄中包含事件詳細資訊。

### 預訂會議

1. 使用 Workflow 所有者的認證和 `ocCalendarId: "primary"` 執行 `read` 節點。
2. 在預訂介面中顯示 `available_slots`。訪客會選擇開始/結束時間並輸入電子郵件地址。
3. 將 `email`、`startTime` 和 `endTime` 作為 Workflow 輸入傳入。在建立事件之前重新檢查所選範圍，因為可用性可能已變更。
4. 使用**同一所有者的認證**執行 `create`。訪客不需要 Microsoft 帳戶；其電子郵件會成為參與者，並收到 Teams 邀請。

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

只要會議是由已連線的帳戶主辦，Outlook 就會在建立事件時透過電子郵件傳送邀請，在更新時傳送變更，在刪除時傳送取消通知。刪除由他人主辦的會議只會將其從此行事曆中移除。空閒/忙碌檢查和事件建立是獨立的請求，因此同時預訂需要在預訂應用程式端進行協調。

### Teams 會議

**Add Teams meeting** 預設為開啟。公司或學校帳戶會取得包含加入連結的 Teams 會議，該連結位於邀請中。個人 Outlook.com 帳戶無法透過 Microsoft Graph 建立 Teams 會議，因此事件會在沒有 Teams 會議的情況下建立，且 `teams_status` 為 `unavailable`。對於面對面會議，請關閉此選項。

### Exchange Server（內部部署）

`outlook_calendar` 認證可以登入組織自己的 Exchange Server，而不是 Microsoft 帳戶（**Sign in with → Exchange Server (on-premises)**：電子郵件地址和 Windows 密碼；選填使用者名稱和伺服器）。每個操作的運作方式相同；同事的空閒/忙碌資訊來自 Exchange 可用性。Exchange Server 沒有 Teams，因此事件會在沒有連結的情況下建立，且 `teams_status` 為 `unavailable`。

### 更新

空欄位會保留其現有值。同時提供開始/結束時間以重新排程。提供參與者清單會取代目前的受邀者；使用 JSON 字串 `[]` 將其全部移除。Teams 會議會保留。取代 Teams 會議的描述會取代邀請文字，包括 Teams 新增至其中的加入詳細資訊；`teams_url` 仍可正常運作。

## 輸出

| 操作 | 輸出欄位 |
| --- | --- |
| `read` | `available_slots`、`busy_slots`、`count`、`calendar_id`、`time_zone`、`start`、`end` |
| `create` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event`、`calendar_id` |
| `update` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event` |
| `delete` | `event_id`、`deleted: true` |

當加入連結可用時，`teams_status` 為 `ready`；當 Teams 尚未傳回連結時，為 `pending`；當帳戶無法建立 Teams 會議時，為 `unavailable`；當事件沒有 Teams 會議時，為 `off`。`web_link` 會在 Outlook on the web 中開啟事件。事件移至另一個行事曆時，事件 ID 保持不變。

在下游節點中使用 `$Availability.available_slots` 或 `$Booking.teams_url`。每個操作也會傳回 `status: "success"` 及其 `operation`。

## 相關內容

- [Google Meet](google-meet-node.md)（適用於 Google Calendar）
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [第三方整合](../reference/integrations.md)
- [憑證共用](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
