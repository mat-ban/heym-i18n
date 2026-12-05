# Outlook Send

Вузол **Outlook Send** надсилає лист із поштової скриньки Outlook.com або Microsoft 365 (робочої чи навчальної) через Microsoft Graph. Він має всі поля вузла [Надсилання електронної пошти](./send-email-node.md) (To, Cc, Bcc, Subject, Body і вкладення Drive) і використовує ті самі облікові дані `outlook`, що й [Outlook Trigger](./outlook-trigger-node.md). Microsoft припиняє підтримку входу з паролем для SMTP, тож це спосіб надсилати з поштової скриньки Microsoft. Надісланий лист з'являється в **Sent Items** скриньки.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 1 |
| Виходи | 1 |
| Вихід | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Необов'язково. Інша адреса для надсилання: псевдонім облікового запису або спільна поштова скринька, від імені якої він може надсилати. Порожнє значення надсилає від імені облікового запису, у який Ви увійшли |
| `to` | expression | Отримувач(і). Для кількох — через кому; ім'я в лапках, як-от `"Doe, John" <john@example.com>`, вважається однією адресою |
| `cc` | expression | Отримувач(і) копії |
| `bcc` | expression | Отримувач(і) прихованої копії. Приховані від інших отримувачів |
| `subject` | expression | Тема листа |
| `emailBody` | expression | Тіло листа. Тіло з HTML-тегами, як-от `<p>`, `<div>`, `<table>` або `<br>`, надсилається як HTML, усе інше — як текст |
| `attachments` | expression | Ідентифікатори файлів [Drive](./drive-node.md), розділені комами, для прикріплення. Прикріпити можна лише файли, що належать власнику workflow або надані одній з його команд |

Порожні Subject або Body залишаються порожніми. Кожне текстове поле приймає вирази `$`, і кожне можна залишити [Вузлу Agent](./agent-node.md), коли вузол прикріплено як інструмент.

## Інструкція з налаштування

1. Створіть облікові дані `outlook`, як описано в [інструкції з налаштування Outlook Trigger](./outlook-trigger-node.md#setup-guide). Для надсилання потрібен делегований дозвіл Microsoft Graph `Mail.Send` разом із `Mail.ReadWrite`, `User.Read` і `offline_access`.
2. Перетягніть **Outlook Send** на canvas і виберіть ці облікові дані.
3. Залиште **From** порожнім, щоб надсилати від імені облікового запису, або введіть іншу адресу. Власні адреси облікового запису показано під полем.
4. Заповніть **To**, **Subject** і **Body**, а за потреби — **Cc**, **Bcc** і **Attachments**.

### Облікові дані, підключені до появи Outlook Send

Облікові дані Outlook, підключені до появи цього вузла, отримали лише `Mail.ReadWrite`, чого недостатньо для надсилання. Їхні trigger продовжують працювати. Щоб надсилати з ними, додайте `Mail.Send` до дозволів API застосунку, потім відкрийте облікові дані в **Credentials** і знову натисніть **Connect**. До того часу вузол показує нагадування під обліковими даними, а виконання завершується помилкою до надсилання.

### Exchange Server (on-premises)

Облікові дані `outlook`, які входять до власного Exchange Server організації, надсилають через Exchange Web Services і зберігають копію в Sent Items. Дозвіл `Mail.Send` або повторне підключення не потрібні; див. [вхід до Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Адреса відправника

Exchange вирішує, хто може надсилати від імені якої адреси. Надсилання з псевдоніма працює, коли це дозволяє організація, а для надсилання зі спільної поштової скриньки потрібен дозвіл **Send As** на цій скриньці. Коли Microsoft відхиляє адресу From, вузол завершується помилкою з причиною від Microsoft.

## Приклад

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

## Примітки

- Великі вкладення (3 MB і більше) завантажуються частинами, тож лист може бути таким великим, як дозволяє поштова скринька (типово 35 MB у Microsoft 365).
- Виконання з вкладеннями виконується на головному екземплярі cluster, де зберігаються файли Drive. Без вкладень воно може виконуватися на будь-якому екземплярі.
- Використовуйте [Надсилання електронної пошти](./send-email-node.md) для інших поштових провайдерів.

## Пов'язане

- [Outlook Trigger](./outlook-trigger-node.md): запуск workflow на новий лист Outlook
- [Gmail Send](./gmail-send-node.md): той самий вузол для Gmail
- [Надсилання електронної пошти](./send-email-node.md): надсилання через будь-який SMTP-сервер
- [Сторонні інтеграції](../reference/integrations.md#outlook-mail-oauth2): налаштування облікових даних Outlook
- [Спільний доступ до облікових даних](../reference/credentials-sharing.md#outlook-mailbox-access): що дозволяє спільний доступ до облікових даних Outlook
