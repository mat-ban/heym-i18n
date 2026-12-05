# Heym

**Heym** mezgls nolasa workflow, izpildes vēsturi un [kanban tāfeles](../tabs/board-tab.md), kā arī sūta ziņojumus uz [Heym Chat](../tabs/chat-tab.md). Izmantojiet to, lai veidotu instanču inventarizāciju, izpildes kopsavilkumus vai pārskatus par kartēm tāfelē, vai lai nodotu uzdevumu Heym asistentam no workflow.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 1 vai 2 (OUT un QUESTION) ar Send Chat Message, kamēr tas gaida atbildi un saglabā čata vēsturi |
| Operācijas | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Akreditācijas dati | Nav nepieciešami |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `heymOperation` | Select | Kuru lasīšanas darbību veikt |
| `heymWorkflowId` | UUID | Mērķa workflow. Nepieciešams `getWorkflow` un `getExecutionHistory`. Iestatiet to uz `all` pie `getExecutionHistory`, lai nolasītu katru workflow, kuram varat piekļūt. Atbalsta izteiksmes. |
| `heymLimit` | String | Maksimālais atgriežamo rindu skaits. **Atstājiet tukšu vai ievadiet `0`, lai atgrieztu visu** — tā ir noklusējuma vērtība. Atbalsta izteiksmes. |
| `heymStatus` | String | Neobligāts statusa filtrs `getExecutionHistory`. Atbalsta izteiksmes. |
| `heymSinceDays` | String | Neobligāts atskatīšanās periods dienās `getExecutionHistory`. Atbalsta izteiksmes. |
| `heymBoardId` | UUID | **Board ID** darbībai `getBoard`. Izmantojiet tāfeles UUID no Board cilnes URL. |
| `heymBoardColumnId` | UUID | **Column ID** darbībai `getBoardColumn`. Izmantojiet kolonnas UUID, ko atgriež `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** darbībai `getBoardCardId`. Izmantojiet kartes UUID, ko atgriež `getBoardColumn`, vai kartes URL pēdējo segmentu. |
| `heymChatMessage` | String | **Message** darbībai `sendChatMessage`. Nepieciešams, līdz 20 000 rakstzīmēm. Atbalsta izteiksmes. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Pēc noklusējuma izslēgts. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Pēc noklusējuma izslēgts. Nevar būt ieslēgts kopā ar **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID**, ko turpināt. Tiek rādīts, kad **Continue a conversation** ir ieslēgts. Atbalsta izteiksmes. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Pēc noklusējuma izslēgts. |

Workflow atlasītājs ir meklējams nolaižamais saraksts, kurā uzskaitīti visi workflow, kuriem varat piekļūt. Darbībā Iegūt izpildes vēsturi tā pirmais vienums ir **All workflows**.

Izmantojiet meklējamo atlasītāju, lai pēc nosaukuma izvēlētos pieejamu tāfeli. Kolonnas vai kartes izvēlei vispirms izvēlieties tās tāfeli, pēc tam izvēlieties kolonnu pēc nosaukuma vai karti pēc virsraksta. Izvēle aizpilda atbilstošo ID lauku. Varat arī ierakstīt UUID vai izteiksmi tieši šajā laukā. Kad Heym ir savienots kā Agent rīks, izmantojiet Agent ikonu blakus ID, lai aģents to varētu nodrošināt izpildes laikā.

## Piekļuves tvērums

Rezultāti ir ierobežoti ar **lietotāju, kuram izpilde pieder** — to pašu lietotāju, kuram tās akreditācijas dati un globālie mainīgie tiek atrisināti:

- **Kāds palaiž workflow.** No audekla, API, execution token, Čata vai MCP palaista izpilde lasa ar tā palaidēja tvērumu. Kaastrādātājs, kurš palaiž koplietotu workflow, redz workflow, kurus viņš pats var atvērt, nevis īpašnieka.
- **Neviens to nepalaid.** Cron, portāla, platformas notikuma, anonīma webhook un citas ar trigger palaistas izpildes pieder **workflow īpašniekam**, tāpēc mezgls lasa ar īpašnieka tvērumu.

Šim lietotājam redzamā kopa ir:

- workflow, kas pieder viņam,
- workflow, kas tieši koplietoti ar viņu,
- workflow, kas koplietoti ar komandu, kurai viņš pieder,
- visi instancē esošie workflow, ja viņš ir [instances administrators](../tabs/workflows-tab.md#instance-administration).

Tāpēc viens un tas pats workflow var atgriezt dažādus rezultātus atkarībā no tā, kas to palaiž. Uz šo mezglu veidots grafika pārskats atgriež īpašnieka skatu katrā Cron izpildē, savukārt komandas biedrs, kurš to testē no redaktora, redz savu skatu.

> **Rakstīšanas piekļuve sniedzas līdz trigger palaistām izpildēm.** Ikviens, kuram ir **Write** piekļuve workflow, var novietot Cron vai citu trigger Heym mezgla priekšā. Šī izpilde pieder īpašniekam, tāpēc tā lasa ar īpašnieka tvērumu, un tās izvade nonāk workflow izpildes vēsturē, ko kaastrādātāji var atvērt. Piešķiriet **Read** cilvēkiem, kuriem nevajadzētu piekļūt tam, kam piekļūstat jūs; skatiet [Workflow koplietošana](../reference/workflow-organization.md#sharing-workflows). Lai turētu workflow izpildes datus ārpus katra Heym mezgla, ieslēdziet [Izpildes vēstures šifrēšanu](../reference/run-history-encryption.md): šifrētās izpildes tiek skaitītas, bet nekad netiek uzskaitītas. Glabājiet noslēpumus akreditācijas datos, nevis ielīmējiet tos mezgla laukos, jo **Get Workflow** atgriež mezgla konfigurāciju tādu, kāda tā tika saglabāta.

Workflow, kuram nevarat piekļūt, un workflow, kas neeksistē, rada vienu un to pašu kļūdas ziņojumu, tāpēc mezglu nevar izmantot workflow id noskaidrošanai.

Board darbības izmanto tāfeles atļaujas. Izpildes lietotājs var lasīt tāfeles, kas pieder viņam vai kas ir koplietotas ar viņu tieši vai komandas ceļā. Kolonnas un kartes manto piekļuvi no to vecāktāfeles.

**Send Chat Message** ievēro to pašu noteikumu: ziņojums nonāk tās personas Čatā, kura palaida workflow, un Cron, portāla, notikuma vai citas ar trigger palaistas izpildes gadījumā — workflow īpašnieka Čatā. Kaastrādātājs, kurš palaiž koplietotu workflow, raksta savā Čatā ar savu noklusējuma modeli, nekad īpašnieka Čatā. Tā kā **Write** kaastrādātājs var novietot trigger mezgla priekšā, viņš var likt īpašnieka Čatam darboties, tostarp veidot workflow, tāpat kā ar trigger palaistas izpildes izmanto īpašnieka akreditācijas datus. Koplietojiet **Read** ar cilvēkiem, kuriem nevajadzētu.

## Operācijas

### List Workflows

Atgriež katru workflow, kuram izpildes lietotājs var piekļūt, visnesenāk atjauninātos vispirms.

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow kopsavilkumu masīvs |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow nosaukums |
| `$nodeLabel.workflows[0].description` | Apraksts vai `null` |
| `$nodeLabel.workflows[0].active` | Vai workflow ir aktīvs |
| `$nodeLabel.workflows[0].folder_id` | Mapes UUID vai `null` |
| `$nodeLabel.workflows[0].updated_at` | Pēdējā saglabāšanas ISO laikspiedols |
| `$nodeLabel.workflows[0].node_count` | Cik mezglus workflow satur |
| `$nodeLabel.total` | Pilns pieejamais skaits **pirms** limita piemērošanas |

`total` apzināti ir neierobežotais skaits, tāpēc `$inventory.total` joprojām norāda reālo apjomu, pat ja ierobežojat atgriežamo rindu skaitu. Notīrot **Limit** vai iestatot to uz `0`, tiek atgriezti visi workflow — tā ir noklusējuma vērtība.

### Get Workflow

Atgriež viena workflow identitāti un struktūru.

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow identitāte |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow metadati |
| `$nodeLabel.node_count` | Mezglu skaits |
| `$nodeLabel.nodes` | Masīvs ar `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Masīvs ar `{ id, source, target, sourceHandle, targetHandle }` |

