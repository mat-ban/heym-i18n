# Triggers

Workflows se začenjajo z **trigger vozlišči** ali **vhodnimi točkami**. Vsaka vrsta triggerja ima svoj lasten endpoint ali ozadje proces.

## Trigger Vozlišča

Začetna vozlišča (brez vhodnih robov), ki sprožijo izvajanje:

| Vrsta vozlišča | Opis |
|----------------|------|
| [Input](../nodes/input-node.md) (textInput) | HTTP vhodna točka. Prejema `body`, `headers`, `query` iz zahtev. |
| [Cron](../nodes/cron-node.md) | Deluje po urniku (cron izraz, npr. `0 * * * *` za vsakih 60 minut). |
| [Telegram Trigger](../nodes/telegram-trigger-node.md) | Začne se, ko Telegram pošlje posodobitev webhooka bota na URL specifičen za vozlišče. |
| [Discord Trigger](../nodes/discord-trigger-node.md) | Začne se, ko Discord pošlje webhook prek Interactions API na endpoint specifičen za vozlišče. |
| [IMAP Trigger](../nodes/imap-trigger-node.md) | Preverja IMAP poštni predal in se zažene enkrat za vsak nov zaznan e-poštni naslov. With **Download attachments to Drive** on, it downloads each attachment to Heym Drive and outputs `attachments` and `file_ids`. |
| [Gmail Trigger](../nodes/gmail-trigger-node.md) | Povprašuje po poštnem predalu, zavihku ali oznaki Gmail prek Gmail API in se zažene enkrat za vsako novo e-poštno sporočilo. |
| [Outlook Trigger](../nodes/outlook-trigger-node.md) | Povprašuje po poštnem predalu Outlook ali Microsoft 365, osredotočenem nabiralniku ali mapi prek Microsoft Graph in se zažene enkrat za vsako novo ali označeno e-poštno sporočilo. |
| [Heym Trigger](../nodes/heym-trigger-node.md) | Začne se, ko Heym objavi dogodek platforme. Dogodki v enem oknu pošiljanja prispejo skupaj kot niz. |
| [WebSocket Trigger](../nodes/websocket-trigger-node.md) | Odpre odhodno povezavo stranke na zunanji socket in se zažene ob izbranih dogodkih socket. |
| [File Upload Trigger](../nodes/file-upload-trigger-node.md) | Ustvari enkratno URL za nalaganje in se zažene, ko klicatelj pošlje velik multipart datoteko. |
| [RabbitMQ](../nodes/rabbitmq-node.md) (prejmi) | Začne se, ko se sporočilo porabi iz RabbitMQ čakalne vrste. |
| [Slack Trigger](../nodes/slack-trigger-node.md) | Začne se, ko Slack pošlje dogodek prek Events API webhooka. |

## Vhodne točke

| Trigger | Endpoint / Vir | Avtentikacija |
|---------|----------------|----------------|
| **Webhook/API** | `POST /api/workflows/{id}/execute` | `anonymous` / `jwt` / `header_auth` |
| **MCP** | `POST /api/mcp/tools/call`, `/message`, `/sse` | `X-MCP-Key` header ali `Authorization: Bearer` (samo glave) |
| **Portal** | `POST /api/portal/{slug}/execute` | Portal sejni token |
| **Board** | [Board](../tabs/board-tab.md) premik kartice / nadaljevanje izvajanja v stolpec z verigo workflow (`trigger_source="board"`) | JWT (izvaja se kot uporabnik, ki je kartico premaknil, zagnal ali nanjo odgovoril) |
| **Cron** | Cron načrtovalnik (deluje vsakih 60s, ocenjuje cron izraze) | N/A |
| **IMAP** | IMAP upravljalec triggerjev (vodilni delavec, interval preverjanja na vozlišču) | IMAP uporabniško ime/geslo |
| **Gmail** | Upravitelj triggerjev Gmail (leader worker, interval poizvedovanja na vozlišče) | Poverilnica OAuth2 Gmail |
| **Outlook** | Upravitelj triggerjev Outlook (leader worker, interval poizvedovanja na vozlišče) | Poverilnica OAuth2 Outlook Mail |
| **WebSocket** | Odhodni WebSocket upravljalec triggerjev (vodilni delavec, trajne povezave strank) | Neobvezne glave na vozlišču |
| **File Upload** | `POST /api/file-intake/u/{token}` po tem, ko je slot ustvarjen | Enkratni token za zmožnost |
| **RabbitMQ** | RabbitMQ porabnik (vodilni delavec) | N/A |
| **Slack** | `POST /api/slack/webhook/{node_id}` | HMAC-SHA256 podpisni skrivni ključ |
| **Discord** | `POST /api/discord/webhook/{node_id}` | Ed25519 javni ključ aplikacije |
| **Telegram** | `POST /api/telegram/webhook/{node_id}` | Neobvezni `x-telegram-bot-api-secret-token` |
| **Editor** | Enako kot Webhook, prek `workflowStore.executeWorkflow` | JWT |

