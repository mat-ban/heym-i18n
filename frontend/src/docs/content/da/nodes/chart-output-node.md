# Chart Output

**Chart Output**-noden er slutnoden i et [dashboard-widget](../tabs/dashboard-tab.md)-workflow. Den tager rækkerne fra de overordnede noder og omdanner dem til en standardiseret chart-payload, som dashboardet renderer.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 0 (terminal) |
| Output | Standardiseret chart-payload |

Placer denne node **sidst** i et dashboard-widgetworkflow. For entitetsrelationer producerer noden før den et graph-objekt (se [Entity relationships](#entity-relationships-db)). Andre datadrevne diagrammer bruger en array af rækkeobjekter, for eksempel:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Når du kun har eksempel-/stikprøvedata (ingen rigtig kilde), producerer du disse rækker med en **Set**-node med `$array(dict(...), dict(...))` – for eksempel `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. Brug **ikke** `${...}` eller bare `{...}`-objektliteraler; Heym bygger kun objekter med `dict(key=value)`.

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `label` | string | Node-identifikator (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` eller `hitl` |
| `orientation` | string | `vertical` eller `horizontal` (kun søjlediagrammer) |
| `dataPath` | string | Punktsti til række-arrayen (eller graph-objektet for `erDiagram`) inde i den overordnede nodes output (f.eks. `data` eller `result.items`). Lad den stå tom for automatisk registrering. |
| `labelField` | string | Rækkenøgle brugt som kategorietiket (pie/bar/line) |
| `valueField` | string | Rækkenøgle brugt som numerisk værdi (pie/bar/line/numeric/gauge) |
| `series` | array | Valgfri definition af flere serier `[{ "name": "Sent", "field": "sent" }]` til bar/line (tilsidesætter `valueField`) |
| `columns` | array | Valgfri kolonneliste til `table` (standard er nøglerne i den første række) |
| `statusColumn` | string | Valgfri `table`-kolonne, der vises som farvede [statuschips](#status-chips). Den skal være en af de viste kolonner. |
| `statusTones` | object | Valgfri mapping fra en statusværdi til en tone (`success`, `attention`, `failure`, `waiting`, `neutral`) for værdier, standardværdierne ikke dækker |
| `linkColumn` | string | Valgfri `table`-kolonne, hvis celler indeholder en URL, vist som en [linkknap](#link-buttons), der åbner den i en ny fane. Den skal være en af de viste kolonner. |
| `linkLabel` | string | Valgfri tekst til linkknappen. Efterladt tom viser knappen kun et linkikon. |
| `xField` / `yField` | string | Rækkenøgler til X- og Y-numeriskakserne (scatter) |
| `min` / `max` | number | Numerisk interval for `gauge` (standard `0` / `100`) |
| `unit` | string | Valgfri enhed vist ved siden af en `numeric`- eller `gauge`-værdi |
| `text` | string | Statisk markdown-besked til diagramtypen `text` (ingen udtryk). Lad den stå tom, og angiv `valueField` for at vise en dynamisk besked hentet fra overordnede data. |
| `html` | string | HTML-skabelon til diagramtypen `html`. `$nodeLabel.field`-udtryk udfyldes som i [HTML output mapper](./html-output-mapper-node.md). Lad den stå tom, og angiv `valueField` for at vise HTML produceret overordnet. |
| `title` | string | Valgfri diagramtitel |
| `hitlWorkflowId` | string | Kun `hitl`. Vis kun gennemgangene i dette workflow. Efterladt tom viser widgetten alle gennemgange. |
| `hitlNodeId` | string | Kun `hitl`. Begræns `hitlWorkflowId` til ét trin: en Agent med menneskelig gennemgang eller et Slack-godkendelses-, knap- eller formulartrin. |

### Udtryk i indstillingerne

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` og `linkLabel` accepterer `$`-referencer, der udfyldes, når widgetten kører, ligesom `html`. For eksempel `"title": "Orders for $page.record"` på en detaljeside eller en gauge-`max` på `$stats.target` fra en overordnet Set-node med navnet `stats`, som stadig læses som et tal. Tekst, der ikke er en reference, som `$5` eller `$PATH`, forbliver som skrevet.

`text` er undtagelsen: det er en statisk markdown-besked og tager ingen udtryk, fordi en tekstwidgets afkrydsningsfelter redigerer den. For at vise en besked bygget overordnet, lad `text` stå tom og angiv `valueField`.

## Diagramtyper

- **bar / line / area / pie** — kategoriske diagrammer drevet af `labelField` + `valueField` (eller `series` til bar/line/area med flere serier). `area` er et udfyldt trenddiagram.
- **table** — rå rækker vist som en rulbar tabel med `columns`. Én kolonne kan vises som [statuschips](#status-chips), og rækker kan åbne en [detaljeside](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — én KPI-værdi fra den første række med en valgfri `unit`.
- **gauge** — én værdi vist mod et `min`–`max`-interval (f.eks. en procentdel). Bruger `valueField`.
- **scatter** — X/Y-punkter fra `xField` og `yField` til korrelationsdiagrammer.
- **proportion** — én vandret bjælke opdelt i andele med en procentlegend (f.eks. en sprogfordeling). Bruger `labelField` + `valueField`.
- **barGauge** — én vandret gauge pr. række med rød→grøn gradient og en værdi (f.eks. ledig diskplads). Bruger `labelField` + `valueField`, valgfri `unit` og `max` (standard er rækkens største værdi).
- **gantt** — opgaveskemaer med datoer, fremdrift og afhængigheder; se [Gantt schedules](#gantt-schedules).
- **erDiagram** — databaseentiteter, felter, nøgler og relationer; se [Entity relationships](#entity-relationships-db).
- **text** — en markdown-besked (f.eks. en statusnote som "Last execution at 19:47"). Sæt markdown i `text` til en statisk besked, eller lad `text` stå tom og angiv `valueField` for at vise en streng produceret overordnet. Understøtter overskrifter, fed/kursiv, [lister](../nodes/chart-output-node.md#interactive-task-lists), links og inline-kode.
- **html**: din egen HTML, CSS og JavaScript, vist i en sandkasse-ramme; se [HTML widgets](#html-widgets).
- **hitl** — en karrusel med dine ventende menneskelige gennemgange. Overskriften viser `1/n pending`; venstre pil er deaktiveret på det første kort og højre pil på det sidste. Workflownavnet åbner den kørsel på canvas. **Approve**, **Request changes** og **Reject** løser den, og historikikonet ved siden af widgettitlen åbner den kørsel i historikdialogen på samme side. Denne diagramtype ignorerer overordnede rækker, så widgetworkflowet er kun Chart Output-noden. Hver logget ind person ser gennemgangene på workflows, de ejer. Vælg et **Workflow** (og **Select agent**, når det har flere gennemgangstrin) i nodens egenskaber eller widgettens Settings for i stedet at vise det workflows gennemgange, til alle, der kan åbne det; se [HITL widgets](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-skemaer

Vælg **Gantt** (`gantt`) til projektskemaer og opgavetidslinjer. Sæt `dataPath` til opgave-arrayen, såsom `tasks`. Rækker bruger faste feltnavne:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` og `end` accepterer ISO-datoer eller datotider. Værdier uden tidszone bruger UTC; tidszoneforskydninger konverteres til UTC. `end` skal være på eller efter `start`. `progress` er valgfri (0–100, standard 0); `dependencies` indeholder eksisterende opgave-id'er. Id'er skal være unikke. Hold musen over en opgave for at læse dens fulde datoer, fremdrift og afhængigheder. Store diagrammer ruller inde i widgetten. Højst 500 opgaver accepteres.

Til eksempeldata kan en Set-mapping med navnet `tasks` bruge `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Forbind den til Chart Output med `chartType: "gantt"` og `dataPath: "tasks"`. Map kildekolonner ind i disse faste navne med en Set-node; `labelField` og `valueField` bruges ikke.

### Entitetsrelationer (DB)

Vælg **Entity relationships (DB)** (`erDiagram`) til databaseskemaer og entitetsforbindelser. Sæt `dataPath` til et graph-**objekt**, såsom `graph`, der indeholder begge arrays:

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

Felter har et `name`, valgfri `type` og valgfri `key` (`PK`, `FK`, `PK/FK` eller tom). Relationer refererer til eksisterende entitets-id'er; valgfri `sourceField` og `targetField` forankrer forbindelsen til navngivne felter. `cardinality` accepterer `one-to-one`, `one-to-many` (standard), `many-to-one` eller `many-to-many`. Entitets-id'er og feltnavne i hver entitet skal være unikke. Højst 100 entiteter, 100 felter pr. entitet og 500 relationer accepteres.

Med en Set-node konstrueres `graph` med `$dict(entities=array(dict(...)), relations=array(dict(...)))`; brug `chartType: "erDiagram"` og `dataPath: "graph"`. Dette er en visualisering af det skema, du angiver; den undersøger ikke automatisk en live database.

Begge typer vises i **Add widget** med en forhåndsvisning og i canvasnodens diagramtypevælger. Heym Work kan foreslå disse typer, når du beskriver et skema eller databaseskema, og tegne de foreslåede opgaver eller entiteter, før du bygger siden.

### Interaktive opgavelister

Brug GitHub-formateret markdown-opgavelistesyntaks i det statiske `text`-felt:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

På [Dashboard](../tabs/dashboard-tab.md) vises afkrydsningsfelter som klikbare kontroller (venlige mod mørk og lys tilstand). Når et afkrydsningsfelt skiftes, opdateres widgetworkflowets `text`-felt (på en detaljeside den posts tjekliste), og det bevares gennem opdateringer.

**Inline-redigering:** dobbeltklik på et opgaveelements etiket for at redigere det på stedet. Tryk Enter eller klik væk for at gemme; tryk Escape for at annullere. Ryd etiketten helt for at fjerne elementet fra listen.

**Links i opgaveelementer:** når en etiket indeholder et markdown-link (`[title](url)`), åbner et klik på linket URL'en uden at skifte afkrydsningsfeltet. Klik et andet sted på rækken for at skifte.

**Kun statisk tekst:** interaktivitet kræver GFM-opgavelistesyntaks (`- [ ]` / `- [x]`). Almindelige dynamiske statusbeskeder uden opgaveelementer forbliver skrivebeskyttede. På dashboardet åbnet uden en post, når markdown kommer fra `valueField`, kopierer det første skift det over i det statiske `text`-felt, så ændringer bevares.

**På en detaljeside:** på et dashboard åbnet med en post (se [Detail pages](#detail-pages-pagerecord)) gemmes flueben og redigeringer kun for den post. Det første flueben på en post tager udgangspunkt i det, dens side viser, inklusive flueben allerede gemt i `text`; derefter viser posten sin egen tjekliste i stedet for den beregnede markdown, uanset om den kom fra `text` eller `valueField`. Workflowets `text` og `valueField` ændres ikke, så dashboardet uden en post og enhver anden post beholder det, de viser. En post, som ingen endnu har sat flueben i, viser det samme som før.

Heym opbevarer disse tjeklister på Chart Output-noden som `recordData`, én post pr. record (`{"ACME-1": {"text": "- [x] Call"}}`). Kun flueben og redigeringer skriver den: en gemning fra canvas, en AI-finjustering, en gendannelse eller Edit History bevarer den gemte værdi, og det workflow, som AI'en læser, udelader den.

### Nummererede lister

Tekstwidgets viser markdown med **eksplicitte linjenumre bevaret**. Sæt det ønskede nummer foran hver linje (f.eks. `9.`, `8.`, `7.`). Heym omnummererer ikke linjerne for dig.

**Hvorfor eksplicitte numre?** Standard markdown-ordnede lister (`1.`, `2.`, `3.`) bliver HTML-`<ol>`-lister, som kun tæller **opad** fra det første nummer. En liste skrevet som `9.` / `8.` / `7.` ville blive vist som `9`, `10`, `11` i en almindelig markdown-renderer. At sætte det tilsigtede nummer foran hver linje undgår det.

**Faldende lister (f.eks. nyeste først):** byg markdownen i et workflow-loop og beregn visningsnummeret pr. element:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Typisk mønster:

1. Hent eller byg en array af elementer (f.eks. HTTP → `body.videos`).
2. [Loop](./loop-node.md) over arrayen; brug inde i kroppen en [Variable](./variable-node.md) med `.add()` til at tilføje én nummereret linje pr. iteration.
3. Efter loopets **done**-gren, [Set](./set-node.md) `join("\n")` på den akkumulerede array (eller tilsvarende) til én markdown-streng.
4. Peg **Chart Output** `valueField` mod den streng (eller angiv statisk `text`).

Eksempel på linjeudtryk inde i loopet (etiket `processVideos`, elementer med `title` og `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Resulterende markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Til en simpel stigende liste, der starter ved 1, sæt et præfiks på hver linje (`1.`, `2.`, `3.`) eller brug et loop med `$loop.index + 1`. Brug [punktlister](#interactive-task-lists) (`- item`), når du ikke har brug for tal.

## HTML-widgets

Vælg **HTML** (`html`) til et kort, som ingen anden diagramtype tegner. Sæt markup i `html`. Dets `$nodeLabel.field`-udtryk opløses præcis som i en [HTML output mapper](./html-output-mapper-node.md)-node, så en skabelon flyttes mellem en side og en widget uændret. For at vise HTML bygget overordnet, såsom et [LLM](./llm-node.md)-nodes svar, lad `html` stå tom og angiv `valueField` (med `dataPath`, når rækkerne er indlejrede).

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

### Action-output

Det indledende HTML Chart Output har én **Action**-forbindelse til højre. Forbind den til det første trin, der skal køre, når nogen interagerer med kortet. Chart Output-noder, der nås via den gren, skal bruge HTML-typen og afslutte deres stier.

For et kort med etiketten `colorChanger` forbindes **Action → Switch**. Forbind `color_change`-sagen til **HTTP → Chart Output (HTML)** og `redraw`-sagen direkte til dens egen HTML Chart Output. I HTML-skabelonen sendes hændelsen fra knappens klikhandler.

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

- `message` er tekst, du vælger, op til 1.024 tegn. Sæt en **Switch** umiddelbart efter Action-forbindelsen, og brug `$colorChanger.message` til at rute meddelelser som `color_change` og `redraw` til deres egne stier.
- `data` kan være et objekt, en array, en streng, et tal, en boolean eller `null`. Læs det som `$colorChanger.data`, eller brug `$colorChanger.data.color` til en egenskab. Kald `window.heym.action(null, data)` for at sende data alene. Serveren accepterer op til 64 KiB JSON-data.
- [HTTP-noden](./http-node.md) udfører anmodningen på serveren med workflowets legitimationsoplysninger. En HTML Chart Output kan vise svaret med `$request.body`, hvis HTTP-noden hedder `request`. Knapper i den returnerede HTML sender hændelser tilbage til det indledende diagrams Action-forbindelse. En gren, der ikke returnerer HTML, efterlader kortet som det var.

I workflow-JSON sættes `sourceHandle` på kanten, der forlader den indledende HTML-node.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action-grenen starter kun ved en handling. Åbning eller opdatering af dashboardet kører den indledende visning. Hver handling starter en ny kørsel med dashboardejerens workflowadgang. Handlingens svar vises til den seer, der sendte det. På en detaljeside får grenen også `$page.record`. Behandl meddelelsen og dataene som seerens input.

### Sandkasse

Dashboardet viser HTML'en i en `<iframe sandbox="allow-scripts">` med sin egen Content Security Policy. Widgetindhold kan komme fra data, som andre kontrollerer, såsom en tabelrække, et HTTP-svar eller et LLM-svar, så rammen holder det væk fra personen, der ser dashboardet:

| Virker | Blokeret |
|-------|---------|
| Inline `<style>`, `<script>` og SVG | Heyms cookies, localStorage og session: rammen har en uigennemsigtig oprindelse |
| Stilarter, scripts, billeder og skrifttyper over `https:`- og `data:`-URL'er | `fetch`, XHR, WebSocket, EventSource og beacons |
| Links, som åbnes i en ny fane (kun http(s)-URL'er og stier inde i Heym) | Formularer, popups, dialoger, downloads og navigation af Heym-fanen |
| Animationer og timere | Indlejrede rammer, workers, plugins og `<base>` |

Rammen får sine startværdier gennem udtryk som `$stats.open`. En [Action-gren](#action-output) kan levere opdateret HTML efter en interaktion på Heym-dashboardet. Rammen følger dashboardets lyse eller mørke tema gennem `color-scheme`, har en gennemsigtig baggrund og ruller, når indholdet er højere end widgetten. De samme sandkasseregler gælder på [Heym Work](../reference/heym-work.md)-sider.

## Statuschips

En `table` kan vise én kolonne som farvede chips. Angiv **Status column** i nodens egenskaber (eller `statusColumn` i DSL'en) til et kolonnenavn. Hver værdi får en af fem toner, og almindelige ord får en uden konfiguration:

| Tone | Standardord |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | alt andet |

Matchning ignorerer store og små bogstaver, `_` og `-`, så `IN_PROGRESS` og `in-progress` er begge `waiting`. Tilføj **Status tones** for andre værdier; en post tilsidesætter standarden for den værdi:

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

Serveren opløser hver værdi til dens tone, så Heym og Heym Work viser de samme farver.

## Linkknapper

En `table` kan omdanne én kolonne til knapper, der åbner et link. Angiv **Link column** i nodens egenskaber (eller `linkColumn` i DSL'en) til en kolonne, hvis celler indeholder en URL, og valgfrit **Link button text** (`linkLabel`). Hver celle bliver en knap, der åbner dens URL i en ny fane. Uden knaptekst viser knappen kun et linkikon:

| Celle værdi | Åbner |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Et andet websted, i en ny fane |
| `/dashboards` | En side inde i Heym, i en ny fane |

Kun `http://`- og `https://`-adresser og stier, der starter med en enkelt `/`, bliver knapper. Enhver anden værdi, såsom `javascript:` eller `//host`, forbliver almindelig tekst, og en tom celle viser intet.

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

Knappen fungerer ved siden af et [rækkelink](../tabs/dashboard-tab.md#detail-pages): klik på knappen åbner dens link i en ny fane, og klik andre steder på rækken åbner stadig detaljesiden.

## Detaljesider: `$page.record`

Et dashboard åbnet med `?record=<value>` kører hvert widgetworkflow med den værdi som `$page.record`. Et tabelrækkelink åbner en sådan side; se [Detail pages](../tabs/dashboard-tab.md#detail-pages). På dashboardet åbnet uden en post og i udtryksdialogen er `$page.record` null. En node med etiketten `page` har forrang foran den.

Brug den til at hente den ene post, som siden handler om, for eksempel i en [HTTP](./http-node.md)-node:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` er den klikkede rækkes værdi selv, såsom `V-1002`, ikke et objekt med felter. For at finde den post i en [DataTable](./datatable-node.md), filtrer dens record-kolonne efter værdien: handlingen `find` med filteret `{"vendor_id": "$page.record"}`. En sti som `$page.record.id` opløses til intet, så en widget, som AI'en bygger eller finjusterer, får disse felter fjernet og læser `$page.record` i stedet.

Værdien kommer fra en URL, som enhver kan redigere. Dashboardet accepterer kun værdier i sit record-format (bogstaver, cifre, `-`, `_` og `.` som standard), men behandl det alligevel som utroværdigt input: send det derhen, hvor noden escap'er værdier, såsom en HTTP-forespørgselsparameter eller en filterværdi for [DataTable](./datatable-node.md) eller ClickHouse, og byg aldrig forespørgselstekst ved at sammenkæde strenge med det. Widgets kører stadig som dashboardejeren, uanset hvem der åbner siden.

## Sådan opløses data

1. Hvis `dataPath` er angivet, følger noden den punktsti ind i den overordnede nodes output.
2. Ellers leder den efter en array: en liste på topniveau, en `data`-array eller det første listeværdifelt.
3. Rækker direkte fra en [Data Table](./datatable-node.md)-node (`{id, data, created_at}`) læses med deres kolonner på topniveau ved siden af `id`, så `labelField`, `valueField` og `columns` navngiver tabellens egne kolonner.
4. For `table` bliver hver række en tabelrække med `columns` (eller den første rækkes nøgler). Med `statusColumn` bærer payloaden også tonen for hver værdi i den kolonne, og med `linkColumn` bærer den linkkolonnen og knapteksten.
5. For `numeric` og `gauge` kommer værdien fra `valueField` på den første række (eller det første numeriske felt).
6. For `scatter` bliver hver række et `[xField, yField]`-punkt.
7. For `text` tages meddelelsen fra `valueField` på den første række, når den er angivet, ellers fra den statiske `text`-konfiguration (ellers det første strengfelt i den første række).
8. For `html` er markup HTML-skabelonen `html`, når den er angivet, ellers `valueField` på den første række. I modsætning til `text` falder den aldrig tilbage på et andet strengfelt.

## Eksempel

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

Gauge (én værdi mod et interval):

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

Scatter (X/Y-punkter):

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

Proportion (én bjælke opdelt efter andel + procentlegend):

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

Area (udfyldt trend med flere serier):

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

Bar gauge (gradientgauge pr. række med værdier):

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

Tekst (en statisk markdown-besked – ingen overordnede rækker kræves):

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

Tekst (dynamisk – meddelelsesstrengen produceres overordnet og hentes via `valueField`):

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

HTML (et tilpasset kort; værdierne kommer fra overordnede udtryk):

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

## Eksempler på AI-prompts

Når du genererer en widget med **AI**, mapper prompts som disse rent til hver type:

- **Bar** — "Vis månedlig omsætning for de sidste 6 måneder som et lodret søjlediagram med eksempeldata."
- **Line** — "Plot daglige aktive brugere over de sidste 14 dage som et linjediagram."
- **Area** — "Vis hukommelses- og CPU-forbrug over de sidste 24 timer som et area-diagram med to serier. Brug eksempeldata."
- **Pie** — "Opdel kørselsstatus (success, error, cancelled) som et cirkeldiagram."
- **Table** — "Vis de 10 øverste workflows efter antal kørsler som en rulbar tabel med kolonnerne name og runs. Brug eksempeldata."
- **Numeric** — "Vis dagens samlede workflowkørsler som ét KPI med enheden 'runs'. Brug eksempeldata."
- **Gauge** — "Vis aktuelt CPU-forbrug som en gauge fra 0 til 100 procent."
- **Scatter** — "Plot anmodningslatens mod payloadstørrelse som et scatter-diagram med eksempeldata."
- **Proportion** — "Vis mine mest brugte sprog som en proportion-bjælke: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Brug eksempeldata."
- **Bar gauge** — "Vis ledig diskplads pr. volumen (sda1 til sda7) som en bar gauge i GB. Brug eksempeldata."
- **HTML**: "Tilføj et HTML-kort med gradientbaggrund, der viser release-beredskab som 86 % med en statuslinje og 12 af 14 beståede kontroller. Brug eksempeldata."
- **Text** — "Tilføj en tekstwidget med en markdown-tjekliste (ét markeret element, to umarkerede), eller list de 5 nyeste undervisningsvideoer i faldende rækkefølge (5. ned til 1.) med YouTube-links – sæt et eksplicit nummer foran hver linje (`5. Title`, `4. Title`, …)."

## Relateret

- [Dashboard-fanen](../tabs/dashboard-tab.md) — byg og arrangér widgets
- [Output-noden](output-node.md) — slutnode til almindelige workflows
