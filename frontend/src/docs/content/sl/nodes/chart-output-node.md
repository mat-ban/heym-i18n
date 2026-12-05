# Chart Output

Vozlišče **Chart Output** je končno vozlišče workflowa [pripomočka nadzorne plošče](../tabs/dashboard-tab.md). Vrstice, ki jih ustvarijo nadrejena vozlišča, spremeni v standardiziran payload grafikona, ki ga nadzorna plošča izriše.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 0 (končno) |
| Izhod | Standardiziran payload grafikona |

To vozlišče postavite **zadnje** v workflow pripomočka nadzorne plošče. Pri odnosih med entitetami vozlišče pred njim ustvari objekt grafa (glejte [Entity relationships](#entity-relationships-db)). Drugi podatkovno vodeni grafikoni uporabljajo tabelo objektov vrstic, na primer:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Ko imate le vzorčne podatke (brez pravega vira), te vrstice ustvarite z vozliščem **Set** z `$array(dict(...), dict(...))` — na primer `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Ne** uporabljajte literala `${...}` ali golega objekta `{...}`; Heym objekte gradi samo z `dict(key=value)`.

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `label` | niz | Identifikator vozlišča (camelCase) |
| `chartType` | niz | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` ali `hitl` |
| `orientation` | niz | `vertical` ali `horizontal` (samo stolpčni grafikoni) |
| `dataPath` | niz | Pikčasta pot do tabele vrstic (ali objekta grafa za `erDiagram`) znotraj izhoda nadrejenega vozlišča (npr. `data` ali `result.items`). Pustite prazno za samodejno zaznavanje. |
| `labelField` | niz | Ključ vrstice, ki se uporabi kot oznaka kategorije (pie/bar/line) |
| `valueField` | niz | Ključ vrstice, ki se uporabi kot številska vrednost (pie/bar/line/numeric/gauge) |
| `series` | tabela | Neobvezna definicija več serij `[{ "name": "Sent", "field": "sent" }]` za bar/line (povozi `valueField`) |
| `columns` | tabela | Neobvezni seznam stolpcev za `table` (privzeto ključi prve vrstice) |
| `statusColumn` | niz | Neobvezni stolpec `table`, izrisan kot barvne [statusne značke](#status-chips). Biti mora eden od prikazanih stolpcev. |
| `statusTones` | objekt | Neobvezna preslikava vrednosti statusa v ton (`success`, `attention`, `failure`, `waiting`, `neutral`) za vrednosti, ki jih privzete nastavitve ne pokrijejo |
| `linkColumn` | niz | Neobvezni stolpec `table`, katerega celice vsebujejo URL, prikazan kot [gumb s povezavo](#link-buttons), ki jo odpre v novem zavihku. Biti mora eden od prikazanih stolpcev. |
| `linkLabel` | niz | Neobvezno besedilo gumba s povezavo. Če ostane prazno, gumb prikaže le ikono povezave. |
| `xField` / `yField` | niz | Ključi vrstic za številski osi X in Y (scatter) |
| `min` / `max` | število | Številski razpon za `gauge` (privzeto `0` / `100`) |
| `unit` | niz | Neobvezna enota, prikazana ob vrednosti `numeric` ali `gauge` |
| `text` | niz | Statično markdown sporočilo za vrsto grafikona `text` (brez izrazov). Pustite prazno in nastavite `valueField`, da izrišete dinamično sporočilo, potegnjeno iz nadrejenih podatkov. |
| `html` | niz | Predloga HTML za vrsto grafikona `html`. Izrazi `$nodeLabel.field` se izpolnijo kot pri [HTML output mapper](./html-output-mapper-node.md). Pustite prazno in nastavite `valueField`, da prikažete HTML, ustvarjen nadrejeno. |
| `title` | niz | Neobvezni naslov grafikona |
| `hitlWorkflowId` | niz | Samo `hitl`. Prikaži samo preglede tega workflowa. Če ostane prazno, pripomoček prikaže vse preglede. |
| `hitlNodeId` | niz | Samo `hitl`. Zožite `hitlWorkflowId` na en korak: Agent s človeškim pregledom ali korak odobritve, gumbov ali obrazca v Slacku. |

### Izrazi v nastavitvah

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` in `linkLabel` sprejemajo sklice `$`, ki se izpolnijo ob izvajanju pripomočka, tako kot `html`. Na primer `"title": "Orders for $page.record"` na strani s podrobnostmi ali `max` merilnika `$stats.target` iz nadrejenega vozlišča Set z imenom `stats`, ki se še vedno bere kot število. Besedilo, ki ni sklic, na primer `$5` ali `$PATH`, ostane takšno, kot je zapisano.

`text` je izjema: je statično markdown sporočilo in ne sprejema izrazov, ker ga potrditvena polja besedilnega pripomočka urejajo. Če želite prikazati sporočilo, zgrajeno nadrejeno, pustite `text` prazno in nastavite `valueField`.

## Vrste grafikonov

- **bar / line / area / pie** — kategorijski grafikoni, ki jih vodita `labelField` + `valueField` (ali `series` za večserijske bar/line/area). `area` je polnjen trendni grafikon.
- **table** — surove vrstice, izrisane kot drsna tabela z `columns`. En stolpec se lahko izriše kot [statusne značke](#status-chips), vrstice pa lahko odprejo [stran s podrobnostmi](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — ena vrednost KPI iz prve vrstice z neobvezno `unit`.
- **gauge** — ena vrednost, prikazana glede na razpon `min`–`max` (npr. odstotek). Uporablja `valueField`.
- **scatter** — točke X/Y iz `xField` in `yField` za korelacijske grafikone.
- **proportion** — ena vodoravna vrstica, razdeljena na deleže z odstotno legendo (npr. razčlenitev jezikov). Uporablja `labelField` + `valueField`.
- **barGauge** — en vodoravni merilnik na vrstico z gradientom rdeče→zelene in vrednostjo (npr. prosti prostor na disku). Uporablja `labelField` + `valueField`, neobvezna `unit` in `max` (privzeto največja vrednost vrstice).
- **gantt** — urniki nalog z datumi, napredkom in odvisnostmi; glejte [Gantt schedules](#gantt-schedules).
- **erDiagram** — entitete baze podatkov, polja, ključi in odnosi; glejte [Entity relationships](#entity-relationships-db).
- **text** — markdown sporočilo (npr. statusna opomba, kot je "Last execution at 19:47"). Za statično sporočilo vnesite markdown v `text` ali pustite `text` prazno in nastavite `valueField`, da izrišete niz, ustvarjen nadrejeno. Podpira naslove, krepko/ležeče, [sezname](../nodes/chart-output-node.md#interactive-task-lists), povezave in vgrajeno kodo.
- **html**: lasten HTML, CSS in JavaScript, izrisan v peskovniku; glejte [HTML widgets](#html-widgets).
- **hitl** — vrtiljak vaših čakajočih človeških pregledov. Glava prikazuje `1/n pending`; leva puščica je onemogočena na prvi kartici, desna pa na zadnji. Ime workflowa odpre to izvajanje na platnu. **Approve**, **Request changes** in **Reject** ga razrešijo, ikona zgodovine ob naslovu pripomočka pa odpre to izvajanje v pogovornem oknu zgodovine na isti strani. Ta vrsta grafikona ignorira nadrejene vrstice, zato je workflow pripomočka le vozlišče Chart Output. Vsaka prijavljena oseba vidi preglede na workflowih, ki jih ima v lasti. Izberite **Workflow** (in **Select agent**, ko ima več korakov pregleda) v lastnostih vozlišča ali v Nastavitvah pripomočka, da namesto tega prikažete preglede tega workflowa vsem, ki ga lahko odprejo; glejte [HITL widgets](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt urniki

Izberite **Gantt** (`gantt`) za projektne urnike in časovnice nalog. Nastavite `dataPath` na tabelo nalog, na primer `tasks`. Vrstice uporabljajo fiksna imena polj:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` in `end` sprejemata datume ali datume s časom ISO. Vrednosti brez časovnega pasu uporabljajo UTC; časovni odmiki se pretvorijo v UTC. `end` mora biti na ali po `start`. `progress` je neobvezen (0–100, privzeto 0); `dependencies` vsebuje ID-je obstoječih nalog. ID-ji morajo biti edinstveni. Pokažite z miško na nalogo, da preberete njene polne datume, napredek in odvisnosti. Veliki grafikoni se pomikajo znotraj pripomočka. Sprejetih je največ 500 nalog.

Za vzorčne podatke lahko preslikava Set z imenom `tasks` uporabi `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Povežite jo s Chart Output z `chartType: "gantt"` in `dataPath: "tasks"`. Izvorne stolpce preslikajte v ta fiksna imena z vozliščem Set; `labelField` in `valueField` se ne uporabljata.

### Odnosi med entitetami (DB)

Izberite **Entity relationships (DB)** (`erDiagram`) za sheme baze podatkov in povezave entitet. Nastavite `dataPath` na **objekt** grafa, na primer `graph`, ki vsebuje obe tabeli:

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

Polja imajo `name`, neobvezni `type` in neobvezni `key` (`PK`, `FK`, `PK/FK` ali prazno). Odnosi se sklicujejo na obstoječe ID-je entitet; neobvezna `sourceField` in `targetField` pritrdita povezavo na imenovana polja. `cardinality` sprejema `one-to-one`, `one-to-many` (privzeto), `many-to-one` ali `many-to-many`. ID-ji entitet in imena polj znotraj vsake entitete morajo biti edinstveni. Sprejetih je največ 100 entitet, 100 polj na entiteto in 500 odnosov.

Z vozliščem Set sestavite `graph` z `$dict(entities=array(dict(...)), relations=array(dict(...)))`; uporabite `chartType: "erDiagram"` in `dataPath: "graph"`. To je vizualizacija sheme, ki jo zagotovite; ne pregleduje žive baze podatkov samodejno.

Obe vrsti se prikažeta v **Add widget** s predogledom in v izbirniku vrste grafikona vozlišča na platnu. Heym Work lahko predlaga te vrste, ko opišete urnik ali shemo baze podatkov, in nariše predlagane naloge ali entitete, preden zgradite stran.

### Interaktivni seznami nalog

Uporabite sintakso seznamov nalog v markdownu GitHub v statičnem polju `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Na [nadzorni plošči](../tabs/dashboard-tab.md) se potrditvena polja izrišejo kot klikljivi kontrolniki (prijazni temnemu in svetlemu načinu). Preklop potrditvenega polja posodobi polje `text` workflowa pripomočka (na strani s podrobnostmi kontrolni seznam tega zapisa) in se ohrani med osvežitvami.

**Vgrajeno urejanje:** dvokliknite oznako elementa naloge, da jo uredite na mestu. Pritisnite Enter ali kliknite drugam, da shranite; pritisnite Escape, da prekličete. Počistite oznako v celoti, da odstranite ta element s seznama.

**Povezave v elementih nalog:** ko oznaka vsebuje markdown povezavo (`[title](url)`), klik na povezavo odpre URL brez preklopa potrditvenega polja. Kliknite drugje na vrstici, da preklopite.

**Samo statično besedilo:** interaktivnost zahteva sintakso seznama nalog GFM (`- [ ]` / `- [x]`). Navadna dinamična statusna sporočila brez elementov nalog ostanejo samo za branje. Na nadzorni plošči, odprti brez zapisa, ko markdown pride iz `valueField`, prvi preklop kopira to v statično polje `text`, da se spremembe ohranijo.

**Na strani s podrobnostmi:** na nadzorni plošči, odprti z zapisom (glejte [Detail pages](#detail-pages-pagerecord)), se kljukice in urejanja shranijo samo za ta zapis. Prva kljukica na zapisu se začne od tega, kar prikazuje njegova stran, vključno s kljukicami, že shranjenimi v `text`; nato zapis prikaže svoj kontrolni seznam namesto izračunanega markdowna, ne glede na to, ali je ta prišel iz `text` ali `valueField`. `text` in `valueField` workflowa se ne spreminjata, zato nadzorna plošča brez zapisa in vsak drug zapis obdržita, kar prikazujeta. Zapis, ki ga še nihče ni označil, prikazuje enako kot prej.

Heym te kontrolne sezname hrani na vozlišču Chart Output kot `recordData`, en vnos na zapis (`{"ACME-1": {"text": "- [x] Call"}}`). Pišeta jih samo kljukice in urejanja potrditvenih polj: shranjevanje s platna, umetno izboljšanje AI, povrnitev ali Edit History ohranijo shranjeno vrednost, workflow, ki ga bere AI, pa jih izpusti.

### Oštevilčeni seznami

Besedilni pripomočki izrišejo markdown z **ohranjenimi izrecnimi številkami vrstic**. Vsako vrstico začnite s številko, ki jo želite prikazati (npr. `9.`, `8.`, `7.`). Heym vrstic ne preštevilči namesto vas.

**Zakaj izrecne številke?** Standardni urejeni seznami markdowna (`1.`, `2.`, `3.`) postanejo seznami HTML `<ol>`, ki štejejo le **navzgor** od prve številke. Seznam, zapisan kot `9.` / `8.` / `7.`, bi se v običajnem izrisovalniku markdowna prikazal kot `9`, `10`, `11`. Predpona vsake vrstice z želeno številko to prepreči.

**Padajoči seznami (npr. najnovejši najprej):** zgradite markdown v zanki workflowa in izračunajte prikazno številko na element:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tipičen vzorec:

1. Pridobite ali sestavite tabelo elementov (npr. HTTP → `body.videos`).
2. [Loop](./loop-node.md) čez tabelo; znotraj telesa uporabite [Variable](./variable-node.md) z `.add()`, da po vsaki ponovitvi dodate eno oštevilčeno vrstico.
3. Za vejo **done** zanke uporabite [Set](./set-node.md) `join("\n")` na zbrani tabeli (ali enakovredno) v en sam markdown niz.
4. Usmerite **Chart Output** `valueField` na ta niz (ali nastavite statični `text`).

Primer izraza vrstice znotraj zanke (oznaka `processVideos`, elementi s `title` in `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Nastali markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Za preprost naraščajoči seznam od 1 naprej vsaki vrstici dodajte predpono (`1.`, `2.`, `3.`) ali uporabite zanko z `$loop.index + 1`. Uporabite [sezname z alinejami](#interactive-task-lists) (`- item`), ko številk ne potrebujete.

## HTML pripomočki

Izberite **HTML** (`html`) za kartico, ki je ne nariše nobena druga vrsta grafikona. Označbo vnesite v `html`. Njeni izrazi `$nodeLabel.field` se razrešijo natanko tako kot v vozlišču [HTML output mapper](./html-output-mapper-node.md), zato se predloga med stranjo in pripomočkom prestavi nespremenjena. Za prikaz HTML, ustvarjenega nadrejeno, na primer odgovora vozlišča [LLM](./llm-node.md), pustite `html` prazno in nastavite `valueField` (z `dataPath`, ko so vrstice ugnezdene).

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

### Izhod Action

Začetni Chart Output HTML ima na desni eno povezavo **Action**. Povežite jo s prvim korakom, ki naj se izvede, ko nekdo komunicira s kartico. Vozlišča Chart Output, dosežena po tej veji, morajo uporabljati vrsto HTML in končati svoje poti.

Za kartico z oznako `colorChanger` povežite **Action → Switch**. Primer `color_change` povežite z **HTTP → Chart Output (HTML)**, primer `redraw` pa neposredno z njegovim lastnim Chart Output HTML. V predlogi HTML dogodek pošljite iz obravnavalnika klika svojega gumba.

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

- `message` je besedilo, ki ga izberete, do 1.024 znakov. Neposredno za povezavo Action postavite **Switch** in uporabite `$colorChanger.message` za usmerjanje sporočil, kot sta `color_change` in `redraw`, na njihove lastne poti.
- `data` je lahko objekt, tabela, niz, število, boolean ali `null`. Berite ga kot `$colorChanger.data` ali uporabite `$colorChanger.data.color` za lastnost. Pokličite `window.heym.action(null, data)`, da pošljete samo podatke. Strežnik sprejme do 64 KiB podatkov JSON.
- Vozlišče [HTTP](./http-node.md) izvede zahtevo na strežniku s poverilnicami workflowa. Chart Output HTML lahko prikaže odgovor z `$request.body`, če je vozlišče HTTP poimenovano `request`. Gumbi v vrnjenem HTML pošiljajo dogodke nazaj na povezavo Action začetnega grafikona. Veja, ki ne vrne HTML, pusti kartico takšno, kot je bila.

V JSON-u workflowa nastavite `sourceHandle` na povezavi, ki izhaja iz začetnega vozlišča HTML.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Veja Action se začne samo ob dejanju. Odpiranje ali osvežitev nadzorne plošče izvede začetni izris. Vsako dejanje začne novo izvajanje z dostopom do workflowov lastnika nadzorne plošče. Odgovor dejanja se prikaže gledalcu, ki ga je poslal. Na strani s podrobnostmi veja prejme tudi `$page.record`. Sporočilo in podatke obravnavajte kot vhod gledalca.

### Peskovnik

Nadzorna plošča prikaže HTML v `<iframe sandbox="allow-scripts">` z lastno vsebinsko varnostno politiko. Vsebina pripomočka lahko prihaja iz podatkov, ki jih nadzoruje nekdo drug, na primer vrstice tabele, odgovora HTTP ali odgovora LLM, zato okvir to vsebino zadrži stran od osebe, ki gleda nadzorno ploščo:

| Deluje | Blokirano |
|-------|---------|
| Vgrajeni `<style>`, `<script>` in SVG | Heymovi piškotki, localStorage in seja: okvir ima neprozorno poreklo |
| Slogi, skripti, slike in pisave prek URL-jev `https:` in `data:` | `fetch`, XHR, WebSocket, EventSource in beacon |
| Povezave, ki se odprejo v novem zavihku (samo URL-ji http(s) in poti znotraj Heyma) | Obrazci, pojavna okna, pogovorna okna, prenosi in krmarjenje po zavihku Heym |
| Animacije in časovniki | Ugnezdeni okviri, delavci, vtičniki in `<base>` |

Okvir dobi začetne vrednosti prek izrazov, kot je `$stats.open`. [Veja Action](#action-output) lahko po interakciji na nadzorni plošči Heym zagotovi posodobljen HTML. Okvir sledi svetli ali temni temi nadzorne plošče prek `color-scheme`, ima prozorno ozadje in se pomika, ko je vsebina višja od pripomočka. Enaka pravila peskovnika veljajo na straneh [Heym Work](../reference/heym-work.md).

## Statusne značke

`table` lahko prikaže en stolpec kot barvne značke. V lastnostih vozlišča nastavite **Status column** (ali `statusColumn` v DSL) na ime stolpca. Vsaka vrednost dobi enega od petih tonov, pogoste besede pa enega brez nastavitve:

| Ton | Privzete besede |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | vse drugo |

Ujemanje ne upošteva velikosti črk, `_` in `-`, zato sta `IN_PROGRESS` in `in-progress` oba `waiting`. Za druge vrednosti dodajte **Status tones**; vnos povozi privzeto vrednost za to vrednost:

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

Strežnik vsako vrednost razreši v njen ton, zato Heym in Heym Work prikazujeta enake barve.

## Gumbi s povezavami

`table` lahko en stolpec spremeni v gumbe, ki odprejo povezavo. V lastnostih vozlišča nastavite **Link column** (ali `linkColumn` v DSL) na stolpec, katerega celice vsebujejo URL, in neobvezno **Link button text** (`linkLabel`). Vsaka celica postane gumb, ki odpre svoj URL v novem zavihku. Brez besedila gumba gumb prikaže le ikono povezave:

| Vrednost celice | Odpre |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Drugo spletišče v novem zavihku |
| `/dashboards` | Stran znotraj Heyma v novem zavihku |

Samo naslovi `http://` in `https://` ter poti, ki se začnejo z eno samo `/`, postanejo gumbi. Vsaka druga vrednost, na primer `javascript:` ali `//host`, ostane navadno besedilo, prazna celica pa ne prikaže ničesar.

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

Gumb deluje ob [povezavi vrstice](../tabs/dashboard-tab.md#detail-pages): klik na gumb odpre njegovo povezavo v novem zavihku, klik kam drugam na vrstici pa še vedno odpre stran s podrobnostmi.

## Strani s podrobnostmi: `$page.record`

Nadzorna plošča, odprta z `?record=<value>`, izvede vsak workflow pripomočka s to vrednostjo kot `$page.record`. Povezava vrstice tabele odpre takšno stran; glejte [Detail pages](../tabs/dashboard-tab.md#detail-pages). Na nadzorni plošči, odprti brez zapisa, in v pogovornem oknu izrazov je `$page.record` ničeln. Vozlišče z oznako `page` ima prednost pred njim.

Uporabite ga za pridobitev enega zapisa, o katerem govori stran, na primer v vozlišču [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` je vrednost kliknjene vrstice sama, na primer `V-1002`, ne objekt s polji. Če želite ta zapis poiskati v [DataTable](./datatable-node.md), filtrirajte njegov stolpec zapisa po vrednosti: operacija `find` s filtrom `{"vendor_id": "$page.record"}`. Pot, kot je `$page.record.id`, se ne razreši v nič, zato ima pripomoček, ki ga AI zgradi ali izboljša, ta polja izpuščena in bere `$page.record`.

Vrednost prihaja iz URL-ja, ki ga lahko ureja vsakdo. Nadzorna plošča sprejema vrednosti le v svojem formatu zapisa (privzeto črke, števke, `-`, `_` in `.`), a jo vseeno obravnavajte kot nezaupanja vreden vhod: posredujte jo tja, kjer vozlišče vrednosti ubeži, na primer v parameter poizvedbe HTTP ali v vrednost filtra [DataTable](./datatable-node.md) ali ClickHouse, in nikoli ne sestavljajte besedila poizvedbe z njenim združevanjem v nize. Pripomočki se še vedno izvajajo kot lastnik nadzorne plošče, kdor koli odpre stran.

## Kako se razrešijo podatki

1. Če je `dataPath` nastavljen, vozlišče sledi tej pikčasti poti v izhod nadrejenega vozlišča.
2. V nasprotnem primeru išče tabelo: seznam na najvišji ravni, tabelo `data` ali prvo polje s seznamsko vrednostjo.
3. Vrstice neposredno iz vozlišča [Data Table](./datatable-node.md) (`{id, data, created_at}`) se berejo s svojimi stolpci na najvišji ravni ob `id`, zato `labelField`, `valueField` in `columns` poimenujejo lastne stolpce tabele.
4. Za `table` vsaka vrstica postane vrstica tabele z `columns` (ali ključi prve vrstice). S `statusColumn` payload nosi tudi ton vsake vrednosti v tem stolpcu, z `linkColumn` pa nosi stolpec povezave in besedilo gumba.
5. Za `numeric` in `gauge` vrednost pride iz `valueField` v prvi vrstici (ali iz prvega številskega polja).
6. Za `scatter` vsaka vrstica postane točka `[xField, yField]`.
7. Za `text` se sporočilo vzame iz `valueField` v prvi vrstici, ko je nastavljen, sicer iz statične konfiguracije `text` (sicer iz prvega nizovskega polja prve vrstice).
8. Za `html` je označba predloga `html`, ko je nastavljena, sicer `valueField` v prvi vrstici. Za razliko od `text` nikoli ne pade nazaj na drugo nizovsko polje.

## Primer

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

Merilnik (ena vrednost proti razponu):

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

Razpršeni grafikon (točke X/Y):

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

Razmerje (ena vrstica, razdeljena po deležih + odstotna legenda):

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

Površinski grafikon (polnjen večserijski trend):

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

Stolpčni merilnik (gradientni merilnik na vrstico z vrednostmi):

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

Besedilo (statično markdown sporočilo — nadrejene vrstice niso potrebne):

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

Besedilo (dinamično — niz sporočila se ustvari nadrejeno in potegne prek `valueField`):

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

HTML (kartica po meri; vrednosti prihajajo iz nadrejenih izrazov):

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

## Primeri pozivov AI

Ko ustvarjate pripomoček z **AI**, se pozivi, kot so ti, čisto preslikajo v vsako vrsto:

- **Bar** — "Pokaži mesečni prihodek za zadnjih 6 mesecev kot navpični stolpčni grafikon z vzorčnimi podatki."
- **Line** — "Nariši dnevne aktivne uporabnike v zadnjih 14 dneh kot črtni grafikon."
- **Area** — "Pokaži porabo pomnilnika in CPU v zadnjih 24 urah kot površinski grafikon z dvema serijama. Uporabi vzorčne podatke."
- **Pie** — "Razčleni status izvajanja (success, error, cancelled) kot tortni grafikon."
- **Table** — "Pokaži prvih 10 workflowov po številu izvajanj kot drsno tabelo s stolpcema name in runs. Uporabi vzorčne podatke."
- **Numeric** — "Pokaži današnje skupno število izvajanj workflowov kot en KPI z enoto 'runs'. Uporabi vzorčne podatke."
- **Gauge** — "Pokaži trenutno porabo CPU kot merilnik od 0 do 100 odstotkov."
- **Scatter** — "Nariši zakasnitev zahtev v primerjavi z velikostjo payloada kot razpršeni grafikon z vzorčnimi podatki."
- **Proportion** — "Pokaži moje najpogosteje uporabljene jezike kot vrstico razmerja: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Uporabi vzorčne podatke."
- **Bar gauge** — "Pokaži prosti prostor na disku po nosilcu (sda1 do sda7) kot stolpčni merilnik v GB. Uporabi vzorčne podatke."
- **HTML**: "Dodaj kartico HTML s prelivnim ozadjem, ki prikazuje pripravljenost izdaje kot 86 % z vrstico napredka in 12 od 14 uspešnih preverjanj. Uporabi vzorčne podatke."
- **Text** — "Dodaj besedilni pripomoček z markdown kontrolnim seznamom (ena označena postavka, dve neoznačeni) ali navedi 5 najnovejših video vadnic v padajočem vrstnem redu (5. do 1.) s povezavami YouTube — vsako vrstico začni z izrecno številko (`5. Title`, `4. Title`, …)."

## Sorodno

- [Zavihek Dashboard](../tabs/dashboard-tab.md) — zgradite in razporedite pripomočke
- [Vozlišče Output](output-node.md) — končno vozlišče za običajne workflowe