### Webhook / API

- **Endpoint**: `POST /api/workflows/{workflow_id}/execute`
- **Vhod**: Telo zahteve se prenese kot `body` na textInput vozlišča
- **Način telesa**: Workflows lahko uporabljajo `defined` polja oblikovana primera ali `generic` surove JSON primere v urejevalniku in cURL dialogu
- **Avtentikacija**: Konfigurirana na podlagi workflow (`auth_type`, `allow_anonymous`)

Oglejte si [Webhooks](./webhooks.md) za podrobnosti o TTL, predpomnjenju, omejevanju hitrosti in avtentikaciji.

### MCP

Workflows z `mcp_enabled=true` se pojavijo kot orodja za MCP odjemalce. Ime orodja izhaja iz imena workflow. Oglejte si [MCP Tab](../tabs/mcp-tab.md).

### Portal

Javna chat UI na `/chat/{slug}`. Oglejte si [Portal](./portal.md) za podrobnosti.

### Cron

Cron načrtovalnik deluje vsakih 60 sekund, najde workflows z aktivnimi `cron` vozlišči, ocenjuje cron izraze in izvaja ujemajoče se workflows. Vhod vključuje `{"triggered_by": "cron"}`.

### IMAP

IMAP upravljalec triggerjev deluje v vodilnem delavcu in preverja aktivna `imapTrigger` vozlišča na njihovem konfiguriranem `pollIntervalMinutes`. Vsako vozlišče shranjuje IMAP kazalec (`UIDVALIDITY` + zadnji videni UID). Vhod vključuje `email`, `triggered_by: "imap"`, `trigger_node_id` in `triggered_at`. Kazalka beleži tudi, kateremu poštnemu predalu pripada; usmeritev vozlišča na drug predal vzpostavi novo izhodišče.

### Gmail

Upravitelj triggerjev Gmail se izvaja v leader workerju in preverja aktivna vozlišča `gmailTrigger` glede na njihov konfigurirani `pollIntervalMinutes`. Vsako vozlišče v bazi podatkov hrani kazalko: id zgodovine Gmail, do katerega je prebralo, in račun, ki mu pripada. Vsako e-poštno sporočilo prevzame s premikom kazalke pred začetkom njegove izvedbe, zato se izvede samo enkrat v vseh workerjih in instancah. Vhod vključuje `email` (z Gmail `id`, `threadId` in `labelIds`), `triggered_by: "gmail"`, `trigger_node_id` in `triggered_at`. Po začetku izvedbe se uporabi dejanje vozlišča po izvedbi (označi kot prebrano, arhiviraj, premakni v Smeti). Ob vklopljenem **Download attachments to Drive** vozlišče triggerja med izvedbo znova pridobi e-poštno sporočilo po njegovem Gmail id, zato te izvedbe ostanejo na [glavni instanci](./cluster.md).

### Outlook

Upravitelj triggerjev Outlook se izvaja v leader workerju in preverja aktivna vozlišča `outlookTrigger` glede na njihov konfigurirani `pollIntervalMinutes`. Microsoft Graph nima id zgodovine za celoten poštni predal, zato vsako vozlišče v bazi podatkov hrani majhen posnetek: privzeto čas prejema, do katerega je prebralo, plus e-poštna sporočila, videna v zadnjih 10 minutah, in pri **Flagged email only** označena e-poštna sporočila predala. Vsako e-poštno sporočilo prevzame z ažuriranjem posnetka pred začetkom njegove izvedbe, zato se izvede samo enkrat v vseh workerjih in instancah; če se izvedba ne more začeti, se posnetek obnovi in naslednja poizvedba poskusi znova. Vhod vključuje `email` (z Outlook `id`, `conversationId`, `folderId` in `flagged`), `triggered_by: "outlook"`, `trigger_node_id` in `triggered_at`. Po začetku izvedbe se uporabi dejanje vozlišča po izvedbi (označi kot prebrano, premakni v Arhiv, premakni v Izbrisane elemente). Ob vklopljenem **Download attachments to Drive** vozlišče triggerja med izvedbo znova pridobi e-poštno sporočilo po njegovem Outlook id, zato te izvedbe ostanejo na [glavni instanci](./cluster.md).

### Heym Platform Events

