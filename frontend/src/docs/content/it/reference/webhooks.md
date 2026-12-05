# Webhook

I Workflow possono essere attivati tramite webhook HTTP. L'endpoint di esecuzione standard restituisce JSON, mentre la variante in streaming restituisce Server-Sent Events (SSE).

## Endpoint

`POST /api/workflows/{workflow_id}/execute`

Sostituire `{workflow_id}` con l'UUID del workflow. L'URL di base è l'istanza Heym in uso (ad esempio `https://app.heym.ai`).

## Metodo della richiesta

Ogni workflow accetta un solo verbo HTTP, scelto nella finestra cURL dell'editor: `GET`, `POST`, `PUT` o `DELETE`. **`POST` è il valore predefinito**, e ogni workflow creato prima dell'introduzione di questa impostazione lo mantiene, quindi nulla di ciò che funziona oggi cambia.

Chiamare un workflow con un verbo diverso restituisce `405 Method Not Allowed` con un header `Allow` che indica quello configurato:

```
$ curl -X POST "https://your-host/api/workflows/<workflow-id>/execute"
HTTP/1.1 405 Method Not Allowed
Allow: GET
```

Un'eccezione: le esecuzioni di test dell'editor stesso saltano il controllo. Il pulsante **Run** e il pannello di debug inviano `?test_run=true` da una sessione autenticata che può aprire il workflow, così un workflow impostato su `GET` resta testabile dall'interno del prodotto. Per qualsiasi altro chiamante, `test_run=true` viene controllato come una chiamata normale.

### Metodi senza body

`GET` e `DELETE` non trasportano alcun body di richiesta. Gli input provengono invece dalla query string e vengono letti con `$input.query.<name>`:

```
curl -X GET "https://your-host/api/workflows/<workflow-id>/execute?name=Ada"
```

La finestra cURL nasconde l'editor del body di richiesta e rimuove l'header `Content-Type` per questi due metodi.

Abbinare `GET` a un [HTML output mapper](../nodes/html-output-mapper-node.md) per servire una pagina che un browser possa aprire direttamente.

## Endpoint di streaming

`POST /api/workflows/{workflow_id}/execute/stream`

Utilizzare l'endpoint di streaming quando si desiderano eventi di esecuzione incrementali invece di una singola risposta JSON. Consultare [SSE Streaming](./sse-streaming.md) per il protocollo degli eventi e la configurazione del messaggio di avvio per ciascun nodo.

## Formato della richiesta

Il body della richiesta viene passato come `body` ai nodi [Input](../nodes/input-node.md). Heym accetta entrambe le forme di richiesta:

- **JSON raw** – ad esempio `{"userId": "123", "action": "create"}`
- **Formato wrapped** – `{"inputs": {...}, "test_run": false}`
- **Form-encoded** – `application/x-www-form-urlencoded`, come lo inviano Twilio, i comandi slash di Slack e Mailgun. I campi arrivano come oggetto (`$input.body.From`, `$input.body.Body`); un campo inviato più di una volta è una lista.


Quando si usa il formato incapsulato, `inputs` viene estratto e passato come `body`. `test_run` contrassegna l'esecuzione di test dell'editor stesso, che salta il limite di frequenza e la cache delle risposte e usa gli output bloccati dei nodi. Conta solo da una sessione autenticata che può aprire il workflow; per qualsiasi altro chiamante la richiesta viene eseguita come una normale chiamata di produzione. Puoi anche inviare `?test_run=true` come parametro di query quando pubblichi JSON non elaborato.

## Modalità del body di richiesta

Ogni workflow dispone di un'impostazione `webhook_body_mode` che controlla come l'editor costruisce le richieste di esempio:

| Modalità | Comportamento |
|------|----------|
| **defined** | L'editor e la finestra cURL costruiscono il body di esempio a partire dai campi del nodo Input del workflow e mantengono le chiavi vuote nel payload JSON. I payload cURL esistenti in stile defined continuano a funzionare. |
| **generic** | L'editor e la finestra cURL utilizzano un body JSON libero. Il body della richiesta viene passato così com'è, in modo che le app esterne possano inviare la propria forma di payload fissa. |

L'API di esecuzione resta retrocompatibile in entrambe le modalità. Le richieste JSON raw e wrapped `{ "inputs": ... }` sono comunque accettate in entrambi i casi.

Gli header e i query param sono disponibili nelle espressioni come `$input.headers` e `$input.query`. Le chiavi degli header sono convertite in minuscolo.

## Autenticazione

