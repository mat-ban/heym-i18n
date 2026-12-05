# Fliken Vectorstores

Fliken **Vectorstores** hanterar vector stores som används av [RAG](../nodes/rag-node.md)-noder. Skapa stores, ladda upp dokument och dela dem med teamet.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Watch Vectorstores demo</a></p>

## Skapa en Vector Store

1. Klicka på **New Vector Store**
2. Ange ett namn och en valfri beskrivning
3. Välj en **credential** för vector store – *RAG: Qdrant + OpenAI* (extern Qdrant-server), *RAG: Psql + OpenAI* (Heyms egen Postgres-databas via pgvector) eller *RAG: Custom Embeddings* (valfri OpenAI-kompatibel embedding-endpoint, mot endera backend). Credentialen avgör storens backend.
4. Ange vid behov ett anpassat collection-namn (standard är automatiskt genererat)
5. Spara

> En stores backend fastställs av dess credential vid skapandet. I en RAG-nod filtrerar listrutan **Database** stores till matchande backend.

## Ladda upp dokument

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word-dokument** – brödtexten läses i ordning: stycken, tabellrader, innehållskontroller och textrutor. Spårade ändringar räknas som accepterade. Sidhuvuden, sidfötter, fotnoter och kommentarer utelämnas
- **Excel-arbetsböcker** – varje kalkylblad läses. Dess första icke-tomma rad namnger kolumnerna, och varje rad därefter blir en chunk, `Column: value | Column: value`, som en CSV-rad. Varje chunk behåller sitt `sheet` och sitt `row`-nummer som Excel visar dem. En kolumn utan namn kallas vid sin bokstav, och formler läses som det värde Excel senast sparade
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Välj att skriva över eller hoppa över dubbletter av filnamn
- **Progress** – Uppladdningsförloppet visas under inläsningen

En bild utan läsbar text, ett Word-dokument eller en Excel-arbetsbok utan text, en ljudfil utan tal och en binär fil av annan typ avvisas med ett meddelande.

## Hantera innehåll

- **View items** – Se källgrupper och antal dokument per store. Uppladdade filer grupperas
  under sitt filnamn; dokument som en [RAG-nod](../nodes/rag-node.md) lagrade utan en
  egen `source` grupperas under **Added workflow: _name_**, med namnet på workflowet som
  skrev dem
- **Delete sources** – Ta bort specifika filer eller källgrupper från en store, inklusive
  allt som ett workflow lade till
- **Edit store** – Ändra namn, beskrivning eller credential
- **Sök** – `POST /api/vector-stores/{id}/search` med en `query` (och en `limit` från 1 till 20,
  standard 5) returnerar de chunks som en RAG-nods sökning skulle returnera, bästa träff först, var och en med sin
  poäng och källa. Heym Works RAG-skärm använder det för att testa hämtning

## Delning

Ägaren delar en store med användare via e-post eller med ett team och väljer en behörighet för varje delning:

| Behörighet | Vad användaren kan göra |
|------------|----------------------|
| **Read** | Se storen och dess dokument, söka i den och använda den i RAG-`search`-åtgärder |
| **Write** | Allt som Read tillåter, plus ladda upp dokument, ta bort dokument och chunks, avvisa misslyckade bakgrundsuppladdningar och köra RAG-`insert`-, `upsert`- och `delete`-åtgärder |

Ändra en delnings behörighet i dialogens listruta, eller ta bort delningen
Byta namn på, ta bort och dela storen förblir ägarens rättighet
Delningar som skapades innan behörigheter fanns är **Read**
En användare som når en store via flera delningar får den starkaste
Delade stores visar sin behörighet på kortet (**Shared · Read** eller **Shared · Write**)
`POST /api/vector-stores/{id}/shares` och `/team-shares` accepterar `permission` (`read` eller `write`, standard `read`); att posta en befintlig användare eller ett team igen uppdaterar dess behörighet

## Från Chat och MCP

[Chat](./chat-tab.md), Heym Works Chat, [MCP-verktyget](./mcp-tab.md) `heym_chat` och [A2A](../reference/a2a.md) behandlar dina vector stores som kunskapsbaser:

- **Ställa en fråga** – När en stores namn eller beskrivning passar en fråga, till exempel ”vad säger vår återbetalningspolicy om digitala varor?”, söker Chat i den storen innan den kör en workflow och svarar från matchande chunks, med namn på dokumenten den använde. Den kan söka i upp till fem stores i ett steg och säger till när ingen av dem täcker frågan
- **Lista stores och dokument** – Fråga vilka kunskapsbaser du har, eller vilka dokument som finns i en; Chat listar varje dokument med dess chunkantal
- **Åtkomst** – Chat når de stores du äger och de som delas med dig direkt eller via ett team, och söker i dem via samma sök-endpoint som Heym Work
- **Beskrivningar spelar roll** – Varje tur visar Chat namnet och de första 200 tecknen av beskrivningen för upp till 50 stores (resten listar den på begäran), så en kort beskrivning av vad en store innehåller hjälper den välja rätt

## Användning i workflows

I en [RAG-nod](../nodes/rag-node.md) väljs vector storen via namn. Noden hämtar relevanta chunks och utökar LLM-kontexten med dem.

## Relaterat

- [Fliken Credentials](./credentials-tab.md) – Konfiguration av vector store-credential (Qdrant, Postgres eller anpassade embeddings)
- [RAG-nod](../nodes/rag-node.md) – Nodreferens
- [Fliken Workflows](./workflows-tab.md) – Skapa workflows som använder RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Kompakt sidguide för dashboard-ytor