`data` ir **pilnīga mezgla konfigurācija** — katrs lauks tā, kā tas tika saglabāts. Tas ir tas, kas padara auditēšanu iespējamu: nevarat pārbaudīt workflow, vai tajā nav API atslēgas, ko kāds ielīmējis laukā, ja mezgls atsakās rādīt šo lauku.

Tas nepiešķir piekļuvi, kas izpildes lietotājam jau nebūtu. Mezgls ir ierobežots ar workflow, ko šis lietotājs tik un tā var atvērt redaktorā (īpašnieks ar trigger palaistā izpildē), un saglabātie akreditācijas datu noslēpumi joprojām šeit nav: mezgla datos ir tikai akreditācijas datu **id**, savukārt paši noslēpumi glabājas šifrēti akreditācijas datu tabulā.

### Cietkodētu noslēpumu skenēšana

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Piešķiriet aģentam `$detail.nodes` un lūdziet tam atzīmēt jebkuru `data` vērtību, kas izskatās pēc aktīvas atslēgas vai token. Lauki, kam vērts pievērst uzmanību, ir brīvā teksta lauki — `curl` HTTP mezglos, `userMessage` un `systemInstruction` LLM un Agent mezglos, kā arī Python rīku pamatteksti — jo akreditācijas datu id ir nekaitīgs UUID, bet ielīmēts `sk-…` nav.

