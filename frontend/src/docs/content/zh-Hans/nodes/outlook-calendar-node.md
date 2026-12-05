# Outlook Calendar

在 Outlook.com 或 Microsoft 365 日历中查找可用时间，并创建、更新或删除包含 Microsoft Teams 链接、参与者电子邮件和选定时间的会议邀请。绑定的 Microsoft 账号是事件的所有者；参与者会通过电子邮件收到 Outlook 邀请。它适用于个人 Outlook.com、Hotmail 和 Live 账号，以及 Microsoft 365（Exchange Online）中的工作或学校日历。

## 连接您的账号

1. 在 [Microsoft Entra admin center](https://entra.microsoft.com) 中打开 **App registrations**，选择用于 [Outlook Mail](outlook-trigger-node.md) 的应用，或创建新的注册。选择与将要连接的用户匹配的受支持账号类型。
2. 添加 **Web** 重定向 URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`。对于本地开发，请使用浏览器的 Heym 域名和相同路径。
3. 在 **API permissions** 下，添加 Microsoft Graph 委派权限 `Calendars.ReadWrite`、`User.Read` 和 `offline_access`。如果组织要求，请授予管理员同意。
4. 在 **Certificates & secrets** 下创建客户端密钥，并复制其 **Value**。
5. 打开 **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**，输入名称、Application (client) ID、客户端密钥和租户，然后点击 **连接** 并使用日历账号登录。在节点上选择此凭据。

**Tenant** 默认为 `common`，接受工作、学校和个人的账号。输入 `organizations`、`consumers` 或您组织的租户 ID 或域名（例如 `contoso.com`）以缩小可连接的用户范围。Token 在存储中加密保存并自动刷新。这是独立于 Outlook Mail 的凭据，因此日历工作流永远不会访问邮箱。

## 操作

| 操作 | 行为 | 必需字段 |
| --- | --- | --- |
| `read` | 返回日历的可用和忙碌时间间隔 | 凭据 |
| `create` | 创建带时间的活动，添加 Teams 会议并发送电子邮件邀请 | 标题、开始时间、结束时间 |
| `update` | 修补提供的事件字段并通知受邀者 | 事件 ID 以及至少一个修改的字段 |
| `delete` | 删除事件并通知受邀者取消 | 事件 ID |

## 配置

以下文本字段接受表达式。当此节点作为工具附加时，所有字段（包括两个复选框）都可以由 Agent 提供。

| 字段 | 默认值 | 用途 |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`、绑定的地址、您的某个日历名称（例如 `Work`）或日历 ID。对于 `read`，也可以使用其他人的电子邮件地址 |
| `ocTimeZone` | `UTC` | IANA 时区，例如 `Europe/Berlin`，用于本地日期和响应时间 |
| `ocStartDate` | 当前时间 | 读取范围开始时间，格式为 ISO 日期或日期时间 |
| `ocEndDate` | 次月第一天午夜 | 读取范围的独占结束时间；最大范围为 60 个日历日 |
| `ocIncludeBusyDetails` | `false` | 仅用于读取：选择在 `busy_slots` 中包含事件标题和参与者；布尔值，不是表达式字段 |
| `ocEventId` | 空 | 用于 update/delete 的事件 ID；使用返回的 `event_id`，而不是 Teams 链接 |
| `ocTitle` | 空 | 邀请标题；创建时必需 |
| `ocDescription` | 空 | 邀请文本 |
| `ocStartTime` | 空 | 会议开始时间，例如 `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | 空 | 会议结束时间；必须晚于开始时间 |
| `ocAttendees` | 空 | 用逗号/分号/换行分隔的电子邮件，或电子邮件字符串的 JSON 数组 |
| `ocLocation` | 空 | Teams 会议旁可选的会议室或地址 |
| `ocTeamsMeeting` | `true` | 仅用于创建：在日历允许时添加 Teams 会议；布尔值，不是表达式字段 |

### 选择哪个日历

- `primary`（或您自己的地址）是账号的默认日历。
- 日历名称（例如 `Work` 或 `Family`）会选择您的其他日历之一；名称匹配不区分大小写。当两个日历同名时，请改用日历 ID。
- 其他人的电子邮件地址仅适用于 `read`。Heym 通过 Microsoft 的 schedule API 读取其空闲/忙碌信息，这与 Outlook 的 Scheduling Assistant 视图相同。在 Microsoft 365 中，这涵盖您组织内的同事；在组织外，对方必须与您共享其日历。事件只会在绑定账号自己的日历中创建。
- `update` 和 `delete` 会按 ID 在您的任意日历中查找事件，因此不使用此字段。

### 可用时间段

在 11 月 6 日，默认读取范围涵盖所选时区中 11 月 6 日的当前时间至 **12 月 1 日 00:00**。传入 `ocEndDate` 可请求七天、延长至下个月或缩短窗口。超过 60 天的范围、反向范围或无效日期会在调用 Microsoft 之前被拒绝。

显示为 **Busy**、**Tentative**、**Away**（外出）或具有未知状态的事件会占用时间。**Free** 和 **Working elsewhere** 事件不会，已取消的会议也绝不会占用时间。定期会议会展开为其各次发生，全天事件会在所选时区中占用其整天。忙碌时间间隔会被合并并从请求的窗口中减去。`available_slots` 包含带有 `start` 和 `end` 时间戳的连续空档；它不会将其拆分为会议大小的时段，也不会应用工作时间。

无法读取可用性的日历或同事会返回错误，而不是空的忙碌列表。读取可用性不会预留时段。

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

### 包含忙碌事件详情

在 **Read Available Time Slots** 下，启用 **Include Busy Event Details**（`ocIncludeBusyDetails: true`），将每个事件的 `title` 和 `attendees` 添加到忙碌时段中。它**默认关闭**：此时完全不会请求事件标题，忙碌时段保持 `{start, end}` 结构。

启用后，每个占用时间的事件都会变成其自己的忙碌时段，结构为 `{start, end, title, attendees}`；重叠的事件保持分开，以便各自保留详情。`attendees` 列出受邀者的电子邮件地址，不包含会议室和其他资源；没有受邀者的事件则为空列表。对于其他人的日历，仅当其组织共享事件主题时才会显示 `title`，私人事件则为 `null`，且 `attendees` 始终为 `null`。无论是否启用，`available_slots` 和 `count` 都相同。

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

对于公开预订工作流，请保持此选项关闭，除非您打算在工作流的输出和历史记录中包含事件详情。

### 预订会议

1. 使用工作流所有者的凭据和 `ocCalendarId: "primary"` 运行 `read` 节点。
2. 在预订界面中显示 `available_slots`。访客选择开始/结束时间并输入电子邮件地址。
3. 将 `email`、`startTime` 和 `endTime` 作为工作流输入传入。在创建事件之前重新检查所选范围，因为可用性可能已发生变化。
4. 使用**同一所有者的凭据**运行 `create`。访客不需要 Microsoft 账号；其电子邮件会成为参与者，并收到 Teams 邀请。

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

只要会议是由绑定的账号组织的，Outlook 就会在创建事件时通过电子邮件发送邀请，在更新时发送更改，在删除时发送取消通知。删除由他人组织的会议只会将其从此日历中移除。空闲/忙碌检查和事件创建是独立的请求，因此同时预订需要预订应用侧进行协调。

### Teams 会议

**Add Teams meeting** 默认开启。工作或学校账号会获得包含加入链接的 Teams 会议，该链接位于邀请中。个人 Outlook.com 账号无法通过 Microsoft Graph 创建 Teams 会议，因此事件会在没有 Teams 会议的情况下创建，且 `teams_status` 为 `unavailable`。对于面对面会议，请关闭此选项。

### Exchange Server（本地部署）

`outlook_calendar` 凭据可以登录组织自己的 Exchange Server，而不是 Microsoft 账号（**Sign in with → Exchange Server (on-premises)**：电子邮件地址和 Windows 密码；可选用户名和服务器）。每个操作的工作方式相同；同事的空闲/忙碌信息来自 Exchange 可用性。Exchange Server 没有 Teams，因此事件会在没有链接的情况下创建，且 `teams_status` 为 `unavailable`。

### 更新

空字段会保留其现有值。同时提供开始/结束时间以重新安排。提供参与者列表会替换当前受邀者；使用 JSON 字符串 `[]` 将其全部移除。Teams 会议会保留。替换 Teams 会议的描述会替换邀请文本，包括 Teams 添加到其中的加入详情；`teams_url` 仍可正常工作。

## 输出

| 操作 | 输出字段 |
| --- | --- |
| `read` | `available_slots`、`busy_slots`、`count`、`calendar_id`、`time_zone`、`start`、`end` |
| `create` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event`、`calendar_id` |
| `update` | `event_id`、`teams_url`、`teams_status`、`web_link`、`event` |
| `delete` | `event_id`、`deleted: true` |

当加入链接可用时，`teams_status` 为 `ready`；当 Teams 尚未返回链接时，为 `pending`；当账号无法创建 Teams 会议时，为 `unavailable`；当事件没有 Teams 会议时，为 `off`。`web_link` 会在 Outlook on the web 中打开事件。事件移动到另一个日历时，事件 ID 保持不变。

在下游节点中使用 `$Availability.available_slots` 或 `$Booking.teams_url`。每个操作还会返回 `status: "success"` 及其 `operation`。

## 相关

- [Google Meet](google-meet-node.md)（适用于 Google Calendar）
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [第三方集成](../reference/integrations.md)
- [凭据共享](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
