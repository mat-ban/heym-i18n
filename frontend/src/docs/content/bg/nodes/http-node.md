# HTTP

**HTTP** node-ът изпълнява HTTP заявки чрез cURL синтаксис. Той може да служи като начална точка на workflow (без входящо ребро) или да получава входни данни от предходни възли.

## Общ преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 0 или 1 |
| Изходи | 1 |
| Изход | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `label` | string | Идентификатор на node (camelCase) |
| `curl` | string | cURL команда (напр. `curl -X GET https://api.example.com`) |

## Формат на отговора

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Достъп до отговора

- `$httpNode.status` – HTTP код на състоянието
- `$httpNode.body` – Тяло на отговора (низ или парсиран JSON)
- `$httpNode.body.fieldName` – Достъп до JSON полета
- `$httpNode.headers` – Заглавки на отговора

## Пример

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Използвайте cURL синтаксис с `-H` за заглавки, `-d` за POST тяло и т.н. Както в curl, `-XDELETE` се чете като `-X DELETE`, а късите опции се комбинират: `-fsSL` следва пренасочвания, а `-sXPOST` е `-s -X POST`. Пренасочване, следвано с `-L` към друга схема, хост или порт, носи само заглавките `Accept`, `Content-Type` и `User-Agent` на командата; заглавките от `-H`, `-b`, `-u` или от credential остават при първия origin. Пренасочване към първия origin ги запазва всички, включително преминаване от http към https на същия хост и пренасочване, което се връща след посещение на друг origin, и изпраща бисквитките, зададени от сървъра по време на изпълнението, заедно с бисквитката от `-b`. `--location-trusted` следва пренасочвания и изпраща заглавките на командата до всеки хост, както прави curl; използвайте го само за хостове, на които вярвате с тези идентификационни данни. Пренасочване 307 или 308 изпраща същия метод и тяло към новото място, включително друг origin; 301, 302 и 303 превръщат POST в GET без тялото. Изрази могат да се използват навсякъде в curl низа, включително в URL адреса, в заглавка или в цял ред на заглавка. [Header credential](../reference/credentials.md) се разрешава до `key: value`, така че `-H "$credentials.MyApiKey"` изпраща пълната заглавка:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (както Stripe, Twilio и Mailgun документират своите API) изпраща HTTP Basic удостоверяване; явен `-H "Authorization: ..."` има предимство и изходът показва Basic заглавка като `Basic **`. `--json '{...}'` изпраща JSON тяло и задава `Content-Type` и `Accept` на `application/json`, освен ако командата не ги зададе. JSON тяло (`application/json` или всеки тип `application/*+json`) изобразява изразите JSON-безопасно, така че стойност с кавички или нови редове остава валиден JSON. За типовете `+json` текстова стойност извън кавички, която сама по себе си е JSON, се вмъква както е, така че `-d '$json'` все още може да предаде готов JSON документ:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Повторените опции `-d` се съединяват с `&`, както прави curl, така че `-d name=$input.body.name -d email=$input.body.email` изпраща и двете полета. `--data-urlencode "name=value"` процентно кодира частта след първия `=` след попълване на изразите ѝ, така че `+`, `&` или `#` в стойност остава в тази стойност. `-G` изпраща данните като низ за заявка на URL на GET вместо тяло, както Stripe документира своите endpoint-и за списъци; явен `-X` все още задава метода. `-A`, `-b 'name=value'` и `-e` задават `User-Agent`, `Cookie` и `Referer`, а същата заглавка, дадена с `-H`, има предимство:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) изпраща заявка `HEAD`, освен ако `-X` задава метода; като curl отказва `-d`, `--data` или `--json` (с `-G` данните отиват в низа за заявка). `-x` (`--proxy`, `--proxy1.0`) не се използва: възелът се свързва директно с URL адреса.

Кавичките и интервалите в израза принадлежат на израза, а не на cURL командата, така че методи, които приемат низови аргументи, работят inline:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Удостоверяване с Удостоверения

`$credentials.Name` се разрешава до различна стойност за всеки тип [credential](../reference/credentials.md), така че редът на заглавката зависи от типа:

| Тип на удостоверение | `$credentials.Name` се разрешава до | Заглавка |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Суровият API ключ | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Суровият API ключ | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Суровият API ключ | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Нов OAuth access token, обновяван при изтичане | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Token-ът | `-H "Authorization: Bearer $credentials.Name"` |

Bearer удостоверението вече съдържа префикса `Bearer `, така че добавянето на още един изпраща `Bearer Bearer …`. Удостоверенията за Google Sheets и Google Drive Ви позволяват да извиквате Google API, които техният node не покрива, като например добавяне на раздел към електронна таблица, в рамките на обхватите, предоставени на удостоверението. Когато името не е обикновен идентификатор (съдържа `-`, започва с цифра или е запазена дума), използвайте формата с квадратни скоби: `-H "Authorization: $credentials["my-api-key"]"`.

Когато [AI Assistant](../reference/ai-assistant.md) или [Chat](../tabs/chat-tab.md) изгражда HTTP заявка, която изисква удостоверяване и нито един специализиран node не покрива услугата, той пита кое удостоверение да се използва. Изберете едно, променете предварително попълненото име на заглавката, ако API очаква различно, и той ще напише реда на заглавката вместо Вас. Асистентът вижда имената и типовете на удостоверенията, но никога техните стойности. Ако нямате подходящо удостоверение, въпросът предлага да създадете такова. Тайните, които достигат до изхода на node-а, като например изпратените `request.headers`, са маскирани в резултатите от изпълнението.

## Egress Safety

- По подразбиране URL адресът трябва да използва `http://` или `https://` и да се разрешава само до публични адреси. Loopback, частни, link-local, multicast и cloud-metadata дестинации са блокирани.
- Heym валидира разрешените адреси и фиксира целта на връзката, за да предотврати DNS rebinding. Прокситата от средата са деактивирани, докато защитата е активна. Пренасочванията не се следват по подразбиране; добавете опцията `-L` на cURL, за да ги следвате. Когато е активирано, всяко прескачане при пренасочване се проверява спрямо същата политика за публични адреси и се фиксира преди свързване.
- Доверени self-hosted среди, които умишлено се свързват с вътрешни услуги, могат да зададат `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Запазете стойността по подразбиране при hosted или multi-tenant среди.

**Бележка за надграждане до v0.0.105:** тази политика за цялата инстанция вече защитава и дестинации, произлизащи от удостоверения, използвани от Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, custom LLM изпълнение и откриване на модели, AI асистента, guardrails и RAG embeddings. Съществуващи удостоверения, които сочат към loopback, частни или link-local адреси, се отхвърлят, освен ако `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` не е активирано на доверена self-hosted инстанция. Докато защитата е включена, защитените HTTP клиенти игнорират `HTTP_PROXY` и `HTTPS_PROXY`; активирането на opt-out ги възстановява. Operator CA bundles, конфигурирани чрез `SSL_CERT_FILE` или `SSL_CERT_DIR`, остават поддържани. ClickHouse се проверява преди отваряне на връзката, но не се фиксира по време на свързване, тъй като clickhouse-connect използва собствен urllib3 транспорт.

## Свързани

- [Node Types](../reference/node-types.md) – Общ преглед на всички типове node
- [Triggers](../reference/triggers.md) – HTTP като входна точка на workflow
- [Credentials Tab](../tabs/credentials-tab.md) – Добавяне на API ключове за удостоверени заявки
