# HTTP

Uzel **HTTP** provádí HTTP požadavky pomocí syntaxe cURL. Může být vstupním bodem workflow (bez příchozí hrany) nebo přijímat vstup z předchozích uzlů.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 0 nebo 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `label` | string | Identifikátor uzlu (camelCase) |
| `curl` | string | Příkaz cURL (např. `curl -X GET https://api.example.com`) |

## Formát odpovědi

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Přístup k odpovědi

- `$httpNode.status` – HTTP stavový kód
- `$httpNode.body` – Tělo odpovědi (řetězec nebo parsovaný JSON)
- `$httpNode.body.fieldName` – Přístup k polím JSON
- `$httpNode.headers` – Hlavičky odpovědi

## Příklad

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Použijte syntaxi cURL s `-H` pro hlavičky, `-d` pro tělo POST atd. Stejně jako v curl se `-XDELETE` čte jako `-X DELETE` a krátké volby se kombinují: `-fsSL` následuje přesměrování a `-sXPOST` je `-s -X POST`. Přesměrování následované s `-L` na jiné schéma, hostitele nebo port přenáší pouze hlavičky `Accept`, `Content-Type` a `User-Agent` příkazu; hlavičky z `-H`, `-b`, `-u` nebo z přihlašovacího údaje zůstávají u prvního originu. Přesměrování na první origin je zachová všechny, včetně upgradu http na https na stejném hostiteli a přesměrování, které se vrátí po návštěvě jiného originu, a odešle soubory cookie, které server nastavil během běhu, spolu s cookie z `-b`. `--location-trusted` následuje přesměrování a odesílá hlavičky příkazu každému hostiteli, jako to dělá curl; používejte jej jen pro hostitele, kterým s těmito údaji důvěřujete. Přesměrování 307 nebo 308 odešle stejnou metodu a tělo na nové místo, včetně jiného originu; 301, 302 a 303 změní POST na GET bez těla. Výrazy lze použít kdekoli v řetězci curl, včetně URL, hlavičky nebo celého řádku hlavičky. Přihlašovací údaj typu [Header](../reference/credentials.md) se přeloží na `key: value`, takže `-H "$credentials.MyApiKey"` odešle kompletní hlavičku:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (jak Stripe, Twilio a Mailgun dokumentují své API) odesílá ověřování HTTP Basic; explicitní `-H "Authorization: ..."` má přednost a výstup zobrazuje hlavičku Basic jako `Basic **`. `--json '{...}'` odesílá tělo JSON a nastavuje `Content-Type` a `Accept` na `application/json`, pokud je příkaz nenastaví. Tělo JSON (`application/json` nebo jakýkoli typ `application/*+json`) vykresluje výrazy bezpečně pro JSON, takže hodnota s uvozovkami nebo zalomeními řádků zůstane platným JSONem. U typů `+json` se textová hodnota mimo uvozovky, která je sama JSONem, vloží tak, jak je, takže `-d '$json'` může stále předat hotový dokument JSON:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Opakované volby `-d` se spojují znakem `&`, jak to dělá curl, takže `-d name=$input.body.name -d email=$input.body.email` odešle obě pole. `--data-urlencode "name=value"` procentuálně zakóduje část za prvním `=` po vyplnění jejích výrazů, takže `+`, `&` nebo `#` v hodnotě zůstane v této hodnotě. `-G` odešle data jako dotazovací řetězec URL požadavku GET místo těla, jak Stripe dokumentuje své seznamové endpointy; explicitní `-X` metodu stále nastaví. `-A`, `-b 'name=value'` a `-e` nastavují `User-Agent`, `Cookie` a `Referer` a stejná hlavička zadaná pomocí `-H` má přednost:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) odešle požadavek `HEAD`, pokud `-X` nenastaví metodu; jako curl odmítá `-d`, `--data` nebo `--json` (s `-G` jdou data do dotazovacího řetězce). `-x` (`--proxy`, `--proxy1.0`) se nepoužívá: uzel se připojuje přímo k URL.

