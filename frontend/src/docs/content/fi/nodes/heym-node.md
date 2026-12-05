# Heym

**Heym**-solmu lukee workfloweja, suoritushistoriaa ja [kanban-tauluja](../tabs/board-tab.md) sekä lähettää viestejä [Heym Chatiin](../tabs/chat-tab.md). Käytä sitä instanssin inventaarioiden, suoritusyhteenvetojen tai taulun kortteja koskevien raporttien rakentamiseen tai antaaksesi tehtävän Heym-assistentille workflowsta käsin.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 1 |
| Tulosteet | 1 tai 2 (OUT ja QUESTION) Send Chat Message -toiminnolla, kun se odottaa vastausta ja tallentaa chat-historian |
| Operaatiot | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Tunnistetiedot | Ei vaadita |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `heymOperation` | Valinta | Suoritettava lukutoiminto |
| `heymWorkflowId` | UUID | Kohdeworkflow. Pakollinen toiminnoille `getWorkflow` ja `getExecutionHistory`. Aseta se arvoon `all` kohdassa `getExecutionHistory`, jos haluat lukea jokaisen tavoitettavissa olevan workflown. Lausekekelpoinen. |
| `heymLimit` | Merkkijono | Palautettavien rivien enimmäismäärä. **Jätä tyhjäksi tai syötä `0`, jos haluat palauttaa kaiken** – tämä on oletusarvo. Lausekekelpoinen. |
| `heymStatus` | Merkkijono | Valinnainen tilasuodatin `getExecutionHistory`-toiminnoille. Lausekekelpoinen. |
| `heymSinceDays` | Merkkijono | Valinnainen takautuva ajanjakso päivinä `getExecutionHistory`-toiminnoille. Lausekekelpoinen. |
| `heymBoardId` | UUID | **Board ID** `getBoard`-toiminnoille. Käytä Board-välilehden URL-osoitteesta löytyvää boardin UUID:tä. |
| `heymBoardColumnId` | UUID | **Column ID** `getBoardColumn`-toiminnoille. Käytä `getBoard`-toiminnon palauttamaa sarakkeen UUID:tä. |
| `heymBoardCardId` | UUID | **Card ID** `getBoardCardId`-toiminnoille. Käytä kortin UUID:tä, jonka saat `getBoardColumn`-toiminnosta, tai kortin URL-osoitteen viimeistä osaa. |
| `heymChatMessage` | Merkkijono | **Message** `sendChatMessage`-toiminnoille. Pakollinen, enintään 20 000 merkkiä. Lausekekelpoinen. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Oletuksena pois päältä. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Oletuksena pois päältä. Ei voi olla päällä samanaikaisesti **Don't save chat history** -asetuksen kanssa. |
| `heymChatConversationId` | UUID | **Conversation ID**, jota jatketaan. Näytetään, kun **Continue a conversation** on päällä. Lausekekelpoinen. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Oletuksena pois päältä. |

Workflow-valitsin on haettava pudotusvalikko, joka listaa jokaisen tavoitettavissa olevan workflown. Hae suoritushistoria -toiminnossa sen ensimmäinen kohde on **All workflows**.

Valitse haettavalla valitsimella käytettävissä oleva taulu nimen perusteella. Sarakkeen tai kortin valintaa varten valitse ensin sen taulu ja valitse sitten sarake nimen tai kortti otsikon perusteella. Valinta täyttää vastaavan ID-kentän. Voit myös kirjoittaa UUID:n tai lausekkeen suoraan kyseiseen kenttään. Kun Heym on yhdistetty Agent-työkaluksi, käytä ID:n vieressä olevaa Agent-kuvaketta, jotta agentti voi toimittaa sen suorituksen aikana.

## Käyttöalue

Tulokset rajataan **käyttäjään, jolle suoritus kuuluu** – samaan käyttäjään, jolle sen tunnistetiedot ja globaalit muuttujat ratkeavat:

- **Joku suorittaa workflown.** Canvasilta, API:sta, execution tokenilla, Chatista tai MCP:stä käynnistetty suoritus lukee käynnistäjänsä käyttöoikeuksilla. Jaetun workflown suorittava yhteistyökumppani näkee workflowt, jotka hän voi itse avata – ei omistajan workflowita.
- **Kukaan ei suorita sitä.** Cron-, portaali-, alustatapahtuma-, anonyymi webhook- ja muut trigger-käynnistykset kuuluvat **workflown omistajalle**, joten solmu lukee omistajan käyttöoikeuksilla.

