# Heym

Vozlišče **Heym** bere workflowe, zgodovino izvajanj in [kanban table](../tabs/board-tab.md) ter pošilja sporočila v [Heym Chat](../tabs/chat-tab.md). Uporabite ga za sestavljanje popisov workflowov na instanci, pregledov izvajanj ali poročil o karticah na tabli ali za predajo naloge asistentu Heym iz workflowa.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 1 ali 2 (OUT in QUESTION) pri Send Chat Message, medtem ko čaka na odgovor in shranjuje zgodovino klepeta |
| Operacije | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Poverilnica | Ni potrebna |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `heymOperation` | izbira | Katero branje naj se izvede |
| `heymWorkflowId` | UUID | Ciljni workflow. Obvezno za `getWorkflow` in `getExecutionHistory`. Pri `getExecutionHistory` ga nastavite na `all`, da preberete vse workflowe, do katerih lahko dosežete. Podpira izraze. |
| `heymLimit` | niz | Največ vrnjenih vrstic. **Pustite prazno ali vnesite `0`, da vrnete vse** — to je privzeto. Podpira izraze. |
| `heymStatus` | niz | Neobvezni filter stanja za `getExecutionHistory`. Podpira izraze. |
| `heymSinceDays` | niz | Neobvezno obdobje v dneh nazaj za `getExecutionHistory`. Podpira izraze. |
| `heymBoardId` | UUID | **Board ID** za `getBoard`. Uporabite UUID table iz URL-ja zavihka Board. |
| `heymBoardColumnId` | UUID | **Column ID** za `getBoardColumn`. Uporabite UUID stolpca iz `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** za `getBoardCardId`. Uporabite UUID kartice iz `getBoardColumn` ali zadnji segment URL-ja kartice. |
| `heymChatMessage` | niz | **Message** za `sendChatMessage`. Obvezno, do 20.000 znakov. Podpira izraze. |
| `heymChatNoHistory` | boolean | **Don't save chat history**. Privzeto izklopljeno. |
| `heymChatContinue` | boolean | **Continue a conversation**. Privzeto izklopljeno. Ne more biti vklopljeno skupaj z **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** za nadaljevanje. Prikaže se, ko je vklopljeno **Continue a conversation**. Podpira izraze. |
| `heymChatFireAndForget` | boolean | **Don't wait for the reply**. Privzeto izklopljeno. |

Izbirnik workflowov je iskalni spustni seznam vseh workflowov, do katerih lahko dosežete. Pri Get Execution History je njegov prvi element **All workflows**.

Uporabite iskalni izbirnik, da po imenu izberete dostopno tablo. Za stolpec ali kartico najprej izberite njeno tablo, nato izberite stolpec po imenu ali kartico po naslovu. Izbor izpolni ustrezno polje ID. V to polje lahko vnesete tudi UUID ali izraz neposredno. Ko je Heym povezan kot orodje Agent, uporabite ikono Agent ob ID-ju, da ga agent zagotovi med izvajanjem.

## Obseg dostopa

Rezultati so omejeni na **uporabnika, ki mu izvajanje pripada** — istega uporabnika, za katerega se razrešijo njegove poverilnice in globalne spremenljivke:

- **Nekdo zažene workflow.** Izvajanje, začeto s platna, API-jem, execution tokenom, Chatom ali MCP, bere z dosegom osebe, ki ga je začela. Sodelavec, ki zažene deljeni workflow, vidi workflowe, ki jih lahko odpre sam, ne lastnikovih.
- **Nihče ga ne zažene.** Izvajanja, ki jih sprožijo Cron, portal, platform event, anonimni webhook in drugi triggerji, pripadajo **lastniku workflowa**, zato vozlišče bere z lastnikovim dosegom.

Za tega uporabnika je vidna množica:

- workflowi, ki jih ima v lasti,
- workflowi, deljeni z njim neposredno,
- workflowi, deljeni s skupino, ki ji pripada,
- vsi workflowi na instanci, kadar je [skrbnik instance](../tabs/workflows-tab.md#instance-administration).

Isti workflow lahko zato vrne različne rezultate, odvisno od tega, kdo ga zažene. Na tem vozlišču zgrajeno načrtovano poročilo ob vsakem izvajanju Cron vrne lastnikov pogled, medtem ko sodelavec, ki ga preizkusi iz urejevalnika, vidi svojega.

> **Pravica pisanja doseže tudi sprožena izvajanja.** Vsakdo z **Write** na workflowu lahko pred vozlišče Heym postavi Cron ali drug trigger. To izvajanje pripada lastniku, zato bere z lastnikovim dosegom, njegov izhod pa pristane v zgodovini izvajanj workflowa, ki jo sodelavci lahko odprejo. **Read** dajte ljudem, ki ne smejo doseči tega, kar dosežete vi; glejte [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). Če želite podatke izvajanj workflowa izločiti iz vsakega vozlišča Heym, vklopite [Encrypt run history](../reference/run-history-encryption.md): šifrirana izvajanja se štejejo, a nikoli ne naštejejo. Skrivnosti hranite v poverilnicah, namesto da jih prilepite v polja vozlišča, ker **Get Workflow** vrne konfiguracijo vozlišča takšno, kot je bila shranjena.

Workflow, do katerega ne morete doseči, in workflow, ki ne obstaja, ustvarita enako sporočilo o napaki, zato vozlišča ni mogoče uporabiti za preverjanje obstoja ID-jev workflowov.

Operacije s tablami uporabljajo dovoljenja tabel. Uporabnik izvajanja lahko bere table, ki jih ima v lasti ali so z njim deljene neposredno ali prek skupine. Stolpci in kartice podedujejo dostop od nadrejene table.

**Send Chat Message** sledi istemu pravilu: sporočilo gre v Chat osebe, ki je zagnala workflow, ob izvajanju, ki ga sprožijo Cron, portal, dogodek ali drug trigger, pa v Chat lastnika workflowa. Sodelavec, ki zažene deljeni workflow, piše v svoj Chat s svojim privzetim modelom, nikoli v lastnikov. Ker lahko sodelavec z **Write** pred vozlišče postavi trigger, lahko doseže, da lastnikov Chat deluje, vključno z gradnjo workflowov, enako kot sprožena izvajanja uporabljajo lastnikove poverilnice. Ljudem, ki ne smejo, delite **Read**.

## Operacije

### Seznam workflowov

Vrne vse workflowe, do katerih lahko doseže uporabnik izvajanja, od nazadnje posodobljenega naprej.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.workflows` | Tabela povzetkov workflowov |
| `$nodeLabel.workflows[0].id` | UUID workflowa |
| `$nodeLabel.workflows[0].name` | Ime workflowa |
| `$nodeLabel.workflows[0].description` | Opis ali `null` |
| `$nodeLabel.workflows[0].active` | Ali je workflow aktiven |
| `$nodeLabel.workflows[0].folder_id` | UUID mape ali `null` |
| `$nodeLabel.workflows[0].updated_at` | Časovni žig ISO zadnjega shranjevanja |
| `$nodeLabel.workflows[0].node_count` | Koliko vozlišč vsebuje workflow |
| `$nodeLabel.total` | Celotno število dostopnih **pred** uporabo omejitve |

