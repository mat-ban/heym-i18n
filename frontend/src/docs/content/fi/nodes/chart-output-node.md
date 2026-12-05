# Chart Output

**Chart Output** -solmu on [dashboard-widgetin](../tabs/dashboard-tab.md) workflown päätesolmu. Se ottaa ylävirran solmujen tuottamat rivit ja muuntaa ne standardoiduksi kaaviopayloadiksi, jonka dashboard renderöi.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 1 |
| Tulosteet | 0 (päätesolmu) |
| Tuloste | Standardoitu kaaviopayload |

Sijoita tämä solmu **viimeiseksi** dashboard-widgetin workflowhun. Entiteettisuhteille sitä edeltävä solmu tuottaa graafiobjektin (katso [Entity relationships](#entity-relationships-db)). Muut datavetoiset kaaviot käyttävät riviobjektien taulukkoa, esimerkiksi:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Kun käytössä on vain esimerkki- tai näytedataa (ei todellista lähdettä), tuota rivit **Set**-solmulla käyttäen `$array(dict(...), dict(...))` -lauseketta — esimerkiksi `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. Älä **käytä** `${...}`- tai paljaita `{...}`-objektilitteraaleja; Heym rakentaa objektit vain `dict(key=value)`-funktiolla.

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `label` | string | Solmun tunniste (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` tai `hitl` |
| `orientation` | string | `vertical` tai `horizontal` (vain pylväskaavioille) |
| `dataPath` | string | Pistepolku rivitaulukkoon (tai graafiobjektiin `erDiagram`-tyypille) ylävirran tulosteessa (esim. `data` tai `result.items`). Jätä tyhjäksi, jos haluat automaattisen tunnistuksen. |
| `labelField` | string | Rivin avain, jota käytetään kategorian nimikkeenä (pie/bar/line) |
| `valueField` | string | Rivin avain, jota käytetään numeerisena arvona (pie/bar/line/numeric/gauge) |
| `series` | array | Valinnainen monisarjamääritys `[{ "name": "Sent", "field": "sent" }]` pylväs- ja viivakaavioille (ohittaa `valueField`-asetuksen) |
| `columns` | array | Valinnainen sarakeluettelo `table`-tyypille (oletuksena ensimmäisen rivin avaimet) |
| `statusColumn` | string | Valinnainen `table`-sarake, joka näytetään värillisinä [tilamerkkeinä](#status-chips). Sen on oltava yksi näytettävistä sarakkeista. |
| `statusTones` | object | Valinnainen määritys statusarvosta sävyyn (`success`, `attention`, `failure`, `waiting`, `neutral`) arvoille, joita oletukset eivät kata |
| `linkColumn` | string | Valinnainen `table`-sarake, jonka soluissa on URL-osoite ja joka näytetään uuteen välilehteen avautuvana [linkkipainikkeena](#link-buttons). Sen on oltava yksi näytettävistä sarakkeista. |
| `linkLabel` | string | Linkkipainikkeen valinnainen teksti. Jos kenttä jätetään tyhjäksi, painike näyttää vain linkkikuvakkeen. |
| `xField` / `yField` | string | Rivin avaimet X- ja Y-numeerisille akseleille (scatter) |
| `min` / `max` | number | Numeerinen alue `gauge`-tyypille (oletus `0` / `100`) |
| `unit` | string | Valinnainen yksikkö, joka näytetään `numeric`- tai `gauge`-arvon vieressä |
| `text` | string | Staattinen markdown-viesti `text`-kaaviotyypille (ei lausekkeita). Jätä tyhjäksi ja aseta `valueField`, jos haluat näyttää ylävirran datasta haetun dynaamisen viestin. |
| `html` | string | HTML-malli `html`-kaaviotyypille. `$nodeLabel.field`-lausekkeet täytetään kuten [HTML output mapper](./html-output-mapper-node.md) -solmussa. Jätä tyhjäksi ja aseta `valueField`, jos haluat näyttää ylävirrassa tuotetun HTML:n. |
| `title` | string | Valinnainen kaavion otsikko |
| `hitlWorkflowId` | string | Vain `hitl`. Näytä vain tämän workflown tarkistukset. Jos kenttä jätetään tyhjäksi, widget näyttää kaikki tarkistukset. |
| `hitlNodeId` | string | Vain `hitl`. Rajaa `hitlWorkflowId` yhteen vaiheeseen: Agent, jolla on ihmistarkistus, tai Slack-hyväksyntä-, painike- tai lomakevaihe. |

### Asetusten lausekkeet

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` ja `linkLabel` hyväksyvät `$`-viittaukset, jotka täytetään widgetin suorituksen aikana, samoin kuin `html`. Esimerkiksi `"title": "Orders for $page.record"` tietosivulla tai mittarin `max`-arvo `$stats.target` ylävirran Set-solmusta, jonka nimi on `stats`, luetaan edelleen numerona. Teksti, joka ei ole viittaus, kuten `$5` tai `$PATH`, pysyy sellaisenaan.

`text` on poikkeus: se on staattinen markdown-viesti eikä ota lausekkeita, koska tekstiwidgetin valintaruudut muokkaavat sitä. Jos haluat näyttää ylävirrassa rakennetun viestin, jätä `text` tyhjäksi ja aseta `valueField`.

## Kaaviotyypit

- **bar / line / area / pie** — kategoriset kaaviot, joita ohjaavat `labelField` + `valueField` (tai `series` monisarjaisille pylväs-, viiva- ja aluekaavioille). `area` on täytetty trendikaavio.
- **table** — raakarivit vieritettävänä taulukkona `columns`-asetuksen avulla. Yksi sarake voidaan näyttää [tilamerkkeinä](#status-chips), ja rivit voivat avata [tietosivun](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — yksi KPI-arvo ensimmäiseltä riviltä, valinnaisella `unit`-yksiköllä.
- **gauge** — yksi arvo näytettynä `min`–`max`-alueen suhteen (esim. prosentti). Käyttää `valueField`-asetusta.
- **scatter** — X/Y-pisteet kentistä `xField` ja `yField` korrelaatiokuvaajia varten.
- **proportion** — yksi vaakasuora palkki, joka on jaettu osuuksiin prosenttilegendin kanssa (esim. kielijakauma). Käyttää `labelField`- ja `valueField`-asetuksia.
- **barGauge** — yksi vaakasuora mittari riviä kohden punaisesta vihreään -gradientilla ja arvolla (esim. vapaa levytila). Käyttää `labelField`- ja `valueField`-asetuksia sekä valinnaisia `unit`- ja `max`-asetuksia (oletuksena suurin riviarvo).
- **gantt** — tehtäväaikataulut päivämäärineen, edistymisineen ja riippuvuuksineen; katso [Gantt-aikataulut](#gantt-schedules).
- **erDiagram** — tietokannan entiteetit, kentät, avaimet ja suhteet; katso [Entity relationships](#entity-relationships-db).
- **text** — markdown-viesti (esim. tilanneilmoitus kuten "Last execution at 19:47"). Sijoita markdown `text`-kenttään staattista viestiä varten tai jätä `text` tyhjäksi ja aseta `valueField`, jos haluat näyttää ylävirrassa tuotetun merkkijonon. Tukee otsikoita, lihavointia/kursivointia, [listoja](../nodes/chart-output-node.md#interactive-task-lists), linkkejä ja inline-koodia.
- **html**: oma HTML, CSS ja JavaScript, renderöitynä sandboxattuun kehykseen; katso [HTML-widgetit](#html-widgets).
- **hitl** — karuselli odottavista ihmistarkistuksistani. Otsikko näyttää `1/n pending`; vasen nuoli on pois käytöstä ensimmäisellä kortilla ja oikea nuoli viimeisellä. Workflown nimi avaa kyseisen suorituksen canvasilla. **Approve**, **Request changes** ja **Reject** ratkaisevat sen, ja widgetin otsikon vieressä oleva historiaikoni avaa kyseisen suorituksen historian dialogissa samalla sivulla. Tämä kaaviotyyppi jättää ylävirran rivit huomiotta, joten widgetin workflow on vain Chart Output -solmu. Jokainen kirjautunut henkilö näkee omistamiensa workflowjen tarkistukset. Valitse solmun ominaisuuksista tai widgetin asetuksista **Workflow** (ja **Select agent**, kun siinä on useita tarkistusvaiheita), jos haluat näyttää kyseisen workflown tarkistukset kaikille, jotka voivat avata sen; katso [HITL-widgetit](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-aikataulut

Valitse **Gantt** (`gantt`) projektiaikatauluille ja tehtävien aikajanoille. Aseta `dataPath` tehtävätaulukkoon, esimerkiksi `tasks`. Rivit käyttävät kiinteitä kenttänimiä:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` ja `end` hyväksyvät ISO-päivämäärät tai -aikaleimat. Ilman aikavyöhykettä olevat arvot käyttävät UTC-aikaa; aikavyöhykepoikkeamat muunnetaan UTC-aikaan. `end`-arvon on oltava sama tai myöhempi kuin `start`. `progress` on valinnainen (0–100, oletus 0); `dependencies` sisältää olemassa olevien tehtävien id:t. Id:iden on oltava yksilöllisiä. Vie hiiri tehtävän päälle lukeaksesi sen täydet päivämäärät, edistymisen ja riippuvuudet. Suuret kaaviot vierivät widgetin sisällä. Enintään 500 tehtävää hyväksytään.

Esimerkkidatalle Set-määritys nimeltä `tasks` voi käyttää lauseketta `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Yhdistä se Chart Output -solmuun asetuksilla `chartType: "gantt"` ja `dataPath: "tasks"`. Kartto lähdesarakkeet näihin kiinteisiin nimiin Set-solmun avulla; `labelField`- ja `valueField`-asetuksia ei käytetä.

### Entity relationships (DB)

Valitse **Entity relationships (DB)** (`erDiagram`) tietokantakaavioille ja entiteettien välisille yhteyksille. Aseta `dataPath` graafi-**objektiin**, esimerkiksi `graph`, joka sisältää molemmat taulukot:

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

Kentillä on `name`, valinnainen `type` ja valinnainen `key` (`PK`, `FK`, `PK/FK` tai tyhjä). Suhteet viittaavat olemassa oleviin entiteettien id:ihin; valinnaiset `sourceField` ja `targetField` ankkuroivat yhteyden nimettyihin kenttiin. `cardinality` hyväksyy arvot `one-to-one`, `one-to-many` (oletus), `many-to-one` tai `many-to-many`. Entiteettien id:iden ja kunkin entiteetin kenttänimien on oltava yksilöllisiä. Enintään 100 entiteettiä, 100 kenttää entiteettiä kohden ja 500 suhdetta hyväksytään.

Luo Set-solmulla `graph` lausekkeella `$dict(entities=array(dict(...)), relations=array(dict(...)))`; käytä asetuksia `chartType: "erDiagram"` ja `dataPath: "graph"`. Tämä on toimittamasi skeeman visualisointi; se ei automaattisesti tarkastele aktiivista tietokantaa.

Molemmat tyypit näkyvät **Lisää widget** -valikossa esikatselun kanssa sekä kanvaasin solmun kaaviotyypin valitsimessa. Heym Work voi ehdottaa näitä tyyppejä, kun kuvailet aikataulua tai tietokantakaaviota, piirtäen ehdotetut tehtävät tai entiteetit ennen sivun rakentamista.

### Interaktiiviset tehtävälistat

Käytä GitHub-tyylistä markdown-tehtävälistasyntaksia staattisessa `text`-kentässä:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

[Dashboardilla](../tabs/dashboard-tab.md) valintaruudut renderöityvät napsautettavina kontrolleina (sopivat tummaan ja vaaleaan tilaan). Valintaruudun vaihtaminen päivittää widgetin workflown `text`-kenttää (tietosivulla kyseisen tietueen tarkistuslistaa) ja säilyy päivitysten yli.

**Inline-muokkaus:** kaksoisnapsauta tehtäväkohteen nimikettä muokataksesi sitä paikan päällä. Tallenna painamalla Enter tai napsauttamalla muualle; peruuta painamalla Escape. Tyhjennä nimike kokonaan poistaaksesi kyseisen kohteen listalta.

**Linkit tehtäväkohteissa:** kun nimike sisältää markdown-linkin (`[title](url)`), linkkiä napsauttamalla URL avautuu vaihtamatta valintaruutua. Vaihda napsauttamalla rivin muuta kohtaa.

**Vain staattinen teksti:** interaktiivisuus edellyttää GFM-tehtävälistasyntaksia (`- [ ]` / `- [x]`). Tavalliset dynaamiset tilaviestit ilman tehtäväkohteita pysyvät vain luettavina. Dashboardilla, joka on avattu ilman tietuetta, kun markdown tulee `valueField`-kentästä, ensimmäinen vaihto kopioi sen staattiseen `text`-kenttään, jotta muutokset säilyvät.

**Tietosivulla:** dashboardilla, joka avataan tietueen kanssa (katso [Tietosivut](#detail-pages-pagerecord)), valinnat ja muokkaukset tallennetaan vain kyseiselle tietueelle. Tietueen ensimmäinen valinta alkaa siitä, mitä sen sivu näyttää, mukaan lukien `text`-kenttään jo tallennetut valinnat; sen jälkeen tietue näyttää oman tarkistuslistansa lasketun markdownin sijaan riippumatta siitä, tuliko se `text`- vai `valueField`-kentästä. Workflown `text` ja `valueField` eivät muutu, joten ilman tietuetta avattu dashboard ja kaikki muut tietueet säilyttävät näkymänsä. Tietue, jota kukaan ei ole vielä valinnut, näyttää saman kuin ennen.

Heym säilyttää nämä tarkistuslistat Chart Output -solmussa `recordData`-kenttänä, yksi merkintä tietuetta kohden (`{"ACME-1": {"text": "- [x] Call"}}`). Vain valintaruutujen valinnat ja muokkaukset kirjoittavat sitä: tallennus canvasilta, tekoälyn hienosäätö, palautus tai muokkaushistoria säilyttää tallennetun arvon, eikä tekoälyn lukema workflow sisällä sitä.

### Numeroidut listat

Tekstiwidgetit renderöivät markdownin **säilyttäen eksplisiittiset rivinumerot**. Aloita jokainen rivi numerolla, jonka haluat näkyvän (esim. `9.`, `8.`, `7.`). Heym ei numeroi rivejä uudelleen puolestasi.

**Miksi eksplisiittiset numerot?** Tavalliset markdownin järjestetyt listat (`1.`, `2.`, `3.`) muuttuvat HTML:n `<ol>`-listoiksi, jotka laskevat vain **ylöspäin** ensimmäisestä numerosta. Lista, joka on kirjoitettu muodossa `9.` / `8.` / `7.`, näkyisi tavallisessa markdown-renderöijässä muodossa `9`, `10`, `11`. Kun jokaisen rivin alkuun lisätään haluttu numero, tämä vältetään.

**Laskevat listat (esim. uusin ensin):** rakenna markdown workflow-silmukassa ja laske näytettävä numero kullekin kohteelle:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Tyypillinen kaava:

1. Hae tai rakenna kohdetaulukko (esim. HTTP → `body.videos`).
2. [Loop](./loop-node.md) taulukon yli; käytä rungon sisällä [Variable](./variable-node.md) -solmua `.add()`-metodilla lisätäksesi yhden numeroidun rivin jokaista iteraatiota kohden.
3. Silmukan **done**-haaran jälkeen käytä [Set](./set-node.md) -solmua `join("\n")`-toiminnolla kertyneeseen taulukkoon (tai vastaavaan) yhdeksi markdown-merkkijonoksi.
4. Osoita **Chart Output** -solmun `valueField` kyseiseen merkkijonoon (tai aseta staattinen `text`).

Esimerkki rivilausekkeesta silmukan sisällä (nimike `processVideos`, kohteilla `title` ja `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Tuloksena oleva markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Yksinkertaiselle nousevalle listalle, joka alkaa numerosta 1, lisää joko jokaisen rivin alkuun numero (`1.`, `2.`, `3.`) tai käytä silmukkaa `$loop.index + 1` -lausekkeella. Käytä [pistelistoja](#interactive-task-lists) (`- item`), kun numeroita ei tarvita.

## HTML-widgetit

Valitse **HTML** (`html`) kortille, jota mikään muu kaaviotyyppi ei piirrä. Sijoita merkintäkieli `html`-kenttään. Sen `$nodeLabel.field`-lausekkeet ratkeavat täsmälleen kuten [HTML output mapper](./html-output-mapper-node.md) -solmussa, joten mallipohja siirtyy sivun ja widgetin välillä muuttumattomana. Jos haluat näyttää ylävirrassa rakennetun HTML:n, kuten [LLM](./llm-node.md) -solmun vastauksen, jätä `html` tyhjäksi ja aseta `valueField` (sekä `dataPath`, kun rivit ovat sisäkkäisiä).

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

### Action-tuloste

Alkuperäisessä HTML Chart Output -solmussa on yksi **Action**-yhteys oikealla. Yhdistä se ensimmäiseen vaiheeseen, joka tulisi suorittaa, kun joku toimii kortin kanssa. Kyseisen haaran kautta saavutettavien Chart Output -solmujen on käytettävä HTML-tyyppiä ja lopetettava polkunsa.

Kortille, jonka nimike on `colorChanger`, kytke **Action → Switch**. Yhdistä `color_change`-tapaus solmuun **HTTP → Chart Output (HTML)** ja `redraw`-tapaus suoraan omaan HTML Chart Output -solmuunsa. Lähetä HTML-mallissa tapahtuma painikkeen click-käsittelijästä.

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

- `message` on valitsemasi teksti, enintään 1 024 merkkiä. Sijoita **Switch** heti Action-yhteyden perään ja käytä `$colorChanger.message`-lauseketta ohjataksesi viestit, kuten `color_change` ja `redraw`, omille poluilleen.
- `data` voi olla objekti, taulukko, merkkijono, numero, totuusarvo tai `null`. Lue se `$colorChanger.data`-lausekkeella tai käytä ominaisuuteen `$colorChanger.data.color` -lauseketta. Kutsu `window.heym.action(null, data)` lähettääksesi vain datan. Palvelin hyväksyy enintään 64 KiB JSON-dataa.
- [HTTP-solmu](./http-node.md) suorittaa pyynnön palvelimella workflown tunnistetiedoilla. HTML Chart Output voi näyttää vastauksen `$request.body`-lausekkeella, jos HTTP-solmun nimi on `request`. Palautetun HTML:n painikkeet lähettävät tapahtumat takaisin alkuperäisen kaavion Action-yhteyteen. Haara, joka ei palauta HTML:ää, jättää kortin ennalleen.

Aseta workflow-JSONissa `sourceHandle` alkuperäisestä HTML-solmusta lähtevään reunaan.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Action-haara käynnistyy vain toiminnosta. Dashboardin avaaminen tai päivittäminen suorittaa alkuperäisen renderöinnin. Jokainen toiminto aloittaa uuden suorituksen käyttäen dashboardin omistajan workflow-käyttöoikeuksia. Toiminnon vastaus näytetään sen lähettäneelle katsojalle. Tietosivulla haara saa myös `$page.record`-arvon. Käsittele viestiä ja dataa katsojan syötteenä.

### Sandbox

Dashboard näyttää HTML:n `<iframe sandbox="allow-scripts">` -kehyksessä, jolla on oma Content Security Policy. Widgetin sisältö voi tulla datasta, jota joku muu hallitsee, kuten taulukkorivi, HTTP-vastaus tai LLM-vastaus, joten kehys pitää sen erossa dashboardia katselevasta henkilöstä:

| Toimii | Estetty |
|-------|---------|
| Inline `<style>`, `<script>` ja SVG | Heymin evästeet, localStorage ja istunto: kehyksellä on läpinäkymätön origin |
| Tyylit, skriptit, kuvat ja fontit `https:`- ja `data:`-URL-osoitteilla | `fetch`, XHR, WebSocket, EventSource ja beaconit |
| Linkit, jotka avautuvat uuteen välilehteen (vain http(s)-URL-osoitteet ja polut Heymin sisällä) | Lomakkeet, ponnahdusikkunat, dialogit, lataukset ja Heym-välilehdellä navigointi |
| Animaatiot ja ajastimet | Sisäkkäiset kehykset, workerit, plugin-lisäosat ja `<base>` |

Kehys saa alkuarvonsa lausekkeiden, kuten `$stats.open`, kautta. [Action-haara](#action-output) voi toimittaa päivitetyn HTML:n Heym-dashboardin toiminnon jälkeen. Kehys seuraa dashboardin vaaleaa tai tummaa teemaa `color-scheme`-asetuksen kautta, sillä on läpinäkyvä tausta, ja se vierittyy, kun sisältö on widgetiä korkeampi. Samat sandbox-säännöt pätevät [Heym Work](../reference/heym-work.md) -sivuilla.

## Tilamerkit

`table` voi näyttää yhden sarakkeen värillisinä merkkeinä. Aseta solmun ominaisuuksissa **Status column** (tai DSL:ssä `statusColumn`) sarakkeen nimeksi. Jokainen arvo saa yhden viidestä sävystä, ja tavalliset sanat saavat sen ilman määritystä:

| Sävy | Oletussanat |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | kaikki muu |

Täsmäytys jättää huomiotta kirjainkoon sekä merkit `_` ja `-`, joten `IN_PROGRESS` ja `in-progress` ovat molemmat `waiting`. Lisää muille arvoille **Status tones**; merkintä ohittaa kyseisen arvon oletuksen:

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

Palvelin ratkaisee kunkin arvon sävyksi, joten Heym ja Heym Work näyttävät samat värit.

## Linkkipainikkeet

`table` voi muuttaa yhden sarakkeen painikkeiksi, jotka avaavat linkin. Aseta solmun ominaisuuksissa **Link column** (tai DSL:ssä `linkColumn`) sarakkeeksi, jonka soluissa on URL-osoite, ja halutessasi **Link button text** (`linkLabel`). Jokaisesta solusta tulee painike, joka avaa URL-osoitteensa uuteen välilehteen. Ilman painikkeen tekstiä painike näyttää vain linkkikuvakkeen:

| Solun arvo | Avaa |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Toisen sivuston uuteen välilehteen |
| `/dashboards` | Heymin sisäisen sivun uuteen välilehteen |

Vain `http://`- ja `https://`-osoitteet sekä polut, jotka alkavat yhdellä `/`-merkillä, muuttuvat painikkeiksi. Mikä tahansa muu arvo, kuten `javascript:` tai `//host`, pysyy tavallisena tekstinä, ja tyhjä solu ei näytä mitään.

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

Painike toimii [rivilinkin](../tabs/dashboard-tab.md#detail-pages) vieressä: painiketta napsauttamalla sen linkki avautuu uuteen välilehteen, ja napsauttamalla mitä tahansa muuta kohtaa rivillä avautuu edelleen tietosivu.

## Tietosivut: `$page.record`

Dashboard, joka avataan parametrilla `?record=<value>`, suorittaa jokaisen widgetin workflown kyseisellä arvolla muuttujassa `$page.record`. Taulukon rivilinkki avaa tällaisen sivun; katso [Tietosivut](../tabs/dashboard-tab.md#detail-pages). Ilman tietuetta avatulla dashboardilla ja lausekedialogissa `$page.record` on null. Solmu, jonka nimike on `page`, menee sen edelle.

Käytä sitä hakeaksesi sen yhden tietueen, jota sivu koskee, esimerkiksi [HTTP](./http-node.md) -solmussa:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` on napsautetun rivin arvo sellaisenaan, kuten `V-1002`, ei kenttiä sisältävä objekti. Löytääksesi kyseisen tietueen [DataTable](./datatable-node.md) -solmusta suodata sen tietuesarake arvolla: toiminto `find` suodattimella `{"vendor_id": "$page.record"}`. Polku, kuten `$page.record.id`, ei ratkea mihinkään, joten tekoälyn rakentama tai hienosäätämä widget pudottaa nuo kentät ja lukee sen sijaan `$page.record`-arvon.

Arvo tulee URL-osoitteesta, jota kuka tahansa voi muokata. Dashboard hyväksyy vain arvot, jotka ovat sen tietuemuodossa (oletuksena kirjaimet, numerot, `-`, `_` ja `.`), mutta kohtele sitä silti epäluotettavana syötteenä: välitä se paikkoihin, joissa solmu suojaa arvot, kuten HTTP-kyselyparametriin tai [DataTable](./datatable-node.md)- tai ClickHouse-suodattimen arvoon, äläkä koskaan rakenna kyselytekstiä liittämällä siihen merkkijonoja. Widgetit suoritetaan silti dashboardin omistajana, kuka tahansa sivun avaakin.

## Miten data ratkaistaan

1. Jos `dataPath` on asetettu, solmu seuraa kyseistä pistepolkua ylävirran tulosteeseen.
2. Muussa tapauksessa se etsii taulukkoa: ylätason listaa, `data`-taulukkoa tai ensimmäistä listamuotoista kenttää.
3. Suoraan [Data Table](./datatable-node.md) -solmusta (`{id, data, created_at}`) tulevat rivit luetaan niiden sarakkeet ylätasolla `id`-kentän vieressä, joten `labelField`, `valueField` ja `columns` nimeävät taulukon omat sarakkeet.
4. `table`-tyypissä jokaisesta rivistä tulee taulukkorivi `columns`-asetuksen (tai ensimmäisen rivin avainten) avulla. `statusColumn`-asetuksella payload sisältää myös kyseisen sarakkeen jokaisen arvon sävyn, ja `linkColumn`-asetuksella se sisältää linkkisarakkeen ja painikkeen tekstin.
5. `numeric`- ja `gauge`-tyypeissä arvo tulee `valueField`-kentästä ensimmäiseltä riviltä (tai ensimmäisestä numeerisesta kentästä).
6. `scatter`-tyypissä jokaisesta rivistä tulee `[xField, yField]`-piste.
7. `text`-tyypissä viesti otetaan `valueField`-kentästä ensimmäiseltä riviltä, kun se on asetettu, muuten staattisesta `text`-asetuksesta (muuten ensimmäisen rivin ensimmäisestä merkkijonokentästä).
8. `html`-tyypissä merkintäkieli on `html`-malli, kun se on asetettu, muuten `valueField` ensimmäiseltä riviltä. Toisin kuin `text`, se ei koskaan palaa toiseen merkkijonokenttään.

## Esimerkki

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

Mittari (yksi arvo suhteessa alueeseen):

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

Hajontakaavio (X/Y-pisteet):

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

Osuus (yksi palkki jaettuna osuuksiin + prosenttilegenda):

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

Alue (täytetty monisarjainen trendi):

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

Pylväsmittari (rivikohtainen gradienttimittari arvoineen):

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

Teksti (staattinen markdown-viesti — ylävirran rivejä ei tarvita):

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

Teksti (dynaaminen — viestimerkkijono tuotetaan ylävirrassa ja haetaan `valueField`-kentän kautta):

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

HTML (mukautettu kortti; arvot tulevat ylävirran lausekkeista):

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

## Esimerkki AI-kehotuksista

Kun luot widgetin **AI**-toiminnolla, tällaiset kehotukset vastaavat selkeästi jokaista tyyppiä:

- **Bar** — "Näytä viimeisen 6 kuukauden kuukausittainen liikevaihto pystysuorana pylväskaaviona esimerkkidatalla."
- **Line** — "Piirrä päivittäiset aktiiviset käyttäjät viimeisen 14 päivän ajalta viivakaaviona."
- **Area** — "Näytä muistin ja suorittimen käyttö viimeisen 24 tunnin ajalta aluekaaviona kahdella sarjalla. Käytä esimerkkidataa."
- **Pie** — "Jaa suorituksen tila (success, error, cancelled) piirakkakaaviona."
- **Table** — "Näytä 10 eniten suoritettua workflowta vieritettävänä taulukkona, jossa on sarakkeet name ja runs. Käytä esimerkkidataa."
- **Numeric** — "Näytä tämän päivän workflow-suoritusten kokonaismäärä yhtenä KPI-arvona, jonka yksikkö on 'runs'. Käytä esimerkkidataa."
- **Gauge** — "Näytä nykyinen suorittimen käyttöaste mittarina 0–100 prosenttia."
- **Scatter** — "Piirrä pyyntöjen viive suhteessa payloadin kokoon hajontakaaviona esimerkkidatalla."
- **Proportion** — "Näytä eniten käytetyt kielet osuuspalkkina: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Käytä esimerkkidataa."
- **Bar gauge** — "Näytä vapaa levytila jokaisella volyymilla (sda1–sda7) pylväsmittarina gigatavuina. Käytä esimerkkidataa."
- **HTML**: "Lisää HTML-kortti, jossa on liukuvärinen tausta ja joka näyttää julkaisuvalmiuden arvona 86 % edistymispalkin kanssa sekä 12/14 tarkistusta läpäisty. Käytä esimerkkidataa."
- **Text** — "Lisää tekstiwidget, jossa on markdown-tarkistuslista (yksi valittu kohde, kaksi valitsematonta), tai listaa 5 uusinta opetusvideota laskevassa järjestyksessä (5. ... 1.) YouTube-linkkeineen — aloita jokainen rivi eksplisiittisellä numerolla (`5. Title`, `4. Title`, …)."

## Liittyvät

- [Dashboard-välilehti](../tabs/dashboard-tab.md) — rakenna ja järjestele widgetit
- [Output-solmu](output-node.md) — tavallisten workflowjen päätesolmu
