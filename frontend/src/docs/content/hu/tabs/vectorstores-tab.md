# Vektortárolók lap

A **Vektortárolók** lap a [RAG](../nodes/rag-node.md) csomópontok által használt vektortárolókat kezeli. Hozzon létre tárolókat, töltsön fel dokumentumokat, és ossza meg azokat a csapatával.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Vektortárolók bemutató megtekintése</a></p>

## Vektortároló létrehozása

1. Kattintson az **Új vektortároló** elemre
2. Adjon meg egy nevet és opcionálisan egy leírást
3. Válasszon egy vektortároló **hitelesítési adatot** – *RAG: Qdrant + OpenAI* (külső Qdrant szerver), *RAG: Psql + OpenAI* (a Heym saját Postgres adatbázisa pgvector segítségével), vagy *RAG: Custom Embeddings* (bármely OpenAI-kompatibilis embedding endpoint, amely a két háttérrendszer valamelyikét célozza). A hitelesítési adat határozza meg a tároló háttérrendszerét.
4. Opcionálisan állítson be egy egyedi collection nevet (alapértelmezésben automatikusan generált)
5. Mentés

> A tároló háttérrendszerét a létrehozáskor a hitelesítési adata rögzíti. Egy RAG csomópontban a **Database** legördülő menü a tárolókat a megfelelő háttérrendszerre szűri.

## Dokumentumok feltöltése

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word-dokumentumok** – a törzs sorrendben kerül beolvasásra: bekezdések, táblázatsorok, tartalomvezérlők és szövegmezők. A követett módosítások elfogadottnak számítanak. A fejlécek, láblécek, lábjegyzetek és megjegyzések kimaradnak
- **Excel-munkafüzetek** – minden munkalap beolvasásra kerül. Az első nem üres sor adja a oszlopneveket, és minden utána következő sor egy chunktá válik, `Column: value | Column: value`, ahogy egy CSV-sor. Minden chunk megtartja a `sheet` és a `row` számát úgy, ahogy az Excel megjeleníti. A névtelen oszlopot betűjele jelöli, a képletek pedig az Excel által utoljára mentett értékként olvashatók
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplikátumok kezelése** – Válassza a duplikált fájlnevek felülírását vagy kihagyását
- **Folyamatjelző** – A feltöltés folyamata megjelenik a betöltés során

A olvasható szöveg nélküli kép, a szöveg nélküli Word-dokumentum vagy Excel-munkafüzet, a beszéd nélküli hangfájl és a más típusú bináris fájl üzenettel elutasításra kerül.

## Tartalom kezelése

- **Elemek megtekintése** – Tekintse meg a forráscsoportokat és a dokumentumszámokat tárolónként. A feltöltött fájlok a fájlnevük alá csoportosulnak; azok a dokumentumok, amelyeket egy [RAG csomópont](../nodes/rag-node.md) saját `source` nélkül tárolt, az **Added workflow: _name_** alá csoportosulnak, megnevezve az őket író workflow-t
- **Források törlése** – Távolítson el adott fájlokat vagy forráscsoportokat egy tárolóból, beleértve mindazt, amit egy workflow hozzáadott
- **Tároló szerkesztése** – Módosítsa a nevet, a leírást vagy a hitelesítési adatot
- **Keresés** – A `POST /api/vector-stores/{id}/search` egy `query` paraméterrel (és 1-től 20-ig terjedő, alapértelmezetten 5-ös `limit` értékkel) visszaadja azokat a chunkokat, amelyeket egy RAG-csomópont keresése adna vissza, a legjobb találattal kezdve, mindegyiket a pontszámával és forrásával együtt. A Heym Work RAG-képernyője ezt használja a visszakeresés tesztelésére

## Megosztás

A tulajdonos e-mailben osztja meg a store-ot felhasználókkal vagy egy csapattal, és minden megosztáshoz engedélyt választ:

| Engedély | Mit tehet a felhasználó |
|------------|----------------------|
| **Read** | Láthatja a store-t és dokumentumait, kereshet benne, és RAG `search` műveletekben használhatja |
| **Write** | Minden, amit a Read engedélyez, valamint dokumentumok feltöltése, dokumentumok és chunkok törlése, sikertelen háttérfeltöltések elvetése és RAG `insert`, `upsert` és `delete` műveletek futtatása |

Módosítsa egy megosztás engedélyét a párbeszédpanel legördülő menüjéből, vagy távolítsa el a megosztást
A store átnevezése, törlése és megosztása a tulajdonosnál marad
A jogosultságok bevezetése előtt létrehozott megosztások **Read** engedélyűek
Az a felhasználó, aki több megosztáson keresztül ér el egy store-t, a legerősebbet kapja
A megosztott store-ok a kártyán mutatják az engedélyt (**Shared · Read** vagy **Shared · Write**)
`POST /api/vector-stores/{id}/shares` és `/team-shares` `permission` paramétert fogadnak (`read` vagy `write`, alapértelmezés `read`); egy meglévő felhasználó vagy csapat újraküldése frissíti az engedélyét

## Chatból és MCP-ből

A [Chat](./chat-tab.md), a Heym Work Chatje, a `heym_chat` [MCP-eszköz](./mcp-tab.md) és az [A2A](../reference/a2a.md) tudásbázisként kezeli a vector store-okat:

- **Kérdés feltevése** – Ha egy store neve vagy leírása illik egy kérdéshez, például „mit mond a visszatérítési szabályzatunk a digitális termékekről?”, a Chat a workflow futtatása előtt megkeresi ezt a store-t, és a megfelelő chunkokból válaszol, megnevezve a felhasznált dokumentumokat. Egy lépésben legfeljebb öt store-ban kereshet, és jelzi, ha egyik sem fedi le a kérdést
- **Store-ok és dokumentumok listázása** – Kérdezze meg, milyen tudásbázisai vannak, vagy milyen dokumentumok vannak egyben; a Chat minden dokumentumot felsorol a chunk-számával
- **Hozzáférés** – A Chat eléri a saját és a közvetlenül vagy csapaton keresztül megosztott store-okat, és ugyanazon a keresési endpointon keresztül keresi őket, mint a Heym Work
- **A leírások számítanak** – Minden kör megmutatja a Chatnek legfeljebb 50 store nevének és leírása első 200 karakterének tartalmát (a többit kérésre listázza), így egy rövid leírás arról, mit tartalmaz egy store, segít a megfelelő kiválasztásában

## Használat workflow-kban

Egy [RAG csomópontban](../nodes/rag-node.md) válassza ki a vektortárolót név szerint. A csomópont lekéri a releváns chunkokat, és kiegészíti velük az LLM kontextusát.

## Kapcsolódó

- [Hitelesítési adatok lap](./credentials-tab.md) – Vektortároló hitelesítési adatainak beállítása (Qdrant, Postgres vagy egyedi embeddingek)
- [RAG csomópont](../nodes/rag-node.md) – Csomópont-referencia
- [Workflow-k lap](./workflows-tab.md) – Hozzon létre RAG-ot használó workflow-kat
- [Contextual Showcase](../reference/contextual-showcase.md) – Kompakt oldalútmutató az irányítópult felületeihez
