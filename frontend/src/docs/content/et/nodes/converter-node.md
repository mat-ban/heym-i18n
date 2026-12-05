# Converter

**Converter** node teisendab andmeid ja faile formaatide vahel ilma koodi kirjutamata. See on tehnoloogianeutraalne, seega saab aja jooksul lisada rohkem formaate. See teisendab CSV, JSON ja XML andmeid mõlemas suunas, käivitab Tesseract OCR-i, et tõmmata tekst välja piltidelt ja PDF-idest, ning kirjutab salvestatud faili ümber teises formaadis. See transkribeerib ka kõne helifailidest tekstiks.

## Ülevaade

| Atribuut | Väärtus |
|----------|-------|
| Sisendid | 1 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.result` (parsitud andmed muunnoksel `csvToJson` / `xmlToJson`, tekst muunnoksel `jsonToCsv` / `jsonToXml`, eraldatud tekst muunnoksel `imageToText` / `pdfToText`, transkriptsioon muunnoksel `audioToText`, uue faili metaandmed muunnoksel `fileConvert`) |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `label` | string | Sõlme identifikaator (camelCase) |
| `conversion` | string | `csvToJson` (CSV-tekst → reaobjektide massiiv), `jsonToCsv` (objektide/ridade massiiv → CSV-tekst), `xmlToJson` (XML-tekst → objekt), `jsonToXml` (objekt → XML-tekst), `imageToText` (pildi OCR), `pdfToText` (iga valitud PDF-lehekülje OCR), `audioToText` (kõne transkribeerimine helifailist tekstiks) või `fileConvert` (salvestatud faili ümberkirjutamine teises formaadis) |
| `source` | expression | Teisendatavad andmed. Jätke tühjaks, et kasutada sõlme esimest sisendit |
| `delimiter` | string | Ühetäheline väljade eraldaja (vaikeväärtus `,`) |
| `hasHeader` | boolean | Ainult `csvToJson` — käsitle esimest rida päisena (vaikeväärtus `true`) |
| `trimValues` | boolean | Ainult `csvToJson` — eemalda tühikud päise nimede ja lahtri väärtuste ümbert (vaikeväärtus `true`) |
| `includeHeader` | boolean | Ainult `jsonToCsv` — kirjuta päiserida (vaikeväärtus `true`) |
| `converterColumns` | string | Ainult `jsonToCsv` — valikuline komaga eraldatud veergude järjekord |
| `converterFileId` | expression | Failiteisendused — loetav Heym Drive'i fail, nt `$Upload.file.id` |
| `converterTargetFormat` | string | Ainult `fileConvert` — väljundformaat (`pdf`, `docx`, `html`, `md`, `txt`, `csv`, `epub`, `jpg`, `png`, `bmp`, `webp`) |
| `ocrLanguage` | string | Ainult OCR — `auto` (vaikeväärtus), Tesseracti kood nagu `tur` või `custom` |
| `ocrLanguageCustom` | string | Ainult OCR — keelekoodid, mida kasutatakse, kui `ocrLanguage` on `custom`, nt `eng+tur` |
| `ocrEncoding` | string | Ainult OCR — märgistik, milleks tekst normaliseeritakse (vaikeväärtus `utf-8`) |
| `ocrNormalizeUnicode` | boolean | Ainult OCR — rakenda NFC-normaliseerimist (vaikeväärtus `true`) |
| `ocrPsm` | string | Ainult OCR — Tesseracti lehekülgede segmenteerimise režiim (vaikeväärtus `3`) |
| `ocrDpi` | number | Ainult `pdfToText` — lehekülgede rasterdamise DPI (vaikeväärtus `300`) |
| `ocrPageRange` | expression | Ainult `pdfToText` — `3` või `2-5`. Tühi tähendab iga lehekülge |
| `sttLanguage` | string | Ainult `audioToText`: `auto` (vaikeväärtus), keelekood nagu `tr` või `custom` |
| `sttLanguageCustom` | string | Ainult `audioToText`: keelekood, mida kasutatakse, kui `sttLanguage` on `custom`, nt `yue` |

## Käitumine

- **`csvToJson`** parsib lähteteksti CSV. Kui `hasHeader: true`, muutub iga rida objektiks, mille võtmeteks on päiseväärtused; kui `hasHeader: false`, muutub iga rida lahtriväärtuste massiiviks. Jutumärkides väljad, manustatud eraldajad ja manustatud reavahetused töödeldakse vastavalt RFC 4180-le. Alguses olev UTF-8 BOM (tavaline Exceli eksportides) eemaldatakse ning duplikaatsed päisenimed muudetakse unikaalseks, kirjutamata üle tegelikku veergu (`a, a, a_2` → `a`, `a_3`, `a_2`). Tab-eraldusega väärtuste parsimiseks määrake `delimiter` väärtuseks `\t`.
- **`trimValues`** (vaikeväärtus `true`) eemaldab ümbritseva tühiku päisenimedelt ja lahtriväärtustelt, **sealhulgas jutumärkides väljade seest** (`" padded "` → `padded`). RFC 4180 käsitleb jutumärkides tühikut andmetena, seega selle täpselt säilitamiseks määrake `trimValues: false`.
- **`jsonToCsv`** koostab CSV-teksti objektide (või massiivide) massiivist. Veergude järjekord võetakse `converterColumns`-ist, kui see on antud, vastasel juhul tuletatakse esimese objekti võtmetest. Väärtused, mis sisaldavad eraldajat, jutumärke või reavahetusi, tsiteeritakse automaatselt. Tekstiallikas, mis ei ole kehtiv JSON, näiteks NDJSON ühe objektiga rea kohta, või üksik JSON-väärtus nagu `"text"` või `123`, põhjustab sõlme nurjumise tühja CSV asemel. Algne UTF-8 BOM eiratakse.
- **`xmlToJson`** parsib XML-i objektiks. Atribuudid kasutavad `@` eesliiteid ja atribuutidega segatud tekst kasutab `#text`; korduvad sõsarelemendid muutuvad massiivideks. XML-olemite laiendamine on keelatud.
- **`jsonToXml`** serialiseerib objekti XML-dokumendiks. Objektil peab olema täpselt üks ülataseme võti, millest saab XML-i juurelement. Kasutage sama `@attribute` ja `#text` konventsiooni nagu `xmlToJson`-is, et luua atribuute ja teksti koos alamelementidega.
- **`imageToText`** käivitab Tesseracti üksiku pildi (PNG, JPEG, TIFF, WebP, BMP) peal.
- **`pdfToText`** rasteriseerib iga valitud lehekülje `ocrDpi` juures ja teeb sellele OCR-i. Iga lehekülg läbib OCR-i, seega digitaalne PDF, millel on täiesti korralik tekstikiht, loetakse ikkagi pikslitest uuesti. See hoiab skaneeritud ja digitaalsed dokumendid ühtlaselt käituvana, kiiruse hinnaga, seega kitsendage `ocrPageRange`-i pikkade failide puhul.
- **`audioToText`** transkribeerib helifailis oleva kõne (mp3, wav, ogg, opus ja flac; WhatsAppi häälsõnumid on `.opus` failid). Tuvastus töötab Heymi instanssis endas Whisperi mudeliga, nii et heli ei lahku kunagi instanssist ja mandaate pole vaja. Üks mitmekeelne mudel katab umbes sada keelt ja tuvastab, millist räägitakse. Salvestised võivad olla kuni 30 minuti pikkused.
- **`fileConvert`** kirjutab lähtefaili ümber teises formaadis ja salvestab tulemuse **uue** Drive-failina. Originaali ei muudeta kunagi. Dokumendid läbivad pandoc-i, pildid Pillow, ja JSON CSV-ks Pythoni csv-kirjutaja. Pilt ei saa muutuda dokumendiks ja dokument ei saa muutuda pildiks; tekstist pildilt välja lugemiseks kasutage `imageToText`.

