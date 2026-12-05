# Chart Output

A **Chart Output** csomópont egy [dashboard widget](../tabs/dashboard-tab.md) workflow terminális csomópontja. A felfelé kapcsolódó csomópontok által előállított sorokat egy szabványosított chart payload-dá alakítja, amelyet a dashboard megjelenít.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | 0 (terminális) |
| Kimenet | Szabványosított chart payload |

Helyezze ezt a csomópontot **utolsóként** egy dashboard-widget workflow-ba. Entitáskapcsolatok esetén az előtte lévő csomópont egy gráfobjektumot állít elő (lásd [Entity relationships](#entity-relationships-db)). Az egyéb adatvezérelt diagramok sorobjektumok tömbjét használják, például:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Ha csak példa/mintaadatokkal rendelkezik (valós forrás nélkül), állítsa elő ezeket a sorokat egy **Set** csomóponttal a `$array(dict(...), dict(...))` használatával — például `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Ne** használjon `${...}` vagy csupasz `{...}` objektumliterálokat; a Heym kizárólag a `dict(key=value)` szintaxissal épít objektumokat.

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `label` | string | Csomópont-azonosító (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` vagy `hitl` |
| `orientation` | string | `vertical` vagy `horizontal` (csak bar chartok esetén) |
| `dataPath` | string | Pontozott útvonal a felfelé kapcsolódó kimeneten belüli sorok tömbjéhez (vagy gráfobjektumhoz `erDiagram` esetén) (pl. `data` vagy `result.items`). Hagyja üresen az automatikus felismeréshez. |
| `labelField` | string | A kategóriacímkeként használt sorkulcs (pie/bar/line) |
| `valueField` | string | A numerikus értékként használt sorkulcs (pie/bar/line/numeric/gauge) |
| `series` | array | Opcionális többsoros definíció `[{ "name": "Sent", "field": "sent" }]` bar/line esetén (felülírja a `valueField` értékét) |
| `columns` | array | Opcionális oszloplista `table` esetén (alapértelmezésben az első sor kulcsai) |
| `statusColumn` | string | Opcionális `table`-oszlop, amely színes [állapotjelző chipekként](#status-chips) jelenik meg. A megjelenített oszlopok egyikének kell lennie. |
| `statusTones` | object | Opcionális leképezés egy állapotértékről egy színárnyalatra (`success`, `attention`, `failure`, `waiting`, `neutral`) az alapértelmezések által le nem fedett értékekhez |
| `linkColumn` | string | Opcionális `table` oszlop, amelynek cellái URL-t tartalmaznak, és [link gombként](#link-buttons) jelenik meg, amely új lapon nyitja meg azt. A megjelenített oszlopok egyikének kell lennie. |
| `linkLabel` | string | A link gomb opcionális szövege. Ha üresen hagyja, a gomb csak egy link ikont mutat. |
| `xField` / `yField` | string | Az X és Y numerikus tengelyekhez tartozó sorkulcsok (scatter) |
| `min` / `max` | number | Numerikus tartomány `gauge` esetén (alapértelmezés: `0` / `100`) |
| `unit` | string | Opcionális mértékegység, amely egy `numeric` vagy `gauge` érték mellett jelenik meg |
| `text` | string | Statikus markdown üzenet a `text` chart típushoz (kifejezések nélkül). Hagyja üresen, és állítsa be a `valueField` értékét egy felfelé kapcsolódó adatokból származó dinamikus üzenet megjelenítéséhez. |
| `html` | string | HTML-sablon a `html` chart típushoz. A `$nodeLabel.field` kifejezések úgy töltődnek ki, mint egy [HTML output mapper](./html-output-mapper-node.md) csomópontban. Hagyja üresen, és állítsa be a `valueField` értékét egy felfelé kapcsolódó adatokból származó HTML megjelenítéséhez. |
| `title` | string | Opcionális chart cím |
| `hitlWorkflowId` | string | Csak `hitl`. Csak ennek a Workflow-nak az értékeléseit mutatja. Ha üresen hagyja, a widget minden értékelést megjelenít. |
| `hitlNodeId` | string | Csak `hitl`. A `hitlWorkflowId` értékét egy lépésre szűkíti: emberi felülvizsgálattal rendelkező Agent, vagy Slack jóváhagyási, gombos vagy űrlap lépés. |

### Kifejezések a beállításokban

A `title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` és `linkLabel` mezők `$` hivatkozásokat fogadnak el, amelyek a widget futásakor töltődnek ki, akárcsak a `html`. Például `"title": "Orders for $page.record"` egy részletező oldalon, vagy egy gauge `max` értéke `$stats.target` egy `stats` nevű, korábbi Set csomópontból, amelyet továbbra is számként olvas. Az a szöveg, amely nem hivatkozás, például a `$5` vagy a `$PATH`, úgy marad, ahogy van.

A `text` a kivétel: statikus markdown üzenet, és nem fogad el kifejezéseket, mert a szövegwidget jelölőnégyzetei szerkesztik. Ha egy korábbi csomópontban felépített üzenetet szeretne megjeleníteni, hagyja üresen a `text` mezőt, és állítsa be a `valueField` értékét.

## Chart típusok

- **bar / line / area / pie** — kategorikus chartok, amelyeket a `labelField` + `valueField` vezérel (vagy `series` többsoros bar/line/area esetén). Az `area` egy kitöltött trendchart.
- **table** — nyers sorok görgethető táblázatként megjelenítve a `columns` használatával. Egy oszlop megjeleníthető [állapotjelző chipekként](#status-chips), a sorok pedig megnyithatnak egy [részletező oldalt](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — egyetlen KPI-érték az első sorból, opcionális `unit` értékkel.
- **gauge** — egyetlen érték egy `min`–`max` tartományhoz viszonyítva megjelenítve (pl. egy százalék). A `valueField` értékét használja.
- **scatter** — X/Y pontok az `xField` és `yField` alapján korrelációs ábrákhoz.
- **proportion** — egyetlen vízszintes sáv részekre osztva, százalékos jelmagyarázattal (pl. nyelvi megoszlás). A `labelField` + `valueField` értékét használja.
- **barGauge** — soronként egy vízszintes gauge piros→zöld színátmenettel és egy értékkel (pl. szabad lemezterület). A `labelField` + `valueField` értékét használja, opcionális `unit` és `max` paraméterrel (alapértelmezésben a legnagyobb sorérték).
- **gantt** — feladatütemezések dátumokkal, előrehaladással és függőségekkel; lásd [Gantt-ütemezések](#gantt-schedules).
- **erDiagram** — adatbázis-entitások, mezők, kulcsok és kapcsolatok; lásd [Entity relationships](#entity-relationships-db).
- **text** — egy markdown üzenet (pl. egy állapotjelzés, mint „Utolsó futtatás 19:47-kor”). Helyezze a markdown szöveget a `text` mezőbe statikus üzenethez, vagy hagyja üresen a `text` mezőt, és állítsa be a `valueField` értékét egy felfelé kapcsolódó adatokból származó string megjelenítéséhez. Támogatja a címsorokat, a félkövér/dőlt szöveget, a [listákat](../nodes/chart-output-node.md#interactive-task-lists), a linkeket és az inline kódot.
- **html**: egyedi HTML, CSS és JavaScript sandboxolt keretben renderelve; lásd: [HTML widgetek](#html-widgets).
- **hitl** — a függőben lévő emberi felülvizsgálatok körhintája. A fejléc `1/n pending` értéket mutat; a bal nyíl az első kártyán, a jobb nyíl az utolsón van letiltva. A workflow neve megnyitja az adott futtatást a vásznon. Az **Approve**, a **Request changes** és a **Reject** gombok lezárják azt, a widget címe melletti előzmények ikon pedig ugyanazon az oldalon nyitja meg az adott futtatást az előzmények párbeszédablakban. Ez a chart típus figyelmen kívül hagyja a felfelé kapcsolódó sorokat, így a widget workflow csak a Chart Output csomópontból áll. Minden bejelentkezett személy az általa birtokolt workflow-khoz tartozó felülvizsgálatokat látja. Válasszon egy **Workflow**-t (és **Select agent**-et, ha több felülvizsgálati lépése van) a csomópont tulajdonságaiban vagy a widget beállításaiban, hogy helyette annak a Workflow-nak az értékelései jelenjenek meg mindenki számára, aki megnyithatja; lásd: [HITL widgetek](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-ütemezések

Válassza a **Gantt** (`gantt`) lehetőséget projektütemezésekhez és feladat-idővonalakhoz. Állítsa a `dataPath` értékét a feladattömbre, például `tasks`. A sorok rögzített mezőneveket használnak:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

A `start` és az `end` ISO-dátumokat vagy időbélyegeket fogad el. Az időzóna nélküli értékek az UTC-t használják; az időzóna-eltérések UTC-re konvertálódnak. Az `end` értékének a `start` időpontjával megegyezőnek vagy annál későbbinek kell lennie. A `progress` opcionális (0–100, alapértelmezett: 0); a `dependencies` a meglévő feladatazonosítókat tartalmazza. Az azonosítóknak egyedieknek kell lenniük. Vigye a kurzort a feladat fölé a teljes dátumok, előrehaladás és függőségek megtekintéséhez. A nagy diagramok a widgeten belül görgethetők. Legfeljebb 500 feladat támogatott.

Mintaadatokhoz egy `tasks` nevű Set leképezés a következőt használhatja: `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Csatlakoztassa a Chart Output csomóponthoz a `chartType: "gantt"` és `dataPath: "tasks"` beállításokkal. Képezze le a forrásoszlopokat ezekre a rögzített nevekre egy Set csomóponttal; a `labelField` és a `valueField` nem használatos.

### Entity relationships (DB)

Válassza az **Entity relationships (DB)** (`erDiagram`) lehetőséget adatbázissémákhoz és entitáskapcsolatokhoz. Állítsa a `dataPath` értékét egy gráf-**objektumra**, például `graph`, amely mindkét tömböt tartalmazza:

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

A mezők rendelkeznek `name`, opcionális `type` és opcionális `key` (`PK`, `FK`, `PK/FK` vagy üres) tulajdonsággal. A relációk meglévő entitásazonosítókra hivatkoznak; az opcionális `sourceField` és `targetField` mezők a megnevezett mezőkhöz rögzítik a kapcsolatot. A `cardinality` a `one-to-one`, `one-to-many` (alapértelmezett), `many-to-one` vagy `many-to-many` értékeket fogadja el. Az entitásazonosítóknak és a mezőneveknek minden entitáson belül egyedieknek kell lenniük. Legfeljebb 100 entitás, entitásonként 100 mező és 500 reláció fogadható el.

Egy Set csomóponttal hozza létre a `graph` objektumot a `$dict(entities=array(dict(...)), relations=array(dict(...)))` kifejezéssel; használja a `chartType: "erDiagram"` és `dataPath: "graph"` beállításokat. Ez a megadott séma vizualizációja; nem vizsgálja automatikusan az élő adatbázist.

Mindkét típus megjelenik a **Widget hozzáadása** menüben előnézettel, valamint a vásznon lévő csomópont diagramtípus-választójában. A Heym Work javasolhatja ezeket a típusokat ütemezés vagy adatbázisséma leírásakor, előnézetet rajzolva a javasolt feladatokból vagy entitásokból az oldal felépítése előtt.

### Interaktív feladatlisták

Használjon GitHub-flavored markdown feladatlista szintaxist a statikus `text` mezőben:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

A [Dashboard](../tabs/dashboard-tab.md) felületen a jelölőnégyzetek kattintható vezérlőkként jelennek meg (sötét és világos módban is jól használhatók). A jelölőnégyzet átkapcsolása frissíti a widget workflow `text` mezőjét (részletező oldalon az adott rekord ellenőrzőlistáját), és az frissítések között is megmarad.

**Inline szerkesztés:** kattintson duplán egy feladatelem címkéjére a helyben történő szerkesztéshez. Nyomja meg az Entert, vagy kattintson máshová a mentéshez; nyomja meg az Escape-et a megszakításhoz. Törölje teljesen a címkét az adott elem eltávolításához a listáról.

**Linkek a feladatelemekben:** ha egy címke markdown linket tartalmaz (`[title](url)`), a linkre kattintva megnyílik az URL a jelölőnégyzet átkapcsolása nélkül. A sor más részére kattintva lehet átkapcsolni.

**Csak statikus szöveg:** az interaktivitáshoz GFM feladatlista szintaxis szükséges (`- [ ]` / `- [x]`). A feladatelemek nélküli, egyszerű dinamikus állapotüzenetek csak olvashatók maradnak. A rekord nélkül megnyitott irányítópulton, amikor a markdown a `valueField` mezőből származik, az első átkapcsolás átmásolja azt a statikus `text` mezőbe, hogy a változtatások megmaradjanak.

**Részletező oldalon:** egy rekorddal megnyitott irányítópult (lásd [Részletező oldalak](#detail-pages-pagerecord)) a bejelöléseket és szerkesztéseket csak ahhoz a rekordhoz menti. Egy rekord első bejelölése abból indul ki, amit az oldala megjelenít, beleértve a `text` mezőben már tárolt bejelöléseket; ezután a rekord a saját ellenőrzőlistáját jeleníti meg a kiszámított markdown helyett, akár a `text`, akár a `valueField` mezőből származott. A workflow `text` és `valueField` mezője nem változik, így a rekord nélküli irányítópult és minden más rekord megtartja azt, amit megjelenít. Egy rekord, amelyet még senki nem jelölt be, ugyanazt jeleníti meg, mint korábban.

Heym ezeket az ellenőrzőlistákat a Chart Output csomóponton `recordData` néven tárolja, rekordonként egy bejegyzést (`{"ACME-1": {"text": "- [x] Call"}}`). Csak a bejelölések és a mezőszerkesztések írják: a vászonról történő mentés, az AI-val végzett finomhangolás, a visszaállítás vagy az Edit History megőrzi a tárolt értéket, és az AI által olvasott workflow kihagyja azt.

### Számozott listák

A szöveg widgetek a markdown tartalmat **kifejezetten megőrzött sorszámozással** jelenítik meg. Minden sor elé írja be a megjeleníteni kívánt számot (pl. `9.`, `8.`, `7.`). A Heym nem számozza újra Ön helyett a sorokat.

**Miért van szükség kifejezett számokra?** A szabványos markdown számozott listák (`1.`, `2.`, `3.`) HTML `<ol>` listákká alakulnak, amelyek csak **felfelé** számolnak az első számtól kezdve. Egy `9.` / `8.` / `7.` formában megírt lista egy hagyományos markdown renderelőben `9`, `10`, `11` formában jelenne meg. Ha minden sor elé a szándékolt számot írja, elkerülhető ez a probléma.

**Csökkenő listák (pl. legújabb elöl):** építse fel a markdown tartalmat egy workflow ciklusban, és számítsa ki a megjelenítendő számot tételenként:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tipikus minta:

1. Töltse le vagy építse fel a tételek tömbjét (pl. HTTP → `body.videos`).
2. [Loop](./loop-node.md) a tömbön; a törzsben használjon egy [Variable](./variable-node.md) csomópontot a `.add()` metódussal, hogy minden iterációban hozzáfűzzön egy számozott sort.
3. A ciklus **done** ága után [Set](./set-node.md) segítségével alkalmazza a `join("\n")` műveletet a felhalmozott tömbre (vagy annak megfelelőjére), így egyetlen markdown szövegláncot kap.
4. Irányítsa a **Chart Output** `valueField` mezőjét erre a szövegláncra (vagy állítsa be a statikus `text` értéket).

Példa a cikluson belüli sorexpresszióra (`processVideos` címkével, `title` és `id` mezőkkel rendelkező tételek esetén):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Az eredményül kapott markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Egy egyszerű, 1-től induló növekvő lista esetén vagy írja minden sor elé a számot (`1.`, `2.`, `3.`), vagy használjon ciklust a `$loop.index + 1` kifejezéssel. Használjon [felsoroláslistákat](#interactive-task-lists) (`- item`), amikor nincs szükség számokra.

## HTML widgetek

Válassza a **HTML** (`html`) lehetőséget olyan kártyához, amelyet egyetlen más chart típus sem rajzol meg. A jelölést a `html` mezőbe helyezze. A benne lévő `$nodeLabel.field` kifejezések pontosan úgy oldódnak fel, mint egy [HTML output mapper](./html-output-mapper-node.md) csomópontban, így a sablon változatlanul mozog az oldal és a widget között. Ha egy korábbi csomópontban felépített HTML-t szeretne megjeleníteni, például egy [LLM](./llm-node.md) csomópont válaszát, hagyja üresen a `html` mezőt, és állítsa be a `valueField` értékét (valamint a `dataPath` értékét, ha a sorok beágyazottak).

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

### Action kimenet

Egy kezdeti HTML Chart Output csomópontnak egyetlen **Action** kapcsolata van a jobb oldalon. Csatlakoztassa ahhoz az első lépéshez, amelynek akkor kell futnia, amikor valaki interakcióba lép a kártyával. Az ezen az ágon elért Chart Output csomópontoknak a HTML típust kell használniuk, és le kell zárniuk az útvonalaikat.

Egy `colorChanger` címkéjű kártyához csatlakoztassa az **Action → Switch** elemet. Csatlakoztassa a `color_change` esetet a **HTTP → Chart Output (HTML)** elemhez, a `redraw` esetet pedig közvetlenül a saját HTML Chart Output csomópontjához. A HTML sablonban egy gombkattintás-kezelőből küldje el az eseményt.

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

- `message` az Ön által választott szöveg, legfeljebb 1 024 karakter. Helyezzen egy **Switch** csomópontot közvetlenül az Action kapcsolat után, és a `$colorChanger.message` segítségével irányítsa a `color_change` és `redraw` üzeneteket a saját útvonalaikra.
- `data` lehet objektum, tömb, karakterlánc, szám, boolean vagy `null`. Olvassa `$colorChanger.data` néven, vagy egy tulajdonsághoz használja a `$colorChanger.data.color` kifejezést. A `window.heym.action(null, data)` hívása csak az adatokat küldi el. A szerver legfeljebb 64 KiB JSON adatot fogad el.
- A [HTTP](./http-node.md) csomópont a szerveren futtatja a kérést a workflow hitelesítési adataival. Egy HTML Chart Output megjelenítheti a választ a `$request.body` használatával, ha a HTTP csomópont neve `request`. A visszaadott HTML gombjai eseményeket küldenek vissza a kezdeti chart Action kapcsolatához. Az az ág, amely nem ad vissza HTML-t, a kártyát úgy hagyja, ahogy volt.

Egy JSON workflow-ban állítsa be a `sourceHandle` értékét a kezdeti HTML csomópontból kiinduló élen.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Az Action ág csak műveletnél indul el. Az irányítópult megnyitása vagy frissítése a kezdeti renderelést futtatja. Minden művelet új futtatást indít, hozzáféréssel az irányítópult tulajdonosának workflow-jához. A művelet válasza annak a nézőnek jelenik meg, aki elküldte. Részletező oldalon az ág a `$page.record` értéket is megkapja. Az üzenetet és az adatokat a néző bemeneteként kezelje.

### Sandbox

Az irányítópult a HTML-t egy `<iframe sandbox="allow-scripts">` keretben jeleníti meg, saját Content Security Policy-vel. A widget tartalma olyan adatokból származhat, amelyeket más irányít, például egy táblázatsor, egy HTTP-válasz vagy egy LLM-válasz, ezért a keret távol tartja az irányítópultot megtekintő személytől:

| Működik | Letiltva |
|-------|---------|
| Inline `<style>`, `<script>` és SVG | Cookie-k, localStorage és a Heym munkamenete: a keret átlátszatlan eredettel rendelkezik |
| Stílusok, szkriptek, képek és betűtípusok `https:` és `data:` URL-eken keresztül | `fetch`, XHR, WebSocket, EventSource és beaconök |
| Új lapon megnyíló linkek (http(s) címek és a Heymen belüli útvonalak) | Űrlapok, felugró ablakok, párbeszédpanelek, letöltések és navigáció a Heym lapon |
| Animációk és időzítők | Beágyazott keretek, workerek, bővítmények és `<base>` |

A keret a kezdeti értékeket olyan kifejezéseken keresztül kapja, mint a `$stats.open`. Az [Action ág](#action-output) frissített HTML-t szolgáltathat a Heym irányítópultján történt interakció után. A keret a `color-scheme` révén követi az irányítópult világos vagy sötét témáját, átlátszó háttérrel rendelkezik, és görget, ha a tartalom magasabb a widgetnél. Ugyanezek a sandbox-szabályok érvényesek a [Heym Work](../reference/heym-work.md) oldalain.

## Állapotjelző chipek

Egy `table` képes egy oszlopot színes chipekként megjeleníteni. Állítsa a csomópont tulajdonságaiban a **Status column** mezőt (vagy a DSL-ben a `statusColumn` paramétert) egy oszlopnévre. Minden érték öt árnyalat egyikét kapja, a gyakori szavak pedig külön beállítás nélkül is automatikusan besorolódnak:

| Árnyalat | Alapértelmezett szavak |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | bármi más |

Az egyeztetés figyelmen kívül hagyja a kis- és nagybetűket, a `_` és a `-` karaktereket, így az `IN_PROGRESS` és az `in-progress` egyaránt `waiting` lesz. Egyéb értékekhez adjon meg **Status tones** beállítást; egy bejegyzés felülbírálja az adott érték alapértelmezését:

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

A szerver minden értéket felold a megfelelő árnyalatra, így a Heym és a Heym Work ugyanazokat a színeket jeleníti meg.

## Link gombok

Egy `table` egyik oszlopa gombokká alakítható, amelyek egy linket nyitnak meg. Állítsa be a **Link column** értéket a csomópont tulajdonságaiban (vagy a `linkColumn` értéket a DSL-ben) egy olyan oszlopra, amelynek cellái URL-t tartalmaznak, és opcionálisan a **Link button text** értéket (`linkLabel`). Minden cella gombbá válik, amely az URL-jét új lapon nyitja meg. Gombszöveg nélkül a gomb csak egy link ikont mutat:

| Cella értéke | Megnyitja |
| ------------ | --------- |
| `https://jira.example.com/browse/T-1` | Másik webhelyet, új lapon |
| `/dashboards` | Egy oldalt a Heymen belül, új lapon |

Csak a `http://` és `https://` címek, valamint az egyetlen `/` jellel kezdődő útvonalak válnak gombbá. Bármely más érték, például `javascript:` vagy `//host`, egyszerű szöveg marad, az üres cella pedig nem jelenít meg semmit.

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

A gomb a [sorlink](../tabs/dashboard-tab.md#detail-pages) mellett is működik: a gombra kattintva a link új lapon nyílik meg, a sor bármely más pontjára kattintva pedig továbbra is a részletes oldal nyílik meg.

## Részletező oldalak: `$page.record`

A `?record=<value>` paraméterrel megnyitott irányítópult minden widget-Workflow-t ezzel az értékkel futtat `$page.record` néven. Egy táblázatsor hivatkozása ilyen oldalt nyit meg; lásd: [Részletező oldalak](../tabs/dashboard-tab.md#detail-pages). A rekord nélkül megnyitott irányítópulton és a kifejezés-párbeszédpanelen a `$page.record` értéke null. A `page` címkéjű csomópont elsőbbséget élvez vele szemben.

Használja arra, hogy lekérje azt az egyetlen rekordot, amelyről az oldal szól, például egy [HTTP](./http-node.md) csomópontban:

```
https://crm.example.com/api/customers?id=$page.record
```

A `$page.record` maga a kattintott sor értéke, például `V-1002`, nem pedig egy mezőkkel rendelkező objektum. Ha meg szeretné találni ezt a rekordot egy [DataTable](./datatable-node.md)-ben, szűrje a rekordoszlopot az értékre: `find` művelet `{"vendor_id": "$page.record"}` szűrővel. Egy olyan útvonal, mint a `$page.record.id`, nem oldódik fel semmire, ezért az AI által épített vagy finomhangolt widget eldobja ezeket a mezőket, és helyettük a `$page.record` értéket olvassa.

Az érték egy olyan URL-ből származik, amelyet bárki szerkeszthet. Az irányítópult csak a rekordformátumnak megfelelő értékeket fogadja el (alapértelmezés szerint betűk, számjegyek, `-`, `_` és `.`), de ettől függetlenül kezelje nem megbízható bemenetként: ott adja át, ahol a csomópont escape-eli az értékeket, például HTTP lekérdezési paraméterként vagy [DataTable](./datatable-node.md) illetve ClickHouse szűrőértékként, és soha ne építsen lekérdezési szöveget karakterláncok összefűzésével. A widgetek továbbra is az irányítópult tulajdonosaként futnak, bárki nyitja is meg az oldalt.

## Az adatok feloldásának menete

1. Ha a `dataPath` be van állítva, a csomópont követi azt a pontozott útvonalat a felsőbb szintű kimenetbe.
2. Ellenkező esetben egy tömböt keres: egy legfelső szintű listát, egy `data` tömböt, vagy az első listaértékű mezőt.
3. A közvetlenül egy [Data Table](./datatable-node.md) csomópontból (`{id, data, created_at}`) érkező sorok oszlopai a legfelső szinten, az `id` mellett kerülnek beolvasásra, így a `labelField`, a `valueField` és a `columns` közvetlenül a tábla saját oszlopait nevezi meg.
4. `table` esetén minden sor egy táblázatsorrá válik a `columns` (vagy az első sor kulcsai) alapján. A `statusColumn` használatakor a payload az adott oszlopban szereplő egyes értékek árnyalatát is tartalmazza, a `linkColumn` esetén pedig a link oszlopot és a gombszöveget is tartalmazza.
5. `numeric` és `gauge` esetén az érték az első sor `valueField` mezőjéből származik (vagy az első numerikus mezőből).
6. `scatter` esetén minden sor egy `[xField, yField]` ponttá válik.
7. `text` esetén az üzenet az első sor `valueField` mezőjéből származik, ha az be van állítva, ellenkező esetben a statikus `text` konfigurációból (máskülönben az első sor első szöveges mezőjéből).
8. `html` esetén a jelölés a `html` sablon, ha be van állítva, ellenkező esetben az első sor `valueField` mezője. A `text` mezővel ellentétben soha nem esik vissza más szöveges mezőre.

## Példa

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

Gauge (egyetlen érték egy tartományhoz viszonyítva):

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

Scatter (X/Y pontok):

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

Proportion (egy sáv részesedés szerint felosztva + százalékos jelmagyarázat):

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

Area (kitöltött, több sorozatú trend):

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

Bar gauge (soronkénti színátmenetes gauge értékekkel):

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

Text (statikus markdown üzenet — nincs szükség felsőbb szintű sorokra):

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

Text (dinamikus — az üzenet szöveglánca felsőbb szinten keletkezik, és a `valueField` mezőn keresztül kerül lekérésre):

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

HTML (egyedi kártya; az értékek az előző csomópont kifejezéseiből származnak):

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

## Példa AI promptok

Amikor **AI** segítségével hoz létre widgetet, az alábbihoz hasonló promptok egyértelműen megfeleltethetők az egyes típusoknak:

- **Bar** — "Mutassa a havi bevételt az elmúlt 6 hónapra függőleges oszlopdiagramként, példaadatokkal."
- **Line** — "Ábrázolja a napi aktív felhasználókat az elmúlt 14 napban vonaldiagramként."
- **Area** — "Mutassa a memória- és CPU-használatot az elmúlt 24 órában két sorozatú területdiagramként. Használjon példaadatokat."
- **Pie** — "Bontsa fel a futtatások állapotát (siker, hiba, megszakítva) kördiagramként."
- **Table** — "Mutassa a 10 legtöbb futtatással rendelkező workflow-t görgethető táblázatként name és runs oszlopokkal. Használjon példaadatokat."
- **Numeric** — "Mutassa a mai workflow-futtatások összesített számát egyetlen KPI-ként 'runs' mértékegységgel. Használjon példaadatokat."
- **Gauge** — "Mutassa az aktuális CPU-használatot gauge-ként 0 és 100 százalék között."
- **Scatter** — "Ábrázolja a kérési késleltetést a payload méretéhez viszonyítva szórásdiagramként, példaadatokkal."
- **Proportion** — "Mutassa a leggyakrabban használt nyelveimet aránysávként: Kotlin 49,64%, JavaScript 23,73%, TypeScript 11,64%, Java 8,92%, Python 6,06%. Használjon példaadatokat."
- **Bar gauge** — "Mutassa a szabad lemezterületet kötetenként (sda1-től sda7-ig) bar gauge-ként GB-ban. Használjon példaadatokat."
- **HTML**: "Adjon hozzá egyedi HTML-kártyát színátmenetes háttérrel, amely 86 %-ként mutatja a kiadás készültségét egy folyamatjelző sávval és 12/14 sikeres ellenőrzéssel. Használjon példaadatokat."
- **Text** — "Adjon hozzá egy szövegwidgetet markdown ellenőrzőlistával (egy bejelölt elem, kettő bejelöletlen), vagy listázza az 5 legújabb oktatóvideót csökkenő sorrendben (5-től 1-ig) YouTube-linkekkel — minden sor előtt adjon meg egy kifejezett számot (`5. Title`, `4. Title`, …)."

## Kapcsolódó

- [Irányítópult lap](../tabs/dashboard-tab.md) — widgetek létrehozása és elrendezése
- [Kimeneti csomópont](output-node.md) — terminál csomópont a normál workflow-khoz
