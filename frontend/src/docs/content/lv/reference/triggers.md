# Triggeri

Workflow tiek palaistas ar **trigger node** jeb **ieejas punktiem**. Katram triggera veidam ir savs endpoint vai fona process.

## Trigger node

Sākuma node (bez ienākošajām šķautnēm), kas uzsāk izpildi:

| Node tips | Apraksts |
|-----------|-------------|
| [Input](../nodes/input-node.md) (textInput) | HTTP ieejas punkts. Saņem `body`, `headers`, `query` no pieprasījumiem. |
| [Cron](../nodes/cron-node.md) | Darbojas pēc grafika (cron izteiksme, piem., `0 * * * *` katru stundu). |
| [Telegram Trigger](../nodes/telegram-trigger-node.md) | Palaidjas, kad Telegram nosūta bota webhook atjauninājumu uz node specifisko webhook URL. |
| [Discord Trigger](../nodes/discord-trigger-node.md) | Palaidjas, kad Discord nosūta Interactions API webhook uz node specifisko endpoint. |
| [IMAP Trigger](../nodes/imap-trigger-node.md) | Aptaujā IMAP pastkasti un palaidjas vienu reizi par katru jaunu atrasto e-pastu. With **Download attachments to Drive** on, it downloads each attachment to Heym Drive and outputs `attachments` and `file_ids`. |
| [Gmail Trigger](../nodes/gmail-trigger-node.md) | Pieprasa Gmail pastkasti, cilni vai etiketi, izmantojot Gmail API, un startē vienu reizi katram jaunam e-pasta ziņojumam. |
| [Outlook Trigger](../nodes/outlook-trigger-node.md) | Pieprasa Outlook vai Microsoft 365 pastkasti, fokusēto iesūtni vai mapi, izmantojot Microsoft Graph, un startē vienu reizi katram jaunam vai atzīmētam e-pasta ziņojumam. |
| [Heym Trigger](../nodes/heym-trigger-node.md) | Palaidjas, kad Heym publicē platformas notikumu. Notikumi vienā nosūtīšanas logā ierodas kopā kā masīvs. |
| [WebSocket Trigger](../nodes/websocket-trigger-node.md) | Atver izejošu klienta savienojumu uz ārēju socket un palaidjas uz atlasītajiem socket notikumiem. |
| [File Upload Trigger](../nodes/file-upload-trigger-node.md) | Izveido vienreiz lietojamu augšupielādes URL un palaidjas, kad izsaucējs nosūta lielu multipart failu. |
| [RabbitMQ](../nodes/rabbitmq-node.md) (receive) | Palaidjas, kad ziņa tiek patērēta no RabbitMQ rindas. |
| [Slack Trigger](../nodes/slack-trigger-node.md) | Palaidjas, kad Slack nosūta notikumu, izmantojot Events API webhook. |

## Ieejas punkti

| Triggers | Endpoint / Avots | Autentifikācija |
|---------|-------------------|------|
| **Webhook/API** | `POST /api/workflows/{id}/execute` | `anonymous` / `jwt` / `header_auth` |
| **MCP** | `POST /api/mcp/tools/call`, `/message`, `/sse` | `X-MCP-Key` header vai `Authorization: Bearer` (tikai headers) |
| **Portal** | `POST /api/portal/{slug}/execute` | Portāla sesijas token |
| **Board** | [Board](../tabs/board-tab.md) kartītes pārvietošana / papildu palaišana kolonnā ar workflow ķēdi (`trigger_source="board"`) | JWT (darbojas kā lietotājs, kurš pārvietoja, palaida vai atbildēja uz kartīti) |
| **Cron** | Cron plānotājs (darbojas ik pēc 60s, izvērtē cron izteiksmes) | N/A |
| **IMAP** | IMAP triggera pārvaldnieks (leader worker, node specifisks aptaujas intervāls) | IMAP lietotājvārds/parole |
| **Gmail** | Gmail trigeru pārvaldnieks (leader worker, aptaujas intervāls katram mezglam) | Gmail OAuth2 akreditācijas dati |
| **Outlook** | Outlook trigeru pārvaldnieks (leader worker, aptaujas intervāls katram mezglam) | Outlook Mail OAuth2 akreditācijas dati |
| **WebSocket** | Izejošo WebSocket triggeru pārvaldnieks (leader worker, pastāvīgi klienta savienojumi) | Neobligāti node specifiski headers |
| **File Upload** | `POST /api/file-intake/u/{token}` pēc slota izveides | Vienreiz lietojams capability token |
| **RabbitMQ** | RabbitMQ patērētājs (leader worker) | N/A |
| **Slack** | `POST /api/slack/webhook/{node_id}` | HMAC-SHA256 parakstīšanas noslēpums |
| **Discord** | `POST /api/discord/webhook/{node_id}` | Ed25519 lietotnes publiskā atslēga |
| **Telegram** | `POST /api/telegram/webhook/{node_id}` | Neobligāts `x-telegram-bot-api-secret-token` |
| **Editor** | Tāpat kā Webhook, izmantojot `workflowStore.executeWorkflow` | JWT |

