# Triggers

Workflows се стартират от **trigger nodes** или **entry points**. Всеки тип trigger има собствен endpoint или фонов процес.

## Trigger Nodes

Начални nodes (без входящи връзки), които инициират изпълнение:

| Тип node | Описание |
|-----------|-------------|
| [Input](../nodes/input-node.md) (textInput) | HTTP entry point. Получава `body`, `headers`, `query` от заявките. |
| [Cron](../nodes/cron-node.md) | Изпълнява се по график (cron израз, напр. `0 * * * *` за всеки час). |
| [Telegram Trigger](../nodes/telegram-trigger-node.md) | Стартира, когато Telegram изпрати webhook update от бот към специфичния за node webhook URL. |
| [Discord Trigger](../nodes/discord-trigger-node.md) | Стартира, когато Discord изпрати webhook от Interactions API към специфичния за node endpoint. |
| [IMAP Trigger](../nodes/imap-trigger-node.md) | Периодично проверява IMAP пощенска кутия и стартира веднъж за всеки новооткрит имейл. With **Download attachments to Drive** on, it downloads each attachment to Heym Drive and outputs `attachments` and `file_ids`. |
| [Gmail Trigger](../nodes/gmail-trigger-node.md) | Извършва заявки към пощенска кутия, раздел или етикет на Gmail чрез Gmail API и стартира веднъж за всеки нов имейл. |
| [Outlook Trigger](../nodes/outlook-trigger-node.md) | Извършва заявки към пощенска кутия на Outlook или Microsoft 365, Фокусирана входяща поща или папка чрез Microsoft Graph и стартира веднъж за всеки нов или маркиран имейл. |
| [Heym Trigger](../nodes/heym-trigger-node.md) | Стартира, когато Heym публикува платформено събитие. Събитията в един dispatch прозорец пристигат заедно като масив. |
| [WebSocket Trigger](../nodes/websocket-trigger-node.md) | Отваря изходяща клиентска връзка към външен socket и стартира при избрани socket събития. |
| [File Upload Trigger](../nodes/file-upload-trigger-node.md) | Генерира URL за еднократно качване и стартира, когато извикващият изпрати голям multipart файл. |
| [RabbitMQ](../nodes/rabbitmq-node.md) (receive) | Стартира, когато съобщение бъде изтеглено от RabbitMQ опашка. |
| [Slack Trigger](../nodes/slack-trigger-node.md) | Стартира, когато Slack изпрати събитие чрез webhook от Events API. |

## Entry Points

| Trigger | Endpoint / Източник | Auth |
|---------|-------------------|------|
| **Webhook/API** | `POST /api/workflows/{id}/execute` | `anonymous` / `jwt` / `header_auth` |
| **MCP** | `POST /api/mcp/tools/call`, `/message`, `/sse` | `X-MCP-Key` header или `Authorization: Bearer` (само headers) |
| **Portal** | `POST /api/portal/{slug}/execute` | Portal session token |
| **Board** | [Board](../tabs/board-tab.md) преместване на карта / follow-up изпълнение в колона с workflow верига (`trigger_source="board"`) | JWT (изпълнява се като потребителя, който е преместил, стартирал или отговорил на картата) |
| **Cron** | Cron scheduler (изпълнява се на всеки 60 сек., оценява cron изрази) | N/A |
| **IMAP** | IMAP trigger manager (leader worker, интервал на проверка за всеки node) | IMAP потребителско име/парола |
| **Gmail** | Мениджър на Gmail тригери (leader worker, интервал на заявки за всеки възел) | OAuth2 идентификационни данни за Gmail |
| **Outlook** | Мениджър на Outlook тригери (leader worker, интервал на заявки за всеки възел) | OAuth2 идентификационни данни за Outlook Mail |
| **WebSocket** | Outbound WebSocket trigger manager (leader worker, постоянни клиентски връзки) | Опционални headers за всеки node |
| **File Upload** | `POST /api/file-intake/u/{token}` след генериране на слот | Token за еднократна употреба |
| **RabbitMQ** | RabbitMQ consumer (leader worker) | N/A |
| **Slack** | `POST /api/slack/webhook/{node_id}` | HMAC-SHA256 signing secret |
| **Discord** | `POST /api/discord/webhook/{node_id}` | Ed25519 публичен ключ на приложението |
| **Telegram** | `POST /api/telegram/webhook/{node_id}` | Опционален `x-telegram-bot-api-secret-token` |
| **Editor** | Същото като Webhook, чрез `workflowStore.executeWorkflow` | JWT |