Configurabile per ciascun workflow nell'editor (impostazioni del workflow). L'autenticazione viene verificata prima dell'esecuzione.

| auth_type | Comportamento |
|-----------|----------|
| **anonymous** | Nessuna autenticazione richiesta. Chiunque può chiamare l'endpoint. |
| **jwt** | Token Bearer richiesto. Accetta sia un token di sessione utente (l'utente deve avere accesso al workflow) sia un [Execution Token](./execution-tokens.md) con scope creato per questo workflow. |
| **header_auth** | Un header personalizzato deve corrispondere. Impostare `auth_header_key` (ad esempio `X-API-Key`) e `auth_header_value`. |

Per `header_auth`, il valore dell'header della richiesta deve corrispondere esattamente al valore configurato. Gli utenti JWT con accesso al workflow possono comunque chiamare senza l'header personalizzato.

Per `jwt`, gli [Execution Token](./execution-tokens.md) sono il modo consigliato per chiamare i workflow da sistemi esterni — hanno scope limitato a un singolo workflow e possono essere revocati in modo indipendente.

## Cache delle risposte

Configurare `cache_ttl_seconds` per ciascun workflow. Quando impostato e maggiore di 0:

- **Chiave di cache**: hash SHA256 di `workflow_id` + `body` + `query`
- **Cache hit**: restituisce immediatamente con `status: "cached"` e gli output in cache
- **Cache set**: solo dopo un'esecuzione riuscita (`status: "success"`)
- **Archiviazione**: supportata da Postgres e condivisa tra i worker del backend

| Impostazione | Effetto |
|---------|--------|
| `cache_ttl_seconds` = 0 o null | Cache disabilitata |
| `cache_ttl_seconds` > 0 | Risposte in cache per questo numero di secondi |

Le esecuzioni di test dell'editor stesso saltano la cache (nessuna lettura, nessuna scrittura). Un `test_run=true` di qualsiasi altro chiamante la legge e la scrive come una chiamata normale.

Quando la cache delle risposte è abilitata nella finestra cURL, **Clear cache** rimuove immediatamente le risposte in cache del workflow corrente.

## Rate Limiting

Configurabile per ciascun workflow: `rate_limit_requests` e `rate_limit_window_seconds`.

- **Ambito**: per `workflow_id` + IP del client (sliding window)
- **Superamento**: HTTP 429 con header `Retry-After`
- **Header**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

| Impostazione | Descrizione |
|---------|-------------|
| `rate_limit_requests` | Numero massimo di richieste consentite nella finestra |
| `rate_limit_window_seconds` | Durata della finestra in secondi |

Le esecuzioni di test dell'editor stesso saltano il limite di frequenza. Un `test_run=true` inviato senza una sessione autenticata che può aprire il workflow è soggetto al limite di frequenza come qualsiasi altra chiamata.

<a id="concurrency-limit-and-queued-runs"></a>

## Limite di concorrenza ed esecuzioni in coda

Un workflow può limitare il numero di esecuzioni di produzione eseguite contemporaneamente. Attivi **Limite di concorrenza** nel pannello **Properties** a livello di workflow e imposti **Esecuzioni simultanee massime**. Solo il proprietario del workflow può modificarlo; i collaboratori lo vedono in sola lettura. Il limite è disattivato per impostazione predefinita.

Quando il limite viene raggiunto, le nuove esecuzioni attendono in una coda FIFO (first-in, first-out). Ciò copre ogni punto di ingresso in produzione: questo endpoint, l'[endpoint di streaming](./sse-streaming.md), il [Portal](./portal.md), il [Quick Drawer](./quick-drawer.md), [MCP](../tabs/mcp-tab.md) e ogni [trigger](./triggers.md). Le esecuzioni di test dell'editor si avviano sempre immediatamente e non occupano uno slot. L'invio di `test_run=true` senza una sessione autenticata autorizzata ad aprire il workflow non salta la coda.

| Impostazione | Descrizione |
|---|---|
| `concurrency_limit` | Esecuzioni di produzione consentite contemporaneamente. `0` disattiva il limite |
| `concurrency_max_queue` | Opzionale. Esecuzioni a cui è consentito attendere contemporaneamente. Vuoto indica nessun limite |
| `concurrency_max_wait_seconds` | Opzionale. Un'esecuzione che attende più a lungo viene registrata come `expired`. Vuoto indica che attende per tutto il tempo necessario |

### 202 Accepted

Una chiamata che si avvia immediatamente si comporta esattamente come descritto in Formato della Risposta. Una chiamata che deve attendere riceve immediatamente `202 Accepted`, indipendentemente da quanto indicato da `X-Simple-Response`, con un'intestazione `Location` che punta al suo URL di stato:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "status_url": "https://heym.example.com/api/workflows/{workflow_id}/executions/{execution_id}/status",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "status_token": "..."
}
```

| Campo | Descrizione |
|---|---|
| `queue.position` | Posizione di questa esecuzione nella fila, a partire da 1 |
| `queue.size` | Esecuzioni attualmente in attesa |
| `queue.running` | Esecuzioni che occupano attualmente uno slot |
| `queue.limit` | Limite di concorrenza del workflow |
| `status_token` | Workflow anonimi e workflow con [cronologia di esecuzione crittografata](./run-history-encryption.md). Restituito una sola volta, in questa risposta |

### Status URL

`GET /api/workflows/{workflow_id}/executions/{execution_id}/status` risponde con lo stato dell'esecuzione. Lo chiami con le stesse credenziali che hanno avviato l'esecuzione: una sessione o un JWT, un [token di esecuzione](./execution-tokens.md) o l'intestazione personalizzata del workflow. Un workflow anonimo non ha credenziali da verificare, pertanto invii il `status_token` fornito dal 202 nell'intestazione `X-Heym-Run-Token`. Il token non viene mai letto dalla query string. Un token errato o mancante riceve `404`, esattamente come un'esecuzione sconosciuta.

Per un workflow con [cronologia di esecuzione crittografata](./run-history-encryption.md), gli output vengono restituiti solo quando la richiesta include anche il `status_token` dell'esecuzione in `X-Heym-Run-Token`, qualunque credenziale venga usata. Senza di esso, il body contiene lo stato, `encrypted: true` e `outputs: null`.

```json
{
  "execution_id": "...",
  "workflow_id": "...",
  "status": "success",
  "queue": null,
  "outputs": { "done": { "result": "ok" } },
  "error": null,
  "execution_time_ms": 5120
}
```

| `status` | Significato (un'esecuzione che deve attendere uno slot di concorrenza riceve invece la [risposta 202](#202-accepted)) |
|---|---|
| `queued` | In attesa di uno slot; `queue` ne mostra la posizione |
| `running` | Dispone di uno slot ed è in esecuzione |
| `success` / `error` | Completato; `outputs` ed `error` sono valorizzati |
| `pending` | Sospeso per [revisione umana](./human-in-the-loop.md) |
| `cancelled` | Annullato dalla [Cronologia delle esecuzioni](./execution-history.md) |
| `expired` | Ha atteso più a lungo di `concurrency_max_wait_seconds` e non è mai stato eseguito |

Effettui un sondaggio ogni pochi secondi fino a quando lo stato non è più `queued` né `running`. Un'esecuzione in coda viene eseguita anche se nessuno effettua richieste di stato.

### Coda piena

Quando `concurrency_max_queue` è impostato e vi sono già così tante esecuzioni in attesa, la chiamata viene respinta con `429 Concurrency queue is full` e una voce `queue_full` nella cronologia di esecuzione. Nessuna operazione viene accodata.

## Formato della Risposta

L'endpoint restituisce JSON:

```json
{
  "workflow_id": "uuid",
  "status": "success",
  "outputs": { ... },
  "execution_time_ms": 123
}
```

| Campo | Descrizione |
|-------|-------------|
| `workflow_id` | UUID del Workflow |
| `status` | `success`, `error`, `cached` o `rate_limited` |
| `outputs` | Output dei nodi terminali. Con un singolo [JSON output mapper](../nodes/json-output-mapper-node.md) come unico terminale, il corpo della risposta è quell'oggetto mappato al livello superiore (risposte JSON semplici predefinite). In caso contrario, include [Output](../nodes/output-node.md) e altri terminali identificati tramite label. |
| `execution_time_ms` | Tempo di esecuzione in millisecondi (0 per cached/rate_limited) |

In caso di errore, `outputs` può contenere i dettagli dell'errore. Un nodo [Throw Error](../nodes/throw-error-node.md) può impostare un codice di stato HTTP personalizzato (4xx/5xx).

## Dialogo Run with cURL

Il pulsante della barra degli strumenti **Run with cURL** (in alto a destra nell'editor, icona `cURL`) apre un dialogo che genera e copia un comando cURL pronto all'uso per il workflow corrente.

### Funzionalità

| Campo | Descrizione |
|-------|-------------|
| **Request Body Mode** | Scegliere **Defined** o **Generic**. Generic mantiene il body come JSON grezzo invece di modellarlo a partire dai campi Input. |
| **Authentication** | Scegliere Anonymous, JWT Token o Header Auth. Imposta l'header di autenticazione corretto nel comando. Quando è selezionato JWT Token, il dialogo mostra un gestore di [Execution Token](./execution-tokens.md) — creare o selezionare un token per incorporarlo direttamente nel comando. |
| **Header Key / Value** | Visibile quando è selezionato Header Auth. Precompilato dalle impostazioni di autenticazione del workflow. |
| **Response Cache** | Minuti di cache per risposte identiche (0 = disabilitato). Le modifiche vengono salvate nel workflow. Quando abilitato, **Clear cache** elimina immediatamente le risposte in cache. |
| **Rate Limit** | Numero massimo di richieste per finestra temporale. Le modifiche vengono salvate nel workflow. |
| **SSE Streaming** | Cambia il comando in `/execute/stream`, aggiunge `--no-buffer` ed espone le impostazioni del messaggio `node_start` per ciascun nodo. |
| **Body** | Body JSON della richiesta. In modalità Defined è precompilato dai campi [Input](../nodes/input-node.md) e mantiene le chiavi vuote. In modalità Generic è un editor JSON grezzo. |
| **Command** | Anteprima in sola lettura del comando cURL completo. |

Fare clic su **Copy cURL** per copiare il comando negli appunti.

### Esempio

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-secret-value" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"message": "Hello"}'
```

