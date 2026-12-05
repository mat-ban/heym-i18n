# Chart Output

**Chart Output** node on [armatuurlaud-vidina](../tabs/dashboard-tab.md) workflow' terminalne node. See võtab ülesvoolu node'ide toodetud read ja muudab need standardiseeritud diagrammi payload'iks, mille armatuurlaud renderdab.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 1 |
| Väljundid | 0 (terminalne) |
| Väljund | Standardiseeritud diagrammi payload |

Paigutage see node **viimasena** armatuurlaud-vidina workflow'sse. Olemisuhete puhul toodab eelnev node graafiobjekti (vaadake [Entity relationships](#entity-relationships-db)). Muud andmepõhised diagrammid kasutavad reaobjektide massiivi, näiteks:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Kui teil on ainult näidis- või esindusandmed (päris allikat pole), tootke need read **Set** node'iga, kasutades `$array(dict(...), dict(...))` — näiteks `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Ärge** kasutage `${...}` ega paljast `{...}` objektiliteraali; Heym ehitab objekte ainult `dict(key=value)` abil.

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `label` | string | Node'i identifikaator (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` või `hitl` |
| `orientation` | string | `vertical` või `horizontal` (ainult tulpdiagrammide puhul) |
| `dataPath` | string | Punktteega tee reamassiivini (või graafiobjektini `erDiagram` puhul) ülesvoolu väljundis (nt `data` või `result.items`). Jätke tühjaks automaatseks tuvastamiseks. |
| `labelField` | string | Rea võti, mida kasutatakse kategooria sildina (pie/bar/line) |
| `valueField` | string | Rea võti, mida kasutatakse numbrilise väärtusena (pie/bar/line/numeric/gauge) |
| `series` | array | Valikuline mitme seeria definitsioon `[{ "name": "Sent", "field": "sent" }]` tulp- ja joondiagrammidele (alistab `valueField`-i) |
| `columns` | array | Valikuline veergude loend `table` jaoks (vaikimisi esimese rea võtmed) |
| `statusColumn` | string | Valikuline `table` veerg, mis kuvatakse värviliste [olekukiipidena](#status-chips). See peab olema üks kuvatavatest veergudest. |
| `statusTones` | object | Valikuline vastendus olekuväärtusest toonile (`success`, `attention`, `failure`, `waiting`, `neutral`) väärtuste jaoks, mida vaikeseaded ei kata |
| `linkColumn` | string | Valikuline `table` veerg, mille lahtrid sisaldavad URL-i ja mis kuvatakse uuel vahelehel avava [linginupuna](#link-buttons). See peab olema üks kuvatavatest veergudest. |
| `linkLabel` | string | Linginupu valikuline tekst. Tühjaks jättes näitab nupp ainult lingiikooni. |
| `xField` / `yField` | string | Rea võtmed X- ja Y-numbriliste telgede jaoks (scatter) |
| `min` / `max` | number | Numbriline vahemik `gauge` jaoks (vaikimisi `0` / `100`) |
| `unit` | string | Valikuline ühik, mis kuvatakse `numeric` või `gauge` väärtuse kõrval |
| `text` | string | Staatiline markdown-sõnum `text` diagrammitüübile (ilma avaldisteta). Jätke tühjaks ja määrake `valueField`, et näidata ülesvoolu andmetest võetud dünaamilist sõnumit. |
| `html` | string | HTML-mall `html` diagrammitüübile. `$nodeLabel.field` avaldised täidetakse nagu [HTML output mapper](./html-output-mapper-node.md) node'is. Jätke tühjaks ja määrake `valueField`, et näidata ülesvoolu toodetud HTML-i. |
| `title` | string | Valikuline diagrammi pealkiri |
| `hitlWorkflowId` | string | Ainult `hitl`. Näita ainult selle workflow ülevaatusi. Tühjaks jättes näitab vidin kõiki ülevaatusi. |
| `hitlNodeId` | string | Ainult `hitl`. Kitsenda `hitlWorkflowId` ühe sammuni: inimülevaatusega Agent või Slacki kinnitus-, nupu- või vormisamm. |

### Avaldised seadetes

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` ja `linkLabel` aktsepteerivad `$` viiteid, mis täidetakse vidina käivitumisel, nagu ka `html`. Näiteks `"title": "Orders for $page.record"` detailvaate lehel või mõõdiku `max` väärtusega `$stats.target` ülesvoolu Set node'ist nimega `stats`, mida loetakse endiselt numbrina. Tekst, mis pole viide, näiteks `$5` või `$PATH`, jääb kirjutatud kujule.

`text` on erand: see on staatiline markdown-sõnum ega võta avaldisi, sest tekstividina märkeruudud muudavad seda. Ülesvoolu ehitatud sõnumi näitamiseks jätke `text` tühjaks ja määrake `valueField`.

## Diagrammitüübid

- **bar / line / area / pie** — kategoorilised diagrammid, mida juhivad `labelField` + `valueField` (või `series` mitme seeria tulp-, joon- ja aladiagrammide jaoks). `area` on täidetud trendidiagramm.
- **table** — toorread kuvatakse keritava tabelina, kasutades `columns`. Ühte veergu saab kuvada [olekukiipidena](#status-chips) ja read saavad avada [detailvaate lehe](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — üks KPI väärtus esimesest reast, valikulise `unit`-iga.
- **gauge** — üks väärtus kuvatuna `min`–`max` vahemiku suhtes (nt protsent). Kasutab `valueField`-i.
- **scatter** — X/Y punktid `xField`-ist ja `yField`-ist korrelatsioonigraafikute jaoks.
- **proportion** — üks horisontaalne riba, mis on jaotatud osadeks protsendilegendiga (nt keelte jaotus). Kasutab `labelField` + `valueField`.
- **barGauge** — üks horisontaalne mõõdik rea kohta punasest rohelisse gradiendiga ja väärtusega (nt vaba kettaruum). Kasutab `labelField` + `valueField`, valikulist `unit` ja `max` (vaikimisi suurim rea väärtus).
- **gantt** — ülesannete ajakavad kuupäevade, edenemise ja sõltuvustega; vaadake [Gantti ajakavad](#gantt-schedules).
- **erDiagram** — andmebaasi olemid, väljad, võtmed ja seosed; vaadake [Entity relationships](#entity-relationships-db).
- **text** — markdown-sõnum (nt olekumärkus nagu "Last execution at 19:47"). Pange markdown `text`-i staatilise sõnumi jaoks või jätke `text` tühjaks ja määrake `valueField`, et kuvada ülesvoolu toodetud stringi. Toetab pealkirju, paksu/kaldkirja, [loendeid](../nodes/chart-output-node.md#interactive-task-lists), linke ja reasisest koodi.
- **html**: teie enda HTML, CSS ja JavaScript, mis renderdatakse liivakastiga raamis; vaadake [HTML-vidinad](#html-widgets).
- **hitl** — karussell teie ootel inimülevaatustest. Päis näitab `1/n pending`; vasak nool on esimesel kaardil keelatud ja parem nool viimasel. Workflow nimi avab selle käivituse lõuendil. **Approve**, **Request changes** ja **Reject** lahendavad selle ning vidina pealkirja kõrval olev ajalooikoon avab selle käivituse ajaloo dialoogis samal lehel. See diagrammitüüp eirab ülesvoolu ridu, seega vidina workflow on ainult Chart Output node. Iga sisselogitud isik näeb ülevaatusi workflow'del, mille omanik ta on. Valige node'i atribuutides või vidina seadetes **Workflow** (ja **Select agent**, kui sellel on mitu ülevaatussammu), et näidata selle asemel selle workflow ülevaatusi kõigile, kes seda avada saavad; vt [HITL-vidinad](../tabs/dashboard-tab.md#hitl-widgets).

### Gantti ajakavad

Valige **Gantt** (`gantt`) projekti ajakavade ja ülesannete ajatelgede jaoks. Määrake `dataPath` ülesannete massiivile, näiteks `tasks`. Read kasutavad fikseeritud väljanimesid:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` ja `end` aktsepteerivad ISO kuupäevi või ajatempleid. Ajavööndita väärtused kasutavad UTC-d; ajavööndi nihked teisendatakse UTC-ks. `end` peab olema `start` kuupäeval või sellest hilisem. `progress` on valikuline (0–100, vaikimisi 0); `dependencies` sisaldab olemasolevate ülesannete ID-sid. ID-d peavad olema unikaalsed. Hõljuge ülesande kohal, et lugeda selle täielikke kuupäevi, edenemist ja sõltuvusi. Suured diagrammid kerivad vidina sees. Aktsepteeritakse kuni 500 ülesannet.

Näidisandmete jaoks võib Set-vastendus nimega `tasks` kasutada `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Ühendage see Chart Output node'iga väärtustega `chartType: "gantt"` ja `dataPath: "tasks"`. Vastendage allikaveerud nendesse fikseeritud nimedesse Set node'i abil; `labelField` ja `valueField` ei ole kasutusel.

### Entity relationships (DB)

Valige **Entity relationships (DB)** (`erDiagram`) andmebaasiskeemide ja olemite vaheliste seoste jaoks. Määrake `dataPath` graafi-**objektile**, näiteks `graph`, mis sisaldab mõlemat massiivi:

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

Väljadel on `name`, valikuline `type` ja valikuline `key` (`PK`, `FK`, `PK/FK` või tühi). Seosed viitavad olemasolevatele olemite ID-dele; valikulised `sourceField` ja `targetField` ankurdavad ühenduse nimetatud väljade külge. `cardinality` aktsepteerib väärtusi `one-to-one`, `one-to-many` (vaikimisi), `many-to-one` või `many-to-many`. Olemite ID-d ja väljanimed iga olemi sees peavad olema unikaalsed. Aktsepteeritakse kuni 100 olemit, 100 välja olemi kohta ja 500 seost.

Koostage Set node'iga `graph`, kasutades `$dict(entities=array(dict(...)), relations=array(dict(...)))`; kasutage `chartType: "erDiagram"` ja `dataPath: "graph"`. See on teie esitatud skeemi visualiseering; see ei uuri automaatselt reaalajas andmebaasi.

Mõlemad tüübid kuvatakse jaotises **Lisa vidin** koos eelvaatega ja lõuendil oleva node'i diagrammitüübi valijas. Heym Work võib neid tüüpe soovitada ajakava või andmebaasiskeemi kirjeldamisel, joonistades enne lehe koostamist ettepanekute eelvaateid.

### Interaktiivsed ülesannete loendid

Kasutage GitHub-flavored markdown ülesannete loendi süntaksit staatilises `text` väljas:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Armatuurlaual](../tabs/dashboard-tab.md) renderdatakse märkeruudud klikitavate juhtelementidena (tume ja hele režiim sõbralikud). Märkeruudu märkimine uuendab vidina workflow' `text` välja (detailvaate lehel selle kirje kontrollnimekirja) ja püsib üle värskenduste.

**Reasiseselt redigeerimine:** topeltklõpsake ülesande üksuse silti, et seda kohapeal redigeerida. Vajutage Enter või klõpsake eemale, et salvestada; vajutage Escape, et tühistada. Tühjendage silt täielikult, et see üksus loendist eemaldada.

**Lingid ülesande üksustes:** kui silt sisaldab markdown-linki (`[title](url)`), avab lingile klõpsamine URL-i ilma märkeruutu märkimata. Märkimiseks klõpsake mujal real.

**Ainult staatiline tekst:** interaktiivsus nõuab GFM ülesannete loendi süntaksit (`- [ ]` / `- [x]`). Tavalised dünaamilised olekusõnumid ilma ülesande üksusteta jäävad ainult lugemiseks. Ilma kirjeta avatud armatuurlaual, kui markdown pärineb `valueField`-ist, kopeerib esimene märkimine selle staatilisse `text` välja, et muudatused püsiksid.

**Detailvaate lehel:** kirjega avatud armatuurlaual (vaadake [Detailvaate lehed](#detail-pages-pagerecord)) salvestatakse märkimised ja muudatused ainult sellele kirjele. Kirje esimene märkimine algab sellest, mida selle leht näitab, sealhulgas `text`-i juba salvestatud märkimised; pärast seda näitab kirje oma kontrollnimekirja arvutatud markdowni asemel, olenemata sellest, kas see tuli `text`-ist või `valueField`-ist. Workflow' `text` ja `valueField` ei muutu, seega ilma kirjeta armatuurlaud ja kõik teised kirjed säilitavad oma näidatava. Kirje, mida keegi pole veel märkinud, näitab sama, mis varem.

Heym hoiab neid kontrollnimekirju Chart Output node'is `recordData`-na, üks kirje iga kirje kohta (`{"ACME-1": {"text": "- [x] Call"}}`). Seda kirjutavad ainult märkeruutude märkimised ja muudatused: lõuendilt salvestamine, AI peenhäälestus, tagasipööramine või muudatuste ajalugu säilitab salvestatud väärtuse ning AI loetud workflow jätab selle välja.

### Nummerdatud loendid

Tekstividinad renderdavad markdowni **selgesõnaliselt säilitatud reanumbritega**. Lisage iga rea ette number, mida soovite kuvada (nt `9.`, `8.`, `7.`). Heym ei nummerda ridu teie eest ümber.

**Miks selgesõnalised numbrid?** Standardsed markdowni järjestatud loendid (`1.`, `2.`, `3.`) muutuvad HTML `<ol>` loenditeks, mis loendavad ainult **ülespoole** alates esimesest numbrist. Loend, mis on kirjutatud kujul `9.` / `8.` / `7.`, kuvataks tavalises markdown-renderdajas kujul `9`, `10`, `11`. Iga rea ette kavandatud numbri lisamine väldib seda.

**Kahanevad loendid (nt uusim enne):** koostage markdown workflow silmuses ja arvutage iga elemendi kuvamisnumber:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tüüpiline muster:

1. Hankige või koostage elementide massiiv (nt HTTP → `body.videos`).
2. Käivitage massiivi peal [Loop](./loop-node.md); kehas kasutage [Variable](./variable-node.md) `.add()`-iga, et lisada iga iteratsiooni kohta üks nummerdatud rida.
3. Pärast silmuse **done** haru kasutage [Set](./set-node.md) `join("\n")` kogutud massiivil (või samaväärsel) üheks markdown-stringiks.
4. Suunake **Chart Output** `valueField` sellele stringile (või määrake staatiline `text`).

Näidisrea avaldis silmuse sees (silt `processVideos`, elemendid väljadega `title` ja `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Tulemuseks olev markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Lihtsa kasvava loendi jaoks, mis algab 1-st, lisage kas iga rea ette number (`1.`, `2.`, `3.`) või kasutage silmust `$loop.index + 1`-ga. Kasutage [täpploendeid](#interactive-task-lists) (`- item`), kui numbreid pole vaja.

## HTML-vidinad

Valige **HTML** (`html`) kaardi jaoks, mida ükski teine diagrammitüüp ei joonista. Pange märgistus `html`-i. Selle `$nodeLabel.field` avaldised lahendatakse täpselt nagu [HTML output mapper](./html-output-mapper-node.md) node'is, seega mall liigub lehe ja vidina vahel muutumatuna. Ülesvoolu toodetud HTML-i, näiteks [LLM](./llm-node.md) node'i vastuse, näitamiseks jätke `html` tühjaks ja määrake `valueField` (koos `dataPath`-iga, kui read on pesastatud).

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

### Action-väljund

Algsel HTML Chart Output node'il on paremal üks **Action** ühendus. Ühendage see esimese sammuga, mis peaks käivituma, kui keegi kaardiga suhtleb. Selle haru kaudu jõutavad Chart Output node'id peavad kasutama HTML-tüüpi ja lõpetama oma teed.

Kaardi jaoks, mille silt on `colorChanger`, ühendage **Action → Switch**. Ühendage `color_change` juhtum node'iga **HTTP → Chart Output (HTML)** ja `redraw` juhtum otse oma HTML Chart Output node'iga. HTML-mallis saatke sündmus oma nupu click-käsitlejast.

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

- `message` on teie valitud tekst, kuni 1024 tähemärki. Pange **Switch** kohe Action-ühenduse järele ja kasutage `$colorChanger.message`, et suunata sõnumid nagu `color_change` ja `redraw` oma teedele.
- `data` võib olla objekt, massiiv, string, number, tõeväärtus või `null`. Lugege seda kui `$colorChanger.data` või kasutage omaduse jaoks `$colorChanger.data.color`. Kutsuge `window.heym.action(null, data)`, et saata ainult andmeid. Server aktsepteerib kuni 64 KiB JSON-andmeid.
- [HTTP node](./http-node.md) käivitab päringu serveris workflow' mandaatidega. HTML Chart Output saab vastust näidata `$request.body` abil, kui HTTP node'i nimi on `request`. Tagastatud HTML-i nupud saadavad sündmused tagasi algse diagrammi Action-ühendusele. Haru, mis ei tagasta HTML-i, jätab kaardi endiseks.

Workflow JSON-is määrake `sourceHandle` algselt HTML node'ilt väljuvale servale.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action-haru käivitub ainult toimingust. Armatuurlaua avamine või värskendamine käivitab algse renderduse. Iga toiming algab uue käivitusena, kasutades armatuurlaua omaniku workflow' juurdepääsu. Toimingu vastust näidatakse sellele vaatajale, kes selle saatis. Detailvaate lehel saab haru ka `$page.record`-i. Käsitlege sõnumit ja andmeid vaataja sisendina.

### Liivakast

Armatuurlaud kuvab HTML-i `<iframe sandbox="allow-scripts">` raamis, millel on oma Content Security Policy. Vidina sisu võib pärineda andmetest, mida keegi teine kontrollib, näiteks tabelirida, HTTP vastus või LLM vastus, seega hoiab raam selle armatuurlauda vaatavast inimesest eemal:

| Toimib | Blokeeritud |
|-------|---------|
| Tekstisisene `<style>`, `<script>` ja SVG | Heymi küpsised, localStorage ja sessioon: raamil on läbipaistmatu origin |
| Stiilid, skriptid, pildid ja fondid `https:` ja `data:` URL-ide kaudu | `fetch`, XHR, WebSocket, EventSource ja beaconid |
| Lingid, mis avatakse uuel vahelehel (ainult http(s) URL-id ja Heymi-sisesed teed) | Vormid, hüpikaknad, dialoogid, allalaadimised ja Heymi vahelehel navigeerimine |
| Animatsioonid ja taimerid | Pesastatud raamid, workerid, pluginad ja `<base>` |

Raam saab algväärtused avaldiste, näiteks `$stats.open`, kaudu. [Action-haru](#action-output) saab pärast Heymi armatuurlaual toimingut pakkuda uuendatud HTML-i. Raam järgib armatuurlauda heledat või tumedat teemat `color-scheme` kaudu, sellel on läbipaistev taust ja see kerib, kui sisu on vidinast kõrgem. Samad liivakasti reeglid kehtivad [Heym Work](../reference/heym-work.md) lehtedel.

## Olekukiibid

`table` saab kuvada ühte veergu värviliste kiipidena. Määrake node'i atribuutides **Status column** (või DSL-is `statusColumn`) veeru nimeks. Iga väärtus saab ühe viiest toonist ja levinud sõnad saavad selle ilma seadistamata:

| Toon | Vaikimisi sõnad |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | kõik muu |

Sobitamine eirab tõstutundlikkust ning märke `_` ja `-`, seega on `IN_PROGRESS` ja `in-progress` mõlemad `waiting`. Teiste väärtuste jaoks lisage **Status tones**; kirje alistab selle väärtuse vaikeseade:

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

Server lahendab iga väärtuse selle tooniks, nii et Heym ja Heym Work kuvavad samu värve.

## Linginupud

`table` saab muuta ühe veeru nuppudeks, mis avavad lingi. Määrake node'i atribuutides **Link column** (või DSL-is `linkColumn`) veeruks, mille lahtrid sisaldavad URL-i, ja soovi korral **Link button text** (`linkLabel`). Iga lahter muutub nupuks, mis avab oma URL-i uuel vahelehel. Ilma nuputekstita näitab nupp ainult lingiikooni:

| Lahtri väärtus | Avab |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Teise saidi uuel vahelehel |
| `/dashboards` | Heymi-sisese lehe uuel vahelehel |

Nupuks muutuvad ainult `http://` ja `https://` aadressid ning teed, mis algavad ühe `/`-ga. Mis tahes muu väärtus, näiteks `javascript:` või `//host`, jääb lihttekstiks ja tühi lahter ei näita midagi.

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

Nupp töötab [rea lingi](../tabs/dashboard-tab.md#detail-pages) kõrval: nupul klõpsamine avab selle lingi uuel vahelehel ja klõps mujal real avab endiselt detailvaate lehe.

## Detailvaate lehed: `$page.record`

Parameetriga `?record=<value>` avatud armatuurlaud käivitab iga vidina workflow selle väärtusega muutujana `$page.record`. Tabelirea link avab sellise lehe; vt [Detailvaate lehed](../tabs/dashboard-tab.md#detail-pages). Ilma kirjeta avatud armatuurlaual ja avaldise dialoogis on `$page.record` null. Sildiga `page` node on selle suhtes ülimuslik.

Kasutage seda lehega seotud konkreetse kirje toomiseks, näiteks [HTTP](./http-node.md) node'is:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` on klõpsatud rea väärtus ise, näiteks `V-1002`, mitte väljadega objekt. Selle kirje leidmiseks [DataTable](./datatable-node.md) node'is filtreerige selle kirjeveergu väärtuse järgi: toiming `find` filtriga `{"vendor_id": "$page.record"}`. Tee nagu `$page.record.id` ei lahendu millekski, mistõttu AI loodud või täiendatud vidin jätab need väljad kõrvale ja loeb selle asemel `$page.record`-i.

Väärtus pärineb URL-ist, mida igaüks saab muuta. Armatuurlaud aktsepteerib ainult oma kirjevormingule vastavaid väärtusi (vaikimisi tähed, numbrid, `-`, `_` ja `.`), kuid kohelge seda sellegipoolest ebausaldusväärse sisendina: edastage see sinna, kus node väärtusi varjestab, näiteks HTTP-päringu parameetrisse või [DataTable](./datatable-node.md) või ClickHouse'i filtriväärtusesse, ning ärge kunagi koostage päringuteksti stringide liitmise teel. Vidinad käivitatakse endiselt armatuurlaua omaniku õigustes, olenemata sellest, kes lehe avab.

## Kuidas andmeid lahendatakse

1. Kui `dataPath` on määratud, järgib node seda punktteed ülesvoolu väljundisse.
2. Vastasel juhul otsitakse massiivi: ülatasemel loend, `data` massiiv või esimene loendi väärtusega väli.
3. Otse [Data Table](./datatable-node.md) node'ist (`{id, data, created_at}`) pärinevad read loetakse koos nende veergudega kõrgeimal tasemel `id` kõrval, nii et `labelField`, `valueField` ja `columns` viitavad tabeli enda veergudele.
4. `table` puhul saab igast reast tabelirida, kasutades `columns` (või esimese rea võtmeid). Parameetriga `statusColumn` kannab payload ka selle veeru iga väärtuse tooni ning parameetriga `linkColumn` lingiveergu ja nupu teksti.
5. `numeric` ja `gauge` puhul tuleb väärtus `valueField`-ist esimesel real (või esimesest numbrilisest väljast).
6. `scatter` puhul saab igast reast `[xField, yField]` punkt.
7. `text` puhul võetakse sõnum `valueField`-ist esimesel real, kui see on määratud, vastasel juhul staatilisest `text` konfiguratsioonist (muidu esimese rea esimesest stringiväljast).
8. `html` puhul on märgistus `html` mall, kui see on määratud, vastasel juhul `valueField` esimesel real. Erinevalt `text`-ist ei lülitu see kunagi teisele stringiväljale.

## Näide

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

Mõõdik (üksikväärtus vs. vahemik):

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

Hajuvus (X/Y punktid):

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

Proportsioon (üks riba, mis on jaotatud osakaalu järgi + protsendilegend):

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

Ala (täidetud mitme seeria trend):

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

Tulpmõõdik (rea kohta gradient-mõõdik väärtustega):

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

Tekst (staatiline markdown-sõnum — ülesvoolu ridu pole vaja):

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

Tekst (dünaamiline — sõnumi string luuakse ülesvoolu ja võetakse `valueField` kaudu):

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

HTML (kohandatud kaart; väärtused tulevad ülesvoolu avaldistest):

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

## Näidis-AI-promptid

Kui genereerite vidinat **AI** abil, vastavad sellised promptid selgelt igale tüübile:

- **Bar** — "Kuva viimase 6 kuu igakuine tulu vertikaalse tulpdiagrammina koos näidisandmetega."
- **Line** — "Joonista viimase 14 päeva päevased aktiivsed kasutajad joondiagrammina."
- **Area** — "Kuva mälu ja CPU kasutus viimase 24 tunni jooksul aladiagrammina kahe seeriaga. Kasuta näidisandmeid."
- **Pie** — "Jaota käivituste olek (success, error, cancelled) ringdiagrammina."
- **Table** — "Kuva 10 enim käivitatud workflow'd keritava tabelina veergudega name ja runs. Kasuta näidisandmeid."
- **Numeric** — "Kuva tänased workflow'de käivituste koguarv üksiku KPI-na ühikuga 'runs'. Kasuta näidisandmeid."
- **Gauge** — "Kuva praegune CPU kasutus mõõdikuna vahemikus 0 kuni 100 protsenti."
- **Scatter** — "Joonista päringu latentsus versus payload'i suurus hajuvusdiagrammina koos näidisandmetega."
- **Proportion** — "Kuva minu enim kasutatud keeled proportsiooniribana: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Kasuta näidisandmeid."
- **Bar gauge** — "Kuva vaba kettaruumi iga köite kohta (sda1 kuni sda7) tulpmõõdikuna GB-des. Kasuta näidisandmeid."
- **HTML**: "Lisa HTML-kaart gradienttaustaga, mis näitab väljalaskevalmidust 86% ja edenemisriba ning 12/14 kontrolli läbitud. Kasuta näidisandmeid."
- **Text** — "Lisa tekstividin markdown-kontrollnimekirjaga (üks märgitud üksus, kaks märkimata) või loetle 5 uusimat õpetusvideot kahanevas järjekorras (5. kuni 1.) YouTube'i linkidega — lisa iga rea ette selgesõnaline number (`5. Title`, `4. Title`, …)."

## Seotud

- [Armatuurlaua vahekaart](../tabs/dashboard-tab.md) — vidinate loomine ja korraldamine
- [Väljundnode](output-node.md) — tavaliste workflow'de terminalne node
