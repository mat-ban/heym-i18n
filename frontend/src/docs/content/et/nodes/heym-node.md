# Heym

**Heym** node loeb workflow'sid, käivituste ajalugu ja [kanban-tahvleid](../tabs/board-tab.md) ning saadab sõnumeid [Heym Chatti](../tabs/chat-tab.md). Kasutage seda instantsi inventuuride, käivituste kokkuvõtete või tahvli kaartide kohta käivate raportite koostamiseks või ülesande andmiseks Heymi assistendile workflow'st.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 1 |
| Väljundid | 1 või 2 (OUT ja QUESTION) toiminguga Send Chat Message, kui see ootab vastust ja salvestab chati ajaloo |
| Operatsioonid | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Mandaat | Pole vajalik |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `heymOperation` | Valik | Millist lugemist teostada |
| `heymWorkflowId` | UUID | Siht-workflow. Nõutav toimingute `getWorkflow` ja `getExecutionHistory` puhul. Seadke see `getExecutionHistory` puhul väärtusele `all`, et lugeda iga workflow'd, millele pääsete juurde. Toetab avaldisi. |
| `heymLimit` | String | Maksimaalne tagastatavate ridade arv. **Jätke tühjaks või sisestage `0`, et tagastada kõik** — see on vaikeväärtus. Toetab avaldisi. |
| `heymStatus` | String | Valikuline olekufilter `getExecutionHistory` jaoks. Toetab avaldisi. |
| `heymSinceDays` | String | Valikuline tagasivaade päevades `getExecutionHistory` jaoks. Toetab avaldisi. |
| `heymBoardId` | UUID | **Board ID** toimingu `getBoard` jaoks. Kasutage tahvli UUID-d Board vahekaardi URL-ist. |
| `heymBoardColumnId` | UUID | **Column ID** toimingu `getBoardColumn` jaoks. Kasutage veeru UUID-d, mille saate toimingust `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** toimingu `getBoardCardId` jaoks. Kasutage kaardi UUID-d, mille saate toimingust `getBoardColumn`, või kaardi URL-i viimast lõiku. |
| `heymChatMessage` | String | **Message** toimingu `sendChatMessage` jaoks. Nõutav, kuni 20 000 tähemärki. Toetab avaldisi. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Vaikimisi väljas. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Vaikimisi väljas. Ei saa olla korraga sees koos **Don't save chat history**-ga. |
| `heymChatConversationId` | UUID | **Conversation ID**, mida jätkata. Kuvatakse, kui **Continue a conversation** on sees. Toetab avaldisi. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Vaikimisi väljas. |

Workflow valija on otsitav rippmenüü, mis loetleb iga workflow, millele pääsete juurde. Toimingus Käivituste ajaloo hankimine on selle esimene üksus **All workflows**.

Valige otsitava valijaga juurdepääsetav tahvel nime järgi. Veeru või kaardi valimiseks valige esmalt selle tahvel, seejärel veerg nime või kaart pealkirja järgi. Valik täidab vastava ID välja. Võite sisestada ka UUID või avaldise otse sellesse välja. Kui Heym on ühendatud Agendi tööriistana, kasutage ID kõrval olevat Agendi ikooni, et agent saaks selle käitusajal edastada.

## Juurdepääsu ulatus

Tulemused on piiratud **kasutajaga, kellele käivitus kuulub** — sama kasutajaga, kelle jaoks selle mandaadid ja globaalsed muutujad lahendatakse:

- **Keegi käivitab workflow.** Lõuendilt, API-st, execution tokeniga, Chatist või MCP-st algatatud käivitus loeb algataja juurdepääsuulatusega. Ühiskasutatavat workflow'd käivitav kaastöötaja näeb workflow'sid, mida ta ise avada saab, mitte omaniku omi.
- **Keegi ei käivita seda.** Cron-, portaal-, platvormisündmuse, anonüümse webhooki ja muud triggeriga käivitused kuuluvad **workflow omanikule**, seega loeb node omaniku juurdepääsuulatusega.

Selle kasutaja jaoks on nähtav kogum:

- workflow'd, mille ta omab,
- workflow'd, mis on temaga otse jagatud,
- workflow'd, mis on jagatud meeskonnaga, kuhu ta kuulub,
- kõik instantsi workflow'd, kui ta on [instantsi administraator](../tabs/workflows-tab.md#instance-administration).

Seega võib sama workflow tagastada erinevaid tulemusi sõltuvalt sellest, kes seda käivitab. Sellele node'ile ehitatud ajastatud aruanne tagastab igal Cron-käivitusel omaniku vaate, samas kui seda redaktorist testiv meeskonnakaaslane näeb oma vaadet.

> **Kirjutamisõigus ulatub triggeriga käivitusteni.** Igaüks, kellel on workflow'le **Write**-õigus, saab asetada Croni või muu triggeri Heymi node'i ette. See käivitus kuulub omanikule, seega loeb see omaniku juurdepääsuulatusega ja selle väljund jõuab workflow käivituste ajalukku, mille kaastöötajad saavad avada. Andke **Read**-õigus inimestele, kes ei peaks jõudma sinna, kuhu teie pääsete; vt [Workflow'de jagamine](../reference/workflow-organization.md#sharing-workflows). Et hoida workflow käivituste andmed igast Heymi node'ist eemal, lülitage sisse [Käivituste ajaloo krüpteerimine](../reference/run-history-encryption.md): krüpteeritud käivitusi loendatakse, kuid neid ei listita kunagi. Hoidke saladused mandaatides, mitte ärge kleepige neid node'i väljadele, sest **Get Workflow** tagastab node'i konfiguratsiooni nii, nagu see salvestati.

Workflow, millele teil puudub juurdepääs, ja workflow, mida ei eksisteeri, annavad sama veateate, seega ei saa node'i kasutada workflow'de id-de sondeerimiseks.

Boardi operatsioonid kasutavad tahvli õigusi. Käivituse kasutaja saab lugeda tahvleid, mis kuuluvad talle või mis on temaga otse või meeskonna kaudu jagatud. Veerud ja kaardid pärandavad juurdepääsu oma ülemtahvlilt.

**Send Chat Message** järgib sama reeglit: sõnum läheb selle isiku Chatti, kes workflow käivitas, ning Croni, portaaali, sündmuse või muu triggeriga käivituse korral workflow omaniku Chatti. Ühiskasutatavat workflow'd käivitav kaastöötaja kirjutab oma Chatti oma vaikemudeliga, mitte kunagi omaniku Chatti. Kuna **Write**-kaastöötaja saab asetada triggeri node'i ette, saab ta panna omaniku Chati tegutsema, sealhulgas workflow'sid ehitama, samamoodi nagu triggeriga käivitused kasutavad omaniku mandaate. Jagage **Read**-õigust inimestele, kes ei peaks.

## Operatsioonid

### Workflow'de loetlemine

Tagastab iga workflow, millele käivituse kasutaja pääseb juurde, kõige hiljuti uuendatud esimesena.

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow kokkuvõtete massiiv |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow nimi |
| `$nodeLabel.workflows[0].description` | Kirjeldus või `null` |
| `$nodeLabel.workflows[0].active` | Kas workflow on aktiivne |
| `$nodeLabel.workflows[0].folder_id` | Kausta UUID või `null` |
| `$nodeLabel.workflows[0].updated_at` | Viimase salvestamise ISO ajatempel |
| `$nodeLabel.workflows[0].node_count` | Mitu node'i workflow sisaldab |
| `$nodeLabel.total` | Täielik juurdepääsetav arv **enne** limiidi rakendamist |

`total` on tahtlikult piiramata arv, seega `$inventory.total` raporteerib endiselt tegelikku suurust ka siis, kui piirate tagastatavaid ridu. **Limit** välja tühjendamine või selle seadmine väärtusele `0` tagastab iga workflow — mis on vaikeväärtus.

### Workflow hankimine

Tagastab ühe workflow identiteedi ja kuju.

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow identiteet |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow metaandmed |
| `$nodeLabel.node_count` | Node'ide arv |
| `$nodeLabel.nodes` | Massiiv kujul `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Massiiv kujul `{ id, source, target, sourceHandle, targetHandle }` |

