# Output Grafico

Il nodo **Output Grafico** è il nodo terminale di un workflow di [widget della dashboard](../tabs/dashboard-tab.md). Prende le righe prodotte dai nodi a monte e le trasforma in un payload di grafico standardizzato che la dashboard visualizza.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 1 |
| Output | 0 (terminale) |
| Output | Payload di grafico standardizzato |

Posizionare questo nodo **alla fine** di un workflow di widget della dashboard. Per le relazioni tra entità, il nodo precedente produce un oggetto grafo (vedere [Entity relationships](#entity-relationships-db)). Gli altri grafici basati sui dati usano un array di oggetti riga, ad esempio:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Quando si dispone solo di dati di esempio (senza una fonte reale), produrre queste righe con un nodo **Set** usando `$array(dict(...), dict(...))` — ad esempio `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Non** usare `${...}` né letterali oggetto `{...}` grezzi; Heym costruisce gli oggetti solo con `dict(key=value)`.

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `label` | string | Identificatore del nodo (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` o `hitl` |
| `orientation` | string | `vertical` o `horizontal` (solo grafici a barre) |
| `dataPath` | string | Percorso puntato verso l'array di righe (o l'oggetto grafo per `erDiagram`) nell'output a monte (ad es. `data` o `result.items`). Lasciare vuoto per il rilevamento automatico. |
| `labelField` | string | Chiave di riga usata come etichetta di categoria (pie/bar/line) |
| `valueField` | string | Chiave di riga usata come valore numerico (pie/bar/line/numeric/gauge) |
| `series` | array | Definizione opzionale multi-serie `[{ "name": "Sent", "field": "sent" }]` per bar/line (sostituisce `valueField`) |
| `columns` | array | Elenco opzionale di colonne per `table` (per impostazione predefinita, le chiavi della prima riga) |
| `statusColumn` | string | Colonna opzionale di `table` visualizzata come [chip di stato](#status-chips) colorati. Deve far parte delle colonne visualizzate. |
| `statusTones` | object | Mappatura opzionale da valore di stato a tonalità (`success`, `attention`, `failure`, `waiting`, `neutral`) per i valori non coperti da quelli predefiniti |
| `linkColumn` | string | Colonna `table` opzionale le cui celle contengono un URL, visualizzata come [pulsante di collegamento](#link-buttons) che la apre in una nuova scheda. Deve far parte delle colonne visualizzate. |
| `linkLabel` | string | Testo opzionale del pulsante di collegamento. Se vuoto, il pulsante mostra solo un'icona di link. |
| `xField` / `yField` | string | Chiavi di riga per gli assi numerici X e Y (scatter) |
| `min` / `max` | number | Intervallo numerico per `gauge` (per impostazione predefinita `0` / `100`) |
| `unit` | string | Unità opzionale mostrata accanto a un valore `numeric` o `gauge` |
| `text` | string | Messaggio markdown statico per il tipo di grafico `text` (nessuna espressione). Lasciare vuoto e impostare `valueField` per mostrare un messaggio dinamico dai dati a monte. |
| `html` | string | Modello HTML per il tipo di grafico `html`. Le espressioni `$nodeLabel.field` vengono compilate come nel [mapper di output HTML](./html-output-mapper-node.md). Lasciare vuoto e impostare `valueField` per mostrare HTML prodotto a monte. |
| `title` | string | Titolo del grafico opzionale |
| `hitlWorkflowId` | string | Solo `hitl`. Mostra solo le revisioni di questo workflow. Se vuoto, il widget mostra tutte le revisioni. |
| `hitlNodeId` | string | Solo `hitl`. Limita `hitlWorkflowId` a un passaggio: un Agent con revisione umana, oppure un passaggio Slack di approvazione, pulsanti o modulo. |

### Espressioni nelle impostazioni

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` e `linkLabel` accettano riferimenti `$`, compilati all'esecuzione del widget, proprio come `html`. Ad esempio `"title": "Orders for $page.record"` in una pagina di dettaglio, oppure un `max` di gauge impostato su `$stats.target` da un nodo Set a monte chiamato `stats`, che viene sempre letto come numero. Un testo che non è un riferimento, come `$5` o `$PATH`, resta così com'è.

`text` è l'eccezione: è un messaggio markdown statico che non accetta espressioni, perché le caselle di un widget di testo lo modificano. Per mostrare un messaggio costruito a monte, lasciare `text` vuoto e impostare `valueField`.

## Tipi di grafico

- **bar / line / area / pie** — grafici categorici guidati da `labelField` + `valueField` (o `series` per bar/line/area multi-serie). `area` è un grafico di tendenza riempito.
- **table** — righe grezze visualizzate come tabella scorrevole usando `columns`. Una colonna può essere mostrata come [chip di stato](#status-chips) e le righe possono aprire una [pagina di dettaglio](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — un singolo valore KPI dalla prima riga, con una `unit` opzionale.
- **gauge** — un singolo valore mostrato su un intervallo `min`–`max` (ad es. una percentuale). Usa `valueField`.
- **scatter** — punti X/Y da `xField` e `yField` per grafici di correlazione.
- **proportion** — una singola barra orizzontale divisa in parti con legenda percentuale (ad es. una ripartizione linguistica). Usa `labelField` + `valueField`.
- **barGauge** — un gauge orizzontale per riga con un gradiente rosso→verde e un valore (ad es. spazio libero su disco). Usa `labelField` + `valueField`, con `unit` e `max` opzionali (per impostazione predefinita, il valore di riga più alto).
- **gantt** — pianificazioni delle attività con date, avanzamento e dipendenze; vedere [Pianificazioni Gantt](#gantt-schedules).
- **erDiagram** — entità di database, campi, chiavi e relazioni; vedere [Entity relationships](#entity-relationships-db).
- **text** — un messaggio markdown (ad es. una nota di stato come «Ultima esecuzione alle 19:47»). Inserire il markdown in `text` per un messaggio statico, oppure lasciare `text` vuoto e impostare `valueField` per mostrare una stringa prodotta a monte. Supporta titoli, grassetto/corsivo, [elenchi](../nodes/chart-output-node.md#interactive-task-lists), link e codice in linea.
- **html**: HTML, CSS e JavaScript personalizzati, visualizzati in un riquadro sandbox; vedere [widget HTML](#html-widgets).
- **hitl** — un carosello delle revisioni umane in sospeso. L'intestazione mostra `1/n pending`; la freccia sinistra è disabilitata sulla prima card e quella destra sull'ultima. Il nome del workflow apre quell'esecuzione sul canvas. **Approve**, **Request changes** e **Reject** la risolvono, e l'icona della cronologia accanto al titolo del widget apre quell'esecuzione nella finestra della cronologia sulla stessa pagina. Questo tipo di grafico ignora le righe a monte, quindi il workflow del widget è composto solo dal nodo Output Grafico. Ogni persona che accede vede le revisioni dei workflow di cui è proprietaria. Scegliere un **Workflow** (e **Select agent** quando ci sono più passaggi di revisione) nelle proprietà del nodo o nelle impostazioni del widget per mostrare invece le revisioni di quel workflow, per tutte le persone che possono aprirlo; vedere [widget HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Pianificazioni Gantt

Scegliere **Gantt** (`gantt`) per pianificazioni di progetti e cronologie delle attività. Impostare `dataPath` sull'array delle attività, ad esempio `tasks`. Le righe usano nomi di campo fissi:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` e `end` accettano date o orari ISO. I valori senza fuso orario usano UTC; gli orari con offset vengono convertiti in UTC. `end` deve essere maggiore o uguale a `start`. `progress` è opzionale (0–100, valore predefinito 0); `dependencies` contiene id di attività esistenti. Gli id devono essere univoci. Passare il cursore su un'attività per leggerne le date complete, l'avanzamento e le dipendenze. I grafici grandi scorrono nel widget. Sono accettate al massimo 500 attività.

Per dati di esempio, una mappatura Set chiamata `tasks` può usare `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Collegarla a Chart Output con `chartType: "gantt"` e `dataPath: "tasks"`. Mappare le colonne di origine su questi nomi fissi con un nodo Set; `labelField` e `valueField` non vengono usati.

### Entity relationships (DB)

Scegliere **Entity relationships (DB)** (`erDiagram`) per schemi di database e collegamenti tra entità. Impostare `dataPath` su un **oggetto** grafo, ad esempio `graph`, contenente entrambi gli array:

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

I campi hanno un `name`, un `type` opzionale e una `key` opzionale (`PK`, `FK`, `PK/FK` o vuota). Le relazioni fanno riferimento a id di entità esistenti; i campi opzionali `sourceField` e `targetField` ancorano il collegamento a campi denominati. `cardinality` accetta `one-to-one`, `one-to-many` (predefinito), `many-to-one` o `many-to-many`. Gli id delle entità e i nomi dei campi all'interno di ciascuna entità devono essere univoci. Sono accettate al massimo 100 entità, 100 campi per entità e 500 relazioni.

Con un nodo Set, costruire `graph` usando `$dict(entities=array(dict(...)), relations=array(dict(...)))`; usare `chartType: "erDiagram"` e `dataPath: "graph"`. È una visualizzazione dello schema fornito; non ispeziona automaticamente un database attivo.

Entrambi i tipi compaiono in **Add widget** con un'anteprima e nel selettore del tipo di grafico del nodo sul canvas. Heym Work può proporre questi tipi quando si descrive una pianificazione o uno schema di database, disegnando le attività o le entità proposte prima che si costruisca la pagina.

### Elenchi di attività interattivi

Usare la sintassi degli elenchi di attività Markdown in stile GitHub nel campo statico `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Nella [Dashboard](../tabs/dashboard-tab.md), le caselle vengono visualizzate come controlli cliccabili (compatibili con modalità scura e chiara). Selezionare una casella aggiorna il campo `text` del workflow del widget (in una pagina di dettaglio, l'elenco di controllo di quel record) e persiste dopo l'aggiornamento.

**Modifica in linea:** fare doppio clic sull'etichetta di un'attività per modificarla sul posto. Premere Invio o fare clic altrove per salvare; premere Esc per annullare. Cancellare completamente l'etichetta per rimuovere quell'elemento dall'elenco.

**Link negli elementi delle attività:** quando un'etichetta contiene un link Markdown (`[title](url)`), fare clic sul link apre l'URL senza selezionare la casella. Fare clic altrove sulla riga per alternare lo stato.

**Solo testo statico:** l'interattività richiede la sintassi degli elenchi di attività GFM (`- [ ]` / `- [x]`). I semplici messaggi di stato dinamici, senza elementi di attività, restano di sola lettura. Nella dashboard aperta senza un record, quando il markdown proviene da `valueField`, il primo clic sulla casella lo copia nel campo statico `text` affinché le modifiche persistano.

**In una pagina di dettaglio:** in una dashboard aperta con un record (vedere [Pagine di dettaglio](#detail-pages-pagerecord)), le caselle selezionate e le modifiche vengono salvate solo per quel record. La prima selezione di un record parte da ciò che la sua pagina mostra, comprese le caselle già salvate in `text`; successivamente, il record mostra il proprio elenco di controllo invece del markdown calcolato, sia che provenga da `text` sia da `valueField`. I campi `text` e `valueField` del workflow non cambiano, quindi la dashboard senza record e tutti gli altri record mantengono la loro visualizzazione. Un record che nessuno ha ancora selezionato viene mostrato come prima.

Heym conserva questi elenchi di controllo sul nodo Output Grafico come `recordData`, una voce per record (`{"ACME-1": {"text": "- [x] Call"}}`). Solo le selezioni e le modifiche delle caselle lo scrivono: un salvataggio dal canvas, un affinamento con l'IA, un ripristino o la cronologia delle modifiche conserva il valore memorizzato, e il workflow letto dall'IA lo esclude.

### Elenchi numerati

I widget di testo visualizzano il Markdown **preservando i numeri di riga espliciti**. Anteporre a ogni riga il numero che si desidera mostrare (ad es. `9.`, `8.`, `7.`). Heym non rinumera le righe al posto vostro.

**Perché numeri espliciti:** gli elenchi ordinati Markdown standard (`1.`, `2.`, `3.`) diventano elenchi HTML `<ol>`, che contano solo **verso l'alto** a partire dal primo numero. Un elenco scritto come `9.` / `8.` / `7.` verrebbe mostrato come `9`, `10`, `11` in un tipico renderer Markdown. Anteporre a ogni riga il numero desiderato evita questo problema.

**Elenchi decrescenti (ad es. dal più recente al più vecchio):** costruire il Markdown in un ciclo del workflow e calcolare il numero mostrato per ogni elemento:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Schema tipico:

1. Recuperare o costruire un array di elementi (ad es. HTTP → `body.videos`).
2. Eseguire un [Loop](./loop-node.md) sull'array; all'interno del corpo, usare una [Variable](./variable-node.md) con `.add()` per aggiungere una riga numerata a ogni iterazione.
3. Dopo il ramo **done** del ciclo, usare [Set](./set-node.md) con `join("\n")` sull'array accumulato (o equivalente) per produrre un'unica stringa Markdown.
4. Puntare il `valueField` di **Chart Output** a quella stringa (oppure impostare il `text` statico).

Esempio di espressione di riga all'interno del ciclo (etichetta `processVideos`, elementi con `title` e `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown risultante:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Per un semplice elenco crescente che parte da 1, anteporre a ogni riga (`1.`, `2.`, `3.`) o usare un ciclo con `$loop.index + 1`. Usare [elenchi puntati](#interactive-task-lists) (`- item`) quando non servono numeri.

## Widget HTML

Scegliere **HTML** (`html`) per una card che nessun altro tipo di grafico disegna. Inserire il markup in `html`. Le sue espressioni `$nodeLabel.field` vengono risolte esattamente come in un nodo [mapper di output HTML](./html-output-mapper-node.md), così un modello passa da una pagina a un widget senza modifiche. Per mostrare HTML prodotto a monte, come la risposta di un nodo [LLM](./llm-node.md), lasciare `html` vuoto e impostare `valueField` (con `dataPath` quando le righe sono annidate).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Output dell'azione

L'Output Grafico HTML iniziale ha una connessione **Action** sulla destra. Collegarla al primo passaggio che deve essere eseguito quando una persona interagisce con la card. I nodi Output Grafico raggiunti tramite quel ramo devono usare il tipo HTML e terminare i propri percorsi.

Per una card etichettata `colorChanger`, collegare **Action → Switch**. Collegare il caso `color_change` a **HTTP → Chart Output (HTML)** e il caso `redraw` direttamente al proprio Output Grafico HTML. Nel modello HTML, inviare l'evento dal gestore del clic del pulsante.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` è un testo scelto da voi, fino a 1.024 caratteri. Inserire uno **Switch** subito dopo la connessione Action e usare `$colorChanger.message` per instradare messaggi come `color_change` e `redraw` verso i rispettivi percorsi.
- `data` può essere un oggetto, un array, una stringa, un numero, un booleano o `null`. Leggerlo come `$colorChanger.data`, oppure usare `$colorChanger.data.color` per una proprietà. Chiamare `window.heym.action(null, data)` per inviare solo dati. Il server accetta fino a 64 KiB di dati JSON.
- Il [nodo HTTP](./http-node.md) esegue la richiesta sul server con le credenziali del workflow. Un Output Grafico HTML può mostrare la risposta usando `$request.body` se il nodo HTTP si chiama `request`. I pulsanti nell'HTML restituito inviano eventi alla connessione Action del grafico iniziale. Un ramo che non restituisce alcun HTML lascia la card così com'è.

Nel JSON del workflow, impostare `sourceHandle` sull'arco in uscita dal nodo HTML iniziale.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Il ramo Action si avvia solo con un'azione. L'apertura o l'aggiornamento della dashboard esegue il rendering iniziale. Ogni azione avvia una nuova esecuzione usando l'accesso al workflow del proprietario della dashboard. La risposta dell'azione viene mostrata allo spettatore che l'ha inviata. In una pagina di dettaglio, il ramo riceve anche `$page.record`. Trattare il messaggio e i dati come input dello spettatore.

### Sandbox

La dashboard visualizza l'HTML in un `<iframe sandbox="allow-scripts">` con una propria Content Security Policy. Il contenuto del widget può provenire da dati controllati da qualcun altro, come una riga di tabella, una risposta HTTP o una risposta LLM, quindi il riquadro lo tiene separato dalla persona che guarda la dashboard:

| Funziona | Bloccato |
|-------|---------|
| `<style>`, `<script>` e SVG in linea | Cookie, localStorage e la sessione di Heym: il riquadro ha un'origine opaca |
| Stili, script, immagini e font tramite URL `https:` e `data:` | `fetch`, XHR, WebSocket, EventSource e beacon |
| Link, che si aprono in una nuova scheda (solo URL http(s) e percorsi interni a Heym) | Moduli, popup, finestre di dialogo, download e navigazione nella scheda di Heym |
| Animazioni e timer | Riquadri annidati, worker, plugin e `<base>` |

Il riquadro ottiene i valori iniziali tramite espressioni come `$stats.open`. Un [ramo Action](#action-output) può fornire HTML aggiornato dopo un'interazione nella dashboard di Heym. Il riquadro segue il tema chiaro o scuro della dashboard tramite `color-scheme`, ha uno sfondo trasparente e scorre quando il contenuto è più alto del widget. Le stesse regole di sandbox si applicano nelle pagine [Heym Work](../reference/heym-work.md).

## Chip di stato

Una `table` può mostrare una colonna come chip colorati. Impostare **Status column** nelle proprietà del nodo (o `statusColumn` nel DSL) sul nome di una colonna. Ogni valore riceve una delle cinque tonalità, e i termini comuni la ricevono senza configurazione:

| Tonalità | Parole predefinite |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | tutto il resto |

La corrispondenza ignora maiuscole/minuscole, `_` e `-`, quindi `IN_PROGRESS` e `in-progress` producono entrambi `waiting`. Aggiungere **Status tones** per altri valori; una voce sostituisce il valore predefinito per quello stato:

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

Il server risolve ogni valore nella sua tonalità, così Heym e Heym Work mostrano gli stessi colori.

## Pulsanti di collegamento

Una `table` può trasformare una colonna in pulsanti che aprono un link. Impostare **Link column** nelle proprietà del nodo (o `linkColumn` nel DSL) su una colonna le cui celle contengono un URL, e facoltativamente **Link button text** (`linkLabel`). Ogni cella diventa un pulsante che apre il suo URL in una nuova scheda. Senza testo del pulsante, il pulsante mostra solo un'icona di link:

| Valore della cella | Apre |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Un altro sito, in una nuova scheda |
| `/dashboards` | Una pagina di Heym, in una nuova scheda |

Solo gli indirizzi `http://` e `https://` e i percorsi che iniziano con una singola `/` diventano pulsanti. Qualsiasi altro valore, come `javascript:` o `//host`, resta testo normale, e una cella vuota non mostra nulla.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

Il pulsante funziona accanto a un [link di riga](../tabs/dashboard-tab.md#detail-pages): un clic sul pulsante apre il suo link in una nuova scheda, e un clic altrove sulla riga apre sempre la pagina di dettaglio.

## Pagine di dettaglio: `$page.record`

Una dashboard aperta con `?record=<value>` esegue ogni workflow di widget con quel valore in `$page.record`. Un link di riga di una tabella apre una pagina di questo tipo; vedere [Pagine di dettaglio](../tabs/dashboard-tab.md#detail-pages). In una dashboard aperta senza record, e nella finestra delle espressioni, `$page.record` è null. Un nodo chiamato `page` ha la precedenza su quel valore.

Usarlo per recuperare il record esatto della pagina, ad esempio in un nodo [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` è il valore della riga stessa su cui si è fatto clic, come `V-1002`, non un oggetto contenente campi. Per trovare quel record in un [DataTable](./datatable-node.md), filtrare la sua colonna dei record per quel valore: operazione `find` con il filtro `{"vendor_id": "$page.record"}`. Un percorso come `$page.record.id` non risolve nulla, quindi un widget generato o affinato dall'IA rimuove quei sottocampi e legge direttamente `$page.record`.

Il valore proviene da un URL che chiunque può modificare. La dashboard accetta solo valori conformi al formato del record (lettere, cifre, `-`, `_` e `.` per impostazione predefinita), ma trattarlo comunque come input non attendibile: passarlo dove il nodo esegue l'escape dei valori, come un parametro di query HTTP o un valore di filtro [DataTable](./datatable-node.md) o ClickHouse, e non costruire mai testo di query concatenando stringhe. I widget vengono sempre eseguiti come il proprietario della dashboard, indipendentemente da chi apre la pagina.

## Come vengono risolti i dati

1. Se `dataPath` è impostato, il nodo segue quel percorso puntato nell'output a monte.
2. Altrimenti, cerca un array: un elenco di primo livello, un array `data`, o il primo campo di tipo elenco.
3. Le righe che provengono direttamente da un nodo [Data Table](./datatable-node.md) (`{id, data, created_at}`) vengono lette con le loro colonne al primo livello accanto a `id`, quindi `labelField`, `valueField` e `columns` puntano direttamente alle colonne della tabella.
4. Per `table`, ogni riga diventa una riga di tabella usando `columns` (o le chiavi della prima riga). Con `statusColumn`, il payload trasporta anche la tonalità di ogni valore di quella colonna, e con `linkColumn` trasporta la colonna del link e il testo del pulsante.
5. Per `numeric` e `gauge`, il valore proviene da `valueField` sulla prima riga (o dal primo campo numerico).
6. Per `scatter`, ogni riga diventa un punto `[xField, yField]`.
7. Per `text`, il messaggio viene estratto da `valueField` sulla prima riga quando è impostato, altrimenti dalla configurazione statica `text` (o, in mancanza, dal primo campo di tipo stringa della prima riga).
8. Per `html`, il markup è il modello `html` quando è impostato, altrimenti `valueField` sulla prima riga. A differenza di `text`, non ricorre mai a un altro campo di tipo stringa.

## Esempio

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (valore singolo rispetto a un intervallo):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (punti X/Y):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proportion (una barra segmentata per parte + legenda percentuale):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (tendenza multi-serie riempita):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (gauge a gradiente per riga con valori):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (un messaggio markdown statico — non richiede righe a monte):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (dinamico — la stringa del messaggio è prodotta a monte e recuperata tramite `valueField`):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (una card personalizzata; i valori provengono da espressioni a monte):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Esempi di prompt IA

Quando si genera un widget con l'**IA**, prompt come questi corrispondono direttamente a ciascun tipo:

- **Bar** — «Mostra i ricavi mensili degli ultimi 6 mesi come grafico a barre verticali con dati di esempio.»
- **Line** — «Traccia gli utenti attivi giornalieri degli ultimi 14 giorni come grafico a linee.»
- **Area** — «Mostra l'utilizzo di memoria e CPU delle ultime 24 ore come grafico ad area con due serie. Usa dati di esempio.»
- **Pie** — «Suddividi lo stato di esecuzione (successo, errore, annullato) come grafico a torta.»
- **Table** — «Mostra i 10 workflow principali per numero di esecuzioni come tabella scorrevole con le colonne nome ed esecuzioni. Usa dati di esempio.»
- **Numeric** — «Mostra il totale delle esecuzioni di workflow di oggi come singolo KPI con l'unità 'runs'. Usa dati di esempio.»
- **Gauge** — «Mostra l'utilizzo attuale della CPU come gauge da 0 a 100 per cento.»
- **Scatter** — «Traccia la latenza delle richieste rispetto alla dimensione del payload come grafico a dispersione con dati di esempio.»
- **Proportion** — «Mostra i miei linguaggi più usati come barra di proporzione: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Usa dati di esempio.»
- **Bar gauge** — «Mostra lo spazio libero su disco per volume (sda1–sda7) come bar gauge in GB. Usa dati di esempio.»
- **HTML**: «Aggiungi una card HTML con sfondo sfumato che mostra la prontezza del rilascio all'86 % con una barra di avanzamento e 12 controlli superati su 14. Usa dati di esempio.»
- **Text** — «Aggiungi un widget di testo con un elenco di controllo markdown (un elemento selezionato, due non selezionati), oppure elenca gli ultimi 5 video tutorial in ordine decrescente (da 5. a 1.) con link YouTube — anteponi a ogni riga un numero esplicito (`5. Title`, `4. Title`, …).»

## Correlati

- [Scheda Dashboard](../tabs/dashboard-tab.md) — creare e organizzare i widget
- [Nodo Output](output-node.md) — nodo terminale per i workflow classici
