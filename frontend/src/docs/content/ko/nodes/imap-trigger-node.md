# IMAP Trigger

**IMAP Trigger** 노드는 고정된 간격으로 이메일 받은 편지함을 폴링하고, 새로 감지된 각 메시지마다 워크플로우를 한 번씩 시작합니다. 이 노드는 지원 티켓 분류, 공유 메일함 모니터링, 승인 메일함과 같은 인바운드 이메일 자동화를 위해 설계된 제로 입력 Trigger 노드입니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 0 |
| 출력 | 1 |
| 출력 | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | 서버, 로그인, 메일함, SSL 설정을 포함하는 `imap` credential |
| `pollIntervalMinutes` | Integer | Heym이 새 이메일을 확인하기 위해 메일함을 폴링하는 주기 |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. 실행 중에 각 첨부 파일을 workflow 소유자의 Heym Drive에 저장합니다. 기본값은 꺼짐 |

## 설정 가이드

### 1. `imap` Credential 생성

1. **Settings → Credentials → New Credential**로 이동합니다
2. **IMAP Email Inbox** 타입을 선택합니다
3. 다음을 입력합니다:
   - **IMAP Host** (예: `imap.gmail.com`)
   - **IMAP Port** (대부분의 제공업체에서 SSL/TLS 사용 시 `993`)
   - **Username / Email**
   - **Password / App Password**
   - 선택 사항 **Mailbox** (기본값: `INBOX`)
4. 메일 서버가 명시적으로 비SSL IMAP을 요구하지 않는 한 **Use SSL / TLS**를 활성화된 상태로 둡니다
5. credential을 저장합니다

### 2. 워크플로우에 노드 추가

1. **IMAP Trigger**를 캔버스로 드래그합니다
2. 노드를 선택하여 Properties 패널을 엽니다
3. `imap` credential을 선택합니다
4. **Poll Interval (Minutes)**을 `1`, `5`, `15`와 같은 정수 값으로 설정합니다
5. 이후 노드에서 파일 이름뿐 아니라 첨부 파일 자체가 필요할 때 **Download attachments to Drive**를 켜세요

## Trigger 동작 방식

- 첫 번째 폴링은 현재 메일함 내용의 기준선을 설정하며, 이전 이메일을 **재처리하지 않습니다**.
- 이후 폴링은 IMAP UID가 저장된 커서보다 새로운 메시지마다 한 번씩 트리거됩니다.
- 메일함의 `UIDVALIDITY`가 변경되면, Heym은 중복 처리를 방지하기 위해 커서를 재설정하고 다시 기준선을 설정합니다.
- Trigger를 다른 사서함(자격 증명, 호스트, 사용자 이름 또는 폴더)으로 지정하면 새 기준선이 설정되어 해당 사서함의 기존 이메일은 실행되지 않습니다.
- 각각의 새 이메일은 `trigger_source = "imap"`으로 별도의 워크플로우 실행을 시작합니다.

## 출력 필드

노드가 트리거된 후, 다운스트림 노드에서 다음에 접근할 수 있습니다:

