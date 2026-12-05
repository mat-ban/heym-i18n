# HTTP

**HTTP** mezgls veic HTTP pieprasījumus, izmantojot cURL sintaksi. Tas var būt workflow sākumpunkts (bez ienākošās šķautnes) vai saņemt ievadi no iepriekšējiem mezgliem.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 0 vai 1 |
| Izvades | 1 |
| Izvade | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `label` | string | Mezglu identifikators (camelCase) |
| `curl` | string | cURL komanda (piem., `curl -X GET https://api.example.com`) |

## Atbildes formāts

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Piekļuve atbildei

- `$httpNode.status` – HTTP statusa kods
- `$httpNode.body` – Atbildes pamatteksts (virkne vai parsēts JSON)
- `$httpNode.body.fieldName` – Piekļuve JSON laukiem
- `$httpNode.headers` – Atbildes galvenes

## Piemērs

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Izmantojiet cURL sintaksi ar `-H` galvenēm, `-d` POST pamattekstam utt. Tāpat kā curl, `-XDELETE` tiek lasīts kā `-X DELETE`, un īsie slēdži apvienojas: `-fsSL` seko pārvirzēm un `-sXPOST` ir `-s -X POST`. Pārvirze, kas tiek sekota ar `-L` uz citu shēmu, hostu vai portu, pārnēsā tikai komandas `Accept`, `Content-Type` un `User-Agent` galvenes; galvenes no `-H`, `-b`, `-u` vai akreditācijas datiem paliek pie pirmā origin. Pārvirze uz pirmo origin saglabā tās visas, tostarp http uz https jauninājumu tajā pašā hostā un pārvirzi, kas atgriežas pēc cita origin apmeklējuma, un tā nosūta servera izpildes laikā iestatītās sīkdatnes kopā ar `-b` sīkdatni. `--location-trusted` seko pārvirzēm un nosūta komandas galvenes katram hostam, kā to dara curl; izmantojiet to tikai tiem hostiem, kuriem uzticaties ar šiem akreditācijas datiem. 307 vai 308 pārvirze nosūta to pašu metodi un pamattekstu uz jauno vietu, tostarp uz citu origin; 301, 302 un 303 pārvērš POST par GET bez pamatteksta. Izteiksmes var izmantot jebkurā cURL virknes vietā, tostarp URL, galvenē vai veselā galvenes rindā. [Header akreditācijas dati](../reference/credentials.md) tiek atrisināti kā `key: value`, tāpēc `-H "$credentials.MyApiKey"` nosūta pilnu galveni:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (kā Stripe, Twilio un Mailgun dokumentē savus API) nosūta HTTP Basic autentifikāciju; skaidra `-H "Authorization: ..."` galvene ir prioritāra, un izvade rāda Basic galveni kā `Basic **`. `--json '{...}'` nosūta JSON pamattekstu un iestata `Content-Type` un `Accept` uz `application/json`, ja vien komanda tos neiestata. JSON pamatteksts (`application/json` vai jebkurš `application/*+json` tips) atveido izteiksmes droši JSON formātā, tāpēc vērtība ar pēdiņām vai rindu pārtraukumiem paliek derīgs JSON. `+json` tipiem teksta vērtība ārpus pēdiņām, kas pati ir JSON, tiek ievietota tāda, kāda tā ir, tāpēc `-d '$json'` joprojām var nodot gatavu JSON dokumentu:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Atkārtotas `-d` opcijas tiek savienotas ar `&`, kā to dara curl, tāpēc `-d name=$input.body.name -d email=$input.body.email` nosūta abus laukus. `--data-urlencode "name=value"` procentuāli kodē daļu pēc pirmās `=` pēc tam, kad tās izteiksmes ir aizpildītas, tāpēc `+`, `&` vai `#` vērtībā paliek šajā vērtībā. `-G` nosūta datus kā GET URL vaicājuma virkni, nevis pamattekstu, kā Stripe dokumentē savus saraksta galapunktus; skaidra `-X` joprojām iestata metodi. `-A`, `-b 'name=value'` un `-e` iestata `User-Agent`, `Cookie` un `Referer`, un tā pati galvene, kas dota ar `-H`, ir prioritāra:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) nosūta `HEAD` pieprasījumu, ja vien `-X` neiestata metodi; tāpat kā curl, tas atsakās no `-d`, `--data` vai `--json` (ar `-G` dati nonāk vaicājuma virknē). `-x` (`--proxy`, `--proxy1.0`) netiek izmantots: mezgls tieši savienojas ar URL.

