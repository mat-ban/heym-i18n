# Triggerek

A workflow-kat **trigger csomópontok** vagy **belépési pontok** indítják el. Minden trigger típusnak saját endpointja vagy háttérfolyamata van.

## Trigger csomópontok

Olyan kezdő csomópontok (nincs bejövő élük), amelyek elindítják a végrehajtást:

| Csomópont típusa | Leírás |
|-----------|-------------|
| [Input](../nodes/input-node.md) (textInput) | HTTP belépési pont. A kérésekből fogadja a `body`, `headers`, `query` értékeket. |
| [Cron](../nodes/cron-node.md) | Ütemezés szerint fut (cron kifejezés, pl. `0 * * * *` az óránkénti futáshoz). |
| [Telegram Trigger](../nodes/telegram-trigger-node.md) | Akkor indul, amikor a Telegram bot webhook frissítést küld a csomópont-specifikus webhook URL-re. |
| [Discord Trigger](../nodes/discord-trigger-node.md) | Akkor indul, amikor a Discord Interactions API webhookot küld a csomópont-specifikus endpointra. |
| [IMAP Trigger](../nodes/imap-trigger-node.md) | Egy IMAP postaládát figyel, és minden újonnan észlelt e-mail esetén egyszer indul el. With **Download attachments to Drive** on, it downloads each attachment to Heym Drive and outputs `attachments` and `file_ids`. |
| [Gmail Trigger](../nodes/gmail-trigger-node.md) | Egy Gmail-postafiókot, -lapot vagy -címkét kérdez le a Gmail API-n keresztül, és minden új e-mailnél egyszer indul. |
| [Outlook Trigger](../nodes/outlook-trigger-node.md) | Egy Outlook- vagy Microsoft 365-postafiókot, a Kiemelt beérkezőket vagy egy mappát kérdez le a Microsoft Graphon keresztül, és minden új vagy megjelölt e-mailnél egyszer indul. |
| [Heym Trigger](../nodes/heym-trigger-node.md) | Akkor indul, amikor a Heym platform eseményt publikál. Egy dispatch ablakban érkező események együtt, tömbként érkeznek. |
| [WebSocket Trigger](../nodes/websocket-trigger-node.md) | Kimenő klienskapcsolatot nyit egy külső socket felé, és a kiválasztott socket eseményekre indul el. |
| [File Upload Trigger](../nodes/file-upload-trigger-node.md) | Egyszer használatos feltöltési URL-t generál, és akkor indul el, amikor a hívó egy nagy, multipart fájlt küld be. |
| [RabbitMQ](../nodes/rabbitmq-node.md) (receive) | Akkor indul el, amikor egy üzenetet fogadnak egy RabbitMQ sorból. |
| [Slack Trigger](../nodes/slack-trigger-node.md) | Akkor indul el, amikor a Slack eseményt küld az Events API webhookon keresztül. |

## Belépési pontok

