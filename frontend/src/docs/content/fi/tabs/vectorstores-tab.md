# Vektorivarastot-välilehti

**Vektorivarastot**-välilehdellä hallinnoidaan [RAG](../nodes/rag-node.md)-solmuissa käytettäviä vektorivarastoja. Voit luoda varastoja, ladata tiedostoja ja jakaa niitä tiimisi kanssa.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Katso Vektorivarastot-esittely</a></p>

## Vektorivaraston luominen

1. Valitse **Uusi vektorivarasto**
2. Anna nimi ja valinnainen kuvaus
3. Valitse vektorivaraston **tunnistetiedot** – *RAG: Qdrant + OpenAI* (ulkoinen Qdrant-palvelin), *RAG: Psql + OpenAI* (Heymin oma Postgres-tietokanta pgvectorin kautta) tai *RAG: Custom Embeddings* (mikä tahansa OpenAI-yhteensopiva upotuspäätepiste, kumpaan tahansa taustajärjestelmään). Tunnistetiedot määrittävät varaston taustajärjestelmän.
4. Aseta valinnainen mukautettu kokoelmannimi (oletuksena automaattisesti luotu)
5. Tallenna

> Varaston taustajärjestelmä määräytyy sen tunnistetietojen perusteella luontivaiheessa. RAG-solmun **Tietokanta**-pudotusvalikossa suodatetaan varastot vastaamaan valittua taustajärjestelmää.

## Tiedostojen lataaminen

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word-asiakirjat** – leipäteksti luetaan järjestyksessä: kappaleet, taulukkorivit, sisältöohjaimet ja tekstiruudut. Seuratut muutokset lasketaan hyväksytyiksi. Ylä- ja alatunnisteet, alaviitteet ja kommentit jätetään pois
- **Excel-työkirjat** – jokainen laskentataulukko luetaan. Sen ensimmäinen ei-tyhjä rivi nimeää sarakkeet, ja jokaisesta seuraavasta rivistä tulee yksi chunk, `Column: value | Column: value`, kuten CSV-rivistä. Jokainen chunk säilyttää `sheet`-arvonsa ja `row`-numeronsa sellaisina kuin Excel ne näyttää. Nimeämätön sarake tunnistetaan kirjaimestaan, ja kaavat luetaan Excelin viimeksi tallentamana arvona
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Kaksoiskappaleiden käsittely** – Valitse, korvataanko vai ohitetaanko samannimiset tiedostot
- **Edistyminen** – Latauksen edistyminen näkyy tiedostojen käsittelyn aikana

Kuva, jossa ei ole luettavaa tekstiä, Word-asiakirja tai Excel-työkirja, jossa ei ole tekstiä, äänitiedosto, jossa ei ole puhetta, ja toisen tyyppinen binaaritiedosto hylätään viestillä.

## Sisällön hallinta

- **Näytä kohteet** – Näe lähderyhmät ja dokumenttien määrät varastokohtaisesti. Ladatut tiedostot ryhmittyvät tiedostonimen alle; [RAG-solmun](../nodes/rag-node.md) tallentamat dokumentit, joilla ei ole omaa `source`-arvoa, ryhmittyvät **Lisätty workflow: _nimi_** -otsikon alle, nimettynä niitä kirjoittaneen workflown mukaan
- **Poista lähteet** – Poista tiettyjä tiedostoja tai lähderyhmiä varastosta, mukaan lukien kaikki yhden workflown lisäämät dokumentit
- **Muokkaa varastoa** – Muuta nimeä, kuvausta tai tunnistetietoja
- **Haku** – `POST /api/vector-stores/{id}/search` `query`-parametrilla (ja `limit`-arvolla 1–20, oletus 5) palauttaa samat tietopalat (chunks), jotka RAG-solmun haku palauttaisi, paras osuma ensin, kukin pisteineen ja lähteineen. Heym Workin RAG-näkymä käyttää sitä haun testaamiseen

## Jakaminen

Omistaja jakaa storen käyttäjille sähköpostitse tai tiimille ja valitsee jokaiselle jakamiselle käyttöoikeuden:

| Käyttöoikeus | Mitä käyttäjä voi tehdä |
|------------|----------------------|
| **Read** | Nähdä storen ja sen asiakirjat, hakea siitä ja käyttää sitä RAG `search` -toiminnoissa |
| **Write** | Kaikki, mitä Read sallii, sekä asiakirjojen lataaminen, asiakirjojen ja chunkien poistaminen, epäonnistuneiden taustalatausten hylkääminen ja RAG `insert`-, `upsert`- ja `delete` -toimintojen suorittaminen |

Muuta jakamisen käyttöoikeutta valintaikkunan avattavasta valikosta tai poista jakaminen
Storen uudelleennimeäminen, poistaminen ja jakaminen pysyvät omistajalla
Ennen käyttöoikeuksia luodut jakamiset ovat **Read**
Käyttäjä, joka saavuttaa storen useiden jakamisten kautta, saa vahvimman
Jaetut storet näyttävät käyttöoikeutensa kortissa (**Shared · Read** tai **Shared · Write**)
`POST /api/vector-stores/{id}/shares` ja `/team-shares` hyväksyvät `permission`-parametrin (`read` tai `write`, oletus `read`); olemassa olevan käyttäjän tai tiimin uudelleenlähetys päivittää sen käyttöoikeuden

## Chatista ja MCP:stä

[Chat](./chat-tab.md), Heym Workin Chat, [MCP-työkalu](./mcp-tab.md) `heym_chat` ja [A2A](../reference/a2a.md) käsittelevät vector store -varastojasi tietopohjina:

- **Kysymyksen esittäminen** – Kun storen nimi tai kuvaus sopii kysymykseen, esimerkiksi ”mitä palautuskäytäntömme sanoo digitaalisista tuotteista?”, Chat hakee tästä storesta ennen workflown suorittamista ja vastaa vastaavista chunkeista nimeten käyttämänsä asiakirjat. Se voi hakea enintään viidestä storesta yhdessä vaiheessa ja kertoo, jos mikään niistä ei kata kysymystä
- **Storien ja asiakirjojen listaaminen** – Kysy, mitä tietopohjia sinulla on tai mitä asiakirjoja jossakin on; Chat listaa jokaisen asiakirjan ja sen chunk-määrän
- **Käyttöoikeus** – Chat tavoittaa omistamasi storet ja ne, jotka on jaettu kanssasi suoraan tai tiimin kautta, ja hakee niistä samalla search-endpointilla kuin Heym Work
- **Kuvauksilla on väliä** – Joka kierroksella Chat näkee enintään 50 storen nimen ja kuvauksen ensimmäiset 200 merkkiä (loput se listaa pyydettäessä), joten lyhyt kuvaus storen sisällöstä auttaa sitä valitsemaan oikean

## Käyttö workflowissa

[RAG-solmun](../nodes/rag-node.md) asetuksissa valitse vektorivarasto nimen perusteella. Solmu hakee relevantit osiot ja täydentää LLM-kontekstia niillä.

## Liittyvät aiheet

- [Tunnistetiedot-välilehti](./credentials-tab.md) – Vektorivarastojen tunnistetietojen asetukset (Qdrant, Postgres tai mukautetut upotukset)
- [RAG-solmu](../nodes/rag-node.md) – Solmun viite
- [Workflowt-välilehti](./workflows-tab.md) – Luo RAGia käyttäviä workflowja
- [Kontekstuaalinen esittely](../reference/contextual-showcase.md) – Tiivis sivun opas hallintapaneelin käyttöliittymäosille
