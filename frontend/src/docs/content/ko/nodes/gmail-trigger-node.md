# Gmail Trigger

**Gmail Trigger** 노드는 Gmail API를 통해 Gmail 또는 Google Workspace 메일함을 모니터링하고 새 이메일마다 워크플로우를 한 번씩 시작합니다. [IMAP Trigger](./imap-trigger-node.md)의 모든 기능과 동일한 `email` 출력을 제공하며, Gmail에만 있는 기능인 받은 편지함 탭(Primary, Promotions 등), 레이블, 별칭, 그리고 실행 시작 후 Heym이 이메일에 수행하는 작업(예: 읽음으로 표시)을 추가합니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 0 |
| 출력 | 1 |
| 출력 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` credential(Google OAuth) |
| `pollIntervalMinutes` | Integer | Heym이 메일함을 확인하는 빈도. 최솟값과 기본값은 `1` |
| `gmailMailbox` | String | 어떤 메일이 실행을 시작할지 결정합니다. [메일함](#mailboxes)을 참조하십시오. 기본값은 `inbox` |
| `gmailLabelId` | String | `gmailMailbox`가 `label`일 때의 Gmail 레이블 ID. `gmailLabelName`은 표시 이름을 유지합니다 |
| `gmailAliases` | String[] | 이 주소 중 하나로 전송되거나 배달된 이메일만 실행을 시작합니다. 비어 있으면 모든 주소 |
| `gmailAfterAction` | String | 실행이 시작된 후 Heym이 이메일에 수행하는 작업. [실행 시작 후](#after-the-run-starts)를 참조하십시오. 기본값은 `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. 실행 중에 각 첨부 파일을 워크플로우 소유자의 Heym Drive에 저장합니다. 기본값은 꺼짐 |

이 필드들은 표현식이 아닌 일반 값을 보관합니다. 폴러는 실행이 존재하기 전에 이 값을 읽습니다.

## 설정 가이드

### 1. `gmail` Credential 생성