### Iegūt izpildes vēsturi

Atgriež viena workflow vai — kad izvēlaties **All workflows** — katra pieejamā workflow izpildes vēstures ierakstus, jaunākie vispirms.

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.executions` | Vēstures ierakstu masīvs |
| `$nodeLabel.executions[0].id` | Izpildes UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` un tā tālāk |
| `$nodeLabel.executions[0].started_at` | ISO laika zīmogs |
| `$nodeLabel.executions[0].execution_time_ms` | Faktiskais ilgums |
| `$nodeLabel.executions[0].trigger_source` | Kas uzsāka izpildi, piemēram, `cron` vai `heym_event` |
| `$nodeLabel.executions[0].recovered` | Vai izpilde tika atjaunota pēc avārijas |
| `$nodeLabel.executions[0].inputs` | Ko izpilde saņēma — trigger payload vai izsaucēja ievade |
| `$nodeLabel.executions[0].outputs` | Workflow izvade šai izpildei |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, kuram vēsture pieder, vai `null` ar **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Ar **All workflows** — workflow, kuram pieder katra izpilde |
| `$nodeLabel.total` | Kopējais atbilstošo izpildes gadījumu skaits **pirms** limita |
| `$nodeLabel.by_status` | Skaiti pēc statusa, piemēram, `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Loga sākums vai `null` visai vēsturei |
| `$nodeLabel.encrypted_skipped` | Izpildes, kas izlaistas no `executions`, jo to workflow [šifrē savu izpildes vēsturi](../reference/run-history-encryption.md) |

Ieraksti satur gan `inputs`, gan `outputs` — ko izpilde saņēma un ko tā atbildēja —, bet nekad `node_results`: katra mezgla trace ir lielākā kolonna tabulā un aizēnotu visu pārējo. Kad nepieciešams pilns trace, iegūstiet vienu izpildi, izmantojot API.

`total` un `by_status` vienmēr apraksta **visu** atbilstošo vēsturi, pat ja **Limit** ierobežo atgriezto ierakstu skaitu — tāpēc varat iegūt piecas jaunākās izpildes un joprojām ziņot precīzu kļūdu skaitu.

Atstājiet **Since (days)** tukšu, lai aptvertu visu, **Status filter** tukšu, lai iekļautu visus statusus, un **Limit** tukšu vai `0`, lai atgrieztu visus ierakstus.

**All workflows** aptver to pašu kopu kā [List Workflows](#list-workflows), un `total` un `by_status` tad skaita izpildes visā šajā kopā. Tas atbild uz visas instances jautājumiem vienā mezglā, piemēram, cik izpildes neizdevās pēdējās diennaktī, bez iepriekšējas workflow saraksta pārlūkošanas cilpā.

### Board lasījumi

| Operācija | Rezultāts |
|-----------|--------|
| **Get Board** (`getBoard`) | Tāfeles `id`, `name`, `description`, `auto_advance` un `columns` tāfeles secībā. Katrai kolonnai ir `id`, `board_id`, `name`, `position` un `color`. |
| **Get Board Column** (`getBoardColumn`) | Kolonnas lauki, `ai_instructions` un `cards` kolonnas secībā. Katrai kartei ir `id`, `board_id`, `column_id`, `title`, `position`, `run_status` un `path`. Tukša kolonna atgriež `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kartes lauki plus `content`, `card_metadata`, `created_at` un `updated_at`. Objekts `fields` satur `assignee_user_id`, `priority`, `due_date` un `labels`. |

