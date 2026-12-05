# Gmail Send

Вузол **Gmail Send** надсилає лист з облікового запису Gmail або Google Workspace через Gmail API, використовуючи ті самі облікові дані `gmail`, що й [Gmail Trigger](./gmail-trigger-node.md). Він має всі поля вузла [Надсилання електронної пошти](./send-email-node.md) (To, Cc, Bcc, Subject, Body і вкладення Drive), і для нього не потрібно налаштовувати App Password чи SMTP-сервер. Надісланий лист з'являється в пошті **Sent** облікового запису.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 1 |
| Виходи | 1 |
| Вихід | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані `gmail` (Google OAuth) |
| `fromAddress` | expression | Необов'язково. Одна з адрес **Send mail as** облікового запису. Порожнє значення надсилає від імені облікового запису, з іменем, яке показує Gmail |
| `to` | expression | Отримувач(і). Для кількох — через кому; ім'я в лапках, як-от `"Doe, John" <john@example.com>`, вважається однією адресою |
| `cc` | expression | Отримувач(і) копії |
| `bcc` | expression | Отримувач(і) прихованої копії. Приховані від інших отримувачів |
| `subject` | expression | Тема листа |
| `emailBody` | expression | Тіло листа. Тіло з HTML-тегами, як-от `<p>`, `<div>`, `<table>` або `<br>`, надсилається як HTML із текстовою альтернативою |
| `attachments` | expression | Ідентифікатори файлів [Drive](./drive-node.md), розділені комами, для прикріплення. Прикріпити можна лише файли, що належать власнику workflow або надані одній з його команд |

Порожні Subject або Body залишаються порожніми. Кожне текстове поле приймає вирази `$`, і кожне можна залишити [Вузлу Agent](./agent-node.md), коли вузол прикріплено як інструмент.

## Інструкція з налаштування

1. Створіть облікові дані `gmail`, як описано в [інструкції з налаштування Gmail Trigger](./gmail-trigger-node.md#setup-guide). Ті самі облікові дані читають і надсилають пошту: `gmail.modify` покриває обидві дії, тож облікові дані, які вже виконують Gmail Trigger, можуть надсилати без повторного підключення.
2. Перетягніть **Gmail Send** на canvas і виберіть ці облікові дані.
3. Залиште **From** порожнім, щоб надсилати від імені облікового запису, або натисніть одну з адрес облікового запису, показаних під ним. Список містить основну адресу та псевдоніми **Send mail as**, налаштовані в параметрах Gmail.
4. Заповніть **To**, **Subject** і **Body**, а за потреби — **Cc**, **Bcc** і **Attachments**.

## Адреса відправника

Gmail надсилає лише з адреси, якою володіє обліковий запис: основної адреси або підтвердженого псевдоніма **Send mail as**. Якщо **From** вказує будь-яку іншу адресу, вузол завершується зрозумілою помилкою до надсилання, замість того щоб Gmail тихо надіслав з основної адреси.

## Приклад

Дайте відповідь на лист, з якого Gmail Trigger із міткою `supportGmail` запустив виконання:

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

## Примітки

- Gmail приймає листи до 35 MB, включно з вкладеннями.
- `message_id` і `thread_id` — це ідентифікатори Gmail для надісланого листа, для наступного вузла, який додає мітку або шукає його.
- Виконання з вкладеннями виконується на головному екземплярі cluster, де зберігаються файли Drive. Без вкладень воно може виконуватися на будь-якому екземплярі.
- Використовуйте [Надсилання електронної пошти](./send-email-node.md) для інших поштових провайдерів.

## Пов'язане

- [Gmail Trigger](./gmail-trigger-node.md): запуск workflow на новий лист Gmail
- [Outlook Send](./outlook-send-node.md): той самий вузол для Outlook і Microsoft 365
- [Надсилання електронної пошти](./send-email-node.md): надсилання через будь-який SMTP-сервер
- [Сторонні інтеграції](../reference/integrations.md#gmail-oauth2): налаштування облікових даних Gmail
- [Спільний доступ до облікових даних](../reference/credentials-sharing.md#gmail-mailbox-access): що дозволяє спільний доступ до облікових даних Gmail