`data` on **täielik node'i konfiguratsioon** — iga väli nii, nagu see salvestati. Just see teeb auditeerimise võimalikuks: te ei saa workflow'd skaneerida API võtme osas, mille keegi väljale kleepis, kui node keeldub välja näitamast.

See ei anna juurdepääsu, mida käivituse kasutajal juba ei olnud. Node on piiratud workflow'dega, mille see kasutaja saab niikuinii redaktoris avada (omanik triggeriga käivituse korral), ja salvestatud mandaadi saladused ei ole endiselt siin: node'i andmed sisaldavad ainult mandaadi **id-sid**, samal ajal kui saladused ise asuvad krüpteeritult mandaatide tabelis.

### Kõvakodeeritud saladuste skaneerimine

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Andke agendile `$detail.nodes` ja paluge tal märkida iga `data` väärtus, mis näeb välja nagu elus võti või token. Väljad, mida tasub jälgida, on vabatekstilised — `curl` HTTP node'idel, `userMessage` ja `systemInstruction` LLM ja Agent node'idel ning Python tööriistade kehad — sest mandaadi id on kahjutu UUID, kuid kleepitud `sk-…` ei ole.

### Käivituste ajaloo hankimine

Tagastab ühe workflow või — kui valite **All workflows** — iga juurdepääsetava workflow käivituste ajaloo kirjed, uusimad esimesena.

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.executions` | Ajalookirjete massiiv |
| `$nodeLabel.executions[0].id` | Käivituse UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` jne |
| `$nodeLabel.executions[0].started_at` | ISO ajatempel |
| `$nodeLabel.executions[0].execution_time_ms` | Tegelik kestus |
| `$nodeLabel.executions[0].trigger_source` | Mis käivituse algatas, näiteks `cron` või `heym_event` |
| `$nodeLabel.executions[0].recovered` | Kas käivitus taastati pärast kokkujooksmist |
| `$nodeLabel.executions[0].inputs` | Mida käivitus vastu võttis – triggeri payload või kutsuja sisend |
| `$nodeLabel.executions[0].outputs` | Workflow väljund selle käivituse kohta |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, kuhu ajalugu kuulub, või `null` valikuga **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Valikuga **All workflows** workflow, kuhu iga käivitus kuulub |
| `$nodeLabel.total` | Sobivate käivituste koguarv **enne** limiiti |
| `$nodeLabel.by_status` | Loendid staatuse kaupa, näiteks `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Akna algus või `null` kogu ajaloo korral |
| `$nodeLabel.encrypted_skipped` | Käivitused, mis on `executions`-ist välja jäetud, sest nende workflow [krüpteerib oma käivituste ajaloo](../reference/run-history-encryption.md) |

Kirjed sisaldavad nii `inputs` kui ka `outputs` – mida käivitus vastu võttis ja mida tagastas –, kuid mitte kunagi `node_results`: iga sõlme jälg on tabeli suurim veerg ja varjutaks kõik allavoolu jääva. Kui vajate täielikku jälge, hankige üksik käivitus API kaudu.

`total` ja `by_status` kirjeldavad alati **kogu** sobivat ajalugu, isegi kui **Limit** piirab tagastatavate kirjete arvu — seega saate hankida viis viimast käivitust ja siiski esitada täpse veaarvu.

Jätke **Since (days)** tühjaks, et hõlmata kõike, **Status filter** tühjaks, et kaasata kõik staatused, ning **Limit** tühjaks või `0`, et tagastada iga kirje.

**All workflows** hõlmab sama kogumit nagu [Workflow'de loetlemine](#list-workflows), ning `total` ja `by_status` loendavad siis käivitusi kogu selle ulatuses. See vastab instantsiülestele küsimustele ühes node'is, näiteks kui palju käivitusi viimase ööpäeva jooksul ebaõnnestus, ilma et peaks enne workflow'de loendi läbi tsüklitama.

### Boardi lugemised

| Operatsioon | Tulemus |
|-----------|--------|
| **Get Board** (`getBoard`) | Tahvli `id`, `name`, `description`, `auto_advance` ja `columns` tahvli järjekorras. Igal veerul on `id`, `board_id`, `name`, `position` ja `color`. |
| **Get Board Column** (`getBoardColumn`) | Veeru väljad, `ai_instructions` ja `cards` veeru järjekorras. Igal kaardil on `id`, `board_id`, `column_id`, `title`, `position`, `run_status` ja `path`. Tühi veerg tagastab `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kaardi väljad pluss `content`, `card_metadata`, `created_at` ja `updated_at`. Objekt `fields` sisaldab `assignee_user_id`, `priority`, `due_date` ja `labels`. |

