# SSE-streaming

Workflows kunnen uitvoeringsgebeurtenissen in realtime streamen met Server-Sent Events (SSE).

## Endpoint

`POST /api/workflows/{workflow_id}/execute/stream`

Dit endpoint gebruikt dezelfde workflow-authenticatie, snelheidsbeperking en regels voor response-caching als het standaard execute-endpoint dat is gedocumenteerd in [Webhooks](./webhooks.md).

## SSE inschakelen in het cURL-dialoogvenster

Open het dialoogvenster **Run with cURL** in de editor en schakel **SSE Streaming** in.

Indien ingeschakeld, doet Heym het volgende:

- schakelt het gegenereerde commando van `/execute` over naar `/execute/stream`
- voegt `--no-buffer` toe zodat gestreamde gebeurtenissen onmiddellijk in de terminaluitvoer verschijnen
- voegt `Accept: text/event-stream` toe
- laat u per node `node_start`-berichten direct in het dialoogvenster configureren

## Gebeurtenisprotocol

Elk SSE-frame is newline-gescheiden JSON met het voorvoegsel `data: `.

| Gebeurtenistype | Wanneer het wordt verzonden | Belangrijkste velden |
|------------|--------------------|------------|
| `queued` | De workflow heeft de [gelijktijdigheidslimiet](./webhooks.md#concurrency-limit-and-queued-runs) bereikt; opnieuw verzonden wanneer de positie van de run verandert | `execution_id`, `position`, `size`, `running`, `limit` |
| `execution_started` | Onmiddellijk nadat het verzoek is geaccepteerd, of wanneer een run in de wachtrij start | `execution_id`, `server_now_ms` |
| `node_start` | Vlak voordat een node met de uitvoering begint | `node_id`, `node_label`, `started_at_ms`, optioneel `message` |
| `node_retry` | Wanneer een node opnieuw probeert | `node_id`, `attempt`, `max_attempts` |
| `node_complete` | Nadat een node is voltooid | `node_id`, `node_label`, `status`, `output`, `execution_time_ms` |
| `final_output` | Wanneer een Output-node vroegtijdig terugkeert | `node_label`, `output` |
| `execution_complete` | Nadat de workflow is beëindigd | `status`, `outputs`, `execution_time_ms` |

### Uitvoeringen in de wachtrij

Wanneer de workflow de gelijktijdigheidslimiet heeft bereikt, blijft de stream open en verzendt deze `queued`-gebeurtenissen terwijl de run wacht. Een in de wachtrij geplaatste run wordt uitgevoerd in de achtergrond-worker, mogelijk in een ander proces, waardoor de stream `execution_started` bevat wanneer de run start en `execution_complete` wanneer deze eindigt, maar geen tussentijdse `node_start`, `node_complete` of token-gebeurtenissen. De `execution_complete` bevat een lege `node_results`; open de run in de [Uitvoeringsgeschiedenis](./execution-history.md) voor knooppuntdetails. Het sluiten van de verbinding annuleert een run in de wachtrij niet. Wanneer de wachtrij vol is, wordt het verzoek beantwoord met `429` voordat de stream opent.

## Startberichten per node

Het cURL-dialoogvenster slaat SSE-instellingen op de workflow zelf op:

- **Send start** bepaalt of een `node_start`-gebeurtenis een `message` bevat
- **Start message** is standaard `[START] {nodeLabel}`
- het wissen van een aangepast bericht valt terug op de standaardtekst
- `node_complete` wordt altijd verzonden en bevat altijd de node-uitvoer

Voorbeeld van opgeslagen configuratie:

```json
{
  "node-uuid-llm": {
    "send_start": true,
    "start_message": "[START] Draft reply"
  },
  "node-uuid-http": {
    "send_start": false,
    "start_message": null
  }
}
```

## cURL-voorbeeld

```bash
curl -X POST --no-buffer \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "Authorization: Bearer <your-access-token>" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute/stream" \
  -d '{"message":"Hello"}'
```

Voorbeeld van een gebeurtenisstroom:

```text
data: {"type":"execution_started","execution_id":"...","server_now_ms":1735660800000}

data: {"type":"node_start","node_id":"...","node_label":"LLM","started_at_ms":1735660800000,"message":"[START] LLM"}

data: {"type":"node_complete","node_id":"...","node_label":"LLM","status":"success","output":{"text":"Hello world"},"execution_time_ms":312}

data: {"type":"execution_complete","status":"success","outputs":{"LLM":{"text":"Hello world"}},"execution_time_ms":315}
```

## Beveiligingsopmerkingen

- `anonymous`-, `jwt`- en `header_auth`-workflows gedragen zich hetzelfde als het reguliere webhook-endpoint
- response-caching is nog steeds van toepassing wanneer `cache_ttl_seconds` is geconfigureerd
- workflow-snelheidslimieten zijn nog steeds van toepassing wanneer `rate_limit_requests` en `rate_limit_window_seconds` zijn geconfigureerd
- de eigen testruns van de editor omzeilen zowel de cache als de snelheidsbeperking, op dezelfde manier als voor `/execute`; een `test_run=true` van een andere aanroeper wordt als een normale aanroep uitgevoerd

## Gerelateerd

- [Webhooks](./webhooks.md) – Standaard execute-endpoint en cURL-dialoogvenster
- [Parallel Execution](./parallel-execution.md) – Hoe streaming past in de DAG-scheduler van Heym
- [Canvas Features](./canvas-features.md) – Editor-besturingselementen waaronder Run with cURL
- [Security](./security.md) – Authenticatie en omgang met secrets

## File uploads and run widgets

`POST /api/file-intake/u/{token}` (multipart) and
`POST /api/dashboards/widgets/{widget_id}/run` (JSON inputs) accept
`Accept: text/event-stream`. They send an immediate SSE comment and a heartbeat every
15 seconds while the workflow runs, followed by one JSON event:

```text
data: {"type":"result","result":{"run_id":"...","status":"success","output":{}}}
```

A failure after streaming starts sends `{"type":"error","status":500,"detail":"..."}`.
Validation and access refusals before streaming keep their HTTP status. Without that
Accept header, these endpoints keep their existing JSON response. A disconnected
listener does not cancel a run that has already started; check execution history
before submitting it again. File runs and run widgets appear in active executions
while running and retain the same execution ID in history.
