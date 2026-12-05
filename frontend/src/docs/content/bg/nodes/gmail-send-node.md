# Gmail Send

**Gmail Send** node изпраща имейл от акаунт в Gmail или Google Workspace чрез Gmail API, със същото удостоверение `gmail` като [Gmail Trigger](./gmail-trigger-node.md). Той разполага с всички полета на node [Изпращане на имейл](./send-email-node.md) (To, Cc, Bcc, Subject, Body и прикачени файлове от Drive) и не е необходимо да се настройва App Password или SMTP сървър. Изпратеният имейл се появява в **Sent** на акаунта.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 1 |
| Изходи | 1 |
| Изход | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `credentialId` | UUID | Удостоверение `gmail` (Google OAuth) |
| `fromAddress` | expression | Незадължително. Един от адресите **Send mail as** на акаунта. Празно изпраща от името на акаунта, с името, което Gmail показва за него |
| `to` | expression | Получател(и). Разделени със запетая за няколко; име в кавички като `"Doe, John" <john@example.com>` се брои за един получател |
| `cc` | expression | Получател(и) в копие |
| `bcc` | expression | Скрити получател(и) в копие. Скрити от останалите получатели |
| `subject` | expression | Тема на имейла |
| `emailBody` | expression | Тяло на имейла. Тяло с HTML тагове като `<p>`, `<div>`, `<table>` или `<br>` се изпраща като HTML с алтернатива в plain-text |
| `attachments` | expression | Разделени със запетая ID-та на файлове от [Drive](./drive-node.md) за прикачване. Могат да бъдат прикачени само файлове, собственост на притежателя на workflow или споделени с един от неговите екипи |

Празно Subject или Body остава празно. Всяко текстово поле приема `$` изрази и всяко може да бъде оставено на [Agent](./agent-node.md), когато node е прикачен като инструмент.

## Ръководство за настройка

1. Създайте удостоверение `gmail`, както е описано в [настройката на Gmail Trigger](./gmail-trigger-node.md#setup-guide). Същото удостоверение чете и изпраща имейли: `gmail.modify` покрива и двете, така че удостоверение, което вече изпълнява Gmail Trigger, може да изпраща без повторно свързване.
2. Плъзнете **Gmail Send** върху canvas и изберете удостоверението.
3. Оставете **From** празно, за да изпращате от името на акаунта, или щракнете върху един от адресите на акаунта, показани под него. Списъкът съдържа основния адрес и псевдонимите **Send mail as**, настроени в настройките на Gmail.
4. Попълнете **To**, **Subject** и **Body** и по желание **Cc**, **Bcc** и **Attachments**.

## Адрес на подателя

Gmail изпраща само от адрес, който акаунтът притежава: своя основен адрес или проверен псевдоним **Send mail as**. Когато **From** посочва друг адрес, node се проваля с ясна грешка, преди да бъде изпратено нещо, вместо Gmail тихо да изпрати от основния адрес.

## Пример

Отговорете на имейл, с който Gmail Trigger с етикет `supportGmail` е стартирал изпълнението:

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

## Бележки

- Gmail приема съобщения до 35 MB, включително прикачените файлове.
- `message_id` и `thread_id` са ID-тата на Gmail за изпратения имейл, за следващ node, който го етикетира или търси.
- Изпълнение с прикачени файлове работи на main instance на cluster, където се съхраняват файловете от Drive. Без прикачени файлове може да работи на всеки instance.
- Използвайте [Изпращане на имейл](./send-email-node.md) за други доставчици на имейл.

## Свързани

- [Gmail Trigger](./gmail-trigger-node.md): стартиране на workflow при нов имейл в Gmail
- [Outlook Send](./outlook-send-node.md): същият node за Outlook и Microsoft 365
- [Изпращане на имейл](./send-email-node.md): изпращане чрез всеки SMTP сървър
- [Интеграции с трети страни](../reference/integrations.md#gmail-oauth2): настройка на удостоверение Gmail
- [Споделяне на удостоверения](../reference/credentials-sharing.md#gmail-mailbox-access): какво позволява споделянето на удостоверение Gmail