| Trigger | Endpoint / Forrás | Hitelesítés |
|---------|-------------------|------|
| **Webhook/API** | `POST /api/workflows/{id}/execute` | `anonymous` / `jwt` / `header_auth` |
| **MCP** | `POST /api/mcp/tools/call`, `/message`, `/sse` | `X-MCP-Key` fejléc vagy `Authorization: Bearer` (csak fejlécek) |
| **Portal** | `POST /api/portal/{slug}/execute` | Portal munkamenet token |
| **Board** | [Board](../tabs/board-tab.md) kártya mozgatása / follow-up futtatás egy workflow láncot tartalmazó oszlopba (`trigger_source="board"`) | JWT (a kártyát áthelyező, futtató vagy arra válaszoló felhasználóként fut) |
| **Cron** | Cron ütemező (60 másodpercenként fut, cron kifejezéseket értékel ki) | N/A |
| **IMAP** | IMAP trigger kezelő (leader worker, csomópontonkénti lekérdezési intervallum) | IMAP felhasználónév/jelszó |
| **Gmail** | Gmail-triggerkezelő (leader worker, node-onkénti lekérdezési időköz) | Gmail OAuth2-hitelesítő adat |
| **Outlook** | Outlook-triggerkezelő (leader worker, node-onkénti lekérdezési időköz) | Outlook Mail OAuth2-hitelesítő adat |
| **WebSocket** | Kimenő WebSocket trigger kezelő (leader worker, állandó klienskapcsolatok) | Opcionális csomópontonkénti fejlécek |
| **File Upload** | `POST /api/file-intake/u/{token}` egy slot létrehozása után | Egyszer használatos capability token |
| **RabbitMQ** | RabbitMQ fogyasztó (leader worker) | N/A |
| **Slack** | `POST /api/slack/webhook/{node_id}` | HMAC-SHA256 aláíró titok |
| **Discord** | `POST /api/discord/webhook/{node_id}` | Ed25519 alkalmazás nyilvános kulcs |
| **Telegram** | `POST /api/telegram/webhook/{node_id}` | Opcionális `x-telegram-bot-api-secret-token` |
| **Editor** | Ugyanaz, mint a Webhook, a `workflowStore.executeWorkflow` segítségével | JWT |

### Webhook / API

- **Endpoint**: `POST /api/workflows/{workflow_id}/execute`
- **Bemenet**: A kérés törzse `body`-ként kerül átadásra a textInput csomópontoknak
- **Body mód**: A workflow-k a szerkesztőben és a cURL párbeszédablakban `defined` mezőformájú példákat vagy `generic` nyers JSON példákat használhatnak
- **Hitelesítés**: Workflow-nként konfigurálva (`auth_type`, `allow_anonymous`)

A TTL, cache, rate limiting és hitelesítés részleteiért lásd a [Webhooks](./webhooks.md) oldalt.

### MCP

Azok a workflow-k, amelyeknél `mcp_enabled=true`, eszközként jelennek meg az MCP kliensek számára. Az eszköz neve a workflow nevéből származik. Lásd az [MCP Tab](../tabs/mcp-tab.md) oldalt.

### Portal

Nyilvános chat felület a `/chat/{slug}` címen. A részletekért lásd a [Portal](./portal.md) oldalt.

### Cron

A cron ütemező 60 másodpercenként fut, megkeresi az aktív `cron` csomópontokkal rendelkező workflow-kat, kiértékeli a cron kifejezéseket, és lefuttatja a megfelelő workflow-kat. A bemenet tartalmazza a `{"triggered_by": "cron"}` értéket.

### IMAP

Az IMAP trigger kezelő a leader workerben fut, és a beállított `pollIntervalMinutes` értéknek megfelelően ellenőrzi az aktív `imapTrigger` csomópontokat. Minden csomópont egy IMAP kurzort tárol (`UIDVALIDITY` + utoljára látott UID). A bemenet tartalmazza az `email`, `triggered_by: "imap"`, `trigger_node_id` és `triggered_at` értékeket. A kurzor azt is rögzíti, melyik postafiókhoz tartozik; a node másik postafiókra állítása új kiindulópontot hoz létre.

### Gmail

A Gmail-triggerkezelő a leader workerben fut, és a beállított `pollIntervalMinutes` szerint ellenőrzi az aktív `gmailTrigger` node-okat. Minden node kurzort tárol az adatbázisban: a Gmail-historikus azonosítót, ameddig olvasott, és azt, hogy melyik fiókhoz tartozik. Minden e-mail akkor kerül átvételre, amikor a kurzort a futtatása előtt továbblépteti, így az összes workeren és példányon át csak egyszer fut. A bemenet tartalmazza az `email` mezőt (a Gmail `id`, `threadId` és `labelIds` értékeivel), a `triggered_by: "gmail"`, a `trigger_node_id` és a `triggered_at` mezőt. A futtatás megkezdése után a node futtatás utáni művelete alkalmazódik (olvasottként jelölés, archiválás, áthelyezés a Lomtárba). Ha a **Download attachments to Drive** be van kapcsolva, a trigger node a futtatás során a Gmail-azonosító alapján újra letölti az e-mailt, így ezek a futtatások a [fő példányon](./cluster.md) maradnak.