### Webhook / API

- **Endpoint**: `POST /api/workflows/{workflow_id}/execute`
- **Ievade**: Pieprasījuma body tiek nodots kā `body` uz textInput node
- **Body režīms**: Workflow redaktorā un cURL dialogā var izmantot `defined` lauku formas piemērus vai `generic` neapstrādātus JSON piemērus
- **Autentifikācija**: Konfigurēta katram workflow atsevišķi (`auth_type`, `allow_anonymous`)

Skatiet [Webhooks](./webhooks.md), lai uzzinātu par TTL, kešatmiņu, ātruma ierobežošanu un autentifikāciju.

### MCP

Workflow ar `mcp_enabled=true` parādās MCP klientiem kā rīki. Rīka nosaukums tiek atvasināts no workflow nosaukuma. Skatiet [MCP Tab](../tabs/mcp-tab.md).

### Portal

Publiska chat saskarne vietnē `/chat/{slug}`. Skatiet [Portal](./portal.md), lai uzzinātu sīkāk.

### Cron

Cron plānotājs darbojas ik pēc 60 sekundēm, atrod workflow ar aktīviem `cron` node, izvērtē cron izteiksmes un palaiž atbilstošos workflow. Ievade ietver `{"triggered_by": "cron"}`.

### IMAP

IMAP triggera pārvaldnieks darbojas leader worker un pārbauda aktīvos `imapTrigger` node pēc to konfigurētā `pollIntervalMinutes`. Katrs node saglabā IMAP kursoru (`UIDVALIDITY` + pēdējais redzētais UID). Ievade ietver `email`, `triggered_by: "imap"`, `trigger_node_id` un `triggered_at`. Kursors arī reģistrē, kurai pastkastei tas pieder; mezgla virzīšana uz citu pastkasti nosaka jaunu bāzes līniju.

### Gmail

Gmail trigeru pārvaldnieks darbojas leader worker un pārbauda aktīvos `gmailTrigger` mezglus atbilstoši to konfigurētajam `pollIntervalMinutes`. Katrs mezgls datubāzē glabā kursoru: Gmail vēstures id, līdz kuram tas ir lasījis, un kontu, kuram tas pieder. Katrs e-pasta ziņojums tiek paņemts, pārvietojot kursoru pirms tā izpildes sākuma, tāpēc tas izpildās tikai vienu reizi visos workeros un instancēs. Ievade ietver `email` (ar Gmail `id`, `threadId` un `labelIds`), `triggered_by: "gmail"`, `trigger_node_id` un `triggered_at`. Pēc izpildes sākuma tiek lietota mezgla darbība pēc izpildes (atzīmēt kā lasītu, arhivēt, pārvietot uz Miskasti). Kad **Download attachments to Drive** ir ieslēgts, trigera mezgls izpildes laikā atkārtoti iegūst e-pasta ziņojumu pēc tā Gmail id, tāpēc šīs izpildes paliek [galvenajā instancē](./cluster.md).

### Outlook

Outlook trigeru pārvaldnieks darbojas leader worker un pārbauda aktīvos `outlookTrigger` mezglus atbilstoši to konfigurētajam `pollIntervalMinutes`. Microsoft Graph nav vēstures id visai pastkastei, tāpēc katrs mezgls datubāzē glabā nelielu momentuzņēmumu: pēc noklusējuma saņemšanas laiku, līdz kuram tas ir lasījis, plus pēdējo 10 minūšu laikā redzētos e-pasta ziņojumus un ar **Flagged email only** pastkastes atzīmētos e-pasta ziņojumus. Katrs e-pasta ziņojums tiek paņemts, atjauninot momentuzņēmumu pirms tā izpildes sākuma, tāpēc tas izpildās tikai vienu reizi visos workeros un instancēs; ja izpildi nevar sākt, momentuzņēmums tiek atjaunots un nākamā aptauja mēģina vēlreiz. Ievade ietver `email` (ar Outlook `id`, `conversationId`, `folderId` un `flagged`), `triggered_by: "outlook"`, `trigger_node_id` un `triggered_at`. Pēc izpildes sākuma tiek lietota mezgla darbība pēc izpildes (atzīmēt kā lasītu, pārvietot uz Arhīvu, pārvietot uz Dzēstajiem vienumiem). Kad **Download attachments to Drive** ir ieslēgts, trigera mezgls izpildes laikā atkārtoti iegūst e-pasta ziņojumu pēc tā Outlook id, tāpēc šīs izpildes paliek [galvenajā instancē](./cluster.md).

