# Gmail Send

**Gmail Send** 노드는 [Gmail Trigger](./gmail-trigger-node.md)와 동일한 `gmail` credential을 사용하여 Gmail 또는 Google Workspace 계정에서 Gmail API를 통해 이메일을 보냅니다. [Send Email](./send-email-node.md) 노드의 모든 필드(To, Cc, Bcc, Subject, Body, Drive 첨부 파일)를 갖추고 있으며 App Password나 SMTP 서버를 설정할 필요가 없습니다. 보낸 이메일은 계정의 **Sent** 메일함에 표시됩니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 1 |
| 출력 | 1 |
| 출력 | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` credential(Google OAuth) |
| `fromAddress` | expression | 선택 사항. 계정의 **Send mail as** 주소 중 하나. 비워 두면 해당 계정으로 전송되며 Gmail이 해당 계정에 표시하는 이름이 사용됩니다 |
| `to` | expression | 수신자. 여러 명인 경우 쉼표로 구분하며, `"Doe, John" <john@example.com>`처럼 따옴표로 묶인 이름은 한 명으로 간주됩니다 |
| `cc` | expression | 참조(CC) 수신자 |
| `bcc` | expression | 숨은 참조(BCC) 수신자. 다른 수신자에게 표시되지 않습니다 |
| `subject` | expression | 이메일 제목 |
| `emailBody` | expression | 이메일 본문. `<p>`, `<div>`, `<table>`, `<br>`과 같은 HTML 태그가 포함된 본문은 일반 텍스트 대체본과 함께 HTML로 전송됩니다 |
| `attachments` | expression | 첨부할 [Drive](./drive-node.md) 파일 ID를 쉼표로 구분하여 지정합니다. 워크플로우 소유자가 소유하거나 소유자의 팀 중 하나와 공유된 파일만 첨부할 수 있습니다 |

제목이나 본문을 비워 두면 빈 상태로 전송됩니다. 모든 텍스트 필드는 `$` 표현식을 지원하며, 노드가 도구로 연결된 경우 각 필드를 [Agent](./agent-node.md)에 맡길 수 있습니다.

## 설정 가이드

1. [Gmail Trigger 설정](./gmail-trigger-node.md#setup-guide)의 지침에 따라 `gmail` credential을 만듭니다. 동일한 credential로 메일을 읽고 보낼 수 있습니다. `gmail.modify`가 둘 다를 포괄하므로 이미 Gmail Trigger를 실행 중인 credential은 다시 연결하지 않고도 보낼 수 있습니다.
2. **Gmail Send**를 캔버스로 드래그하고 credential을 선택합니다.
3. **From**을 비워 두면 계정으로 전송되며, 또는 그 아래에 표시되는 계정 주소 중 하나를 클릭합니다. 목록에는 기본 주소와 Gmail 설정에서 구성한 **Send mail as** 별칭이 포함됩니다.
4. **To**, **Subject**, **Body**를 입력하고 필요에 따라 **Cc**, **Bcc**, **Attachments**도 입력합니다.

## 보낸 사람 주소

Gmail은 계정이 소유한 주소(기본 주소 또는 확인된 **Send mail as** 별칭)로만 보낼 수 있습니다. **From**에 다른 주소를 지정하면 Gmail이 조용히 기본 주소에서 보내는 대신 노드가 아무것도 보내기 전에 명확한 오류와 함께 실패합니다.

## 예제

Gmail Trigger(레이블 `supportGmail`)가 실행을 시작한 이메일에 회신합니다:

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

## 참고 사항

- Gmail은 첨부 파일을 포함하여 최대 35 MB의 메시지를 허용합니다.
- `message_id`와 `thread_id`는 보낸 이메일에 대한 Gmail의 ID로, 이후 노드에서 레이블을 지정하거나 조회하는 데 사용할 수 있습니다.
- 첨부 파일이 있는 실행은 Drive 파일이 저장된 클러스터의 main 인스턴스에서 실행됩니다. 첨부 파일이 없으면 모든 인스턴스에서 실행할 수 있습니다.
- 다른 메일 제공업체에는 [Send Email](./send-email-node.md)을 사용하십시오.

## 관련 항목

- [Gmail Trigger](./gmail-trigger-node.md): 새 Gmail 이메일로 워크플로우 시작
- [Outlook Send](./outlook-send-node.md): Outlook 및 Microsoft 365용 동일한 노드
- [Send Email](./send-email-node.md): 모든 SMTP 서버를 통해 전송
- [서드파티 연동](../reference/integrations.md#gmail-oauth2): Gmail credential 설정
- [자격 증명 공유](../reference/credentials-sharing.md#gmail-mailbox-access): Gmail credential 공유로 허용되는 항목