Näiteks määrake sildiga `board` node'il **Board ID** väärtusele `$input.board_id`. Järgmisel Heymi node'il sildiga `column` määrake **Column ID** väärtusele `$board.columns[0].id`. Kui veerus on kaarte, edastage `$column.cards[0].id` toimingule **Get Board Card by ID**. Kasutage tagastatud `path`-i koos oma Heymi aadressiga, et kaardile otse linkida.

Kasutage `$board.columns[0].name` veeru nime jaoks ja `$column.cards[0].title` kaardi kuvatava nime jaoks.

### Chat-sõnumi saatmine

Saadab ühe sõnumi [Heym Chatti](../tabs/chat-tab.md) — samasse assistenti nagu Chat vahekaart, MCP `heym_chat` ja A2A. See võib vastata, kasutada oma tööriistu, käivitada workflow'sid ja ehitada: salvestada, testida ja lõpetada workflow'sid ning luua skill'e. Pööre kasutab **Chat default model** mudelit selle kasutaja jaoks, kellele käivitus kuulub, seega pole node'il mudeli- ega mandaadivälja. Valige see mudel Chat vahekaardil; ilma selleta node ebaõnnestub ja teatab sellest.

| Lüliti | Väljas (vaikimisi) | Sees |
|--------|---------------|----|
| **Don't save chat history** | Pööre salvestatakse vestlusena Chat vahekaardile ja kuvatakse workflow ikooniga | Pööre käivitub ajutises vestluses, mida ei listita kunagi ja mis kustutatakse pöörde lõppedes |
| **Continue a conversation** | Algab uus vestlus | Sõnum kirjutatakse **Conversation ID**-s määratud vestlusse |
| **Don't wait for the reply** | Node ootab vastust | Node tagastub kohe, kui sõnum on vastu võetud; pööre lõpetatakse taustal |