Heym dispatcher dogodkov preverja `heym_events` dnevnik vsakih 5 sekund in dostavlja ujemajoče se dogodke aktivnim `heymTrigger` vozliščem. Dostava se zahteva za (dogodek, workflow, vozlišče) prek edinstvene omejitve, tako da se dogodek sproži natančno enkrat na naročenem vozlišču v vseh delavcih, kontejnerjih in strojih. Vsak dogodek, zahtevan v enem prehodu, se dostavi v enem izvajanju: vhod vključuje `events` (vedno niz, najstarejši prvi), `count`, `triggered_by: "heym_event"`, `trigger_node_id` in `triggered_at`. Samo dogodki, objavljeni v zadnjih 5 minutah, se pošiljajo, kar preprečuje ponovni predvajanje zamude; dogodki se hranijo 7 dni.

### WebSocket

Upravljalec WebSocket triggerjev deluje v vodilnem delavcu in ohranja eno odhodno povezavo stranke za vsako aktivno [WebSocket Trigger](../nodes/websocket-trigger-node.md) vozlišče. Lahko sproži izvajanja za `onMessage`, `onConnected` in `onClosed`. Vhod vključuje `eventName`, `url`, `triggered_by: "websocket"`, `trigger_node_id` in eno od `message`, `connection` ali `close`.
### Naložitev datoteke

[File Upload Trigger](../nodes/file-upload-trigger-node.md) ustvari enkratno naložitveno mesto z omejenim časom veljavnosti (TTL), ko se workflow aktivira preko API, MCP ali platna. Naložitev multipart form data na `POST /api/file-intake/u/{token}` porabi to mesto, shrani datoteko kot datoteko na Drive-u in sinhrono zažene workflow. Vhod vključuje `file`, `uploaded_at`, `triggered_by: "file_upload"` in metapodatke o naložitvi.

### Telegram

Telegram pošilja posodobitve webhook za bota na `POST /api/telegram/webhook/{node_id}`. Payload se prenese v workflow kot `update`, `message`, neobvezni `callback_query`, očiščeni `headers`, `triggered_by`, `trigger_node_id` in `triggered_at`. Če izbrane poverilnice vsebujejo skrivni token, Heym preveri `x-telegram-bot-api-secret-token` pred izvedbo.

### Discord

Discord pošilja interakcijske webhooke na `POST /api/discord/webhook/{node_id}`. Payload se prenese v workflow kot `interaction`, `type`, `data`, očiščeni `headers`, `triggered_by`, `trigger_node_id` in `triggered_at`. Heym preveri zahtevo z uporabo Ed25519 in javnega ključa aplikacije izbrane `discord_trigger` poverilnice pred izvedbo.

### RabbitMQ

Porabnik RabbitMQ se zažene, ko se vodilni delavec inicializira. Workflows z `rabbitmq` vozlišči, kjer `rabbitmqOperation === "receive"`, pridobijo porabnika. Vhod vključuje `message_data` (telo, glave, routing_key itd.) in `triggered_by: "rabbitmq"`.

## Omejitev sočasnosti