### Heym platformas notikumi

Heym notikumu izsūtītājs aptaujā `heym_events` žurnālu ik pēc 5 sekundēm un piegādā atbilstošos notikumus aktīvajiem `heymTrigger` node. Piegāde tiek rezervēta katram (notikums, workflow, node) pārim, izmantojot unikālu ierobežojumu, tāpēc notikums tiek palaists tieši vienu reizi katram abonētajam node visos worker, konteineros un mašīnās. Katrs notikums, kas rezervēts vienā ciklā, tiek piegādāts vienā palaišanā: ievade ietver `events` (vienmēr masīvs, vecākais pirmais), `count`, `triggered_by: "heym_event"`, `trigger_node_id` un `triggered_at`. Tiek izsūtīti tikai notikumi, kas publicēti pēdējo 5 minūšu laikā, kas novērš uzkrāto notikumu atkārtotu izsūtīšanu pēc pārtraukuma; notikumi tiek glabāti 7 dienas.

### WebSocket

WebSocket triggera pārvaldnieks darbojas leader worker un uztur vienu izejošu klienta savienojumu katram aktīvajam [WebSocket Trigger](../nodes/websocket-trigger-node.md) node. Tas var izraisīt palaišanas notikumiem `onMessage`, `onConnected` un `onClosed`. Ievade ietver `eventName`, `url`, `triggered_by: "websocket"`, `trigger_node_id` un vienu no `message`, `connection` vai `close`.
### Faila augšupielāde

[Faila augšupielādes trigger](../nodes/file-upload-trigger-node.md) izveido ar TTL ierobežotu, vienreiz lietojamu augšupielādes slotu, kad workflow tiek izsaukts caur API, MCP vai kanvu. Multipart form datu augšupielāde uz `POST /api/file-intake/u/{token}` patērē slotu, saglabā failu kā Drive failu un sinhroni palaiž workflow. Ievade ietver `file`, `uploaded_at`, `triggered_by: "file_upload"` un augšupielādes metadatus.

### Telegram

Telegram sūta bota webhook atjauninājumus uz `POST /api/telegram/webhook/{node_id}`. Payload tiek nodots workflow kā `update`, `message`, neobligāts `callback_query`, sanitizēti `headers`, `triggered_by`, `trigger_node_id` un `triggered_at`. Ja izvēlētajiem akreditācijas datiem ir secret token, Heym pirms izpildes pārbauda `x-telegram-bot-api-secret-token`.

### Discord

Discord sūta mijiedarbības webhook uz `POST /api/discord/webhook/{node_id}`. Payload tiek nodots workflow kā `interaction`, `type`, `data`, sanitizēti `headers`, `triggered_by`, `trigger_node_id` un `triggered_at`. Heym pirms izpildes pārbauda pieprasījumu, izmantojot Ed25519 un izvēlēto `discord_trigger` akreditācijas datu aplikācijas publisko atslēgu.

### RabbitMQ

RabbitMQ patērētājs tiek palaists, kad līdera worker tiek inicializēts. Workflow ar `rabbitmq` mezgliem, kuros `rabbitmqOperation === "receive"`, iegūst patērētāju. Ievade ietver `message_data` (body, headers, routing_key utt.) un `triggered_by: "rabbitmq"`.

## Vienlaicības ierobežojums

