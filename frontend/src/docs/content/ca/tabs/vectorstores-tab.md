# Pestanya Vectorstores

La pestanya **Vectorstores** gestiona els magatzems vectorials utilitzats pels nodes [RAG](../nodes/rag-node.md). Creeu magatzems, pugeu documents i compartiu-los amb el vostre equip.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Watch Vectorstores demo</a></p>

## Creació d'un magatzem vectorial

1. Feu clic a **New Vector Store**
2. Introduïu un nom i una descripció opcional
3. Seleccioneu una **credencial** de magatzem vectorial – *RAG: Qdrant + OpenAI* (servidor Qdrant extern), *RAG: Psql + OpenAI* (base de dades Postgres pròpia de Heym mitjançant pgvector), o *RAG: Custom Embeddings* (qualsevol endpoint d'embeddings compatible amb OpenAI, adreçat a qualsevol dels dos backends). La credencial determina el backend del magatzem.
4. Opcionalment, definiu un nom de col·lecció personalitzat (per defecte se'n genera un automàticament)
5. Deseu

> El backend d'un magatzem queda fixat per la seva credencial en el moment de la creació. En un node RAG, el desplegable **Database** filtra els magatzems segons el backend corresponent.

## Pujada de documents

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documents de Word** – el cos es llegeix en ordre: paràgrafs, files de taula, controls de contingut i quadres de text. Els canvis registrats compten com a acceptats. S'ometen capçaleres, peus de pàgina, notes al peu i comentaris
- **Llibres d'Excel** – es llegeix cada full de càlcul. La seva primera fila no buida anomena les columnes, i cada fila posterior es converteix en un chunk, `Column: value | Column: value`, com una fila CSV. Cada chunk conserva el seu `sheet` i el seu número de `row` tal com els mostra Excel. Una columna sense nom s'anomena per la seva lletra, i les fórmules es llegeixen com l'últim valor desat per Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Trieu entre sobreescriure o ometre els noms de fitxer duplicats
- **Progress** – L'avenç de la pujada es mostra durant la ingesta

Una imatge sense text llegible, un document de Word o un llibre d'Excel sense text, un fitxer d'àudio sense parla i un fitxer binari d'un altre tipus es rebutgen amb un missatge.

## Gestió del contingut

- **View items** – Consulteu els grups d'origen i el recompte de documents per magatzem. Els fitxers pujats s'agrupen
  sota el seu nom de fitxer; els documents que un [node RAG](../nodes/rag-node.md) ha emmagatzemat sense un
  `source` propi s'agrupen sota **Added workflow: _name_**, indicant el workflow que
  els ha escrit
- **Delete sources** – Elimineu fitxers o grups d'origen concrets d'un magatzem, incloent-hi
  tot el que hi hagi afegit un workflow
- **Edit store** – Modifiqueu el nom, la descripció o la credencial
- **Cerca** – `POST /api/vector-stores/{id}/search` amb una `query` (i un `limit` d'1 a 20,
  per defecte 5) retorna els fragments que retornaria la cerca d'un node RAG, amb la millor coincidència primer, cadascun amb la seva
  puntuació i font. La pantalla RAG de Heym Work l'utilitza per provar la recuperació

## Compartició

El propietari comparteix un store amb usuaris per correu electrònic o amb un equip, i tria un permís per a cada compartició:

| Permís | Què pot fer l'usuari |
|------------|----------------------|
| **Read** | Veure el store i els seus documents, cercar-lo i usar-lo en operacions RAG `search` |
| **Write** | Tot el que permet Read, més pujar documents, eliminar documents i chunks, descartar càrregues en segon pla fallides i executar operacions RAG `insert`, `upsert` i `delete` |

Canviar el permís d'una compartició des del desplegable del diàleg, o eliminar la compartició
Reanomenar, eliminar i compartir el store continuen sent del propietari
Les comparticions creades abans que existissin els permisos són **Read**
Un usuari que arriba a un store a través de diverses comparticions obté la més forta
Els stores compartits mostren el seu permís a la targeta (**Shared · Read** o **Shared · Write**)
`POST /api/vector-stores/{id}/shares` i `/team-shares` accepten `permission` (`read` o `write`, per defecte `read`); tornar a publicar un usuari o equip existent actualitza el seu permís

## Des de Chat i MCP

El [Chat](./chat-tab.md), el Chat de Heym Work, l'[eina MCP](./mcp-tab.md) `heym_chat` i [A2A](../reference/a2a.md) tracten els teus vector stores com a bases de coneixement:

- **Fer una pregunta** – Quan el nom o la descripció d'un store encaixa amb una pregunta, com «què diu la nostra política de reemborsament sobre els béns digitals?», el Chat cerca en aquest store abans d'executar un workflow i respon a partir dels chunks coincidents, anomenant els documents que ha usat. Pot cercar en fins a cinc stores en un sol pas i ho indica quan cap d'ells cobreix la pregunta
- **Llistar stores i documents** – Pregunta quines bases de coneixement tens o quins documents hi ha en una; el Chat llista cada document amb el seu recompte de chunks
- **Accés** – El Chat arriba als stores que posseeixes i als compartits amb tu directament o mitjançant un equip, i els cerca a través del mateix endpoint de cerca que Heym Work
- **Les descripcions importen** – Cada torn mostra al Chat el nom i els primers 200 caràcters de la descripció de fins a 50 stores (llista la resta si se li demana), de manera que una breu descripció del que conté un store l'ajuda a triar el correcte

## Ús en workflows

En un [node RAG](../nodes/rag-node.md), seleccioneu el magatzem vectorial pel seu nom. El node recupera els fragments rellevants i augmenta el context de l'LLM amb ells.

## Relacionat

- [Credentials Tab](./credentials-tab.md) – Configuració de credencials de magatzems vectorials (Qdrant, Postgres o embeddings personalitzats)
- [RAG Node](../nodes/rag-node.md) – Referència del node
- [Workflows Tab](./workflows-tab.md) – Creeu workflows que utilitzin RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guia compacta de pàgines per a les superfícies del tauler