Piemēram, mezglā ar apzīmējumu `board` iestatiet **Board ID** uz `$input.board_id`. Nākamajā Heym mezglā ar apzīmējumu `column` iestatiet **Column ID** uz `$board.columns[0].id`. Ja kolonnā ir kartes, nododiet `$column.cards[0].id` darbībai **Get Board Card by ID**. Izmantojiet atgriezto `path` kopā ar savu Heym adresi, lai tieši saistītu ar karti.

Izmantojiet `$board.columns[0].name` kolonnas nosaukumam un `$column.cards[0].title` kartes attēlotajam nosaukumam.

### Sūtīt Chat ziņojumu

Nosūta vienu ziņojumu uz [Heym Chat](../tabs/chat-tab.md) — to pašu asistentu kā Chat cilne, MCP `heym_chat` un A2A. Tas var atbildēt, izmantot savus rīkus, palaist workflow un veidot: saglabāt, testēt un pabeigt workflow, kā arī veidot skill. Gājiens izmanto **Chat default model** modeli tam lietotājam, kuram izpilde pieder, tāpēc mezglam nav modeļa vai akreditācijas datu lauka. Izvēlieties šo modeli Chat cilnē; bez tā mezgls sabojājas un to norāda.

| Slēdzis | Izslēgts (noklusējums) | Ieslēgts |
|--------|---------------|----|
| **Don't save chat history** | Gājiens tiek saglabāts kā saruna Chat cilnē un parādīts ar workflow ikonu | Gājiens notiek pagaidu sarunā, kas nekad netiek uzskaitīta un tiek dzēsta, kad gājiens beidzas |
| **Continue a conversation** | Sākas jauna saruna | Ziņojums tiek ierakstīts sarunā, kas norādīta **Conversation ID** |
| **Don't wait for the reply** | Mezgls gaida atbildi | Mezgls atgriežas, tiklīdz ziņojums ir pieņemts; gājiens tiek pabeigts fonā |

**Don't save chat history** un **Continue a conversation** nevar būt ieslēgti abi: saruna, kas tiek turpināta, tiek saglabāta.

Ar **Continue a conversation** dzēsta, neesoša vai kādam citam piederoša saruna liek mezglam sabojāties ar `Conversation not found or not accessible`. Mezgls nekad tā vietā nesāk jaunu sarunu. Arī saruna, kas joprojām darbojas, liek mezglam sabojāties. Ar **Don't wait for the reply** šīs pārbaudes joprojām notiek pirms mezgls atgriežas.

**Izvades.** Kamēr mezgls gaida atbildi un saglabā čata vēsturi, tam ir divas izvades:

| Gājiens beidzas ar | Izvade | `status` |
|--------------------|--------|----------|
| Atbildi | OUT | `completed` |
| Stop Chat cilnē, kamēr mezgls gaida | OUT | `canceled` |
| Precizējošu jautājumu | QUESTION | `input_required` |
| Aizpildāmu akreditācijas datu veidlapu | QUESTION | `auth_required` |

QUESTION izvade neaptur izpildi. Savienojiet to ar mezglu, kas jautā cilvēkam, piemēram, Slack vai e-pastu, un atbildiet vēlākā izpildē ar **Continue a conversation** un to pašu `conversation_id`.