`total` je namenoma neomejeno število, zato `$inventory.total` še vedno poroča resnično velikost, ko omejite vrnjene vrstice. Če počistite **Limit** ali ga nastavite na `0`, se vrnejo vsi workflowi — kar je privzeto.

### Pridobi workflow

Vrne identiteto in obliko enega workflowa.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identiteta workflowa |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metapodatki workflowa |
| `$nodeLabel.node_count` | Število vozlišč |
| `$nodeLabel.nodes` | Tabela `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Tabela `{ id, source, target, sourceHandle, targetHandle }` |

`data` je **celotna konfiguracija vozlišča** — vsako polje, kot je bilo shranjeno. Prav to omogoča revizijo: workflowa ne morete pregledati za API ključem, ki ga je nekdo prilepil v polje, če vozlišče tega polja noče prikazati.

To ne podeljuje dosega, ki ga uporabnik izvajanja že ne bi imel. Vozlišče je omejeno na workflowe, ki jih ta uporabnik tako ali tako lahko odpre v urejevalniku (na sproženem izvajanju lastnik), shranjene skrivnosti poverilnic pa še vedno niso tukaj: podatki vozlišča vsebujejo le **ID-je** poverilnic, medtem ko skrivnosti same živijo šifrirane v tabeli poverilnic.

### Iskanje trdo zakodiranih skrivnosti

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Agent dajte `$detail.nodes` in ga prosite, naj označi vsako vrednost `data`, ki je videti kot dejaven ključ ali token. Polja, ki jih velja opazovati, so prostobesedilna — `curl` na HTTP vozliščih, `userMessage` in `systemInstruction` na LLM in Agent vozliščih ter telesa Python orodij — ker je ID poverilnice neškodljiv UUID, prilepljen `sk-…` pa ne.

### Zgodovina izvajanj

Vrne vnose zgodovine izvajanj za en workflow ali za vsak workflow, do katerega lahko dosežete, ko izberete **All workflows**, od najnovejšega naprej.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.executions` | Tabela vnosov zgodovine |
| `$nodeLabel.executions[0].id` | UUID izvajanja |
| `$nodeLabel.executions[0].status` | `success`, `error` in tako naprej |
| `$nodeLabel.executions[0].started_at` | Časovni žig ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Trajanje v dejanskem času |
| `$nodeLabel.executions[0].trigger_source` | Kaj je zagnalo izvajanje, na primer `cron` ali `heym_event` |
| `$nodeLabel.executions[0].recovered` | Ali je bilo izvajanje obnovljeno po zlomu |
| `$nodeLabel.executions[0].inputs` | Kaj je izvajanje prejelo – payload triggerja ali vhod klicatelja |
| `$nodeLabel.executions[0].outputs` | Izhod workflowa za to izvajanje |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, ki mu zgodovina pripada, ali `null` z **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Z **All workflows** workflow, ki mu vsako izvajanje pripada |
| `$nodeLabel.total` | Skupno število ujemajočih se izvajanj **pred** omejitvijo |
| `$nodeLabel.by_status` | Štetja po statusu, na primer `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Začetek okna ali `null` za celotno zgodovino |
| `$nodeLabel.encrypted_skipped` | Izvajanja, izpuščena iz `executions`, ker njihov workflow [šifrira svojo zgodovino izvajanj](../reference/run-history-encryption.md) |

Vnosi vsebujejo `inputs` in `outputs` – kaj je izvajanje prejelo in kaj odgovorilo – nikoli pa `node_results`: sled po vozliščih je največji stolpec v tabeli in bi zasenčila vse nadaljnje. Ko potrebujete celotno sled, posamezno izvajanje pridobite prek API-ja.

`total` in `by_status` vedno opisujeta **celotno** ujemajočo se zgodovino, tudi ko **Limit** omeji vrnjene vnose — tako lahko potegnete pet najnovejših izvajanj in še vedno poročate točno število neuspehov.

Pustite **Since (days)** prazno, da zajamete vse, **Status filter** prazno, da vključite vsak status, in **Limit** prazno ali `0`, da vrnete vsak vnos.

**All workflows** zajema isto množico kot [Seznam workflowov](#list-workflows), `total` in `by_status` pa nato štejeta izvajanja po vsej njej. Odgovarja na vprašanja o celotni instanci v enem samem vozlišču, na primer koliko izvajanj je v zadnjem dnevu neuspešnih, brez predhodnega zankanja po seznamu workflowov.

### Branje tabel

| Operacija | Rezultat |
|-----------|--------|
| **Get Board** (`getBoard`) | Polja table `id`, `name`, `description`, `auto_advance` in `columns` v vrstnem redu table. Vsak stolpec ima `id`, `board_id`, `name`, `position` in `color`. |
| **Get Board Column** (`getBoardColumn`) | Polja stolpca, `ai_instructions` in `cards` v vrstnem redu stolpcev. Vsaka kartica ima `id`, `board_id`, `column_id`, `title`, `position`, `run_status` in `path`. Prazen stolpec vrne `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Polja kartice plus `content`, `card_metadata`, `created_at` in `updated_at`. Objekt `fields` vsebuje `assignee_user_id`, `priority`, `due_date` in `labels`. |