### Webhook / API

- **Endpoint**: `POST /api/workflows/{workflow_id}/execute`
- **Input**: Тялото на заявката се предава като `body` към textInput nodes
- **Body mode**: Workflows могат да използват `defined` примерни полета или `generic` сурови JSON примери в редактора и cURL диалога
- **Auth**: Конфигурира се за всеки workflow (`auth_type`, `allow_anonymous`)

Вижте [Webhooks](./webhooks.md) за подробности относно TTL, кеш, rate limiting и auth.

### MCP

Workflows с `mcp_enabled=true` се показват като инструменти за MCP клиенти. Името на инструмента се извлича от името на workflow. Вижте [MCP Tab](../tabs/mcp-tab.md).

### Portal

Публичен chat интерфейс на `/chat/{slug}`. Вижте [Portal](./portal.md) за подробности.

### Cron

Cron scheduler се изпълнява на всеки 60 секунди, намира workflows с активни `cron` nodes, оценява cron изрази и стартира съответстващите workflows. Input включва `{"triggered_by": "cron"}`.

### IMAP

IMAP trigger manager работи в leader worker и проверява активните `imapTrigger` nodes според конфигурирания `pollIntervalMinutes`. Всеки node съхранява IMAP курсор (`UIDVALIDITY` + последно видян UID). Input включва `email`, `triggered_by: "imap"`, `trigger_node_id` и `triggered_at`. Курсорът записва също към коя пощенска кутия принадлежи; насочването на възела към друга пощенска кутия задава нова базова линия.

### Gmail

Мениджърът на Gmail тригери работи в leader worker и проверява активните възли `gmailTrigger` според конфигурирания им `pollIntervalMinutes`. Всеки възел съхранява в базата данни курсор: идентификатора на Gmail историята, до който е прочел, и акаунта, към който принадлежи. Всеки имейл се поема чрез преместване на курсора преди стартирането на изпълнението му, така че то се изпълнява само веднъж във всички worker-и и инстанции. Входът включва `email` (с Gmail `id`, `threadId` и `labelIds`), `triggered_by: "gmail"`, `trigger_node_id` и `triggered_at`. След като изпълнението стартира, се прилага действието на възела след изпълнение (маркиране като прочетено, архивиране, преместване в Кошче). При включено **Download attachments to Drive** възелът на тригера получава имейла отново по Gmail идентификатора му по време на изпълнението, така че тези изпълнения остават на [главната инстанция](./cluster.md).

### Outlook

Мениджърът на Outlook тригери работи в leader worker и проверява активните възли `outlookTrigger` според конфигурирания им `pollIntervalMinutes`. Microsoft Graph няма идентификатор на историята за цялата пощенска кутия, затова всеки възел пази малка снимка в базата данни: по подразбиране времето на получаване, до което е прочел, плюс имейлите, видени през последните 10 минути, а с **Flagged email only** маркираните имейли на пощенската кутия. Всеки имейл се поема чрез актуализиране на снимката преди стартирането на изпълнението му, така че то се изпълнява само веднъж във всички worker-и и инстанции; ако изпълнението не може да стартира, снимката се възстановява и следващата заявка опитва отново. Входът включва `email` (с Outlook `id`, `conversationId`, `folderId` и `flagged`), `triggered_by: "outlook"`, `trigger_node_id` и `triggered_at`. След като изпълнението стартира, се прилага действието на възела след изпълнение (маркиране като прочетено, преместване в Архив, преместване в Изтрити елементи). При включено **Download attachments to Drive** възелът на тригера получава имейла отново по Outlook идентификатора му по време на изпълнението, така че тези изпълнения остават на [главната инстанция](./cluster.md).

### Heym Platform Events

