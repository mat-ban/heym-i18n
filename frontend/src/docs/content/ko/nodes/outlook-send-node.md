# Outlook Send

**Outlook Send** 노드는 Outlook.com 또는 Microsoft 365(회사 또는 학교) 메일함에서 Microsoft Graph를 통해 이메일을 보냅니다. [Send Email](./send-email-node.md) 노드의 모든 필드(To, Cc, Bcc, Subject, Body, Drive 첨부 파일)를 갖추고 있으며 [Outlook Trigger](./outlook-trigger-node.md)와 동일한 `outlook` credential을 사용합니다. Microsoft는 SMTP의 비밀번호 로그인을 중단하고 있으므로 Microsoft 메일함에서 보내려면 이 방법을 사용해야 합니다. 보낸 이메일은 메일함의 **Sent Items**에 표시됩니다.

## 개요

| 속성 | 값 |
|----------|-------|
| 입력 | 1 |
| 출력 | 1 |
| 출력 | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## 파라미터

| 파라미터 | 타입 | 설명 |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` credential(Microsoft OAuth) |
| `fromAddress` | expression | 선택 사항. 보낼 때 사용할 다른 주소: 계정의 별칭 또는 해당 계정이 대신 보낼 수 있는 공유 메일함. 비워 두면 로그인한 계정으로 전송됩니다 |
| `to` | expression | 수신자. 여러 명인 경우 쉼표로 구분하며, `"Doe, John" <john@example.com>`처럼 따옴표로 묶인 이름은 한 명으로 간주됩니다 |
| `cc` | expression | 참조(CC) 수신자 |
| `bcc` | expression | 숨은 참조(BCC) 수신자. 다른 수신자에게 표시되지 않습니다 |
| `subject` | expression | 이메일 제목 |
| `emailBody` | expression | 이메일 본문. `<p>`, `<div>`, `<table>`, `<br>`과 같은 HTML 태그가 포함된 본문은 HTML로 전송되고, 그 외에는 텍스트로 전송됩니다 |
| `attachments` | expression | 첨부할 [Drive](./drive-node.md) 파일 ID를 쉼표로 구분하여 지정합니다. 워크플로우 소유자가 소유하거나 소유자의 팀 중 하나와 공유된 파일만 첨부할 수 있습니다 |

제목이나 본문을 비워 두면 빈 상태로 전송됩니다. 모든 텍스트 필드는 `$` 표현식을 지원하며, 노드가 도구로 연결된 경우 각 필드를 [Agent](./agent-node.md)에 맡길 수 있습니다.

## 설정 가이드

1. [Outlook Trigger 설정](./outlook-trigger-node.md#setup-guide)의 지침에 따라 `outlook` credential을 만듭니다. 보내려면 Microsoft Graph의 위임된 권한 `Mail.Send`가 `Mail.ReadWrite`, `User.Read`, `offline_access`와 함께 필요합니다.
2. **Outlook Send**를 캔버스로 드래그하고 credential을 선택합니다.
3. **From**을 비워 두면 계정으로 전송되며, 또는 다른 주소를 입력합니다. 계정 자체의 주소는 필드 아래에 표시됩니다.
4. **To**, **Subject**, **Body**를 입력하고 필요에 따라 **Cc**, **Bcc**, **Attachments**도 입력합니다.

### Outlook Send 이전에 연결된 Credential

이 노드가 존재하기 전에 연결된 Outlook credential에는 `Mail.ReadWrite`만 부여되어 있어 보낼 수 없습니다. 해당 Trigger는 계속 작동합니다. 이를 사용하여 보내려면 앱의 API 권한에 `Mail.Send`를 추가한 다음 **Credentials**에서 credential을 열고 **연결**을 다시 클릭합니다. 그때까지 노드는 credential 아래에 알림을 표시하고 실행은 보내기 전에 실패합니다.

### Exchange Server(온프레미스)

조직의 자체 Exchange Server에 로그인하는 `outlook` credential은 Exchange Web Services를 통해 보내며 Sent Items에 사본을 보관합니다. `Mail.Send` 권한이나 재연결은 필요하지 않습니다. [Exchange Server 로그인](../reference/integrations.md#exchange-server-on-premises)을 참조하십시오.

## 보낸 사람 주소

Exchange가 누가 어떤 주소로 보낼 수 있는지 결정합니다. 조직이 허용하는 경우 별칭에서 보낼 수 있으며, 공유 메일함에서 보내려면 해당 메일함에 대한 **Send As** 권한이 필요합니다. Microsoft가 From 주소를 거부하면 노드는 Microsoft가 제공한 이유와 함께 실패합니다.

## 예제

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

## 참고 사항

- 큰 첨부 파일(3 MB 이상)은 분할 업로드되므로 메시지는 메일함이 허용하는 최대 크기(Microsoft 365에서는 기본 35 MB)까지 커질 수 있습니다.
- 첨부 파일이 있는 실행은 Drive 파일이 저장된 클러스터의 main 인스턴스에서 실행됩니다. 첨부 파일이 없으면 모든 인스턴스에서 실행할 수 있습니다.
- 다른 메일 제공업체에는 [Send Email](./send-email-node.md)을 사용하십시오.

## 관련 항목

- [Outlook Trigger](./outlook-trigger-node.md): 새 Outlook 이메일로 워크플로우 시작
- [Gmail Send](./gmail-send-node.md): Gmail용 동일한 노드
- [Send Email](./send-email-node.md): 모든 SMTP 서버를 통해 전송
- [서드파티 연동](../reference/integrations.md#outlook-mail-oauth2): Outlook credential 설정
- [자격 증명 공유](../reference/credentials-sharing.md#outlook-mailbox-access): Outlook credential 공유로 허용되는 항목
