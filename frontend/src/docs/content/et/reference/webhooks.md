# Webhookid

Workflow'sid saab käivitada HTTP webhookide kaudu. Standardne execute endpoint tagastab JSON-i ja streaming-variant tagastab Server-Sent Events (SSE).

## Endpoint

`POST /api/workflows/{workflow_id}/execute`

Asendage `{workflow_id}` workflow UUID-ga. Baas-URL on Teie Heymi instants (nt `https://app.heym.ai`).

## Päringu meetod

Iga workflow aktsepteerib ühte HTTP-verbi, mis valitakse redaktori cURL-dialoogis: `GET`, `POST`, `PUT` või `DELETE`. **`POST` on vaikeväärtus** ja iga workflow, mis loodi enne selle seade olemasolu, säilitab selle, seega miski, mis täna töötab, ei muutu.

Workflow kutsumine erineva verbiga tagastab `405 Method Not Allowed` koos `Allow` päisega, mis nimetab konfigureeritud verbi:

```
$ curl -X POST "https://your-host/api/workflows/<workflow-id>/execute"
HTTP/1.1 405 Method Not Allowed
Allow: GET
```

Üks erand: redaktori enda testkäivitused jätavad kontrolli vahele. **Run** nupp ja silumispaneel saadavad `?test_run=true` sisselogitud seansist, mis saab workflow'd avada, nii et `GET`-ile seatud workflow jääb toote seest testitavaks. Kõigi teiste kutsujate puhul kontrollitakse `test_run=true` nagu tavalist kutset.

### Kehata meetodid

`GET` ja `DELETE` ei sisalda päringu keha. Sisendid tulevad query-stringist ja neid loetakse `$input.query.<name>` kaudu:

```
curl -X GET "https://your-host/api/workflows/<workflow-id>/execute?name=Ada"
```

cURL-dialoog peidab nende kahe meetodi puhul päringu keha redaktori ja eemaldab `Content-Type` päise.

Siduge `GET` [HTML output mapperiga](../nodes/html-output-mapper-node.md), et serveerida lehte, mille brauser saab otse avada.

## Streaming endpoint

`POST /api/workflows/{workflow_id}/execute/stream`

Kasutage streaming-endpointi, kui soovite üksiku JSON-vastuse asemel järkjärgulisi käivitussündmusi. Vaadake [SSE Streaming](./sse-streaming.md), et tutvuda sündmuste protokolli ja iga sõlme algussõnumi konfiguratsiooniga.

## Päringu formaat

Päringu keha edastatakse `body`-na [Input](../nodes/input-node.md) sõlmedele. Heym aktsepteerib mõlemat päringu kuju:

- **Toores JSON** – nt `{"userId": "123", "action": "create"}`
- **Mähitud formaat** – `{"inputs": {...}, "test_run": false}`
- **Form-encoded** – `application/x-www-form-urlencoded`, nii nagu seda saadab Twilio, Slacki kaldkriipsukäsud ja Mailgun. Väljad saabuvad objektina (`$input.body.From`, `$input.body.Body`); rohkem kui korra saadetud väli on loend.


Pakitletud vormingu kasutamisel eraldatakse `inputs` ja edastatakse `body`-na. `test_run` tähistab redaktori enda testkäivitust, mis jätab vahele kiiruspiirangu ja vastuste vahemällu salvestamise ning kasutab kinnitatud sõlmede väljundeid. See loetakse ainult sisselogitud seansist, mis saab workflow'd avada; kõigi teiste kutsujate puhul käivitatakse päring tavalise produktsioonikutsena. `?test_run=true` saate saata ka query-parameetrina, kui postitate toor-JSONi.

## Päringu keha režiimid

Igal workflow'l on `webhook_body_mode` seade, mis kontrollib, kuidas redaktor näidispäringuid koostab:

| Režiim | Käitumine |
|------|----------|
| **defined** | Redaktor ja cURL-dialoog kujundavad näidiskeha workflow Input sõlme väljadest ja säilitavad tühjad võtmed JSON payloadis. Olemasolevad defined-stiilis cURL payloadid töötavad edasi. |
| **generic** | Redaktor ja cURL-dialoog kasutavad vaba vormiga JSON-keha. Päringu keha edastatakse muutmata kujul, et välised rakendused saaksid saata oma fikseeritud payloadi kuju. |

Käivituse API jääb mõlemas režiimis tagasiühilduvaks. Toores JSON ja mähitud `{ "inputs": ... }` päringud on endiselt mõlemal viisil aktsepteeritud.

Päised ja query-parameetrid on avaldistes saadaval kui `$input.headers` ja `$input.query`. Päise võtmed on väiketähtedeks teisendatud.

## Autentimine

