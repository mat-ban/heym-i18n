# Outlook Calendar

Outlook.com 또는 Microsoft 365 캘린더에서 사용 가능한 시간을 찾고 Microsoft Teams 링크, 참석자 이메일, 선택한 시간으로 회의 초대를 생성, 업데이트 또는 삭제합니다. 연결된 Microsoft 계정이 이벤트의 소유자가 되며, 참석자는 이메일로 Outlook 초대를 받습니다. 개인 Outlook.com, Hotmail, Live 계정과 Microsoft 365(Exchange Online)의 회사 또는 학교 캘린더에서 작동합니다.

## 계정 연결

1. [Microsoft Entra admin center](https://entra.microsoft.com)에서 **App registrations**를 열고 [Outlook Mail](outlook-trigger-node.md)에 사용하는 앱을 선택하거나 새 등록을 만듭니다. 연결할 사용자에 맞는 지원되는 계정 유형을 선택합니다.
2. **Web** 리디렉션 URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`을 추가합니다. 로컬 개발의 경우 동일한 경로의 브라우저 Heym 오리진을 사용하세요.
3. **API permissions**에서 Microsoft Graph 위임된 권한 `Calendars.ReadWrite`, `User.Read`, `offline_access`를 추가합니다. 조직에서 요구하는 경우 관리자 동의를 부여합니다.
4. **Certificates & secrets**에서 클라이언트 암호를 만들고 해당 **Value**를 복사합니다.
5. **Dashboard → Credentials → 새로 만들기 → Outlook Calendar (OAuth2)**를 열고 이름, Application (client) ID, 클라이언트 암호, 테넌트를 입력한 다음 **연결**을 클릭하고 캘린더의 계정으로 로그인합니다. 노드에서 이 credential을 선택합니다.

**Tenant**는 기본적으로 `common`이며 회사, 학교, 개인 계정을 허용합니다. 연결할 수 있는 사용자를 좁히려면 `organizations`, `consumers` 또는 조직의 테넌트 ID나 도메인(예: `contoso.com`)을 입력합니다. 토큰은 저장소에 암호화되어 저장되며 자동으로 갱신됩니다. Outlook Mail과 별도의 credential이므로 캘린더 워크플로우가 메일함에 접근할 수 없습니다.

## 작업

| 작업 | 동작 | 필수 필드 |
| --- | --- | --- |
| `read` | 캘린더의 사용 가능 및 바쁨 간격을 반환합니다 | credential |
| `create` | 시간이 지정된 이벤트를 만들고 Teams 회의를 추가하며 이메일 초대를 보냅니다 | 제목, 시작 시간, 종료 시간 |
| `update` | 제공된 이벤트 필드를 수정하고 게스트에게 알립니다 | 이벤트 ID 및 하나 이상의 변경된 필드 |
| `delete` | 이벤트를 삭제하고 게스트에게 취소를 알립니다 | 이벤트 ID |

## 구성

아래 텍스트 필드는 표현식을 지원합니다. 이 노드가 도구로 연결되면 두 개의 확인란을 포함한 모든 필드를 Agent가 제공할 수 있습니다.

| 필드 | 기본값 | 용도 |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, 연결된 주소, 내 캘린더 이름 중 하나(예: `Work`) 또는 캘린더 ID. `read`의 경우 다른 사람의 이메일 주소도 사용할 수 있습니다 |
| `ocTimeZone` | `UTC` | 현지 날짜와 응답 시간에 사용되는 IANA 표준 시간대(예: `Europe/Berlin`) |
| `ocStartDate` | 현재 시간 | ISO 날짜 또는 datetime 형식의 읽기 범위 시작 |
| `ocEndDate` | 다음 달 1일 자정 | 읽기 범위의 배타적 종료 시점. 최대 범위는 60역일입니다 |
| `ocIncludeBusyDetails` | `false` | 읽기 전용: `busy_slots`에 이벤트 제목과 참석자를 포함하도록 선택합니다. boolean이며 표현식 필드가 아닙니다 |
| `ocEventId` | 비어 있음 | update/delete를 위한 이벤트 ID. Teams 링크가 아닌 반환된 `event_id`를 사용하십시오 |
| `ocTitle` | 비어 있음 | 초대 제목. create 시 필수 |
| `ocDescription` | 비어 있음 | 초대 텍스트 |
| `ocStartTime` | 비어 있음 | 회의 시작 시간(예: `2026-11-10T14:00:00+01:00`) |
| `ocEndTime` | 비어 있음 | 회의 종료 시간. 시작 시간 이후여야 합니다 |
| `ocAttendees` | 비어 있음 | 쉼표/세미콜론/줄바꿈으로 구분된 이메일 또는 이메일 문자열의 JSON 배열 |
| `ocLocation` | 비어 있음 | Teams 회의와 함께 제공되는 선택적 회의실 또는 주소 |
| `ocTeamsMeeting` | `true` | 생성 전용: 캘린더가 허용하는 경우 Teams 회의를 추가합니다. boolean이며 표현식 필드가 아닙니다 |

### 어떤 캘린더인지

- `primary`(또는 내 주소)는 계정의 기본 캘린더입니다.
- `Work` 또는 `Family`와 같은 캘린더 이름은 내 다른 캘린더 중 하나를 선택합니다. 이름은 대소문자를 구분하지 않고 일치합니다. 두 캘린더가 같은 이름을 공유하는 경우 대신 캘린더 ID를 사용하십시오.
- 다른 사람의 이메일 주소는 `read`에서만 작동합니다. Heym은 Microsoft의 schedule API를 통해 해당 사용자의 여유/바쁨 정보를 읽으며, 이는 Outlook의 Scheduling Assistant와 동일한 보기입니다. Microsoft 365에서는 조직 내 동료가 대상이 되며, 조직 외부의 경우 상대방이 캘린더를 나와 공유해야 합니다. 이벤트는 연결된 계정의 자체 캘린더에만 생성됩니다.
- `update`와 `delete`는 내 캘린더 중 하나에서 ID로 이벤트를 찾으므로 이 필드를 사용하지 않습니다.

### 사용 가능한 시간 슬롯

11월 6일의 경우 기본 읽기는 선택한 표준 시간대에서 11월 6일 현재 시간부터 **12월 1일 00:00**까지를 포괄합니다. 7일을 요청하거나 다음 달까지 연장하거나 범위를 줄이려면 `ocEndDate`를 전달하십시오. 60일을 초과하는 범위, 역전된 범위 또는 유효하지 않은 날짜는 Microsoft를 호출하기 전에 거부됩니다.

**Busy**, **Tentative**, **Away**(자리 비움) 또는 알 수 없는 상태의 이벤트는 시간을 차단합니다. **Free** 및 **Working elsewhere** 이벤트는 차단하지 않으며 취소된 회의도 절대 차단하지 않습니다. 반복 회의는 각 발생으로 확장되며, 종일 이벤트는 선택한 표준 시간대에서 해당 날짜 전체를 차단합니다. 바쁨 간격은 병합되어 요청된 범위에서 차감됩니다. `available_slots`에는 `start`와 `end` 타임스탬프가 있는 연속된 빈 구간이 포함됩니다. 이를 회의 크기의 슬롯으로 나누거나 근무 시간을 적용하지는 않습니다.

가용성을 읽을 수 없는 캘린더나 동료는 빈 바쁨 목록이 아니라 오류를 반환합니다. 가용성을 읽는 것은 슬롯을 예약하지 않습니다.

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

### 바쁜 이벤트 세부정보 포함

**Read Available Time Slots**에서 **Include Busy Event Details**(`ocIncludeBusyDetails: true`)를 활성화하면 각 이벤트의 `title`과 `attendees`가 바쁨 슬롯에 추가됩니다. **기본값은 꺼짐**입니다. 이 경우 이벤트 제목을 전혀 요청하지 않으며 바쁨 슬롯은 `{start, end}` 형태를 유지합니다.

활성화하면 차단하는 각 이벤트가 `{start, end, title, attendees}`를 가진 자체 바쁨 슬롯이 됩니다. 겹치는 이벤트는 각자의 세부정보를 유지하도록 별도로 유지됩니다. `attendees`는 회의실과 기타 리소스를 제외한 게스트의 이메일 주소를 나열하며, 게스트가 없는 이벤트의 경우 빈 목록입니다. 다른 사람의 캘린더에서는 해당 조직이 이벤트 제목을 공유하는 경우에만 `title`이 표시되고 비공개 이벤트에서는 `null`이며, `attendees`는 항상 `null`입니다. `available_slots`와 `count`는 어느 경우든 동일합니다.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

공개 예약 워크플로우의 경우 워크플로우의 출력과 기록에 이벤트 세부정보를 포함하려는 의도가 아니라면 이 옵션을 꺼 두십시오.

### 미팅 예약하기

1. 워크플로우 소유자의 credential과 `ocCalendarId: "primary"`를 사용하여 `read` 노드를 실행합니다.
2. 예약 인터페이스에 `available_slots`를 표시합니다. 방문자는 시작/종료 시간을 선택하고 이메일 주소를 입력합니다.
3. `email`, `startTime`, `endTime`을 워크플로우 입력으로 전달합니다. 가용성이 변경되었을 수 있으므로 이벤트를 생성하기 전에 선택한 범위를 다시 확인하십시오.
4. **동일한 소유자의 credential**로 `create`를 실행합니다. 방문자는 Microsoft 계정이 필요하지 않습니다. 해당 이메일이 참석자가 되어 Teams 초대를 받습니다.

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

Outlook은 연결된 계정이 회의를 주최하는 한 이벤트가 생성될 때 초대를, 업데이트될 때 변경 사항을, 삭제될 때 취소를 이메일로 보냅니다. 다른 사람이 주최한 회의를 삭제하면 이 캘린더에서만 제거됩니다. 여유/바쁨 확인과 이벤트 생성은 별도의 요청이므로 동시 예약에는 예약 애플리케이션 측의 조정이 필요합니다.

### Teams 회의

**Add Teams meeting**은 기본적으로 켜져 있습니다. 회사 및 학교 계정은 초대에 참가 링크가 포함된 Teams 회의를 받습니다. 개인 Outlook.com 계정은 Microsoft Graph를 통해 Teams 회의를 만들 수 없으므로 이벤트는 Teams 회의 없이 생성되고 `teams_status`는 `unavailable`입니다. 대면 회의의 경우 이 옵션을 끄십시오.

### Exchange Server(온프레미스)

`outlook_calendar` credential은 Microsoft 계정 대신 조직의 자체 Exchange Server에 로그인할 수 있습니다(**Sign in with → Exchange Server (on-premises)**: 이메일 주소와 Windows 비밀번호, 선택적 사용자 이름과 서버). 모든 작업이 동일하게 작동하며, 동료의 여유/바쁨 정보는 Exchange 가용성에서 가져옵니다. Exchange Server에는 Teams가 없으므로 이벤트는 링크 없이 생성되고 `teams_status`는 `unavailable`입니다.

### 업데이트

비어 있는 필드는 기존 값을 유지합니다. 일정을 변경하려면 시작/종료 시간을 모두 제공하십시오. 참석자 목록을 제공하면 현재 게스트가 대체됩니다. 모두 제거하려면 JSON 문자열 `[]`을 사용하십시오. Teams 회의는 유지됩니다. Teams 회의의 설명을 바꾸면 Teams가 추가한 참가 세부정보를 포함하여 초대 텍스트가 교체됩니다. `teams_url`은 계속 작동합니다.

## 출력

| 작업 | 출력 필드 |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status`는 참가 링크를 사용할 수 있으면 `ready`, Teams가 아직 반환하지 않았으면 `pending`, 계정이 Teams 회의를 만들 수 없으면 `unavailable`, 이벤트에 Teams 회의가 없으면 `off`입니다. `web_link`는 Outlook on the web에서 이벤트를 엽니다. 이벤트가 다른 캘린더로 이동해도 이벤트 ID는 동일하게 유지됩니다.

다운스트림 노드에서 `$Availability.available_slots` 또는 `$Booking.teams_url`을 사용하십시오. 각 작업은 `status: "success"`와 해당 `operation`도 반환합니다.

## 관련 항목

- [Google Meet](google-meet-node.md)(Google Calendar용)
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [서드파티 연동](../reference/integrations.md)
- [자격 증명 공유](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