1. [Google Cloud Console](https://console.cloud.google.com)에서 **Gmail API**를 사용 설정합니다.
2. OAuth 동의 화면을 구성하고 **웹 애플리케이션** 유형의 OAuth 클라이언트를 만듭니다. 앱이 테스트 모드인 경우 Google 계정을 테스트 사용자로 추가하세요.
3. `https://your-heym-domain/api/credentials/gmail/oauth/callback`을 승인된 리디렉션 URI로 등록합니다. 로컬 개발의 경우 동일한 경로의 브라우저 Heym 오리진을 사용하세요.
4. **Dashboard → Credentials → 새로 만들기 → Gmail (OAuth2)**로 이동하여 이름, Client ID, Client Secret을 입력한 다음 **연결**을 클릭하고 모니터링할 Gmail 계정으로 로그인합니다.
5. Heym이 메일을 읽고, 보내고, 정리(`gmail.modify`)하도록 허용합니다. 그러면 credential에 연결된 주소가 표시됩니다.

토큰은 저장소에 암호화되어 저장되며 자동으로 갱신됩니다. `gmail.modify`를 사용하면 Heym이 메일을 읽고, 레이블을 변경하고, 메일을 Trash로 이동할 수 있으며, [Gmail Send](./gmail-send-node.md)가 해당 계정에서 보낼 수 있습니다. 메일을 영구적으로 삭제할 수는 없습니다.

### 2. 워크플로우에 노드 추가

1. **Gmail Trigger**를 캔버스로 드래그하고 `gmail` credential을 선택합니다.
2. **Mailbox**를 선택합니다. **A label…**의 경우 목록에서 계정의 레이블 중 하나를 선택합니다.
3. 선택 사항: **Only email sent to**에 주소를 나열합니다. 계정 자체의 주소(기본 주소와 해당 **Send mail as** 별칭)는 클릭할 수 있는 칩으로 표시됩니다.
4. **After the run starts**의 작업을 선택하고 이후 노드에 파일이 필요하면 **Download attachments to Drive**를 켭니다.

## 메일함

| `gmailMailbox` | 실행을 시작하는 메일 |
|----------------|------------------|
| `inbox` | 받은 편지함의 모든 이메일(탭과 무관) |
| `primary` | **Primary** 탭의 받은 편지함 이메일, 즉 Social, Promotions, Updates, Forums에 없는 메일 |
| `social`, `promotions`, `updates`, `forums` | 해당 탭의 받은 편지함 이메일 |
| `important` | Gmail이 중요하다고 표시한 이메일 |
| `starred` | 별표를 표시한 이메일 |
| `sent` | 계정이 보낸 이메일 |
| `all` | 보관된 메일을 포함하여 수신된 모든 이메일(예: Gmail 필터가 받은 편지함을 건너뛴 메일). 계정이 직접 보낸 메일은 제외됩니다 |
| `label` | 선택한 레이블이 있는 이메일 |

이메일이 메일함에 도착하면 실행이 시작되며, 나중에 메일함으로 이동되거나 레이블이 지정될 때도 시작됩니다. 이메일에 별표를 표시하면 `starred` 실행이 시작되고, 레이블을 적용하는 Gmail 필터는 `label` 실행을 시작합니다. 메일함을 떠났다가 다시 돌아온 이메일은 IMAP 폴더로 다시 이동된 메시지처럼 새 실행을 시작합니다. 임시 보관함, Spam, Trash는 실행을 시작하지 않습니다.

## 별칭

**Only email sent to**(`gmailAliases`)에 주소를 설정하면 해당 주소 중 하나가 이메일의 `To`, `Cc`, `Delivered-To`, `X-Original-To`, `X-Forwarded-To` 주소에 포함된 경우에만 실행이 시작됩니다. 일치는 대소문자를 구분하지 않으며, `gmail.com` 주소의 경우 Gmail이 무시하는 점도 무시하므로 `jane.doe@gmail.com`은 `janedoe@gmail.com`과 일치합니다.

사용 예:

- **Send mail as** 별칭 또는 Google Workspace 별칭(예: `sales@example.com`)
- 더하기 주소(예: `me+invoices@gmail.com`). 더하기 주소는 자기 자신과만 일치합니다. `me@gmail.com`은 `me+invoices@gmail.com`으로 보낸 메일에 일치하지 않으며 그 반대도 마찬가지입니다.

## 실행 시작 후

| `gmailAfterAction` | Gmail에서의 효과 |
|--------------------|-----------------|
| `none` | 아무 작업도 하지 않습니다. 이메일은 그대로 유지됩니다(기본값) |
| `markRead` | 이메일을 읽음으로 표시합니다 |
| `archive` | 받은 편지함에서 제거합니다 |
| `markReadAndArchive` | 둘 다 수행합니다 |
| `trash` | Trash로 이동하며 Gmail은 30일 동안 보관합니다 |

Heym은 실행 결과와 관계없이, 또한 실행이 사람의 검토를 기다리거나 다른 [인스턴스](../reference/cluster.md)에서 실행 중인 경우에도 이메일의 실행이 시작되면 작업을 적용합니다. 실행을 전혀 시작할 수 없었다면 이메일은 그대로 유지됩니다. Gmail이 거부한 작업은 기록되며 다음 이메일은 계속 실행됩니다. Heym은 이메일을 영구적으로 삭제하지 않습니다.

작업이 이메일을 메일함 밖으로 이동시키는 Trigger(archive, Trash)의 경우, 같은 메일함의 다른 Gmail Trigger가 나중에 폴링하면 해당 이메일을 놓칠 수 있습니다. 이러한 워크플로우에는 동일한 Trigger를 사용하거나 대신 `markRead`를 사용하십시오.

## Trigger 동작 방식

- 첫 번째 폴링은 메일함의 현재 위치를 기록하며 이전 이메일을 **재생하지 않습니다**.
- 각 새 이메일은 다중 워커 및 다중 인스턴스 설치에서도 `trigger_source = "gmail"`을 사용하여 최대 한 번씩 별도의 실행을 시작합니다.
- 한 번의 폴링은 최대 50개의 이메일을 처리하며, 나머지는 다음 폴링에서 실행됩니다.
- credential이 다른 Google 계정으로 다시 연결되거나 Gmail이 마지막 폴링 이후의 메일함 기록을 더 이상 보관하지 않는 경우(약 일주일 동안 꺼 둔 후), Trigger는 실행을 시작하지 않고 메일함의 현재 위치를 다시 기록합니다.
- Trigger를 껐다가 다시 켜면 당시의 메일함 상태부터 시작합니다.

## 출력 필드

`email` Payload는 [IMAP Trigger](./imap-trigger-node.md#output-fields)와 동일한 필드(`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`)를 가지며 IMAP의 `uid`는 포함하지 않고, 다음을 추가로 제공합니다:

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail 메시지 ID |
| `$nodeLabel.email.threadId` | Gmail 스레드 ID |
| `$nodeLabel.email.labelIds` | 메시지의 Gmail 레이블(예: `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]`) |
| `$nodeLabel.email.snippet` | Gmail이 제공하는 본문의 짧은 미리보기 |
| `$nodeLabel.attachments` | 첨부 파일당 하나의 항목, 이메일 순서대로 |
| `$nodeLabel.file_ids` | 저장된 첨부 파일의 Drive 파일 ID. 토글이 꺼져 있으면 `[]` |
| `$nodeLabel.triggered_at` | 워크플로우 실행의 ISO 타임스탬프 |

## Heym Drive의 첨부 파일

**Download attachments to Drive**는 [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive)와 동일하게 작동합니다. 동일한 `attachments` 항목 필드와 `skipped_reason` 값을 사용하며, 이메일당 최대 10개의 첨부 파일을 각각 Drive 파일 크기 제한 내에서 처리합니다. Heym은 실행 중에 Gmail ID로 이메일을 다시 가져오므로, 실행 후 작업으로 Trash로 이동된 이메일도 계속 읽을 수 있습니다. 이러한 실행은 Drive 파일이 있는 [main 인스턴스](../reference/cluster.md)에 유지됩니다.

## 예제 워크플로우

**Primary 받은 편지함 → 요약 → 읽음으로 표시**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** 레이블 `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** 사용자 메시지: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**청구서 레이블 → PDF 읽기 → 보관**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** 레이블 `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** 사용자 메시지: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## 참고 사항

- Gmail 이외의 메일 제공업체에는 [IMAP Trigger](./imap-trigger-node.md)를 사용하십시오.
- 첨부 파일 내용은 워크플로우 입력이나 실행 기록에 포함되지 않으며, 메타데이터만 포함됩니다.
- `sent`를 모니터링하면서 같은 계정으로 이메일을 보내는 워크플로우는 자기 자신을 다시 시작합니다. 먼저 수신자나 제목으로 필터링하십시오.

## 관련 항목

- [Triggers](../reference/triggers.md): 모든 워크플로우 진입점
- [서드파티 연동](../reference/integrations.md#gmail-oauth2): Gmail credential 설정
- [자격 증명 공유](../reference/credentials-sharing.md#gmail-mailbox-access): Gmail credential 공유로 허용되는 항목
- [Gmail Send](./gmail-send-node.md): 동일한 Gmail 계정에서 회신
- [Send Email](./send-email-node.md): SMTP를 통해 인바운드 이메일에 회신 또는 전달