In modalità Generic, i payload annidati rimangono intatti, ad esempio:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"event":{"user":{"id":"123"}}}'
```

Il dialogo rispecchia le impostazioni di autenticazione, modalità body, caching e rate-limit memorizzate nel workflow — modificarle qui aggiorna immediatamente il workflow.

### SSE Streaming nel Dialogo

Abilitare **SSE Streaming** quando si desidera che il comando generato segua l'esecuzione in tempo reale dal terminale.

- L'endpoint cambia da `/execute` a `/execute/stream`
- Il comando aggiunge `--no-buffer` e `Accept: text/event-stream`
- Ogni nodo non-sticky appare in un elenco dove è possibile:
  - abilitare o disabilitare il messaggio `node_start`
  - personalizzare il testo del messaggio di avvio
- Gli eventi `node_complete` vengono sempre emessi e includono l'output completo del nodo

Esempio:

```bash
curl -X POST --no-buffer \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "Authorization: Bearer <your-execution-token>" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute/stream" \
  -d '{"message":"Hello"}'
```

Per il protocollo completo degli eventi e gli esempi, consultare [SSE Streaming](./sse-streaming.md).

## Tagging dell'Origine del Trigger

Ogni esecuzione memorizza un'etichetta `trigger_source` visibile nella [Cronologia delle Esecuzioni](./execution-history.md). Impostarla inviando l'header `X-Trigger-Source` con qualsiasi valore desiderato:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Trigger-Source: my-service" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"message": "Hello"}'
```