Uvozovky a mezery uvnitř výrazu patří výrazu, nikoli příkazu cURL, takže metody přijímající řetězcové argumenty fungují inline:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Autentizace pomocí přihlašovacích údajů

`$credentials.Name` se přeloží na jinou hodnotu pro každý typ [přihlašovacích údajů](../reference/credentials.md), takže řádek hlavičky závisí na typu:

| Typ přihlašovacích údajů | `$credentials.Name` se přeloží na | Hlavička |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Samotný API klíč | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Samotný API klíč | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Samotný API klíč | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Čerstvý OAuth access token, obnovený při vypršení platnosti | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Token | `-H "Authorization: Bearer $credentials.Name"` |

Přihlašovací údaj typu Bearer již obsahuje prefix `Bearer `, takže přidání dalšího odešle `Bearer Bearer …`. Přihlašovací údaje Google Sheets a Google Drive vám umožňují volat Google API, která jejich uzel nepokrývá, například přidání listu do tabulky, v rámci rozsahů, které byly přihlašovacím údajům uděleny. Pokud název není prostý identifikátor (obsahuje `-`, začíná číslicí nebo je rezervovaným slovem), použijte formu se závorkami: `-H "Authorization: $credentials["my-api-key"]"`.

Když [AI Assistant](../reference/ai-assistant.md) nebo [Chat](../tabs/chat-tab.md) sestaví HTTP požadavek vyžadující autentizaci a službu nepokrývá žádný vyhrazený uzel, zeptá se, které přihlašovací údaje použít. Vyberte jedny, změňte předvyplněný název hlavičky, pokud API očekává jiný, a asistent za vás napíše řádek hlavičky. Asistent vidí názvy a typy přihlašovacích údajů, nikdy jejich hodnoty. Pokud nemáte vhodné přihlašovací údaje, otázka nabídne jejich vytvoření. Tajné údaje, které se dostanou do výstupu uzlu, jako například odeslané `request.headers`, jsou ve výsledcích spuštění maskovány.

## Bezpečnost odchozího provozu

- Ve výchozím nastavení musí URL používat `http://` nebo `https://` a překládat se pouze na veřejné adresy. Cíle typu loopback, privátní, link-local, multicast a cloud-metadata jsou blokovány.
- Heym validuje přeložené adresy a připíná cíl připojení, aby zabránil DNS rebindingu. Proxy serveru prostředí jsou během aktivní ochrany zakázány. Přesměrování nejsou ve výchozím nastavení následována; přidejte volbu cURL `-L` pro jejich následování. Je-li povolena, každý krok přesměrování je zkontrolován proti stejné politice veřejných adres a před připojením připnut. 
- Důvěryhodná self-hosted nasazení, která záměrně komunikují s interními službami, mohou nastavit `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Na hostovaných nebo multi-tenant nasazeních ponechte výchozí nastavení.

**Poznámka k upgradu na v0.0.105:** tato politika platná pro celou instanci nyní chrání také cíle odvozené z přihlašovacích údajů používané službami Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, vlastním spouštěním LLM a objevováním modelů, AI asistentem, guardrails a RAG embeddings. Stávající přihlašovací údaje odkazující na loopback, privátní nebo link-local adresy jsou odmítnuty, pokud není na důvěryhodné self-hosted instanci povoleno `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Dokud je ochrana aktivní, chránění HTTP klienti ignorují `HTTP_PROXY` a `HTTPS_PROXY`; povolení výjimky je obnoví. CA balíčky operátora konfigurované prostřednictvím `SSL_CERT_FILE` nebo `SSL_CERT_DIR` zůstávají podporovány. ClickHouse je zkontrolován před otevřením připojení, ale není připnut v okamžiku navázání spojení, protože clickhouse-connect přináší vlastní transport urllib3.

## Související

- [Typy uzlů](../reference/node-types.md) – Přehled všech typů uzlů
- [Triggers](../reference/triggers.md) – HTTP jako vstupní bod workflow
- [Záložka Přihlašovací údaje](../tabs/credentials-tab.md) – Přidání API klíčů pro autentizované požadavky
