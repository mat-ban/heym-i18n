# Heym

Il nodo **Heym** legge workflow, cronologia delle esecuzioni e [board kanban](../tabs/board-tab.md), e invia messaggi a [Heym Chat](../tabs/chat-tab.md). Utilizzarlo per creare inventari delle istanze, riepiloghi delle esecuzioni o report sulle card di un board, oppure per affidare un'attività all'assistente Heym da un workflow.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 1 |
| Output | 1, o 2 (OUT e QUESTION) con Send Chat Message mentre attende la risposta e salva la cronologia della chat |
| Operazioni | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credenziali | Nessuna richiesta |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `heymOperation` | Select | Quale lettura eseguire |
| `heymWorkflowId` | UUID | Workflow di destinazione. Richiesto per `getWorkflow` e `getExecutionHistory`. Impostarlo su `all` in `getExecutionHistory` per leggere ogni Workflow raggiungibile. Supporta le espressioni. |
| `heymLimit` | String | Numero massimo di righe da restituire. **Lasciare vuoto o inserire `0` per restituire tutto** — è il valore predefinito. Supporta le espressioni. |
| `heymStatus` | String | Filtro di stato opzionale per `getExecutionHistory`. Supporta le espressioni. |
| `heymSinceDays` | String | Intervallo di ricerca opzionale in giorni per `getExecutionHistory`. Supporta le espressioni. |
| `heymBoardId` | UUID | **Board ID** per `getBoard`. Utilizzare l'UUID del board dall'URL della scheda Board. |
| `heymBoardColumnId` | UUID | **Column ID** per `getBoardColumn`. Utilizzare l'UUID di una colonna da `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** per `getBoardCardId`. Utilizzare l'UUID di una card da `getBoardColumn` o l'ultimo segmento dell'URL della card. |
| `heymChatMessage` | String | **Message** per `sendChatMessage`. Richiesto, fino a 20.000 caratteri. Supporta le espressioni. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Disattivato per impostazione predefinita. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Disattivato per impostazione predefinita. Non può essere attivato insieme a **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** da continuare. Mostrato quando **Continue a conversation** è attivo. Supporta le espressioni. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Disattivato per impostazione predefinita. |

Il selettore del workflow è un menu a tendina ricercabile che elenca ogni workflow a cui è possibile accedere. Per Get Execution History, il suo primo elemento è **All workflows**.

Utilizzare il selettore ricercabile per scegliere un board accessibile per nome. Per una colonna o una card, selezionare prima il relativo board, quindi scegliere la colonna per nome o la card per titolo. La selezione compila il campo ID corrispondente. È anche possibile digitare direttamente un UUID o un'espressione in quel campo. Quando Heym è connesso come strumento Agent, utilizzare l'icona Agent accanto all'ID per consentire all'agente di fornirlo in fase di esecuzione.

## Ambito di accesso

I risultati sono limitati a **l'utente a cui appartiene l'esecuzione**, lo stesso utente per cui vengono risolte le sue credenziali e variabili globali:

- **Qualcuno esegue il workflow.** Un'esecuzione avviata dal canvas, dall'API, da un token di esecuzione, da Chat o da MCP legge con la portata della persona che l'ha avviata. Un collaboratore che esegue un workflow condiviso vede i workflow che può aprire personalmente, non quelli del proprietario.
- **Nessuno lo esegue.** Le esecuzioni Cron, da portale, da evento della piattaforma, da webhook anonimo e altre esecuzioni attivate appartengono al **proprietario del workflow**, quindi il nodo legge con la portata del proprietario.

Per quell'utente, l'insieme visibile è costituito da:

- i workflow di cui è proprietario,
- i workflow condivisi direttamente con lui,
- i workflow condivisi con un team di cui fa parte,
- ogni workflow dell'istanza quando è un [amministratore dell'istanza](../tabs/workflows-tab.md#instance-administration).

Lo stesso workflow può quindi restituire risultati diversi a seconda di chi lo esegue. Un report pianificato basato su questo nodo restituisce la vista del proprietario a ogni esecuzione Cron, mentre un collega che lo prova dall'editor vede la propria.

> **L'accesso in scrittura raggiunge le esecuzioni attivate.** Chiunque abbia **Write** su un workflow può anteporre un Cron o un altro trigger a un nodo Heym. Quell'esecuzione appartiene al proprietario, quindi legge con la portata del proprietario, e il suo output finisce nella cronologia delle esecuzioni del workflow, che i collaboratori possono aprire. Concedere **Read** alle persone che non dovrebbero raggiungere ciò che è accessibile a voi, vedere [Condivisione dei workflow](../reference/workflow-organization.md#sharing-workflows). Per tenere i dati di esecuzione di un workflow fuori da ogni nodo Heym, attivare [Cifra cronologia esecuzioni](../reference/run-history-encryption.md): le esecuzioni cifrate vengono conteggiate ma mai elencate. Conservare i segreti nelle credenziali invece di incollarli nei campi del nodo, perché **Get Workflow** restituisce la configurazione del nodo così come è stata salvata.

A un workflow a cui non è possibile accedere e a un workflow inesistente corrisponde lo stesso messaggio di errore, pertanto il nodo non può essere utilizzato per sondare gli id dei workflow.

Le operazioni sul board utilizzano i permessi del board. L'utente dell'esecuzione può leggere i board di cui è proprietario o che sono condivisi direttamente con lui o tramite un team. Le colonne e le card ereditano l'accesso dal board principale.

**Send Chat Message** segue la stessa regola: il messaggio va alla Chat della persona che ha eseguito il workflow e alla Chat del proprietario del workflow in un'esecuzione Cron, da portale, da evento o altra esecuzione attivata. Un collaboratore che esegue un workflow condiviso scrive nella propria Chat con il proprio modello predefinito, mai in quella del proprietario. Poiché un collaboratore con **Write** può anteporre un trigger al nodo, può far agire la Chat del proprietario, inclusa la creazione di workflow, allo stesso modo in cui le esecuzioni attivate usano le credenziali del proprietario. Condividere in **Read** con chi non dovrebbe.

## Operazioni

### List Workflows

Restituisce ogni Workflow a cui può accedere l'utente dell'esecuzione, con il più recentemente aggiornato per primo.

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.workflows` | Array di riepiloghi dei workflow |
| `$nodeLabel.workflows[0].id` | UUID del workflow |
| `$nodeLabel.workflows[0].name` | Nome del workflow |
| `$nodeLabel.workflows[0].description` | Descrizione, oppure `null` |
| `$nodeLabel.workflows[0].active` | Indica se il workflow è attivo |
| `$nodeLabel.workflows[0].folder_id` | UUID della cartella, oppure `null` |
| `$nodeLabel.workflows[0].updated_at` | Timestamp ISO dell'ultimo salvataggio |
| `$nodeLabel.workflows[0].node_count` | Numero di nodi contenuti nel workflow |
| `$nodeLabel.total` | Conteggio completo degli elementi accessibili **prima** dell'applicazione del limite |

`total` è deliberatamente il conteggio senza limiti, così `$inventory.total` continua a riportare la dimensione reale anche quando si limita il numero di righe restituite. Svuotando **Limit**, o impostandolo a `0`, si restituiscono tutti i workflow — che è il valore predefinito.

### Get Workflow

Restituisce l'identità e la struttura di un workflow.

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identità del workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadati del workflow |
| `$nodeLabel.node_count` | Numero di nodi |
| `$nodeLabel.nodes` | Array di `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array di `{ id, source, target, sourceHandle, targetHandle }` |

`data` è la **configurazione completa del nodo** — ogni campo così come è stato salvato. È ciò che rende possibile l'audit: non si può scansionare un workflow alla ricerca di una chiave API che qualcuno ha incollato in un campo se il nodo si rifiuta di mostrare il campo.

Ciò non concede alcun accesso che l'utente dell'esecuzione non avesse già. Il nodo è limitato ai workflow che quell'utente può comunque aprire nell'editor (il proprietario, in un'esecuzione attivata), e i segreti delle credenziali memorizzati non sono comunque presenti: i dati del nodo contengono solo gli **id** delle credenziali, mentre i segreti stessi risiedono cifrati nella tabella delle credenziali.

### Scansione alla ricerca di segreti hardcoded

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Fornire all'agent `$detail.nodes` e chiedergli di segnalare qualsiasi valore in `data` che sembri una chiave o un token attivo. I campi da tenere d'occhio sono quelli a testo libero — `curl` sui nodi HTTP, `userMessage` e `systemInstruction` sui nodi LLM e Agent, e i corpi degli strumenti Python — perché un id di credenziale è un UUID innocuo, ma un `sk-…` incollato non lo è.

### Get Execution History

Restituisce le voci della cronologia delle esecuzioni per un Workflow, o per ogni Workflow raggiungibile quando si seleziona **All workflows**, le più recenti per prime.

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.executions` | Array delle voci della cronologia |
| `$nodeLabel.executions[0].id` | UUID dell'esecuzione |
| `$nodeLabel.executions[0].status` | `success`, `error`, e così via |
| `$nodeLabel.executions[0].started_at` | Timestamp ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Durata effettiva |
| `$nodeLabel.executions[0].trigger_source` | Ciò che ha avviato l'esecuzione, ad esempio `cron` o `heym_event` |
| `$nodeLabel.executions[0].recovered` | Indica se l'esecuzione è stata recuperata dopo un crash |
| `$nodeLabel.executions[0].inputs` | Ciò che l'esecuzione ha ricevuto - il payload del trigger o l'input del chiamante |
| `$nodeLabel.executions[0].outputs` | L'output del Workflow per quell'esecuzione |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Il Workflow a cui appartiene la cronologia, oppure `null` con **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Con **All workflows**, il Workflow a cui appartiene ciascuna esecuzione |
| `$nodeLabel.total` | Totale delle esecuzioni corrispondenti **prima** del limite |
| `$nodeLabel.by_status` | Conteggi indicizzati per stato, ad esempio `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Inizio dell'intervallo, oppure `null` per la cronologia completa |
| `$nodeLabel.encrypted_skipped` | Esecuzioni escluse da `executions` perché il loro Workflow [cifra la cronologia delle esecuzioni](../reference/run-history-encryption.md) |

Le voci contengono sia `inputs` che `outputs` - ciò che l'esecuzione ha ricevuto e ciò che ha restituito - ma mai `node_results`: la traccia per singolo nodo è la colonna più grande della tabella e sovrasterebbe tutto ciò che segue. Recuperare una singola esecuzione tramite l'API quando è necessaria la traccia completa.

`total` e `by_status` descrivono sempre la cronologia corrispondente **completa**, anche quando **Limit** limita le voci restituite — in questo modo è possibile estrarre le cinque esecuzioni più recenti e riportare comunque un conteggio accurato degli errori.

Lasciare **Since (days)** vuoto per coprire tutto, **Status filter** vuoto per includere ogni stato, e **Limit** vuoto o `0` per restituire ogni voce.

**All workflows** copre lo stesso insieme di [List Workflows](#list-workflows), e `total` e `by_status` conteggiano quindi le esecuzioni su tutto quell'insieme. Risponde a domande sull'intera istanza in un unico nodo, ad esempio quante esecuzioni sono fallite nell'ultimo giorno, senza prima scorrere l'elenco dei workflow.

### Lettura del board

| Operazione | Risultato |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` e `columns` del board nell'ordine del board. Ogni colonna ha `id`, `board_id`, `name`, `position` e `color`. |
| **Get Board Column** (`getBoardColumn`) | I campi della colonna, `ai_instructions` e `cards` nell'ordine della colonna. Ogni card ha `id`, `board_id`, `column_id`, `title`, `position`, `run_status` e `path`. Una colonna vuota restituisce `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | I campi della card più `content`, `card_metadata`, `created_at` e `updated_at`. L'oggetto `fields` contiene `assignee_user_id`, `priority`, `due_date` e `labels`. |

Ad esempio, impostare **Board ID** su `$input.board_id` su un nodo con etichetta `board`. Sul nodo Heym successivo, con etichetta `column`, impostare **Column ID** su `$board.columns[0].id`. Se la colonna contiene card, passare `$column.cards[0].id` a **Get Board Card by ID**. Utilizzare il `path` restituito con il proprio indirizzo Heym per collegarsi direttamente alla card.

Utilizzare `$board.columns[0].name` per il nome della colonna e `$column.cards[0].title` per il nome visualizzato della card.

### Send Chat Message

Invia un messaggio a [Heym Chat](../tabs/chat-tab.md), lo stesso assistente della scheda Chat, di MCP `heym_chat` e di A2A. Può rispondere, utilizzare i propri strumenti, eseguire workflow e costruire: salvare, testare e finalizzare workflow, e creare skill. Il turno utilizza il **Chat default model** dell'utente a cui appartiene l'esecuzione, quindi il nodo non ha campi modello o credenziale. Selezionare quel modello nella scheda Chat; senza di esso il nodo fallisce e lo segnala.

| Interruttore | Disattivato (predefinito) | Attivato |
|--------|---------------|----|
| **Don't save chat history** | Il turno viene salvato come conversazione nella scheda Chat, mostrata con un'icona del workflow | Il turno viene eseguito in una conversazione temporanea mai elencata, eliminata al termine del turno |
| **Continue a conversation** | Inizia una nuova conversazione | Il messaggio viene scritto nella conversazione indicata in **Conversation ID** |
| **Don't wait for the reply** | Il nodo attende la risposta | Il nodo restituisce non appena il messaggio è accettato; il turno termina in background |

**Don't save chat history** e **Continue a conversation** non possono essere attivi entrambi: una conversazione continuata viene salvata.

Con **Continue a conversation**, una conversazione eliminata, inesistente o appartenente a qualcun altro fa fallire il nodo con `Conversation not found or not accessible`. Il nodo non avvia mai una nuova conversazione al suo posto. Anche una conversazione ancora in corso fa fallire il nodo. Con **Don't wait for the reply** questi controlli avvengono comunque prima che il nodo restituisca.

**Output.** Mentre il nodo attende la risposta e salva la cronologia della chat, ha due output:

| Il turno termina con | Output | `status` |
|--------------------|--------|----------|
| Una risposta | OUT | `completed` |
| Arresto nella scheda Chat mentre il nodo attende | OUT | `canceled` |
| Una domanda di chiarimento | QUESTION | `input_required` |
| Un modulo di credenziali da compilare | QUESTION | `auth_required` |

L'output QUESTION non mette in pausa l'esecuzione. Collegarlo a un nodo che interpella una persona, ad esempio Slack o email, e rispondere in un'esecuzione successiva con **Continue a conversation** e lo stesso `conversation_id`.

Con **Don't wait for the reply** la risposta non raggiunge mai il nodo, e con **Don't save chat history** la conversazione viene eliminata, quindi a una domanda non si potrebbe rispondere in seguito. In entrambi i casi il nodo ha solo OUT: si attiva con `status: "started"` senza attendere, e con ogni valore di `status`, `input_required` incluso, senza cronologia. L'attivazione di uno dei due interruttori rimuove gli archi che uscivano da QUESTION.

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.conversation_id` | La conversazione a cui è andato il messaggio, oppure `null` senza cronologia |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` o `started` |
| `$nodeLabel.reply` | La risposta dell'assistente |
| `$nodeLabel.questions` | Su QUESTION, le domande di chiarimento poste, ciascuna con `id`, `text` (la domanda stessa) e `type`, più `options` quando offre scelte; `[]` altrimenti |
| `$nodeLabel.tool_names` | Gli strumenti utilizzati nel turno |
| `$nodeLabel.verified` | `true` quando il turno ha salvato un workflow il cui ultimo test è stato superato |
| `$nodeLabel.workflow_links` | `{ name, url }` per ogni workflow salvato nel turno |
| `$nodeLabel.eval_suite_links` | `{ name, url }` per ogni suite di valutazione salvata nel turno |
| `$nodeLabel.credential_form_urls` | Moduli di credenziali da aprire in Heym, su `auth_required` |

Senza attesa, l'output è solo `conversation_id` e `status: "started"`.

**Arresto e timeout.** Arrestare l'esecuzione, o raggiungere il timeout del workflow, mentre il nodo attende arresta anche il turno di chat. Un turno avviato con **Don't wait for the reply** continua dopo la fine del workflow. Con la cronologia della chat salvata, arrestarlo dalla scheda Chat, dove compare la sua conversazione. Con **Don't save chat history** attivo anch'esso, la conversazione non viene mai elencata, quindi il turno arriva fino alla fine.

**Cicli.** Un turno di chat può eseguire un workflow che invia di nuovo un messaggio di chat. Ogni passaggio di questo tipo, e ogni chiamata a un sotto-workflow, conta verso un limite di 5; il messaggio successivo fallisce con `Max Heym Chat call depth exceeded`.

**Cluster.** Un workflow con questa operazione viene eseguito sull'istanza principale.

## Workflow di Esempio

**Digest giornaliero delle istanze**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` etichettato `inventory`
- **Loop** su `$inventory.workflows`
- **Heym** `getExecutionHistory` con `heymWorkflowId` impostato sull'`id` dell'elemento del loop, `heymSinceDays` pari a `1` e `heymLimit` pari a `5`
- **LLM** trasforma le esecuzioni raccolte e i conteggi di stato in un riepilogo leggibile

## Note

- Non è necessaria alcuna credenziale; il nodo legge lo stesso database su cui viene eseguito Heym. Send Chat Message utilizza il **Chat default model** dell'utente dell'esecuzione.
- **Limit** è lo stesso campo per entrambe le operazioni di elenco e significa la stessa cosa in entrambe: vuoto o `0` restituisce tutto.
- Il nodo accetta un input normale e può essere collegato a un Nodo Agent come strumento, così un agente può rispondere a domande sulla propria istanza Heym — o sottoporla a verifica.
- I payload di `getWorkflow` crescono con il Workflow: prompt lunghi e corpi degli strumenti Python viaggiano tutti all'interno di `data`.
- Abbinarlo a [Heym Trigger](./heym-trigger-node.md) per reagire ai cambiamenti del Workflow nel momento in cui si verificano, invece di eseguire polling su una pianificazione.

## Correlati

- [Heym Trigger](./heym-trigger-node.md) – Avvia un Workflow dagli eventi della piattaforma
- [Execute](./execute-node.md) – Esegue un altro Workflow anziché descriverlo
- [Loop](./loop-node.md) – Itera sull'elenco dei Workflow restituito
