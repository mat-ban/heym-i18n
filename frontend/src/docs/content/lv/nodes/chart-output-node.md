# Chart Output

**Chart Output** mezgls ir [vadības paneļa logrīka](../tabs/dashboard-tab.md) workflow terminālais mezgls. Tas paņem iepriekšējo mezglu ģenerētās rindas un pārvērš tās standartizētā diagrammas payload, ko attēlo vadības panelis.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 0 (terminālis) |
| Izvade | Standartizēts diagrammas payload |

Novietojiet šo mezglu **pēdējo** vadības paneļa logrīka workflow. Entītiju attiecībām mezgls pirms tā ģenerē grafa objektu (skatīt [Entity relationships](#entity-relationships-db)). Citas datu vadītas diagrammas izmanto rindu objektu masīvu, piemēram:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Ja ir pieejami tikai piemēra vai parauga dati (bez reāla avota), ģenerējiet šīs rindas ar **Set** mezglu, izmantojot `$array(dict(...), dict(...))` — piemēram, `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Neizmantojiet** `${...}` vai tukšus `{...}` objektu literāļus; Heym veido objektus tikai ar `dict(key=value)`.

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `label` | string | Mezgla identifikators (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` vai `hitl` |
| `orientation` | string | `vertical` vai `horizontal` (tikai joslu diagrammām) |
| `dataPath` | string | Punktu ceļš uz rindu masīvu (vai grafa objektu `erDiagram` tipam) iepriekšējā mezgla izvadē (piem., `data` vai `result.items`). Atstājiet tukšu, lai noteiktu automātiski. |
| `labelField` | string | Rindas atslēga, ko izmanto kā kategorijas apzīmējumu (pie/bar/line) |
| `valueField` | string | Rindas atslēga, ko izmanto kā skaitlisko vērtību (pie/bar/line/numeric/gauge) |
| `series` | array | Neobligāta vairāku sēriju definīcija `[{ "name": "Sent", "field": "sent" }]` joslu un līniju diagrammām (aizstāj `valueField`) |
| `columns` | array | Neobligāts kolonnu saraksts `table` tipam (pēc noklusējuma pirmās rindas atslēgas) |
| `statusColumn` | string | Neobligāta `table` kolonna, kas tiek attēlota kā krāsaini [statusa žetoni](#status-chips). Tai jābūt vienai no rādītajām kolonnām. |
| `statusTones` | object | Neobligāts kartējums no statusa vērtības uz toni (`success`, `attention`, `failure`, `waiting`, `neutral`) vērtībām, kuras noklusējumi neaptver |
| `linkColumn` | string | Neobligāta `table` kolonna, kuras šūnās ir URL un kas tiek rādīta kā jaunā cilnē atverama [saites poga](#link-buttons). Tai jābūt vienai no rādītajām kolonnām. |
| `linkLabel` | string | Saites pogas neobligāts teksts. Ja lauks ir tukšs, poga rāda tikai saites ikonu. |
| `xField` / `yField` | string | Rindas atslēgas X un Y skaitliskajām asīm (scatter) |
| `min` / `max` | number | Skaitliskais diapazons `gauge` tipam (pēc noklusējuma `0` / `100`) |
| `unit` | string | Neobligāta mērvienība, kas parādīta blakus `numeric` vai `gauge` vērtībai |
| `text` | string | Statisks markdown ziņojums `text` diagrammas tipam (bez izteiksmēm). Atstājiet tukšu un iestatiet `valueField`, lai attēlotu dinamisku ziņojumu, kas iegūts no iepriekšējiem datiem. |
| `html` | string | HTML veidne `html` diagrammas tipam. `$nodeLabel.field` izteiksmes tiek aizpildītas kā [HTML output mapper](./html-output-mapper-node.md) mezglā. Atstājiet tukšu un iestatiet `valueField`, lai rādītu iepriekšējos mezglos ģenerētu HTML. |
| `title` | string | Neobligāts diagrammas virsraksts |
| `hitlWorkflowId` | string | Tikai `hitl`. Rādīt tikai šī workflow pārskatīšanas. Ja lauks ir tukšs, logrīks rāda visas pārskatīšanas. |
| `hitlNodeId` | string | Tikai `hitl`. Sašaurina `hitlWorkflowId` līdz vienam solim: Agent ar cilvēka pārskatīšanu vai Slack apstiprināšanas, pogu vai veidlapas solis. |

### Izteiksmes iestatījumos

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` un `linkLabel` pieņem `$` atsauces, kas tiek aizpildītas, kad logrīks darbojas, tāpat kā `html`. Piemēram, `"title": "Orders for $page.record"` detalizētās informācijas lapā vai mērītāja `max` ar vērtību `$stats.target` no iepriekšējā Set mezgla ar nosaukumu `stats`, kas joprojām tiek nolasīta kā skaitlis. Teksts, kas nav atsauce, piemēram, `$5` vai `$PATH`, paliek tāds, kā rakstīts.

`text` ir izņēmums: tas ir statisks markdown ziņojums un nepieņem izteiksmes, jo teksta logrīka izvēles rūtiņas to rediģē. Lai rādītu iepriekšējos mezglos veidotu ziņojumu, atstājiet `text` tukšu un iestatiet `valueField`.

## Diagrammu tipi

- **bar / line / area / pie** — kategoriju diagrammas, ko nosaka `labelField` + `valueField` (vai `series` vairāku sēriju joslu, līniju un area diagrammām). `area` ir aizpildīta tendenču diagramma.
- **table** — neapstrādātas rindas ritināmā tabulā, izmantojot `columns`. Vienu kolonnu var attēlot kā [statusa žetonus](#status-chips), un rindas var atvērt [detalizētās informācijas lapu](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — viena KPI vērtība no pirmās rindas ar neobligāmu `unit`.
- **gauge** — viena vērtība, kas parādīta pret `min`–`max` diapazonu (piem., procentuālā daļa). Izmanto `valueField`.
- **scatter** — X/Y punkti no `xField` un `yField` korelācijas grafikiem.
- **proportion** — viena horizontāla josla, kas sadalīta daļās ar procentuālo leģendu (piem., valodu sadalījums). Izmanto `labelField` + `valueField`.
- **barGauge** — viens horizontāls mērītājs katrai rindai ar sarkanu→zaļu gradientu un vērtību (piem., brīvā diska vieta). Izmanto `labelField` + `valueField`, neobligāmu `unit` un `max` (pēc noklusējuma lielākā rindas vērtība).
- **gantt** — uzdevumu grafiki ar datumiem, progresu un atkarībām; skatīt [Ganta grafiki](#gantt-schedules).
- **erDiagram** — datubāzes entītijas, lauki, atslēgas un attiecības; skatīt [Entity relationships](#entity-relationships-db).
- **text** — markdown ziņojums (piem., statusa piezīme, piemēram, "Last execution at 19:47"). Ievietojiet markdown `text` laukā statiskam ziņojumam vai atstājiet `text` tukšu un iestatiet `valueField`, lai attēlotu iepriekšējos mezglos ģenerētu virkni. Atbalsta virsrakstus, treknrakstu/slīprakstu, [sarakstus](../nodes/chart-output-node.md#interactive-task-lists), saites un iekļauto kodu.
- **html**: jūsu pašu HTML, CSS un JavaScript, kas attēlots sandbox ietvarā; skatiet [HTML logrīki](#html-widgets).
- **hitl** — karuselis ar jūsu gaidošajām cilvēku pārbaudēm. Galvene rāda `1/n pending`; kreisā bultiņa ir atspējota pirmajā kartītē, bet labā bultiņa — pēdējā. Workflow nosaukums atver šo izpildi kanvā. **Approve**, **Request changes** un **Reject** to atrisina, un vēstures ikona blakus logrīka virsrakstam atver šo izpildi vēstures dialogā tajā pašā lapā. Šis diagrammas tips ignorē iepriekšējās rindas, tāpēc logrīka workflow sastāv tikai no Chart Output mezgla. Katra pierakstījusies persona redz pārbaudes workflow, kas pieder viņai. Mezgla rekvizītos vai logrīka iestatījumos izvēlieties **Workflow** (un **Select agent**, ja tam ir vairāki pārskatīšanas soļi), lai tā vietā tiktu rādītas šī workflow pārskatīšanas visiem, kas to var atvērt; skatiet [HITL logrīki](../tabs/dashboard-tab.md#hitl-widgets).

### Ganta grafiki

Izvēlieties **Gantt** (`gantt`) projektu grafikiem un uzdevumu laika skalām. Iestatiet `dataPath` uz uzdevumu masīvu, piemēram, `tasks`. Rindās tiek izmantoti fiksēti lauku nosaukumi:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` un `end` pieņem ISO datumus vai datuma/laika vērtības. Vērtības bez laika joslas izmanto UTC; laika joslu nobīdes tiek pārveidotas uz UTC. `end` jābūt vienādam ar `start` vai vēlākam. `progress` nav obligāts (0–100, pēc noklusējuma 0); `dependencies` satur esošo uzdevumu ID. ID jābūt unikāliem. Novietojiet kursoru virs uzdevuma, lai skatītu pilnus datumus, progresu un atkarības. Lielas diagrammas ritinās logrīka ietvaros. Tiek pieņemti ne vairāk kā 500 uzdevumi.

Parauga datiem Set kartējums ar nosaukumu `tasks` var izmantot `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Savienojiet to ar Chart Output mezglu, norādot `chartType: "gantt"` un `dataPath: "tasks"`. Kartējiet avota kolonnas šajos fiksētajos nosaukumos, izmantojot Set mezglu; `labelField` un `valueField` netiek izmantoti.

### Entity relationships (DB)

Izvēlieties **Entity relationships (DB)** (`erDiagram`) datubāzu shēmām un entītiju savienojumiem. Iestatiet `dataPath` uz grafa **objektu**, piemēram, `graph`, kas satur abus masīvus:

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

Laukiem ir `name`, neobligāts `type` un neobligāts `key` (`PK`, `FK`, `PK/FK` vai tukšs). Relācijas atsaucas uz esošajiem entītiju ID; neobligātie lauki `sourceField` un `targetField` noenkuro savienojumu pie norādītajiem laukiem. `cardinality` pieņem `one-to-one`, `one-to-many` (noklusējums), `many-to-one` vai `many-to-many`. Entītiju ID un lauku nosaukumiem katrā entītijā jābūt unikāliem. Tiek pieņemtas ne vairāk kā 100 entītijas, 100 lauki katrai entītijai un 500 relācijas.

Ar Set mezglu izveidojiet `graph`, izmantojot `$dict(entities=array(dict(...)), relations=array(dict(...)))`; izmantojiet `chartType: "erDiagram"` un `dataPath: "graph"`. Šī ir jūsu norādītās shēmas vizualizācija; tā automātiski nepārbauda aktīvu datubāzi.

Abi tipi parādās sadaļā **Pievienot logrīku** ar priekšskatījumu un mezgla diagrammas tipa atlasītājā uz audekla. Heym Work var piedāvāt šos tipus, aprakstot grafiku vai datubāzes shēmu, zīmējot ierosināto uzdevumu vai entītiju priekšskatījumus pirms lapas izveides.

### Interaktīvie uzdevumu saraksti

Izmantojiet GitHub formāta markdown uzdevumu saraksta sintaksi statiskajā `text` laukā:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Vadības panelī](../tabs/dashboard-tab.md) izvēles rūtiņas tiek attēlotas kā noklikšķināmas vadīklas (piemērotas tumšajam un gaišajam režīmam). Izvēles rūtiņas pārslēgšana atjaunina logrīka workflow `text` lauku (detalizētās informācijas lapā — attiecīgā ieraksta kontrolsarakstu) un saglabājas pēc atsvaidzināšanas.

**Iekļautā rediģēšana:** veiciet dubultklikšķi uz uzdevuma vienuma apzīmējuma, lai to rediģētu vietā. Nospiediet Enter vai noklikšķiniet citur, lai saglabātu; nospiediet Escape, lai atceltu. Notīriet apzīmējumu pilnībā, lai noņemtu šo vienumu no saraksta.

**Saites uzdevumu vienumos:** ja apzīmējums satur markdown saiti (`[title](url)`), noklikšķinot uz saites, tiek atvērts URL, nepārslēdzot izvēles rūtiņu. Noklikšķiniet citur rindā, lai pārslēgtu.

**Tikai statisks teksts:** interaktivitātei ir nepieciešama GFM uzdevumu saraksta sintakse (`- [ ]` / `- [x]`). Vienkārši dinamiski statusa ziņojumi bez uzdevumu vienumiem paliek tikai lasāmi. Vadības panelī, kas atvērts bez ieraksta, ja markdown nāk no `valueField`, pirmais pārslēgums to nokopē statiskajā `text` laukā, lai izmaiņas saglabātos.

**Detalizētās informācijas lapā:** vadības panelī, kas atvērts ar ierakstu (skatiet [Detalizētās informācijas lapas](#detail-pages-pagerecord)), atzīmes un rediģējumi tiek saglabāti tikai šim ierakstam. Pirmā atzīme ierakstā sākas no tā, ko rāda tā lapa, ieskaitot `text` jau saglabātās atzīmes; pēc tam ieraksts rāda savu kontrolsarakstu aprēķinātā markdown vietā neatkarīgi no tā, vai tas nāca no `text` vai `valueField`. Workflow `text` un `valueField` nemainās, tāpēc vadības panelis bez ieraksta un visi citi ieraksti saglabā savu rādīto. Ieraksts, kuru neviens vēl nav atzīmējis, rāda to pašu, ko iepriekš.

Heym glabā šos kontrolsarakstus Chart Output mezglā kā `recordData`, viens ieraksts katram ierakstam (`{"ACME-1": {"text": "- [x] Call"}}`). To raksta tikai izvēles rūtiņu atzīmes un rediģējumi: saglabāšana no audekla, AI precizēšana, atgriešana vai rediģēšanas vēsture saglabā saglabāto vērtību, un workflow, ko lasa AI, to izlaiž.

### Numurēti saraksti

Teksta logrīki atveido markdown ar **saglabātiem skaidri norādītiem rindu numuriem**. Katras rindas sākumā pievienojiet numuru, kuru vēlaties parādīt (piem., `9.`, `8.`, `7.`). Heym nepārnumurē rindas jūsu vietā.

**Kāpēc skaidri norādīti numuri?** Standarta markdown kārtotie saraksti (`1.`, `2.`, `3.`) kļūst par HTML `<ol>` sarakstiem, kas skaita tikai **uz augšu** no pirmā numura. Saraksts, kas rakstīts kā `9.` / `8.` / `7.`, parastā markdown atveidotājā tiktu parādīts kā `9`, `10`, `11`. Ja katras rindas sākumā tiek pievienots paredzētais numurs, tas tiek novērsts.

**Dilstoši saraksti (piem., jaunākie vispirms):** veidojiet markdown workflow cilpā un aprēķiniet attēlojamo numuru katram elementam:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tipisks modelis:

1. Iegūstiet vai izveidojiet elementu masīvu (piem., HTTP → `body.videos`).
2. [Loop](./loop-node.md) pār masīvu; ķermeņa iekšienē izmantojiet [Variable](./variable-node.md) ar `.add()`, lai katrā iterācijā pievienotu vienu numurētu rindu.
3. Pēc cilpas **done** zara izmantojiet [Set](./set-node.md), lai `join("\n")` uz uzkrātā masīva (vai ekvivalenta) pārvērstu to vienā markdown virknē.
4. Norādiet **Chart Output** `valueField` uz šo virkni (vai iestatiet statisku `text`).

Piemēra rindas izteiksme cilpas iekšienē (apzīmējums `processVideos`, elementi ar `title` un `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Rezultējošais markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Vienkāršam augošam sarakstam, kas sākas ar 1, vai nu pievienojiet katras rindas sākumā numuru (`1.`, `2.`, `3.`), vai izmantojiet cilpu ar `$loop.index + 1`. Izmantojiet [aizzīmju sarakstus](#interactive-task-lists) (`- item`), ja numuri nav nepieciešami.

## HTML logrīki

Izvēlieties **HTML** (`html`) kartītei, kuru neuzzīmē neviens cits diagrammas tips. Ievietojiet iezīmējumu `html` laukā. Tā `$nodeLabel.field` izteiksmes tiek atrisinātas tieši tāpat kā [HTML output mapper](./html-output-mapper-node.md) mezglā, tāpēc veidne pārvietojas starp lapu un logrīku nemainīga. Lai rādītu iepriekšējos mezglos veidotu HTML, piemēram, [LLM](./llm-node.md) mezgla atbildi, atstājiet `html` tukšu un iestatiet `valueField` (ar `dataPath`, ja rindas ir ligzdotas).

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

### Action izvade

Sākotnējam HTML Chart Output mezglam labajā pusē ir viens **Action** savienojums. Savienojiet to ar pirmo soli, kas jāpalaiž, kad kāds mijiedarbojas ar kartīti. Chart Output mezgliem, kas sasniegti pa šo zaru, jāizmanto HTML tips un jābeidz savi ceļi.

Kartītei ar apzīmējumu `colorChanger` savienojiet **Action → Switch**. Savienojiet `color_change` gadījumu ar **HTTP → Chart Output (HTML)** un `redraw` gadījumu tieši ar tā paša HTML Chart Output mezglu. HTML veidnē nosūtiet notikumu no savas pogas click apstrādātāja.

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

- `message` ir jūsu izvēlēts tekst, līdz 1024 rakstzīmēm. Ievietojiet **Switch** tūlīt pēc Action savienojuma un izmantojiet `$colorChanger.message`, lai maršrutētu ziņojumus, piemēram, `color_change` un `redraw`, uz to ceļiem.
- `data` var būt objekts, masīvs, virkne, skaitlis, Būla vērtība vai `null`. Lasiet to kā `$colorChanger.data` vai izmantojiet `$colorChanger.data.color` kādai īpašībai. Izsauciet `window.heym.action(null, data)`, lai nosūtītu tikai datus. Serveris pieņem līdz 64 KiB JSON datu.
- [HTTP mezgls](./http-node.md) izpilda pieprasījumu serverī ar workflow akreditācijas datiem. HTML Chart Output var rādīt atbildi, izmantojot `$request.body`, ja HTTP mezgla nosaukums ir `request`. Atgrieztā HTML pogas sūta notikumus atpakaļ uz sākotnējās diagrammas Action savienojumu. Zars, kas neatgriež HTML, atstāj kartīti kā bija.

Workflow JSON iestatiet `sourceHandle` malai, kas iziet no sākotnējā HTML mezgla.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action zars sākas tikai ar darbību. Vadības paneļa atvēršana vai atsvaidzināšana palaiž sākotnējo attēlojumu. Katra darbība sāk jaunu izpildi, izmantojot vadības paneļa īpašnieka workflow piekļuvi. Darbības atbilde tiek rādīta skatītājam, kas to nosūtīja. Detalizētās informācijas lapā zars saņem arī `$page.record`. Uzskatiet ziņojumu un datus par skatītāja ievadi.

### Sandbox

Vadības panelis rāda HTML `<iframe sandbox="allow-scripts">` ietvarā ar savu Content Security Policy. Logrīka saturs var nākt no datiem, ko kontrolē kāds cits, piemēram, tabulas rinda, HTTP atbilde vai LLM atbilde, tāpēc ietvars tur to prom no personas, kas skatās vadības paneli:

| Darbojas | Bloķēts |
|-------|---------|
| Iekļauts `<style>`, `<script>` un SVG | Heym sīkfaili, localStorage un sesija: ietvaram ir necaurredzama izcelsme |
| Stili, skripti, attēli un fonti caur `https:` un `data:` URL | `fetch`, XHR, WebSocket, EventSource un bākas |
| Saites, kas atveras jaunā cilnē (tikai http(s) URL un ceļi Heym iekšienē) | Veidlapas, uznirstošie logi, dialogi, lejupielādes un navigācija Heym cilnē |
| Animācijas un taimeri | Ligzdoti ietvari, workeri, spraudņi un `<base>` |

Ietvars saņem sākotnējās vērtības ar izteiksmēm, piemēram, `$stats.open`. [Action zars](#action-output) var nodrošināt atjauninātu HTML pēc darbības Heym vadības panelī. Ietvars seko vadības paneļa gaišajai vai tumšajai tēmai caur `color-scheme`, tam ir caurspīdīgs fons, un tas ritinās, kad saturs ir augstāks par logrīku. Tie paši sandbox noteikumi attiecas uz [Heym Work](../reference/heym-work.md) lapām.

## Statusa žetoni

`table` var rādīt vienu kolonnu kā krāsainus žetonus. Mezglā iestatiet īpašību **Status column** (vai `statusColumn` DSL) uz kolonnas nosaukumu. Katra vērtība saņem vienu no pieciem toņiem, un izplatītākie vārdi to saņem automātiski bez konfigurēšanas:

| Tonis | Noklusējuma vārdi |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | jebkas cits |

Atbilstības pārbaude ignorē reģistru, `_` un `-`, tāpēc `IN_PROGRESS` un `in-progress` abi ir `waiting`. Pievienojiet **Status tones** citām vērtībām; ieraksts pārraksta noklusējuma toni attiecīgajai vērtībai:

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

Serveris katru vērtību pārvērš tās tonī, tāpēc Heym un Heym Work rāda vienādas krāsas.

## Saišu pogas

`table` var pārvērst vienu kolonnu pogās, kas atver saiti. Mezgla rekvizītos iestatiet **Link column** (vai `linkColumn` DSL) uz kolonnu, kuras šūnās ir URL, un pēc izvēles **Link button text** (`linkLabel`). Katra šūna kļūst par pogu, kas savu URL atver jaunā cilnē. Bez pogas teksta poga rāda tikai saites ikonu:

| Šūnas vērtība | Atver |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Citu vietni jaunā cilnē |
| `/dashboards` | Lapu Heym iekšienē jaunā cilnē |

Par pogām kļūst tikai `http://` un `https://` adreses un ceļi, kas sākas ar vienu `/`. Jebkura cita vērtība, piemēram, `javascript:` vai `//host`, paliek vienkāršs teksts, un tukša šūna neko nerāda.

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

Poga darbojas līdzās [rindas saitei](../tabs/dashboard-tab.md#detail-pages): noklikšķinot uz pogas, tās saite tiek atvērta jaunā cilnē, bet noklikšķinot jebkur citur rindā, joprojām tiek atvērta detalizētās informācijas lapa.

## Detalizētās informācijas lapas: `$page.record`

Vadības panelis, kas atvērts ar `?record=<value>`, palaiž katru logrīka workflow ar šo vērtību kā `$page.record`. Tabulas rindas saite atver šādu lapu; skatiet [Detalizētās informācijas lapas](../tabs/dashboard-tab.md#detail-pages). Vadības panelī, kas atvērts bez ieraksta, un izteiksmju dialogā `$page.record` ir null. Mezglam ar apzīmējumu `page` ir prioritāte pār to.

Izmantojiet to, lai izgūtu konkrēto ierakstu, par kuru ir šī lapa, piemēram, [HTTP](./http-node.md) mezglā:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` ir pašas noklikšķinātās rindas vērtība, piemēram, `V-1002`, nevis objekts ar laukiem. Lai atrastu šo ierakstu [DataTable](./datatable-node.md), filtrējiet tās ieraksta kolonnu pēc vērtības: darbība `find` ar filtru `{"vendor_id": "$page.record"}`. Ceļš, piemēram, `$page.record.id`, neatgriež neko, tāpēc AI izveidots vai pielāgots logrīks šos laukus atmet un tā vietā nolasa `$page.record`.

Vērtība nāk no URL, kuru ikviens var rediģēt. Vadības panelis pieņem tikai vērtības savā ieraksta formātā (pēc noklusējuma burti, cipari, `-`, `_` un `.`), taču tik un tā izturieties pret to kā pret neuzticamu ievadi: padodiet to vietās, kur mezgls ekranē vērtības, piemēram, kā HTTP vaicājuma parametru vai [DataTable](./datatable-node.md) vai ClickHouse filtra vērtību, un nekad neveidojiet vaicājuma tekstu, savienojot virknes ar to. Logrīki joprojām darbojas vadības paneļa īpašnieka vārdā neatkarīgi no tā, kurš atver lapu.

## Kā dati tiek atrisināti

1. Ja `dataPath` ir iestatīts, mezgls seko šim punktu ceļam iepriekšējā izvadē.
2. Pretējā gadījumā tas meklē masīvu: augstākā līmeņa sarakstu, `data` masīvu vai pirmo lauku ar saraksta vērtību.
3. Rindas tieši no [Data Table](./datatable-node.md) mezgla (`{id, data, created_at}`) tiek nolasītas ar to kolonnām augšējā līmenī blakus `id`, tādējādi `labelField`, `valueField` un `columns` norāda pašas tabulas kolonnas.
4. `table` gadījumā katra rinda kļūst par tabulas rindu, izmantojot `columns` (vai pirmās rindas atslēgas). Ar `statusColumn` payload satur arī katras šīs kolonnas vērtības toni, un ar `linkColumn` tas satur saites kolonnu un pogas tekstu.
5. `numeric` un `gauge` gadījumā vērtība tiek iegūta no `valueField` pirmajā rindā (vai pirmā skaitliskā lauka).
6. `scatter` gadījumā katra rinda kļūst par `[xField, yField]` punktu.
7. `text` gadījumā ziņojums tiek ņemts no `valueField` pirmajā rindā, ja tas ir iestatīts, pretējā gadījumā no statiskās `text` konfigurācijas (citādi no pirmās rindas pirmā virknes lauka).
8. `html` gadījumā iezīmējums ir `html` veidne, ja tā ir iestatīta, pretējā gadījumā `valueField` pirmajā rindā. Atšķirībā no `text` tas nekad neatkāpjas uz citu virknes lauku.

## Piemērs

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

Mērītājs (viena vērtība pret diapazonu):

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

Izkliede (X/Y punkti):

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

Proporcija (viena josla, kas sadalīta pa daļām + procentuālā leģenda):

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

Area (aizpildīta daudzsēriju tendence):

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

Joslu mērītājs (gradienta mērītājs katrai rindai ar vērtībām):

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

Teksts (statisks markdown ziņojums — iepriekšējās rindas nav nepieciešamas):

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

Teksts (dinamisks — ziņojuma virkne tiek izveidota iepriekšējos mezglos un iegūta ar `valueField`):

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

HTML (pielāgota kartīte; vērtības nāk no iepriekšējo mezglu izteiksmēm):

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

## Piemēri AI promptiem

Ģenerējot logrīku ar **AI**, šādi prompti skaidri atbilst katram tipam:

- **Bar** — "Rādi pēdējo 6 mēnešu ikmēneša ieņēmumus kā vertikālu joslu diagrammu ar piemēra datiem."
- **Line** — "Attēlo ikdienas aktīvos lietotājus pēdējo 14 dienu laikā kā līniju diagrammu."
- **Area** — "Rādi atmiņas un CPU lietojumu pēdējo 24 stundu laikā kā area diagrammu ar divām sērijām. Izmanto piemēra datus."
- **Pie** — "Sadalī izpildes statusu (success, error, cancelled) kā riņķa diagrammu."
- **Table** — "Rādi 10 visvairāk izpildītos workflow kā ritināmu tabulu ar kolonnām name un runs. Izmanto piemēra datus."
- **Numeric** — "Rādi šodienas kopējo workflow izpildes skaitu kā vienu KPI ar mērvienību 'runs'. Izmanto piemēra datus."
- **Gauge** — "Rādi pašreizējo CPU lietojumu kā mērītāju no 0 līdz 100 procentiem."
- **Scatter** — "Attēlo pieprasījuma latentumu pret payload lielumu kā izkliedes diagrammu ar piemēra datiem."
- **Proportion** — "Rādi manis visvairāk lietotās valodas kā proporcijas joslu: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Izmanto piemēra datus."
- **Bar gauge** — "Rādi brīvo diska vietu katram sējumam (sda1 līdz sda7) kā joslu mērītāju GB. Izmanto piemēra datus."
- **HTML**: "Pievieno HTML kartīti ar gradienta fonu, kas rāda izlaišanas gatavību 86% apmērā ar progresa joslu un 12 no 14 pārbaudēm izpildītas. Izmanto piemēra datus."
- **Text** — "Pievieno teksta logrīku ar markdown kontrolsarakstu (viens atzīmēts vienums, divi neatzīmēti) vai uzskaiti 5 jaunākos apmācību video dilstošā secībā (5. līdz 1.) ar YouTube saitēm — katras rindas sākumā pievieno skaidri norādītu numuru (`5. Title`, `4. Title`, …)."

## Saistītais

- [Vadības paneļa cilne](../tabs/dashboard-tab.md) — veidojiet un kārtojiet logrīkus
- [Output mezgls](output-node.md) — terminālais mezgls parastiem workflow