| 표현식 | 설명 |
|------------|-------------|
| `$nodeLabel.email` | 전체 파싱된 이메일 Payload |
| `$nodeLabel.email.subject` | 디코딩된 제목 |
| `$nodeLabel.email.from` | 원시 `From` 헤더 |
| `$nodeLabel.email.fromAddresses` | 파싱된 발신자 목록 |
| `$nodeLabel.email.toAddresses` | 파싱된 수신자 목록 |
| `$nodeLabel.email.ccAddresses` | 파싱된 CC 목록 |
| `$nodeLabel.email.replyToAddresses` | 파싱된 회신 주소 목록 |
| `$nodeLabel.email.text` | 일반 텍스트 본문 |
| `$nodeLabel.email.html` | HTML 본문 |
| `$nodeLabel.email.attachments` | 첨부 파일 메타데이터 배열 (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | 디코딩된 헤더 객체 |
| `$nodeLabel.email.uid` | 중복 제거 또는 로깅을 위한 IMAP UID |
| `$nodeLabel.attachments` | 첨부 파일당 하나의 항목, 이메일 순서대로(아래 참조) |
| `$nodeLabel.file_ids` | 저장된 첨부 파일의 Drive 파일 ID. 스위치가 꺼져 있으면 `[]` |
| `$nodeLabel.triggered_at` | 워크플로우 실행의 ISO 타임스탬프 |

## Heym Drive의 첨부 파일

**Download attachments to Drive**가 켜져 있으면 각 첨부 파일이 IMAP Trigger를 소스로 하여 workflow 소유자의 [Drive](../tabs/drive-tab.md)에 저장됩니다. `$nodeLabel.attachments`의 각 항목에는 다음이 포함됩니다.

| 필드 | 설명 |
|-------|-------------|
| `id` | Drive 파일 ID, 파일이 저장되지 않은 경우 `null` |
| `filename` | 첨부 파일의 파일 이름 |
| `content_type` | MIME 유형, 예: `application/pdf` |
| `size_bytes` | 바이트 단위 크기 |
| `download_url` | Drive 다운로드 링크, 파일이 저장되지 않은 경우 `null` |
| `skipped_reason` | 저장된 파일은 `null`, 그렇지 않으면 `too_large`, `too_many` 또는 `unavailable` |

`$nodeLabel.file_ids`는 Slack 노드의 `file_ids`와 같은 형식입니다. [Agent](./agent-node.md) 노드의 사용자 메시지에 넣으면 agent가 파일 분석으로 파일을 열고, 또는 [Converter](./converter-node.md) 또는 [Drive](./drive-node.md) 노드로 전달하세요.

스위치가 꺼져 있으면 `$nodeLabel.attachments`에는 `$nodeLabel.email.attachments`와 동일한 메타데이터(`filename`, `content_type`, `size_bytes`)가 포함되므로 `attachments`를 읽는 표현식이 두 모드 모두에서 작동합니다. `email.attachments`는 절대 변경되지 않습니다.

**제한 사항:**

- Drive 파일 크기 한도를 초과하는 첨부 파일은 `too_large`로 건너뛰며, 나머지는 그래도 저장됩니다.
- 이메일당 최대 10개의 첨부 파일이 저장됩니다. 나머지는 `too_many`로 나열됩니다.
- 실행이 시작될 때 Heym은 이메일을 다시 가져옵니다. 이메일이 삭제되거나 이동되었거나 받은 편지함이 재구축된 경우(`UIDVALIDITY` 변경), 아무것도 저장되지 않으며 각 항목은 `unavailable`이 됩니다. 실행은 이메일 텍스트로 계속됩니다.
- 디스크 가득 참과 같은 저장 오류가 발생하면 해당 단계가 실패하며 부분 파일을 남기지 않습니다.
- 이메일은 읽지 않은 상태로 유지됩니다. Heym은 받은 편지함을 읽기 전용으로 엽니다.
- 이러한 실행은 Drive 파일이 있는 [기본 인스턴스](../reference/cluster.md)에 남습니다.

## 예제 워크플로우

**인바운드 지원 이메일 → 요약 → 라우팅**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** 레이블: `supportInbox`
- **LLM** 사용자 메시지: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**청구서 받은 편지함 → PDF 읽기 → 기록**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** 레이블: `invoiceInbox`, **Download attachments to Drive** 켜짐
- **Agent** 사용자 메시지: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable**은 청구서당 한 행을 삽입합니다

## 참고 사항

- 많은 공급자가 IMAP 액세스에 기본 계정 비밀번호 대신 **앱 비밀번호**를 요구합니다.
- 첨부 파일 내용은 workflow 입력이나 실행 기록에 절대 들어가지 않으며 메타데이터만 들어갑니다. 파일 자체로 작업하려면 **Download attachments to Drive**를 켜세요.
- 서명 로고처럼 파일 이름이 있는 인라인 이미지도 첨부 파일로 간주됩니다.
- 새 이메일을 라우팅하거나 기록하려면 다운스트림에서 [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) 또는 [DataTable](./datatable-node.md)을 사용하세요.

## 관련 항목

- [Triggers](../reference/triggers.md) – 모든 워크플로우 진입점 개요
- [Third-Party Integrations](../reference/integrations.md) – IMAP credential 설정
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` credential 추가 및 관리
- [Send Email](./send-email-node.md) – 인바운드 메시지에 회신 또는 전달
