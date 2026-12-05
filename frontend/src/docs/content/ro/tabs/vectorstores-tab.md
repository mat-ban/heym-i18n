# Filă Vectorstores

Fila **Vectorstores** gestionează vector store-urile utilizate de nodurile [RAG](../nodes/rag-node.md). Creați store-uri, încărcați documente și partajați-le cu echipa dumneavoastră.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Urmăriți demonstrația Vectorstores</a></p>

## Crearea unui Vector Store

1. Faceți clic pe **New Vector Store**
2. Introduceți un nume și o descriere opțională
3. Selectați o **credential** pentru vector store – *RAG: Qdrant + OpenAI* (server Qdrant extern), *RAG: Psql + OpenAI* (baza de date Postgres proprie Heym prin pgvector) sau *RAG: Custom Embeddings* (orice endpoint de embedding compatibil OpenAI, vizând oricare backend). Credential-ul determină backend-ul store-ului.
4. Opțional, setați un nume de colecție personalizat (implicit generat automat)
5. Salvați

> Backend-ul unui store este fixat de credential-ul său la momentul creării. Într-un nod RAG, meniul derulant **Database** filtrează store-urile după backend-ul corespunzător.

## Încărcarea documentelor

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documente Word** – corpul este citit în ordine: paragrafe, rânduri de tabel, controale de conținut și casete de text. Modificările urmărite contează ca acceptate. Anteturile, subsolurile, notele de subsol și comentariile sunt omise
- **Registre Excel** – fiecare foaie de calcul este citită. Primul său rând nevid numește coloanele, iar fiecare rând ulterior devine un chunk, `Column: value | Column: value`, ca un rând CSV. Fiecare chunk păstrează `sheet`-ul și numărul său `row` așa cum le afișează Excel. O coloană fără nume este denumită prin litera sa, iar formulele sunt citite ca ultima valoare salvată de Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Alegeți să suprascrieți sau să omiteți numele de fișiere duplicate
- **Progress** – Progresul încărcării este afișat în timpul ingestiei

O imagine fără text lizibil, un document Word sau un registru Excel fără text, un fișier audio fără voce și un fișier binar de alt tip sunt refuzate cu un mesaj.

## Gestionarea conținutului

- **View items** – Vizualizați grupurile sursă și numărul de documente per store. Fișierele încărcate
  sunt grupate sub numele lor de fișier; documentele pe care un [nod RAG](../nodes/rag-node.md) le-a stocat fără
  un `source` propriu sunt grupate sub **Added workflow: _name_**, indicând workflow-ul care
  le-a scris
- **Delete sources** – Eliminați fișiere specifice sau grupuri sursă dintr-un store, inclusiv
  tot ce a adăugat un workflow
- **Edit store** – Modificați numele, descrierea sau credential-ul
- **Căutare** – `POST /api/vector-stores/{id}/search` cu un `query` (și o `limit` de la 1 la 20,
  implicit 5) returnează fragmentele pe care le-ar returna căutarea unui nod RAG, începând cu cea mai bună potrivire, fiecare cu
  scorul și sursa sa. Ecranul RAG din Heym Work îl folosește pentru a testa regăsirea

## Partajarea

Proprietarul partajează un store cu utilizatori prin e-mail sau cu o echipă și alege o permisiune pentru fiecare partajare:

| Permisiune | Ce poate face utilizatorul |
|------------|----------------------|
| **Read** | Să vadă store-ul și documentele sale, să îl caute și să îl folosească în operații RAG `search` |
| **Write** | Tot ce permite Read, plus încărcarea de documente, ștergerea documentelor și chunk-urilor, eliminarea încărcărilor de fundal eșuate și rularea operațiilor RAG `insert`, `upsert` și `delete` |

Schimbați permisiunea unei partajări din lista derulantă a dialogului sau eliminați partajarea
Redenumirea, ștergerea și partajarea store-ului rămân la proprietar
Partajările create înainte de existența permisiunilor sunt **Read**
Un utilizator care ajunge la un store prin mai multe partajări obține cea mai puternică
Store-urile partajate își afișează permisiunea pe card (**Shared · Read** sau **Shared · Write**)
`POST /api/vector-stores/{id}/shares` și `/team-shares` acceptă `permission` (`read` sau `write`, implicit `read`); repostarea unui utilizator sau a unei echipe existente îi actualizează permisiunea

## Din Chat și MCP

[Chat](./chat-tab.md), Chat-ul Heym Work, [instrumentul MCP](./mcp-tab.md) `heym_chat` și [A2A](../reference/a2a.md) tratează vector store-urile tale ca baze de cunoștințe:

- **Pune o întrebare** – Când numele sau descrierea unui store se potrivește cu o întrebare, de exemplu „ce spune politica noastră de rambursare despre bunurile digitale?”, Chat caută în acel store înainte de a rula un workflow și răspunde din chunk-urile potrivite, numind documentele folosite. Poate căuta în până la cinci store-uri într-un singur pas și spune acest lucru când niciunul nu acoperă întrebarea
- **Listează store-urile și documentele** – Întreabă ce baze de cunoștințe ai sau ce documente sunt într-una; Chat listează fiecare document cu numărul său de chunk-uri
- **Acces** – Chat ajunge la store-urile pe care le deții și la cele partajate cu tine direct sau printr-o echipă, și le caută prin același endpoint de căutare ca Heym Work
- **Descrierile contează** – Fiecare tură îi arată lui Chat numele și primii 200 de caractere ai descrierii a până la 50 de store-uri (restul le listează la cerere), așa că o scurtă descriere a ceea ce conține un store îl ajută să îl aleagă pe cel potrivit

## Utilizarea în Workflow-uri

Într-un [nod RAG](../nodes/rag-node.md), selectați vector store-ul după nume. Nodul extrage chunk-urile relevante și augmentează contextul LLM cu acestea.

## Resurse conexe

- [Credentials Tab](./credentials-tab.md) – Configurarea credential-elor pentru vector store (Qdrant, Postgres sau embedding-uri personalizate)
- [RAG Node](../nodes/rag-node.md) – Referință nod
- [Workflows Tab](./workflows-tab.md) – Creați workflow-uri care utilizează RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Ghid compact de pagină pentru suprafețele dashboard-ului
