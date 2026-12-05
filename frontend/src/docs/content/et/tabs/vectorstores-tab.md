# Vektorhoidlate vahekaart

**Vektorhoidlate** vahekaart haldab vektorhoidlaid, mida kasutavad [RAG](../nodes/rag-node.md) sõlmed. Looge hoidlaid, laadige üles dokumente ja jagage neid oma meeskonnaga.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Vaadake vektorhoidlate demo</a></p>

## Vektorhoidla loomine

1. Klõpsake **Uus vektorhoidla**
2. Sisestage nimi ja valikuline kirjeldus
3. Valige vektorhoidla **mandaat** – *RAG: Qdrant + OpenAI* (väline Qdrant server), *RAG: Psql + OpenAI* (Heymi enda Postgres andmebaas pgvectori kaudu) või *RAG: Custom Embeddings* (ükskõik milline OpenAI-ga ühilduv embedding endpoint, mis on suunatud kummale tahes taustsüsteemile). Mandaat määrab hoidla taustsüsteemi.
4. Soovi korral määrake kohandatud kogu nimi (vaikimisi automaatselt genereeritud)
5. Salvestage

> Hoidla taustsüsteem määratakse selle mandaadiga loomise hetkel. RAG sõlmes filtreerib **Database** rippmenüü hoidlad vastava taustsüsteemi järgi.

## Dokumentide üleslaadimine

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Wordi dokumendid** – sisu loetakse järjestuses: lõigud, tabeliread, sisukontrollid ja tekstikastid. Jälgitud muudatused loetakse vastuvõetuks. Päised, jalused, joonealused märkused ja kommentaarid jäetakse välja
- **Exceli töövihikud** – iga tööleht loetakse. Selle esimene mittetühi rida nimetab veerud ja igast järgmisest reast saab üks chunk, `Column: value | Column: value`, nagu CSV-rida. Iga chunk säilitab oma `sheet` ja `row` numbri nii, nagu Excel neid näitab. Nimetu veerg tähistatakse selle tähega ja valemid loetakse Exceli viimati salvestatud väärtusena
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplikaatide käsitlemine** – Valige, kas duplikaatfailinimed kirjutatakse üle või jäetakse vahele
- **Edenemine** – Üleslaadimise edenemist kuvatakse ingestimise ajal

Loetava tekstita pilt, tekstita Wordi dokument või Exceli töövihik, kõneta helifail ja muud tüüpi binaarfail lükatakse tagasi teatega.

## Sisu haldamine

- **Üksuste vaatamine** – Vaadake allikarühmi ja dokumentide arvu hoidla kohta. Üleslaaditud failid
  rühmitatakse nende failinime järgi; dokumendid, mille [RAG sõlm](../nodes/rag-node.md) salvestas ilma
  oma `source`-ita, rühmitatakse **Lisatud workflow: _nimi_** alla, nimetades workflow'd, mis
  need kirjutas
- **Allikate kustutamine** – Eemaldage hoidlast konkreetseid faile või allikarühmi, sealhulgas
  kõik, mille üks workflow lisas
- **Hoidla muutmine** – Muutke nime, kirjeldust või mandaati
- **Otsing** – `POST /api/vector-stores/{id}/search` koos parameetriga `query` (ja `limit` vahemikus 1 kuni 20,
  vaikimisi 5) tagastab tükid (chunks), mille tagastaks RAG-sõlme otsing, parim vaste esimesena, igaüks koos oma
  skoori ja allikaga. Heym Worki RAG-ekraan kasutab seda päringute testimiseks

## Jagamine

Omanik jagab store'i kasutajatega e-posti teel või meeskonnaga ning valib iga jagamise jaoks õiguse:

| Õigus | Mida kasutaja saab teha |
|------------|----------------------|
| **Read** | Näha store'i ja selle dokumente, otsida sellest ja kasutada seda RAG `search` toimingutes |
| **Write** | Kõik, mida Read lubab, pluss dokumentide üleslaadimine, dokumentide ja chunk'ide kustutamine, ebaõnnestunud taustalaadimiste kõrvalejätmine ja RAG `insert`, `upsert` ja `delete` toimingute käivitamine |

Muutke jagamise õigust dialoogi rippmenüüst või eemaldage jagamine
Store'i ümbernimetamine, kustutamine ja jagamine jäävad omanikule
Enne õiguste olemasolu loodud jagamised on **Read**
Kasutaja, kes jõuab store'ini mitme jagamise kaudu, saab tugevaima
Jagatud store'id näitavad oma õigust kaardil (**Shared · Read** või **Shared · Write**)
`POST /api/vector-stores/{id}/shares` ja `/team-shares` võtavad vastu `permission`'i (`read` või `write`, vaikimisi `read`); olemasoleva kasutaja või meeskonna uuesti postitamine uuendab selle õigust

## Chatist ja MCP-st

[Chat](./chat-tab.md), Heym Worki Chat, [MCP tööriist](./mcp-tab.md) `heym_chat` ja [A2A](../reference/a2a.md) käsitlevad teie vector store'sid teadmistebaasidena:

- **Küsimuse esitamine** – Kui store'i nimi või kirjeldus sobib küsimusega, näiteks „mida ütleb meie tagastuspoliitika digitaalsete kaupade kohta?”, otsib Chat sellest store'ist enne workflow käivitamist ja vastab sobivatest chunk'idest, nimetades kasutatud dokumendid. Ta saab ühe sammuga otsida kuni viiest store'ist ja ütleb, kui ükski neist küsimust ei kata
- **Store'ide ja dokumentide loetlemine** – Küsige, millised teadmistebaasid teil on või millised dokumendid ühes neist on; Chat loetleb iga dokumendi koos selle chunk'ide arvuga
- **Juurdepääs** – Chat jõuab store'ideni, mis kuuluvad teile, ja nendeni, mis on teiega jagatud otse või meeskonna kaudu, ning otsib neist sama search-endpointi kaudu nagu Heym Work
- **Kirjeldused loevad** – Iga voor näitab Chatile kuni 50 store'i nime ja kirjelduse esimest 200 tähemärki (ülejäänud loetleb ta nõudmisel), seega lühike kirjeldus sellest, mida store sisaldab, aitab tal õige valida

## Kasutamine workflow'des

Valige [RAG sõlmes](../nodes/rag-node.md) vektorhoidla nime järgi. Sõlm otsib välja asjakohased tükid ja täiendab nendega LLM-i konteksti.

## Seotud

- [Mandaatide vahekaart](./credentials-tab.md) – Vektorhoidla mandaadi seadistamine (Qdrant, Postgres või kohandatud embeddingud)
- [RAG sõlm](../nodes/rag-node.md) – Sõlme viide
- [Workflow'de vahekaart](./workflows-tab.md) – Looge workflow'sid, mis kasutavad RAG-i
- [Kontekstuaalne showcase](../reference/contextual-showcase.md) – Kompaktne lehejuhend armatuurlaua vaadete jaoks
