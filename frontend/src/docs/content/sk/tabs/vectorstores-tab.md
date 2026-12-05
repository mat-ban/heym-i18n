# Karta Vektorové úložiská

Karta **Vektorové úložiská** spravuje vektorové úložiská používané uzlami [RAG](../nodes/rag-node.md). Vytvárajte úložiská, nahrávajte dokumenty a zdieľajte ich so svojím tímom.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Pozrite si ukážku Vektorových úložísk</a></p>

## Vytvorenie vektorového úložiska

1. Kliknite na **Nové vektorové úložisko**
2. Zadajte názov a voliteľný popis
3. Vyberte **prihlasovacie údaje** vektorového úložiska – *RAG: Qdrant + OpenAI* (externý server Qdrant), *RAG: Psql + OpenAI* (vlastná databáza Postgres v Hey m cez pgvector) alebo *RAG: Custom Embeddings* (akýkoľvek embedding endpoint kompatibilný s OpenAI, cielený na jeden z backendov). Prihlasovacie údaje určujú backend úložiska.
4. Voliteľne nastavte vlastný názov kolekcie (predvolene sa generuje automaticky)
5. Uložte

> Backend úložiska je pevne daný jeho prihlasovacími údajmi v čase vytvorenia. V uzle RAG rozbaľovací zoznam **Database** filtruje úložiská podľa zodpovedajúceho backendu.

## Nahrávanie dokumentov

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Dokumenty Word** – telo sa číta v poradí: odseky, riadky tabuliek, ovládacie prvky obsahu a textové polia. Sledované zmeny sa počítajú ako prijaté. Záhlavia, päty, poznámky pod čiarou a komentáre sa vynechávajú
- **Zošity Excel** – číta sa každý list. Jeho prvý neprázdny riadok pomenúva stĺpce a každý nasledujúci riadok sa stáva jedným chunkom, `Column: value | Column: value`, ako riadok CSV. Každý chunk si zachováva svoj `sheet` a číslo `row` tak, ako ich zobrazuje Excel. Stĺpec bez názvu je označený svojím písmenom a vzorce sa čítajú ako posledná hodnota uložená Excelom
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Spracovanie duplikátov** – Zvoľte prepísanie alebo preskočenie duplicitných názvov súborov
- **Priebeh** – Priebeh nahrávania sa zobrazuje počas ingestácie

Obrázok bez čitateľného textu, dokument Word alebo zošit Excel bez textu, zvukový súbor bez reči a binárny súbor iného typu sú odmietnuté so správou.

## Správa obsahu

- **Zobrazenie položiek** – Zobrazte skupiny zdrojov a počty dokumentov pre jednotlivé úložiská. Nahrané súbory sa zoskupujú
  pod názvom súboru; dokumenty, ktoré uložil [uzol RAG](../nodes/rag-node.md) bez
  vlastného `source`, sa zoskupujú pod **Added workflow: _name_**, pričom sa uvádza názov workflowu, ktorý
  ich zapísal
- **Odstránenie zdrojov** – Odstráňte konkrétne súbory alebo skupiny zdrojov z úložiska vrátane
  všetkého, čo pridal jeden workflow
- **Úprava úložiska** – Zmeňte názov, popis alebo prihlasovacie údaje
- **Vyhľadávanie** – `POST /api/vector-stores/{id}/search` s parametrom `query` (a `limit` od 1 do 20,
  predvolene 5) vráti časti (chunks), ktoré by vrátilo vyhľadávanie uzla RAG, od najlepšej zhody, každú s jej
  skóre a zdrojom. Obrazovka RAG v Heym Work to používa na testovanie získavania dát

## Zdieľanie

Vlastník zdieľa úložisko s používateľmi e-mailom alebo s tímom a pre každé zdieľanie zvolí oprávnenie:

| Oprávnenie | Čo môže používateľ robiť |
|------------|----------------------|
| **Read** | Vidieť úložisko a jeho dokumenty, prehľadávať ho a používať v operáciách RAG `search` |
| **Write** | Všetko, čo umožňuje Read, navyše nahrávať dokumenty, mazať dokumenty a chunky, odstraňovať neúspešné nahrávania na pozadí a spúšťať operácie RAG `insert`, `upsert` a `delete` |

Zmeniť oprávnenie zdieľania z rozbaľovacieho zoznamu v dialógu alebo zdieľanie odstrániť
Premenovanie, vymazanie a zdieľanie úložiska zostávajú vlastníkovi
Zdieľania vytvorené pred zavedením oprávnení sú **Read**
Používateľ, ktorý sa k úložisku dostane cez viacero zdieľaní, získa najsilnejšie z nich
Zdieľané úložiská zobrazujú svoje oprávnenie na karte (**Shared · Read** alebo **Shared · Write**)
`POST /api/vector-stores/{id}/shares` a `/team-shares` prijímajú `permission` (`read` alebo `write`, predvolené `read`); opätovné odoslanie existujúceho používateľa alebo tímu aktualizuje jeho oprávnenie

## Z Chatu a MCP

[Chat](./chat-tab.md), Chat Heym Work, [nástroj MCP](./mcp-tab.md) `heym_chat` a [A2A](../reference/a2a.md) považujú vaše vector stores za znalostné bázy:

- **Položenie otázky** – Keď názov alebo popis úložiska zodpovedá otázke, napríklad „čo naše zásady vrátenia tovaru hovoria o digitálnom tovare?”, Chat prehľadá toto úložisko pred spustením workflow a odpovie z odpovedajúcich chunkov s uvedením použitých dokumentov. Môže prehľadať až päť úložísk v jednom kroku a povie to, keď žiadne z nich otázku nepokrýva
- **Výpis úložísk a dokumentov** – Opýtajte sa, aké máte znalostné bázy alebo aké dokumenty sú v niektorej z nich; Chat vypíše každý dokument s počtom chunkov
- **Prístup** – Chat dosiahne na úložiská, ktoré vlastníte, aj na tie zdieľané s vami priamo alebo prostredníctvom tímu, a prehľadáva ich cez rovnaký vyhľadávací endpoint ako Heym Work
- **Na popisoch záleží** – Každé kolo ukáže Chatu názov a prvých 200 znakov popisu až 50 úložísk (zvyšok vypíše na požiadanie), takže krátky popis obsahu úložiska mu pomôže vybrať to správne

## Použitie vo workflowoch

V [uzle RAG](../nodes/rag-node.md) vyberte vektorové úložisko podľa názvu. Uzol načíta relevantné časti a obohatí o ne kontext LLM.

## Súvisiace

- [Karta Prihlasovacie údaje](./credentials-tab.md) – Nastavenie prihlasovacích údajov vektorového úložiska (Qdrant, Postgres alebo vlastné embeddingy)
- [Uzol RAG](../nodes/rag-node.md) – Referencia uzla
- [Karta Workflowy](./workflows-tab.md) – Vytvárajte workflowy, ktoré používajú RAG
- [Kontextová ukážka](../reference/contextual-showcase.md) – Kompaktný sprievodca stránkami pre povrchy dashboardu
