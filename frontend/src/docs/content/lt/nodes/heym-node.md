# Heym

**Heym** mazgas skaito workflow, vykdymo istoriją ir [kanban lentas](../tabs/board-tab.md), o taip pat siunčia žinutes į [Heym Chat](../tabs/chat-tab.md). Naudokite jį instancijų inventoriams, vykdymo suvestinėms ar ataskaitoms apie lentos korteles kurti, arba kad perduotumėte užduotį Heym asistentui iš workflow.

## Apžvalga

| Ypatybė | Vertė |
|---------|-------|
| Įvestys | 1 |
| Išvestys | 1 arba 2 (OUT ir QUESTION) su Send Chat Message, kol jis laukia atsakymo ir išsaugo pokalbio istoriją |
| Operacijos | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Kredencialai | Nereikalingi |

## Parametrai

| Parametras | Tipas | Aprašymas |
|------------|-------|-----------|
| `heymOperation` | Pasirinkti | Kurią skaitymo operaciją atlikti |
| `heymWorkflowId` | UUID | Tikslinis workflow. Reikalingas `getWorkflow` ir `getExecutionHistory`. Nustatykite jį į `all` operacijoje `getExecutionHistory`, kad būtų skaitomas kiekvienas pasiekiamas workflow. Galima naudoti išraiškas. |
| `heymLimit` | String | Maksimalus grąžinamų eilučių skaičius. **Palikite tuščią arba įveskite `0`, kad grąžintumėte viską** — tai yra numatytoji reikšmė. Galima naudoti išraiškas. |
| `heymStatus` | String | Pasirinktinis statuso filtras operacijai `getExecutionHistory`. Galima naudoti išraiškas. |
| `heymSinceDays` | String | Pasirinktinė atgalinė peržiūra dienomis operacijai `getExecutionHistory`. Galima naudoti išraiškas. |
| `heymBoardId` | UUID | **Board ID**, skirtas `getBoard`. Naudokite lentos UUID iš Lentos skirtuko URL. |
| `heymBoardColumnId` | UUID | **Column ID**, skirtas `getBoardColumn`. Naudokite stulpelio UUID iš `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID**, skirtas `getBoardCardId`. Naudokite kortelės UUID iš `getBoardColumn` arba paskutinį kortelės URL segmentą. |
| `heymChatMessage` | String | **Message**, skirta `sendChatMessage`. Reikalinga, iki 20 000 simbolių. Galima naudoti išraiškas. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Pagal numatytuosius nustatymus išjungta. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Pagal numatytuosius nustatymus išjungta. Negali būti įjungta kartu su **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID**, skirtas tęsti. Rodomas, kai įjungta **Continue a conversation**. Galima naudoti išraiškas. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Pagal numatytuosius nustatymus išjungta. |

Workflow pasirinkimo sąrašas yra paieškos išskleidžiamasis sąrašas, kuriame išvardyti visi workflow, kuriuos galite pasiekti. Operacijoje Get Execution History pirmasis jo elementas yra **All workflows**.

Naudokite paieškos pasirinkimo sąrašą, kad pasirinktumėte pasiekiamą lentą pagal pavadinimą. Stulpeliui ar kortelei pirmiausia pasirinkite jos lentą, tada pasirinkite stulpelį pagal pavadinimą arba kortelę pagal antraštę. Pasirinkimas užpildo atitinkamą ID lauką. Taip pat galite įvesti UUID arba išraišką tiesiai į tą lauką. Kai Heym prijungtas kaip Agent įrankis, naudokite Agent piktogramą šalia ID, kad agentas galėtų jį pateikti vykdymo metu.

## Prieigos sritis

Rezultatai ribojami pagal **vartotoją, kuriam priklauso vykdymas** — tą patį vartotoją, kuriam sprendžiami jo kredencialai ir globalieji kintamieji:

- **Kažkas paleidžia workflow.** Vykdymas, pradėtas iš drobės, per API, vykdymo tokeną, Chat ar MCP, skaito su asmens, kuris jį pradėjo, prieiga. Bendradarbis, paleidžiantis bendrinamą workflow, mato workflow, kuriuos gali atidaryti pats, o ne savininko.
- **Niekas jo nepaleidžia.** Cron, portalo, platformos įvykio, anoniminio webhook ir kiti suaktyvinti vykdymai priklauso **workflow savininkui**, todėl mazgas skaito su savininko prieiga.

Tam vartotojui matomas rinkinys yra:

- workflow, kuriuos jis valdo,
- workflow, kurie tiesiogiai bendrinami su juo,
- workflow, kurie bendrinami su komanda, kuriai jis priklauso,
- kiekvienas instancijos workflow, kai jis yra [instancijos administratorius](../tabs/workflows-tab.md#instance-administration).

Tas pats workflow todėl gali grąžinti skirtingus rezultatus priklausomai nuo to, kas jį paleidžia. Suplanuota ataskaita, sukurta naudojant šį mazgą, kiekvieno Cron vykdymo metu grąžina savininko vaizdą, o komandos narys, testuojantis ją iš redaktoriaus, mato savąjį.

> **Write prieiga pasiekia suaktyvintus vykdymus.** Kiekvienas, turintis **Write** teisę į workflow, gali įdėti Cron ar kitą trigger prieš Heym mazgą. Tas vykdymas priklauso savininkui, todėl skaito su savininko prieiga, o jo išvestis patenka į workflow vykdymo istoriją, kurią bendradarbiai gali atidaryti. Suteikite **Read** tiems, kurie neturėtų pasiekti to, ką pasiekiate Jūs; žr. [Workflow bendrinimas](../reference/workflow-organization.md#sharing-workflows). Kad workflow vykdymo duomenys nepatektų į jokį Heym mazgą, įjunkite [Vykdymo istorijos šifravimą](../reference/run-history-encryption.md): užšifruoti vykdymai yra skaičiuojami, bet niekada neišvardijami. Laikykite slaptažodžius kredencialuose, o ne įklijuokite juos į mazgo laukus, nes **Get Workflow** grąžina mazgo konfigūraciją tokią, kokia ji buvo išsaugota.

Workflow, kurio negalite pasiekti, ir workflow, kurio nėra, grąžina tą patį klaidos pranešimą, todėl mazgas negali būti naudojamas workflow ID zondavimui.

Lentų operacijos naudoja lentos teises. Vykdymo naudotojas gali skaityti lentas, kurias valdo arba kurios yra bendrinamos su juo tiesiogiai ar per komandą. Stulpeliai ir kortelės paveldi prieigą iš savo pagrindinės lentos.

**Send Chat Message** vadovaujasi ta pačia taisykle: žinutė patenka į asmens, kuris paleido workflow, Chat, o Cron, portalo, įvykio ar kito suaktyvinto vykdymo metu — į workflow savininko Chat. Bendradarbis, paleidžiantis bendrinamą workflow, rašo į savo Chat su savo numatytuoju modeliu, niekada ne į savininko. Kadangi **Write** bendradarbis gali įdėti trigger prieš mazgą, jis gali priversti savininko Chat veikti, įskaitant workflow kūrimą, taip pat, kaip suaktyvinti vykdymai naudoja savininko kredencialus. Bendrinkite **Read** su tais, kurie neturėtų.

## Operacijos

### Išvardyti Workflow

Grąžina kiekvieną workflow, kurį vykdymo naudotojas gali pasiekti, pradedant nuo naujausiai atnaujinto.

| Išraiška | Aprašymas |
|-----------|-----------|
| `$nodeLabel.workflows` | Workflow santraukų masyvas |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow pavadinimas |
| `$nodeLabel.workflows[0].description` | Aprašymas arba `null` |
| `$nodeLabel.workflows[0].active` | Ar workflow yra aktyvus |
| `$nodeLabel.workflows[0].folder_id` | Katalogo UUID arba `null` |
| `$nodeLabel.workflows[0].updated_at` | Paskutinio išsaugojimo ISO laiko žymė |
| `$nodeLabel.workflows[0].node_count` | Kiek mazgų yra workflow |
| `$nodeLabel.total` | Pilnas pasiekiamas skaičius **prieš** taikant limitą |

`total` yra tyčia neribotas skaičius, todėl `$inventory.total` vis tiek rodo tikrą dydį, kai apribojate grąžinamų eilučių skaičių. Išvalius **Limit** arba nustatant jį į `0`, grąžinamas kiekvienas workflow — tai yra numatytoji reikšmė.

### Gauti Workflow

Grąžina vieno workflow tapatybę ir struktūrą.

| Išraiška | Aprašymas |
|-----------|-----------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow tapatybė |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow metaduomenys |
| `$nodeLabel.node_count` | Mazgų skaičius |
| `$nodeLabel.nodes` | Masyvas `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Masyvas `{ id, source, target, sourceHandle, targetHandle }` |

