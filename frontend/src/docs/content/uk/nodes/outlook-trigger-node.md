# Outlook Trigger

Вузол **Outlook Trigger** стежить за поштовою скринькою Outlook.com або Microsoft 365 (робочою чи навчальною) через Microsoft Graph і запускає workflow один раз для кожного нового листа. Він робить усе, що робить [IMAP Trigger](./imap-trigger-node.md), з тим самим виходом `email`, і додає те, що має Outlook: вхідні Focused і Other, папки пошти, листи з позначкою, псевдоніми та дію, яку Heym виконує з листом після запуску його виконання, наприклад позначає його прочитаним.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 0 |
| Виходи | 1 |
| Вихід | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Як часто Heym перевіряє поштову скриньку. Мінімум і типове значення `1` |
| `outlookMailbox` | String | Яка пошта запускає виконання. Див. [Поштові скриньки](#mailboxes). Типово `inbox` |
| `outlookFolderId` | String | ID папки пошти, коли `outlookMailbox` має значення `folder`. `outlookFolderName` зберігає її шлях, наприклад `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Лише листи з позначкою в поштовій скриньці запускають виконання. Див. [Листи з позначкою](#flagged-email). Типово вимкнено |
| `outlookAliases` | String[] | Лише листи, надіслані або доставлені на одну з цих адрес, запускають виконання. Порожньо означає будь-яку адресу |
| `outlookAfterAction` | String | Що Heym робить з листом після запуску його виконання. Див. [Після запуску виконання](#after-the-run-starts). Типово `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Зберігає кожне вкладення в Heym Drive власника workflow під час виконання. Типово вимкнено |

Ці поля містять звичайні значення, а не вирази: опитувач читає їх до того, як існує будь-яке виконання.

## Інструкція з налаштування

### 1. Створення облікових даних `outlook`

1. У [Microsoft Entra admin center](https://entra.microsoft.com) відкрийте **App registrations → New registration**. У **Supported account types** виберіть облікові записи, які мають підключатися: будь-яку організацію та особисті облікові записи Microsoft або лише Вашу організацію.
2. Додайте redirect URI **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Для локальної розробки використовуйте origin Heym у своєму браузері з тим самим шляхом.
3. У **API permissions** додайте делеговані дозволи Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` і `offline_access`. Якщо Ваша організація не дозволяє користувачам надавати згоду застосункам, адміністратор натискає **Grant admin consent**.
4. У **Certificates & secrets** створіть client secret і скопіюйте його **Value**.
5. Відкрийте **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, введіть назву, **Application (client) ID**, client secret і **Tenant**, потім натисніть **Connect** і увійдіть з поштовою скринькою, за якою хочете стежити.

| Tenant | Хто може підключитися |
|--------|-----------------|
| `common` (типово) | Робочі, навчальні та особисті облікові записи Microsoft |
| `organizations` | Будь-який робочий або навчальний обліковий запис |
| `consumers` | Лише облікові записи Outlook.com, Hotmail і Live |
| ID tenant або домен, як-от `contoso.com` | Облікові записи цієї однієї організації |

Токени шифруються в сховищі та оновлюються автоматично. `Mail.ReadWrite` дозволяє Heym читати пошту, позначати її прочитаною та переміщати між папками, а `Mail.Send` дозволяє [Outlook Send](./outlook-send-node.md) надсилати зі скриньки. Heym ніколи не видаляє пошту остаточно. Після підключення облікові дані показують підключену адресу.

### 2. Додавання вузла до workflow

1. Перетягніть **Outlook Trigger** на canvas і виберіть свої облікові дані `outlook`.
2. Виберіть **Mailbox**. Для **A folder…** виберіть одну з папок облікового запису зі списку; вкладені папки показують свій шлях.
3. Увімкніть **Flagged email only**, щоб виконання запускалися лише для листів, які Ви позначили.
4. За бажанням перелічіть адреси в **Only email sent to**. Власні адреси облікового запису (основна та її псевдоніми) з'являються як чипи, на які можна натиснути.
5. Виберіть, що відбувається **After the run starts**, і увімкніть **Download attachments to Drive**, коли наступному вузлу потрібні файли.

### Exchange Server (on-premises)

Для організації, яка використовує власний Exchange Server замість Microsoft 365, виберіть **Sign in with → Exchange Server (on-premises)** в облікових даних `outlook` і введіть електронну адресу та пароль Windows; ім'я користувача (порожнє входить з електронною адресою) і сервер необов'язкові. Heym читає скриньку через Exchange Web Services; див. [вхід до Exchange Server](../reference/integrations.md#exchange-server-on-premises). Працює кожна скринька, крім **Focused** і **Other**, яких Exchange Server не має. Якщо Exchange відхиляє пароль, trigger припиняє опитування, доки облікові дані не буде оновлено.

## Поштові скриньки

| `outlookMailbox` | Запускає виконання для |
|------------------|------------------|
| `inbox` | Кожного листа, отриманого у вхідних |
| `focused` | Листів у вхідних у **Focused** |
| `other` | Листів у вхідних у **Other** |
| `important` | Листів, позначених високою важливістю, у будь-якій папці, що отримує пошту |
| `sent` | Листів, які надсилає обліковий запис (Sent Items) |
| `all` | Усієї отриманої пошти, включно з архівованою та розкладеною по папках. Sent Items, Drafts, Deleted Items, Junk Email і Outbox не враховуються |
| `folder` | Листів у вибраній папці, наприклад у тій, куди правило Outlook складає пошту |

Виконання запускається, коли лист надходить до поштової скриньки. Пошта, яку правило Outlook складає в папку, зараховується до цієї папки. Ручне переміщення старішого листа до папки не запускає виконання; увімкніть **Flagged email only**, коли хочете самі вибирати старіші листи.

## Листи з позначкою

Коли **Flagged email only** (`outlookFlaggedOnly`) увімкнено, лише листи з позначкою у вибраній поштовій скриньці запускають виконання:

- Позначення листа запускає його виконання під час наступного опитування, незалежно від віку листа.
- Лист, який надходить уже з позначкою (наприклад, через правило), також запускає виконання.
- Листи, позначені до ввімкнення trigger, не запускають виконань.
- Зняття позначки й повторне позначення запускають ще одне виконання. Позначення прапорця як завершеного вважається зняттям позначки.

Це поєднується з кожною поштовою скринькою: **Inbox** разом із **Flagged email only** реагує на позначки у вхідних, **All mail** — на позначки будь-де. Trigger відстежує до 1 000 листів із позначкою на поштову скриньку.

## Псевдоніми

Коли адреси вказано в **Only email sent to** (`outlookAliases`), лист запускає виконання, лише якщо одна з них є серед його адрес `To`, `Cc`, `Delivered-To`, `X-Original-To` або `X-Forwarded-To`. Зіставлення не враховує регістр.

Використовуйте це для:

- псевдоніма Microsoft 365 (додаткової адреси скриньки), як-от `sales@contoso.com`,
- адреси з плюсом, як-от `me+invoices@contoso.com`. Адреса з плюсом відповідає лише собі.

## Після запуску виконання

| `outlookAfterAction` | Ефект в Outlook |
|----------------------|-------------------|
| `none` | Нічого. Лист залишається як є (типово) |
| `markRead` | Позначає лист як прочитаний |
| `archive` | Переміщає його до папки Archive |
| `markReadAndArchive` | Обидві дії |
| `delete` | Переміщає його до Deleted Items, де він залишається відновлюваним |

Heym застосовує дію після запуску виконання листа, незалежно від результату виконання, також коли виконання очікує на людський перегляд або виконується на іншому [екземплярі](../reference/cluster.md). Якщо виконання взагалі не вдалося запустити, лист залишається без змін. Дія, яку Outlook відхиляє (наприклад, **Archive** у скриньці без папки Archive), записується в журнал, і наступний лист усе одно обробляється. Heym ніколи не видаляє пошту остаточно.

## Семантика trigger

- Перше опитування фіксує поточний стан поштової скриньки і **не** відтворює старі листи.
- Кожен новий лист запускає окреме виконання з `trigger_source = "outlook"`, щонайбільше один раз, також на інсталяціях із кількома воркерами та екземплярами.
- Лист, який з'являється в поштовій скриньці до 10 хвилин після отримання, усе одно запускає своє виконання.
- Одне опитування обробляє щонайбільше 50 листів; решта обробляються під час наступного опитування.
- Зміна облікового запису, поштової скриньки, папки або **Flagged email only** знову фіксує стан скриньки, не запускаючи виконань.
- Вимкнення й повторне ввімкнення trigger починається з поштової скриньки в її поточному стані.

## Вихідні поля

Payload `email` має ті самі поля, що й [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), без IMAP `uid`, плюс:

| Вираз | Опис |
|------------|-------------|
| `$nodeLabel.email.id` | ID повідомлення Outlook (залишається незмінним, коли лист переміщується між папками) |
| `$nodeLabel.email.conversationId` | ID розмови Outlook |
| `$nodeLabel.email.folderId` | ID папки, у якій перебуває лист |
| `$nodeLabel.email.categories` | Категорії Outlook листа, наприклад `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` або `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` або `other` |
| `$nodeLabel.email.flagged` | Чи має лист позначку |
| `$nodeLabel.email.isRead` | Чи був лист прочитаним, коли його побачило опитування |
| `$nodeLabel.email.webLink` | Посилання, що відкриває лист в Outlook у вебі |
| `$nodeLabel.email.snippet` | Короткий попередній перегляд тіла від Outlook |
| `$nodeLabel.attachments` | Один елемент на вкладення, у порядку листа |
| `$nodeLabel.file_ids` | ID файлів Drive збережених вкладень; `[]`, коли перемикач вимкнено |
| `$nodeLabel.triggered_at` | Мітка часу ISO для виконання workflow |

## Вкладення в Heym Drive

**Download attachments to Drive** працює як в [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): ті самі поля елемента `attachments` і значення `skipped_reason`, щонайбільше 10 вкладень на лист, кожне в межах ліміту розміру файлу Drive. Heym повторно отримує лист за його ID Outlook під час виконання, тож лист, переміщений до Archive або Deleted Items дією після виконання, усе ще можна прочитати. Ці виконання залишаються на [головному екземплярі](../reference/cluster.md), де зберігаються файли Drive.

## Приклади workflow

**Вхідні Focused → підсумувати → позначити прочитаним**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** мітка `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** повідомлення користувача: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Позначити лист → створити задачу для подальшої роботи**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** мітка `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** увімкнено
- **Agent** повідомлення користувача: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Папка рахунків → прочитати PDF → архівувати**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** мітка `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** повідомлення користувача: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Примітки

- Використовуйте [Gmail Trigger](./gmail-trigger-node.md) для Gmail і [IMAP Trigger](./imap-trigger-node.md) для інших поштових провайдерів. Microsoft 365 більше не приймає паролі через IMAP, тож для скриньок Outlook віддавайте перевагу цьому вузлу.
- Trigger читає власну поштову скриньку користувача, який увійшов.
- Вміст вкладень ніколи не потрапляє до входу workflow чи історії виконань; туди потрапляють лише метадані.
- Workflow, який стежить за `sent` і також надсилає пошту через той самий обліковий запис, запускає сам себе. Спершу відфільтруйте за отримувачем або темою.

## Пов'язане

- [Triggers](../reference/triggers.md): кожна точка входу workflow
- [Сторонні інтеграції](../reference/integrations.md#outlook-mail-oauth2): налаштування облікових даних Outlook
- [Спільний доступ до облікових даних](../reference/credentials-sharing.md#outlook-mailbox-access): що дозволяє спільний доступ до облікових даних Outlook
- [Outlook Send](./outlook-send-node.md): відповідь з тієї самої поштової скриньки Outlook
- [Надсилання електронної пошти](./send-email-node.md): відповідь або пересилання вхідного листа через SMTP
