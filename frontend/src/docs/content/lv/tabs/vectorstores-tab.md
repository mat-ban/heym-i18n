# Vektoru krātuves cilne

**Vektoru krātuves** cilne pārvalda vektoru krātuves, ko izmanto [RAG](../nodes/rag-node.md) mezgli. Izveidojiet krātuves, augšupielādējiet dokumentus un dalieties ar tiem ar savu komandu.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Skatīt Vektoru krātuves demonstrāciju</a></p>

## Vektoru krātuves izveide

1. Noklikšķiniet uz **Jauna vektoru krātuve**
2. Ievadiet nosaukumu un opciju aprakstu
3. Izvēlieties vektoru krātuves **akreditācijas datus** – *RAG: Qdrant + OpenAI* (ārējais Qdrant serveris), *RAG: Psql + OpenAI* (Heym paša Postgres datubāze, izmantojot pgvector) vai *RAG: Pielāgotas iekļaušanas* (jebkura OpenAI saderīga iekļaušanas galapunkts, mērķējot uz jebkuru aizmuguri). Akreditācijas dati nosaka krātuves aizmuguri.
4. Pēc izvēles iestatiet pielāgotu kolekcijas nosaukumu (noklusējuma iestatījums ir automātiski ģenerēts)
5. Saglabājiet

> Krātuves aizmugure tiek noteikta ar tās akreditācijas datiem izveides laikā. RAG mezglā **Datubāzes** nolaižamajā sarakstā tiek filtrētas krātuves, kas atbilst atbilstošajai aizmugurei.

## Dokumentu augšupielāde

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word dokumenti** – pamatteksts tiek lasīts secībā: rindkopas, tabulas rindas, satura vadīklas un teksta lauki. Izsekotās izmaiņas tiek uzskatītas par pieņemtām. Galvenes, kājenes, zemsvītras piezīmes un komentāri tiek izlaisti
- **Excel darbgrāmatas** – tiek lasīta katra darblapa. Tās pirmā ne tukšā rinda nosauc kolonnas, un katra nākamā rinda kļūst par vienu chunk, `Column: value | Column: value`, kā CSV rinda. Katrs chunk saglabā savu `sheet` un `row` numuru tā, kā Excel tos rāda. Kolonna bez nosaukuma tiek apzīmēta ar tās burtu, un formulas tiek lasītas kā Excel pēdējā saglabātā vērtība
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Dublikātu apstrāde** – Izvēlieties, vai pārrakstīt vai izlaist dublikātu failu nosaukumus
- **Progres** – Augšupielādes progress tiek rādīts laikā, kad notiek ievade

Attēls bez lasāma teksta, Word dokuments vai Excel darbgrāmata bez teksta, audio fails bez runas un cita veida binārs fails tiek noraidīti ar ziņojumu.

## Satura pārvaldība

- **Skatīt vienumus** – Redziet avota grupas un dokumentu skaitu katrā krātuvē. Augšupielādētie faili tiek grupēti pēc to nosaukuma; dokumenti, ko [RAG mezgls](../nodes/rag-node.md) ir saglabājis bez sava `source`, tiek grupēti zem **Pievienotā darba plūsma: _nosaukums_**, nosaucot darba plūsmu, kas tos rakstījusi
- **Dzēst avotus** – Noņemiet konkrētus failus vai avota grupas no krātuves, tostarp visu, ko pievienojusi viena darba plūsma
- **Rediģēt krātuvi** – Mainiet nosaukumu, aprakstu vai akreditācijas datus
- **Meklēšana** – `POST /api/vector-stores/{id}/search` ar `query` (un `limit` no 1 līdz 20, noklusējums 5) atgriež fragmentus (chunks), ko atgrieztu RAG mezgla meklēšana, vispirms labāko atbilstību, katru ar tā rezultātu un avotu. Heym Work RAG ekrāns to izmanto izgūšanas testēšanai

## Dalīšanās

Īpašnieks kopīgo store ar lietotājiem pa e-pastu vai ar komandu un katrai kopīgošanai izvēlas atļauju:

| Atļauja | Ko lietotājs var darīt |
|------------|----------------------|
| **Read** | Redzēt store un tā dokumentus, meklēt tajā un izmantot to RAG `search` darbībās |
| **Write** | Visu, ko atļauj Read, plus augšupielādēt dokumentus, dzēst dokumentus un chunkus, noraidīt neizdevušās fona augšupielādes un palaist RAG `insert`, `upsert` un `delete` darbības |

Mainīt kopīgošanas atļauju dialoga nolaižamajā izvēlnē vai noņemt kopīgošanu
Store pārdēvēšana, dzēšana un kopīgošana paliek īpašniekam
Kopīgojumi, kas izveidoti pirms atļauju ieviešanas, ir **Read**
Lietotājs, kurš store sasniedz ar vairākiem kopīgojumiem, iegūst spēcīgāko
Kopīgotie store rāda savu atļauju kartītē (**Shared · Read** vai **Shared · Write**)
`POST /api/vector-stores/{id}/shares` un `/team-shares` pieņem `permission` (`read` vai `write`, noklusējums `read`); esoša lietotāja vai komandas atkārtota publicēšana atjaunina tā atļauju

## No Chata un MCP

[Chat](./chat-tab.md), Heym Work Chat, [MCP rīks](./mcp-tab.md) `heym_chat` un [A2A](../reference/a2a.md) uzskata jūsu vector store kā zināšanu bāzes:

- **Jautājuma uzdošana** – Kad store nosaukums vai apraksts atbilst jautājumam, piemēram, “ko mūsu atmaksas politika saka par digitālajām precēm?”, Chat pirms workflow palaišanas meklē šajā store un atbild no atbilstošajiem chunk, nosaucot izmantotos dokumentus. Tas var vienā solī meklēt līdz piecos store, un pasaka, ja neviens no tiem neaptver jautājumu
- **Store un dokumentu uzskaitīšana** – Jautājiet, kādas zināšanu bāzes jums ir vai kādi dokumenti ir kādā no tām; Chat uzskaita katru dokumentu ar tā chunk skaitu
- **Piekļuve** – Chat sasniedz store, kas jums pieder, un tos, kas kopīgoti ar jums tieši vai ar komandu, un meklē tajos caur to pašu search endpoint kā Heym Work
- **Aprakstiem ir nozīme** – Katrā gājienā Chat redz līdz 50 store nosaukumu un apraksta pirmās 200 rakstzīmes (pārējos tas uzskaita pēc pieprasījuma), tāpēc īss apraksts par to, ko store satur, palīdz tam izvēlēties pareizo

## Izmantošana darba plūsmās

[RAG mezglā](../nodes/rag-node.md) izvēlieties vektoru krātuvi pēc nosaukuma. Mezgls iegūst attiecīgās daļas un papildina LLM kontekstu ar tām.

## Saistītie

- [Akreditācijas datu cilne](./credentials-tab.md) – Vektoru krātuves akreditācijas datu iestatīšana (Qdrant, Postgres vai pielāgotas iekļaušanas)
- [RAG mezgls](../nodes/rag-node.md) – Mezglu atsauce
- [Darba plūsmu cilne](./workflows-tab.md) – Izveidojiet darba plūsmas, kas izmanto RAG
- [Kontekstuālais demonstrējums](../reference/contextual-showcase.md) – Kompakta lapas rokasgrāmata informācijas paneļa virsmām