### Outlook

Az Outlook-triggerkezelő a leader workerben fut, és a beállított `pollIntervalMinutes` szerint ellenőrzi az aktív `outlookTrigger` node-okat. A Microsoft Graphnak nincs postafiók-szintű historikus azonosítója, ezért minden node egy kis pillanatképet tart az adatbázisban: alapértelmezés szerint a beérkezési időt, ameddig olvasott, valamint az elmúlt 10 percben látott e-maileket, és a **Flagged email only** esetén a postafiók megjelölt e-mailjeit. Minden e-mail akkor kerül átvételre, amikor a pillanatképet a futtatása előtt frissíti, így az összes workeren és példányon át csak egyszer fut; ha a futtatás nem tud elindulni, a pillanatkép visszaáll, és a következő lekérdezés újra próbálja. A bemenet tartalmazza az `email` mezőt (az Outlook `id`, `conversationId`, `folderId` és `flagged` értékeivel), a `triggered_by: "outlook"`, a `trigger_node_id` és a `triggered_at` mezőt. A futtatás megkezdése után a node futtatás utáni művelete alkalmazódik (olvasottként jelölés, áthelyezés az Archívumba, áthelyezés a Törölt elemekbe). Ha a **Download attachments to Drive** be van kapcsolva, a trigger node a futtatás során az Outlook-azonosító alapján újra letölti az e-mailt, így ezek a futtatások a [fő példányon](./cluster.md) maradnak.

### Heym platform események

A Heym esemény dispatcher 5 másodpercenként lekérdezi a `heym_events` naplót, és eljuttatja a megfelelő eseményeket az aktív `heymTrigger` csomópontokhoz. A kézbesítés (esemény, workflow, csomópont) hármasonként egyedi megkötés alapján kerül igénylésre, így egy esemény pontosan egyszer fut le minden feliratkozó csomóponton, minden worker, konténer és gép esetében. Minden esemény, amelyet egy menetben igényelnek, egyetlen futtatásban kerül kézbesítésre: a bemenet tartalmazza az `events` (mindig tömb, a legrégebbivel kezdve), `count`, `triggered_by: "heym_event"`, `trigger_node_id` és `triggered_at` értékeket. Csak az elmúlt 5 percben publikált események kerülnek elküldésre, ami megakadályozza, hogy egy kiesés egy elmaradt hátralékot újrajátszon; az események 7 napig maradnak meg.

### WebSocket

A WebSocket trigger kezelő a leader workerben fut, és minden aktív [WebSocket Trigger](../nodes/websocket-trigger-node.md) csomóponthoz egy kimenő klienskapcsolatot tart fenn. Futtatásokat bocsáthat ki az `onMessage`, `onConnected` és `onClosed` eseményekre. A bemenet tartalmazza az `eventName`, `url`, `triggered_by: "websocket"`, `trigger_node_id` értékeket, valamint a `message`, `connection` vagy `close` egyikét.
### Fájlfeltöltés

A [Fájlfeltöltés Trigger](../nodes/file-upload-trigger-node.md) egy TTL-korlátozott, egyszeri használatú feltöltési helyet hoz létre, amikor a workflow az API-n, MCP-n vagy a vásznon keresztül kerül meghívásra. A multipart form adatok feltöltése a `POST /api/file-intake/u/{token}` végpontra felhasználja a helyet, a fájlt Drive-fájlként tárolja, és szinkron módon elindítja a workflow-t. A bemenet tartalmazza a `file`, `uploaded_at`, `triggered_by: "file_upload"` értékeket és a feltöltési metaadatokat.

