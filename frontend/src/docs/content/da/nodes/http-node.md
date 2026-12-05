# HTTP

**HTTP**-noden udfører HTTP-forespørgsler ved hjælp af cURL-syntaks. Den kan fungere som startpunkt for et workflow (uden indgående edge) eller modtage input fra opstrømsnoder.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 0 eller 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `label` | string | Node-identifikator (camelCase) |
| `curl` | string | cURL-kommando (f.eks. `curl -X GET https://api.example.com`) |

## Responsformat

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Adgang til respons

- `$httpNode.status` – HTTP-statuskode
- `$httpNode.body` – Respons-body (string eller parsed JSON)
- `$httpNode.body.fieldName` – Adgang til JSON-felter
- `$httpNode.headers` – Respons-headers

## Eksempel

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

cURL-syntaks kan anvendes med `-H` for headers, `-d` for POST-body osv. Som i curl læses `-XDELETE` som `-X DELETE`, og korte valgmuligheder kombineres: `-fsSL` følger omdirigeringer, og `-sXPOST` er `-s -X POST`. En omdirigering, der følges med `-L` til et andet skema, en anden vært eller port, bærer kun kommandoens `Accept`, `Content-Type` og `User-Agent`; headere fra `-H`, `-b`, `-u` eller en legitimationsoplysning bliver hos den første origin. En omdirigering til den første origin beholder dem alle, herunder en opgradering fra http til https på samme vært og en omdirigering, der vender tilbage efter at have besøgt en anden origin, og den sender de cookies, serveren satte under kørslen, sammen med `-b`-cookien. `--location-trusted` følger omdirigeringer og sender kommandoens headere til hver vært, som curl gør; brug det kun til værter, du stoler på med disse legitimationsoplysninger. En 307- eller 308-omdirigering sender samme metode og body til den nye placering, også til en anden origin; 301, 302 og 303 skifter en POST til GET uden bodyen. Udtryk kan bruges hvor som helst i cURL-strengen, inklusive URL'en, en header eller en hel headerlinje. En [Header-legitimationsoplysning](../reference/credentials.md) oversættes til `key: value`, så `-H "$credentials.MyApiKey"` sender den komplette header:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (som Stripe, Twilio og Mailgun dokumenterer til deres API'er) sender HTTP Basic-godkendelse; en eksplicit `-H "Authorization: ..."` har forrang, og outputtet viser en Basic-header som `Basic **`. `--json '{...}'` sender en JSON-body og sætter `Content-Type` og `Accept` til `application/json`, medmindre kommandoen sætter dem. En JSON-body (`application/json` eller enhver `application/*+json`-type) gengiver udtryk JSON-sikkert, så en værdi med anførselstegn eller linjeskift forbliver gyldig JSON. For `+json`-typerne indsættes en tekstværdi uden for anførselstegn, som selv er JSON, som den er, så `-d '$json'` stadig kan sende et færdigt JSON-dokument:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Gentagne `-d`-indstillinger sammenkædes med `&`, som curl gør, så `-d name=$input.body.name -d email=$input.body.email` sender begge felter. `--data-urlencode "name=value"` procentkoder delen efter det første `=` efter at dens udtryk er udfyldt, så et `+`, `&` eller `#` i en værdi bliver i den værdi. `-G` sender dataene som URL'ens forespørgselsstreng for en GET i stedet for en body, som Stripe dokumenterer sine liste-endpoints; en eksplicit `-X` indstiller stadig metoden. `-A`, `-b 'name=value'` og `-e` indstiller `User-Agent`, `Cookie` og `Referer`, og den samme header angivet med `-H` har forrang:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) sender en `HEAD`-anmodning, medmindre `-X` indstiller metoden; ligesom curl afviser den `-d`, `--data` eller `--json` (med `-G` går dataene i forespørgselsstrengen). `-x` (`--proxy`, `--proxy1.0`) bruges ikke: noden forbinder direkte til URL'en.

