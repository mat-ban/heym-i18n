# Slack Trigger

Вузол **Slack Trigger** — це вхідна точка без входів, яка приймає webhook-запити Slack Events API та автоматично запускає workflow. Він обробляє перевірку URL від Slack та верифікує підписи запитів за допомогою signing secret.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 0 |
| Виходи | 1 |
| Вихід | `$nodeLabel.event`, `$nodeLabel.headers` |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані `slack_trigger` або дані `slack_bot` із signing secret |
| `slackEventScope` | string | Що запускає виконання: `all` (типово, кожна подія), `messages` (повідомлення особи в каналі чи DM), `directMessages` (DM боту), `mentions` (бота згадано), `channel` (повідомлення в одному каналі) |
| `slackEventChannel` | string | ID каналу для області `channel`, напр. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Лише повідомлення з файлами**: виконання запускається лише тоді, коли повідомлення містить файли. Додайте після тригера вузол [Slack](./slack-node.md) з **Download files**, щоб зберегти їх у Heym Drive. |

## Одна програма Slack, багато workflow

Програма Slack має єдиний Request URL у Event Subscriptions. Використовуйте URL подій облікових даних, `<Heym URL>/api/slack/events/<credential id>`, показаний на панелі вузла та в діалозі даних Slack Bot. Кожен Slack Trigger, що використовує ці дані, отримує події програми, і кожен запускається лише для власної області: один workflow може відповідати на DM, тоді як інший стежить за `#support`. Власний webhook URL вузла й далі працює, коли програму має отримувати лише цей один workflow.

## Прямі повідомлення

Щоб запускатися на DM, програмі потрібна область `im:history`, подія бота `message.im` і ввімкнена вкладка **Messages Tab** з опцією «Allow users to send Slash commands and messages from the messages tab». Manifest із даних Slack Bot налаштовує всі три. DM надходить із `$nodeLabel.event.channel_type`, встановленим у `im`, а відповідь на `$nodeLabel.event.channel` відповідає в тому самому DM.

## Інструкція з налаштування

### 1. Створення облікових даних `slack_trigger`

1. Перейдіть до **Settings → Credentials → New Credential**
2. Виберіть тип **Slack Trigger (Signing Secret)**
3. Вставте **Signing Secret** з Вашого Slack App:
   - У Slack: **App settings → Basic Information → App Credentials → Signing Secret**
4. Збережіть облікові дані

### 2. Додавання вузла до Вашого workflow

1. Відкрийте canvas workflow
2. Перетягніть **Slack Trigger** з панелі вузлів на canvas
3. Клацніть на вузол, щоб відкрити панель властивостей
4. Виберіть Ваші облікові дані `slack_trigger`
5. Скопіюйте **Webhook URL**, показаний на панелі

### 3. Налаштування Вашого Slack App

1. У налаштуваннях Вашого Slack App перейдіть до **Event Subscriptions**
2. Увімкніть перемикач **Enable Events**
3. Вставте Webhook URL у поле **Request URL**
4. Slack надсилає перевірку URL — Heym відповідає автоматично за мілісекунди
5. Поле стає зеленим: ✓ Verified
6. Підпишіться на потрібні Вам **Bot Events** (наприклад, `message.channels`, `reaction_added`)
7. Збережіть зміни та перевстановіть застосунок у Вашому workspace, якщо з'явиться відповідний запит

## Поля виходу

Після спрацювання вузла downstream-вузли можуть отримати доступ до:

| Вираз | Опис |
|------------|-------------|
| `$nodeLabel.event` | Повний об'єкт події Slack |
| `$nodeLabel.event.type` | Тип події (наприклад, `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Текст повідомлення (за наявності) |
| `$nodeLabel.event.user` | Ідентифікатор користувача Slack, який ініціював подію |
| `$nodeLabel.event.channel` | Ідентифікатор каналу |
| `$nodeLabel.event.ts` | Часова мітка події |
| `$nodeLabel.event.files` | Файли, якими поділилися в повідомленні, якщо є |
| `$nodeLabel.headers` | Очищені HTTP-заголовки від Slack |

## Приклад workflow

**Повідомлення Slack → відповідь LLM → надсилання в Slack:**

```
slackTrigger → llm → slack
```

- Мітка **slackTrigger**: `slackEvent`
- Повідомлення користувача **LLM**: `"Reply to this Slack message: $slackEvent.event.text"`
- Повідомлення **Slack**: `$llm.text`

## Безпека

- Запити верифікуються за допомогою **HMAC-SHA256** з Вашим signing secret
- Часові мітки, старші за **5 хвилин**, відхиляються (запобігання replay-атакам)
- Чутливі заголовки (`x-slack-signature`, `authorization` тощо) видаляються, перш ніж вони досягнуть downstream-вузлів
- Якщо облікові дані не встановлено, вузол працює без верифікації — рекомендується лише для локального тестування

## Примітки

- Heym негайно відповідає `200 OK` і запускає workflow у фоновому режимі — це задовольняє вимогу Slack щодо відповіді протягом 3 секунд
- Webhook URL формується на основі ідентифікатора вузла і ніколи не змінюється, навіть після перейменування workflow
- Потрібен лише один вузол `slackTrigger` на workflow; використовуйте downstream-вузли **Switch** або **Condition** для маршрутизації різних типів подій
