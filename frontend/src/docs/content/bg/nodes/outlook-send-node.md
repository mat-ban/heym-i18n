# Outlook Send

**Outlook Send** node изпраща имейл от пощенска кутия Outlook.com или Microsoft 365 (служебна или училищна) чрез Microsoft Graph. Той разполага с всички полета на node [Изпращане на имейл](./send-email-node.md) (To, Cc, Bcc, Subject, Body и прикачени файлове от Drive) и използва същото удостоверение `outlook` като [Outlook Trigger](./outlook-trigger-node.md). Microsoft преустановява влизането с парола за SMTP, така че това е начинът да изпращате от пощенска кутия на Microsoft. Изпратеният имейл се появява в **Sent Items** на пощенската кутия.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 1 |
| Изходи | 1 |
| Изход | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `credentialId` | UUID | Удостоверение `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Незадължително. Друг адрес, от който да изпращате: псевдоним на акаунта или споделена пощенска кутия, от чието име може да изпраща. Празно изпраща от името на влезлия акаунт |
| `to` | expression | Получател(и). Разделени със запетая за няколко; име в кавички като `"Doe, John" <john@example.com>` се брои за един получател |
| `cc` | expression | Получател(и) в копие |
| `bcc` | expression | Скрити получател(и) в копие. Скрити от останалите получатели |
| `subject` | expression | Тема на имейла |
| `emailBody` | expression | Тяло на имейла. Тяло с HTML тагове като `<p>`, `<div>`, `<table>` или `<br>` се изпраща като HTML, всичко останало като текст |
| `attachments` | expression | Разделени със запетая ID-та на файлове от [Drive](./drive-node.md) за прикачване. Могат да бъдат прикачени само файлове, собственост на притежателя на workflow или споделени с един от неговите екипи |

Празно Subject или Body остава празно. Всяко текстово поле приема `$` изрази и всяко може да бъде оставено на [Agent](./agent-node.md), когато node е прикачен като инструмент.

## Ръководство за настройка

1. Създайте удостоверение `outlook`, както е описано в [настройката на Outlook Trigger](./outlook-trigger-node.md#setup-guide). Изпращането изисква делегираното разрешение на Microsoft Graph `Mail.Send` заедно с `Mail.ReadWrite`, `User.Read` и `offline_access`.
2. Плъзнете **Outlook Send** върху canvas и изберете удостоверението.
3. Оставете **From** празно, за да изпращате от името на акаунта, или въведете друг адрес. Собствените адреси на акаунта се показват под полето.
4. Попълнете **To**, **Subject** и **Body** и по желание **Cc**, **Bcc** и **Attachments**.

### Удостоверения, свързани преди Outlook Send

Удостоверение Outlook, свързано преди този node да съществува, е получило само `Mail.ReadWrite`, което не може да изпраща. Trigger-ите му продължават да работят. За да изпращате с него, добавете `Mail.Send` към API разрешенията на приложението, след което отворете удостоверението в **Credentials** и щракнете отново върху **Connect**. Дотогава node показва напомняне под удостоверението и изпълнението се проваля преди изпращането.

### Exchange Server (on-premises)

Удостоверение `outlook`, което влиза в собствения Exchange Server на организацията, изпраща чрез Exchange Web Services и пази копие в Sent Items. Не са включени разрешение `Mail.Send` или повторно свързване; вижте [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises).

## Адрес на подателя

Exchange решава кой от кой адрес може да изпраща. Изпращането от псевдоним работи, когато организацията го позволява, а изпращането от споделена пощенска кутия изисква разрешение **Send As** върху тази пощенска кутия. Когато Microsoft откаже адреса From, node се проваля с причината, дадена от Microsoft.

## Пример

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

## Бележки

- Големите прикачени файлове (3 MB и повече) се качват на части, така че съобщението може да бъде толкова голямо, колкото позволява пощенската кутия (35 MB по подразбиране в Microsoft 365).
- Изпълнение с прикачени файлове работи на main instance на cluster, където се съхраняват файловете от Drive. Без прикачени файлове може да работи на всеки instance.
- Използвайте [Изпращане на имейл](./send-email-node.md) за други доставчици на имейл.

## Свързани

- [Outlook Trigger](./outlook-trigger-node.md): стартиране на workflow при нов имейл в Outlook
- [Gmail Send](./gmail-send-node.md): същият node за Gmail
- [Изпращане на имейл](./send-email-node.md): изпращане чрез всеки SMTP сървър
- [Интеграции с трети страни](../reference/integrations.md#outlook-mail-oauth2): настройка на удостоверение Outlook
- [Споделяне на удостоверения](../reference/credentials-sharing.md#outlook-mailbox-access): какво позволява споделянето на удостоверение Outlook