Tälle käyttäjälle näkyvä joukko on:

- workflowt, jotka hän omistaa,
- workflowt, jotka on jaettu suoraan hänelle,
- workflowt, jotka on jaettu tiimille, johon hän kuuluu,
- kaikki instanssin workflowt, kun hän on [instanssin ylläpitäjä](../tabs/workflows-tab.md#instance-administration).

Sama workflow voi siis palauttaa eri tuloksia riippuen siitä, kuka sen suorittaa. Tähän solmuun rakennettu ajastettu raportti palauttaa omistajan näkymän jokaisella Cron-suorituksella, kun taas tiimikaveri, joka testaa sitä editorista, näkee oman näkymänsä.

> **Kirjoitusoikeus ulottuu trigger-käynnistyksiin.** Kuka tahansa, jolla on workflowhun **Write**-oikeus, voi asettaa Cronin tai muun triggerin Heym-solmun eteen. Kyseinen suoritus kuuluu omistajalle, joten se lukee omistajan käyttöoikeuksilla, ja sen tuloste päätyy workflown suoritushistoriaan, jonka yhteistyökumppanit voivat avata. Anna **Read**-oikeus ihmisille, joiden ei pitäisi päästä käsiksi siihen, mihin sinä pääset; katso [Workflowjen jakaminen](../reference/workflow-organization.md#sharing-workflows). Jos haluat pitää workflown suoritustiedot poissa jokaisesta Heym-solmusta, kytke päälle [Suoritushistorian salaus](../reference/run-history-encryption.md): salatut suoritukset lasketaan, mutta niitä ei koskaan listata. Pidä salaisuudet tunnistetiedoissa sen sijaan, että liittäisit ne solmujen kenttiin, koska **Get Workflow** palauttaa solmujen konfiguraation sellaisena kuin se tallennettiin.

Workflow, johon et pääse käsiksi, ja workflow, jota ei ole olemassa, tuottavat saman virheilmoituksen, joten solmua ei voi käyttää workflow-tunnisteiden selvittämiseen.

Board-operaatiot käyttävät boardin käyttöoikeuksia. Suorituksen käyttäjä voi lukea boardeja, jotka hän omistaa tai jotka on jaettu hänelle suoraan tai tiimin kautta. Sarakkeet ja kortit perivät käyttöoikeudet yläboardiltaan.

**Send Chat Message** noudattaa samaa sääntöä: viesti menee sen henkilön Chatiin, joka suoritti workflown, ja Cron-, portaali-, tapahtuma- tai muulla triggerillä käynnistetyssä suorituksessa workflown omistajan Chatiin. Jaettua workflowta suorittava yhteistyökumppani kirjoittaa omaan Chatiinsa omalla oletusmallillaan, ei koskaan omistajan Chatiin. Koska **Write**-yhteistyökumppani voi asettaa triggerin solmun eteen, hän voi saada omistajan Chatin toimimaan, myös workflowjen rakentamisen osalta, samalla tavalla kuin trigger-käynnistykset käyttävät omistajan tunnistetietoja. Jaa **Read**-oikeus ihmisille, joiden ei pitäisi.

## Operaatiot

### Listaa Workflowt

Palauttaa jokaisen workflown, johon suorituksen käyttäjä pääsee käsiksi, viimeksi päivitetty ensin.

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow-yhteenvetojen taulukko |
| `$nodeLabel.workflows[0].id` | Workflown UUID |
| `$nodeLabel.workflows[0].name` | Workflown nimi |
| `$nodeLabel.workflows[0].description` | Kuvaus tai `null` |
| `$nodeLabel.workflows[0].active` | Onko workflow aktiivinen |
| `$nodeLabel.workflows[0].folder_id` | Kansion UUID tai `null` |
| `$nodeLabel.workflows[0].updated_at` | Viimeisimmän tallennuksen ISO-aikaleima |
| `$nodeLabel.workflows[0].node_count` | Kuinka monta solmua workflow sisältää |
| `$nodeLabel.total` | Täysi tavoitettavissa oleva määrä **ennen** rajan soveltamista |

`total` on tarkoituksella rajoittamaton määrä, joten `$inventory.total` raportoi edelleen todellisen koon, vaikka rajoittaisit palautettavia rivejä. **Raja**-kentän tyhjentäminen tai arvon `0` asettaminen palauttaa jokaisen workflown – tämä on oletusarvo.

### Hae Workflow

Palauttaa yhden workflown identiteetin ja rakenteen.

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflown identiteetti |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflown metadata |
| `$nodeLabel.node_count` | Solmujen määrä |
| `$nodeLabel.nodes` | Taulukko muotoa `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Taulukko muotoa `{ id, source, target, sourceHandle, targetHandle }` |

`data` sisältää **solmun täyden konfiguraation** – kaikki kentät sellaisina kuin ne tallennettiin. Juuri se tekee tarkastuksen mahdolliseksi: et voi skannata workflowa API-avaimen varalta, jos solmu kieltäytyy näyttämästä kenttää.

Tämä ei myönnä käyttöoikeuksia, joita suorituksen käyttäjällä ei jo olisi. Solmu rajautuu workflowihin, jotka kyseinen käyttäjä voi joka tapauksessa avata editorissa (omistaja trigger-käynnistyksessä), eivätkä tallennetut tunnistetietojen salaisuudet siltikään näy täällä: solmun data sisältää vain tunnistetietojen **id:t**, kun salaisuudet itse säilyvät salattuina tunnistetietotaulussa.

### Kovakoodattujen salaisuuksien skannaaminen

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Anna agentille `$detail.nodes` ja pyydä sitä merkitsemään kaikki `data`-arvot, jotka näyttävät elävältä avaimelta tai tokenilta. Tarkkailun arvoisia kenttiä ovat vapaatekstikentät – HTTP-solmujen `curl`, LLM- ja Agent-solmujen `userMessage` ja `systemInstruction` sekä Python-työkalujen rungot – sillä tunnistetietojen id on harmiton UUID, mutta liitetty `sk-…` ei ole.

### Hae suoritushistoria

Palauttaa yhden workflown tai – kun valitset **All workflows** – jokaisen tavoitettavissa olevan workflown suoritushistoriakirjaukset, uusin ensin.

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.executions` | Suoritushistoriakirjausten taulukko |
| `$nodeLabel.executions[0].id` | Suorituksen UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` ja niin edelleen |
| `$nodeLabel.executions[0].started_at` | ISO-aikaleima |
| `$nodeLabel.executions[0].execution_time_ms` | Todellinen kestoaika |
| `$nodeLabel.executions[0].trigger_source` | Mikä käynnisti suorituksen, esimerkiksi `cron` tai `heym_event` |
| `$nodeLabel.executions[0].recovered` | Palautettiinko suoritus kaatumisen jälkeen |
| `$nodeLabel.executions[0].inputs` | Mitä suoritus vastaanotti – trigger-payload tai kutsujan syöte |
| `$nodeLabel.executions[0].outputs` | Workflown tuloste kyseiselle suoritukselle |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, johon historia kuuluu, tai `null`, kun valittuna on **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | **All workflows** -valinnalla workflow, johon kukin suoritus kuuluu |
| `$nodeLabel.total` | Vastaavien suoritusten kokonaismäärä **ennen** rajaa |
| `$nodeLabel.by_status` | Tilakohtaiset lukumäärät, esimerkiksi `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Ajanjakson alku tai `null` koko historialle |
| `$nodeLabel.encrypted_skipped` | Suoritukset, jotka on jätetty pois `executions`-taulukosta, koska niiden workflow [salaa suoritushistoriansa](../reference/run-history-encryption.md) |

Kirjaukset sisältävät sekä `inputs` että `outputs` – mitä suoritus vastaanotti ja mihin se vastasi – mutta eivät koskaan `node_results`-kenttää: solmukohtainen jäljitys on taulukon suurin sarake ja jättäisi kaiken muun varjoonsa. Hae yksittäinen suoritus API:n kautta, kun tarvitset täydellisen jäljityksen.

`total` ja `by_status` kuvaavat aina **koko** vastaavaa historiaa, vaikka **Raja** rajoittaisi palautettavien kirjausten määrää – joten voit hakea viisi viimeisintä suoritusta ja silti raportoida tarkan virhemäärän.

Jätä **Päivää sitten** tyhjäksi kattaaksesi kaiken, **Tilasuodatin** tyhjäksi sisällyttääksesi jokaisen tilan ja **Raja** tyhjäksi tai arvoon `0` palauttaaksesi jokaisen kirjauksen.

**All workflows** kattaa saman joukon kuin [Listaa Workflowt](#list-workflows), ja `total` ja `by_status` laskevat silloin suoritukset kaikkien niiden yli. Se vastaa instanssin laajuisiin kysymyksiin yhdessä solmussa, esimerkiksi kuinka monta suoritusta epäonnistui viimeisen vuorokauden aikana, ilman että workflow-listaa täytyy käydä ensin läpi silmukassa.

### Board-lukutoiminnot

| Operaatio | Tulos |
|-----------|--------|
| **Get Board** (`getBoard`) | Boardin `id`, `name`, `description`, `auto_advance` ja `columns` boardin järjestyksessä. Jokaisella sarakkeella on `id`, `board_id`, `name`, `position` ja `color`. |
| **Get Board Column** (`getBoardColumn`) | Sarakkeen kentät, `ai_instructions` ja `cards` sarakkeen järjestyksessä. Jokaisella kortilla on `id`, `board_id`, `column_id`, `title`, `position`, `run_status` ja `path`. Tyhjä sarake palauttaa `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kortin kentät sekä `content`, `card_metadata`, `created_at` ja `updated_at`. `fields`-objekti sisältää `assignee_user_id`, `priority`, `due_date` ja `labels`. |

Esimerkiksi aseta solmussa, jonka tunniste on `board`, **Board ID** -kentän arvoksi `$input.board_id`. Aseta seuraavassa Heym-solmussa, jonka tunniste on `column`, **Column ID** -kentän arvoksi `$board.columns[0].id`. Jos sarakkeessa on kortteja, välitä `$column.cards[0].id` **Get Board Card by ID** -toiminnolle. Käytä palautettua `path`-arvoa ja Heym-osoitettasi linkittääksesi suoraan korttiin.

Käytä `$board.columns[0].name` -arvoa sarakkeen nimenä ja `$column.cards[0].title` -arvoa kortin näyttönimenä.

### Lähetä Chat-viesti

Lähettää yhden viestin [Heym Chatiin](../tabs/chat-tab.md) – samaan assistenttiin kuin Chat-välilehti, MCP `heym_chat` ja A2A. Se voi vastata, käyttää työkalujaan, suorittaa workfloweja ja rakentaa: tallentaa, testata ja viimeistellä workfloweja sekä luoda skillejä. Vuoro käyttää **Chat default model** -mallia sen käyttäjän osalta, jolle suoritus kuuluu, joten solmussa ei ole malli- tai tunnistetietokenttää. Valitse kyseinen malli Chat-välilehdeltä; ilman sitä solmu epäonnistuu ja kertoo siitä.

| Kytkin | Pois (oletus) | Päällä |
|--------|---------------|----|
| **Don't save chat history** | Vuoro tallennetaan keskusteluna Chat-välilehdelle ja näytetään workflow-kuvakkeella | Vuoro suoritetaan väliaikaisessa keskustelussa, jota ei koskaan listata ja joka poistetaan vuoron päätyttyä |
| **Continue a conversation** | Uusi keskustelu alkaa | Viesti kirjoitetaan **Conversation ID** -kentässä määritettyyn keskusteluun |
| **Don't wait for the reply** | Solmu odottaa vastausta | Solmu palautuu heti, kun viesti on hyväksytty; vuoro viimeistellään taustalla |

**Don't save chat history** ja **Continue a conversation** eivät voi olla molemmat päällä: jatkettava keskustelu tallennetaan.

Kun **Continue a conversation** on päällä, poistettu, olematon tai toiselle henkilölle kuuluva keskustelu epäonnistuttaa solmun virheellä `Conversation not found or not accessible`. Solmu ei koskaan aloita uutta keskustelua sen sijaan. Myös keskustelu, joka on yhä käynnissä, epäonnistuttaa solmun. **Don't wait for the reply** -asetuksella nämä tarkistukset tehdään silti ennen kuin solmu palautuu.

**Tulosteet.** Kun solmu odottaa vastausta ja tallentaa chat-historian, sillä on kaksi tulostetta:

| Vuoro päättyy | Tuloste | `status` |
|--------------------|--------|----------|
| Vastaus | OUT | `completed` |
| Stop Chat-välilehdellä solmun odottaessa | OUT | `canceled` |
| Tarkentava kysymys | QUESTION | `input_required` |
| Täytettävä tunnistetietolomake | QUESTION | `auth_required` |

QUESTION-tuloste ei pysäytä suoritusta. Yhdistä se solmuun, joka kysyy henkilöltä, esimerkiksi Slackiin tai sähköpostiin, ja vastaa myöhemmässä suorituksessa **Continue a conversation** -asetuksella ja samalla `conversation_id`-tunnuksella.

**Don't wait for the reply** -asetuksella vastaus ei koskaan saavu solmuun, ja **Don't save chat history** -asetuksella keskustelu poistetaan, joten kysymykseen ei voisi vastata myöhemmin. Molemmissa tapauksissa solmulla on vain OUT: se laukeaa arvolla `status: "started"` odottamatta ja jokaisella `status`-arvolla, myös `input_required`, ilman historiaa. Kummankin kytkimen päälle kytkeminen poistaa reunat, joista QUESTION lähti.

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.conversation_id` | Keskustelu, johon viesti meni, tai `null` ilman historiaa |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` tai `started` |
| `$nodeLabel.reply` | Assistentin vastaus |
| `$nodeLabel.questions` | QUESTION-tulosteessa tarkentavat kysymykset, jotka se esitti, kukin sisältäen `id`, `text` (itse kysymys) ja `type`, sekä `options`, kun se tarjoaa vaihtoehtoja; muulloin `[]` |
| `$nodeLabel.tool_names` | Työkalut, joita vuoro käytti |
| `$nodeLabel.verified` | `true`, kun vuoro tallensi workflown, jonka uusin testisuoritus läpäisi |
| `$nodeLabel.workflow_links` | `{ name, url }` jokaiselle vuoron tallentamalle workflowlle |
| `$nodeLabel.eval_suite_links` | `{ name, url }` jokaiselle vuoron tallentamalle eval-sarjalle |
| `$nodeLabel.credential_form_urls` | Heymissä avattavat tunnistetietolomakkeet, kun `auth_required` |

Odottamatta tuloste on vain `conversation_id` ja `status: "started"`.

**Pysäyttäminen ja aikakatkaisut.** Suorituksen pysäyttäminen tai workflown aikakatkaisun saavuttaminen solmun odottaessa pysäyttää myös chat-vuoron. **Don't wait for the reply** -asetuksella aloitettu vuoro jatkuu workflown päätyttyä. Kun chat-historia on tallennettu, pysäytä se Chat-välilehdeltä, jossa sen keskustelu näkyy. Kun myös **Don't save chat history** on päällä, keskustelua ei koskaan listata, joten vuoro suoritetaan loppuun asti.

**Silmukat.** Chat-vuoro voi suorittaa workflown, joka lähettää jälleen chat-viestin. Jokainen tällainen hyppy ja jokainen alityöworkflown kutsu lasketaan rajaan 5; seuraava viesti epäonnistuu virheellä `Max Heym Chat call depth exceeded`.

**Klusterit.** Workflow, jossa on tämä operaatio, suoritetaan pääinstanssissa.

## Esimerkkiworkflow

**Päivittäinen instanssin yhteenveto**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` merkitty nimellä `inventory`
- **Loop** käy läpi `$inventory.workflows` -taulukon
- **Heym** `getExecutionHistory` asetuksilla `heymWorkflowId` (loop-kohteen `id`), `heymSinceDays` arvolla `1` ja `heymLimit` arvolla `5`
- **LLM** muuntaa kerätyt suoritukset ja tilalukumäärät luettavaksi yhteenvedoksi

## Huomioita

- Tunnistetietoja ei tarvita; solmu lukee samaa tietokantaa, jolla Heym toimii. Send Chat Message käyttää suorituksen käyttäjän Chatin oletusmallia.
- **Raja** on sama kenttä molemmille listausoperaatioille, ja se tarkoittaa molemmissa samaa: tyhjä tai `0` palauttaa kaiken.
- Solmu ottaa normaalin syötteen ja voidaan liittää Agent-solmuun työkaluna, joten agentti voi vastata Heym-instanssiasi koskeviin kysymyksiin – tai auditoida sen.
- `getWorkflow`-payloadit kasvavat workflown mukana: pitkät promptit ja Python-työkalujen rungot kulkevat kaikki `data`-kentässä.
- Yhdistä se [Heym Triggeriin](./heym-trigger-node.md), jotta voit reagoida workflow-muutoksiin heti niiden tapahtuessa sen sijaan, että kyselisit aikataulun mukaan.

## Liittyvät

- [Heym Trigger](./heym-trigger-node.md) – Käynnistä workflow alustan tapahtumista
- [Suorita](./execute-node.md) – Suorita toinen workflow sen kuvaamisen sijaan
- [Loop](./loop-node.md) – Toista toiminto palautetun workflow-listan yli