`data` yra **visa mazgo konfigūracija** — kiekvienas laukas toks, koks buvo išsaugotas. Tai leidžia atlikti auditą: negalite nuskaityti workflow, ieškodami API rakto, kurį kažkas įklijavo į lauką, jei mazgas atsisako rodyti tą lauką.

Tai nesuteikia jokios prieigos, kurios vykdymo naudotojas jau neturėjo. Mazgas ribojamas iki workflow, kuriuos tas vartotojas vis tiek gali atidaryti redaktoriuje (savininkas — suaktyvinto vykdymo metu), ir saugomi kredencialų slaptažodžiai vis dar nėra čia: mazgo duomenys laiko tik kredencialų **ID**, o patys slaptažodžiai gyvena užšifruoti kredencialų lentelėje.

### Kietai užkoduotų slaptažodžių paieška

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Pateikite agentui `$detail.nodes` ir paprašykite jo pažymėti bet kurią `data` reikšmę, kuri atrodo kaip gyvas raktas ar token. Laukai, kuriuos verta stebėti, yra laisvo teksto laukai — `curl` HTTP mazguose, `userMessage` ir `systemInstruction` LLM bei Agent mazguose, ir Python įrankių kūnai — nes kredencialo ID yra nekenksmingas UUID, o įklijuotas `sk-…` — ne.