Anførselstegn og mellemrum inden for et udtryk tilhører udtrykket, ikke cURL-kommandoen, så metoder, der tager strengargumenter, fungerer inline:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Autentificering med legitimationsoplysninger

`$credentials.Name` oversættes til en forskellig værdi for hver [legitimationsoplysningstype](../reference/credentials.md), så headerlinjen afhænger af typen:

| Legitimationsoplysningstype | `$credentials.Name` oversættes til | Header |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Den rå API-nøgle | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Den rå API-nøgle | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Den rå API-nøgle | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Et friskt OAuth-access-token, der fornyes, når det udløber | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Token'et | `-H "Authorization: Bearer $credentials.Name"` |

En Bearer-legitimationsoplysning indeholder allerede `Bearer `-præfikset, så tilføjelse af en ekstra sender `Bearer Bearer …`. Google Sheets- og Google Drive-legitimationsoplysninger giver mulighed for at kalde Google-API'er, som noden ikke dækker, f.eks. tilføjelse af en fane til et regneark, inden for de scopes, som legitimationsoplysningen er tildelt. Hvis et navn ikke er en almindelig identifikator (det indeholder `-`, starter med et tal eller er et reserveret ord), kan bracket-formen bruges: `-H "Authorization: $credentials["my-api-key"]"`.

Når [AI-assistenten](../reference/ai-assistant.md) eller [Chat](../tabs/chat-tab.md) opretter en HTTP-forespørgsel, der kræver autentificering, og ingen dedikeret node dækker servicen, spørges der, hvilken legitimationsoplysning der skal bruges. Vælg en, ændr det forudfyldte headernavn, hvis API'et forventer et andet, og den skriver headerlinjen for brugeren. Assistenten ser legitimationsoplysningernes navne og typer, aldrig deres værdier. Hvis der ikke findes en passende legitimationsoplysning, tilbydes det at oprette en. Hemmeligheder, der når nodens output, f.eks. de sendte `request.headers`, maskeres i kørselsresultaterne.

## Egress-sikkerhed

- Som standard skal URL'en bruge `http://` eller `https://` og kun opløses til offentlige adresser. Loopback, private, link-local, multicast og cloud-metadata-destinationer blokeres.
- Heym validerer de opløste adresser og pinner forbindelsesmålet for at forhindre DNS-rebinding. Miljøproxier deaktiveres, mens beskyttelsen er aktiv. Omdirigeringer følges ikke som standard; tilføj cURL's `-L`-option for at følge dem. Når aktiveret, kontrolleres hvert omdirigeringshop mod den samme offentlige-adressepolitik og pinnes før forbindelse.
- Pålidelige selvhostede installationer, der med vilje forbinder til interne tjenester, kan sætte `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Bevar standardindstillingen på hostede eller multi-tenant-installationer.

**Opgraderingsnote til v0.0.105:** Denne instansvide politik beskytter nu også legitimationsoplysningsafledte destinationer, der bruges af Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, brugerdefineret LLM-udførelse og modelopdagelse, AI-assistenten, guardrails og RAG-embeddinger. Eksisterende legitimationsoplysninger, der peger på loopback-, private eller link-local-adresser, afvises, medmindre `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` er aktiveret på en pålidelig selvhostet instans. Mens beskyttelsen er aktiv, ignorerer beskyttede HTTP-klienter `HTTP_PROXY` og `HTTPS_PROXY`; aktivering af opt-out-genopretter dem. Operatør-CA-bundler konfigureret via `SSL_CERT_FILE` eller `SSL_CERT_DIR` forbliver understøttet. ClickHouse kontrolleres før forbindelsen åbnes, men pinnes ikke ved dial-tid, da clickhouse-connect medbringer sit eget urllib3-transport.

## Relateret

- [Nodetyper](../reference/node-types.md) – Oversigt over alle nodetyper
- [Triggers](../reference/triggers.md) – HTTP som workflow-indgangspunkt
- [Legitimationsoplysninger-fanen](../tabs/credentials-tab.md) – Tilføj API-nøgler til autentificerede forespørgsler
