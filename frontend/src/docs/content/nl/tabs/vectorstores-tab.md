# Tabblad Vectoropslag

Het tabblad **Vectoropslag** beheert vectoropslag die wordt gebruikt door [RAG](../nodes/rag-node.md)-knooppunten. Maak opslag aan, upload documenten en deel deze met uw team.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Bekijk de Vectoropslag-demo</a></p>

## Een Vectoropslag aanmaken

1. Klik op **Nieuwe Vectoropslag**
2. Voer een naam en optionele beschrijving in
3. Selecteer een **referentie** voor de vectoropslag – *RAG: Qdrant + OpenAI* (externe Qdrant-server), *RAG: Psql + OpenAI* (Heym's eigen Postgres-database via pgvector), of *RAG: Custom Embeddings* (elk OpenAI-compatibel embedding-endpoint, gericht op beide backends). De referentie bepaalt de backend van de opslag.
4. Stel optioneel een aangepaste collectienaam in (standaard automatisch gegenereerd)
5. Opslaan

> De backend van een opslag wordt bij het aanmaken vastgelegd door de referentie. In een RAG-knooppunt filtert de vervolgkeuzelijst **Database** de opslag op de overeenkomende backend.

## Documenten uploaden

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word-documenten** – de hoofdtekst wordt op volgorde gelezen: alinea's, tabelrijen, inhoudsbesturingselementen en tekstvakken. Bijgehouden wijzigingen gelden als geaccepteerd. Kopteksten, voetteksten, voetnoten en opmerkingen blijven buiten beschouwing
- **Excel-werkmappen** – elk werkblad wordt gelezen. De eerste niet-lege rij benoemt de kolommen, en elke volgende rij wordt één chunk, `Column: value | Column: value`, zoals een CSV-rij. Elke chunk behoudt zijn `sheet` en zijn `row`-nummer zoals Excel dat toont. Een kolom zonder naam wordt met zijn letter aangeduid, en formules worden gelezen als de laatst door Excel opgeslagen waarde
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Omgaan met duplicaten** – Kies ervoor om dubbele bestandsnamen te overschrijven of over te slaan
- **Voortgang** – De uploadvoortgang wordt weergegeven tijdens de ingestie

Een afbeelding zonder leesbare tekst, een Word-document of Excel-werkmap zonder tekst, een audiobestand zonder spraak en een binair bestand van een ander type worden met een melding geweigerd.

## Content beheren

- **Items bekijken** – Bekijk bron-groepen en documentaantallen per opslag. Geüploade bestanden worden gegroepeerd
  onder hun bestandsnaam; documenten die een [RAG-knooppunt](../nodes/rag-node.md) heeft opgeslagen zonder een
  eigen `source` worden gegroepeerd onder **Added workflow: _naam_**, waarbij de workflow wordt genoemd die
  ze heeft geschreven
- **Bronnen verwijderen** – Verwijder specifieke bestanden of bron-groepen uit een opslag, inclusief
  alles wat één workflow heeft toegevoegd
- **Opslag bewerken** – Wijzig naam, beschrijving of referentie
- **Zoeken** – `POST /api/vector-stores/{id}/search` met een `query` (en een `limit` van 1 tot 20,
  standaard 5) retourneert de chunks die een zoekopdracht van een RAG-node zou retourneren, beste overeenkomst eerst, elk met zijn
  score en bron. Het RAG-scherm van Heym Work gebruikt dit om het ophalen te testen

## Delen

De eigenaar deelt een store met gebruikers via e-mail of met een team, en kiest per deling een machtiging:

| Machtiging | Wat de gebruiker kan doen |
|------------|----------------------|
| **Read** | De store en zijn documenten zien, doorzoeken en gebruiken in RAG-`search`-bewerkingen |
| **Write** | Alles wat Read toestaat, plus documenten uploaden, documenten en chunks verwijderen, mislukte achtergronduploads negeren en RAG-`insert`-, `upsert`- en `delete`-bewerkingen uitvoeren |

Wijzig de machtiging van een deling via de vervolgkeuzelijst in het dialoogvenster, of verwijder de deling
Hernoemen, verwijderen en delen van de store blijven bij de eigenaar
Delingen die zijn gemaakt voordat machtigingen bestonden, zijn **Read**
Een gebruiker die een store via meerdere delingen bereikt, krijgt de sterkste
Gedeelde stores tonen hun machtiging op de kaart (**Shared · Read** of **Shared · Write**)
`POST /api/vector-stores/{id}/shares` en `/team-shares` accepteren `permission` (`read` of `write`, standaard `read`); een bestaande gebruiker of team opnieuw posten werkt diens machtiging bij

## Vanuit Chat en MCP

[Chat](./chat-tab.md), de Chat van Heym Work, de `heym_chat`-[MCP-tool](./mcp-tab.md) en [A2A](../reference/a2a.md) behandelen je vector stores als kennisbanken:

- **Een vraag stellen** – Wanneer de naam of beschrijving van een store bij een vraag past, zoals "wat zegt ons retourbeleid over digitale goederen?", doorzoekt Chat die store voordat hij een workflow uitvoert en antwoordt hij vanuit de overeenkomende chunks, met vermelding van de gebruikte documenten. Hij kan tot vijf stores in één stap doorzoeken en zegt het wanneer geen ervan de vraag dekt
- **Stores en documenten opvragen** – Vraag welke kennisbanken je hebt, of welke documenten in een kennisbank zitten; Chat vermeldt elk document met zijn chunk-aantal
- **Toegang** – Chat bereikt de stores die je bezit en die direct of via een team met je zijn gedeeld, en doorzoekt ze via hetzelfde search-endpoint als Heym Work
- **Beschrijvingen doen ertoe** – Elke beurt laat Chat de naam en de eerste 200 tekens van de beschrijving van maximaal 50 stores zien (de rest noemt hij op verzoek), dus een korte beschrijving van wat een store bevat helpt hem de juiste te kiezen

## Gebruiken in Workflows

Selecteer in een [RAG-knooppunt](../nodes/rag-node.md) de vectoropslag op naam. Het knooppunt haalt relevante chunks op en vult de LLM-context ermee aan.

## Gerelateerd

- [Tabblad Referenties](./credentials-tab.md) – Referentie-instelling voor vectoropslag (Qdrant, Postgres of aangepaste embeddings)
- [RAG-knooppunt](../nodes/rag-node.md) – Knooppuntreferentie
- [Tabblad Workflows](./workflows-tab.md) – Workflows maken die RAG gebruiken
- [Contextuele Showcase](../reference/contextual-showcase.md) – Compacte paginagids voor dashboard-oppervlakken
