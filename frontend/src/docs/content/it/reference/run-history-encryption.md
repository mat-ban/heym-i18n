# Crittografia della cronologia delle esecuzioni

La crittografia della cronologia delle esecuzioni mantiene crittografati a riposo gli input, gli output e i risultati dei nodi delle esecuzioni di un workflow. Nessuno li vede per impostazione predefinita, compresi il proprietario del workflow e gli amministratori dell'istanza. Quando qualcuno ha bisogno di un'esecuzione, la sblocca nella [Cronologia delle esecuzioni](./execution-history.md), il server la decifra per quella singola richiesta e lo sblocco viene scritto nel [registro di audit](./audit.md).

## Quando usarla

Utilizzarla per workflow di produzione le cui esecuzioni trasportano dati che le persone non dovrebbero consultare: dati personali da moduli, chat e caselle di posta, passaggi delle risorse umane e delle retribuzioni, registri di pazienti o clienti, dettagli di pagamento. Il workflow continua a funzionare e conserva la sua cronologia; solo il contenuto è sigillato, e aprirlo è una decisione registrata anziché un clic che chiunque può fare.

Il report [Analisi del Workflow](./workflow-analysis.md) suggerisce di attivarla quando un workflow sembra elaborare dati personali o è condiviso con altre persone.

## Attivazione

Aprire il workflow, deselezionare tutti i nodi e attivare **Encrypt run history** nel pannello **Properties** a livello di workflow. Solo il proprietario del workflow può modificarla; i collaboratori ne vedono lo stato. Ogni modifica viene registrata nel registro di audit come `workflow.run_history_encryption` con `enabled=true` o `enabled=false`.

L'impostazione si applica da quel momento:

- Le esecuzioni scritte mentre è attiva sono crittografate, qualunque cosa le abbia avviate: webhook, trigger, cron, MCP, il Portal, le board, i widget della dashboard e le esecuzioni di test dell'editor sul canvas.
- Anche le esecuzioni dei sotto-workflow avviate da un'esecuzione crittografata sono crittografate.
- Disattivarla non decifra nulla. Le esecuzioni registrate mentre era attiva restano crittografate.

## Cosa viene memorizzato

| Parte dell'esecuzione | Memorizzata come |
|-----------------|-----------|
| Input, output | Crittografati |
| Output dei nodi, errori, chiamate agli strumenti, dettagli della revisione | Crittografati |
| Quali nodi sono stati eseguiti, il loro stato e la durata | In chiaro, così timeline, analytics e avvisi continuano a funzionare |
| Stato, ora di inizio, durata, trigger, istanza | In chiaro, come per ogni esecuzione |

Mentre un'esecuzione è ancora in corso, la riga del registro da cui la leggono le altre istanze mantiene i suoi input e risultati dei nodi sigillati allo stesso modo.

Un'esecuzione che attende in una [coda di concorrenza](./webhooks.md#concurrency-limit-and-queued-runs) o passa attraverso la [distribuzione del carico](./cluster.md) lascia dietro di sé anche una riga in coda. I suoi input e la parte di output del suo risultato vengono sigillati con la stessa chiave, e l'istanza che la esegue li decifra in memoria.

L'impostazione riguarda la cronologia delle esecuzioni. Anche le chiamate a LLM e Agent vengono registrate come [Tracce](../tabs/traces-tab.md), conservate separatamente dalla cronologia delle esecuzioni.

La crittografia è AES-256-GCM. Ogni esecuzione viene sigillata con una chiave che appartiene al proprietario del workflow e deriva da un segreto casuale conservato per quell'utente. Il segreto è racchiuso con la `ENCRYPTION_KEY` del server, non viene mai restituito da alcuna API e viene nuovamente crittografato dalla [rotazione delle chiavi](./security.md#rotating-the-key) come le credenziali. Ogni testo cifrato è vincolato alla propria esecuzione, quindi non può essere copiato su un'altra.

## Sbloccare un'esecuzione

Le esecuzioni crittografate mostrano un'icona a forma di lucchetto in entrambe le finestre di dialogo della cronologia. Selezionandone una viene mostrato **Encrypted run** al posto dei suoi dati.

