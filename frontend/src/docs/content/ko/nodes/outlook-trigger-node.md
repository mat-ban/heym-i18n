# Outlook Trigger

**Outlook Trigger** 노드는 Microsoft Graph를 통해 Outlook.com 또는 Microsoft 365(회사 또는 학교) 메일함을 모니터링하고 새 이메일마다 워크플로우를 한 번씩 시작합니다. [IMAP Trigger](./imap-trigger-node.md)의 모든 기능과 동일한 `email` 출력을 제공하며, Outlook에만 있는 기능인 Focused 및 Other 받은 편지함, 메일 폴더, 플래그 지정 이메일, 별칭, 그리고 실행 시작 후 Heym이 이메일에 수행하는 작업(예: 읽음으로 표시)을 추가합니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 0 |
| 출력 | 1 |
| 출력 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` credential(Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Heym이 메일함을 확인하는 빈도. 최솟값과 기본값은 `1` |
| `outlookMailbox` | String | 어떤 메일이 실행을 시작할지 결정합니다. [메일함](#mailboxes)을 참조하십시오. 기본값은 `inbox` |
| `outlookFolderId` | String | `outlookMailbox`가 `folder`일 때의 메일 폴더 ID. `outlookFolderName`은 경로(예: `Inbox / Invoices`)를 유지합니다 |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. 메일함에서 플래그가 지정된 이메일만 실행을 시작합니다. [플래그 지정 이메일](#flagged-email)을 참조하십시오. 기본값은 꺼짐 |
| `outlookAliases` | String[] | 이 주소 중 하나로 전송되거나 배달된 이메일만 실행을 시작합니다. 비어 있으면 모든 주소 |
| `outlookAfterAction` | String | 실행이 시작된 후 Heym이 이메일에 수행하는 작업. [실행 시작 후](#after-the-run-starts)를 참조하십시오. 기본값은 `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. 실행 중에 각 첨부 파일을 워크플로우 소유자의 Heym Drive에 저장합니다. 기본값은 꺼짐 |

이 필드들은 표현식이 아닌 일반 값을 보관합니다. 폴러는 실행이 존재하기 전에 이 값을 읽습니다.

## 설정 가이드

### 1. `outlook` Credential 생성

