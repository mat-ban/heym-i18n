# RAG / Vector Store

**RAG / Vector Store** node lisab, uuendab (upsert), kustutab ja otsib dokumente vektorhoidlas, et toetada Retrieval Augmented Generation (RAG) töövoogu. Kasutage seda LLM-i konteksti rikastamiseks asjakohaste dokumentidega ning selle konteksti sünkroonituna hoidmiseks süsteemiga, kust dokumendid pärinevad.

Sõlmel on **Database** rippmenüü, mis valib taustsüsteemi:

- **Qdrant** – salvestab vektorid välisesse Qdrant serverisse (nõuab *RAG: Qdrant + OpenAI* mandaati).
- **Postgres (pgvector)** – salvestab vektorid Heymi enda Postgres andmebaasi, ilma välise teenuseta (nõuab *RAG: Psql + OpenAI* mandaati).

Vaikeväärtus on **Qdrant** tagasiühilduvuse huvides. Database'i muutmine filtreerib **Vector Store** loendi selle andmebaasiga seotud hoidlatele. Mõlemad taustsüsteemid toetavad samu toiminguid, metaandmete filtreerimist, hübriidotsingut (vektor + BM25) ja Cohere ümberjärjestamist (reranking).

Mõlemale taustsüsteemile saab juurde pääseda ka *RAG: Custom Embeddings* mandaadi kaudu, mis
asendab OpenAI mis tahes OpenAI-ga ühilduva embedding-endpointiga ja määrab oma vektorhoidla
nime. Sellisest mandaadist loodud hoidla kuvatakse selle Database'i all, millele see on
suunatud. Vt [Custom Embeddings](../reference/integrations.md#custom-embeddings-rag).

## Ülevaade

| Property | Value |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.results` / `$nodeLabel.reranked` / `$nodeLabel.hybrid` / `$nodeLabel.count` (search), `$nodeLabel.point_id` (insert, upsert), `$nodeLabel.deleted` (delete) |

## Parameetrid

| Parameter | Type | Description |
|-----------|------|-------------|
| `dbType` | `"qdrant"` \| `"pgvector"` | Vector store backend (default: `"qdrant"`) |
| `vectorStoreId` | UUID | Vector store from [Vectorstores](../tabs/vectorstores-tab.md) tab |
| `ragOperation` | `"insert"` \| `"upsert"` \| `"delete"` \| `"search"` | Operation type (also `operation`) |
| `documentContent` | expression | Document text to store (insert, upsert) |
| `documentMetadata` | JSON string | Salvestatud dokumentide metaandmed (insert, upsert); väärtused toetavad avaldisi või kogu väli võib olla üks avaldis, näiteks `$start.meta`. Tekst, mis ei ole kehtiv JSON, või väärtus, mis ei ole objekt, nurjab sõlme selle asemel, et dokument metaandmeteta salvestada |
| `documentIdField` | string | Payload field holding the unique id (upsert, delete; default `doc_id`) |
| `documentId` | expression | Value of the unique id (upsert, delete) |
| `queryText` | expression | Search query (search only) |
| `searchLimit` | number | Max results (default: 5) |
| `metadataFilters` | JSON string | Otsingu metaandmefiltrid (väärtused toetavad avaldisi või kogu väli võib olla üks avaldis, näiteks `$start.filter`). Tekst, mis ei ole kehtiv JSON, või väärtus, mis ei ole objekt, nurjab sõlme selle asemel, et filtrita otsida |
| `hybridSearch` | boolean | Vektorotsingu kombineerimine BM25 märksõnaotsinguga (ainult search; vaikimisi: väljas) |
| `enableReranker` | boolean | Use Cohere to rerank search results |
| `rerankerCredentialId` | UUID | Cohere or Decision Model credential for reranking |
| `rerankerTopN` | number | Number of top results to keep after reranking |

## Toimingud

Sinuga jagatud hoidlas nõuab **Search** lugemisjagamist. **Insert**, **Upsert** ja **Delete** nõuavad kirjutamisjagamist; lugemisjagamise korral nurjub sõlm teatega „Write access required for this operation”. Vaata [Vectorstores › Sharing](../tabs/vectorstores-tab.md#sharing).

### Insert

Lisab dokumente vektorhoidlasse.

| Field | Required | Description |
|-------|----------|-------------|
| `documentContent` | yes | Text to embed and store |
| `documentMetadata` | no | JSON object, e.g. `{"source": "user", "category": "general"}` |

**Output:** `$nodeLabel.success`, `$nodeLabel.point_id` (salvestatud punkti id)

### Metaandmete avaldised

Metaandmete väärtused aktsepteerivad avaldisi, seega saab dokumendi salvestada koos käivituse kontekstiga:

```json
{ "url": "$start.url", "category": "faq" }
```

Avaldised lahendatakse pärast JSON-i parsimist, mitte teksti asendamise teel, seega
väärtus, mis sisaldab jutumärki või reavahetust, ei saa objekti lõhkuda. Väärtus, mis on
tervikuna üks avaldis, säilitab oma lahendatud tüübi — `{"count": "$start.count"}` salvestab
arvu, mitte `"7"` — mis on oluline, sest otsingu `metadataFilters` sobitab täpse tüübi järgi.
Segatekst nagu `"page $start.count"` lahendatakse stringiks ning pesastatud objektid ja
massiivid käiakse samuti läbi.

Sama kehtib `upsert`-i ja otsingu `metadataFilters` kohta: see parsitakse esmalt ja selle
väärtused lahendatakse seejärel samade reeglite järgi. Seega filter kujul
`{"count": "$start.count"}` sobitab arvu, mille insert salvestas, mitte stringi `"7"`.

Kogu väli võib olla ka üks avaldis, näiteks `$start.meta`, et võtta objekt käitusest. See lahendatakse üks kord: objekt või JSON-objekti sisaldav tekst kasutatakse sellisena, nagu see on. Selle väärtused pärinevad juba käitusest, nii et `$` nende sees jääb tekstiks ja numbrid jäävad numbriteks.

Tühi, `{}` ja `null` ei salvesta enda metaandmeid (ja otsivad filtrita). Kõik muu, mis ei ole JSON-objekt, nurjab sõlme: tekst, mis ei ole kehtiv JSON, massiiv või väärtus, ja avaldis, mis ei lahene objektiks. Dokumendi salvestamine ilma selle metaandmeteta jätaks selle välja igast otsingust, mis on nende metaandmete järgi filtreeritud.

### Milline workflow dokumenti salvestas

Dokument, mis on salvestatud ilma oma `source`-ita, tembeldatakse workflow'ga, mis selle
salvestas, kujul `source: "workflow:<workflow name>"`. [Vectorstores](../tabs/vectorstores-tab.md)
vahekaart rühmitab need **Added workflow: _name_** alla, seega hoidla sisu näitab, kust iga
dokument pärineb, ja ühe workflow' dokumendid saab rühmana kustutada. `source`-i ise
`documentMetadata`-s määramine võidab alati tembeldamise üle.

### Upsert

Lisab dokumendi või asendab sama unikaalse id all juba salvestatud dokumendi.

Id on väli **payload'i sees**, mitte hoidla sisemine point id, seega dokument säilitab
identifikaatori, mida teie enda süsteem juba kasutab — CRM-kirje id, SKU, lehe slug.
`documentIdField` nimetab selle välja ja `documentId` kannab selle väärtust.

| Field | Required | Description |
|-------|----------|-------------|
| `documentId` | yes | Unique id of the document (supports expressions) |
| `documentContent` | yes | Text to embed and store |
| `documentIdField` | no | Payload field the id lives in (default `doc_id`) |
| `documentMetadata` | no | JSON object, e.g. `{"source": "crm", "url": "$start.url"}` (values support expressions) |

Kõik punktid, mille id-väli ühtib, eemaldatakse esmalt, seega dokument, mis oli varem
salvestatud mitme tükina, asendatakse tervikuna, mitte ei dubleerita. Id-väli kirjutatakse
payload'i teie eest ja point id jääb sama dokumendi upsert'ide vahel stabiilseks.

**Output:** `$nodeLabel.point_id`, `$nodeLabel.document_id`, `$nodeLabel.replaced` (boolean —
kas olemasolev versioon asendati), `$nodeLabel.replaced_count`
### Kustutamine

Eemaldab dokumendi sama unikaalse id järgi.

| Väli | Kohustuslik | Kirjeldus |
|-------|----------|-------------|
| `documentId` | jah | Dokumendi unikaalne id (toetab avaldisi) |
| `documentIdField` | ei | Payload väli, milles id asub (vaikimisi `doc_id`) |

**Väljund:** `$nodeLabel.deleted` – `true`, kui vähemalt üks punkt vastas, `false`, kui id
ei olnud hoidlas. `$nodeLabel.deleted_count` sisaldab, mitu punkti eemaldati.

Sellise id kustutamine, mida pole olemas, ei ole viga: sõlm õnnestub väärtusega `deleted: false`, seega
puhastusharu ei vaja ees kaitset.

### Otsing

Semantiline otsing sarnaste dokumentide leidmiseks.

| Väli | Kohustuslik | Kirjeldus |
|-------|----------|-------------|
| `queryText` | jah | Otsingupäring |
| `searchLimit` | ei | Maksimaalne tulemuste arv (vaikimisi: 5) |
| `metadataFilters` | ei | Filtreeri metaandmete järgi (täpne vastavus JSON-objektina, väärtused toetavad avaldisi) |
| `hybridSearch` | ei | Vektorsarnasuse sulandamine BM25 märksõnasobitusega (vaata [Hübriidotsing](#hubriidotsing)) |
| `enableReranker` | ei | Luba Cohere ümberjärjestamine parema asjakohasuse saavutamiseks |
| `rerankerCredentialId` | ümberjärjestamise korral | Cohere mandaat |
| `rerankerTopN` | ei | Lõplik tulemuste arv pärast ümberjärjestamist |

**Väljund:** `$nodeLabel.results` – massiiv kujul `{ id, text, score, metadata }`

Kui ümberjärjestamine on lubatud:

- `$nodeLabel.reranked` muutub väärtuseks `true`
- Iga tulemus sisaldab ka `relevance_score`
- `score` jääb algseks vektorsarnasuse skooriks
- `relevance_score` on Cohere ümberjärjestaja skoor


#### Hübriidotsing

Vektorotsing leiab teksti, millel on päringuga sama tähendus. Tekst, mis sisaldab ainult täpseid sõnu, võib jääda madalamale kohale: tootekood, piletinumber, isiku nimi, viga nagu `ERR-4021`. Lülitage sisse **Hübriidotsing** ja sõlm käivitab vektorotsingu kõrval märksõnaotsingu ning liidab mõlemad loendid, nii et üks päring leiab mõlemat tüüpi vasteid.

1. Vektorotsing tagastab oma parimad vasted täpselt nagu ilma hübriidotsinguta.
2. Märksõnaotsing hindab salvestatud teksti päringu sõnade suhtes **BM25** abil, mis premeerib haruldasi sõnu, korduvaid sõnu ja lühemaid dokumente.
3. Kaks järjestatud loendit liidetakse **reciprocal rank fusion** abil. Mõlema loendi tipu lähedal asuv dokument seatakse esikohale ja dokument, mille leidis ainult üks loend, ilmub samuti.

Metaandmete filtrid kehtivad mõlemale otsingule ning Cohere ümberjärjestaja, kui see on lubatud, töötab liidetud loendil.

Iga tulemus kannab mõlema otsingu skoori:

| Väli | Tähendus |
|------|----------|
| `score` | Liidetud skoor vahemikus 0 kuni 1. `1` tähendab, et dokument oli mõlemas otsingus esikohal. |
| `vector_score` | Vektorsarnasus (0 kuni 1). `null`, kui dokument leiti ainult märksõnaotsinguga. |
| `keyword_score` | BM25 skoor. `null`, kui ükski päringu sõnadest ei esine dokumendis. |

`$nodeLabel.hybrid` on `true`, kui hübriidotsing teostati.

Hea teada:

- Liidetud `score` seab tulemused üksteise suhtes pingeritta. See ei ole vektorsarnasus, seega lihtotsingu jaoks kohandatud lävend ei kandu otse üle.
- Päringu sõnad teisendatakse väiketähtedeks ning jagatakse tühikute ja kirjavahemärkide järgi, nii et `ERR-4021` otsitakse kui `err` ja `4021`. Märksõnaotsing kasutab kuni esimesed 16 päringu erinevat sõna.
- Qdrant: esimene hübriidotsing kollektsioonis ehitab täistekstiindeksi payload-väljale `text`, mis nõuab kirjutamisõigusega Qdrant-võtit. Suurte kollektsioonide puhul võtab see aega vaid ühe korra; hilisemad otsingud taaskasutavad indeksit.
- Postgres (pgvector): andmebaasi migratsioon `142_vsi_text_search_index` lisab täistekstiindeksi. Käivitage pärast värskendamist `alembic upgrade head`. Hübriidotsing töötab ka ilma indeksita, kuid suurte hoidlate puhul aeglasemalt.
- Iga päringu puhul loeb märksõnaotsing kuni 200 vastavat dokumenti, alustades kõige haruldasematest päringusõnadest, kuna neil on suurim kaal.
## Tulemustele juurdepääs

- `$ragNode.results.first().text` – parima tulemuse sisu
- `$ragNode.results.first().score` – sarnasuse skoor (0–1), või liidetud skoor hübriidotsinguga
- `$ragNode.results.first().keyword_score` – BM25 skoor (hübriidotsing)
- `$ragNode.results.first().vector_score` – vektorsarnasus (hübriidotsing)
- `$ragNode.results.first().metadata.source` – parima tulemuse metaandmed
- `$ragNode.results.map("item.text").join("\n\n")` – ühenda LLM-i konteksti jaoks
- `$ragNode.reranked` – kas ümberjärjestamist rakendati
- `$ragNode.hybrid` – kas rakendati hübriidotsingut
- `$ragNode.count` – tagastatud tulemuste arv
- `$ragNode.replaced` – kas upsert asendas olemasoleva dokumendi
- `$ragNode.deleted` – kas kustutamine eemaldas midagi

## Näide – Otsing

```json
{
  "type": "rag",
  "data": {
    "label": "searchDocs",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "search",
    "queryText": "$userInput.body.text",
    "searchLimit": 5,
    "metadataFilters": "{\"category\": \"faq\"}",
    "enableReranker": true,
    "rerankerCredentialId": "cohere-credential-uuid",
    "rerankerTopN": 5
  }
}
```

## Näide – Hübriidotsing

```json
{
  "type": "rag",
  "data": {
    "label": "findTicket",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "search",
    "queryText": "$userInput.body.text",
    "searchLimit": 5,
    "hybridSearch": true
  }
}
```

## Näide – Sisestamine

```json
{
  "type": "rag",
  "data": {
    "label": "insertDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "insert",
    "documentContent": "$userInput.body.text",
    "documentMetadata": "{\"source\": \"user_input\"}"
  }
}
```

## Näide – Upsert

```json
{
  "type": "rag",
  "data": {
    "label": "syncDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "upsert",
    "documentIdField": "doc_id",
    "documentId": "$userInput.body.id",
    "documentContent": "$userInput.body.text",
    "documentMetadata": "{\"source\": \"crm\"}"
  }
}
```

## Näide – Kustutamine

```json
{
  "type": "rag",
  "data": {
    "label": "removeDoc",
    "vectorStoreId": "vector-store-uuid",
    "ragOperation": "delete",
    "documentIdField": "doc_id",
    "documentId": "$userInput.body.id"
  }
}
```

## Seotud

- [Miks Heym](../getting-started/why-heym.md) – Sisseehitatud RAG agentide käituskeskkonna osana
- [Sõlmede tüübid](../reference/node-types.md) – Ülevaade kõigist sõlmede tüüpidest
- [Vektorhoidlate vaheleht](../tabs/vectorstores-tab.md) – Vektorhoidlate loomine ja haldamine
- [Kolmandate osapoolte integratsioonid](../reference/integrations.md#qdrant) – Qdranti ja Postgresi (pgvector) mandaatide seadistamine
- [Agendi sõlm](./agent-node.md) – RAG tulemuste kasutamine agendi kontekstina
- [LLM sõlm](./llm-node.md) – RAG tulemuste suunamine LLM-i süsteemi prompti

Set **Reranker Credential** (`rerankerCredentialId`) to a Cohere or Decision Model credential to rerank retrieved chunks against the query before returning them to context.