Heym event dispatcher проверява лога `heym_events` на всеки 5 секунди и доставя съответстващите събития към активните `heymTrigger` nodes. Доставката се заявява за всяка комбинация (събитие, workflow, node) чрез уникално ограничение, така че събитието се задейства точно веднъж за всеки абониран node във всеки worker, контейнер и машина. Всяко събитие, заявено в един цикъл, се доставя в едно изпълнение: input включва `events` (винаги масив, най-старите първи), `count`, `triggered_by: "heym_event"`, `trigger_node_id` и `triggered_at`. Dispatch-ват се само събития, публикувани през последните 5 минути, което предотвратява повторното изпълнение на натрупани събития след прекъсване; събитията се запазват за 7 дни.

### WebSocket

WebSocket trigger manager работи в leader worker и поддържа една изходяща клиентска връзка за всеки активен [WebSocket Trigger](../nodes/websocket-trigger-node.md) node. Той може да генерира изпълнения за `onMessage`, `onConnected` и `onClosed`. Input включва `eventName`, `url`, `triggered_by: "websocket"`, `trigger_node_id` и едно от `message`, `connection` или `close`.
### Качване на файл

[File Upload Trigger](../nodes/file-upload-trigger-node.md) създава ограничен с TTL, еднократен
слот за качване, когато workflow се извика чрез API, MCP или canvas. Качването на multipart form
data към `POST /api/file-intake/u/{token}` консумира слота, съхранява файла като Drive файл и
стартира workflow синхронно. Входните данни включват `file`, `uploaded_at`,
`triggered_by: "file_upload"` и метаданни за качването.

### Telegram

Telegram изпраща bot webhook обновления към `POST /api/telegram/webhook/{node_id}`. Payload се предава във workflow като `update`, `message`, опционален `callback_query`, санитизирани `headers`, `triggered_by`, `trigger_node_id` и `triggered_at`. Ако избраното удостоверение има secret token, Heym проверява `x-telegram-bot-api-secret-token` преди изпълнение.

### Discord

Discord изпраща interaction webhooks към `POST /api/discord/webhook/{node_id}`. Payload се предава във workflow като `interaction`, `type`, `data`, санитизирани `headers`, `triggered_by`, `trigger_node_id` и `triggered_at`. Heym проверява заявката чрез Ed25519 и публичния ключ на приложението от избраното удостоверение `discord_trigger` преди изпълнение.

### RabbitMQ

RabbitMQ consumer стартира, когато leader worker се инициализира. Workflows с `rabbitmq` nodes, където `rabbitmqOperation === "receive"`, получават consumer. Входните данни включват `message_data` (body, headers, routing_key и др.) и `triggered_by: "rabbitmq"`.

## Лимит за едновременност