### Telegram

A Telegram bot webhook frissítéseket küld a `POST /api/telegram/webhook/{node_id}` végpontra. A payload a workflow-ba `update`, `message`, opcionális `callback_query`, sanitizált `headers`, `triggered_by`, `trigger_node_id` és `triggered_at` formában kerül átadásra. Ha a kiválasztott hitelesítési adatok rendelkeznek secret tokennel, a Heym a végrehajtás előtt ellenőrzi az `x-telegram-bot-api-secret-token` fejlécet.

### Discord

A Discord interakciós webhookokat küld a `POST /api/discord/webhook/{node_id}` végpontra. A payload a workflow-ba `interaction`, `type`, `data`, sanitizált `headers`, `triggered_by`, `trigger_node_id` és `triggered_at` formában kerül átadásra. A Heym a végrehajtás előtt Ed25519 és a kiválasztott `discord_trigger` hitelesítési adatok alkalmazás nyilvános kulcsa segítségével ellenőrzi a kérést.

### RabbitMQ

A RabbitMQ fogyasztó a leader worker inicializálásakor indul el. Azok a workflow-k, amelyek `rabbitmq` csomópontokat tartalmaznak, ahol `rabbitmqOperation === "receive"`, fogyasztót kapnak. A bemenet tartalmazza a `message_data` (body, headers, routing_key stb.) értéket és a `triggered_by: "rabbitmq"` értéket.

## Párhuzamossági korlát

