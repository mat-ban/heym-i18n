# Chart Output

De **Chart Output**-node is de terminale node van een workflow van een [dashboardwidget](../tabs/dashboard-tab.md). De node neemt de rijen die door de upstream-nodes zijn geproduceerd en zet deze om in een gestandaardiseerde chart-payload die het dashboard rendert.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | 0 (terminaal) |
| Uitvoer | Gestandaardiseerde chart-payload |

Plaats deze node **als laatste** in een dashboardwidget-workflow. Voor entity relationships produceert de node ervoor een graafobject (zie [Entity relationships](#entity-relationships-db)). Andere gegevensgestuurde grafieken gebruiken een array van rij-objecten, bijvoorbeeld:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Wanneer uitsluitend voorbeeld-/samplegegevens beschikbaar zijn (geen echte bron), produceer deze rijen dan met een **Set**-node met behulp van `$array(dict(...), dict(...))` — bijvoorbeeld `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. Gebruik **geen** `${...}` of kale `{...}` object-literals; Heym bouwt objecten uitsluitend met `dict(key=value)`.

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `label` | string | Node-identificatie (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` of `hitl` |
| `orientation` | string | `vertical` of `horizontal` (alleen voor staafdiagrammen) |
| `dataPath` | string | Dot-pad naar de rijen-array (of graafobject voor `erDiagram`) binnen de upstream-uitvoer (bijv. `data` of `result.items`). Laat leeg voor automatische detectie. |
| `labelField` | string | Rijsleutel die als categorielabel wordt gebruikt (pie/bar/line) |
| `valueField` | string | Rijsleutel die als numerieke waarde wordt gebruikt (pie/bar/line/numeric/gauge) |
| `series` | array | Optionele multi-series-definitie `[{ "name": "Sent", "field": "sent" }]` voor bar/line (overschrijft `valueField`) |
| `columns` | array | Optionele kolomlijst voor `table` (standaard de sleutels van de eerste rij) |
| `statusColumn` | string | Optionele `table`-kolom die wordt weergegeven als gekleurde [statuschips](#status-chips). Dit moet een van de getoonde kolommen zijn. |
| `statusTones` | object | Optionele koppeling van een statuswaarde aan een tint (`success`, `attention`, `failure`, `waiting`, `neutral`) voor waarden die niet onder de standaardwaarden vallen |
| `linkColumn` | string | Optionele `table`-kolom waarvan de cellen een URL bevatten, weergegeven als [linkknop](#link-buttons) die de URL in een nieuw tabblad opent. Moet een van de getoonde kolommen zijn. |
| `linkLabel` | string | Optionele tekst van de linkknop. Als u dit leeg laat, toont de knop alleen een linkpictogram. |
| `xField` / `yField` | string | Rijsleutels voor de X- en Y-numerieke assen (scatter) |
| `min` / `max` | number | Numeriek bereik voor `gauge` (standaard `0` / `100`) |
| `unit` | string | Optionele eenheid die naast een `numeric`- of `gauge`-waarde wordt weergegeven |
| `text` | string | Statisch markdown-bericht voor het `text`-charttype (geen expressies). Laat leeg en stel `valueField` in om een dynamisch bericht te renderen dat uit upstream-gegevens wordt gehaald. |
| `html` | string | HTML-sjabloon voor het `html`-charttype. `$nodeLabel.field`-expressies worden ingevuld zoals in de [HTML output mapper](./html-output-mapper-node.md). Laat leeg en stel `valueField` in om HTML te tonen die upstream is geproduceerd. |
| `title` | string | Optionele charttitel |
| `hitlWorkflowId` | string | Alleen `hitl`. Toont alleen de reviews van deze Workflow. Als u dit leeg laat, toont de widget alle reviews. |
| `hitlNodeId` | string | Alleen `hitl`. Beperkt `hitlWorkflowId` tot één stap: een Agent met menselijke review, of een Slack-goedkeurings-, knoppen- of formulierstap. |

### Expressies in de instellingen

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` en `linkLabel` accepteren `$`-referenties, die worden ingevuld wanneer de widget wordt uitgevoerd, net als bij `html`. Bijvoorbeeld `"title": "Orders for $page.record"` op een detailpagina, of een gauge-`max` van `$stats.target` van een upstream Set-node met de naam `stats`, die nog steeds als getal wordt gelezen. Tekst die geen referentie is, zoals `$5` of `$PATH`, blijft zoals geschreven.

`text` is de uitzondering: het is een statisch markdown-bericht en neemt geen expressies, omdat de selectievakjes van een tekstwidget de tekst rechtstreeks aanpassen. Om een bericht te tonen dat upstream is opgebouwd, laat u `text` leeg en stelt u `valueField` in.

## Charttypen

- **bar / line / area / pie** — categorische charts aangestuurd door `labelField` + `valueField` (of `series` voor multi-series bar/line/area). `area` is een gevulde trendgrafiek.
- **table** — ruwe rijen gerenderd als een scrollbare tabel met behulp van `columns`. Eén kolom kan worden weergegeven als [statuschips](#status-chips) en rijen kunnen een [detailpagina](../tabs/dashboard-tab.md#detail-pages) openen.
- **numeric** — een enkele KPI-waarde uit de eerste rij, met een optionele `unit`.
- **gauge** — een enkele waarde weergegeven tegen een `min`–`max`-bereik (bijv. een percentage). Gebruikt `valueField`.
- **scatter** — X/Y-punten uit `xField` en `yField` voor correlatieplots.
- **proportion** — een enkele horizontale balk opgesplitst in aandelen met een percentagelegenda (bijv. een taalverdeling). Gebruikt `labelField` + `valueField`.
- **barGauge** — één horizontale gauge per rij met een rood→groen verloop en een waarde (bijv. vrije schijfruimte). Gebruikt `labelField` + `valueField`, optionele `unit` en `max` (standaard de grootste rijwaarde).
- **gantt** — taakplanningen met datums, voortgang en afhankelijkheden; zie [Gantt-planningen](#gantt-schedules).
- **erDiagram** — database-entiteiten, velden, sleutels en relaties; zie [Entity relationships](#entity-relationships-db).
- **text** — een markdown-bericht (bijv. een statusnotitie zoals "Last execution at 19:47"). Plaats de markdown in `text` voor een statisch bericht, of laat `text` leeg en stel `valueField` in om een string te renderen die upstream wordt geproduceerd. Ondersteunt koppen, vet/cursief, [lijsten](../nodes/chart-output-node.md#interactive-task-lists), links en inline code.
- **html**: uw eigen HTML, CSS en JavaScript, gerenderd in een sandboxframe; zie [HTML-widgets](#html-widgets).
- **hitl** — een carrousel van uw openstaande human reviews. De kop toont `1/n pending`; de linkpijl is uitgeschakeld op de eerste kaart en de rechterpijl op de laatste. De workflownaam opent die uitvoering op het canvas. **Approve**, **Request changes** en **Reject** lossen deze op, en het geschiedenis-pictogram naast de widgettitel opent die uitvoering in het geschiedenis-dialoogvenster op dezelfde pagina. Dit charttype negeert upstream-rijen, dus de widget-workflow bestaat alleen uit de Chart Output-node. Elke aangemelde persoon ziet de reviews van workflows die hij of zij bezit. Kies een **Workflow** (en **Select agent** als die meerdere reviewstappen heeft) in de eigenschappen van het knooppunt of de instellingen van de widget om in plaats daarvan de reviews van die Workflow te tonen, aan iedereen die de Workflow kan openen; zie [HITL-widgets](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-planningen

Kies **Gantt** (`gantt`) voor projectplanningen en taak-tijdlijnen. Stel `dataPath` in op de task-array, zoals `tasks`. Rijen gebruiken vaste veldnamen:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` en `end` accepteren ISO-datums of datumtijden. Waarden zonder tijdzone gebruiken UTC; tijdzoneverschuivingen worden omgezet naar UTC. `end` moet op of na `start` vallen. `progress` is optioneel (0–100, standaard 0); `dependencies` bevat bestaande taak-id's. Id's moeten uniek zijn. Beweeg over een taak om de volledige datums, voortgang en afhankelijkheden te bekijken. Grote grafieken kunnen binnen de widget scrollen. Maximaal 500 taken worden geaccepteerd.

Voor voorbeeldgegevens kan een Set-toewijzing genaamd `tasks` `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))` gebruiken. Verbind deze met Chart Output via `chartType: "gantt"` en `dataPath: "tasks"`. Wijs bronkolommen toe aan deze vaste namen met een Set-node; `labelField` en `valueField` worden niet gebruikt.

### Entity relationships (DB)

Kies **Entity relationships (DB)** (`erDiagram`) voor databaseschema's en entiteitsverbindingen. Stel `dataPath` in op een graaf-**object**, zoals `graph`, dat beide arrays bevat:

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

Velden hebben een `name`, optioneel `type` en optionele `key` (`PK`, `FK`, `PK/FK` of leeg). Relaties verwijzen naar bestaande entiteits-id's; optionele `sourceField` en `targetField` verankeren de verbinding aan benoemde velden. `cardinality` accepteert `one-to-one`, `one-to-many` (standaard), `many-to-one` of `many-to-many`. Entiteits-id's en veldnamen binnen elke entiteit moeten uniek zijn. Maximaal 100 entiteiten, 100 velden per entiteit en 500 relaties worden geaccepteerd.

Bouw met een Set-node `graph` op met `$dict(entities=array(dict(...)), relations=array(dict(...)))`; gebruik `chartType: "erDiagram"` en `dataPath: "graph"`. Dit is een visualisatie van het aangeleverde schema; er wordt niet automatisch een actieve database geïnspecteerd.

Beide typen verschijnen in **Widget toevoegen** met een voorbeeld en in de grafiektype-kiezer van de canvasnode. Heym Work kan deze typen voorstellen wanneer u een planning of databaseschema beschrijft, waarbij vooraf voorbeelden van de voorgestelde taken of entiteiten worden getekend voordat u de pagina bouwt.

### Interactieve takenlijsten

Gebruik GitHub-flavored markdown-syntaxis voor takenlijsten in het statische `text`-veld:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Op het [Dashboard](../tabs/dashboard-tab.md) worden selectievakjes gerenderd als klikbare bedieningselementen (geschikt voor donkere en lichte modus). Het omzetten van een selectievakje werkt het `text`-veld van de widget-workflow bij (op een detailpagina de checklist van dat record) en blijft behouden na verversen.

**Inline bewerken:** dubbelklik op het label van een taakitem om het ter plaatse te bewerken. Druk op Enter of klik weg om op te slaan; druk op Escape om te annuleren. Maak het label volledig leeg om dat item uit de lijst te verwijderen.

**Links in taakitems:** wanneer een label een markdown-link bevat (`[title](url)`), opent een klik op de link de URL zonder het selectievakje om te zetten. Klik elders op de rij om om te zetten.

**Alleen statische tekst:** interactiviteit vereist GFM-syntaxis voor takenlijsten (`- [ ]` / `- [x]`). Gewone dynamische statusberichten zonder taakitems blijven alleen-lezen. Op het dashboard dat zonder record is geopend, kopieert de eerste omzetting de markdown, wanneer deze uit `valueField` komt, naar het statische `text`-veld zodat wijzigingen behouden blijven.

**Op een detailpagina:** op een dashboard dat met een record is geopend (zie [Detailpagina's](#detail-pages-pagerecord)) worden vinkjes en bewerkingen alleen voor dat record opgeslagen. Het eerste vinkje op een record begint bij wat de pagina toont, inclusief vinkjes die al in `text` zijn opgeslagen; daarna toont het record zijn eigen checklist in plaats van de berekende markdown, of die nu uit `text` of uit `valueField` kwam. Het `text`- en `valueField`-veld van de workflow veranderen niet, dus het dashboard zonder record en elk ander record behouden wat ze tonen. Een record dat nog door niemand is aangevinkt, toont hetzelfde als voorheen.

Heym bewaart deze checklists op de Chart Output-node als `recordData`, één item per record (`{"ACME-1": {"text": "- [x] Call"}}`). Alleen vinkjes en bewerkingen schrijven erin: een opslag vanaf het canvas, een AI-fijnafstelling, een terugdraaiactie of Bewerkingsgeschiedenis behouden de opgeslagen waarde, en de workflow die de AI leest laat deze weg.

### Genummerde lijsten

Text-widgets renderen markdown met **expliciete regelnummers behouden**. Zet het gewenste nummer als prefix voor elke regel (bijv. `9.`, `8.`, `7.`). Heym hernummert de regels niet voor u.

**Waarom expliciete nummers?** Standaard markdown geordende lijsten (`1.`, `2.`, `3.`) worden HTML `<ol>`-lijsten, die alleen **omhoog** tellen vanaf het eerste nummer. Een lijst geschreven als `9.` / `8.` / `7.` zou in een normale markdown-renderer worden weergegeven als `9`, `10`, `11`. Door elke regel van het beoogde nummer te voorzien, wordt dat voorkomen.

**Aflopende lijsten (bijv. nieuwste eerst):** bouw de markdown in een workflow-lus en bereken het weergavenummer per item:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Typisch patroon:

1. Haal een array van items op of bouw deze op (bijv. HTTP → `body.videos`).
2. [Loop](./loop-node.md) over de array; gebruik binnen de body een [Variable](./variable-node.md) met `.add()` om één genummerde regel per iteratie toe te voegen.
3. Na de **done**-branch van de lus, [Set](./set-node.md) `join("\n")` op de verzamelde array (of equivalent) naar één markdown-string.
4. Richt **Chart Output** `valueField` op die string (of stel statische `text` in).

Voorbeeld van een regel-expressie binnen de lus (label `processVideos`, items met `title` en `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Resulterende markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Voor een eenvoudige oplopende lijst die bij 1 begint, zet u een prefix voor elke regel (`1.`, `2.`, `3.`) of gebruikt u een lus met `$loop.index + 1`. Gebruik [bullet lists](#interactive-task-lists) (`- item`) wanneer u geen nummers nodig hebt.

## HTML-widgets

Kies **HTML** (`html`) voor een kaart die geen enkel ander charttype tekent. Plaats de markup in `html`. De `$nodeLabel.field`-expressies ervan worden precies zo geresolveerd als in een [HTML output mapper](./html-output-mapper-node.md)-node, zodat een sjabloon ongewijzigd tussen een pagina en een widget kan worden verplaatst. Om HTML te tonen die upstream is gebouwd, zoals het antwoord van een [LLM](./llm-node.md)-node, laat u `html` leeg en stelt u `valueField` in (met `dataPath` wanneer de rijen genest zijn).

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

### Action output

De initiële HTML Chart Output heeft één **Action**-verbinding aan de rechterkant. Verbind deze met de eerste stap die moet worden uitgevoerd wanneer iemand met de kaart interactie heeft. Chart Output-nodes die via die branch worden bereikt, moeten het HTML-type gebruiken en hun paden beëindigen.

Voor een kaart met het label `colorChanger` verbindt u **Action → Switch**. Verbind de case `color_change` met **HTTP → Chart Output (HTML)** en de case `redraw` rechtstreeks met zijn eigen HTML Chart Output. Verstuur in het HTML-sjabloon de gebeurtenis vanuit de click-handler van uw knop.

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

- `message` is tekst die u zelf kiest, maximaal 1.024 tekens. Plaats direct na de Action-verbinding een **Switch** en gebruik `$colorChanger.message` om berichten zoals `color_change` en `redraw` naar hun eigen paden te routeren.
- `data` kan een object, array, string, getal, boolean of `null` zijn. Lees het als `$colorChanger.data`, of gebruik `$colorChanger.data.color` voor een eigenschap. Roep `window.heym.action(null, data)` aan om alleen data te versturen. De server accepteert maximaal 64 KiB aan JSON-data.
- De [HTTP-node](./http-node.md) voert het verzoek op de server uit met de referenties van de workflow. Een HTML Chart Output kan het antwoord tonen met `$request.body` als de HTTP-node `request` heet. Knoppen in de geretourneerde HTML sturen gebeurtenissen terug naar de Action-verbinding van de initiële chart. Een branch die geen HTML retourneert, laat de kaart zoals deze was.

Stel in de workflow-JSON `sourceHandle` in op de rand die de initiële HTML-node verlaat.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

De Action-branch start alleen bij een actie. Het openen of verversen van het dashboard voert de initiële render uit. Elke actie start een nieuwe uitvoering met de workflowtoegang van de dashboardeigenaar. Het actieantwoord wordt getoond aan de kijker die het heeft verstuurd. Op een detailpagina krijgt de branch ook `$page.record`. Behandel het bericht en de data als invoer van de kijker.

### Sandbox

Het dashboard toont de HTML in een `<iframe sandbox="allow-scripts">` met een eigen Content Security Policy. Widgetinhoud kan afkomstig zijn van gegevens die iemand anders beheert, zoals een tabelrij, een HTTP-antwoord of een LLM-antwoord, dus houdt het frame deze weg van de persoon die het dashboard bekijkt:

| Werkt | Geblokkeerd |
|-------|---------|
| Inline `<style>`, `<script>` en SVG | De cookies, localStorage en sessie van Heym: het frame heeft een opaque origin |
| Stijlen, scripts, afbeeldingen en lettertypen via `https:`- en `data:`-URL's | `fetch`, XHR, WebSocket, EventSource en beacons |
| Links, die in een nieuw tabblad openen (alleen http(s)-URL's en paden binnen Heym) | Formulieren, pop-ups, dialogen, downloads en navigatie van het Heym-tabblad |
| Animaties en timers | Geneste frames, workers, plugins en `<base>` |

Het frame krijgt zijn initiële waarden via expressies zoals `$stats.open`. Een [Action-branch](#action-output) kan na een interactie op het Heym-dashboard bijgewerkte HTML leveren. Het frame volgt het lichte of donkere thema van het dashboard via `color-scheme`, heeft een transparante achtergrond en scrolt wanneer de inhoud hoger is dan de widget. Dezelfde sandboxregels gelden op [Heym Work](../reference/heym-work.md)-pagina's.

## Statuschips

Een `table` kan één kolom als gekleurde chips tonen. Stel **Status column** in de eigenschappen van de node (of `statusColumn` in de DSL) in op een kolomnaam. Elke waarde krijgt een van de vijf tinten, en veelvoorkomende woorden krijgen er automatisch een zonder configuratie:

| Tint | Standaardwoorden |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | al het overige |

Het vergelijken negeert hoofdletters/kleine letters, `_` en `-`, zodat `IN_PROGRESS` en `in-progress` beide `waiting` zijn. Voeg **Status tones** toe voor andere waarden; een item overschrijft de standaardwaarde voor die waarde:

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

De server zet elke waarde om naar de bijbehorende tint, zodat Heym en Heym Work dezelfde kleuren tonen.

## Linkknoppen

Een `table` kan één kolom omzetten in knoppen die een link openen. Stel **Link column** in de eigenschappen van het knooppunt (of `linkColumn` in de DSL) in op een kolom waarvan de cellen een URL bevatten, en eventueel **Link button text** (`linkLabel`). Elke cel wordt een knop die de URL in een nieuw tabblad opent. Zonder knoptekst toont de knop alleen een linkpictogram:

| Celwaarde | Opent |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Een andere site, in een nieuw tabblad |
| `/dashboards` | Een pagina binnen Heym, in een nieuw tabblad |

Alleen `http://`- en `https://`-adressen en paden die met één enkele `/` beginnen, worden knoppen. Elke andere waarde, zoals `javascript:` of `//host`, blijft gewone tekst, en een lege cel toont niets.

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

De knop werkt naast een [rijlink](../tabs/dashboard-tab.md#detail-pages): klikken op de knop opent de link in een nieuw tabblad, en klikken ergens anders op de rij opent nog steeds de detailpagina.

## Detailpagina's: `$page.record`

Een dashboard dat wordt geopend met `?record=<value>` voert elke widget-Workflow uit met die waarde als `$page.record`. Een rijlink in een tabel opent zo'n pagina; zie [Detailpagina's](../tabs/dashboard-tab.md#detail-pages). Op een dashboard dat zonder record is geopend en in het expressiedialoogvenster is `$page.record` gelijk aan null. Een node met het label `page` heeft voorrang.

Gebruik dit om het specifieke record op te halen waar de pagina over gaat, bijvoorbeeld in een [HTTP](./http-node.md)-node:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` is de waarde van de aangeklikte rij zelf, zoals `V-1002`, en geen object met velden. Om dat record in een [DataTable](./datatable-node.md) te vinden, filtert u de recordkolom op die waarde: bewerking `find` met het filter `{"vendor_id": "$page.record"}`. Een pad zoals `$page.record.id` levert niets op, dus een widget die door AI wordt gebouwd of verfijnd laat zulke velden vallen en leest in plaats daarvan `$page.record`.

De waarde komt uit een URL die iedereen kan aanpassen. Het dashboard accepteert alleen waarden in het ingestelde recordformaat (standaard letters, cijfers, `-`, `_` en `.`), maar behandel deze desondanks als onvertrouwde invoer: geef de waarde door op plekken waar de node waarden escapet, zoals een HTTP-queryparameter of een filterwaarde voor [DataTable](./datatable-node.md) of ClickHouse, en bouw nooit querytekst op door strings ermee samen te voegen. Widgets worden altijd uitgevoerd als de eigenaar van het dashboard, ongeacht wie de pagina opent.

## Hoe gegevens worden geresolveerd

1. Als `dataPath` is ingesteld, volgt de node dat dot-pad in de upstream-uitvoer.
2. Anders wordt er gezocht naar een array: een top-level lijst, een `data`-array, of het eerste veld met een lijstwaarde.
3. Rijen die rechtstreeks afkomstig zijn van een [Data Table](./datatable-node.md)-node (`{id, data, created_at}`) worden gelezen met hun kolommen op het hoogste niveau naast `id`, zodat `labelField`, `valueField` en `columns` direct naar de eigen kolommen van de tabel verwijzen.
4. Voor `table` wordt elke rij een tabelrij met behulp van `columns` (of de keys van de eerste rij). Met `statusColumn` bevat de Payload ook de tint van elke waarde in die kolom, en met `linkColumn` bevat deze de linkkolom en de knoptekst.
5. Voor `numeric` en `gauge` komt de waarde uit `valueField` op de eerste rij (of het eerste numerieke veld).
6. Voor `scatter` wordt elke rij een `[xField, yField]`-punt.
7. Voor `text` wordt het bericht overgenomen uit `valueField` op de eerste rij indien ingesteld, anders uit de statische `text`-configuratie (anders het eerste stringveld van de eerste rij).
8. Voor `html` is de markup het `html`-sjabloon wanneer dit is ingesteld, anders `valueField` op de eerste rij. Anders dan bij `text` valt de node nooit terug op een ander stringveld.

## Voorbeeld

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

Gauge (één waarde versus een bereik):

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

Scatter (X/Y-punten):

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

Proportie (één balk opgesplitst naar aandeel + percentagelegenda):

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

Area (gevulde multi-serie trend):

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

Bar gauge (gradient-gauge per rij met waarden):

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

Text (een statisch markdown-bericht — geen upstream-rijen vereist):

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

Text (dynamisch — de berichtstring wordt upstream geproduceerd en opgehaald via `valueField`):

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

HTML (een aangepaste kaart; de waarden komen uit upstream-expressies):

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

## Voorbeeld AI-prompts

Bij het genereren van een widget met **AI** sluiten prompts zoals deze naadloos aan op elk type:

- **Bar** — "Toon de maandelijkse omzet voor de laatste 6 maanden als een verticale staafdiagram met voorbeeldgegevens."
- **Line** — "Plot dagelijkse actieve gebruikers over de laatste 14 dagen als een lijndiagram."
- **Area** — "Toon geheugen- en CPU-gebruik over de laatste 24 uur als een vlakdiagram met twee reeksen. Gebruik voorbeeldgegevens."
- **Pie** — "Splits de uitvoeringsstatus (geslaagd, fout, geannuleerd) uit als een cirkeldiagram."
- **Table** — "Toon de top 10 workflows op basis van uitvoeringsaantal als een scrollbare tabel met kolommen voor naam en uitvoeringen. Gebruik voorbeeldgegevens."
- **Numeric** — "Toon het totale aantal workflow-uitvoeringen van vandaag als één KPI met eenheid 'runs'. Gebruik voorbeeldgegevens."
- **Gauge** — "Toon het huidige CPU-gebruik als een gauge van 0 tot 100 procent."
- **Scatter** — "Plot de aanvraaglatentie tegenover de payload-grootte als een spreidingsdiagram met voorbeeldgegevens."
- **Proportion** — "Toon mijn meest gebruikte talen als een proportiebalk: Kotlin 49,64%, JavaScript 23,73%, TypeScript 11,64%, Java 8,92%, Python 6,06%. Gebruik voorbeeldgegevens."
- **Bar gauge** — "Toon de vrije schijfruimte per volume (sda1 tot sda7) als een staafgauge in GB. Gebruik voorbeeldgegevens."
- **HTML**: "Voeg een HTML-kaart toe met een verloopachtergrond die de releasegereedheid toont als 86% met een voortgangsbalk en 12 van 14 geslaagde controles. Gebruik voorbeeldgegevens."
- **Text** — "Voeg een tekstwidget toe met een markdown-checklist (één aangevinkt item, twee niet-aangevinkte), of vermeld de 5 nieuwste tutorialvideo's in aflopende volgorde (5. tot 1.) met YouTube-links — zet een expliciet nummer voor elke regel (`5. Title`, `4. Title`, …)."

## Gerelateerd

- [Dashboard-tab](../tabs/dashboard-tab.md) — bouw en rangschik widgets
- [Output-node](output-node.md) — eind-node voor reguliere workflows
