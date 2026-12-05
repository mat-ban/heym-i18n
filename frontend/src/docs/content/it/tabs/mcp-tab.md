# Scheda MCP / A2A / A2A

La scheda **MCP** configura l'integrazione con il Model Context Protocol (MCP), e come server [Agent2Agent](https://github.com/google/A2A) (A2A 1.0) a cui altri agenti possono delegare attività. MCP consente ai client IA (Claude, ChatGPT, Gemini, Cursor e qualsiasi strumento compatibile con MCP) di richiamare i workflow di Heym come strumenti.

Heym supporta due modalità: un **server predefinito** che espone tutti i workflow abilitati a MCP sotto un unico endpoint, e **server denominati** che assegnano a ciascun gruppo logico di workflow un URL dedicato e una propria API key.

Entrambe le modalità possono esporre due tipi di strumenti: i singoli **workflow** e lo **strumento chat di Heym** — l'intero motore della [scheda Chat](./chat-tab.md) racchiuso in un unico strumento `heym_chat`.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Watch MCP demo</a></p>

## Server MCP predefinito

Il server predefinito è sempre disponibile all'indirizzo `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Tutti i workflow con MCP attivato compaiono qui come strumenti.

### API Key MCP

- Le chiavi sono memorizzate come digest SHA-256, pertanto Heym non può mostrare una chiave esistente. La scheda indica se una chiave è impostata, non quale sia.
- **Generate** / **Regenerate** – La nuova chiave viene mostrata una sola volta, subito dopo la creazione. Copiarla in quel momento; ricaricando la scheda viene nascosta definitivamente.
- Utilizzare questa chiave per connettere Claude Desktop, Cursor o altri client MCP a Heym
- Chiave smarrita? Rigenerarla. La chiave precedente smette di funzionare immediatamente.

### Metodi di connessione

- **API Key** – Utilizzare l'API key MCP per connessioni programmatiche. La scheda può copiare una configurazione JSON pronta all'uso e include un pulsante **Add to Cursor** per la configurazione di Cursor con un solo clic.
- **Claude** – La scheda mostra l'URL del server MCP e i passaggi di configurazione per Claude. Lasciare vuoti OAuth Client ID e Secret; Claude si registra automaticamente e si autentica tramite OAuth di Heym.
- **ChatGPT** – La scheda mostra l'URL del server MCP e i passaggi di configurazione per un'app ChatGPT. Attivare la modalità sviluppatore, creare un'app con l'URL e scegliere OAuth; ChatGPT si registra automaticamente.
- **Gemini** – La scheda mostra l'URL del server MCP e i passaggi di configurazione per un'app personalizzata Gemini: in gemini.google.com, selezionare **Settings → Connected Apps → Add a custom app**, incollare l'URL e lasciare chiuso **Advanced features**; Gemini si registra automaticamente e si autentica tramite Heym OAuth. Una volta connesso, Heym funziona anche nell'app mobile Gemini.

### Attivazione MCP del workflow

Ogni workflow può essere esposto come strumento MCP:

- **Enable** – Gli strumenti del workflow diventano disponibili a tutti i client connessi al server predefinito
- **Disable** – Il workflow non viene esposto

Le schede dei workflow mostrano la descrizione e un'anteprima dei nomi dei campi di input, così è possibile vedere cosa si aspetta ciascuno strumento prima di attivarlo.

Il nome dello strumento di un workflow è il suo nome in minuscolo, con spazi e trattini trasformati in trattini bassi e gli altri segni di punteggiatura rimossi: «Invoice sync» diventa `invoice_sync`. Quando due workflow esposti finiscono con lo stesso nome, ciascuno ottiene comunque uno strumento proprio: uno mantiene il nome semplice, gli altri ricevono `_2`, `_3` e così via. I tuoi workflow vengono prima di quelli condivisi con te (su un server con nome, quelli del proprietario del server) e, all'interno di ogni gruppo, il più vecchio viene per primo. Un workflow con priorità maggiore può comunque riprendersi il nome semplice: un tuo workflow più vecchio rinominato con quel nome, oppure uno condiviso più vecchio quando il nome semplice era su un altro workflow condiviso. Un workflow il cui nome diventa uno degli strumenti propri di Heym, `heym_chat` o `heym_execution_status`, parte da `_2`. Assegna nomi distinti ai workflow esposti quando i client li chiamano per nome.

### Esecuzioni in coda e heym_execution_status

