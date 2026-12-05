# Heym

A **Heym** csomópont workflow-kat, futtatási előzményeket és [kanban táblákat](../tabs/board-tab.md) olvas, valamint üzeneteket küld a [Heym Chat](../tabs/chat-tab.md) felületre. Használja példányleltárak, futtatási összefoglalók vagy a tábla kártyáiról szóló jelentések készítésére, illetve arra, hogy egy feladatot a workflow-ból a Heym asszisztensnek adjon át.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | 1, vagy 2 (OUT és QUESTION) a Send Chat Message művelettel, miközben a válaszra vár és menti a chat előzményeit |
| Műveletek | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Hitelesítési adatok | Nem szükséges |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `heymOperation` | Select | Melyik olvasási műveletet hajtsa végre |
| `heymWorkflowId` | UUID | Cél workflow. A `getWorkflow` és a `getExecutionHistory` művelethez kötelező. A `getExecutionHistory` műveletnél állítsa `all` értékre, hogy minden elérhető workflow-t beolvasson. Kifejezést támogat. |
| `heymLimit` | String | A visszaadandó sorok maximális száma. **Hagyja üresen, vagy adjon meg `0` értéket az összes visszaadásához** — ez az alapértelmezett. Kifejezést támogat. |
| `heymStatus` | String | Opcionális állapotszűrő a `getExecutionHistory` művelethez. Kifejezést támogat. |
| `heymSinceDays` | String | Opcionális visszatekintés napokban a `getExecutionHistory` művelethez. Kifejezést támogat. |
| `heymBoardId` | UUID | **Board ID** a `getBoard` művelethez. Használja a Tábla fül URL-jében szereplő tábla UUID-t. |
| `heymBoardColumnId` | UUID | **Column ID** a `getBoardColumn` művelethez. Használjon egy oszlop-UUID-t a `getBoard` eredményéből. |
| `heymBoardCardId` | UUID | **Card ID** a `getBoardCardId` művelethez. Használjon egy kártya-UUID-t a `getBoardColumn` eredményéből vagy a kártya URL-jének utolsó szegmenséből. |
| `heymChatMessage` | String | **Message** a `sendChatMessage` művelethez. Kötelező, legfeljebb 20 000 karakter. Kifejezést támogat. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Alapértelmezésben kikapcsolva. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Alapértelmezésben kikapcsolva. Nem kapcsolható be a **Don't save chat history** beállítással együtt. |
| `heymChatConversationId` | UUID | **Conversation ID**, amelyben folytatni kell. Akkor jelenik meg, ha a **Continue a conversation** be van kapcsolva. Kifejezést támogat. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Alapértelmezésben kikapcsolva. |

A workflow-választó egy kereshető legördülő lista, amely minden elérhető workflow-t felsorol. A Get Execution History műveletnél az első elem a **All workflows**.

A kereshető választóval válasszon egy elérhető táblát név szerint. Oszlop vagy kártya esetén először válassza ki annak tábláját, majd válassza ki az oszlopot név szerint vagy a kártyát cím szerint. A választás kitölti a megfelelő ID mezőt. Az ID mezőbe közvetlenül is beírhat UUID-t vagy kifejezést. Ha a Heym Agent eszközként van csatlakoztatva, használja az ID melletti Agent ikont, hogy az agent futásidőben szolgáltathassa azt.

## Hozzáférési hatókör

Az eredmények hatóköre **az a felhasználó, akinek a futtatás tartozik**, ugyanaz a felhasználó, akire a hitelesítési adatai és globális változói feloldódnak:

- **Valaki futtatja a workflow-t.** A vászonról, az API-ból, végrehajtási tokennel, a Chatből vagy MCP-n keresztül indított futtatás annak a személynek az elérésével olvas, aki elindította. Az a munkatárs, aki megosztott workflow-t futtat, azokat a workflow-kat látja, amelyeket ő maga meg tud nyitni, nem pedig a tulajdonoséit.
- **Senki nem futtatja.** A Cron, portál, platformesemény, névtelen webhook és más triggerelt futtatások **a workflow tulajdonosához** tartoznak, így a csomópont a tulajdonos elérésével olvas.

Ennél a felhasználónál a látható halmaz:

- az általa birtokolt workflow-k,
- a vele közvetlenül megosztott workflow-k,
- azokkal a csapatokkal megosztott workflow-k, amelyeknek tagja,
- az összes workflow a példányon, ha [példányadminisztrátor](../tabs/workflows-tab.md#instance-administration).

Ugyanaz a workflow ezért különböző eredményeket adhat attól függően, ki futtatja. Az ezen a csomóponton felépített ütemezett jelentés minden Cron-futtatáskor a tulajdonos nézetét adja vissza, míg az a csapattárs, aki a szerkesztőből teszteli, a sajátját látja.

> **Az írási hozzáférés eléri a triggerelt futtatásokat.** Bárki, aki **Write** joggal rendelkezik egy workflow-hoz, Cron-t vagy más triggert tehet egy Heym csomópont elé. Az a futtatás a tulajdonoshoz tartozik, így a tulajdonos elérésével olvas, kimenete pedig a workflow futtatási előzményeibe kerül, amelyet a munkatársak megnyithatnak. Akiknek nem szabadna elérniük azt, amit Ön elér, azoknak adjon **Read** jogot; lásd: [Workflow-k megosztása](../reference/workflow-organization.md#sharing-workflows). Ha egy workflow futtatási adatait minden Heym csomóponton kívül szeretné tartani, kapcsolja be a [Futtatási előzmények titkosítása](../reference/run-history-encryption.md) lehetőséget: a titkosított futtatások számítanak, de soha nem jelennek meg a listában. A titkokat hitelesítési adatokban tartsa, ne illessze be őket csomópontmezőkbe, mert a **Get Workflow** a csomópont konfigurációját a mentett formájában adja vissza.

Egy elérhetetlen workflow és egy nem létező workflow ugyanazt a hibaüzenetet eredményezi, így a csomópont nem használható workflow-azonosítók felderítésére.

A táblaműveletek a tábla jogosultságait használják. A futtatás felhasználója olvashatja azokat a táblákat, amelyeket birtokol, vagy amelyeket vele közvetlenül vagy egy csapaton keresztül megosztottak. Az oszlopok és a kártyák a szülőtáblától öröklik a hozzáférést.

**Send Chat Message** ugyanezt a szabályt követi: az üzenet annak a személynek a Chatjébe kerül, aki a workflow-t futtatta, Cron, portál, esemény vagy más triggerelt futtatás esetén pedig a workflow tulajdonosának Chatjébe. Az a munkatárs, aki megosztott workflow-t futtat, a saját Chatjébe ír a saját alapértelmezett modeljével, soha nem a tulajdonoséba. Mivel egy **Write** jogú munkatárs triggert tehet a csomópont elé, ráveheti a tulajdonos Chatjét cselekvésre, a workflow-k építését is beleértve, ugyanúgy, ahogy a triggerelt futtatások a tulajdonos hitelesítési adatait használják. Akiknek nem szabadna, azokkal **Read** jogot osszon meg.

## Műveletek

### Workflow-k listázása

Visszaadja az összes workflow-t, amelyet a futtatás felhasználója elér, a legutóbb frissítettekkel kezdve.

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.workflows` | Workflow-összefoglalók tömbje |
| `$nodeLabel.workflows[0].id` | Workflow UUID |
| `$nodeLabel.workflows[0].name` | Workflow neve |
| `$nodeLabel.workflows[0].description` | Leírás, vagy `null` |
| `$nodeLabel.workflows[0].active` | Aktív-e a workflow |
| `$nodeLabel.workflows[0].folder_id` | Mappa UUID, vagy `null` |
| `$nodeLabel.workflows[0].updated_at` | Az utolsó mentés ISO időbélyege |
| `$nodeLabel.workflows[0].node_count` | Hány csomópontot tartalmaz a workflow |
| `$nodeLabel.total` | A teljes elérhető darabszám **a limit alkalmazása előtt** |

A `total` szándékosan a korlátlan darabszámot adja vissza, így a `$inventory.total` akkor is a valós méretet jelenti, ha korlátozza a visszaadott sorokat. A **Limit** törlése vagy `0` értékre állítása minden workflow-t visszaad — ez az alapértelmezett.

### Workflow lekérése

Egy workflow azonosítóját és szerkezetét adja vissza.

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | A workflow azonosítója |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | A workflow metaadatai |
| `$nodeLabel.node_count` | A csomópontok száma |
| `$nodeLabel.nodes` | `{ id, type, label, position, data }` tömb |
| `$nodeLabel.edges` | `{ id, source, target, sourceHandle, targetHandle }` tömb |

A `data` a **teljes csomópont-konfiguráció** — minden mező úgy, ahogy mentették. Ez teszi lehetővé az auditálást: nem tud egy workflow-t átvizsgálni olyan API-kulcs után, amelyet valaki beillesztett egy mezőbe, ha a csomópont megtagadja a mező megjelenítését.

Ez nem biztosít olyan hozzáférést, amellyel a futtatás felhasználója korábban ne rendelkezett volna. A csomópont hatóköre azokra a workflow-kra terjed ki, amelyeket ez a felhasználó egyébként is meg tud nyitni a szerkesztőben (triggerelt futtatásnál a tulajdonos), és a tárolt hitelesítési adatok titkai továbbra sincsenek itt: a csomópont adatai csak a hitelesítési adatok **azonosítóit** tartalmazzák, maguk a titkok pedig titkosítva, a hitelesítési adatok táblájában találhatók.

### Keménykódolt titkok keresése

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Adja meg az agentnek a `$detail.nodes` értéket, és kérje meg, hogy jelöljön meg minden olyan `data` értéket, amely élő kulcsnak vagy tokennek tűnik. Az érdemes figyelmet fordítani a szabad szöveges mezőkre — a HTTP csomópontok `curl` mezőjére, az LLM és Agent csomópontok `userMessage` és `systemInstruction` mezőjére, valamint a Python eszközök törzsére —, mert egy hitelesítési adat azonosítója ártalmatlan UUID, de egy beillesztett `sk-…` már nem az.

### Futtatási előzmények lekérése

Egy workflow vagy – ha a **All workflows** lehetőséget választja – minden elérhető workflow futtatási előzményeit adja vissza, a legújabbal kezdve.

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.executions` | Előzménybejegyzések tömbje |
| `$nodeLabel.executions[0].id` | A futtatás UUID-ja |
| `$nodeLabel.executions[0].status` | `success`, `error` és így tovább |
| `$nodeLabel.executions[0].started_at` | ISO időbélyeg |
| `$nodeLabel.executions[0].execution_time_ms` | Valós futási idő |
| `$nodeLabel.executions[0].trigger_source` | Mi indította a futtatást, például `cron` vagy `heym_event` |
| `$nodeLabel.executions[0].recovered` | Hogy a futtatás helyreállt-e egy összeomlás után |
| `$nodeLabel.executions[0].inputs` | Amit a futtatás kapott – a trigger payload vagy a hívó bemenete |
| `$nodeLabel.executions[0].outputs` | A workflow kimenete az adott futtatáshoz |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | A workflow, amelyhez az előzmény tartozik, vagy `null` a **All workflows** esetén |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | A **All workflows** esetén az a workflow, amelyhez az egyes futtatások tartoznak |
| `$nodeLabel.total` | A limit **előtti** összes egyező futtatás |
| `$nodeLabel.by_status` | Státusz szerinti darabszámok, például `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Az időablak kezdete, vagy `null` a teljes előzmény esetén |
| `$nodeLabel.encrypted_skipped` | Az `executions` listából kimaradt futtatások, mert a workflow-juk [titkosítja a futtatási előzményeit](../reference/run-history-encryption.md) |

A bejegyzések egyszerre tartalmazzák az `inputs` és `outputs` mezőket – vagyis hogy mit kapott és mit adott vissza a futtatás –, de soha nem tartalmaznak `node_results` mezőt: a csomópontonkénti nyomkövetés a táblázat legnagyobb oszlopa, és minden mást elnyomna. Ha a teljes nyomkövetésre van szüksége, egyetlen futtatást kérjen le az API-n keresztül.

A `total` és a `by_status` mindig a **teljes** egyező előzményt írja le, akkor is, ha a **Limit** korlátozza a visszaadott bejegyzéseket – így lekérheti az öt legutóbbi futtatást, és mégis pontos hibaarányt jelenthet.

Hagyja üresen a **Since (days)** mezőt a teljes lefedéshez, a **Status filter** mezőt az összes státusz bevonásához, valamint a **Limit** mezőt üresen vagy `0` értékkel az összes bejegyzés visszaadásához.

A **All workflows** ugyanazt a halmazt fedi le, mint a [List Workflows](#list-workflows), és a `total` valamint a `by_status` ekkor az egész halmaz futtatásait számolja. Egyetlen csomópontban válaszol példány szintű kérdésekre, például hogy hány futtatás hibázott az elmúlt napban, anélkül hogy először végig kellene menni a workflow-listán.

### Táblaolvasások

| Művelet | Eredmény |
|-----------|--------|
| **Get Board** (`getBoard`) | A tábla `id`, `name`, `description`, `auto_advance` és `columns` mezői a tábla sorrendjében. Minden oszlop rendelkezik `id`, `board_id`, `name`, `position` és `color` mezővel. |
| **Get Board Column** (`getBoardColumn`) | Az oszlop mezői, `ai_instructions`, valamint `cards` az oszlop sorrendjében. Minden kártya rendelkezik `id`, `board_id`, `column_id`, `title`, `position`, `run_status` és `path` mezővel. Egy üres oszlop `cards: []` értéket ad vissza. |
| **Get Board Card by ID** (`getBoardCardId`) | A kártya mezői, valamint `content`, `card_metadata`, `created_at` és `updated_at`. A `fields` objektum `assignee_user_id`, `priority`, `due_date` és `labels` mezőket tartalmaz. |

Például állítsa a **Board ID** értékét `$input.board_id`-re egy `board` címkéjű csomóponton. A következő, `column` címkéjű Heym csomóponton állítsa a **Column ID** értékét `$board.columns[0].id`-re. Ha az oszlopnak vannak kártyái, adja át a `$column.cards[0].id` értéket a **Get Board Card by ID** műveletnek. A visszaadott `path` értéket a Heym címével együtt használva közvetlenül a kártyára mutató linket kap.

Az oszlop nevéhez használja a `$board.columns[0].name`, a kártya megjelenített nevéhez pedig a `$column.cards[0].title` értéket.

### Send Chat Message

Egy üzenetet küld a [Heym Chat](../tabs/chat-tab.md) felületre, ugyanahhoz az asszisztenzhez, mint a Chat fül, az MCP `heym_chat` és az A2A. Képes válaszolni, eszközeit használni, workflow-kat futtatni és építeni: workflow-kat menteni, tesztelni és befejezni, valamint készségeket létrehozni. A kör annak a felhasználónak a **Chat alapértelmezett modelljét** használja, akihez a futtatás tartozik, így a csomópontnak nincs modell- vagy hitelesítési mezője. Ezt a modellt a Chat fülön válassza ki; nélküle a csomópont meghibásodik és jelzi ezt.

| Kapcsoló | Kikapcsolva (alapértelmezett) | Bekapcsolva |
|--------|---------------|----|
| **Don't save chat history** | A kör beszélgetésként mentődik a Chat fülön, workflow ikonnal megjelenítve | A kör egy ideiglenes beszélgetésben fut, amely soha nem jelenik meg a listában, és a kör végén törlődik |
| **Continue a conversation** | Új beszélgetés indul | Az üzenet a **Conversation ID** szerinti beszélgetésbe íródik |
| **Don't wait for the reply** | A csomópont megvárja a választ | A csomópont azonnal visszatér, amint az üzenetet elfogadták; a kör a háttérben fejeződik be |

**Don't save chat history** és **Continue a conversation** nem kapcsolható be egyszerre: a folytatott beszélgetés mentésre kerül.

**Continue a conversation** esetén egy törölt, nem létező vagy valaki máshoz tartozó beszélgetés `Conversation not found or not accessible` hibával buktatja el a csomópontot. A csomópont soha nem indít helyette új beszélgetést. Egy még futó beszélgetés szintén elbuktatja a csomópontot. **Don't wait for the reply** esetén ezek az ellenőrzések még a csomópont visszatérése előtt megtörténnek.

**Kimenetek.** Amíg a csomópont vár a válaszra és menti a chat előzményeit, két kimenete van:

| A kör végeredménye | Kimenet | `status` |
|--------------------|--------|----------|
| Válasz | OUT | `completed` |
| Leállítás a Chat fülön, miközben a csomópont vár | OUT | `canceled` |
| Tisztázó kérdés | QUESTION | `input_required` |
| Kitöltendő hitelesítési űrlap | QUESTION | `auth_required` |

A QUESTION kimenet nem szünetelteti a futtatást. Csatlakoztassa olyan csomóponthoz, amely egy személyt kérdez meg, például Slackhez vagy e-mailhez, és egy későbbi futtatásban válaszoljon a **Continue a conversation** és ugyanazon `conversation_id` használatával.

**Don't wait for the reply** esetén a válasz soha nem érkezik meg a csomóponthoz, **Don't save chat history** esetén pedig a beszélgetés törlődik, így egy kérdésre később nem lehetne válaszolni. Mindkét esetben a csomópontnak csak OUT kimenete van: várakozás nélkül `status: "started"` állapottal indul, előzmények nélkül pedig minden `status` értékkel, az `input_required` értéket is beleértve. Bármelyik kapcsoló bekapcsolása eltávolítja a QUESTION kimenetről induló éleket.

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.conversation_id` | A beszélgetés, ahová az üzenet ment, vagy `null` előzmények nélkül |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` vagy `started` |
| `$nodeLabel.reply` | Az asszisztens válasza |
| `$nodeLabel.questions` | QUESTION esetén a feltett tisztázó kérdések, mindegyik `id`, `text` (a kérdés szövege) és `type` mezővel, valamint `options`, amikor választási lehetőségeket kínál; egyébként `[]` |
| `$nodeLabel.tool_names` | A kör során használt eszközök |
| `$nodeLabel.verified` | `true`, ha a kör olyan workflow-t mentett, amelynek legutóbbi tesztfuttatása sikeres volt |
| `$nodeLabel.workflow_links` | `{ name, url }` minden olyan workflow-hoz, amelyet a kör mentett |
| `$nodeLabel.eval_suite_links` | `{ name, url }` minden olyan eval csomaghoz, amelyet a kör mentett |
| `$nodeLabel.credential_form_urls` | A Heymben megnyitandó hitelesítési űrlapok `auth_required` esetén |

Várakozás nélkül a kimenet csak `conversation_id` és `status: "started"`.

**Leállítás és időtúllépések.** A futtatás leállítása vagy a workflow időtúllépésének elérése, miközben a csomópont vár, a chat kört is leállítja. A **Don't wait for the reply** beállítással indított kör a workflow befejezése után is tovább fut. Mentett chat előzmények esetén a Chat fülön állítsa le, ahol a beszélgetése megjelenik. Ha a **Don't save chat history** is be van kapcsolva, a beszélgetés soha nem jelenik meg a listában, így a kör a végéig fut.

**Ciklusok.** Egy chat kör olyan workflow-t futtathat, amely ismét chat üzenetet küld. Minden ilyen ugrás és minden al-workflow hívás egy 5-ös limitbe számít; a következő üzenet `Max Heym Chat call depth exceeded` hibával meghiúsul.

**Klaszterek.** Az ezzel a művelettel rendelkező workflow a fő példányon fut.

## Példa workflow

**Napi példány-összefoglaló**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` `inventory` címkével
- **Loop** a `$inventory.workflows` felett
- **Heym** `getExecutionHistory`, a `heymWorkflowId` a cikluselem `id` értékére állítva, `heymSinceDays` értéke `1`, `heymLimit` értéke `5`
- **LLM** az összegyűjtött futtatásokból és státuszszámokból olvasható összefoglalót készít

## Megjegyzések

- Nem szükséges hitelesítési adat; a csomópont ugyanazt az adatbázist olvassa, amelyen a Heym fut. A Send Chat Message a futtatás felhasználójának Chat alapértelmezett modelljét használja.
- A **Limit** ugyanaz a mező mindkét lista-művelethez, és mindkettőben ugyanazt jelenti: üresen vagy `0` értékkel mindent visszaad.
- A csomópont normál bemenetet fogad, és Agent csomóponthoz is csatolható eszközként, így egy agent válaszolhat a Heym példányával kapcsolatos kérdésekre – vagy auditálhatja azt.
- A `getWorkflow` payloadok a workflow-val együtt nőnek: a hosszú promptok és a Python eszköztörzsek mind a `data` mezőn belül utaznak.
- Párosítsa a [Heym Trigger](./heym-trigger-node.md) csomóponttal, hogy a workflow-változásokra azok bekövetkeztekor reagáljon, ahelyett hogy ütemezés szerint kérdezne le.

## Kapcsolódó

- [Heym Trigger](./heym-trigger-node.md) – Workflow indítása platformeseményekből
- [Execute](./execute-node.md) – Egy másik workflow futtatása a leírása helyett
- [Loop](./loop-node.md) – A visszaadott workflow-lista bejárása