Workflow с [лимит за едновременност](./webhooks.md#concurrency-limit-and-queued-runs) нарежда на опашка производствените изпълнения от всеки входен пункт по-горе, когато слотовете му са пълни, по принципа първи влязъл, първи излязъл, във всички инстанции. Начинът, по който извикващият научава резултата, зависи от входната точка:

| Entry point | Докато изпълнението изчаква |
|---|---|
| Webhook / API | `202 Accepted` с `execution_id` и URL адрес за статус |
| SSE streaming, Quick Drawer, Portal chat | Потокът остава отворен и изпраща `queued` събития |
| Portal without streaming | Заявката изчаква резултата |
| MCP | Резултат `queued` за анкетиране с `heym_execution_status` |
| Cron, IMAP, Gmail, Outlook, Google Drive / Sheets, WebSocket, RabbitMQ, Slack, Discord, Telegram, Heym events, error workflows, Dashboard run widgets | Trigger-ът изчаква резултата толкова време, колкото би изчакало изпълнение на друга [инстанция](./cluster.md). Изпълнението протича във всеки случай и се записва в историята |

Когато опашката е пълна, изпълнението не стартира и историята го записва като `queue_full`. Тестовите изпълнения в редактора, извикванията на под-workflow (възел [Execute](../nodes/execute-node.md) и инструменти за workflow на агент), [Evals](../tabs/evals-tab.md), тестовите изпълнения в режим chat build и възобновяванията след преглед никога не се нареждат на опашка. Изпълненията на карти от [Board](../tabs/board-tab.md), изпълненията на [File Upload](../nodes/file-upload-trigger-node.md), изпълненията, стартирани от инструмента run-workflow на AI асистента, и workflow-ите за известяване при предупреждения също стартират без изчакване на слот.

## trigger_source

Историята на изпълненията записва `trigger_source` за всяка входна точка:

| Стойност | Кога |
|-------|------|
| `"API"` | Webhook / API заявка без изричен header (по подразбиране) |
| `"Canvas"` | Стартиране от canvas на редактора на workflow |
| `"Quick Drawer"` | Стартиране от панела quick-drawer на редактора, включително изпълнения с файлове, качени от неговата зона за пускане |
| `"cron"` | Cron scheduler |
| `"imap"` | IMAP trigger manager |
| `"gmail"` | Мениджър на Gmail тригери |
| `"outlook"` | Мениджър на Outlook тригери |
| `"websocket"` | Outbound WebSocket trigger manager |
| `"file_upload"` | Endpoint за качване на File Upload Trigger (връзки, генерирани през HTTP, MCP или платното) |
| `"dashboard"` | Изпълнения от уиджети на таблото и качвания от уиджет за пускане на файлове |
| `"telegram"` | Telegram bot webhook |
| `"Discord"` | Discord interactions webhook |
| `"MCP"` | MCP tool call |
| `"portal"` | Portal execute |
| `"dashboard_chat"` | Chat с AI асистент |
| `"AI Agents"` | Sub-workflow, извикан от AI agent node |
| `"SUB_WORKFLOW"` | Sub-workflow, извикан от Execute Workflow node |
| custom | Всяка стойност, изпратена в `X-Trigger-Source` header или `trigger_source` query/body param |
| (не е зададено) | RabbitMQ consumer |

## Входни данни по Trigger

- **HTTP/Webhook**: `body`, `headers`, `query` от заявката
- **Cron**: `{"triggered_by": "cron"}`
- **Telegram**: `update` + `message` + опционален `callback_query` + санитизирани `headers` + `triggered_by: "telegram"` + `trigger_node_id` + `triggered_at`
- **Discord**: `interaction` + `type` + `data` + санитизирани `headers` + `triggered_by: "Discord"` + `trigger_node_id` + `triggered_at`
- **IMAP**: `email` + `triggered_by: "imap"` + `trigger_node_id` + `triggered_at`
- **Gmail**: `email` (с `id`, `threadId` и `labelIds`) + `triggered_by: "gmail"` + `trigger_node_id` + `triggered_at`
- **Outlook**: `email` (с `id`, `conversationId`, `folderId` и `flagged`) + `triggered_by: "outlook"` + `trigger_node_id` + `triggered_at`
- **WebSocket**: `eventName` + `url` + `triggered_by: "websocket"` + `message` / `connection` / `close`
- **File Upload**: `file` + `uploaded_at` + `triggered_by: "file_upload"`
- **RabbitMQ**: `message_data` + `triggered_by: "rabbitmq"`
- **Slack**: `event` (пълен Slack event object) + `headers` (санитизирани) + `triggered_by: "Slack"` + `trigger_node_id`
- **Portal**: `body.inputs` + опционален `conversation_history`

## Свързани

- [Webhooks](./webhooks.md) – Webhook TTL, cache, rate limit, auth
- [Workflow Structure](./workflow-structure.md) – Nodes и edges
- [Node Types](./node-types.md) – [Input](../nodes/input-node.md), [Cron](../nodes/cron-node.md), [Telegram Trigger](../nodes/telegram-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [Heym Trigger](../nodes/heym-trigger-node.md), [WebSocket Trigger](../nodes/websocket-trigger-node.md), [File Upload Trigger](../nodes/file-upload-trigger-node.md), [RabbitMQ](../nodes/rabbitmq-node.md)
- [Discord Trigger](../nodes/discord-trigger-node.md) – Discord interactions webhook trigger
- [Quick Start](../getting-started/quick-start.md) – Създаване на workflow с Input
- [Portal](./portal.md) – Portal trigger и chat UI
- [Execution History](./execution-history.md) – Преглед на минали изпълнения и trigger_source