Ar **Don't wait for the reply** atbilde nekad nenonāk mezglā, un ar **Don't save chat history** saruna tiek dzēsta, tāpēc uz jautājumu nevarētu atbildēt vēlāk. Abos gadījumos mezglam ir tikai OUT: tas aktivizējas ar `status: "started"` bez gaidīšanas un ar katru `status`, tostarp `input_required`, bez vēstures. Jebkura slēdža ieslēgšana noņem malas, no kurām izgāja QUESTION.

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.conversation_id` | Saruna, uz kuru ziņojums nonāca, vai `null` bez vēstures |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` vai `started` |
| `$nodeLabel.reply` | Asistenta atbilde |
| `$nodeLabel.questions` | QUESTION izvadē precizējošie jautājumi, ko tas uzdeva, katram ir `id`, `text` (pats jautājums) un `type`, kā arī `options`, kad tas piedāvā izvēles; citādi `[]` |
| `$nodeLabel.tool_names` | Rīki, ko gājiens izmantoja |
| `$nodeLabel.verified` | `true`, kad gājiens saglabāja workflow, kura jaunākā testa izpilde bija sekmīga |
| `$nodeLabel.workflow_links` | `{ name, url }` katram gājiena saglabātajam workflow |
| `$nodeLabel.eval_suite_links` | `{ name, url }` katrai gājiena saglabātajai eval komplektai |
| `$nodeLabel.credential_form_urls` | Heym atveramās akreditācijas datu veidlapas, kad `auth_required` |

Bez gaidīšanas izvade ir tikai `conversation_id` un `status: "started"`.

**Apturēšana un noildzes.** Izpildes apturēšana vai workflow noildzes sasniegšana, kamēr mezgls gaida, aptur arī čata gājienu. Gājiens, kas sākts ar **Don't wait for the reply**, turpinās pēc workflow beigām. Ja čata vēsture ir saglabāta, apturiet to Chat cilnē, kur parādās tās saruna. Ja arī **Don't save chat history** ir ieslēgts, saruna nekad netiek uzskaitīta, tāpēc gājiens turpinās līdz beigām.

**Cilpas.** Čata gājiens var palaist workflow, kas atkal sūta čata ziņojumu. Katrs šāds lēciens un katrs apakšworkflow izsaukums ieskaitās limitā 5; nākamais ziņojums sabojājas ar `Max Heym Chat call depth exceeded`.

**Klasteri.** Workflow ar šo operāciju darbojas galvenajā instancē.

## Piemēra workflow

**Ikdienas instanču kopsavilkums**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` ar apzīmējumu `inventory`
- **Loop** pār `$inventory.workflows`
- **Heym** `getExecutionHistory` ar `heymWorkflowId`, kas iestatīts uz cikla elementa `id`, `heymSinceDays` ar vērtību `1` un `heymLimit` ar vērtību `5`
- **LLM** pārvērš apkopotās izpildes un statusu skaitus lasāmā kopsavilkumā

## Piezīmes

- Akreditācijas dati nav nepieciešami; mezgls lasa to pašu datubāzi, kurā darbojas Heym. Send Chat Message izmanto izpildes lietotāja Čata noklusējuma modeli.
- **Limit** ir viens un tas pats lauks abām saraksta operācijām, un tam ir viena un tā pati nozīme abās: tukšs vai `0` atgriež visu.
- Mezgls pieņem parastu ievadi un to var pievienot Agent mezglam kā rīku, tāpēc aģents var atbildēt uz jautājumiem par Jūsu Heym instanci — vai to auditēt.
- `getWorkflow` payload kļūst lielāks līdz ar workflow: gari prompt un Python rīku saturs ceļo `data` ietvaros.
- Savienojiet to ar [Heym Trigger](./heym-trigger-node.md), lai reaģētu uz workflow izmaiņām to rašanās brīdī, nevis aptaujātu pēc grafika.

## Saistītais

- [Heym Trigger](./heym-trigger-node.md) – Uzsākt workflow no platformas notikumiem
- [Execute](./execute-node.md) – Palaist citu workflow, nevis to aprakstīt
- [Loop](./loop-node.md) – Iterēt pār atgriezto workflow sarakstu
