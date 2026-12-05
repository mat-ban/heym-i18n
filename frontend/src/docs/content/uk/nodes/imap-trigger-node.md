# IMAP Trigger

Вузол **IMAP Trigger** періодично опитує поштову скриньку із фіксованим інтервалом і запускає workflow один раз для кожного нововиявленого повідомлення. Це trigger-вузол із нульовим входом, призначений для автоматизації вхідної електронної пошти, як-от сортування звернень до підтримки, моніторинг спільних поштових скриньок і скриньок для затверджень.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 0 |
| Виходи | 1 |
| Вихід | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані `imap`, що містять сервер, логін, поштову скриньку та налаштування SSL |
| `pollIntervalMinutes` | Integer | Як часто Heym перевіряє поштову скриньку на наявність нових листів |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Під час виконання зберігає кожен вкладений файл у Heym Drive власника workflow. Типово вимкнено |

## Інструкція з налаштування

### 1. Створення облікових даних `imap`

1. Перейдіть до **Settings → Credentials → New Credential**
2. Виберіть тип **IMAP Email Inbox**
3. Введіть:
   - **IMAP Host** (наприклад, `imap.gmail.com`)
   - **IMAP Port** (`993` для SSL/TLS у більшості провайдерів)
   - **Username / Email**
   - **Password / App Password**
   - Необов'язково **Mailbox** (типово: `INBOX`)
4. Залиште **Use SSL / TLS** увімкненим, якщо Ваш поштовий сервер явно не вимагає IMAP без SSL
5. Збережіть облікові дані

### 2. Додавання вузла до workflow

1. Перетягніть **IMAP Trigger** на canvas
2. Виберіть вузол, щоб відкрити панель властивостей
3. Виберіть свої облікові дані `imap`
4. Встановіть **Poll Interval (Minutes)** цілим значенням, наприклад `1`, `5` або `15`
5. Увімкніть **Download attachments to Drive**, коли наступному вузлу потрібні самі вкладені файли, а не лише їхні назви

## Семантика trigger

- Перше опитування встановлює базовий рівень поточного вмісту поштової скриньки та **не** відтворює старі листи.
- Наступні опитування запускають trigger один раз для кожного повідомлення, чий IMAP UID новіший за збережений курсор.
- Якщо `UIDVALIDITY` поштової скриньки змінюється, Heym скидає курсор і знову встановлює базовий рівень, щоб уникнути повторної обробки.
- Спрямування trigger на іншу поштову скриньку (credential, host, ім'я користувача або папка) встановлює нову базову лінію, тож наявні повідомлення в цій скриньці не виконуються.
- Кожен новий лист запускає окреме виконання workflow з `trigger_source = "imap"`.

## Вихідні поля

Після спрацювання вузла наступні вузли можуть отримати доступ до:

| Вираз | Опис |
|------------|-------------|
| `$nodeLabel.email` | Повний розібраний payload листа |
| `$nodeLabel.email.subject` | Декодована тема |
| `$nodeLabel.email.from` | Необроблений заголовок `From` |
| `$nodeLabel.email.fromAddresses` | Розібраний список відправників |
| `$nodeLabel.email.toAddresses` | Розібраний список одержувачів |
| `$nodeLabel.email.ccAddresses` | Розібраний список CC |
| `$nodeLabel.email.replyToAddresses` | Розібраний список reply-to |
| `$nodeLabel.email.text` | Тіло у форматі plain-text |
| `$nodeLabel.email.html` | Тіло у форматі HTML |
| `$nodeLabel.email.attachments` | Масив метаданих вкладень (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Декодований об'єкт заголовків |
| `$nodeLabel.email.uid` | IMAP UID для дедуплікації або журналювання |
| `$nodeLabel.attachments` | Один елемент на вкладений файл, у порядку електронного листа (див. нижче) |
| `$nodeLabel.file_ids` | ID файлів Drive збережених вкладень; `[]`, коли перемикач вимкнено |
| `$nodeLabel.triggered_at` | Мітка часу ISO для виконання workflow |

## Вкладення в Heym Drive

Коли **Download attachments to Drive** увімкнено, кожне вкладення зберігається в [Drive](../tabs/drive-tab.md) власника workflow із зазначенням IMAP Trigger як джерела. Кожен елемент у `$nodeLabel.attachments` має:

| Поле | Опис |
|-------|-------------|
| `id` | ID файлу Drive або `null`, якщо файл не збережено |
| `filename` | Назва файлу вкладення |
| `content_type` | Тип MIME, наприклад `application/pdf` |
| `size_bytes` | Розмір у байтах |
| `download_url` | Посилання для завантаження з Drive або `null`, якщо файл не збережено |
| `skipped_reason` | `null` для збереженого файлу, інакше `too_large`, `too_many` або `unavailable` |

`$nodeLabel.file_ids` має ту саму форму, що й `file_ids` вузла Slack. Додайте їх до повідомлення користувача вузла [Agent](./agent-node.md), і агент відкриє файли за допомогою аналізу файлів, або передайте їх вузлу [Converter](./converter-node.md) чи [Drive](./drive-node.md).

Коли перемикач вимкнено, `$nodeLabel.attachments` містить ті самі метадані, що й `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), тому вирази, які читають `attachments`, працюють в обох режимах. `email.attachments` ніколи не змінюється.

**Обмеження:**

- Вкладення, більше за ліміт розміру файлів Drive, пропускається з `too_large`; решта все одно зберігається.
- Для одного листа зберігається щонайбільше 10 вкладень. Решта перелічується з `too_many`.
- Heym повторно отримує лист на початку виконання. Якщо його видалено чи переміщено або поштову скриньку перебудовано (`UIDVALIDITY` змінився), нічого не зберігається, і кожен елемент має значення `unavailable`. Виконання продовжується з текстом листа.
- Помилка сховища, наприклад заповнений диск, спричиняє збій кроку та не залишає часткових файлів.
- Лист залишається непрочитаним: Heym відкриває поштову скриньку лише для читання.
- Ці виконання залишаються на [головному екземплярі](../reference/cluster.md), де зберігаються файли Drive.

## Приклад workflow

**Вхідний лист до підтримки → підсумувати → маршрутизувати**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Мітка **IMAP Trigger**: `supportInbox`
- Повідомлення користувача **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Поштова скринька рахунків → читання PDF → запис**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Мітка **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** увімкнено
- Повідомлення користувача **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** вставляє один рядок на рахунок

## Примітки

- Багато постачальників послуг вимагають **пароль застосунку** для доступу через IMAP замість пароля основного облікового запису.
- Вміст вкладень ніколи не потрапляє до вхідних даних workflow чи історії виконань; лише метадані. Увімкніть **Download attachments to Drive**, щоб працювати з самими файлами.
- Вбудовані зображення з назвою файлу, як-от логотип у підписі, вважаються вкладеннями.
- Використовуйте [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) або [DataTable](./datatable-node.md) далі в потоці для маршрутизації чи запису нових листів.

## Пов'язане

- [Triggers](../reference/triggers.md) – Огляд усіх точок входу workflow
- [Third-Party Integrations](../reference/integrations.md) – Налаштування облікових даних IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Додавання та керування обліковими даними `imap`
- [Send Email](./send-email-node.md) – Відповідь або пересилання вхідних повідомлень