**Don't save chat history** ja **Continue a conversation** ei saa mõlemad korraga sees olla: jätkatav vestlus salvestatakse.

Kui **Continue a conversation** on sees, siis kustutatud, olematu või kellelegi teisele kuuluv vestlus paneb node'i ebaõnnestuma veaga `Conversation not found or not accessible`. Node ei alusta selle asemel kunagi uut vestlust. Ka vestlus, mis on endiselt käimas, paneb node'i ebaõnnestuma. **Don't wait for the reply** korral tehakse need kontrollid siiski enne, kui node tagastub.

**Väljundid.** Kui node ootab vastust ja salvestab chati ajaloo, on sellel kaks väljundit:

| Pööre lõpeb | Väljund | `status` |
|--------------------|--------|----------|
| Vastus | OUT | `completed` |
| Stop Chat vahekaardil, kui node ootab | OUT | `canceled` |
| Täpsustav küsimus | QUESTION | `input_required` |
| Täitmiseks mõeldud mandaadi vorm | QUESTION | `auth_required` |

QUESTION-väljund ei peata käivitust. Ühendage see node'iga, mis küsib inimeselt, näiteks Slack või e-post, ja vastake hilisemas käivituses **Continue a conversation** ning sama `conversation_id`-ga.

**Don't wait for the reply** korral ei jõua vastus kunagi node'ini ja **Don't save chat history** korral kustutatakse vestlus, seega ei saaks küsimusele hiljem vastata. Mõlemal juhul on node'il ainult OUT: see käivitub staatusega `status: "started"` ilma ootamata ja iga `status` väärtusega, sealhulgas `input_required`, ilma ajalooga. Kummagi lüliti sisselülitamine eemaldab servad, kust QUESTION väljus.

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.conversation_id` | Vestlus, kuhu sõnum läks, või `null` ilma ajalooga |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` või `started` |
| `$nodeLabel.reply` | Assistenti vastus |
| `$nodeLabel.questions` | QUESTION-väljundil täpsustavad küsimused, mille see esitas, igaüks sisaldab `id`, `text` (küsimus ise) ja `type`, pluss `options`, kui see pakub valikuid; muidu `[]` |
| `$nodeLabel.tool_names` | Tööriistad, mida pööre kasutas |
| `$nodeLabel.verified` | `true`, kui pööre salvestas workflow, mille viimane testkäivitus läbis |
| `$nodeLabel.workflow_links` | `{ name, url }` iga pöörde salvestatud workflow kohta |
| `$nodeLabel.eval_suite_links` | `{ name, url }` iga pöörde salvestatud eval-komplekti kohta |
| `$nodeLabel.credential_form_urls` | Heymis avatavad mandaadivormid, kui `auth_required` |