1. Fare clic su **Unlock**.
2. Confermare nella finestra di dialogo. Indica che l'account, il workflow, l'esecuzione e l'ora verranno scritti nel registro di audit.
3. L'esecuzione si apre con i suoi input, output e risultati dei nodi per il resto della sessione.

Le finestre di dialogo della cronologia non ricevono mai i dati di un'esecuzione crittografata finché non viene sbloccata, quindi non viaggiano sulla rete in anticipo. Lo sblocco richiede almeno l'accesso in lettura al workflow ed è registrato nel registro di audit come `workflow.history_unlock` per proprietari, collaboratori e amministratori allo stesso modo, con i campi `permission` e `owned`. Uno sblocco rifiutato viene registrato con `outcome=denied`.

Un'esecuzione bloccata non può essere portata sul canvas, né con **Bring to Canvas** né con un doppio clic, finché non viene sbloccata. Un link di esecuzione a un'esecuzione bloccata chiede prima **Open this encrypted run?**, e confermarlo equivale allo stesso sblocco registrato nel registro di audit.

La ricerca nella cronologia viene eseguita sul server, che abbina un'esecuzione crittografata solo tramite il suo workflow, il suo stato e il suo trigger. Le esecuzioni sbloccate in questa sessione vengono abbinate anche tramite il loro contenuto, nel browser, in entrambe le finestre di dialogo della cronologia.

## Osservare un'esecuzione in corso

Quando il canvas si collega a un'esecuzione di tale workflow ancora in corso o in attesa di una [revisione](./human-in-the-loop.md), tramite **Open live**, un link di esecuzione o seguendo qualcuno, chiede prima **Watch this encrypted run?** (oppure **Open this encrypted run?** per un'esecuzione in pausa). Anche un'esecuzione avviata nell'editor che si mette in pausa per la revisione lo chiede prima che il canvas continui a seguirla. Nulla viene trasmesso finché non si conferma. La conferma viene registrata come `workflow.live_run_unlock`, e l'esecuzione viene quindi trasmessa con i suoi input e risultati dei nodi, incluso il risultato finale. Chi ha avviato un'esecuzione nell'editor la osserva direttamente.

[Heym Work](./heym-work.md) mostra le esecuzioni crittografate allo stesso modo in **Attività** e nel **Quick Drawer**, e le sblocca tramite lo stesso passaggio registrato nel registro di audit.

## Cosa esclude le esecuzioni crittografate

Tutto il resto che legge il contenuto delle esecuzioni esclude le esecuzioni crittografate e indica quante ne ha escluse:

| Lettore | Comportamento |
|--------|----------|
| Chat `get_workflow_run_history` (anche `heym_chat` su MCP) | Elenca le esecuzioni senza quelle crittografate, aggiunge `encrypted_runs_skipped`; rifiuta il dettaglio di un'esecuzione crittografata |
| Chat `get_recent_executions` | Esclude le esecuzioni crittografate, aggiunge `encrypted_runs_skipped` |
| [Nodo Heym](../nodes/heym-node.md) **Get Execution History** | Esclude le esecuzioni crittografate da `executions`, aggiunge `encrypted_skipped` |
| URL di stato dell'esecuzione e MCP `heym_execution_status` | Restituiscono gli output solo al chiamante che ha avviato l'esecuzione, con lo `status_token` (MCP: `run_token`) restituito dalla sua risposta in coda; tutti gli altri ricevono lo stato con `encrypted: true` e senza output |
| Input di esempio di [Valutazioni](../tabs/evals-tab.md) | Usa l'esecuzione più recente non crittografata |
| Ricerca nella cronologia | Abbina nome del workflow, stato e trigger delle esecuzioni crittografate, mai il loro contenuto |

Conteggi e durate includono comunque le esecuzioni crittografate, quindi [Analytics](../tabs/analytics-tab.md), [Avvisi](../tabs/alerts-tab.md) e le ripartizioni per stato restano invariati. Il lavoro che prosegue un'esecuzione in pausa, come la ripresa di un [Human-in-the-Loop](./human-in-the-loop.md) o una catena del [Board](../tabs/board-tab.md), decifra sul server per continuare e non mostra mai i dati.

## Correlati

- [Cronologia delle esecuzioni](./execution-history.md)
- [Registrazione di audit](./audit.md)
- [Sicurezza](./security.md)
- [Analisi del Workflow](./workflow-analysis.md)