Na primer, na vozlišču z oznako `board` nastavite **Board ID** na `$input.board_id`. Na naslednjem vozlišču Heym z oznako `column` nastavite **Column ID** na `$board.columns[0].id`. Če ima stolpec kartice, posredujte `$column.cards[0].id` v **Get Board Card by ID**. Vrnjeno `path` uporabite s svojim naslovom Heym za neposredno povezavo do kartice.

Uporabite `$board.columns[0].name` za ime stolpca in `$column.cards[0].title` za prikazno ime kartice.

### Pošlji sporočilo v Chat

Pošlje eno sporočilo v [Heym Chat](../tabs/chat-tab.md), istega asistenta kot zavihek Chat, MCP `heym_chat` in A2A. Lahko odgovori, uporabi svoja orodja, izvaja workflowe in gradi: shranjuje, preizkusi in dokonča workflowe ter ustvarja veščine. Krog uporablja **Chat default model** uporabnika, ki mu izvajanje pripada, zato vozlišče nima polja za model ali poverilnico. Ta model izberite v zavihku Chat; brez njega vozlišče ne uspe in to tudi sporoči.

| Stikalo | Izklopljeno (privzeto) | Vklopljeno |
|--------|---------------|----|
| **Don't save chat history** | Krog se shrani kot pogovor v zavihku Chat, prikazan z ikono workflowa | Krog se izvede v začasnem pogovoru, ki ni nikoli naštet in se izbriše, ko se krog konča |
| **Continue a conversation** | Začne se nov pogovor | Sporočilo se zapiše v pogovor v **Conversation ID** |
| **Don't wait for the reply** | Vozlišče čaka na odgovor | Vozlišče se vrne takoj, ko je sporočilo sprejeto; krog se dokonča v ozadju |

