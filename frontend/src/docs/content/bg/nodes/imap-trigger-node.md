# IMAP Trigger

**IMAP Trigger** node периодично проверява имейл кутия на фиксиран интервал и стартира workflow веднъж за всяко новооткрито съобщение. Това е trigger node с нулев вход, предназначен за автоматизация на входяща имейл кореспонденция като сортиране на заявки за поддръжка, наблюдение на споделени пощенски кутии и кутии за одобрения.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 0 |
| Изходи | 1 |
| Изход | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` удостоверение, съдържащо сървър, логин, пощенска кутия и SSL настройки |
| `pollIntervalMinutes` | Integer | Колко често Heym проверява пощенската кутия за нови имейли |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Запазва всеки прикачен файл в Heym Drive на собственика на workflow по време на изпълнението. Изключено по подразбиране |

## Ръководство за настройка

### 1. Създаване на `imap` удостоверение

1. Отидете на **Settings → Credentials → New Credential**
2. Изберете тип **IMAP Email Inbox**
3. Въведете:
   - **IMAP Host** (например `imap.gmail.com`)
   - **IMAP Port** (`993` за SSL/TLS при повечето доставчици)
   - **Username / Email**
   - **Password / App Password**
   - По избор **Mailbox** (по подразбиране: `INBOX`)
4. Оставете **Use SSL / TLS** включено, освен ако Вашият имейл сървър изрично не изисква IMAP без SSL
5. Запазете удостоверението

### 2. Добавяне на node към Вашия workflow

1. Плъзнете **IMAP Trigger** върху canvas
2. Изберете node, за да отворите панела Properties
3. Изберете Вашето `imap` удостоверение
4. Задайте **Poll Interval (Minutes)** с цяло число като `1`, `5` или `15`
5. Включете **Download attachments to Drive**, когато по-късен възел се нуждае от прикачените файлове, а не само от имената им

## Семантика на trigger

- Първата проверка установява базова линия на текущото съдържание на пощенската кутия и **не** възпроизвежда по-стари имейли.
- Следващите проверки задействат веднъж за всяко съобщение, чието IMAP UID е по-ново от запазения курсор.
- Ако `UIDVALIDITY` на пощенската кутия се промени, Heym нулира курсора и установява базова линия отново, за да избегне дублирано обработване.
- Насочването на trigger към друга пощенска кутия (credential, host, потребителско име или папка) установява нова базова линия, така че съществуващите съобщения в тази кутия не се изпълняват.
- Всеки нов имейл стартира отделно изпълнение на workflow с `trigger_source = "imap"`.

## Изходни полета

След като node се задейства, следващите nodes могат да достъпят:

| Израз | Описание |
|------------|-------------|
| `$nodeLabel.email` | Пълен анализиран payload на имейла |
| `$nodeLabel.email.subject` | Декодирана тема |
| `$nodeLabel.email.from` | Суров `From` header |
| `$nodeLabel.email.fromAddresses` | Анализиран списък с податели |
| `$nodeLabel.email.toAddresses` | Анализиран списък с получатели |
| `$nodeLabel.email.ccAddresses` | Анализиран CC списък |
| `$nodeLabel.email.replyToAddresses` | Анализиран reply-to списък |
| `$nodeLabel.email.text` | Тяло в plain-text |
| `$nodeLabel.email.html` | HTML тяло |
| `$nodeLabel.email.attachments` | Масив от метаданни за прикачени файлове (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Декодиран header обект |
| `$nodeLabel.email.uid` | IMAP UID за дедупликация или логване |
| `$nodeLabel.attachments` | Един елемент на прикачен файл, в реда на имейла (вижте по-долу) |
| `$nodeLabel.file_ids` | ID на файлове в Drive на запазените прикачени файлове; `[]`, когато превключвателят е изключен |
| `$nodeLabel.triggered_at` | ISO timestamp за изпълнението на workflow |

## Прикачени файлове в Heym Drive

С включен **Download attachments to Drive** всеки прикачен файл се запазва в [Drive](../tabs/drive-tab.md) на собственика на workflow, с IMAP Trigger като източник. Всеки елемент в `$nodeLabel.attachments` има:

| Поле | Описание |
|-------|-------------|
| `id` | ID на файл в Drive, или `null`, когато файлът не е запазен |
| `filename` | Име на прикачения файл |
| `content_type` | MIME тип, например `application/pdf` |
| `size_bytes` | Размер в байтове |
| `download_url` | Връзка за изтегляне от Drive, или `null`, когато файлът не е запазен |
| `skipped_reason` | `null` за запазен файл, иначе `too_large`, `too_many` или `unavailable` |

`$nodeLabel.file_ids` има същата форма като `file_ids` на възела Slack. Поставете ги в потребителско съобщение на възел [Agent](./agent-node.md) и агентът отваря файловете с файлов анализ, или ги предайте на възел [Converter](./converter-node.md) или [Drive](./drive-node.md).

Когато превключвателят е изключен, `$nodeLabel.attachments` съдържа същите метаданни като `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), така че изразите, които четат `attachments`, работят в двата режима. `email.attachments` никога не се променя.

**Ограничения:**

- Прикачен файл, по-голям от лимита за размер на файловете в Drive, се пропуска с `too_large`; останалите все пак се запазват.
- Запазват се най-много 10 прикачени файла на имейл. Останалите се изброяват с `too_many`.
- Heym извлича имейла отново при стартиране на изпълнението. Ако е бил изтрит или преместен, или пощата е била преизградена (`UIDVALIDITY` се е променил), нищо не се запазва и всеки елемент е `unavailable`. Изпълнението продължава с текста на имейла.
- Грешка в хранилището, например пълен диск, проваля стъпката и не оставя частични файлове.
- Имейлът остава непрочетен: Heym отваря пощата само за четене.
- Тези изпълнения остават на [главната инстанция](../reference/cluster.md), където се намират файловете в Drive.

## Примерен workflow

**Входящ имейл за поддръжка → обобщаване → маршрутизиране**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** етикет: `supportInbox`
- **LLM** потребителско съобщение: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Поща за фактури → прочитане на PDF → запис в журнал**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Етикет **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** включено
- Потребителско съобщение **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** вмъква един ред на фактура

## Бележки

- Много доставчици изискват **парола за приложение** за IMAP достъп вместо паролата на основния акаунт.
- Съдържанието на прикачените файлове никога не влиза във входа на workflow или историята на изпълненията; само метаданните. Включете **Download attachments to Drive**, за да работите със самите файлове.
- Вградените изображения с име на файл, като лого в подпис, се броят за прикачени файлове.
- Използвайте [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) или [DataTable](./datatable-node.md) по-надолу, за да маршрутизирате или записвате нови имейли.

## Свързани

- [Triggers](../reference/triggers.md) – Преглед на всички входни точки на workflow
- [Third-Party Integrations](../reference/integrations.md) – Настройка на IMAP удостоверение
- [Credentials Tab](../tabs/credentials-tab.md) – Добавяне и управление на `imap` удостоверения
- [Send Email](./send-email-node.md) – Отговор или препращане на входящи съобщения