Un workflow con un [limite di concorrenza](../reference/webhooks.md#concurrency-limit-and-queued-runs) può risultare occupato quando un client lo chiama. La chiamata restituisce immediatamente un risultato che non costituisce un errore:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Il client esegue il polling dello strumento `heym_execution_status` con quell'`execution_id`. Esso restituisce lo stesso corpo dell'[URL di stato](../reference/webhooks.md#status-url): `queued` con la posizione attuale, `running`, quindi `success` o `error` con gli output. Per un workflow con [cronologia di esecuzione crittografata](../reference/run-history-encryption.md), il risultato in coda contiene anche un `run_token`; passalo a `heym_execution_status` come `run_token` per ottenere gli output, che altrimenti tornano come `null` con `encrypted: true`. Trova unicamente le esecuzioni dei workflow esposti dallo stesso server. Lo strumento viene elencato sul server predefinito e su ciascun server con nome solo finché almeno uno dei suoi workflow presenta un limite di concorrenza. Se la coda del workflow è piena, la chiamata restituisce l'errore "Concurrency queue is full".
## Agente Heym

La sezione **Heym Capabilities** trasforma il motore della scheda Chat in un unico strumento MCP denominato `heym_chat`. È possibile attivarlo sul server predefinito, su qualsiasi server denominato o su entrambi — ciascuna superficie mantiene il proprio interruttore e la propria selezione del modello.

Quando è attivo, `heym_chat` compare in `tools/list` insieme agli strumenti dei workflow. Un client MCP invia un singolo messaggio in linguaggio naturale e il motore di Heym se ne occupa, con le stesse capacità della scheda Chat:

- Creare un workflow, eseguirlo in prova con input di esempio, correggerlo e terminare quando un'esecuzione ha esito positivo (vedere [Modalità Build](#build-mode))
- Ispezionare ed eseguire i workflow esistenti
- Riportare analisi, esecuzioni recenti e pianificazioni cron imminenti
- Spiegare dove falliscono i workflow e perché sono lenti: i workflow eseguiti più spesso, quelli con più errori e quelli più lenti, nonché i tipi di nodo con maggior tempo, errori e chiamate nelle ultime 1, 3 o 6 ore, 24 ore, 7 o 30 giorni o dall'inizio
- Riportare la cronologia di esecuzione di un workflow: quante volte è stato eseguito, il conteggio per stato, quando è stato eseguito e, su richiesta, gli input, gli output e gli errori per nodo di una singola esecuzione
- Riportare cosa è in esecuzione in questo momento: quante esecuzioni sono attive, i nomi dei relativi workflow, da quanto tempo ciascuna è in esecuzione, il nodo su cui si trova attualmente e un link all'esecuzione in tempo reale
- Leggere board, colonne e dettagli delle carte direttamente con gli strumenti board, e creare carte su richiesta. Vedi la [scheda Board](./board-tab.md).
- Elencare i dashboard (pagine di Heym Work) con i rispettivi widget, individuare il dashboard di un workflow, aggiungere un nuovo widget e creare il relativo workflow, inserire un workflow esistente come widget, rinominare o eliminare widget o riordinare il layout (vedi [Dashboard › Da Chat e MCP](./dashboard-tab.md#from-chat-and-mcp))
- Ispezionare tabelle dati e righe, creare tabelle, aggiungere o rimuovere colonne, inserire, aggiornare o eliminare righe e collegare tabelle nei workflow
- Elencare le tue basi di conoscenza ([vector store](./vectorstores-tab.md)) e i documenti che contengono, e rispondere alle domande in base al loro contenuto con i documenti di origine: quando il nome o la descrizione di una base di conoscenza corrisponde a una domanda, `heym_chat` la cerca prima di eseguire un workflow
- Creare, modificare ed eseguire suite di valutazione di prompt e agenti ([Eval suites](./evals-tab.md#from-chat-and-mcp)), inclusa la baseline di un agente: riportata, creata da esecuzioni o specificata numericamente. Il risultato elenca il link Evals di ogni suite salvata.
- Creare o aggiornare le proprie credenziali sulla pagina dedicata di Heym (vedere [Credenziali](#credenziali))
- Leggere team e variabili globali e cercare nella documentazione
- Quando [Heym Work](../reference/heym-work.md) è connesso, rispondere da lì come te: gli angoli del tuo mondo e le loro tabelle dati, quanti flow hai e come sono stati eseguiti l'ultima volta, le tue skill con conteggi e dettagli, le ricerche Discover e i loro risultati, avviare una nuova ricerca Discover e cercare nella documentazione di Heym Work (vedi [Chat › Chiedere informazioni su Heym Work](./chat-tab.md#chiedere-informazioni-su-heym-work))
- Approvare, modificare o rifiutare le revisioni human-in-the-loop in sospeso

Le capacità aggiunte successivamente alla scheda Chat diventano automaticamente disponibili tramite `heym_chat` — non esiste alcun interruttore per singola capacità da mantenere sincronizzato.

Queste funzionalità vengono eseguite all'interno di `heym_chat`: `tools/list` mostra `heym_chat` e i tuoi strumenti di workflow, mai gli strumenti interni della chat come le suite di valutazione.

### Modalità Build

`heym_chat` esegue sempre il motore Chat in modalità build. In una singola chiamata l'assistente può salvare un nuovo workflow, eseguirlo con input di esempio realistici, leggere il report di esecuzione, correggere ciò che non ha funzionato ed eseguirlo di nuovo, fino a cinque esecuzioni di test per chiamata. Quando l'ultima esecuzione dell'ultimo salvataggio ha esito positivo, conclude con un riepilogo di una frase e la risposta termina con `Verified: the latest test run of the saved workflow passed.`

Quando una chiamata crea o modifica un workflow, la risposta elenca ciascuno di essi con il rispettivo link completo all'editor, come `https://heym.example.com/workflows/<id>`, e anche i link all'interno della risposta dell'assistente sono link completi. Essi utilizzano il tuo indirizzo Heym configurato (`FRONTEND_URL`) e si aprono per gli utenti che hanno effettuato l'accesso a Heym e dispongono dell'accesso a quel workflow.

- Le esecuzioni di test sono esecuzioni reali. I relativi effetti collaterali si verificano e compaiono nella cronologia delle esecuzioni del workflow come qualsiasi altra esecuzione.
- I salvataggi seguono il percorso dell'editor: una modifica al grafo mantiene il grafo precedente nella **Edit History** del workflow.
- Per modificare un workflow creato in precedenza, continuare la conversazione con lo stesso `conversation_id`. L'assistente aggiorna quel workflow invece di crearne uno nuovo e modifica solo i workflow che l'utente ha il permesso di modificare.
- Quando le cinque esecuzioni di test sono esaurite, l'assistente si ferma e spiega cosa continua a fallire.

Le tabelle dati sono diverse. Una tabella non contiene segreti, quindi `heym_chat` può elencare le tabelle, chiedere quale debba usare un workflow e crearne una nuova con le relative colonne. Non legge né scrive mai righe.

### Credenziali

`heym_chat` vede le credenziali di tua proprietà e quelle condivise con te, per nome e tipo, allo stesso modo della scheda Chat. Quando un workflow che costruisce necessita di una credenziale, chiede quale utilizzare tramite una domanda nel risultato. Rispondi con lo stesso `conversation_id`.

Per aggiungere una credenziale o aggiornarne una di tua proprietà, l'assistente apre il modulo credenziali di Heym su una pagina Heym, `/credentials/setup/<id>`. Effettui l'accesso a Heym, inserisci la chiave o colleghi l'account e premi Salva. Il valore giunge direttamente a Heym: il client MCP e il suo modello apprendono solo il nome e il tipo della credenziale. Non incollare chiavi nel client MCP; richiedi invece il modulo.

| Client | Comportamento |
|--------|---------------|
| Supporta l'elicitazione di URL MCP | Il client richiede di aprire la pagina Heym. La chiamata attende durante la compilazione del modulo, fino a dieci minuti, quindi prosegue con la nuova credenziale. |
| Qualsiasi altro | Il risultato include il link e invita il client a chiamare nuovamente `heym_chat` con `wait_for_credential_form`. La chiamata attende fino a cinque minuti durante la compilazione del modulo, quindi riprende la conversazione. Se il client non attende, salva il modulo e rispondi con lo stesso `conversation_id`; la chiamata successiva saprà che il modulo è stato salvato e quale credenziale ha creato. |

La pagina si apre unicamente per l'account Heym che ha avviato la richiesta; un link inoltrato è pertanto inutile per chiunque altro. Un modulo rimane attivo per 24 ore ed è possibile rifiutarlo direttamente dalla pagina. Una volta salvato o rifiutato, il passaggio nella conversazione della scheda Chat ne mostra l'esito.


### Memoria dell'agente

Chiedi a `heym_chat` di aggiungere conoscenza a un agente, ad esempio: «Aggiungi questi dati di prodotto alla memoria dell'agente di supporto: …». Il testo viene inserito nel [grafo di memoria persistente](../reference/agent-persistent-memory.md) di quell'agente con le sue credenziali e il suo modello, come fa **AI insert** nell'editor del grafo, con un massimo di 24.000 caratteri per inserimento. Se la memoria persistente dell'agente è disattivata, lo stesso passo la attiva come un salvataggio normale, conservato nell'Edit History del workflow.

Quando il messaggio contiene già la conoscenza, viene inserita subito. Quando no, ad esempio «Attiva la memoria dell'agente di supporto, voglio aggiungere alcuni dati», Heym chiede cosa inserire:

| Client | Cosa accade |
|--------|--------------|
| Supporta l'elicitation di moduli MCP | Il client mostra un campo di testo libero che indica il workflow, l'agente e se la memoria viene attivata. La chiamata attende fino a cinque minuti; ciò che digiti viene inserito. Rifiutare o lasciare vuoto non cambia nulla. |
| Qualsiasi altro | Il risultato contiene la domanda. Rispondi con il testo e lo stesso `conversation_id`, e l'assistente lo inserisce. |

L'inserimento richiede accesso in scrittura al workflow e l'agente necessita di credenziali e di un modello.

### Credenziale e modello

`heym_chat` esegue il motore sul proprio account Heym, quindi necessita di una credenziale LLM dedicata:

| Campo | Comportamento |
|-------|----------|
| **Credential** | Selezionare qualsiasi credenziale OpenAI, Google o Custom a cui si ha accesso. Precompilata dalla credenziale preferita in [Settings](../reference/user-settings.md) quando non ne è stata scelta una. |
| **Model** | Caricato dalla credenziale selezionata. Precompilato dal modello preferito quando la credenziale corrisponde. |

Se uno dei due è mancante, lo strumento compare comunque in `tools/list` ma ogni chiamata restituisce un errore che invita a completare la configurazione in questa scheda.


I nodi LLM e Agent in un workflow creato da `heym_chat` vengono eseguiti con questa credenziale e questo modello, inclusa una credenziale condivisa con te, in modo che le esecuzioni di prova funzionino senza passaggi di configurazione aggiuntivi. Quando `heym_chat` modifica un workflow, i nodi LLM e Agent che dispongono già di una credenziale mantengono quest'ultima insieme al loro modello.
### Argomenti e cronologia

| Argomento | Obbligatorio | Descrizione |
|----------|----------|-------------|
| `message` | Sì | L'istruzione o la domanda, in linguaggio naturale. |
| `conversation_id` | No | Un `conversation_id` da un precedente risultato di `heym_chat`, per continuare quella conversazione. |
| `wait_for_credential_form` | No | Con `conversation_id`: attendere che l'utente salvi o rifiuti il modulo di credenziali aperto dal thread, quindi inviare `message`. |

Ogni chiamata viene scritta nella cronologia della [scheda Chat](./chat-tab.md) come una normale conversazione, contrassegnata da un'icona a spina nell'elenco delle conversazioni. Messaggi, card degli strumenti e pause di chiarimento appaiono esattamente come in una conversazione avviata manualmente, ed è possibile aprire la conversazione e continuare a scrivere nel browser. Ogni risultato restituisce il proprio `conversation_id`, così il client MCP può continuare la stessa conversazione invece di aprirne una nuova a ogni chiamata.

Quando l'assistente necessita di chiarimenti, si mette in pausa e lo segnala; rispondere con le informazioni richieste utilizzando lo stesso `conversation_id`.

### Abilita A2A

Quando l'Agente Heym è attivo, la scheda mostra una casella di controllo **Abilita A2A**. Selezionala e altri agenti potranno inviare attività all'Agente Heym tramite il protocollo Agent2Agent (A2A 1.0). La scheda elenca quindi l'URL dell'**Agent Card** e l'**endpoint JSON-RPC**, ciascuno con un pulsante di copia, e un comando `curl` per recuperare la card. A2A utilizza la stessa chiave e l'accesso OAuth di MCP. La disattivazione dell'agente disattiva anche A2A. Consulta [A2A](../reference/a2a.md) per i metodi, gli stati delle attività e un esempio pratico.

### Avanzamento

Una chiamata prolungata a `heym_chat` segnala le operazioni dell'agente come avanzamento MCP (`notifications/progress`), con le stesse descrizioni mostrate nella scheda Chat, ad esempio `Test del workflow · tentativo 2/5`. I client che reimpostano il timeout a ogni notifica di avanzamento continuano ad attendere mentre l'agente lavora.

## Server MCP con nome

I server con nome consentono di segmentare i workflow in endpoint MCP isolati. Ogni server dispone di un URL e di una API key propri, così client IA, team o casi d'uso differenti possono connettersi esattamente ai workflow di cui necessitano.

### Creazione di un server con nome

1. Digitare un nome nel campo di input in fondo alla scheda MCP (ad es. **CRM Tools**)
2. Fare clic su **Create** — una nuova scheda del server viene visualizzata immediatamente
3. Fare clic sulla scheda per espanderla

### Impostazioni per singolo server

Ogni scheda del server mostra:

| Impostazione | Descrizione |
|---------|-------------|
| **SSE Endpoint** | URL univoco: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | Chiave indipendente, mostrata una sola volta al momento della generazione o rigenerazione. Copiarla immediatamente; viene memorizzata con hash e non può essere rivelata successivamente |
| **How to connect** | **Copy JSON** copia la configurazione MCP pronta da incollare; **Add to Cursor** la installa con un solo clic |
| **Heym Capabilities** | Attiva o disattiva l'Agente Heym (`heym_chat`) per questo server e seleziona le relative credenziali e modello |
| **Abilita A2A** | Selettore A2A dedicato a questo server, con la propria Agent Card su `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Abilita A2A** | Selettore A2A dedicato a questo server, con la propria Agent Card su `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Assigned Workflows** | Attivare o disattivare quali workflow questo server espone |

### Assegnazione dei workflow

L'assegnazione dei workflow è per singolo server e indipendente dall'interruttore del server predefinito. Un workflow può essere abilitato sul server predefinito e su più server con nome contemporaneamente, oppure su nessuno.

L'attivazione o disattivazione di un workflow lo sposta in cima all'elenco assegnato, così la riga appena modificata rimane visibile invece di scorrere via.

### Autenticazione

I server con nome supportano gli stessi metodi di autenticazione del server predefinito:

- **Header X-MCP-Key** – Trasmettere direttamente la API key del server (client API, Cursor). Solo header: le chiavi non sono accettate come parametro di query `?key=`, poiché gli URL finiscono nei log di accesso, nei log dei proxy e nella cronologia del browser.
- **Claude, ChatGPT e Gemini OAuth** – Aggiungere l'URL del server ai connettori o alle app personalizzate del client; lasciare vuote le credenziali e il client si registra automaticamente tramite OAuth. Il bearer token deve viaggiare nell'header `Authorization`, non come `?token=`.
- **Session token** – Rilasciato durante l'handshake SSE; con ambito limitato al server specifico, così i token di un server con nome non possono accedere a un altro. Questo parametro `?session=` di breve durata non è interessato.

### Eliminazione di un server con nome

Fare clic sull'icona **X** nell'intestazione della scheda del server. L'eliminazione rimuove il server e tutte le sue assegnazioni di workflow; i workflow stessi non sono interessati.

## SSE Endpoint

| Server | Endpoint |
|--------|----------|
| Default | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Named | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Entrambi gli endpoint supportano il trasporto SSE (GET, MCP spec 2024-11-05) e il trasporto Streamable HTTP (POST, MCP spec 2025-03-26). Claude, ChatGPT e Gemini utilizzano OAuth 2.1 / PKCE per l'accesso sicuro su entrambi.

## Correlati

- [Why Heym](../getting-started/why-heym.md) – MCP come primitiva di primo livello in Heym
- [Agent Node](../nodes/agent-node.md) – Nodo Agent con supporto agli strumenti MCP
- [Agent Architecture](../reference/agent-architecture.md) – Client MCP, dispatch degli strumenti, orchestratore
- [Triggers](../reference/triggers.md) – MCP come punto di ingresso del workflow
- [Chat Tab](./chat-tab.md) – Il motore alla base dello strumento `heym_chat`
- [Workflows Tab](./workflows-tab.md) – Creare e gestire i workflow
- [Node Types](../reference/node-types.md) – Panoramica dei nodi IA
- [Contextual Showcase](../reference/contextual-showcase.md) – Guida compatta alle pagine per le superfici della dashboard

### Memory tools: get_user_memory and set_user_memory

The default server always lists two more tools, with or without `heym_chat`, so any MCP client shares one memory with Heym's Chat and Heym Work. The memory is your [User Rules](../reference/user-settings.md#user-rules-as-memory).

| Tool | Arguments | Returns |
|------|-----------|---------|
| `get_user_memory` | none | `content` (your User Rules), `revision`, `length`, `max_length` |
| `set_user_memory` | `mode` (`append` or `replace`), `content`, `revision` (required for `replace`) | `status` (`added`, `replaced`, `unchanged`, `conflict`, `refused`) and the memory after the write |

- `append` adds one line.
- `replace` rewrites the whole text and only lands when `revision` matches the stored text. On `conflict`, the result carries the current text and revision to merge and retry.
- Text that looks like an API key, token, password or other credential is refused, and nothing is saved.
- Named servers do not list these tools. A workflow named `get_user_memory` or `set_user_memory` is not listed on the default server.