### Gauti Vykdymo Istoriją

Grąžina vieno workflow vykdymo istorijos įrašus arba, pasirinkus **All workflows**, kiekvieno pasiekiamo workflow įrašus, naujausius pirmiausia.

| Išraiška | Aprašymas |
|------------|-----------|
| `$nodeLabel.executions` | Istorijos įrašų masyvas |
| `$nodeLabel.executions[0].id` | Vykdymo UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` ir pan. |
| `$nodeLabel.executions[0].started_at` | ISO laiko žymė |
| `$nodeLabel.executions[0].execution_time_ms` | Realaus laiko trukmė |
| `$nodeLabel.executions[0].trigger_source` | Kas paleido vykdymą, pavyzdžiui, `cron` arba `heym_event` |
| `$nodeLabel.executions[0].recovered` | Ar vykdymas buvo atkurtas po gedimo |
| `$nodeLabel.executions[0].inputs` | Ką vykdymas gavo – trigger payload arba kvietėjo įvestis |
| `$nodeLabel.executions[0].outputs` | To vykdymo workflow išvestis |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, kuriam priklauso istorija, arba `null` su **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Su **All workflows** – workflow, kuriam priklauso kiekvienas vykdymas |
| `$nodeLabel.total` | Iš viso atitinkančių vykdymų **prieš** limitą |
| `$nodeLabel.by_status` | Skaičiai pagal statusą, pavyzdžiui, `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Lango pradžia arba `null` visai istorijai |
| `$nodeLabel.encrypted_skipped` | Vykdymai, neįtraukti į `executions`, nes jų workflow [šifruoja savo vykdymo istoriją](../reference/run-history-encryption.md) |

Įrašai turi ir `inputs`, ir `outputs` – ką vykdymas gavo ir ką atsakė – bet niekada `node_results`: kiekvieno mazgo pėdsakas yra didžiausias lentelės stulpelis ir nustelbtų viską, kas toliau. Kai reikia viso pėdsako, gaukite vieną vykdymą per API.

`total` ir `by_status` visada apibūdina **visą** atitinkančią istoriją, net kai **Limit** riboja grąžinamus įrašus — taigi galite paimti penkis naujausius vykdymus ir vis tiek pateikti tikslų nesėkmių skaičių.

Palikite **Since (days)** tuščią, kad apimtumėte viską, **Status filter** tuščią, kad įtrauktumėte kiekvieną statusą, o **Limit** tuščią arba `0`, kad grąžintumėte kiekvieną įrašą.

