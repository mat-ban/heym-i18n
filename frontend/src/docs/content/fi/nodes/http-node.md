# HTTP

**HTTP**-solmu tekee HTTP-pyyntöjä käyttäen cURL-syntaksia. Se voi toimia workflown alkupisteenä (ei saapuvia yhteyksiä) tai vastaanottaa syötettä ylempänä olevilta solmuilta.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Saapuvat yhteydet | 0 tai 1 |
| Lähtevät yhteydet | 1 |
| Tuloste | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `label` | merkkijono | Solmun tunniste (camelCase) |
| `curl` | merkkijono | cURL-komento (esim. `curl -X GET https://api.example.com`) |

## Vastauksen muoto

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Vastauksen käyttö

- `$httpNode.status` – HTTP-tilakoodi
- `$httpNode.body` – Vastauksen runko (merkkijono tai jäsennelty JSON)
- `$httpNode.body.fieldName` – JSON-kenttien käyttö
- `$httpNode.headers` – Vastauksen otsakkeet

## Esimerkki

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Käytä cURL-syntaksia `-H`-optiolla otsakkeille, `-d`-optiolla POST-pyynnön rungolle jne. Kuten curlissa, `-XDELETE` luetaan muodossa `-X DELETE`, ja lyhyet valitsimet yhdistyvät: `-fsSL` seuraa uudelleenohjauksia ja `-sXPOST` on `-s -X POST`. Uudelleenohjaus, jota seurataan `-L`-valitsimella toiseen skeemaan, isäntään tai porttiin, kuljettaa vain komennon `Accept`-, `Content-Type`- ja `User-Agent`-otsakkeet; `-H`-, `-b`-, `-u`-valitsimista tai tunnistetiedoista tulevat otsakkeet jäävät ensimmäiselle originille. Uudelleenohjaus ensimmäiseen originin säilyttää ne kaikki, mukaan lukien http–https-päivityksen samalla isännällä ja uudelleenohjauksen, joka palaa toisen originin vierailun jälkeen, ja se lähettää palvelimen ajon aikana asettamat evästeet yhdessä `-b`-evästeen kanssa. `--location-trusted` seuraa uudelleenohjauksia ja lähettää komennon otsakkeet jokaiseen isäntään, kuten curl tekee; käytä sitä vain isäntiin, joihin luotat näiden tunnistetietojen kanssa. 307- tai 308-uudelleenohjaus lähettää saman metodin ja rungon uuteen sijaintiin, myös toiseen originin; 301, 302 ja 303 vaihtavat POSTin GETiksi ilman runkoa. Lausekkeita voidaan käyttää missä tahansa cURL-merkkijonossa, mukaan lukien URL-osoite, otsake tai koko otsakerivi. [Otsaketunnistetiedot](../reference/credentials.md) muuntuvat muotoon `key: value`, joten `-H "$credentials.MyApiKey"` lähettää koko otsakkeen:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (kuten Stripe, Twilio ja Mailgun dokumentoivat APIensa) lähettää HTTP Basic -todennuksen; eksplisiittinen `-H "Authorization: ..."` on etusijalla, ja tuloste näyttää Basic-otsakkeen muodossa `Basic **`. `--json '{...}'` lähettää JSON-rungon ja asettaa `Content-Type`- ja `Accept`-otsakkeet arvoon `application/json`, ellei komento aseta niitä. JSON-runko (`application/json` tai mikä tahansa `application/*+json` -tyyppi) renderöi lausekkeet JSON-turvallisesti, joten lainausmerkkejä tai rivinvaihtoja sisältävä arvo pysyy kelvollisena JSONina. `+json`-tyypeille tekstiarvo lainausmerkkien ulkopuolella, joka itsessään on JSONia, lisätään sellaisenaan, joten `-d '$json'` voi edelleen välittää valmiin JSON-dokumentin:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Toistuvat `-d`-valinnat yhdistetään merkillä `&`, kuten curl tekee, joten `-d name=$input.body.name -d email=$input.body.email` lähettää molemmat kentät. `--data-urlencode "name=value"` prosenttikoodaa ensimmäisen `=`-merkin jälkeisen osan, kun sen lausekkeet on täytetty, joten arvossa oleva `+`, `&` tai `#` pysyy siinä arvossa. `-G` lähettää tiedot GET-pyynnön URL:n kyselymerkkijonona rungon sijaan, kuten Stripe dokumentoi listapäätepisteensä; eksplisiittinen `-X` asettaa silti menetelmän. `-A`, `-b 'name=value'` ja `-e` asettavat `User-Agent`-, `Cookie`- ja `Referer`-otsakkeet, ja sama `-H`-otsake on etusijalla:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) lähettää `HEAD`-pyynnön, ellei `-X` aseta menetelmää; kuten curl, se hylkää `-d`, `--data` tai `--json` (`-G`:n kanssa tiedot menevät kyselymerkkijonoon). `-x` (`--proxy`, `--proxy1.0`) ei ole käytössä: solmu yhdistää suoraan URL:ään.