Pēdiņas un atstarpes izteiksmes iekšienē pieder izteiksmei, nevis cURL komandai, tāpēc metodes, kas pieņem virknes argumentus, darbojas iekļauti:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Autentifikācija ar akreditācijas datiem

`$credentials.Name` tiek atrisināts uz atšķirīgu vērtību katram [akreditācijas datu](../reference/credentials.md) tipam, tāpēc galvenes rinda ir atkarīga no tipa:

| Akreditācijas datu tips | `$credentials.Name` tiek atrisināts uz | Galvene |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Neapstrādāta API atslēga | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Neapstrādāta API atslēga | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Neapstrādāta API atslēga | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Svaigs OAuth piekļuves token, kas tiek atjaunots, kad tas beidzas | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Token | `-H "Authorization: Bearer $credentials.Name"` |

Bearer akreditācijas dati jau satur prefiksu `Bearer `, tāpēc, pievienojot vēl vienu, tiek nosūtīts `Bearer Bearer …`. Google Sheets un Google Drive akreditācijas dati ļauj izsaukt Google API, ko to mezgls nenodrošina, piemēram, pievienot cilni izklājlapai, akreditācijas datiem piešķirto tvērumu ietvaros. Ja nosaukums nav vienkāršs identifikators (tas satur `-`, sākas ar ciparu vai ir rezervēts vārds), izmantojiet iekavu formu: `-H "Authorization: $credentials["my-api-key"]"`.

Kad [AI Assistant](../reference/ai-assistant.md) vai [Chat](../tabs/chat-tab.md) veido HTTP pieprasījumu, kam nepieciešama autentifikācija un ko neaptver neviens specializēts mezgls, tas jautā, kurus akreditācijas datus izmantot. Izvēlieties vienu, mainiet iepriekš aizpildīto galvenes nosaukumu, ja API paredz citu, un tas uzrakstīs galvenes rindu Jūsu vietā. Asistents redz akreditācijas datu nosaukumus un tipus, nekad to vērtības. Ja Jums nav piemērotu akreditācijas datu, jautājums piedāvā tos izveidot. Noslēpumi, kas nonāk mezgla izvadē, piemēram, nosūtītās `request.headers`, izpildes rezultātos tiek maskēti.

## Izejas drošība

- Pēc noklusējuma URL ir jāizmanto `http://` vai `https://` un jāatrisina tikai uz publiskām adresēm. Loopback, privātās, link-local, multicast un cloud-metadata galamērķi ir bloķēti.
- Heym validē atrisinātās adreses un piesaista savienojuma mērķi, lai novērstu DNS rebinding. Vides starpniekserveri tiek atspējoti, kamēr aizsargs ir aktīvs. Pēc noklusējuma pāradresācijas netiek sekotas; pievienojiet cURL opciju `-L`, lai tās sekotu. Kad tā ir iespējota, katrs pāradresācijas lēciens tiek pārbaudīts pret to pašu publisko adrešu politiku un pirms savienojuma izveides tiek piesaistīts.
- Uzticami pašmitināti izvietojumi, kas apzināti savienojas ar iekšējiem pakalpojumiem, var iestatīt `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Mitinātos vai daudznomnieku izvietojumos saglabājiet noklusējuma iestatījumu.

**Jaunināšanas piezīme versijai v0.0.105:** šī instancei raksturīgā politika tagad aizsargā arī no akreditācijas datiem iegūtus galamērķus, ko izmanto Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, pielāgota LLM izpilde un modeļu atklāšana, AI asistents, guardrails un RAG embeddings. Esošie akreditācijas dati, kas norāda uz loopback, privātām vai link-local adresēm, tiek noraidīti, ja vien uzticamā pašmitinātā instancē nav iespējots `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Kamēr aizsargs ir ieslēgts, aizsargātie HTTP klienti ignorē `HTTP_PROXY` un `HTTPS_PROXY`; atteikšanās iespējošana tos atjauno. Operatora CA pakotnes, kas konfigurētas, izmantojot `SSL_CERT_FILE` vai `SSL_CERT_DIR`, joprojām tiek atbalstītas. ClickHouse tiek pārbaudīts pirms savienojuma atvēršanas, bet netiek piesaistīts dial laikā, jo clickhouse-connect nodrošina savu urllib3 transportu.

## Saistītie

- [Mezglu tipi](../reference/node-types.md) – Visu mezglu tipu pārskats
- [Triggers](../reference/triggers.md) – HTTP kā workflow ieejas punkts
- [Akreditācijas datu cilne](../tabs/credentials-tab.md) – Pievienojiet API atslēgas autentificētiem pieprasījumiem