Il pulsante **Copy cURL** nel dialogo dell'editor include automaticamente `X-Trigger-Source: API`. È possibile sostituire `API` con qualsiasi valore significativo — `scheduler`, `rabbitmq`, `github-actions`, ecc.

Se l'header non viene inviato, `trigger_source` assume il valore predefinito `"API"` e l'esecuzione viene etichettata come **API** nella cronologia. Sovrascriverlo con qualsiasi valore significativo per il proprio sistema — `scheduler`, `github-actions`, `rabbitmq`, ecc.

## Correlati

- [Execution Tokens](./execution-tokens.md) – JWT con ambito limitato per richiamare i workflow da sistemi esterni
- [SSE Streaming](./sse-streaming.md) – Trasmettere gli eventi dei nodi in tempo reale tramite Server-Sent Events
- [Triggers](./triggers.md) – Tutti i punti di ingresso del workflow, incluso webhook
- [Workflow Structure](./workflow-structure.md) – Nodi e archi
- [Expression DSL](./expression-dsl.md) – Accedere a `$input.body`, `$input.headers`, `$input.query`


### Who counts as the caller

On `/execute` and `/execute/stream`, a caller is someone who chose to run the workflow: a bearer token in the `Authorization` header (API clients, execution tokens), or Heym's own app, which marks its requests with `X-Heym-Client`. The browser's session cookie on its own does not make the visitor the caller. Opening an execute URL from a link, an e-mail or another site while signed in is therefore treated like a call with no session: an `Anonymous` workflow runs in the owner's context, and a `JWT` workflow answers `401`. This keeps a link from running a workflow with the credentials of whoever happens to click it.