**Don't save chat history** in **Continue a conversation** ne moreta biti vklopljena oba hkrati: pogovor, ki se nadaljuje, je shranjen.

Pri **Continue a conversation** pogovor, ki je bil izbrisan, ne obstaja ali pripada nekomu drugemu, povzroči napako vozlišča `Conversation not found or not accessible`. Vozlišče namesto tega nikoli ne začne novega pogovora. Tudi pogovor, ki še poteka, povzroči napako vozlišča. Pri **Don't wait for the reply** se te preveritve izvedejo še pred vrnitvijo vozlišča.

**Izhodi.** Medtem ko vozlišče čaka na odgovor in shranjuje zgodovino klepeta, ima dva izhoda:

| Krog se konča z | Izhod | `status` |
|--------------------|--------|----------|
| Odgovor | OUT | `completed` |
| Ustavi v zavihku Chat, medtem ko vozlišče čaka | OUT | `canceled` |
| Poizvedovalno vprašanje | QUESTION | `input_required` |
| Obrazec za poverilnice, ki ga je treba izpolniti | QUESTION | `auth_required` |

Izhod QUESTION ne ustavi izvajanja. Povežite ga z vozliščem, ki vpraša osebo, na primer Slack ali e-pošto, in odgovorite v poznejšem izvajanju z **Continue a conversation** in istim `conversation_id`.