Ootamata on väljund ainult `conversation_id` ja `status: "started"`.

**Peatamine ja aegumised.** Käivituse peatamine või workflow aegumise saabumine node'i ootamise ajal peatab ka chati pöörde. **Don't wait for the reply**-ga alustatud pööre jätkub pärast workflow lõppu. Kui chati ajalugu on salvestatud, peatage see Chat vahekaardil, kus selle vestlus kuvatakse. Kui ka **Don't save chat history** on sees, ei listita vestlust kunagi, seega pööre käivitub lõpuni.

**Tsüklid.** Chati pööre võib käivitada workflow, mis saadab jälle chat-sõnumi. Iga selline hüpe ja iga alam-workflow kutse loetakse limiidi 5 hulka; järgmine sõnum ebaõnnestub veaga `Max Heym Chat call depth exceeded`.

**Klastrid.** Selle operatsiooniga workflow käivitub põhiinstantsil.

## Näidis-workflow

**Igapäevane instantsi kokkuvõte**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` sildiga `inventory`
- **Loop** üle `$inventory.workflows`
- **Heym** `getExecutionHistory`, kus `heymWorkflowId` on seatud loopi üksuse `id`-le, `heymSinceDays` on `1` ja `heymLimit` on `5`
- **LLM** muudab kogutud käivitused ja staatuste loendid loetavaks kokkuvõtteks

## Märkused

- Mandaati pole vaja; node loeb samast andmebaasist, millel Heym töötab. Send Chat Message kasutab käivituse kasutaja Chati vaikemudelit.
- **Limit** on sama väli mõlema loendioperatsiooni jaoks ja tähendab mõlemas sama: tühi või `0` tagastab kõik.
- Node võtab vastu tavalise sisendi ja seda saab lisada Agent node'ile tööriistana, nii et agent saab vastata küsimustele teie Heymi instantsi kohta — või seda auditeerida.
- `getWorkflow` payloadid kasvavad koos workflow'ga: pikad promptid ja Python-tööriistade sisu liiguvad kõik `data` sees.
- Paigutage see koos [Heym Triggeriga](./heym-trigger-node.md), et reageerida workflow muudatustele nende toimumise hetkel, mitte ajakava alusel küsida.

## Seotud

- [Heym Trigger](./heym-trigger-node.md) – Käivita workflow platvormi sündmustest
- [Execute](./execute-node.md) – Käivita teine workflow, mitte kirjelda seda
- [Loop](./loop-node.md) – Itereeri tagastatud workflow'de loendi üle
