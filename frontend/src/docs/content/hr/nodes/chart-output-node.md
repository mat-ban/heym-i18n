# Izlaz grafikona

**Chart Output** čvor je završni čvor workflowa [dashboard widgeta](../tabs/dashboard-tab.md). Prima retke koje proizvode uzvodni čvorovi i pretvara ih u standardizirani chart payload koji dashboard prikazuje.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 1 |
| Izlazi | 0 (završni) |
| Izlaz | Standardizirani chart payload |

Postavite ovaj čvor **posljednji** u workflow dashboard widgeta. Za entity relationships čvor prije njega proizvodi objekt grafa (pogledajte [Entity relationships](#entity-relationships-db)). Ostali grafikoni temeljeni na podacima koriste polje objekata redaka, na primjer:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Kada imate samo ogledne/pokazne podatke (bez stvarnog izvora), proizvedite te retke čvorom **Set** koristeći `$array(dict(...), dict(...))` — na primjer `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Nemojte** koristiti `${...}` ni gola `{...}` polja; Heym stvara objekte samo s `dict(key=value)`.

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `label` | string | Identifikator čvora (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` ili `hitl` |
| `orientation` | string | `vertical` ili `horizontal` (samo za bar grafikone) |
| `dataPath` | string | Putanja s točkama do polja redaka (ili objekta grafa za `erDiagram`) unutar uzvodnog izlaza (npr. `data` ili `result.items`). Ostavite prazno za automatsko otkrivanje. |
| `labelField` | string | Ključ retka koji se koristi kao oznaka kategorije (pie/bar/line) |
| `valueField` | string | Ključ retka koji se koristi kao numerička vrijednost (pie/bar/line/numeric/gauge) |
| `series` | array | Neobavezna definicija više serija `[{ "name": "Sent", "field": "sent" }]` za bar/line (nadjačava `valueField`) |
| `columns` | array | Neobavezan popis stupaca za `table` (zadano: ključevi prvog retka) |
| `statusColumn` | string | Neobavezan stupac `table` koji se prikazuje kao obojene [statusne oznake](#status-chips). Mora biti jedan od prikazanih stupaca. |
| `statusTones` | object | Neobavezna mapa vrijednosti statusa u ton (`success`, `attention`, `failure`, `waiting`, `neutral`) za vrijednosti koje nisu pokrivene zadanim postavkama |
| `linkColumn` | string | Neobavezan stupac `table` čije ćelije sadrže URL, koji se prikazuje kao [gumb poveznice](#link-buttons) i otvara se u novoj kartici. Mora biti jedan od prikazanih stupaca. |
| `linkLabel` | string | Neobavezan tekst gumba poveznice. Ako ostane prazno, gumb prikazuje samo ikonu poveznice. |
| `xField` / `yField` | string | Ključevi redaka za numeričke osi X i Y (scatter) |
| `min` / `max` | number | Numerički raspon za `gauge` (zadano `0` / `100`) |
| `unit` | string | Neobavezna jedinica koja se prikazuje uz vrijednost `numeric` ili `gauge` |
| `text` | string | Statična markdown poruka za tip grafikona `text` (bez izraza). Ostavite prazno i postavite `valueField` kako bi se prikazala dinamička poruka izvedena iz uzvodnih podataka. |
| `html` | string | HTML predložak za tip grafikona `html`. Izrazi `$nodeLabel.field` popunjavaju se kao u [HTML output mapperu](./html-output-mapper-node.md). Ostavite prazno i postavite `valueField` za prikaz HTML-a koji se generira uzvodno. |
| `title` | string | Neobavezan naslov grafikona |
| `hitlWorkflowId` | string | Samo `hitl`. Prikazuje samo preglede tog workflowa. Ako ostane prazno, widget prikazuje sve preglede. |
| `hitlNodeId` | string | Samo `hitl`. Ograničava `hitlWorkflowId` na jedan korak: Agent s ljudskim pregledom ili korak odobrenja, gumba ili obrasca u Slacku. |

### Izrazi u postavkama

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` i `linkLabel` prihvaćaju reference `$`, koje se popunjavaju kada se widget izvršava, kao i `html`. Na primjer `"title": "Orders for $page.record"` na stranici pojedinosti ili gauge `max` s vrijednošću `$stats.target` iz uzvodnog Set čvora nazvanog `stats`, što se i dalje čita kao broj. Tekst koji nije referenca, poput `$5` ili `$PATH`, ostaje nepromijenjen.

`text` je iznimka: to je statična markdown poruka i ne prihvaća izraze jer ga uređuje tekstualni okvir text widgeta. Da biste prikazali poruku koja se generira uzvodno, ostavite `text` prazno i postavite `valueField`.

## Vrste grafikona

- **bar / line / area / pie** — kategorijski grafikoni vođeni `labelField` + `valueField` (ili `series` za višeserijske bar/line/area). `area` je ispunjeni grafikon trenda.
- **table** — sirovi retci prikazani kao tablica s mogućnošću pomicanja koristeći `columns`. Jedan stupac može se prikazati kao [statusne oznake](#status-chips), a retci mogu otvoriti [stranicu pojedinosti](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — jedna KPI vrijednost iz prvog retka, s neobaveznom `unit`.
- **gauge** — jedna vrijednost prikazana u odnosu na raspon `min`–`max` (npr. postotak). Koristi `valueField`.
- **scatter** — X/Y točke iz `xField` i `yField` za grafikone korelacije.
- **proportion** — jedna vodoravna traka podijeljena na dijelove s legendom postotaka (npr. raščlamba jezika). Koristi `labelField` + `valueField`.
- **barGauge** — vodoravni gauge po retku s gradijentom crveno→zeleno i vrijednošću (npr. slobodan prostor na disku). Koristi `labelField` + `valueField`, neobavezne `unit` i `max` (zadano: najveća vrijednost retka).
- **gantt** — rasporedi zadataka s datumima, napretkom i ovisnostima, pogledajte [Gantt rasporedi](#gantt-schedules).
- **erDiagram** — entiteti baze podataka, polja, ključevi i odnosi, pogledajte [Entity relationships](#entity-relationships-db).
- **text** — markdown poruka (npr. statusna bilješka poput "Last execution at 19:47"). Stavite markdown u `text` za statičnu poruku ili ostavite `text` prazno i postavite `valueField` za prikaz niza koji se generira uzvodno. Podržava naslove, podebljano/kurziv, [popise](../nodes/chart-output-node.md#interactive-task-lists), poveznice i inline kod.
- **html**: vlastiti HTML, CSS i JavaScript koji se prikazuje u sandboxed okviru; pogledajte [HTML widgeti](#html-widgets).
- **hitl** — vrtuljak vaših ljudskih pregleda na čekanju. Zaglavlje prikazuje `1/n pending`; lijeva strelica onemogućena je na prvoj kartici, a desna na posljednjoj. Naziv workflowa otvara to izvršavanje na platnu. **Approve**, **Request changes** i **Reject** rješavaju ga, a ikona povijesti uz naslov widgeta otvara to izvršavanje u dijalogu povijesti na istoj stranici. Ovaj tip grafikona zanemaruje uzvodne retke, pa je workflow widgeta samo Chart Output čvor. Svaka povezana osoba vidi preglede u workflowima koje posjeduje. Odaberite **Workflow** (i **Select agent** kada ima više koraka pregleda) u svojstvima čvora ili postavkama widgeta kako bi se umjesto toga prikazali pregledi tog workflowa, svima koji ga mogu otvoriti; pogledajte [HITL widgeti](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt rasporedi

Odaberite **Gantt** (`gantt`) za rasporede projekata i vremenske crte zadataka. Postavite `dataPath` na polje zadataka, poput `tasks`. Retci koriste fiksna imena polja:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` i `end` prihvaćaju datume ili ISO vremenske oznake. Vrijednosti bez vremenske zone koriste UTC. Pomaci vremenske zone pretvaraju se u UTC. `end` mora biti na ili nakon `start`. `progress` je neobavezan (0–100, zadano 0). `dependencies` sadrži ID-jeve postojećih zadataka. ID-jevi moraju biti jedinstveni. Prijeđite pokazivačem preko zadatka za čitanje punih datuma, napretka i ovisnosti. Veliki grafikoni pomiču se unutar widgeta. Prihvaća se do 500 zadataka.

Za podatke oglednog primjera Set mapiranje nazvano `tasks` može koristiti `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Povežite ga s Chart Outputom s `chartType: "gantt"` i `dataPath: "tasks"`. Mapirajte izvorne stupce na ta fiksna imena pomoću Set čvora. `labelField` i `valueField` se ne koriste.

### Entity relationships (DB)

Odaberite **Entity relationships (DB)** (`erDiagram`) za sheme baza podataka i veze entiteta. Postavite `dataPath` na **objekt** grafa, poput `graph`, koji sadrži oba polja:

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

Polja imaju `name`, neobavezan `type` i neobavezan `key` (`PK`, `FK`, `PK/FK` ili prazno). Odnosi referenciraju postojeće ID-jeve entiteta. Neobavezni `sourceField` i `targetField` prikvačuju vezu na imenovana polja. `cardinality` prihvaća `one-to-one`, `one-to-many` (zadano), `many-to-one` ili `many-to-many`. ID-jevi entiteta i imena polja unutar svakog entiteta moraju biti jedinstveni. Prihvaća se do 100 entiteta, 100 polja po entitetu i 500 odnosa.

Set čvorom izgradite `graph` s `$dict(entities=array(dict(...)), relations=array(dict(...)))`. Koristite `chartType: "erDiagram"` i `dataPath: "graph"`. Ovo je vizualizacija sheme koju dostavljate. Ne pregledava automatski aktivnu bazu podataka.

Oba tipa pojavljuju se u izborniku **Add widget** s pretpregledom i u biraču tipa grafikona Chart Output čvora na platnu. Heym Work može predložiti ove tipove kada opišete vremensku crtu ili shemu baze podataka, skicirajući pretpreglede predloženih zadataka ili entiteta prije nego stvorite stranicu.

### Interaktivni popisi zadataka

Koristite GitHub stil markdown sintakse popisa zadataka u statičnom polju `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Na [Dashboardu](../tabs/dashboard-tab.md) potvrdni okviri prikazuju se kao klikabilni elementi (prijateljski za tamni i svijetli način). Uključivanje potvrdnog okvira ažurira polje `text` workflowa widgeta (na stranici pojedinosti popis zadataka tog zapisa) i ostaje spremljeno kroz osvježavanja.

**Inline uređivanje:** dvaput kliknite oznaku stavke zadatka da je uredite na mjestu. Pritisnite Enter ili kliknite drugdje za spremanje; pritisnite Escape za odustajanje. Izbrišite oznaku u cijelosti da biste uklonili tu stavku s popisa.

**Poveznice u stavkama zadataka:** kada oznaka sadrži markdown poveznicu (`[title](url)`), klik na poveznicu otvara URL bez uključivanja potvrdnog okvira. Kliknite drugdje u retku za uključivanje.

**Samo statični tekst:** interaktivnost zahtijeva GFM sintaksu popisa zadataka (`- [ ]` / `- [x]`). Obične dinamičke statusne poruke bez stavki zadataka ostaju samo za čitanje. Na dashboardu koji se otvara bez zapisa, kada markdown dolazi iz `valueField`, prvo uključivanje kopira ga u statično polje `text` kako bi promjene ostale spremljene.

**Na stranici pojedinosti:** na dashboardu koji se otvara sa zapisom (pogledajte [Stranice pojedinosti](#detail-pages-pagerecord)), oznake i uređivanja spremaju se samo za taj zapis. Prva oznaka na zapisu počinje od onoga što njegova stranica prikazuje, zajedno s oznakama već spremljenima u `text`; nakon toga zapis prikazuje vlastiti popis zadataka umjesto izračunatog markdowna, bilo da je došao iz `text` ili `valueField`. `text` i `valueField` workflowa ne mijenjaju se, pa dashboard bez zapisa i svaki drugi zapis zadržavaju ono što prikazuju. Zapis koji još nitko nije označio prikazuje isto kao prije.

Heym drži te popise zadataka na Chart Output čvoru kao `recordData`, jedan unos po zapisu (`{"ACME-1": {"text": "- [x] Call"}}`). Samo oznake i uređivanja potvrdnih okvira to zapisuju: spremanje s platna, AI fino podešavanje, vraćanje ili Edit History čuvaju spremljenu vrijednost, a workflow koji AI čita preskače je.

### Numerirani popisi

Text widgeti prikazuju markdown s **eksplicitno očuvanim brojevima redaka**. Dodajte svakom retku kao prefiks broj koji želite da se prikaže (npr. `9.`, `8.`, `7.`). Heym ne prenumerira retke umjesto vas.

**Zašto eksplicitni brojevi?** Standardni markdown numerirani popisi (`1.`, `2.`, `3.`) prevode se u HTML popise `<ol>`, koji broje **samo prema gore** od prvog broja. Popis napisan kao `9.` / `8.` / `7.` prikazao bi se kao `9`, `10`, `11` u uobičajenom markdown rendereru. Dodavanje željenog broja kao prefiksa svakom retku to izbjegava.

**Silazni popisi (npr. najnovije prvo):** izgradite markdown u workflow petlji i izračunajte broj pojavljivanja po stavci:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tipični obrazac:

1. Dohvatite ili generirajte polje stavki (npr. HTTP → `body.videos`).
2. [Loop](./loop-node.md) po polju; unutar tijela upotrijebite [Variable](./variable-node.md) s `.add()` za dodavanje jednog numeriranog retka po iteraciji.
3. Nakon grane **done** petlje, [Set](./set-node.md) `join("\n")` na akumulirano polje (ili ekvivalent) u jedan markdown niz.
4. Usmjerite **Chart Output** `valueField` na taj niz (ili postavite statični `text`).

Primjer izraza retka unutar petlje (oznaka `processVideos`, stavke s `title` i `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Rezultirajući markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Za jednostavan uzlazni popis koji počinje od 1, dodajte svakom retku prefiks (`1.`, `2.`, `3.`) ili upotrijebite petlju s `$loop.index + 1`. Upotrijebite [popise s kuglicama](#interactive-task-lists) (`- item`) kada vam brojevi nisu potrebni.

## HTML widgeti

Odaberite **HTML** (`html`) za karticu koju nijedan drugi tip grafikona ne crta. Stavite oznake u `html`. Izrazi `$nodeLabel.field` u njima razrješavaju se točno kao na [HTML output mapper](./html-output-mapper-node.md) čvoru, pa se predložak može prenijeti između stranice i widgeta bez promjena. Za prikaz HTML-a koji se generira uzvodno, poput odgovora [LLM](./llm-node.md) čvora, ostavite `html` prazno i postavite `valueField` (s `dataPath` kada su retci ugniježđeni).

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

Početni HTML Chart Output ima jednu **Action** vezu s desne strane. Povežite je s prvim korakom koji treba izvršiti kada netko interagira s karticom. Chart Output čvorovi do kojih se dolazi tim putem moraju koristiti tip HTML i završavati svoje putanje.

Za karticu s oznakom `colorChanger` povežite **Action → Switch**. Povežite slučaj `color_change` s **HTTP → Chart Output (HTML)**, a slučaj `redraw` izravno s njegovim vlastitim HTML Chart Outputom. U HTML predlošku pošaljite događaj iz rukovatelja klikom vašeg gumba.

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

- `message` je tekst po vašem izboru, do 1.024 znaka. Postavite **Switch** odmah nakon Action veze i upotrijebite `$colorChanger.message` za usmjeravanje poruka poput `color_change` i `redraw` na njihove putanje.
- `data` može biti objekt, polje, niz, broj, boolean ili `null`. Čitajte ga kao `$colorChanger.data` ili upotrijebite `$colorChanger.data.color` za svojstvo. Pozovite `window.heym.action(null, data)` za slanje samo podataka. Poslužitelj prihvaća do 64 KiB JSON podataka.
- [HTTP](./http-node.md) čvor izvršava zahtjev na poslužitelju s vjerodajnicama workflowa. HTML Chart Output može prikazati odgovor koristeći `$request.body` ako se HTTP čvor zove `request`. Gumbi u vraćenom HTML-u šalju događaje natrag na Action vezu izvornog grafikona. Grana koja ne vraća HTML ostavlja karticu kakva je bila.

U JSON-u workflowa postavite `sourceHandle` na brid koji izlazi iz izvornog HTML čvora.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action grana počinje samo radnjom. Otvaranje ili osvježavanje dashboarda izvodi početno renderiranje. Svaka radnja pokreće novo izvršavanje koristeći pristup workflowu vlasnika dashboarda. Odgovor radnje prikazuje se pregledniku koji ga je poslao. Na stranici pojedinosti grana također prima `$page.record`. Tretirajte poruku i podatke kao unos gledatelja.

### Sandbox

Dashboard prikazuje HTML u `<iframe sandbox="allow-scripts">` s vlastitom Content Security Policy. Sadržaj widgeta može doći iz podataka koje kontrolira netko drugi, poput retka tablice, HTTP odgovora ili LLM odgovora, pa okvir drži to podalje od osobe koja gleda dashboard:

| Radi | Blokirano |
|-------|---------|
| Inline `<style>`, `<script>` i SVG | Kolačići, localStorage i Heym sesija: okvir ima neprozirno podrijetlo |
| Stilovi, skripte, slike i fontovi putem URL-ova `https:` i `data:` | `fetch`, XHR, WebSocket, EventSource i beacons |
| Poveznice, koje se otvaraju u novoj kartici (samo http(s) URL-ovi i putanje unutar Heyma) | Obrasci, skočni prozori, dijalozi, preuzimanja i navigacija u Heym kartici |
| Animacije i timeri | Ugniježđeni okviri, workeri, pluginovi i `<base>` |

Okvir prima početne vrijednosti putem izraza poput `$stats.open`. [Action grana](#action-output) može dostaviti ažurirani HTML nakon interakcije u Heym dashboardu. Okvir prati svijetlu ili tamnu temu dashboarda putem `color-scheme`, ima prozirnu pozadinu i pomiče se kada je sadržaj viši od widgeta. Ista pravila sandboxa vrijede i za stranice [Heym Work](../reference/heym-work.md).

## Statusne oznake

`table` može prikazati jedan stupac kao obojene oznake. Postavite **Status column** u svojstvima čvora (ili `statusColumn` u DSL-u) na naziv stupca. Svaka vrijednost dobiva jedan od pet tonova, a uobičajene riječi dobivaju ga bez konfiguracije:

| Ton | Zadane riječi |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | sve ostalo |

Mapiranje zanemaruje velika/mala slova, `_` i `-`, pa se `IN_PROGRESS` i `in-progress` oba mapiraju na `waiting`. Dodajte **Status tones** za druge vrijednosti; unos zamjenjuje zadano za tu vrijednost:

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

Poslužitelj razrješava svaku vrijednost u njezin ton, pa Heym i Heym Work prikazuju iste boje.

## Gumbi poveznica

`table` može pretvoriti stupac u gumbe koji otvaraju poveznicu. Postavite **Link column** u svojstvima čvora (ili `linkColumn` u DSL-u) na stupac čije ćelije sadrže URL i, neobavezno, **Link button text** (`linkLabel`). Svaka ćelija postaje gumb koji otvara njezin URL u novoj kartici. Bez teksta gumba, gumb prikazuje samo ikonu poveznice:

| Vrijednost ćelije | Otvara |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Drugu web stranicu, u novoj kartici |
| `/dashboards` | Stranicu unutar Heyma, u novoj kartici |

Samo se adrese `http://` i `https://` te putanje koje počinju jednim `/` pretvaraju u gumbe. Bilo koja druga vrijednost, poput `javascript:` ili `//host`, ostaje običan tekst, a prazna ćelija ne prikazuje ništa.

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

Gumb radi zajedno s [poveznicom retka](../tabs/dashboard-tab.md#detail-pages): klik na gumb otvara njegovu poveznicu u novoj kartici, a klik bilo gdje drugdje u retku ponovno otvara stranicu pojedinosti.

## Stranice pojedinosti: `$page.record`

Dashboard koji se otvara s `?record=<value>` izvršava svaki Workflow widget s tom vrijednošću kao `$page.record`. Poveznica retka tablice otvara takvu stranicu; pogledajte [Stranice pojedinosti](../tabs/dashboard-tab.md#detail-pages). Na dashboardu koji se otvara bez zapisa, kao i u dijalogu izraza, `$page.record` je null. Čvor s oznakom `page` nadjačava to.

Upotrijebite ga za dohvat određenog zapisa na koji se stranica odnosi, na primjer u [HTTP](./http-node.md) čvoru:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` je sama vrijednost odabranog retka, poput `V-1002`, a ne objekt s poljima. Da biste pronašli taj zapis u [DataTable](./datatable-node.md), filtrirajte stupac zapisa po vrijednosti: radnja `find` s filtrom `{"vendor_id": "$page.record"}`. Putanja poput `$page.record.id` ne razrješava se ni u što, pa widget koji AI stvara ili optimizira preskače ta polja i umjesto toga čita `$page.record`.

Vrijednost dolazi iz URL-a koji može uređivati bilo tko. Dashboard prihvaća samo vrijednosti u obliku zapisa (slova, znamenke, `-`, `_` i `.` prema zadanim postavkama), ali svejedno je tretirajte kao nepouzdan unos: proslijedite je tamo gdje čvor escapea vrijednosti, poput HTTP parametra upita ili vrijednosti filtra [DataTable](./datatable-node.md) ili ClickHouse, i nikada ne gradite tekst upita spajanjem nizova s njom. Widgeti se ipak izvršavaju kao vlasnik dashboarda, tko god otvorio stranicu.

## Kako se podaci razrješavaju

1. Ako je `dataPath` postavljen, čvor slijedi tu putanju s točkama kroz uzvodni izlaz.
2. Inače traži polje: popis na najvišoj razini, polje `data` ili prvo polje s vrijednošću popisa.
3. Retci koji dolaze izravno iz [Data Table](./datatable-node.md) čvora (`{id, data, created_at}`) čitaju se sa svojim stupcima na najvišoj razini uz `id`, pa `labelField`, `valueField` i `columns` imenuju same stupce tablice.
4. Za `table`, svaki redak postaje redak tablice koristeći `columns` (ili ključeve prvog retka). Uz `statusColumn`, payload nosi i ton svake vrijednosti u tom stupcu, a uz `linkColumn` nosi stupac poveznice i tekst gumba.
5. Za `numeric` i `gauge`, vrijednost dolazi iz `valueField` u prvom retku (ili prvog numeričkog polja).
6. Za `scatter`, svaki redak postaje točka `[xField, yField]`.
7. Za `text`, poruka se uzima iz `valueField` u prvom retku kada je postavljen, inače iz statične postavke `text` (u suprotnom prvog polja stringa prvog retka).
8. Za `html`, oznake su predložak `html` kada je postavljen, inače `valueField` u prvom retku. Za razliku od `text`, nikada ne pada natrag na drugo polje stringa.

## Primjer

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

Gauge (jedna vrijednost u odnosu na raspon):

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

Scatter (X/Y točke):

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

Proportion (jedna traka podijeljena po udjelima + legenda postotaka):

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

Area (ispunjeni trend više serija):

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

Bar gauge (gauge gradijenta po retku s vrijednostima):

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

Text (statična markdown poruka — nisu potrebni uzvodni retci):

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

Text (dinamički — string poruke generira se uzvodno i dohvaća putem `valueField`):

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

HTML (prilagođena kartica; vrijednosti dolaze iz uzvodnih izraza):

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

## Primjeri AI promptova

Kada stvarate widget s **AI**, promptovi poput sljedećih jasno se mapiraju na svaki tip:

- **Bar** — "Prikaži mjesečne prihode zadnjih 6 mjeseci kao okomiti bar grafikon s pokaznim podacima."
- **Line** — "Nacrtaj dnevne aktivne korisnike zadnjih 14 dana kao line grafikon."
- **Area** — "Prikaži korištenje memorije i CPU-a zadnjih 24 sata kao area grafikon s dvije serije. Upotrijebi pokazne podatke."
- **Pie** — "Raščlani status izvršavanja (success, error, cancelled) kao pie grafikon."
- **Table** — "Prikaži prvih 10 workflowa po broju izvršavanja kao tablicu s mogućnošću pomicanja sa stupcima name i runs. Upotrijebi pokazne podatke."
- **Numeric** — "Prikaži današnja ukupna izvršavanja workflowa kao jedan KPI s jedinicom 'runs'. Upotrijebi pokazne podatke."
- **Gauge** — "Prikaži trenutno korištenje CPU-a kao gauge od 0 do 100 posto."
- **Scatter** — "Nacrtaj latenciju zahtjeva u odnosu na veličinu payloada kao scatter grafikon s pokaznim podacima."
- **Proportion** — "Prikaži moje najkorištenije jezike kao proportion traku: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Upotrijebi pokazne podatke."
- **Bar gauge** — "Prikaži slobodan prostor na disku po volumenu (sda1 do sda7) kao bar gauge u GB. Upotrijebi pokazne podatke."
- **HTML**: "Dodaj HTML karticu s gradijentnom pozadinom koja prikazuje spremnost izdanja kao 86% s trakom napretka i 12 od 14 uspješnih provjera. Upotrijebi pokazne podatke."
- **Text** — "Dodaj text widget s markdown popisom zadataka (jedna označena stavka, dvije neoznačene) ili navedi 5 najnovijih tutorial videa u silaznom redoslijedu (5. do 1.) s YouTube poveznicama — stavi eksplicitan broj na početak svakog retka (`5. Title`, `4. Title`, …)."

## Povezano

- [Dashboard kartica](../tabs/dashboard-tab.md) — stvaranje i raspored widgeta
- [Output node](output-node.md) — završni čvor za obične workflows
