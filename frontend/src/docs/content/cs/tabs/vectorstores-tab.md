# Karta Vectorstores

Karta **Vectorstores** spravuje vektorové úložiště používaná uzly [RAG](../nodes/rag-node.md). Vytvářejte úložiště, nahrávejte dokumenty a sdílejte je se svým týmem.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Watch Vectorstores demo</a></p>

## Vytvoření vektorového úložiště

1. Klikněte na **New Vector Store**
2. Zadejte název a volitelný popis
3. Vyberte **credential** vektorového úložiště – *RAG: Qdrant + OpenAI* (externí server Qdrant), *RAG: Psql + OpenAI* (vlastní databáze Postgres systému Heym prostřednictvím pgvector) nebo *RAG: Custom Embeddings* (libovolný embedding endpoint kompatibilní s OpenAI, cílící na jeden z backendů). Credential určuje backend úložiště.
4. Volitelně nastavte vlastní název kolekce (výchozí je automaticky generovaný)
5. Uložte

> Backend úložiště je pevně dán jeho credential při vytvoření. V uzlu RAG filtruje rozbalovací nabídka **Database** úložiště podle odpovídajícího backendu.

## Nahrávání dokumentů

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Dokumenty Word** – tělo se čte v pořadí: odstavce, řádky tabulek, ovládací prvky obsahu a textová pole. Sledované změny se počítají jako přijaté. Záhlaví, zápatí, poznámky pod čarou a komentáře se vynechávají
- **Sešity Excel** – čte se každý list. Jeho první neprázdný řádek pojmenovává sloupce a každý následující řádek se stává jedním chunkiem, `Column: value | Column: value`, jako řádek CSV. Každý chunk si zachovává svůj `sheet` a číslo `row` tak, jak je zobrazuje Excel. Sloupec bez názvu je označen svým písmenem a vzorce se čtou jako poslední hodnota uložená Excelem
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Zvolte, zda přepsat nebo přeskočit duplicitní názvy souborů
- **Progress** – Průběh nahrávání se zobrazuje během ingestace

Obrázek bez čitelného textu, dokument Word nebo sešit Excel bez textu, zvukový soubor bez řeči a binární soubor jiného typu jsou odmítnuty se zprávou.

## Správa obsahu

- **View items** – Zobrazte skupiny zdrojů a počty dokumentů pro jednotlivá úložiště. Nahrané soubory se seskupují
  pod svým názvem souboru; dokumenty, které [uzel RAG](../nodes/rag-node.md) uložil bez
  vlastního `source`, se seskupují pod **Added workflow: _name_**, kde je uveden název workflow,
  který je zapsal
- **Delete sources** – Odstraňte konkrétní soubory nebo skupiny zdrojů z úložiště, včetně
  všeho, co přidal jeden workflow
- **Edit store** – Změňte název, popis nebo credential
- **Vyhledávání** – `POST /api/vector-stores/{id}/search` s parametrem `query` (a `limit` od 1 do 20,
  výchozí 5) vrací úseky (chunks), které by vrátilo vyhledávání uzlu RAG, od nejlepší shody, každý s jeho
  skóre a zdrojem. Obrazovka RAG v Heym Work to používá k testování vyhledávání

## Sdílení

Vlastník sdílí úložiště s uživateli e-mailem nebo s týmem a pro každé sdílení zvolí oprávnění:

| Oprávnění | Co může uživatel dělat |
|------------|----------------------|
| **Read** | Vidět úložiště a jeho dokumenty, prohledávat je a používat je v operacích RAG `search` |
| **Write** | Vše, co umožňuje Read, navíc nahrávat dokumenty, mazat dokumenty a chunky, odstraňovat neúspěšná nahrávání na pozadí a spouštět operace RAG `insert`, `upsert` a `delete` |

Změnit oprávnění sdílení z rozevíracího seznamu v dialogu nebo sdílení odebrat
Přejmenování, smazání a sdílení úložiště zůstávají vlastníkovi
Sdílení vytvořená před zavedením oprávnění jsou **Read**
Uživatel, který se k úložišti dostane přes několik sdílení, získá nejsilnější z nich
Sdílená úložiště zobrazují své oprávnění na kartě (**Shared · Read** nebo **Shared · Write**)
`POST /api/vector-stores/{id}/shares` a `/team-shares` přijímají `permission` (`read` nebo `write`, výchozí `read`); opětovné odeslání existujícího uživatele nebo týmu aktualizuje jeho oprávnění

## Z Chatu a MCP

[Chat](./chat-tab.md), Chat Heym Work, [nástroj MCP](./mcp-tab.md) `heym_chat` a [A2A](../reference/a2a.md) považují vaše vector stores za znalostní báze:

- **Položení otázky** – Když název nebo popis úložiště odpovídá otázce, například „co naše zásady vrácení zboží říkají o digitálním zboží?”, Chat prohledá toto úložiště před spuštěním workflow a odpoví z odpovídajících chunků s uvedením použitých dokumentů. Může prohledat až pět úložišť v jednom kroku a řekne to, když žádné z nich otázku nepokrývá
- **Výpis úložišť a dokumentů** – Zeptejte se, jaké máte znalostní báze nebo jaké dokumenty jsou v některé z nich; Chat vypíše každý dokument s počtem chunků
- **Přístup** – Chat dosáhne na úložiště, která vlastníte, i na ta sdílená s vámi přímo nebo prostřednictvím týmu, a prohledává je přes stejný vyhledávací endpoint jako Heym Work
- **Na popisech záleží** – Každé kolo ukáže Chatu název a prvních 200 znaků popisu až 50 úložišť (zbytek vypíše na požádání), takže krátký popis obsahu úložiště mu pomůže vybrat to správné

## Použití ve workflow

V [uzlu RAG](../nodes/rag-node.md) vyberte vektorové úložiště podle názvu. Uzel načte relevantní části a obohatí o ně kontext LLM.

## Související

- [Credentials Tab](./credentials-tab.md) – Nastavení credential vektorového úložiště (Qdrant, Postgres nebo vlastní embeddings)
- [RAG Node](../nodes/rag-node.md) – Reference uzlu
- [Workflows Tab](./workflows-tab.md) – Vytvářejte workflow, která používají RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Kompaktní průvodce stránkami pro dashboard