Darbplūsma ar [vienlaicības ierobežojumu](./webhooks.md#concurrency-limit-and-queued-runs) ievieto rindā ražošanas izpildes no katra iepriekš minētā ieejas punkta, kad tās sloti ir pilni, pēc rindas kārtības (FIFO), visās instancēs. Tas, kā izsaucējs uzzina rezultātu, ir atkarīgs no ieejas punkta:

| Ieejas punkts | Kamēr izpilde gaida |
|---|---|
| Webhook / API | `202 Accepted` ar `execution_id` un statusa URL |
| SSE streaming, Quick Drawer, Portal chat | Straumēšana paliek atvērta un nosūta `queued` notikumus |
| Portal without streaming | Pieprasījums gaida rezultātu |
| MCP | `queued` rezultāts aptaujai ar `heym_execution_status` |
| Cron, IMAP, Gmail, Outlook, Google Drive / Sheets, WebSocket, RabbitMQ, Slack, Discord, Telegram, Heym events, error workflows, Dashboard run widgets | Trigger gaida rezultātu tikpat ilgi, cik gaidītu izpilde citā [instancē](./cluster.md). Izpilde notiek jebkurā gadījumā un tiek ierakstīta vēsturē |

Kad rinda ir pilna, izpilde netiek sākta un vēsturē tā tiek reģistrēta kā `queue_full`. Redaktora testa izpildes, apakš-darbplūsmu izsaukumi ([Execute](../nodes/execute-node.md) node un aģenta darbplūsmas rīki), [Evals](../tabs/evals-tab.md), tērzēšanas veidošanas režīma testa izpildes un pārskatīšanas atsākšanas nekad netiek ievietotas rindā. [Board](../tabs/board-tab.md) karšu izpildes, [File Upload](../nodes/file-upload-trigger-node.md) izpildes, AI asistenta run-workflow rīka palaistās izpildes un brīdinājumu paziņojumu darbplūsmas arī sākas, negaidot brīvu vietu.

## trigger_source

Izpildes vēsture reģistrē `trigger_source` katram ieejas punktam:

| Vērtība | Kad |
|-------|------|
| `"API"` | Webhook / API izsaukums bez precīza header (noklusējums) |
| `"Canvas"` | Palaide no workflow redaktora kanvas |
| `"Quick Drawer"` | Palaide no redaktora quick-drawer paneļa, tostarp failu izpildes, kas augšupielādētas no tā nomešanas zonas |
| `"cron"` | Cron grafiks |
| `"imap"` | IMAP trigger pārvaldnieks |
| `"gmail"` | Gmail trigeru pārvaldnieks |
| `"outlook"` | Outlook trigeru pārvaldnieks |
| `"websocket"` | Izejošais WebSocket trigger pārvaldnieks |
| `"file_upload"` | Faila augšupielādes trigger augšupielādes endpoint (saites, kas izveidotas caur HTTP, MCP vai audeklu) |
| `"dashboard"` | Informācijas paneļa logrīku izpildes un augšupielādes no failu nomešanas logrīka |
| `"telegram"` | Telegram bota webhook |
| `"Discord"` | Discord mijiedarbības webhook |
| `"MCP"` | MCP rīka izsaukums |
| `"portal"` | Portal izpilde |
| `"dashboard_chat"` | AI asistenta chat |
| `"AI Agents"` | Apakš-workflow, ko izsauc AI aģenta mezgls |
| `"SUB_WORKFLOW"` | Apakš-workflow, ko izsauc Execute Workflow mezgls |
| custom | Jebkura vērtība, kas nosūtīta `X-Trigger-Source` header vai `trigger_source` query/body param |
| (nav iestatīts) | RabbitMQ patērētājs |

## Ievades pēc trigger

- **HTTP/Webhook**: `body`, `headers`, `query` no pieprasījuma
- **Cron**: `{"triggered_by": "cron"}`
- **Telegram**: `update` + `message` + neobligāts `callback_query` + sanitizēti `headers` + `triggered_by: "telegram"` + `trigger_node_id` + `triggered_at`
- **Discord**: `interaction` + `type` + `data` + sanitizēti `headers` + `triggered_by: "Discord"` + `trigger_node_id` + `triggered_at`
- **IMAP**: `email` + `triggered_by: "imap"` + `trigger_node_id` + `triggered_at`
- **Gmail**: `email` (ar `id`, `threadId` un `labelIds`) + `triggered_by: "gmail"` + `trigger_node_id` + `triggered_at`
- **Outlook**: `email` (ar `id`, `conversationId`, `folderId` un `flagged`) + `triggered_by: "outlook"` + `trigger_node_id` + `triggered_at`
- **WebSocket**: `eventName` + `url` + `triggered_by: "websocket"` + `message` / `connection` / `close`
- **Faila augšupielāde**: `file` + `uploaded_at` + `triggered_by: "file_upload"`
- **RabbitMQ**: `message_data` + `triggered_by: "rabbitmq"`
- **Slack**: `event` (pilns Slack notikuma objekts) + `headers` (sanitizēti) + `triggered_by: "Slack"` + `trigger_node_id`
- **Portal**: `body.inputs` + neobligāts `conversation_history`

## Saistītie

- [Webhooks](./webhooks.md) – Webhook TTL, kešatmiņa, pieprasījumu limits, autentifikācija
- [Workflow struktūra](./workflow-structure.md) – Mezgli un savienojumi
- [Mezglu tipi](./node-types.md) – [Ievade](../nodes/input-node.md), [Cron](../nodes/cron-node.md), [Telegram Trigger](../nodes/telegram-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [Heym Trigger](../nodes/heym-trigger-node.md), [WebSocket Trigger](../nodes/websocket-trigger-node.md), [Faila augšupielādes trigger](../nodes/file-upload-trigger-node.md), [RabbitMQ](../nodes/rabbitmq-node.md)
- [Discord Trigger](../nodes/discord-trigger-node.md) – Discord mijiedarbības webhook trigger
- [Ātrā sākšana](../getting-started/quick-start.md) – Izveidojiet workflow ar Ievadi
- [Portal](./portal.md) – Portal trigger un chat UI
- [Izpildes vēsture](./execution-history.md) – Skatīt iepriekšējās palaides un trigger_source