Egy [párhuzamossági korláttal](./webhooks.md#concurrency-limit-and-queued-runs) rendelkező workflow sorba állítja az éles futtatásokat a fenti belépési pontok mindegyikéről, ha a helyei megteltek, érkezési sorrendben (FIFO), minden példányon keresztül. Az, hogy a hívó hogyan értesül az eredményről, a belépési ponttól függ:

| Belépési pont | Amíg a futtatás várakozik |
|---|---|
| Webhook / API | `202 Accepted` egy `execution_id`-val és egy állapot URL-lel |
| SSE streaming, Quick Drawer, Portal chat | A stream nyitva marad és `queued` eseményeket küld |
| Portal without streaming | A kérés megvárja az eredményt |
| MCP | Egy `queued` eredmény, amelyet a `heym_execution_status` segítségével lehet lekérdezni |
| Cron, IMAP, Gmail, Outlook, Google Drive / Sheets, WebSocket, RabbitMQ, Slack, Discord, Telegram, Heym events, error workflows, Dashboard run widgets | A trigger megvárja az eredményt, ameddig egy másik [példányon](./cluster.md) futó végrehajtás várna. A futtatás mindenképpen lezajlik és bekerül az előzményekbe |

Ha a sor megtelt, a futtatás nem indul el, és az előzményekben `queue_full` állapotként rögzül. A szerkesztő tesztfuttatásai, az al-workflow hívások ([Execute](../nodes/execute-node.md) csomópont és ágens workflow eszközök), az [Evals](../tabs/evals-tab.md), a chat build-módú tesztfuttatásai és a felülvizsgálati folytatások soha nem kerülnek sorba. A [Board](../tabs/board-tab.md) kártyafuttatások, a [File Upload](../nodes/file-upload-trigger-node.md) futtatások, az AI asszisztens run-workflow eszköze által indított futtatások, valamint a riasztási értesítési workflow-k szintén várakozás nélkül indulnak el.

## trigger_source

A futtatások előzményei minden belépési pontnál rögzítik a `trigger_source` értéket:

| Érték | Mikor |
|-------|------|
| `"API"` | Webhook / API hívás explicit fejléc nélkül (alapértelmezett) |
| `"Canvas"` | Futtatás a workflow szerkesztő vásznáról |
| `"Quick Drawer"` | Futtatás a szerkesztő quick-drawer paneljéről, beleértve a feltöltési zónájából feltöltött fájlos futtatásokat is |
| `"cron"` | Cron ütemező |
| `"imap"` | IMAP trigger kezelő |
| `"gmail"` | Gmail-triggerkezelő |
| `"outlook"` | Outlook-triggerkezelő |
| `"websocket"` | Kimenő WebSocket trigger kezelő |
| `"file_upload"` | Fájlfeltöltés Trigger feltöltési végpont (HTTP-n, MCP-n vagy a vásznon keresztül létrehozott hivatkozások) |
| `"dashboard"` | Irányítópult-widgetek futtatásai és fájlfeltöltő widgetből indított feltöltések |
| `"telegram"` | Telegram bot webhook |
| `"Discord"` | Discord interakciós webhook |
| `"MCP"` | MCP eszköz hívás |
| `"portal"` | Portal végrehajtás |
| `"dashboard_chat"` | AI asszisztens chat |
| `"AI Agents"` | AI-ügynök csomópont által meghívott al-workflow |
| `"SUB_WORKFLOW"` | Execute Workflow csomópont által meghívott al-workflow |
| egyedi | Bármely érték, amelyet az `X-Trigger-Source` fejlécben vagy a `trigger_source` query/body paraméterben küldenek |
| (nincs beállítva) | RabbitMQ fogyasztó |

## Bemenetek Triggerenként

- **HTTP/Webhook**: `body`, `headers`, `query` a kérésből
- **Cron**: `{"triggered_by": "cron"}`
- **Telegram**: `update` + `message` + opcionális `callback_query` + sanitizált `headers` + `triggered_by: "telegram"` + `trigger_node_id` + `triggered_at`
- **Discord**: `interaction` + `type` + `data` + sanitizált `headers` + `triggered_by: "Discord"` + `trigger_node_id` + `triggered_at`
- **IMAP**: `email` + `triggered_by: "imap"` + `trigger_node_id` + `triggered_at`
- **Gmail**: `email` (a `id`, `threadId` és `labelIds` mezőkkel) + `triggered_by: "gmail"` + `trigger_node_id` + `triggered_at`
- **Outlook**: `email` (a `id`, `conversationId`, `folderId` és `flagged` mezőkkel) + `triggered_by: "outlook"` + `trigger_node_id` + `triggered_at`
- **WebSocket**: `eventName` + `url` + `triggered_by: "websocket"` + `message` / `connection` / `close`
- **Fájlfeltöltés**: `file` + `uploaded_at` + `triggered_by: "file_upload"`
- **RabbitMQ**: `message_data` + `triggered_by: "rabbitmq"`
- **Slack**: `event` (teljes Slack esemény objektum) + `headers` (sanitizált) + `triggered_by: "Slack"` + `trigger_node_id`
- **Portal**: `body.inputs` + opcionális `conversation_history`

## Kapcsolódó

- [Webhookok](./webhooks.md) – Webhook TTL, cache, rate limit, auth
- [Workflow struktúra](./workflow-structure.md) – Csomópontok és élek
- [Csomópont típusok](./node-types.md) – [Bemenet](../nodes/input-node.md), [Cron](../nodes/cron-node.md), [Telegram Trigger](../nodes/telegram-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [Heym Trigger](../nodes/heym-trigger-node.md), [WebSocket Trigger](../nodes/websocket-trigger-node.md), [Fájlfeltöltés Trigger](../nodes/file-upload-trigger-node.md), [RabbitMQ](../nodes/rabbitmq-node.md)
- [Discord Trigger](../nodes/discord-trigger-node.md) – Discord interakciós webhook trigger
- [Gyors kezdés](../getting-started/quick-start.md) – Workflow építése Bemenettel
- [Portal](./portal.md) – Portal trigger és chat felület
- [Futtatások előzményei](./execution-history.md) – Korábbi futtatások és trigger_source megtekintése