Workflow z [omejitvijo sočasnosti](./webhooks.md#concurrency-limit-and-queued-runs) uvrsti produkcijske zagone iz vsake zgornje vhodne točke v čakalno vrsto, ko so njegove reže polne, po načelu prvi noter, prvi ven, na vseh instancah. Kako klicatelj izve za rezultat, je odvisno od vhodne točke:

| Vhodna točka | Medtem ko zagon čaka |
|---|---|
| Webhook / API | `202 Accepted` z `execution_id` in URL-jem stanja |
| SSE streaming, Quick Drawer, Portal chat | Pretok ostane odprt in pošilja dogodke `queued` |
| Portal without streaming | Zahteva čaka na rezultat |
| MCP | Rezultat `queued` za poizvedovanje z `heym_execution_status` |
| Cron, IMAP, Gmail, Outlook, Google Drive / Sheets, WebSocket, RabbitMQ, Slack, Discord, Telegram, Heym events, error workflows, Dashboard run widgets | Trigger čaka na rezultat tako dolgo, kot bi čakal zagon na drugi [instanci](./cluster.md). Zagon se v vsakem primeru izvede in zapiše v zgodovino |

Ko je čakalna vrsta polna, se zagon ne začne in zgodovina ga zabeleži kot `queue_full`. Testni zagoni v urejevalniku, klici pod-workflowov (vozlišče [Execute](../nodes/execute-node.md) in orodja agenta za workflow), [Evals](../tabs/evals-tab.md), testni zagoni v načinu gradnje klepeta ter nadaljevanja po pregledu se nikoli ne uvrstijo v čakalno vrsto. Zagoni kartic na [Board](../tabs/board-tab.md), zagoni [File Upload](../nodes/file-upload-trigger-node.md), zagoni, ki jih sproži orodje run-workflow pomočnika AI, in opozorilni obvestilni workflowi se prav tako zaženejo brez čakanja na prosto režo.

## trigger_source

Zgodovina izvajanja beleži `trigger_source` za vsak vhodni točki:

| Vrednost | Kdaj |
|----------|------|
| `"API"` | Webhook / API klic brez izrecne glave (privzeto) |
| `"Canvas"` | Zagon iz platna urejevalnika workflow |
| `"Quick Drawer"` | Zagon iz hitrega predala urejevalnika, vključno z zagoni datotek, naloženih iz njegovega območja za odlaganje |
| `"cron"` | Cron načrtovalnik |
| `"imap"` | IMAP upravljalnik sprožilcev |
| `"gmail"` | Upravitelj triggerjev Gmail |
| `"outlook"` | Upravitelj triggerjev Outlook |
| `"websocket"` | Izhodni WebSocket upravljalnik sprožilcev |
| `"file_upload"` | Vhodna točka za File Upload Trigger (povezave, ustvarjene prek HTTP, MCP ali platna) |
| `"dashboard"` | Zagoni gradnikov nadzorne plošče in nalaganja iz gradnika za odlaganje datotek |
| `"telegram"` | Webhook za Telegram bota |
| `"Discord"` | Webhook za interakcije Discord |
| `"MCP"` | Klic orodja MCP |
| `"portal"` | Izvršitev iz portala |
| `"dashboard_chat"` | Klepet z AI pomočnikom |
| `"AI Agents"` | Pod-workflow, ki ga aktivira vozlišče AI agenta |
| `"SUB_WORKFLOW"` | Pod-workflow, ki ga aktivira vozlišče Execute Workflow |
| custom | Kakršna koli vrednost, poslana v `X-Trigger-Source` glavi ali `trigger_source` poizvedbi/telesnem parametru |
| (ni nastavljeno) | Porabnik RabbitMQ |

## Vhodi po sprožilcu

- **HTTP/Webhook**: `body`, `headers`, `query` iz zahteve
- **Cron**: `{"triggered_by": "cron"}`
- **Telegram**: `update` + `message` + neobvezni `callback_query` + očiščeni `headers` + `triggered_by: "telegram"` + `trigger_node_id` + `triggered_at`
- **Discord**: `interaction` + `type` + `data` + očiščeni `headers` + `triggered_by: "Discord"` + `trigger_node_id` + `triggered_at`
- **IMAP**: `email` + `triggered_by: "imap"` + `trigger_node_id` + `triggered_at`
- **Gmail**: `email` (vključno z `id`, `threadId` in `labelIds`) + `triggered_by: "gmail"` + `trigger_node_id` + `triggered_at`
- **Outlook**: `email` (vključno z `id`, `conversationId`, `folderId` in `flagged`) + `triggered_by: "outlook"` + `trigger_node_id` + `triggered_at`
- **WebSocket**: `eventName` + `url` + `triggered_by: "websocket"` + `message` / `connection` / `close`
- **File Upload**: `file` + `uploaded_at` + `triggered_by: "file_upload"`
- **RabbitMQ**: `message_data` + `triggered_by: "rabbitmq"`
- **Slack**: `event` (celoten Slack objekt dogodka) + `headers` (očistiti) + `triggered_by: "Slack"` + `trigger_node_id`
- **Portal**: `body.inputs` + neobvezna `conversation_history`

## Sorodno

- [Webhooks](./webhooks.md) – TTL webhookov, predpomnjenje, omejitev hitrosti, avtentikacija
- [Struktura Workflow](./workflow-structure.md) – Vozlišča in robovi
- [Vrste vozlišč](./node-types.md) – [Input](../nodes/input-node.md), [Cron](../nodes/cron-node.md), [Telegram Trigger](../nodes/telegram-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [Heym Trigger](../nodes/heym-trigger-node.md), [WebSocket Trigger](../nodes/websocket-trigger-node.md), [File Upload Trigger](../nodes/file-upload-trigger-node.md), [RabbitMQ](../nodes/rabbitmq-node.md)
- [Discord Trigger](../nodes/discord-trigger-node.md) – Webhook sprožilec za interakcije Discord
- [Hitri začetek](../getting-started/quick-start.md) – Ustvarite workflow z Input
- [Portal](./portal.md) – Portal sprožilec in klepet UI
- [Zgodovina izvajanja](./execution-history.md) – Ogled preteklih zagonov in trigger_source