1. [Microsoft Entra admin center](https://entra.microsoft.com)에서 **App registrations → New registration**을 엽니다. **Supported account types**에서 연결을 허용할 계정을 선택합니다. 모든 조직과 개인 Microsoft 계정, 또는 내 조직만 선택할 수 있습니다.
2. **Web** 리디렉션 URI `https://your-heym-domain/api/credentials/outlook/oauth/callback`을 추가합니다. 로컬 개발의 경우 동일한 경로의 브라우저 Heym 오리진을 사용하세요.
3. **API permissions**에서 Microsoft Graph 위임된 권한 `Mail.ReadWrite`, `Mail.Send`, `User.Read`, `offline_access`를 추가합니다. 조직에서 사용자가 앱에 동의하도록 허용하지 않는 경우 관리자가 **Grant admin consent**를 클릭합니다.
4. **Certificates & secrets**에서 클라이언트 암호를 만들고 해당 **Value**를 복사합니다.
5. **Dashboard → Credentials → 새로 만들기 → Outlook Mail (OAuth2)**를 열고 이름, **Application (client) ID**, 클라이언트 암호, **Tenant**를 입력한 다음 **연결**을 클릭하고 모니터링할 메일함으로 로그인합니다.

| 테넌트 | 연결할 수 있는 계정 |
|--------|-----------------|
| `common`(기본값) | 회사, 학교, 개인 Microsoft 계정 |
| `organizations` | 모든 회사 또는 학교 계정 |
| `consumers` | Outlook.com, Hotmail, Live 계정만 |
| 테넌트 ID 또는 도메인(예: `contoso.com`) | 해당 단일 조직의 계정 |

토큰은 저장소에 암호화되어 저장되며 자동으로 갱신됩니다. `Mail.ReadWrite`를 사용하면 Heym이 메일을 읽고, 읽음으로 표시하고, 폴더 간에 이동할 수 있으며, `Mail.Send`를 사용하면 [Outlook Send](./outlook-send-node.md)가 메일함에서 보낼 수 있습니다. Heym은 메일을 영구적으로 삭제하지 않습니다. 연결 후에는 credential에 연결된 주소가 표시됩니다.

### 2. 워크플로우에 노드 추가

1. **Outlook Trigger**를 캔버스로 드래그하고 `outlook` credential을 선택합니다.
2. **Mailbox**를 선택합니다. **A folder…**의 경우 목록에서 계정의 폴더 중 하나를 선택합니다. 중첩된 폴더는 경로를 표시합니다.
3. **Flagged email only**를 켜면 플래그를 지정한 이메일만 실행을 시작합니다.
4. 선택 사항: **Only email sent to**에 주소를 나열합니다. 계정 자체의 주소(기본 주소와 해당 별칭)는 클릭할 수 있는 칩으로 표시됩니다.
5. **After the run starts**의 작업을 선택하고 이후 노드에 파일이 필요하면 **Download attachments to Drive**를 켭니다.

### Exchange Server(온프레미스)

Microsoft 365 대신 자체 Exchange Server를 운영하는 조직의 경우 `outlook` credential에서 **Sign in with → Exchange Server (on-premises)**를 선택하고 이메일 주소와 Windows 비밀번호를 입력합니다. 사용자 이름(비워 두면 이메일 주소로 로그인)과 서버는 선택 사항입니다. Heym은 Exchange Web Services를 통해 메일함을 읽습니다. [Exchange Server 로그인](../reference/integrations.md#exchange-server-on-premises)을 참조하십시오. **Focused**와 **Other**를 제외한 모든 메일함이 작동합니다. Exchange Server에는 이 두 가지가 없습니다. Exchange가 비밀번호를 거부하면 credential을 업데이트할 때까지 Trigger가 폴링을 중지합니다.

## 메일함

| `outlookMailbox` | 실행을 시작하는 메일 |
|------------------|------------------|
| `inbox` | 받은 편지함으로 수신된 모든 이메일 |
| `focused` | **Focused**의 받은 편지함 이메일 |
| `other` | **Other**의 받은 편지함 이메일 |
| `important` | 높은 중요도로 표시된 이메일(메일을 받는 모든 폴더) |
| `sent` | 계정이 보낸 이메일(Sent Items) |
| `all` | 보관 및 분류된 메일을 포함하여 수신된 모든 이메일. Sent Items, Drafts, Deleted Items, Junk Email, Outbox는 제외됩니다 |
| `folder` | 선택한 폴더의 이메일(예: Outlook 규칙이 메일을 분류하는 폴더) |

이메일이 메일함으로 수신되면 실행이 시작됩니다. Outlook 규칙이 폴더로 분류한 메일은 해당 폴더에 대해 집계됩니다. 오래된 이메일을 직접 폴더로 이동해도 실행은 시작되지 않습니다. 오래된 이메일을 직접 선택하려면 **Flagged email only**를 사용하십시오.

## 플래그 지정 이메일

**Flagged email only**(`outlookFlaggedOnly`)를 켜면 선택한 메일함의 플래그 지정 이메일만 실행을 시작합니다:

- 이메일에 플래그를 지정하면 이메일이 아무리 오래되었더라도 다음 폴링에서 실행이 시작됩니다.
- 도착할 때 이미 플래그가 지정된 이메일(예: 규칙에 의해)도 실행을 시작합니다.
- Trigger를 켜기 전에 플래그가 지정된 이메일은 실행을 시작하지 않습니다.
- 이메일의 플래그를 해제했다가 다시 지정하면 다른 실행이 시작됩니다. 플래그를 완료로 표시하는 것은 플래그 해제로 간주됩니다.

모든 메일함과 결합할 수 있습니다. **Inbox**와 **Flagged email only**는 받은 편지함의 플래그에 반응하고, **All mail**은 어디에 있는 플래그에든 반응합니다. Trigger는 메일함당 최대 1,000개의 플래그 지정 이메일을 추적합니다.

## 별칭

**Only email sent to**(`outlookAliases`)에 주소를 설정하면 해당 주소 중 하나가 이메일의 `To`, `Cc`, `Delivered-To`, `X-Original-To`, `X-Forwarded-To` 주소에 포함된 경우에만 실행이 시작됩니다. 일치는 대소문자를 구분하지 않습니다.

사용 예:

- Microsoft 365 별칭(메일함의 추가 주소, 예: `sales@contoso.com`)
- 더하기 주소(예: `me+invoices@contoso.com`). 더하기 주소는 자기 자신과만 일치합니다.

## 실행 시작 후

| `outlookAfterAction` | Outlook에서의 효과 |
|----------------------|-------------------|
| `none` | 아무 작업도 하지 않습니다. 이메일은 그대로 유지됩니다(기본값) |
| `markRead` | 이메일을 읽음으로 표시합니다 |
| `archive` | Archive 폴더로 이동합니다 |
| `markReadAndArchive` | 둘 다 수행합니다 |
| `delete` | Deleted Items로 이동하며 복구할 수 있는 상태로 유지됩니다 |

Heym은 실행 결과와 관계없이, 또한 실행이 사람의 검토를 기다리거나 다른 [인스턴스](../reference/cluster.md)에서 실행 중인 경우에도 이메일의 실행이 시작되면 작업을 적용합니다. 실행을 전혀 시작할 수 없었다면 이메일은 그대로 유지됩니다. Outlook이 거부한 작업(예: Archive 폴더가 없는 메일함에서의 **Archive**)은 기록되며 다음 이메일은 계속 실행됩니다. Heym은 이메일을 영구적으로 삭제하지 않습니다.

## Trigger 동작 방식

- 첫 번째 폴링은 메일함의 현재 위치를 기록하며 이전 이메일을 **재생하지 않습니다**.
- 각 새 이메일은 다중 워커 및 다중 인스턴스 설치에서도 `trigger_source = "outlook"`을 사용하여 최대 한 번씩 별도의 실행을 시작합니다.
- 수신된 후 최대 10분 이내에 메일함에 나타난 이메일도 계속 실행을 시작합니다.
- 한 번의 폴링은 최대 50개의 이메일을 처리하며, 나머지는 다음 폴링에서 실행됩니다.
- 계정, 메일함, 폴더 또는 **Flagged email only**를 변경하면 실행을 시작하지 않고 메일함의 현재 위치를 다시 기록합니다.
- Trigger를 껐다가 다시 켜면 당시의 메일함 상태부터 시작합니다.

## 출력 필드

`email` Payload는 [IMAP Trigger](./imap-trigger-node.md#output-fields)와 동일한 필드(`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`)를 가지며 IMAP의 `uid`는 포함하지 않고, 다음을 추가로 제공합니다:

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook 메시지 ID(이메일이 폴더 간에 이동해도 동일하게 유지됨) |
| `$nodeLabel.email.conversationId` | Outlook 대화 ID |
| `$nodeLabel.email.folderId` | 이메일이 있는 폴더의 ID |
| `$nodeLabel.email.categories` | 이메일의 Outlook 범주(예: `["Red category"]`) |
| `$nodeLabel.email.importance` | `low`, `normal`, `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` 또는 `other` |
| `$nodeLabel.email.flagged` | 이메일에 플래그가 지정되었는지 여부 |
| `$nodeLabel.email.isRead` | 폴링이 확인했을 때 이메일이 읽음 상태였는지 여부 |
| `$nodeLabel.email.webLink` | Outlook on the web에서 이메일을 여는 링크 |
| `$nodeLabel.email.snippet` | Outlook이 제공하는 본문의 짧은 미리보기 |
| `$nodeLabel.attachments` | 첨부 파일당 하나의 항목, 이메일 순서대로 |
| `$nodeLabel.file_ids` | 저장된 첨부 파일의 Drive 파일 ID. 토글이 꺼져 있으면 `[]` |
| `$nodeLabel.triggered_at` | 워크플로우 실행의 ISO 타임스탬프 |

## Heym Drive의 첨부 파일

**Download attachments to Drive**는 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)와 동일하게 작동합니다. 동일한 `attachments` 항목 필드와 `skipped_reason` 값을 사용하며, 이메일당 최대 10개의 첨부 파일을 각각 Drive 파일 크기 제한 내에서 처리합니다. Heym은 실행 중에 Outlook ID로 이메일을 다시 가져오므로, 실행 후 작업으로 Archive 또는 Deleted Items로 이동된 이메일도 계속 읽을 수 있습니다. 이러한 실행은 Drive 파일이 있는 [main 인스턴스](../reference/cluster.md)에 유지됩니다.

## 예제 워크플로우

**Focused 받은 편지함 → 요약 → 읽음으로 표시**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** 레이블 `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** 사용자 메시지: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**이메일에 플래그 지정 → 후속 작업 생성**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** 레이블 `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** 켜짐
- **Agent** 사용자 메시지: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**청구서 폴더 → PDF 읽기 → 보관**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** 레이블 `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** 사용자 메시지: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## 참고 사항

- Gmail에는 [Gmail Trigger](./gmail-trigger-node.md)를, 다른 메일 제공업체에는 [IMAP Trigger](./imap-trigger-node.md)를 사용하십시오. Microsoft 365는 더 이상 IMAP을 통한 비밀번호를 허용하지 않으므로 Outlook 메일함에는 이 노드를 권장합니다.
- Trigger는 로그인한 사용자 자신의 메일함을 읽습니다.
- 첨부 파일 내용은 워크플로우 입력이나 실행 기록에 포함되지 않으며, 메타데이터만 포함됩니다.
- `sent`를 모니터링하면서 같은 계정으로 이메일을 보내는 워크플로우는 자기 자신을 다시 시작합니다. 먼저 수신자나 제목으로 필터링하십시오.

## 관련 항목

- [Triggers](../reference/triggers.md): 모든 워크플로우 진입점
- [서드파티 연동](../reference/integrations.md#outlook-mail-oauth2): Outlook credential 설정
- [자격 증명 공유](../reference/credentials-sharing.md#outlook-mailbox-access): Outlook credential 공유로 허용되는 항목
- [Outlook Send](./outlook-send-node.md): 동일한 Outlook 메일함에서 회신
- [Send Email](./send-email-node.md): SMTP를 통해 인바운드 이메일에 회신 또는 전달
