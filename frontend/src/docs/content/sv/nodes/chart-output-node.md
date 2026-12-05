# Chart Output

**Chart Output**-noden är slutnoden i ett workflow för en [Dashboard-widget](../tabs/dashboard-tab.md). Den tar raderna som de överordnade noderna producerar och omvandlar dem till en standardiserad diagrampayload som Dashboard renderar.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Ingångar | 1 |
| Utgångar | 0 (terminal) |
| Utdata | Standardiserad diagrampayload |

Placera noden **sist** i ett Dashboard-widgetworkflow. För entitetsrelationer producerar noden före den ett graph-objekt (se [Entity relationships](#entity-relationships-db)). Andra datadrivna diagram använder en array av radobjekt, till exempel:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

När du bara har exempel-/provdata (ingen riktig källa) producerar du dessa rader med en **Set**-nod med `$array(dict(...), dict(...))` – till exempel `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. Använd **inte** `${...}` eller nakna `{...}`-objektliteraler; Heym bygger objekt endast med `dict(key=value)`.

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `label` | string | Nodidentifierare (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` eller `hitl` |
| `orientation` | string | `vertical` eller `horizontal` (endast stapeldiagram) |
| `dataPath` | string | Punktväg till radarrayen (eller graph-objektet för `erDiagram`) inuti den överordnade nodens utdata (t.ex. `data` eller `result.items`). Lämna tomt för automatisk identifiering. |
| `labelField` | string | Radnyckel som används som kategorietikett (pie/bar/line) |
| `valueField` | string | Radnyckel som används som numeriskt värde (pie/bar/line/numeric/gauge) |
| `series` | array | Valfri definition för flera serier `[{ "name": "Sent", "field": "sent" }]` för bar/line (åsidosätter `valueField`) |
| `columns` | array | Valfri kolumnlista för `table` (standard: nycklarna i första raden) |
| `statusColumn` | string | Valfri `table`-kolumn som renderas som färgade [statuschips](#status-chips). Den måste vara en av de visade kolumnerna. |
| `statusTones` | object | Valfri mappning från ett statusvärde till en ton (`success`, `attention`, `failure`, `waiting`, `neutral`) för värden som standardvärdena inte täcker |
| `linkColumn` | string | Valfri `table`-kolumn vars celler innehåller en URL, visad som en [länkknapp](#link-buttons) som öppnar den i en ny flik. Den måste vara en av de visade kolumnerna. |
| `linkLabel` | string | Valfri text för länkknappen. Om den lämnas tom visar knappen bara en länkikon. |
| `xField` / `yField` | string | Radnycklar för de numeriska X- och Y-axlarna (scatter) |
| `min` / `max` | number | Numeriskt intervall för `gauge` (standard `0` / `100`) |
| `unit` | string | Valfri enhet som visas bredvid ett `numeric`- eller `gauge`-värde |
| `text` | string | Statiskt markdown-meddelande för diagramtypen `text` (inga uttryck). Lämna tomt och ange `valueField` för att rendera ett dynamiskt meddelande som hämtas från överordnad data. |
| `html` | string | HTML-mall för diagramtypen `html`. `$nodeLabel.field`-uttryck fylls i som i [HTML output mapper](./html-output-mapper-node.md). Lämna tomt och ange `valueField` för att visa HTML som producerats överordnat. |
| `title` | string | Valfri diagramtitel |
| `hitlWorkflowId` | string | Endast `hitl`. Visa endast granskningarna i detta workflow. Lämnat tomt visar widgeten alla granskningar. |
| `hitlNodeId` | string | Endast `hitl`. Begränsa `hitlWorkflowId` till ett steg: en Agent med mänsklig granskning, eller ett Slack-godkännande-, knapp- eller formulärsteg. |

### Uttryck i inställningarna

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` och `linkLabel` accepterar `$`-referenser, som fylls i när widgeten körs, precis som `html`. Till exempel `"title": "Orders for $page.record"` på en detaljsida, eller en `max` för en gauge på `$stats.target` från en överordnad Set-nod med namnet `stats`, som fortfarande läses som ett tal. Text som inte är en referens, som `$5` eller `$PATH`, förblir som skriven.

`text` är undantaget: det är ett statiskt markdown-meddelande och tar inga uttryck, eftersom en textwidgets kryssrutor redigerar det. För att visa ett meddelande som byggs överordnat lämnar du `text` tomt och anger `valueField`.

## Diagramtyper

- **bar / line / area / pie** — kategoriska diagram som drivs av `labelField` + `valueField` (eller `series` för bar/line/area med flera serier). `area` är ett fyllt trenddiagram.
- **table** — råa rader renderade som en rullningsbar tabell med `columns`. En kolumn kan renderas som [statuschips](#status-chips), och rader kan öppna en [detaljsida](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — ett enda KPI-värde från första raden, med valfri `unit`.
- **gauge** — ett enda värde visat mot ett intervall `min`–`max` (t.ex. en procentandel). Använder `valueField`.
- **scatter** — X/Y-punkter från `xField` och `yField` för korrelationsdiagram.
- **proportion** — en enda horisontell stapel uppdelad i andelar med en procentlegend (t.ex. en språkfördelning). Använder `labelField` + `valueField`.
- **barGauge** — en horisontell gauge per rad med röd→grön gradient och ett värde (t.ex. ledigt diskutrymme). Använder `labelField` + `valueField`, valfri `unit` och `max` (standard: radens största värde).
- **gantt** — uppgiftsscheman med datum, förlopp och beroenden; se [Gantt schedules](#gantt-schedules).
- **erDiagram** — databasentiteter, fält, nycklar och relationer; se [Entity relationships](#entity-relationships-db).
- **text** — ett markdown-meddelande (t.ex. en statusanteckning som "Last execution at 19:47"). Lägg markdown i `text` för ett statiskt meddelande, eller lämna `text` tomt och ange `valueField` för att rendera en sträng som producerats överordnat. Stöder rubriker, fet/kursiv, [listor](../nodes/chart-output-node.md#interactive-task-lists), länkar och inline-kod.
- **html**: din egen HTML, CSS och JavaScript, renderad i en sandlådad ram; se [HTML widgets](#html-widgets).
- **hitl** — en karusell med dina väntande mänskliga granskningar. Rubriken visar `1/n pending`; vänsterpilen är inaktiverad på första kortet och högerpilen på det sista. Workflownamnet öppnar den körningen på canvasen. **Approve**, **Request changes** och **Reject** löser den, och historikikonen bredvid widgettiteln öppnar den körningen i historikdialogen på samma sida. Denna diagramtyp ignorerar överordnade rader, så widgetworkflowet är bara Chart Output-noden. Varje inloggad person ser granskningarna på workflows de äger. Välj ett **Workflow** (och **Select agent** när det har flera granskningssteg) i nodens egenskaper eller widgetens Settings för att i stället visa det workflowets granskningar, för alla som kan öppna det; se [HITL widgets](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-scheman

Välj **Gantt** (`gantt`) för projektscheman och tidslinjer för uppgifter. Sätt `dataPath` till uppgiftsarrayen, som `tasks`. Rader använder fasta fältnamn:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` och `end` accepterar ISO-datum eller datumtider. Värden utan tidszon använder UTC; tidszonsavvikelser konverteras till UTC. `end` måste vara på eller efter `start`. `progress` är valfritt (0–100, standard 0); `dependencies` innehåller befintliga uppgifts-id:n. Id:n måste vara unika. Hovra över en uppgift för att läsa dess fullständiga datum, förlopp och beroenden. Stora diagram rullar inuti widgeten. Högst 500 uppgifter accepteras.

För exempeldata kan en Set-mappning med namnet `tasks` använda `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Anslut den till Chart Output med `chartType: "gantt"` och `dataPath: "tasks"`. Mappa källkolumner till dessa fasta namn med en Set-nod; `labelField` och `valueField` används inte.

### Entitetsrelationer (DB)

Välj **Entity relationships (DB)** (`erDiagram`) för databasscheman och entitetskopplingar. Sätt `dataPath` till ett graph-**objekt**, som `graph`, som innehåller båda arrayerna:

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

Fält har ett `name`, valfritt `type` och valfritt `key` (`PK`, `FK`, `PK/FK` eller tomt). Relationer refererar befintliga entitets-id:n; valfria `sourceField` och `targetField` förankrar kopplingen till namngivna fält. `cardinality` accepterar `one-to-one`, `one-to-many` (standard), `many-to-one` eller `many-to-many`. Entitets-id:n och fältnamn inom varje entitet måste vara unika. Högst 100 entiteter, 100 fält per entitet och 500 relationer accepteras.

Med en Set-nod konstruerar du `graph` med `$dict(entities=array(dict(...)), relations=array(dict(...)))`; använd `chartType: "erDiagram"` och `dataPath: "graph"`. Detta är en visualisering av schemat du tillhandahåller; den inspekterar inte en live-databas automatiskt.

Båda typerna visas i **Add widget** med en förhandsvisning och i canvasnodens diagramtypsväljare. Heym Work kan föreslå dessa typer när du beskriver ett schema eller databasschema, och ritar de föreslagna uppgifterna eller entiteterna innan du bygger sidan.

### Interaktiva uppgiftslistor

Använd GitHub-formaterad markdown-syntax för uppgiftslistor i det statiska `text`-fältet:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

På [Dashboard](../tabs/dashboard-tab.md) renderas kryssrutor som klickbara kontroller (anpassade för mörkt och ljust läge). Att växla en kryssruta uppdaterar widgetworkflowets `text`-fält (på en detaljsida den postens checklista) och består mellan uppdateringar.

**Inline-redigering:** dubbelklicka på etiketten för ett uppgiftsobjekt för att redigera det på plats. Tryck Enter eller klicka bort för att spara; tryck Escape för att avbryta. Rensa etiketten helt för att ta bort objektet från listan.

**Länkar i uppgiftsobjekt:** när en etikett innehåller en markdown-länk (`[title](url)`) öppnar ett klick på länken URL:en utan att växla kryssrutan. Klicka någon annanstans på raden för att växla.

**Endast statisk text:** interaktivitet kräver GFM-syntax för uppgiftslistor (`- [ ]` / `- [x]`). Vanliga dynamiska statusmeddelanden utan uppgiftsobjekt förblir skrivskyddade. På instrumentpanelen som öppnas utan en post, när markdown kommer från `valueField`, kopierar den första växlingen den till det statiska `text`-fältet så att ändringar består.

**På en detaljsida:** på en instrumentpanel som öppnas med en post (se [Detail pages](#detail-pages-pagerecord)) sparas bockar och redigeringar endast för den posten. Den första bocken på en post utgår från det som dess sida visar, inklusive bockar som redan sparats i `text`; därefter visar posten sin egen checklista i stället för den beräknade markdownen, oavsett om den kom från `text` eller `valueField`. Workflowets `text` och `valueField` ändras inte, så instrumentpanelen utan post och varje annan post behåller det de visar. En post som ingen ännu bockat visar samma som tidigare.

Heym behåller dessa checklistor på Chart Output-noden som `recordData`, en post per record (`{"ACME-1": {"text": "- [x] Call"}}`). Endast kryssrutebockar och redigeringar skriver den: en sparning från canvasen, en AI-finjustering, en återställning eller Edit History behåller det lagrade värdet, och workflowet som AI:n läser utelämnar det.

### Numrerade listor

Textwidgets renderar markdown med **explicita radnummer bevarade**. Prefixa varje rad med numret du vill visa (t.ex. `9.`, `8.`, `7.`). Heym numrerar inte om raderna åt dig.

**Varför explicita nummer?** Standardmarkdowns ordnade listor (`1.`, `2.`, `3.`) blir HTML-`<ol>`-listor, som bara räknar **uppåt** från det första numret. En lista skriven som `9.` / `8.` / `7.` skulle visas som `9`, `10`, `11` i en vanlig markdown-renderare. Att prefixa varje rad med det avsedda numret undviker det.

**Fallande listor (t.ex. nyast först):** bygg markdownen i en workflowloop och beräkna visningsnumret per objekt:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Typiskt mönster:

1. Hämta eller bygg en array av objekt (t.ex. HTTP → `body.videos`).
2. [Loop](./loop-node.md) över arrayen; inuti kroppen använder du en [Variable](./variable-node.md) med `.add()` för att lägga till en numrerad rad per iteration.
3. Efter loopens **done**-gren, [Set](./set-node.md) `join("\n")` på den ackumulerade arrayen (eller motsvarande) till en enda markdown-sträng.
4. Rikta **Chart Output** `valueField` mot den strängen (eller ange statisk `text`).

Exempel på raduttryck inuti loopen (etikett `processVideos`, objekt med `title` och `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Resulterande markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

För en enkel stigande lista som börjar på 1, prefixa varje rad (`1.`, `2.`, `3.`) eller använd en loop med `$loop.index + 1`. Använd [punktlistor](#interactive-task-lists) (`- item`) när du inte behöver nummer.

## HTML-widgets

Välj **HTML** (`html`) för ett kort som ingen annan diagramtyp ritar. Lägg markeringen i `html`. Dess `$nodeLabel.field`-uttryck löses exakt som i en [HTML output mapper](./html-output-mapper-node.md)-nod, så en mall flyttas mellan en sida och en widget oförändrad. För att visa HTML som byggts överordnat, som ett [LLM](./llm-node.md)-nodes svar, lämnar du `html` tomt och anger `valueField` (med `dataPath` när raderna är kapslade).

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

### Åtgärdsutdata

Det initiala HTML Chart Output-et har en **Action**-anslutning till höger. Anslut den till det första steget som ska köras när någon interagerar med kortet. Chart Output-noder som nås via den grenen måste använda HTML-typen och avsluta sina vägar.

För ett kort med etiketten `colorChanger`, koppla **Action → Switch**. Anslut `color_change`-fallet till **HTTP → Chart Output (HTML)** och `redraw`-fallet direkt till dess eget HTML Chart Output. I HTML-mallen skickar du händelsen från knappens klickhanterare.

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

- `message` är text du väljer, upp till 1 024 tecken. Sätt en **Switch** direkt efter Action-anslutningen och använd `$colorChanger.message` för att dirigera meddelanden som `color_change` och `redraw` till deras egna vägar.
- `data` kan vara ett objekt, en array, en sträng, ett tal, en boolean eller `null`. Läs det som `$colorChanger.data`, eller använd `$colorChanger.data.color` för en egenskap. Anropa `window.heym.action(null, data)` för att skicka enbart data. Servern accepterar upp till 64 KiB JSON-data.
- [HTTP-noden](./http-node.md) kör begäran på servern med workflowets autentiseringsuppgifter. Ett HTML Chart Output kan visa svaret med `$request.body` om HTTP-noden heter `request`. Knappar i den returnerade HTML:en skickar händelser tillbaka till det initiala diagrammets Action-anslutning. En gren som inte returnerar någon HTML lämnar kortet som det var.

I workflow-JSON anger du `sourceHandle` på kanten som lämnar den initiala HTML-noden.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action-grenen startar bara vid en åtgärd. Att öppna eller uppdatera instrumentpanelen kör den initiala renderingen. Varje åtgärd startar en ny körning med instrumentpanelens ägares workflowåtkomst. Åtgärdens svar visas för den visare som skickade det. På en detaljsida får grenen också `$page.record`. Behandla meddelandet och data som visarens indata.

### Sandlåda

Instrumentpanelen visar HTML:en i en `<iframe sandbox="allow-scripts">` med en egen Content Security Policy. Widgetinnehåll kan komma från data som någon annan kontrollerar, som en tabellrad, ett HTTP-svar eller ett LLM-svar, så ramen håller det borta från personen som visar instrumentpanelen:

| Fungerar | Blockerat |
|-------|---------|
| Inline `<style>`, `<script>` och SVG | Heyms cookies, localStorage och session: ramen har ett ogenomskinligt ursprung |
| Stilar, skript, bilder och teckensnitt över `https:`- och `data:`-URL:er | `fetch`, XHR, WebSocket, EventSource och beacons |
| Länkar, som öppnas i en ny flik (endast http(s)-URL:er och sökvägar inuti Heym) | Formulär, popup-fönster, dialoger, nedladdningar och navigering av Heym-fliken |
| Animationer och timers | Kapslade ramar, workers, plugins och `<base>` |

Ramen får sina initialvärden genom uttryck som `$stats.open`. En [Action-gren](#action-output) kan leverera uppdaterad HTML efter en interaktion på Heym-instrumentpanelen. Ramen följer instrumentpanelens ljusa eller mörka tema genom `color-scheme`, har en transparent bakgrund och rullar när innehållet är högre än widgeten. Samma sandlåderegler gäller på [Heym Work](../reference/heym-work.md)-sidor.

## Statuschips

En `table` kan visa en kolumn som färgade chips. Ange **Status column** i nodens egenskaper (eller `statusColumn` i DSL:en) till ett kolumnnamn. Varje värde får en av fem toner, och vanliga ord får en utan konfiguration:

| Ton | Standardord |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | allt annat |

Matchningen ignorerar skiftläge, `_` och `-`, så `IN_PROGRESS` och `in-progress` är båda `waiting`. Lägg till **Status tones** för andra värden; en post åsidosätter standarden för det värdet:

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

Servern löser varje värde till dess ton, så Heym och Heym Work visar samma färger.

## Länkknappar

En `table` kan förvandla en kolumn till knappar som öppnar en länk. Ange **Link column** i nodens egenskaper (eller `linkColumn` i DSL:en) till en kolumn vars celler innehåller en URL, och eventuellt **Link button text** (`linkLabel`). Varje cell blir en knapp som öppnar dess URL i en ny flik. Utan knapptext visar knappen bara en länkikon:

| Cellvärde | Öppnar |
|------------|-------|
| `https://jira.example.com/browse/T-1` | En annan webbplats, i en ny flik |
| `/dashboards` | En sida inuti Heym, i en ny flik |

Endast `http://`- och `https://`-adresser och sökvägar som börjar med ett enda `/` blir knappar. Alla andra värden, som `javascript:` eller `//host`, förblir vanlig text, och en tom cell visar ingenting.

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

Knappen fungerar bredvid en [radlänk](../tabs/dashboard-tab.md#detail-pages): att klicka på knappen öppnar dess länk i en ny flik, och att klicka någon annanstans på raden öppnar fortfarande detaljsidan.

## Detaljsidor: `$page.record`

En instrumentpanel som öppnas med `?record=<value>` kör varje widgetworkflow med det värdet som `$page.record`. En tabellradlänk öppnar en sådan sida; se [Detail pages](../tabs/dashboard-tab.md#detail-pages). På instrumentpanelen som öppnas utan en post, och i uttrycksdialogen, är `$page.record` null. En nod med etiketten `page` har företräde framför det.

Använd den för att hämta den enda posten som sidan handlar om, till exempel i en [HTTP](./http-node.md)-nod:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` är det klickade radens värde självt, som `V-1002`, inte ett objekt med fält. För att hitta den posten i en [DataTable](./datatable-node.md), filtrera dess record-kolumn på värdet: åtgärden `find` med filtret `{"vendor_id": "$page.record"}`. En sökväg som `$page.record.id` löses till ingenting, så en widget som AI:n bygger eller finjusterar får dessa fält borttagna och läser `$page.record` i stället.

Värdet kommer från en URL som vem som helst kan redigera. Instrumentpanelen accepterar bara värden i sitt record-format (bokstäver, siffror, `-`, `_` och `.` som standard), men behandla det ändå som otillförlitlig indata: skicka det där noden escap'ar värden, som en HTTP-frågeparameter eller ett filtervärde för [DataTable](./datatable-node.md) eller ClickHouse, och bygg aldrig frågetext genom att sammanfoga strängar med det. Widgets körs fortfarande som instrumentpanelens ägare, vem som än öppnar sidan.

## Hur data löses upp

1. Om `dataPath` är angett följer noden den punktvägen in i den överordnade nodens utdata.
2. Annars letar den efter en array: en lista på toppnivå, en `data`-array eller det första listvärderade fältet.
3. Rader direkt från en [Data Table](./datatable-node.md)-nod (`{id, data, created_at}`) läses med sina kolumner på toppnivå bredvid `id`, så `labelField`, `valueField` och `columns` namnger tabellens egna kolumner.
4. För `table` blir varje rad en tabellrad med `columns` (eller första radens nycklar). Med `statusColumn` bär payloaden också tonen för varje värde i den kolumnen, och med `linkColumn` bär den länkkolumnen och knapptexten.
5. För `numeric` och `gauge` kommer värdet från `valueField` på första raden (eller det första numeriska fältet).
6. För `scatter` blir varje rad en `[xField, yField]`-punkt.
7. För `text` tas meddelandet från `valueField` på första raden när det är angett, annars från den statiska `text`-konfigurationen (annars det första strängfältet i första raden).
8. För `html` är markeringen mallen `html` när den är angiven, annars `valueField` på första raden. Till skillnad från `text` faller den aldrig tillbaka på ett annat strängfält.

## Exempel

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

Gauge (ett enda värde mot ett intervall):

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

Proportion (en stapel uppdelad efter andel + procentlegend):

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

Area (fylld trend med flera serier):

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

Bar gauge (gradientgauge per rad med värden):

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

Text (ett statiskt markdown-meddelande – inga överordnade rader krävs):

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

Text (dynamiskt – meddelandesträngen produceras överordnat och hämtas via `valueField`):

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

HTML (ett anpassat kort; värdena kommer från överordnade uttryck):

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

## Exempel på AI-promptar

När du genererar en widget med **AI** mappar promptar som dessa rent till varje typ:

- **Bar** — "Visa månadsintäkter för de senaste 6 månaderna som ett vertikalt stapeldiagram med exempeldata."
- **Line** — "Rita dagliga aktiva användare under de senaste 14 dagarna som ett linjediagram."
- **Area** — "Visa minnes- och CPU-användning under de senaste 24 timmarna som ett area-diagram med två serier. Använd exempeldata."
- **Pie** — "Bryt ner körningsstatus (success, error, cancelled) som ett cirkeldiagram."
- **Table** — "Visa de 10 främsta workflowen efter antal körningar som en rullningsbar tabell med kolumnerna name och runs. Använd exempeldata."
- **Numeric** — "Visa dagens totala workflowkörningar som ett enda KPI med enheten 'runs'. Använd exempeldata."
- **Gauge** — "Visa aktuell CPU-användning som en gauge från 0 till 100 procent."
- **Scatter** — "Rita begärans latens mot payloadstorlek som ett scatter-diagram med exempeldata."
- **Proportion** — "Visa mina mest använda språk som en proportion-stapel: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Använd exempeldata."
- **Bar gauge** — "Visa ledigt diskutrymme per volym (sda1 till sda7) som en bar gauge i GB. Använd exempeldata."
- **HTML**: "Lägg till ett HTML-kort med gradientbakgrund som visar release-beredskap som 86 % med en förloppsindikator och 12 av 14 godkända kontroller. Använd exempeldata."
- **Text** — "Lägg till en textwidget med en markdown-checklista (ett ikryssat objekt, två okryssade), eller lista de 5 senaste handledningsvideorna i fallande ordning (5. ner till 1.) med YouTube-länkar – prefixa varje rad med ett explicit nummer (`5. Title`, `4. Title`, …)."

## Relaterat

- [Dashboard-fliken](../tabs/dashboard-tab.md) — bygg och arrangera widgets
- [Output-noden](output-node.md) — slutnod för vanliga workflows
