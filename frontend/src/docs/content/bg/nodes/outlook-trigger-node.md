# Outlook Trigger

**Outlook Trigger** node наблюдава пощенска кутия Outlook.com или Microsoft 365 (служебна или училищна) чрез Microsoft Graph и стартира workflow веднъж за всеки нов имейл. Той прави всичко, което прави [IMAP Trigger](./imap-trigger-node.md), със същия изход `email`, и добавя това, което има Outlook: входящата поща Focused и Other, папките за имейли, имейлите с флаг, псевдонимите и действие, което Heym извършва върху имейла, след като изпълнението му стартира, например маркиране като прочетено.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 0 |
| Изходи | 1 |
| Изход | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `credentialId` | UUID | Удостоверение `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Колко често Heym проверява пощенската кутия. Минимум и по подразбиране `1` |
| `outlookMailbox` | String | Кои имейли стартират изпълнение. Вижте [Пощенски кутии](#mailboxes). По подразбиране `inbox` |
| `outlookFolderId` | String | ID на папка за имейли, когато `outlookMailbox` е `folder`. `outlookFolderName` запазва пътя ѝ, например `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Само имейли с флаг в пощенската кутия стартират изпълнение. Вижте [Имейли с флаг](#flagged-email). Изключено по подразбиране |
| `outlookAliases` | String[] | Само имейли, изпратени или доставени до един от тези адреси, стартират изпълнение. Празно означава всеки адрес |
| `outlookAfterAction` | String | Какво прави Heym с имейла, след като изпълнението му е стартирало. Вижте [След стартиране на изпълнението](#after-the-run-starts). По подразбиране `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Запазва всеки прикачен файл в Heym Drive на притежателя на workflow по време на изпълнението. Изключено по подразбиране |

Тези полета съдържат прости стойности, не изрази: poller-ът ги чете, преди да съществува каквото и да е изпълнение.

## Ръководство за настройка

### 1. Създаване на удостоверение `outlook`

1. В [Microsoft Entra admin center](https://entra.microsoft.com) отворете **App registrations → New registration**. В **Supported account types** изберете акаунтите, които трябва да се свържат: всяка организация плюс лични акаунти в Microsoft или само Вашата организация.
2. Добавете **Web** URI адрес за пренасочване: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. За локална разработка използвайте произхода на Heym във Вашия браузър със същия път.
3. В **API permissions** добавете делегираните разрешения на Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` и `offline_access`. Ако Вашата организация не позволява на потребителите да дават съгласие за приложения, администратор щраква върху **Grant admin consent**.
4. В **Certificates & secrets** създайте client secret и копирайте неговата **Value**.
5. Отворете **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, въведете име, **Application (client) ID**, client secret и **Tenant**, след което щракнете върху **Connect** и влезте с пощенската кутия, която да наблюдавате.

| Tenant | Кой може да се свърже |
|--------|-----------------|
| `common` (по подразбиране) | Служебни, училищни и лични акаунти в Microsoft |
| `organizations` | Всеки служебен или училищен акаунт |
| `consumers` | Само акаунти Outlook.com, Hotmail и Live |
| ID на tenant или домейн, например `contoso.com` | Акаунтите на тази организация |

Токените се криптират в хранилището и се обновяват автоматично. `Mail.ReadWrite` позволява на Heym да чете имейли, да ги маркира като прочетени и да ги премества между папки, а `Mail.Send` позволява на [Outlook Send](./outlook-send-node.md) да изпраща от пощенската кутия. Heym никога не изтрива имейли за постоянно. Удостоверението показва свързания адрес, след като бъде свързано.

### 2. Добавяне на node към Вашия workflow

1. Плъзнете **Outlook Trigger** върху canvas и изберете Вашето удостоверение `outlook`.
2. Изберете **Mailbox**. За **A folder…** изберете една от папките на акаунта от списъка; вложените папки показват пътя си.
3. Включете **Flagged email only**, за да стартират изпълнения само за имейлите, които маркирате с флаг.
4. По желание избройте адреси в **Only email sent to**. Собствените адреси на акаунта (основният и псевдонимите му) се показват като чипове, върху които можете да щракнете.
5. Изберете какво се случва **After the run starts** и включете **Download attachments to Drive**, когато следващ node се нуждае от файловете.

### Exchange Server (on-premises)

За организация, която използва собствен Exchange Server вместо Microsoft 365, изберете **Sign in with → Exchange Server (on-premises)** в удостоверението `outlook` и въведете имейл адреса и паролата за Windows; потребителското име (празно влиза с имейл адреса) и сървърът са незадължителни. Heym чете пощенската кутия чрез Exchange Web Services; вижте [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises). Работи всяка пощенска кутия, освен **Focused** и **Other**, които Exchange Server няма. Ако Exchange откаже паролата, trigger-ът спира проверката, докато удостоверението не бъде обновено.

## Пощенски кутии

| `outlookMailbox` | Стартира изпълнение за |
|------------------|------------------|
| `inbox` | Всеки имейл, получен във входящата поща |
| `focused` | Имейли във входящата поща в **Focused** |
| `other` | Имейли във входящата поща в **Other** |
| `important` | Имейли, маркирани с висока важност, във всяка папка, която получава имейли |
| `sent` | Имейли, които акаунтът изпраща (Sent Items) |
| `all` | Всички получени имейли, включително архивираните и подредените в папки. Sent Items, Drafts, Deleted Items, Junk Email и Outbox са изключени |
| `folder` | Имейли в избраната папка, например такава, в която правило на Outlook подрежда имейли |

Изпълнение стартира, когато имейл бъде получен в пощенската кутия. Имейлите, които правило на Outlook подрежда в папка, се броят за тази папка. Ръчното преместване на по-стари имейли в папка не стартира изпълнение; използвайте **Flagged email only**, когато искате сами да изберете по-стари имейли.

## Имейли с флаг

С включена опция **Flagged email only** (`outlookFlaggedOnly`) само имейлите с флаг в избраната пощенска кутия стартират изпълнение:

- Маркирането на имейл с флаг стартира изпълнението му при следващата проверка, независимо колко е стар имейлът.
- Имейл, който пристигне вече маркиран с флаг (например от правило), също стартира изпълнение.
- Имейли, които са били маркирани с флаг преди включването на trigger-а, не стартират изпълнения.
- Премахването на флага на имейл и повторното му маркиране стартира друго изпълнение. Маркирането на флаг като завършен се брои за премахване на флага.

Комбинира се с всяка пощенска кутия: **Inbox** плюс **Flagged email only** реагира на флагове във входящата поща, **All mail** на флагове навсякъде. Trigger-ът проследява до 1 000 имейла с флаг на пощенска кутия.

## Псевдоними

С адреси в **Only email sent to** (`outlookAliases`) имейл стартира изпълнение само когато един от тях е сред адресите му `To`, `Cc`, `Delivered-To`, `X-Original-To` или `X-Forwarded-To`. Съпоставянето не прави разлика между главни и малки букви.

Използвайте го за:

- псевдоним в Microsoft 365 (допълнителен адрес на пощенската кутия), например `sales@contoso.com`,
- адрес с плюс, например `me+invoices@contoso.com`. Адресът с плюс съвпада само със себе си.

## След стартиране на изпълнението

| `outlookAfterAction` | Ефект в Outlook |
|----------------------|-------------------|
| `none` | Нищо. Имейлът остава както е (по подразбиране) |
| `markRead` | Маркира имейла като прочетен |
| `archive` | Премества го в папката Archive |
| `markReadAndArchive` | И двете |
| `delete` | Премества го в Deleted Items, където остава възстановим |

Heym прилага действието, след като изпълнението на имейла е стартирало, независимо от резултата на изпълнението, включително когато изпълнението чака човешки преглед или работи на друг [instance](../reference/cluster.md). Ако изпълнението не е могло да бъде стартирано изобщо, имейлът остава недокоснат. Действие, което Outlook отказва (например **Archive** на пощенска кутия без папка Archive), се логва и следващият имейл все пак се изпълнява. Heym никога не изтрива имейли за постоянно.

## Семантика на trigger

- Първата проверка записва къде се намира пощенската кутия и **не** възпроизвежда по-стари имейли.
- Всеки нов имейл стартира отделно изпълнение с `trigger_source = "outlook"`, най-много веднъж, включително при инсталации с няколко worker-а и няколко instance-а.
- Имейлите, които се появяват в пощенската кутия до 10 минути след получаването им, все още стартират изпълнението си.
- Една проверка обработва най-много 50 имейла; останалите се изпълняват при следващата проверка.
- Промяната на акаунта, пощенската кутия, папката или **Flagged email only** записва отново къде се намира пощенската кутия, без да стартира изпълнения.
- Изключването и повторното включване на trigger-а започва от пощенската кутия в състоянието ѝ към онзи момент.

## Изходни полета

Payload-ът `email` има същите полета като [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), без `uid` на IMAP, плюс:

| Израз | Описание |
|------------|-------------|
| `$nodeLabel.email.id` | ID на съобщението в Outlook (остава същото, когато имейлът се мести между папки) |
| `$nodeLabel.email.conversationId` | ID на разговора в Outlook |
| `$nodeLabel.email.folderId` | ID на папката, в която се намира имейлът |
| `$nodeLabel.email.categories` | Категориите на имейла в Outlook, например `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` или `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` или `other` |
| `$nodeLabel.email.flagged` | Дали имейлът е маркиран с флаг |
| `$nodeLabel.email.isRead` | Дали имейлът е бил прочетен, когато проверката го е видяла |
| `$nodeLabel.email.webLink` | Връзка, която отваря имейла в Outlook в мрежата |
| `$nodeLabel.email.snippet` | Краткият преглед на тялото от Outlook |
| `$nodeLabel.attachments` | Един елемент за всеки прикачен файл, в реда на имейла |
| `$nodeLabel.file_ids` | ID-та на файловете от Drive за запазените прикачени файлове; `[]`, когато опцията е изключена |
| `$nodeLabel.triggered_at` | ISO времеви отпечатък за изпълнението на workflow |

## Прикачени файлове в Heym Drive

**Download attachments to Drive** работи както при [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): същите полета на елементите `attachments` и стойности `skipped_reason`, най-много 10 прикачени файла на имейл, всеки в рамките на ограничението за размер на файловете в Drive. Heym извлича имейла отново по неговия ID в Outlook по време на изпълнението, така че имейл, преместен в Archive или Deleted Items от действието след изпълнението, все още може да бъде прочетен. Тези изпълнения остават на [main instance](../reference/cluster.md), където живеят файловете от Drive.

## Примерни workflow-и

**Focused входяща поща → обобщаване → маркиране като прочетено**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** етикет `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** потребителско съобщение: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Маркиране на имейл с флаг → създаване на последваща задача**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** етикет `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** включено
- **Agent** потребителско съобщение: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Папка за фактури → четене на PDF файловете → архивиране**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** етикет `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** потребителско съобщение: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Бележки

- Използвайте [Gmail Trigger](./gmail-trigger-node.md) за Gmail и [IMAP Trigger](./imap-trigger-node.md) за други доставчици на имейл. Microsoft 365 вече не приема пароли по IMAP, така че предпочитайте този node за пощенски кутии Outlook.
- Trigger-ът чете собствената пощенска кутия на влезлия потребител.
- Съдържанието на прикачените файлове никога не влиза във входа на workflow или в историята на изпълненията; само метаданните.
- Workflow, който наблюдава `sent` и също изпраща имейли чрез същия акаунт, се стартира отново сам. Първо филтрирайте по получател или тема.

## Свързани

- [Triggers](../reference/triggers.md): всяка входна точка на workflow
- [Интеграции с трети страни](../reference/integrations.md#outlook-mail-oauth2): настройка на удостоверение Outlook
- [Споделяне на удостоверения](../reference/credentials-sharing.md#outlook-mailbox-access): какво позволява споделянето на удостоверение Outlook
- [Outlook Send](./outlook-send-node.md): отговор от същата пощенска кутия Outlook
- [Изпращане на имейл](./send-email-node.md): отговор или препращане на входящи имейли чрез SMTP