Lausekkeiden sisällä olevat lainausmerkit ja välilyönnit kuuluvat lausekkeeseen, ei cURL-komentoon, joten merkkijonoargumentteja hyväksyvät metodit toimivat suoraan:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Tunnistetietojen käyttö

`$credentials.Name` muuntuu eri arvoksi kunkin [tunnistetietotyypin](../reference/credentials.md) mukaan, joten otsakerivi riippuu tyypistä:

| Tunnistetietotyyppi | `$credentials.Name` muuntuu muotoon | Otsake |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Raaka API-avain | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Raaka API-avain | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Raaka API-avain | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Päivitetty OAuth-käyttöoikeustunnus, joka uusitaan vanhetessaan | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Käyttöoikeustunnus | `-H "Authorization: Bearer $credentials.Name"` |

Bearer-tunnistetiedot sisältävät jo `Bearer `-etuliitteen, joten toisen lisääminen lähettää `Bearer Bearer …`. Google Sheets- ja Google Drive -tunnistetiedoilla voit kutsua Google API -rajapintoja, joita niiden omat solmut eivät kata, kuten taulukon välilehden lisäämisen, tunnistetiedoille myönnettyjen käyttöoikeusalueiden puitteissa. Kun nimi ei ole yksinkertainen tunniste (sisältää `-`, alkaa numerolla tai on varattu sana), käytä hakasulkumuotoa: `-H "Authorization: $credentials["my-api-key"]"`.

Kun [Tekoälyavustaja](../reference/ai-assistant.md) tai [Keskustelu](../tabs/chat-tab.md) rakentaa HTTP-pyynnön, joka vaatii tunnistautumista eikä palvelulle ole erityistä solmua, se kysyy, mitä tunnistetietoja käytetään. Valitse tunnistetiedot, muuta esitäytetty otsakkeen nimi tarvittaessa, ja se kirjoittaa otsakerivin puolestasi. Avustaja näkee tunnistetietojen nimet ja tyypit, mutta ei niiden arvoja. Jos sopivia tunnistetietoja ei ole, kysymys tarjoaa niiden luomista. Solmun tulosteeseen päätyvät salaisuudet, kuten lähetetyt `request.headers`, peitetään suoritustuloksissa.

## Lähtevän liikenteen turvallisuus

- Oletusarvoisesti URL-osoitteen on käytettävä `http://` tai `https://` -alkua ja se saa viitata vain julkisiin osoitteisiin. Silmukka-, yksityis-, linkkilokaali-, monilähetys- ja pilvimetatieto-osoitteet estetään.
- Heym vahvistaa selvityt osoitteet ja lukitsee yhteyden kohteen estääkseen DNS-rebindingin. Ympäristön välityspalvelimet otetaan pois käytöstä suojauksen ollessa aktiivisena. Uudelleenohjauksia ei seurata oletusarvoisesti; lisää cURL:n `-L`-optio niiden seuraamiseksi. Kun seuraaminen on käytössä, jokainen uudelleenohjausvaihe tarkistetaan saman julkisten osoitteiden käytännön mukaan ja lukitaan ennen yhteyden muodostamista.
- Luotetuissa itse isännöidyissä käyttöönotoissa, jotka tarkoituksella yhdistävät sisäisiin palveluihin, voidaan asettaa `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`. Säilytä oletusarvo isännöidyissä tai monivuokralaisissa käyttöönotoissa.

**Päivityshuomio versiolle v0.0.105:** Tämä koko käyttöönotoa koskeva käytäntö suojaa nyt myös tunnistetiedoista johdettuja kohteita, joita käyttävät Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, mukautetut LLM-suoritukset ja mallien löytäminen, tekoälyavustaja, kaiteet ja RAG-upotukset. Olemassa olevat tunnistetiedot, jotka viittaavat silmukka-, yksityis- tai linkkilokaaliosoitteisiin, hylätään, ellei `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` ole käytössä luotetussa itse isännöidyssä käyttöönotossa. Kun suojaus on käytössä, suojatut HTTP-asiakkaat ohittavat `HTTP_PROXY`- ja `HTTPS_PROXY`-asetukset; opt-outin käyttöönotto palauttaa ne. Operaattorin CA-paketit, jotka on määritetty `SSL_CERT_FILE`- tai `SSL_CERT_DIR`-muuttujien kautta, pysyvät tuettuina. ClickHouse tarkistetaan ennen yhteyden avaamista, mutta yhteyttä ei lukita muodostusvaiheessa, koska clickhouse-connect käyttää omaa urllib3-kuljetustaan.

## Aiheeseen liittyvää

- [Solmutyypit](../reference/node-types.md) – Yleiskatsaus kaikista solmutyypeistä
- [Triggerit](../reference/triggers.md) – HTTP workflown alkupisteenä
- [Tunnistetietovälilehti](../tabs/credentials-tab.md) – Lisää API-avaimia tunnistautuneisiin pyyntöihin
