# Scheda Archivi vettoriali

La scheda **Archivi vettoriali** gestisce gli archivi vettoriali utilizzati dai nodi [RAG](../nodes/rag-node.md). Consente di creare archivi, caricare documenti e condividerli con il proprio team.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Guarda la demo degli Archivi vettoriali</a></p>

## Creazione di un archivio vettoriale

1. Fare clic su **Nuovo archivio vettoriale**
2. Inserire un nome e una descrizione opzionale
3. Selezionare una **credenziale** per l'archivio vettoriale – *RAG: Qdrant + OpenAI* (server Qdrant esterno), *RAG: Psql + OpenAI* (database Postgres di Heym tramite pgvector) oppure *RAG: Custom Embeddings* (qualsiasi endpoint di embedding compatibile con OpenAI, indirizzato verso uno dei due backend). La credenziale determina il backend dell'archivio.
4. Impostare facoltativamente un nome di collezione personalizzato (per impostazione predefinita viene generato automaticamente)
5. Salvare

> Il backend di un archivio è fissato dalla sua credenziale al momento della creazione. In un nodo RAG, il menu a tendina **Database** filtra gli archivi in base al backend corrispondente.

## Caricamento dei documenti

- **Caricamento file** – Trascinare e rilasciare oppure selezionare i file (PDF, TXT, ecc.)
- **Gestione dei duplicati** – Scegliere se sovrascrivere o ignorare i nomi di file duplicati
- **Avanzamento** – L'avanzamento del caricamento viene mostrato durante l'ingestion
- **Documenti Word** – il corpo viene letto in ordine: paragrafi, righe di tabella, controlli del contenuto e caselle di testo. Le modifiche rilevate contano come accettate. Intestazioni, piè di pagina, note a piè di pagina e commenti sono esclusi
- **Cartelle di lavoro Excel** – ogni foglio di lavoro viene letto. La sua prima riga non vuota assegna i nomi alle colonne, e ogni riga successiva diventa un chunk, `Column: value | Column: value`, come una riga CSV. Ogni chunk conserva il suo `sheet` e il suo numero di `row` come li mostra Excel. Una colonna senza nome viene indicata con la sua lettera, e le formule vengono lette come l'ultimo valore salvato da Excel

Un'immagine senza testo leggibile, un documento Word o una cartella di lavoro Excel senza testo, un file audio senza parlato e un file binario di altro tipo vengono rifiutati con un messaggio.

## Gestione dei contenuti

- **Visualizzazione degli elementi** – Consente di vedere i gruppi di origine e il numero di documenti per ciascun archivio. I file caricati vengono raggruppati
  sotto il rispettivo nome file; i documenti memorizzati da un [nodo RAG](../nodes/rag-node.md) senza una
  `source` propria vengono raggruppati sotto **Added workflow: _nome_**, indicando il workflow che
  li ha scritti
- **Eliminazione delle origini** – Consente di rimuovere file specifici o gruppi di origine da un archivio, inclusi
  tutti gli elementi aggiunti da un singolo workflow
- **Modifica dell'archivio** – Consente di modificare nome, descrizione o credenziale
- **Ricerca** – `POST /api/vector-stores/{id}/search` con una `query` (e un `limit` da 1 a 20,
  predefinito 5) restituisce i chunk che restituirebbe la ricerca di un nodo RAG, a partire dalla migliore corrispondenza, ciascuno con il proprio
  punteggio e la propria fonte. La schermata RAG di Heym Work lo utilizza per testare il recupero

## Condivisione

Il proprietario condivide un archivio con utenti tramite email o con un team e sceglie un permesso per ogni condivisione:

| Permesso | Cosa può fare l'utente |
|------------|----------------------|
| **Read** | Vedere l'archivio e i suoi documenti, cercarlo e usarlo nelle operazioni RAG `search` |
| **Write** | Tutto ciò che consente Read, più caricare documenti, eliminare documenti e chunk, ignorare i caricamenti in background non riusciti ed eseguire operazioni RAG `insert`, `upsert` e `delete` |

Modificare il permesso di una condivisione dal menu a tendina della finestra, o rimuovere la condivisione
Rinominare, eliminare e condividere l'archivio restano al proprietario
Le condivisioni create prima che esistessero i permessi sono **Read**
Un utente che raggiunge un archivio tramite più condivisioni ottiene la più forte
Gli archivi condivisi mostrano il permesso sulla scheda (**Shared · Read** o **Shared · Write**)
`POST /api/vector-stores/{id}/shares` e `/team-shares` accettano `permission` (`read` o `write`, predefinito `read`); inviare di nuovo un utente o team esistente ne aggiorna il permesso

## Da Chat e MCP

[Chat](./chat-tab.md), il Chat di Heym Work, lo [strumento MCP](./mcp-tab.md) `heym_chat` e [A2A](../reference/a2a.md) trattano i tuoi vector store come basi di conoscenza:

- **Fare una domanda** – Quando il nome o la descrizione di uno store corrisponde a una domanda, ad esempio «cosa dice la nostra politica di rimborso sui beni digitali?», Chat cerca in quello store prima di eseguire un workflow e risponde dai chunk corrispondenti, indicando i documenti usati. Può cercare fino a cinque store in un solo passaggio e lo segnala quando nessuno copre la domanda
- **Elencare store e documenti** – Chiedi quali basi di conoscenza hai o quali documenti sono in una; Chat elenca ogni documento con il suo numero di chunk
- **Accesso** – Chat raggiunge gli store che possiedi e quelli condivisi con te direttamente o tramite un team, e li cerca tramite lo stesso endpoint di ricerca di Heym Work
- **Le descrizioni contano** – Ogni turno mostra a Chat il nome e i primi 200 caratteri della descrizione di fino a 50 store (elenca gli altri su richiesta), quindi una breve descrizione di ciò che contiene uno store lo aiuta a scegliere quello giusto

## Utilizzo nei workflow

In un [nodo RAG](../nodes/rag-node.md), selezionare l'archivio vettoriale per nome. Il nodo recupera i chunk rilevanti e arricchisce il contesto del LLM con essi.

## Correlati

- [Scheda Credenziali](./credentials-tab.md) – Configurazione delle credenziali per gli archivi vettoriali (Qdrant, Postgres o embedding personalizzati)
- [Nodo RAG](../nodes/rag-node.md) – Riferimento del nodo
- [Scheda Workflows](./workflows-tab.md) – Creazione di workflow che utilizzano RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guida compatta alle pagine per le superfici della dashboard


## Uploading Documents

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