Konfigureeritakse iga workflow jaoks redaktoris (workflow seaded). Autentimist kontrollitakse enne käivitamist.

| auth_type | Käitumine |
|-----------|----------|
| **anonymous** | Autentimist ei nõuta. Igaüks saab endpointi kutsuda. |
| **jwt** | Bearer token on nõutud. Aktsepteerib kas kasutaja sessiooni tokenit (kasutajal peab olema workflow'le juurdepääs) või selle workflow jaoks loodud skoobitud [Execution Tokenit](./execution-tokens.md). |
| **header_auth** | Kohandatud päis peab ühtima. Määrake `auth_header_key` (nt `X-API-Key`) ja `auth_header_value`. |

`header_auth` puhul peab päringu päise väärtus täpselt ühtima konfigureeritud väärtusega. JWT-kasutajad, kellel on workflow'le juurdepääs, saavad samuti kutsuda ilma kohandatud päiseta.

`jwt` puhul on [Execution Tokenid](./execution-tokens.md) soovitatav viis workflow'de kutsumiseks välistest süsteemidest — need on skoobitud üksikule workflow'le ja neid saab iseseisvalt tühistada.

## Vastuse vahemällu salvestamine

Konfigureerige `cache_ttl_seconds` iga workflow jaoks. Kui see on seatud ja suurem kui 0:

- **Vahemälu võti**: `workflow_id` + `body` + `query` SHA256 räsi
- **Vahemälu tabamus**: Tagastab koheselt staatusega `status: "cached"` ja vahemällu salvestatud väljunditega
- **Vahemälu seadmine**: Ainult pärast edukat käivitust (`status: "success"`)
- **Salvestus**: Postgres-põhine ja jagatud backend-töötajate vahel

| Seade | Mõju |
|---------|--------|
| `cache_ttl_seconds` = 0 või null | Vahemällu salvestamine on keelatud |
| `cache_ttl_seconds` > 0 | Vastused salvestatakse vahemällu selle arvu sekundite jooksul |

Redaktori enda testkäivitused jätavad vahemälu vahele (ei lugemist, ei kirjutamist). Mis tahes muu kutsuja `test_run=true` loeb ja kirjutab seda nagu tavalist kutset.

Kui vastuse vahemällu salvestamine on cURL-dialoogis lubatud, eemaldab **Clear cache** koheselt praeguse workflow vahemällu salvestatud vastused.

## Rate limiting

Konfigureerige iga workflow jaoks: `rate_limit_requests` ja `rate_limit_window_seconds`.

- **Ulatus**: Iga `workflow_id` + kliendi IP kohta (libisev aken)
- **Ületatud**: HTTP 429 koos `Retry-After` päisega
- **Päised**: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`

| Seade | Kirjeldus |
|---------|-------------|
| `rate_limit_requests` | Maksimaalne lubatud päringute arv aknas |
| `rate_limit_window_seconds` | Akna kestus sekundites |

Redaktori enda testkäivitused jätavad kiiruspiirangu vahele. Ilma sisselogitud seansita, mis saab workflow'd avada, saadetud `test_run=true` on kiiruspiiratud nagu iga teine kutse.
<a id="concurrency-limit-and-queued-runs"></a>

## Paralleelsuse limiit ja järjekorras käivitused

Workflow saab piirata korraga toimuvate produktsioonikäivituste arvu. Lülitage sisse **Paralleelsuse limiit** workflow taseme **Properties** paneelil ja määrake **Maksimaalselt paralleelseid käivitusi**. Seda saab muuta ainult workflow omanik; kaastöötajad näevad seda ainult lugemiseks. Limiit on vaikimisi välja lülitatud.

Kui limiit on täis, ootavad uued käivitused FIFO-järjekorras (esimesena sisse, esimesena välja). See hõlmab kõiki produktsiooni sisenemispunkte: seda endpointi, [streaming endpointi](./sse-streaming.md), [Portali](./portal.md), [Quick Draweri](./quick-drawer.md), [MCP-d](../tabs/mcp-tab.md) ja kõiki [triggereid](./triggers.md). Redaktori enda testkäivitused algavad alati kohe ega võta vaba pesa. Päringu `test_run=true` saatmine ilma sisselogitud sessioonita, millel on õigus workflow avada, ei lähe järjekorrast mööda.

| Seadistus | Kirjeldus |
|---|---|
| `concurrency_limit` | Korraga lubatud produktsioonikäivitused. `0` lülitab limiidi välja |
| `concurrency_max_queue` | Valikuline. Korraga järjekorras lubatud käivituste arv. Tühi tähendab piiranguteta |
| `concurrency_max_wait_seconds` | Valikuline. Käivitus, mis ootab kauem, märgitakse olekusse `expired`. Tühi tähendab piiramatut ooteaega |

### 202 Accepted

Kohe algav väljakutse käitub täpselt nii, nagu on kirjeldatud jaotises Vastuse formaat. Väljakutse, mis peab ootama, saab kohe vastuse `202 Accepted`, sõltumata päisest `X-Simple-Response`, koos päisega `Location`, mis viitab selle oleku URL-ile:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "status_url": "https://heym.example.com/api/workflows/{workflow_id}/executions/{execution_id}/status",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "status_token": "..."
}
```

| Väli | Kirjeldus |
|---|---|
| `queue.position` | Selle käivituse koht järjekorras, alates 1-st |
| `queue.size` | Hetkel järjekorras ootavad käivitused |
| `queue.running` | Hetkel pesa hõivavad käivitused |
| `queue.limit` | Workflow paralleelsuse limiit |
| `status_token` | Anonüümsed workflow'd ja workflow'd, millel on [krüpteeritud käivituste ajalugu](./run-history-encryption.md). Tagastatakse üks kord selles vastuses |

### Status URL

`GET /api/workflows/{workflow_id}/executions/{execution_id}/status` vastab käivituse olekuga. Kutsuge seda välja samade mandaatidega, mis käivituse algatasid: sessiooni või JWT, [käivitustokeni](./execution-tokens.md) või workflow kohandatud päisega. Anonüümsel workflow'l pole kontrollitavaid volitusi, seega saatke 202 vastusest saadud `status_token` päises `X-Heym-Run-Token`. Tokenit ei loeta kunagi päringustringist. Vale või puuduv token saab vastuse `404`, täpselt nagu tundmatu täitmine.

Workflow' puhul, millel on [krüpteeritud käivituste ajalugu](./run-history-encryption.md), tagastatakse väljundid ainult siis, kui päring sisaldab ka käivituse `status_token` väärtust päises `X-Heym-Run-Token`, sõltumata kasutatud credentialist. Ilma selleta sisaldab keha olekut, `encrypted: true` ja `outputs: null`.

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

| `status` | Tähendus (käivitus, mis peab ootama paralleelsuse pesa, saab selle asemel [vastuse 202](#202-accepted)) |
|---|---|
| `queued` | Ootab vaba pesa; `queue` näitab positsiooni |
| `running` | Omab vaba pesa ja seda täidetakse |
| `success` / `error` | Lõpetatud; väljad `outputs` ja `error` on täidetud |
| `pending` | Peatatud [inimese ülevaatuseks](./human-in-the-loop.md) |
| `cancelled` | Tühistatud [Käivituste ajaloost](./execution-history.md) |
| `expired` | Ootas kauem kui `concurrency_max_wait_seconds` ja seda ei käivitatud kunagi |

Pärige iga paari sekundi tagant, kuni olek pole enam `queued` ega `running`. Järjekorras olev käivitus viiakse läbi ka siis, kui keegi selle olekut ei päri.

### Järjekord on täis

Kui `concurrency_max_queue` on määratud ja nii palju käivitusi juba ootab, lükatakse väljakutse tagasi veaga `429 Concurrency queue is full` ja kirje `queue_full` salvestatakse käivituste ajalukku. Midagi järjekorda ei lisata.

## Vastuse formaat

Endpoint tagastab JSON-i:

```json
{
  "workflow_id": "uuid",
  "status": "success",
  "outputs": { ... },
  "execution_time_ms": 123
}
```

| Väli | Kirjeldus |
|-------|-------------|
| `workflow_id` | Workflow UUID |
| `status` | `success`, `error`, `cached` või `rate_limited` |
| `outputs` | Terminalse sõlme väljundid. Kui ainsaks terminaliks on üks [JSON output mapper](../nodes/json-output-mapper-node.md), on vastuse kehaks see mapitud objekt ülemisel tasemel (vaikimisi lihtsad JSON-vastused). Vastasel juhul sisaldab [Output](../nodes/output-node.md) ja teisi terminale, mis on tähistatud sildiga. |
| `execution_time_ms` | Käivituse aeg millisekundites (0 cached/rate_limited puhul) |

Vea korral võib `outputs` sisaldada vea üksikasju. [Throw Error](../nodes/throw-error-node.md) sõlm saab määrata kohandatud HTTP olekukoodi (4xx/5xx).

## Dialoog "Run with cURL"

Tööriistariba nupp **Run with cURL** (redaktori ülanurgas, `cURL` ikoon) avab dialoogi, mis koostab ja kopeerib valmis cURL-käsu praeguse workflow jaoks.

### Mida see teeb

| Väli | Kirjeldus |
|-------|-------------|
| **Request Body Mode** | Valige **Defined** või **Generic**. Generic hoiab keha töötlemata JSON-ina, selle asemel et seda Input väljadest kujundada. |
| **Authentication** | Valige Anonymous, JWT Token või Header Auth. Määrab käsu jaoks õige autentimispäise. Kui on valitud JWT Token, kuvab dialoog [Execution Token](./execution-tokens.md) haldurit — looge või valige token, et see otse käsusse lisada. |
| **Header Key / Value** | Kuvatakse, kui on valitud Header Auth. Eeltäidetud workflow autentimisseadetest. |
| **Response Cache** | Minutid identsete vastuste vahemällu salvestamiseks (0 = keelatud). Muudatused salvestatakse workflow'sse. Kui see on lubatud, eemaldab **Clear cache** vahemällu salvestatud vastused kohe. |
| **Rate Limit** | Maksimaalne päringute arv ajaakna kohta. Muudatused salvestatakse workflow'sse. |
| **SSE Streaming** | Lülitab käsu ümber `/execute/stream`-ile, lisab `--no-buffer` ja võimaldab sõlmede kaupa `node_start` sõnumi seadeid. |
| **Body** | JSON-päringu keha. Defined režiimis on see eeltäidetud [Input](../nodes/input-node.md) väljadest ja säilitab tühjad võtmed. Generic režiimis on see töötlemata JSON-redaktor. |
| **Command** | Täieliku cURL-käsu kirjutuskaitstud eelvaade. |

Klõpsake **Copy cURL**, et käsk lõikelauale kopeerida.

### Näide

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-API-Key: your-secret-value" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"message": "Hello"}'
```

Generic režiimis jäävad pesastatud payloadid puutumata, näiteks:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"event":{"user":{"id":"123"}}}'
```

Dialoog peegeldab workflow'sse salvestatud autentimise, keha režiimi, vahemällu salvestamise ja rate-limit seadeid — nende muutmine siin uuendab workflow'd kohe.

### SSE Streaming dialoogis

Lubage **SSE Streaming**, kui soovite, et loodud käsk jälgiks käivitust terminalist reaalajas.

- Endpoint muutub `/execute`-lt `/execute/stream`-ile
- Käsk lisab `--no-buffer` ja `Accept: text/event-stream`
- Iga mitte-püsiv sõlm kuvatakse loendis, kus saate:
  - lubada või keelata `node_start` sõnumi
  - kohandada algussõnumi teksti
- `node_complete` sündmused emiteeritakse alati ja sisaldavad täielikku sõlme väljundit

Näide:

```bash
curl -X POST --no-buffer \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "Authorization: Bearer <your-execution-token>" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute/stream" \
  -d '{"message":"Hello"}'
```

Täieliku sündmuste protokolli ja näidete kohta vaadake [SSE Streaming](./sse-streaming.md).

## Triggeri allika märgistamine

Iga käivitus salvestab `trigger_source` sildi, mis on nähtav jaotises [Execution History](./execution-history.md). Määrake see, saates `X-Trigger-Source` päise mis tahes soovitud väärtusega:

```bash
curl -X POST \
  -H "Content-Type: application/json" \
  -H "X-Trigger-Source: my-service" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute" \
  -d '{"message": "Hello"}'
```

Redaktori dialoogis olev nupp **Copy cURL** sisaldab automaatselt `X-Trigger-Source: API`. Võite asendada `API` millegi tähenduslikuga — `scheduler`, `rabbitmq`, `github-actions` jne.

Kui päist ei saadeta, on `trigger_source` vaikimisi `"API"` ja käivitus märgistatakse ajaloos tähisega **API**. Alistage see mis tahes teie süsteemi jaoks tähendusliku väärtusega — `scheduler`, `github-actions`, `rabbitmq` jne.

## Seotud

- [Execution Tokens](./execution-tokens.md) – Skopeeritud JWT-d workflow'de kutsumiseks välistest süsteemidest
- [SSE Streaming](./sse-streaming.md) – Sõlme sündmuste voogedastus reaalajas Server-Sent Events kaudu
- [Triggers](./triggers.md) – Kõik workflow sisendpunktid, sealhulgas webhook
- [Workflow Structure](./workflow-structure.md) – Sõlmed ja servad
- [Expression DSL](./expression-dsl.md) – Juurdepääs `$input.body`, `$input.headers`, `$input.query`


### Who counts as the caller

On `/execute` and `/execute/stream`, a caller is someone who chose to run the workflow: a bearer token in the `Authorization` header (API clients, execution tokens), or Heym's own app, which marks its requests with `X-Heym-Client`. The browser's session cookie on its own does not make the visitor the caller. Opening an execute URL from a link, an e-mail or another site while signed in is therefore treated like a call with no session: an `Anonymous` workflow runs in the owner's context, and a `JWT` workflow answers `401`. This keeps a link from running a workflow with the credentials of whoever happens to click it.