## Faili sisseviimine

Faili teisendused loevad Heym Drive-ist, mitte teelt ega URL-ilt, seega fail tuleb esmalt salvestada. Kolm levinud ahelat:

- **[File upload trigger](./file-upload-trigger-node.md) → Converter** — suunake `converterFileId` väärtusele `$Upload.file.id`.
- **[Drive](./drive-node.md) (`downloadUrl`) → Converter** — tooge kaugfail Drive-i, seejärel edastage `$Download.id`.
- **[Agent](./agent-node.md) → Converter** — oskus, mis kirjutab faili, avaldab selle kujul `$reportAgent._generated_files[0].id`.

`converterFileId` võtab vastu ka terve failiobjekti (`$Upload.file`) või Heym allalaadimise URL-i; faili id tõmmatakse mõlemast välja. Fail peab olema teie oma või selline, mille meeskonnakaaslane on teiega jaganud.
## Keeled

`auto` (vaikeväärtus) käivitab esmalt Tesseracti orientatsiooni- ja kirjasüsteemi tuvastuse ning valib seejärel tuvastatud kirjasüsteemi jaoks parima installitud mudeli. Kirjasüsteemi mudelid nagu `Latin` või `Cyrillic` loevad iga keelt, mida selles kirjasüsteemis kirjutatakse — seetõttu tuleb auto-toiming toime nii türgi kui ka inglise arvega, ilma et peaks ütlema, kumb kumb on.