Pri **Don't wait for the reply** odgovor nikoli ne doseže vozlišča, pri **Don't save chat history** pa je pogovor izbrisan, zato vprašanja pozneje ne bi bilo mogoče odgovoriti. V obeh primerih ima vozlišče samo OUT: brez čakanja se sproži s `status: "started"`, brez zgodovine pa z vsakim `status`, vključno z `input_required`. Vklop katerega koli stikala odstrani povezave, ki so izhajale iz QUESTION.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.conversation_id` | Pogovor, v katerega je šlo sporočilo, ali `null` brez zgodovine |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` ali `started` |
| `$nodeLabel.reply` | Odgovor asistenta |
| `$nodeLabel.questions` | Pri QUESTION poizvedovalna vprašanja, ki jih je zastavil, vsako z `id`, `text` (samo vprašanje) in `type`, plus `options`, ko ponuja izbire; sicer `[]` |
| `$nodeLabel.tool_names` | Orodja, ki jih je krog uporabil |
| `$nodeLabel.verified` | `true`, ko je krog shranil workflow, katerega zadnje testno izvajanje je uspelo |
| `$nodeLabel.workflow_links` | `{ name, url }` za vsak workflow, ki ga je krog shranil |
| `$nodeLabel.eval_suite_links` | `{ name, url }` za vsak eval suite, ki ga je krog shranil |
| `$nodeLabel.credential_form_urls` | Obrazci za poverilnice, ki jih je treba odpreti v Heymu, pri `auth_required` |

Brez čakanja je izhod le `conversation_id` in `status: "started"`.

**Ustavljanje in časovne omejitve.** Ustavitev izvajanja ali dosežena časovna omejitev workflowa, medtem ko vozlišče čaka, ustavi tudi krog klepeta. Krog, začet z **Don't wait for the reply**, se nadaljuje po koncu workflowa. Ob shranjeni zgodovini klepeta ga ustavite v zavihku Chat, kjer se prikaže njegov pogovor. Če je vklopljen tudi **Don't save chat history**, pogovor ni nikoli naštet, zato krog teče do konca.

**Zanke.** Krog klepeta lahko zažene workflow, ki znova pošlje sporočilo klepeta. Vsak tak preskok in vsak klic podworkflowa šteje k omejitvi 5; naslednje sporočilo ne uspe z `Max Heym Chat call depth exceeded`.

**Clusters.** Workflow s to operacijo se izvaja na glavni instanci.

## Primer workflowa

**Dnevni pregled instance**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` z oznako `inventory`
- **Loop** čez `$inventory.workflows`
- **Heym** `getExecutionHistory` z `heymWorkflowId`, nastavljenim na `id` elementa zanke, `heymSinceDays` na `1` in `heymLimit` na `5`
- **LLM** zbrane izvajanja in štetja statusov spremeni v berljiv povzetek

## Opombe

- Poverilnica ni potrebna; vozlišče bere isto bazo podatkov, na kateri teče Heym. Send Chat Message uporablja privzeti model Chat uporabnika izvajanja.
- **Limit** je isto polje za obe operaciji seznama in v obeh pomeni isto: prazno ali `0` vrne vse.
- Vozlišče sprejme običajen vhod in ga je mogoče kot orodje pripetiti na Agent vozlišče, tako da lahko agent odgovarja na vprašanja o vaši instanci Heym — ali jo revidira.
- `getWorkflow` payloadi rastejo z workflowom: dolgi prompti in telesa Python orodij potujejo znotraj `data`.
- Seznanite ga z [Heym Trigger](./heym-trigger-node.md), da se odzivate na spremembe workflowov takoj, ko se zgodijo, namesto da anketirate po urniku.

## Sorodno

- [Heym Trigger](./heym-trigger-node.md) – Zaženite workflow iz platformskih dogodkov
- [Execute](./execute-node.md) – Zaženite drug workflow, namesto da ga opisujete
- [Loop](./loop-node.md) – Ponavljajte po vrnjenem seznamu workflowov