**All workflows** apima tą patį rinkinį kaip [List Workflows](#list-workflows), o `total` ir `by_status` tada skaičiuoja vykdymus visame jame. Jis atsako į visos instancijos klausimus viename mazge, pavyzdžiui, kiek vykdymų nepavyko per pastarąją dieną, be jokio ciklo per workflow sąrašą.

### Lentų skaitymas

| Operacija | Rezultatas |
|-----------|--------|
| **Get Board** (`getBoard`) | Lentos `id`, `name`, `description`, `auto_advance` ir `columns` lentos tvarka. Kiekvienas stulpelis turi `id`, `board_id`, `name`, `position` ir `color`. |
| **Get Board Column** (`getBoardColumn`) | Stulpelio laukai, `ai_instructions` ir `cards` stulpelio tvarka. Kiekviena kortelė turi `id`, `board_id`, `column_id`, `title`, `position`, `run_status` ir `path`. Tuščias stulpelis grąžina `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kortelės laukai plius `content`, `card_metadata`, `created_at` ir `updated_at`. Objektas `fields` turi `assignee_user_id`, `priority`, `due_date` ir `labels`. |

Pavyzdžiui, mazge su etikete `board` nustatykite **Board ID** į `$input.board_id`. Kitame Heym mazge su etikete `column` nustatykite **Column ID** į `$board.columns[0].id`. Jei stulpelis turi kortelių, perduokite `$column.cards[0].id` operacijai **Get Board Card by ID**. Naudokite grąžintą `path` su savo Heym adresu, kad tiesiogiai susietumėte su kortele.

Stulpelio pavadinimui naudokite `$board.columns[0].name`, o kortelės rodomajam pavadinimui — `$column.cards[0].title`.

### Siųsti Chat Žinutę

Siunčia vieną žinutę į [Heym Chat](../tabs/chat-tab.md) — tą patį asistentą kaip Chat skirtukas, MCP `heym_chat` ir A2A. Jis gali atsakyti, naudoti savo įrankius, vykdyti workflow ir kurti: išsaugoti, testuoti ir užbaigti workflow bei kurti įgūdžius. Ėjimas naudoja **Chat default model** vartotojo, kuriam priklauso vykdymas, todėl mazgas neturi modelio ar kredencialo lauko. Pasirinkite tą modelį Chat skirtuke; be jo mazgas nepavyksta ir tai nurodo.

| Jungiklis | Išjungta (numatyta) | Įjungta |
|--------|---------------|----|
| **Don't save chat history** | Ėjimas išsaugomas kaip pokalbis Chat skirtuke ir rodomas su workflow piktograma | Ėjimas vykdomas laikiname pokalbyje, kuris niekada neišvardijamas ir ištrinamas jam pasibaigus |
| **Continue a conversation** | Pradedamas naujas pokalbis | Žinutė įrašoma į pokalbį, nurodytą lauke **Conversation ID** |
| **Don't wait for the reply** | Mazgas laukia atsakymo | Mazgas grąžinamas, kai tik žinutė priimama; ėjimas baigiamas fone |

**Don't save chat history** ir **Continue a conversation** negali būti įjungti abu: tęsiamas pokalbis yra išsaugomas.

Naudojant **Continue a conversation**, ištrintas, neegzistuojantis ar kitam asmeniui priklausantis pokalbis nepavyksta mazge su `Conversation not found or not accessible`. Mazgas niekada vietoj to nepradeda naujo pokalbio. Vis dar vykstantis pokalbis taip pat nepavyksta mazge. Naudojant **Don't wait for the reply**, šie patikrinimai vis tiek atliekami prieš mazgui grąžinant.

**Išvestys.** Kol mazgas laukia atsakymo ir išsaugo pokalbio istoriją, jis turi dvi išvestis:

| Ėjimas baigiasi | Išvestis | `status` |
|--------------------|--------|----------|
| Atsakymu | OUT | `completed` |
| Sustabdymu Chat skirtuke, kol mazgas laukia | OUT | `canceled` |
| Patikslinamuoju klausimu | QUESTION | `input_required` |
| Kredencialo forma, kurią reikia užpildyti | QUESTION | `auth_required` |

QUESTION išvestis nesustabdo vykdymo. Prijunkite ją prie mazgo, kuris klausia žmogaus, pavyzdžiui, Slack ar el. pašto, ir atsakykite vėlesniame vykdyme su **Continue a conversation** ir tuo pačiu `conversation_id`.

Naudojant **Don't wait for the reply**, atsakymas niekada nepasiekia mazgo, o naudojant **Don't save chat history** pokalbis ištrinamas, todėl į klausimą vėliau negalėtų būti atsakyta. Abiem atvejais mazgas turi tik OUT: jis suveikia su `status: "started"` nelaukdamas ir su bet kuriuo `status`, įskaitant `input_required`, be istorijos. Įjungus bet kurį jungiklį, pašalinamos briaunos, palikusios QUESTION.

| Išraiška | Aprašymas |
|------------|-------------|
| `$nodeLabel.conversation_id` | Pokalbis, į kurį buvo išsiųsta žinutė, arba `null` be istorijos |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` arba `started` |
| `$nodeLabel.reply` | Asistento atsakymas |
| `$nodeLabel.questions` | Su QUESTION – jo užduoti patikslinamieji klausimai, kiekvienas su `id`, `text` (pats klausimas) ir `type`, plius `options`, kai siūlomi pasirinkimai; kitu atveju `[]` |
| `$nodeLabel.tool_names` | Ėjimo naudoti įrankiai |
| `$nodeLabel.verified` | `true`, kai ėjimas išsaugojo workflow, kurio paskutinis bandomasis vykdymas pavyko |
| `$nodeLabel.workflow_links` | `{ name, url }` kiekvienam ėjimo išsaugotam workflow |
| `$nodeLabel.eval_suite_links` | `{ name, url }` kiekvienam ėjimo išsaugotam eval rinkiniui |
| `$nodeLabel.credential_form_urls` | Kredencialo formos, kurias atidaryti Heym, kai `auth_required` |

Nelaukiant išvestis yra tik `conversation_id` ir `status: "started"`.

**Sustabdymas ir skirtieji laikai.** Sustabdžius vykdymą arba pasiekus workflow skirtąjį laiką, kol mazgas laukia, taip pat sustabdomas pokalbio ėjimas. Ėjimas, pradėtas su **Don't wait for the reply**, tęsiasi ir pasibaigus workflow. Kai pokalbio istorija išsaugoma, sustabdykite jį Chat skirtuke, kur pasirodo jo pokalbis. Kai taip pat įjungta **Don't save chat history**, pokalbis niekada neišvardijamas, todėl ėjimas vyksta iki pabaigos.

**Ciklai.** Pokalbio ėjimas gali vykdyti workflow, kuris vėl siunčia chat žinutę. Kiekvienas toks šuolis ir kiekvienas sub-workflow kvietimas įskaitomi į 5 ribą; kita žinutė nepavyksta su `Max Heym Chat call depth exceeded`.

**Clusters.** Workflow su šia operacija vykdomas pagrindinėje instancijoje.

## Pavyzdinis Workflow

**Kasdienė instancijos suvestinė**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` su etikete `inventory`
- **Loop** per `$inventory.workflows`
- **Heym** `getExecutionHistory` su `heymWorkflowId`, nustatytu ciklo elemento `id`, `heymSinceDays` lygiu `1` ir `heymLimit` lygiu `5`
- **LLM** paverčia surinktus vykdymus ir statuso skaičius į skaitomą santrauką

## Pastabos

- Kredencialų nereikia; mazgas skaito tą pačią duomenų bazę, kurioje veikia Heym. Send Chat Message naudoja vykdymo naudotojo Chat default model.
- **Limit** yra tas pats laukas abiem sąrašų operacijoms, ir jis reiškia tą patį abiem: tuščias arba `0` grąžina viską.
- Mazgas priima normalią įvestį ir gali būti prijungtas prie Agent mazgo kaip įrankis, todėl agentas gali atsakyti į klausimus apie Jūsų Heym instanciją — arba ją audituoti.
- `getWorkflow` payloadai auga su workflow: ilgi promptai ir Python įrankių kūnai keliauja viduje `data`.
- Derinkite jį su [Heym Trigger](./heym-trigger-node.md), kad reaguotumėte į workflow pokyčius jiems vykstant, o ne apklaustumėte pagal tvarkaraštį.

## Susiję

- [Heym Trigger](./heym-trigger-node.md) – Pradėti workflow iš platformos įvykių
- [Execute](./execute-node.md) – Vykdyti kitą workflow, o ne jį aprašyti
- [Loop](./loop-node.md) – Iteruoti per grąžintą workflow sąrašą