Keele nimetamine on siiski täpsem, kui see on teada. Kasutage üksikut koodi (`tur`) või ühendage mitu koodi märgiga `+` (`eng+tur`) segadokumentide jaoks — rohkem keeli tähendab aeglasemat ja veidi mürasemat tuvastust, seega hoidke nimekiri lühike. Koodid töötavad ainult siis, kui vastav keeleandmestik on backend'is installitud; kui valite puuduva keele, loetleb sõlm saadaolevad valikud.

Iga Heymi image sisaldab `osd`-d, inglise, türgi, saksa, prantsuse, hispaania, itaalia, portugali, hollandi, vene, araabia, lihtsustatud hiina, jaapani, korea keelt ning ladina, kirillitsa, araabia, HanS, jaapani ja hanguli kirjasüsteemi mudeleid.

## Kõne transkribeerimine

`audioToText` loeb salvestise Heym Drive'ist ja tagastab, mida öeldi. Tüüpilised allikad on [File upload trigger](./file-upload-trigger-node.md) kaudu saabunud häälsõnum, [Drive](./drive-node.md) sõlmega hangitud kõnesalvestis või [Slack](./slack-node.md) sõlme alla laaditud fail.

Jätke `sttLanguage` väärtusele `auto` ja mudel määrab keele kõne esimeste sekundite põhjal ning teatab selle kujul `$label.language`. Nimetage keel, kui see on teada: lühikesed klipid ja vaikusega või muusikaga algavad salvestised on kohad, kus tuvastus kõige tõenäolisemalt eksib. Koodid on Whisperi kasutatavad kahetähelised koodid, näiteks `en`, `tr`, `de`, `es`, `fr`, `ar`, `zh` ja `ja`.

Transkriptsioon tuleb tagasi ühe stringina väljal `$label.result` ja ajatemplitega osadena väljal `$label.segments`, mida on vaja subtiitrite jaoks või hetke tsiteerimiseks. Täpsus sõltub salvestisest: mikrofonile lähedal olev selge kõne transkribeeritakse hästi, samas kui kattuvad hääled, taustamüra ning nimed või tootenimetused on kohad, kus vead ilmnevad. Edastage transkriptsioon [LLM](./llm-node.md) või [Agent](./agent-node.md) sõlmele, kui soovite kokkuvõtet või puhastatud versiooni.

Transkribeerimine on CPU töö. Arvestage, et salvestis võtab paaril tuumal murdosa oma pikkusest ja väikesel instanssil kauem. Üle 30 minuti pikkune fail lükatakse tagasi, seega jagage pikad salvestised esmalt.

## Kodeering

Tuvastatud tekst on UTF-8 ja säilitab iga märgi, mille Tesseract tekitas. `ocrNormalizeUnicode` (vaikimisi sees) rakendab NFC-normaliseerimist, seega täht, mis on kirjutatud kujul `s` pluss ühendav sedilj, muutub üksikuks `ş`-ks — seda tasub sees hoida, sest need kaks vormi ei ole võrdlustes ega andmebaasipäringutes võrdsed.

`ocrEncoding` on oluline ainult siis, kui midagi allavoolu ei suuda kogu Unicode'i vahemikku salvestada. Valik `cp1254` või `iso-8859-9` hoiab türgi teksti puutumatuna, tagades samal ajal, et tulemus mahub sellesse märgistikku; `latin-1` ja `ascii` on kitsamad ja asendavad selle, mida nad esitada ei suuda, märgiga `?`. Jätke see väärtusele `utf-8`, välja arvatud juhul, kui sihtsüsteem sunnib teid muud valima.

## Väljund

`csvToJson`, `jsonToCsv`, `xmlToJson` ja `jsonToXml` tagastavad `$label.result` ja `$label.conversion`. OCR-i konversioonid lisavad:

| Väli | Kirjeldus |
|-------|-------------|
| `$label.result` | Kogu eraldatud tekst, lehed on ühendatud tühja reaga |
| `$label.language` | Mudel, mis tegelikult töötas (kasulik nägemaks, mille `auto` valis) |
| `$label.encoding` | Märgistik, millesse tekst normaliseeriti |
| `$label.page_count` | Tuvastatud lehtede arv |
| `$label.pages` | Massiiv kujul `{ page, text }` lehekaupa töötlemiseks |
| `$label.file` | Lähtefaili `{ id, filename, mime_type, size_bytes }` |

`audioToText` lisab:

| Väli | Kirjeldus |
|-------|-------------|
| `$label.result` | Kogu transkriptsioon |
| `$label.language` | Tuvastatud keelekood või valitud kood |
| `$label.duration_seconds` | Salvestise pikkus |
| `$label.segments` | Massiiv `{ start, end, text }` sekundites aegadega |
| `$label.file` | Lähtefaili `{ id, filename, mime_type, size_bytes }` |

`fileConvert` tagastab selle asemel uue faili:

| Väli | Kirjeldus |
|-------|-------------|
| `$label.id` | Äsja salvestatud faili UUID |
| `$label.filename` | Konverteeritud failinimi, baasnimi säilitatud ja laiend vahetatud |
| `$label.mime_type` | Uue faili MIME-tüüp |
| `$label.size_bytes` | Uue faili suurus |
| `$label.download_url` | Drive'i allalaadimise URL uue faili jaoks |
| `$label.source_file` | Konverteeritud faili metaandmed |

## Näide

```json
{
  "type": "converter",
  "data": {
    "label": "toRows",
    "conversion": "csvToJson",
    "source": "$userInput.body.text",
    "delimiter": ",",
    "hasHeader": true
  }
}
```

Sisendi `name,age\nAda,36` korral pääsevad allavoolu sõlmed parsitud ridadele ligi avaldise `$toRows.result` kaudu (`[{ "name": "Ada", "age": "36" }]`).

XML-i konverteerimine JSON-iks:

```json
{
  "type": "converter",
  "data": {
    "label": "xmlToObject",
    "conversion": "xmlToJson",
    "source": "$webhook.body"
  }
}
```

Sisendi `<person id="1"><name>Ada</name></person>` korral on `$xmlToObject.result` väärtus `{ "person": { "@id": "1", "name": "Ada" } }`. XML-i loomiseks edastage see objekt teisele Converter-sõlmele väärtusega `conversion: "jsonToXml"`.

Skaneeritud arve lugemine, mis on üles laaditud file upload triggeri kaudu:

```json
{
  "type": "converter",
  "data": {
    "label": "readInvoice",
    "conversion": "pdfToText",
    "converterFileId": "$Upload.file.id",
    "ocrLanguage": "tur",
    "ocrEncoding": "utf-8",
    "ocrDpi": 300,
    "ocrPageRange": "1-3"
  }
}
```

Seejärele saab allavoolu asuv [Agent](./agent-node.md) või [LLM](./llm-node.md) sõlm eraldada `$readInvoice.result` seest struktureeritud väljad.

File upload triggeri kaudu üles laaditud häälsõnumi transkribeerimine:

```json
{
  "type": "converter",
  "data": {
    "label": "transcribe",
    "conversion": "audioToText",
    "converterFileId": "$audio.file.id",
    "sttLanguage": "auto"
  }
}
```

`$transcribe.result` sisaldab transkriptsiooni ja `$transcribe.language` tuvastatud keelt, valmis LLM-sõlmele, mis sõnumi kokku võtab või suunab.

Agendi markdown-aruande muutmine PDF-iks:

```json
{
  "type": "converter",
  "data": {
    "label": "convertDoc",
    "conversion": "fileConvert",
    "converterFileId": "$reportAgent._generated_files[0].id",
    "converterTargetFormat": "pdf"
  }
}
```

Allavoolu sõlmed loevad `$convertDoc.download_url`, et PDF-i jagada, või `$convertDoc.id`, et sellega [Drive'is](./drive-node.md) edasi töötada.

## Nõuded

OCR kutsub shelli kaudu välja `tesseract` ja poppleri `pdftoppm`, dokumentide teisendamine kasutab pandoci ja kõne transkribeerimine käivitab Whisperi mudeli. Kõik need on kaasas igas Heymi käitamisviisis, sealhulgas `run.sh`, docker-compose ja üksikus release-image'is Dockeris või Kuberneteses, seega pole midagi seadistada. Lehekülgede piirangud, ajapiirangud, maksimaalne DPI ja salvestise maksimaalne pikkus on platvormi fikseeritud väärtused, mitte seaded.

## Seotud

- [Set](./set-node.md) – Üksikute väljade teisendamine ja kaardistamine
- [JSON output mapper](./json-output-mapper-node.md) – JSON-vastuseobjekti loomine
- [File upload trigger](./file-upload-trigger-node.md) – Faili vastuvõtmine Heym Drive'i
- [Drive](./drive-node.md) – Failide salvestamine, toomine ja jagamine
- [Node Types](../reference/node-types.md) – Ülevaade kõigist sõlmetüüpidest
- [Expression DSL](../reference/expression-dsl.md) – Funktsioonid ja süntaks
