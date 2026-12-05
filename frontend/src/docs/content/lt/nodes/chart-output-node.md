# Diagramos išvestis

**Diagramos išvestis** (Chart Output) mazgas yra galinis [valdymo pulto valdiklio](../tabs/dashboard-tab.md) workflow mazgas. Jis paima priešingų mazgų sukurtas eilutes ir paverčia jas standartizuotu diagramos payload, kurį atvaizduoja valdymo pultas.

## Apžvalga

| Ypatybė | Vertė |
|----------|-------|
| Įvestys | 1 |
| Išvestys | 0 (galinis) |
| Išvestis | Standartizuotas diagramos payload |

Padėkite šį mazgą **paskutinį** valdymo pulto valdiklio workflow. Objektų ryšiams prieš jį esantis mazgas sukuria grafų objektą (žr. [Objekto ryšiai](#entity-relationships-db)). Kitos duomenimis pagrįstos diagramos naudoja eilučių objektų masyvą, pavyzdžiui:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Kai turite tik pavyzdinius duomenis (be tikro šaltinio), sukurkite šias eilutes su **Set** mazgu, naudodami `$array(dict(...), dict(...))` — pavyzdžiui `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Nenaudokite** `${...}` ar vienkartinių `{...}` objektų literalų; Heym kuria objektus tik su `dict(key=value)`.

## Parametrai

| Parametras | Tipas | Aprašymas |
|-----------|------|-------------|
| `label` | string | Mazgo identifikatorius (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` arba `hitl` |
| `orientation` | string | `vertical` arba `horizontal` (tik juostinėms diagramoms) |
| `dataPath` | string | Taškinis kelias į eilučių masyvą (arba grafų objektą `erDiagram`) priešingo mazgo išvestyje (pvz., `data` arba `result.items`). Palikite tuščią, kad būtų aptikta automatiškai. |
| `labelField` | string | Eilutės raktas, naudojamas kaip kategorijos žymė (pie/bar/line) |
| `valueField` | string | Eilutės raktas, naudojamas kaip skaitinė reikšmė (pie/bar/line/numeric/gauge) |
| `series` | array | Pasirinktinis kelių serijų aprašas `[{ "name": "Sent", "field": "sent" }]` bar/line (pakeičia `valueField`) |
| `columns` | array | Pasirinktinis `table` stulpelių sąrašas (pagal numatytuosius nustatymus — pirmosios eilutės raktai) |
| `statusColumn` | string | Pasirinktinis `table` stulpelis, atvaizduojamas kaip spalvoti [būsenos žetonai](#status-chips). Jis turi būti vienas iš rodomų stulpelių. |
| `statusTones` | object | Pasirinktinis atvaizdavimas nuo statuso reikšmės iki tono (`success`, `attention`, `failure`, `waiting`, `neutral`) reikšmėms, kurių neapima numatytieji nustatymai |
| `linkColumn` | string | Pasirinktinis `table` stulpelis, kurio langeliuose yra URL, rodomas kaip [nuorodos mygtukas](#link-buttons), atidarantis jį naujame skirtuke. Jis turi būti vienas iš rodomų stulpelių. |
| `linkLabel` | string | Pasirinktinis nuorodos mygtuko tekstas. Paliktas tuščias, mygtukas rodo tik nuorodos piktogramą. |
| `xField` / `yField` | string | Eilučių raktai X ir Y skaitinėms ašims (scatter) |
| `min` / `max` | number | Skaitinis diapazonas `gauge` (numatytasis `0` / `100`) |
| `unit` | string | Pasirinktinis vienetas, rodomas prie `numeric` arba `gauge` reikšmės |
| `text` | string | Statinis markdown pranešimas `text` diagramos tipui (be išraiškų). Palikite tuščią ir nustatykite `valueField`, kad būtų atvaizduotas dinaminis pranešimas, paimtas iš priešingų duomenų. |
| `html` | string | HTML šablonas `html` diagramos tipui. `$nodeLabel.field` išraiškos užpildomos kaip [HTML išvesties atvaizdavimo](./html-output-mapper-node.md) mazge. Palikite tuščią ir nustatykite `valueField`, kad būtų rodomas prieš srovę sukurtas HTML. |
| `title` | string | Pasirinktinė diagramos antraštė |
| `hitlWorkflowId` | string | Tik `hitl`. Rodyti tik šio workflow peržiūras. Palikta tuščia, valdiklis rodo visas peržiūras. |
| `hitlNodeId` | string | Tik `hitl`. Susiaurinti `hitlWorkflowId` iki vieno veiksmo: Agent su žmogaus peržiūra arba Slack patvirtinimo, mygtukų ar formos veiksmo. |

### Išraiškos nustatymuose

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` ir `linkLabel` priima `$` nuorodas, užpildomas valdikliui veikiant, kaip ir `html`. Pavyzdžiui, `"title": "Orders for $page.record"` išsamiajame puslapyje arba gauge `max`, lygus `$stats.target` iš priešingo Set mazgo, pavadinto `stats`, kuris vis tiek skaitomas kaip skaičius. Tekstas, kuris nėra nuoroda, pvz., `$5` ar `$PATH`, lieka toks, koks parašytas.

`text` yra išimtis: tai statinis markdown pranešimas, nepriimantis išraiškų, nes tekstinio valdiklio žymės langeliai jį redaguoja. Norėdami rodyti pranešimą, sukurtą prieš srovę, palikite `text` tuščią ir nustatykite `valueField`.

## Diagramų tipai

- **bar / line / area / pie** — kategorinės diagramos, valdomos `labelField` + `valueField` (arba `series` kelių serijų bar/line/area). `area` yra užpildyta tendencijų diagrama.
- **table** — neapdorotos eilutės atvaizduojamos kaip slenkama lentelė pagal `columns`. Vienas stulpelis gali būti atvaizduotas kaip [būsenos žetonai](#status-chips), o eilutės gali atidaryti [išsamios informacijos puslapį](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — viena KPI reikšmė iš pirmosios eilutės su pasirinktiniu `unit`.
- **gauge** — viena reikšmė, rodoma `min`–`max` diapazone (pvz., procentas). Naudoja `valueField`.
- **scatter** — X/Y taškai iš `xField` ir `yField` koreliacijos grafikams.
- **proportion** — viena horizontali juosta, padalyta į dalis su procentų legenda (pvz., kalbų pasiskirstymas). Naudoja `labelField` + `valueField`.
- **barGauge** — vienas horizontalus matuoklis kiekvienai eilutei su raudonai→žaliai gradientu ir reikšme (pvz., laisva vieta diske). Naudoja `labelField` + `valueField`, pasirinktinius `unit` ir `max` (pagal numatytuosius nustatymus didžiausia eilutės reikšmė).
- **gantt** — užduočių grafikai su datomis, eiga ir priklausomybėmis; žr. [Ganto grafikai](#gantt-schedules).
- **erDiagram** — duomenų bazės objektai, laukai, raktai ir ryšiai; žr. [Objekto ryšiai](#entity-relationships-db).
- **text** — markdown pranešimas (pvz., statuso pastaba kaip „Paskutinis vykdymas 19:47“). Įdėkite markdown į `text`, kad pranešimas būtų statinis, arba palikite `text` tuščią ir nustatykite `valueField`, kad būtų atvaizduota prieš srovę sukurta eilutė. Palaiko antraštes, paryškinimą/kursyvą, [sąrašus](../nodes/chart-output-node.md#interactive-task-lists), nuorodas ir tiesioginį kodą.
- **html**: jūsų pačių HTML, CSS ir JavaScript, atvaizduojami smėlio dėžės rėmelyje; žr. [HTML valdikliai](#html-widgets).
- **hitl** — jūsų laukiančių žmogaus peržiūrų karuselė. Antraštė rodo `1/n pending`; kairioji rodyklė išjungta pirmoje kortelėje, o dešinioji — paskutinėje. Workflow pavadinimas atidaro tą vykdymą drobėje. **Approve**, **Request changes** ir **Reject** išsprendžia peržiūrą, o istorijos piktograma šalia valdiklio pavadinimo atidaro tą vykdymą istorijos dialoge tame pačiame puslapyje. Šis diagramos tipas nepaiso priešingų eilučių, todėl valdiklio workflow yra tik Diagramos išvesties mazgas. Kiekvienas prisijungęs asmuo mato peržiūras workflow, kuriuos valdo. Pasirinkite **Workflow** (ir **Select agent**, kai jame yra keli peržiūros veiksmai) mazgo ypatybėse arba valdiklio nustatymuose, kad būtų rodomos to workflow peržiūros, visiems, kas gali jį atidaryti; žr. [HITL valdikliai](../tabs/dashboard-tab.md#hitl-widgets).

### Ganto grafikai

Pasirinkite **Gantt** (`gantt`) projektų grafikams ir užduočių laiko juostoms. Nustatykite `dataPath` į užduočių masyvą, pvz., `tasks`. Eilutės naudoja fiksuotus laukų pavadinimus:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` ir `end` priima ISO datas arba datas su laiku. Reikšmės be laiko juostos naudoja UTC; laiko juostų poslinkiai konvertuojami į UTC. `end` turi būti tą pačią ar vėlesnę dieną nei `start`. `progress` yra pasirinktinis (0–100, numatytasis 0); `dependencies` turi esamų užduočių ID. ID turi būti unikalūs. Užveskite pelę ant užduoties, kad pamatytumėte visas jos datas, eigą ir priklausomybes. Didelės diagramos slenkamos valdiklio viduje. Priimama ne daugiau kaip 500 užduočių.

Pavyzdiniams duomenims Set atvaizdavimas, pavadintas `tasks`, gali naudoti `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Prijunkite jį prie Diagramos išvesties su `chartType: "gantt"` ir `dataPath: "tasks"`. Susiekite šaltinio stulpelius su šiais fiksuotais pavadinimais naudodami Set mazgą; `labelField` ir `valueField` nenaudojami.

### Objekto ryšiai (DB)

Pasirinkite **Entity relationships (DB)** (`erDiagram`) duomenų bazių schemoms ir objektų ryšiams. Nustatykite `dataPath` į grafų **objektą**, pvz., `graph`, kuriame yra abu masyvai:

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

Laukai turi `name`, pasirinktinį `type` ir pasirinktinį `key` (`PK`, `FK`, `PK/FK` arba tuščią). Ryšiai nurodo esamų objektų ID; pasirinktiniai `sourceField` ir `targetField` pritvirtina ryšį prie įvardytų laukų. `cardinality` priima `one-to-one`, `one-to-many` (numatytasis), `many-to-one` arba `many-to-many`. Objektų ID ir laukų pavadinimai kiekviename objekte turi būti unikalūs. Priimama ne daugiau kaip 100 objektų, 100 laukų vienam objektui ir 500 ryšių.

Su Set mazgu sukurkite `graph` naudodami `$dict(entities=array(dict(...)), relations=array(dict(...)))`; naudokite `chartType: "erDiagram"` ir `dataPath: "graph"`. Tai pateiktos schemos vizualizacija; ji automatiškai neapžiūri veikiančios duomenų bazės.

Abu tipai rodomi **Add widget** su peržiūra ir drobės mazgo diagramos tipo selektoriuje. Heym Work gali pasiūlyti šiuos tipus, kai aprašote grafiką ar duomenų bazės schemą, nubraižydamas siūlomas užduotis ar objektus prieš kuriant puslapį.

### Interaktyvūs užduočių sąrašai

Naudokite GitHub stiliaus markdown užduočių sąrašo sintaksę statiniame `text` lauke:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Valdymo pulte](../tabs/dashboard-tab.md) žymės langeliai atvaizduojami kaip spaudžiami valdikliai (tinka tamsiam ir šviesiam režimui). Perjungus žymės langelį atnaujinamas valdiklio workflow `text` laukas (išsamiajame puslapyje — to įrašo kontrolinis sąrašas) ir išsaugomas po atnaujinimų.

**Tiesioginis redagavimas:** dukart spustelėkite užduoties elemento žymę, kad redaguotumėte vietoje. Paspauskite Enter arba spustelėkite kitur, kad išsaugotumėte; paspauskite Escape, kad atšauktumėte. Visiškai išvalykite žymę, kad pašalintumėte tą elementą iš sąrašo.

**Nuorodos užduočių elementuose:** kai žymėje yra markdown nuoroda (`[title](url)`), spustelėjus nuorodą atidaromas URL neperjungiant žymės langelio. Norėdami perjungti, spustelėkite kitur eilutėje.

**Tik statinis tekstas:** interaktyvumas reikalauja GFM užduočių sąrašo sintaksės (`- [ ]` / `- [x]`). Paprasti dinaminiai statuso pranešimai be užduočių elementų lieka tik skaitomi. Valdymo pulte, atidarytame be įrašo, kai markdown ateina iš `valueField`, pirmas perjungimas nukopijuoja jį į statinį `text` lauką, kad pakeitimai išliktų.

**Išsamiajame puslapyje:** valdymo pulte, atidarytame su įrašu (žr. [Išsamios informacijos puslapiai](#detail-pages-pagerecord)), žymės ir pakeitimai išsaugomi tik tam įrašui. Pirmas žymėjimas įraše pradedamas nuo to, ką rodo jo puslapis, įskaitant `text` jau išsaugotus žymėjimus; po to įrašas rodo savo kontrolinį sąrašą, o ne apskaičiuotą markdown, nesvarbu, ar jis atėjo iš `text`, ar `valueField`. Workflow `text` ir `valueField` nesikeičia, todėl valdymo pultas be įrašo ir visi kiti įrašai rodo tai, ką rodė. Įrašas, kurio niekas dar nepažymėjo, rodo tą patį, ką anksčiau.

Heym saugo šiuos kontrolinius sąrašus Diagramos išvesties mazge kaip `recordData`, po vieną įrašą kiekvienam įrašui (`{"ACME-1": {"text": "- [x] Call"}}`). Jį rašo tik žymės langelių žymėjimai ir pakeitimai: išsaugojimas iš drobės, AI patikslinimas, atšaukimas ar redagavimo istorija išsaugo išsaugotą reikšmę, o workflow, kurį skaito AI, jo neįtraukia.

### Numeruoti sąrašai

Tekstiniai valdikliai atvaizduoja markdown **išsaugodami aiškius eilučių numerius**. Prieš kiekvieną eilutę įrašykite norimą rodyti numerį (pvz., `9.`, `8.`, `7.`). Heym nepernumeruoja eilučių už jus.

**Kodėl aiškūs numeriai?** Standartiniai markdown tvarkomieji sąrašai (`1.`, `2.`, `3.`) tampa HTML `<ol>` sąrašais, kurie skaičiuoja tik **aukštyn** nuo pirmo numerio. Sąrašas, parašytas kaip `9.` / `8.` / `7.`, įprastame markdown atvaizdavime būtų rodomas kaip `9`, `10`, `11`. Kiekvienos eilutės pradėjimas numatytu numeriu to išvengia.

**Mažėjantys sąrašai (pvz., naujausi pirmi):** sukurkite markdown workflow cikle ir apskaičiuokite rodomą numerį kiekvienam elementui:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Įprastas šablonas:

1. Gaukite arba sukurkite elementų masyvą (pvz., HTTP → `body.videos`).
2. [Loop](./loop-node.md) per masyvą; kūne naudokite [Variable](./variable-node.md) su `.add()`, kad kiekvienoje iteracijoje pridėtumėte vieną numeruotą eilutę.
3. Po ciklo **done** šakos [Set](./set-node.md) pritaikykite `join("\n")` sukauptam masyvui (arba atitikmenį) į vieną markdown eilutę.
4. Nukreipkite **Chart Output** `valueField` į tą eilutę (arba nustatykite statinį `text`).

Eilutės išraiškos pavyzdys ciklo viduje (žymė `processVideos`, elementai su `title` ir `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Gautas markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Paprastam didėjančiam sąrašui nuo 1 arba prieš kiekvieną eilutę įrašykite numerį (`1.`, `2.`, `3.`), arba naudokite ciklą su `$loop.index + 1`. Naudokite [punktų sąrašus](#interactive-task-lists) (`- item`), kai numerių nereikia.

## HTML valdikliai

Pasirinkite **HTML** (`html`) kortelei, kurios nepiešia joks kitas diagramos tipas. Įdėkite žymėjimą į `html`. Jo `$nodeLabel.field` išraiškos sprendžiamos lygiai taip pat kaip [HTML išvesties atvaizdavimo](./html-output-mapper-node.md) mazge, todėl šablonas perkeliamas tarp puslapio ir valdiklio nepakitęs. Norėdami rodyti prieš srovę sukurtą HTML, pavyzdžiui, [LLM](./llm-node.md) mazgo atsakymą, palikite `html` tuščią ir nustatykite `valueField` (ir `dataPath`, kai eilutės įdėtos).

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

### Veiksmo išvestis

Pradinė HTML Diagramos išvestis turi vieną **Action** ryšį dešinėje. Prijunkite jį prie pirmo veiksmo, kuris turi vykti, kai kas nors sąveikauja su kortele. Diagramos išvesties mazgai, pasiekti per tą šaką, turi naudoti HTML tipą ir užbaigti savo kelius.

Kortelei su žyme `colorChanger` sujunkite **Action → Switch**. Prijunkite atvejį `color_change` prie **HTTP → Chart Output (HTML)**, o atvejį `redraw` tiesiogiai prie jo paties HTML Diagramos išvesties. HTML šablone siųskite įvykį iš savo mygtuko paspaudimo apdorojimo.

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

- `message` yra jūsų pasirinktas tekstas, iki 1 024 simbolių. Įdėkite **Switch** iš karto po Action ryšio ir naudokite `$colorChanger.message`, kad nukreiptumėte pranešimus, tokius kaip `color_change` ir `redraw`, į jų pačių kelius.
- `data` gali būti objektas, masyvas, eilutė, skaičius, loginė reikšmė arba `null`. Skaitykite jį kaip `$colorChanger.data` arba naudokite `$colorChanger.data.color` ypatybei. Iškvieskite `window.heym.action(null, data)`, kad siųstumėte tik duomenis. Serveris priima iki 64 KiB JSON duomenų.
- [HTTP mazgas](./http-node.md) vykdo užklausą serveryje su workflow kredencialais. HTML Diagramos išvestis gali parodyti atsakymą naudodama `$request.body`, jei HTTP mazgas pavadintas `request`. Grąžintame HTML esantys mygtukai siunčia įvykius atgal į pradinės diagramos Action ryšį. Šaka, kuri negrąžina HTML, kortelę palieka tokią, kokia buvo.

Workflow JSON nustatykite `sourceHandle` briaunoje, kylančioje iš pradinio HTML mazgo.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action šaka pradedama tik veiksmo metu. Atidarius ar atnaujinus valdymo pultą, vykdomas pradinis atvaizdavimas. Kiekvienas veiksmas pradeda naują vykdymą, naudodamas valdymo pulto savininko workflow prieigą. Veiksmo atsakymas rodomas jį išsiuntusiam žiūrovui. Išsamiajame puslapyje šaka taip pat gauna `$page.record`. Traktuokite pranešimą ir duomenis kaip žiūrovo įvestį.

### Smėlio dėžė

Valdymo pultas rodo HTML `<iframe sandbox="allow-scripts">` su sava turinio saugos politika. Valdiklio turinys gali ateiti iš duomenų, kuriuos valdo kiti, pavyzdžiui, lentelės eilutės, HTTP atsakymo ar LLM atsakymo, todėl rėmelis laiko jį atokiai nuo valdymo pultą peržiūrinčio asmens:

| Veikia | Blokuojama |
|-------|---------|
| Tiesioginis `<style>`, `<script>` ir SVG | Heym slapukai, localStorage ir sesija: rėmelis turi nepermatomą kilmę |
| Stiliai, scenarijai, vaizdai ir šriftai per `https:` ir `data:` URL | `fetch`, XHR, WebSocket, EventSource ir beaconai |
| Nuorodos, atsidarančios naujame skirtuke (tik http(s) URL ir keliai Heym viduje) | Formos, iššokantys langai, dialogai, atsisiuntimai ir naršymas Heym skirtuke |
| Animacijos ir laikmačiai | Įdėti rėmeliai, worker'iai, papildiniai ir `<base>` |

Rėmelis gauna pradines reikšmes per išraiškas, tokias kaip `$stats.open`. [Action šaka](#action-output) gali pateikti atnaujintą HTML po sąveikos Heym valdymo pulte. Rėmelis seka valdymo pulto šviesią ar tamsią temą per `color-scheme`, turi permatomą foną ir slenkasi, kai turinys aukštesnis už valdiklį. Tos pačios smėlio dėžės taisyklės taikomos [Heym Work](../reference/heym-work.md) puslapiuose.

## Būsenos žetonai

`table` gali rodyti vieną stulpelį kaip spalvotus žetonus. Nustatykite **Status column** mazgo ypatybėse (arba `statusColumn` DSL) į stulpelio pavadinimą. Kiekviena reikšmė gauna vieną iš penkių tonų, o įprasti žodžiai gauna jį be konfigūracijos:

| Tonas | Numatytieji žodžiai |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | viskas kita |

Atitikimas nepaiso didžiųjų/mažųjų raidžių, `_` ir `-`, todėl `IN_PROGRESS` ir `in-progress` abu yra `waiting`. Pridėkite **Status tones** kitoms reikšmėms; įrašas pakeičia numatytąjį tos reikšmės toną:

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

Serveris kiekvieną reikšmę paverčia jos tonu, todėl Heym ir Heym Work rodo tas pačias spalvas.

## Nuorodų mygtukai

`table` gali paversti vieną stulpelį mygtukais, atidarančiais nuorodą. Nustatykite **Link column** mazgo ypatybėse (arba `linkColumn` DSL) į stulpelį, kurio langeliuose yra URL, ir pasirinktinai **Link button text** (`linkLabel`). Kiekvienas langelis tampa mygtuku, kuris atidaro jo URL naujame skirtuke. Be mygtuko teksto mygtukas rodo tik nuorodos piktogramą:

| Langelio reikšmė | Atidaroma |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Kita svetainė naujame skirtuke |
| `/dashboards` | Puslapis Heym viduje naujame skirtuke |

Tik `http://` ir `https://` adresai bei keliai, prasidedantys vienu `/`, tampa mygtukais. Bet kuri kita reikšmė, pvz., `javascript:` ar `//host`, lieka paprastu tekstu, o tuščias langelis nieko nerodo.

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

Mygtukas veikia šalia [eilutės nuorodos](../tabs/dashboard-tab.md#detail-pages): spustelėjus mygtuką, jo nuoroda atidaroma naujame skirtuke, o spustelėjus bet kur kitur eilutėje vis tiek atidaromas išsamios informacijos puslapis.

## Išsamios informacijos puslapiai: `$page.record`

Valdymo pultas, atidarytas su `?record=<value>`, vykdo kiekvieną valdiklio workflow su ta reikšme kaip `$page.record`. Lentelės eilutės nuoroda atidaro tokį puslapį; žr. [Išsamios informacijos puslapiai](../tabs/dashboard-tab.md#detail-pages). Valdymo pulte, atidarytame be įrašo, ir išraiškos dialoge `$page.record` yra null. Mazgas su žyme `page` turi pirmenybę prieš jį.

Naudokite jį vienam įrašui, apie kurį yra puslapis, gauti, pavyzdžiui, [HTTP](./http-node.md) mazge:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` yra paties spustelėtos eilutės reikšmė, pvz., `V-1002`, o ne objektas su laukais. Norėdami rasti tą įrašą [DataTable](./datatable-node.md), filtruokite jo įrašo stulpelį pagal reikšmę: operacija `find` su filtru `{"vendor_id": "$page.record"}`. Kelias, pvz., `$page.record.id`, nieko neišsprendžia, todėl valdiklyje, kurį AI kuria ar tikslina, tie laukai pašalinami ir vietoj jų skaitomas `$page.record`.

Reikšmė ateina iš URL, kurį gali redaguoti kiekvienas. Valdymo pultas priima tik jo įrašo formato reikšmes (pagal numatytuosius nustatymus raidės, skaitmenys, `-`, `_` ir `.`), bet vis tiek traktuokite ją kaip nepatikimą įvestį: perduokite ją ten, kur mazgas išvengia verčių įterpimo, pvz., HTTP užklausos parametrui ar [DataTable](./datatable-node.md) bei ClickHouse filtro reikšmei, ir niekada nekurkite užklausos teksto jungdami eilutes su ja. Valdikliai vis tiek veikia kaip valdymo pulto savininkas, kas bebūtų atidaręs puslapį.

## Kaip sprendžiami duomenys

1. Jei `dataPath` nustatytas, mazgas seka tą taškinį kelią į priešingo mazgo išvestį.
2. Kitu atveju jis ieško masyvo: viršutinio lygio sąrašo, `data` masyvo ar pirmo sąrašo tipo lauko.
3. Eilutės tiesiai iš [Data Table](./datatable-node.md) mazgo (`{id, data, created_at}`) skaitomos su jų stulpeliais viršutiniame lygyje šalia `id`, todėl `labelField`, `valueField` ir `columns` įvardija pačios lentelės stulpelius.
4. `table` atveju kiekviena eilutė tampa lentelės eilute pagal `columns` (arba pirmosios eilutės raktus). Su `statusColumn` payload taip pat perduoda kiekvienos to stulpelio reikšmės toną, o su `linkColumn` — nuorodos stulpelį ir mygtuko tekstą.
5. `numeric` ir `gauge` atveju reikšmė imama iš `valueField` pirmoje eilutėje (arba pirmo skaitinio lauko).
6. `scatter` atveju kiekviena eilutė tampa `[xField, yField]` tašku.
7. `text` atveju pranešimas imamas iš `valueField` pirmoje eilutėje, kai nustatytas, kitu atveju iš statinės `text` konfigūracijos (kitu atveju iš pirmos pirmosios eilutės eilutės tipo lauko).
8. `html` atveju žymėjimas yra `html` šablonas, kai nustatytas, kitu atveju `valueField` pirmoje eilutėje. Skirtingai nuo `text`, jis niekada neatsarginėja į kitą eilutės tipo lauką.

## Pavyzdys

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

Matuoklis (viena reikšmė prieš diapazoną):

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

Sklaida (X/Y taškai):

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

Proporcija (viena juosta, padalyta pagal dalį + procentų legenda):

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

Plotas (užpildyta kelių serijų tendencija):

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

Juostinis matuoklis (kiekvienai eilutei gradientinis matuoklis su reikšmėmis):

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

Tekstas (statinis markdown pranešimas — priešingų eilučių nereikia):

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

Tekstas (dinaminis — pranešimo eilutė sukuriama prieš srovę ir paimama per `valueField`):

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

HTML (pasirinktinė kortelė; reikšmės ateina iš priešingų išraiškų):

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

## Pavyzdiniai AI promptai

Generuojant valdiklį su **AI**, tokie promptai aiškiai atvaizduojami į kiekvieną tipą:

- **Bar** — „Rodykite mėnesio pajamas per pastaruosius 6 mėnesius kaip vertikalią juostinę diagramą su pavyzdiniais duomenimis.“
- **Line** — „Nubraižykite dienos aktyvių vartotojų skaičių per pastarąsias 14 dienų kaip linijinę diagramą.“
- **Area** — „Rodykite atminties ir CPU naudojimą per pastarąsias 24 valandas kaip ploto diagramą su dviem serijomis. Naudokite pavyzdinius duomenis.“
- **Pie** — „Išskaidykite vykdymo statusą (success, error, cancelled) kaip skritulinę diagramą.“
- **Table** — „Rodykite 10 dažniausiai vykdomų workflow kaip slenkamą lentelę su stulpeliais name ir runs. Naudokite pavyzdinius duomenis.“
- **Numeric** — „Rodykite šiandienos bendrą workflow vykdymų skaičių kaip vieną KPI su vienetu 'runs'. Naudokite pavyzdinius duomenis.“
- **Gauge** — „Rodykite dabartinį CPU naudojimą kaip matuoklį nuo 0 iki 100 procentų.“
- **Scatter** — „Nubraižykite užklausos delsą pagal payload dydį kaip sklaidos diagramą su pavyzdiniais duomenimis.“
- **Proportion** — „Rodykite mano dažniausiai naudojamas kalbas kaip proporcijų juostą: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Naudokite pavyzdinius duomenis.“
- **Bar gauge** — „Rodykite laisvą disko vietą kiekvienam tomui (sda1–sda7) kaip juostinį matuoklį GB. Naudokite pavyzdinius duomenis.“
- **HTML**: „Pridėkite HTML kortelę su gradientiniu fonu, kuri rodo leidimo pasirengimą kaip 86 % su eigos juosta ir 12 iš 14 sėkmingų patikrinimų. Naudokite pavyzdinius duomenis.“
- **Text** — „Pridėkite tekstinį valdiklį su markdown kontroliniu sąrašu (vienas pažymėtas elementas, du nepažymėti) arba išvardykite 5 naujausius mokomuosius vaizdo įrašus mažėjimo tvarka (5. iki 1.) su YouTube nuorodomis — prieš kiekvieną eilutę įrašykite aiškų numerį (`5. Title`, `4. Title`, …).“

## Susiję

- [Valdymo pulto skirtukas](../tabs/dashboard-tab.md) — kurkite ir išdėstykite valdiklius
- [Išvesties mazgas](output-node.md) — galinis mazgas įprastiems workflow
