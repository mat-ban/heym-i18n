# Heym

Uzel **Heym** čte workflows, historii spuštění a [kanbanové boardy](../tabs/board-tab.md) a odesílá zprávy do [Heym Chat](../tabs/chat-tab.md). Použijte jej k vytváření inventářů instancí, přehledů spuštění nebo reportů o kartách na boardu, případně k předání úkolu asistentovi Heym z workflow.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1, nebo 2 (OUT a QUESTION) u Send Chat Message, když čeká na odpověď a ukládá historii chatu |
| Operace | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Přihlašovací údaje | Nejsou vyžadovány |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `heymOperation` | Select | Které čtení se má provést |
| `heymWorkflowId` | UUID | Cílové workflow. Vyžadováno pro `getWorkflow` a `getExecutionHistory`. Nastavte je na `all` u `getExecutionHistory`, chcete-li načíst každé workflow, ke kterému máte přístup. Podporuje výrazy. |
| `heymLimit` | String | Maximální počet vrácených řádků. **Ponechte prázdné nebo zadejte `0` pro vrácení všeho** — to je výchozí hodnota. Podporuje výrazy. |
| `heymStatus` | String | Volitelný filtr stavu pro `getExecutionHistory`. Podporuje výrazy. |
| `heymSinceDays` | String | Volitelné zpětné období ve dnech pro `getExecutionHistory`. Podporuje výrazy. |
| `heymBoardId` | UUID | **Board ID** pro `getBoard`. Použijte UUID boardu z adresy URL karty Board. |
| `heymBoardColumnId` | UUID | **Column ID** pro `getBoardColumn`. Použijte UUID sloupce z `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** pro `getBoardCardId`. Použijte UUID karty z `getBoardColumn` nebo poslední segment adresy URL karty. |
| `heymChatMessage` | String | **Message** pro `sendChatMessage`. Vyžadováno, až 20 000 znaků. Podporuje výrazy. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Ve výchozím nastavení vypnuto. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Ve výchozím nastavení vypnuto. Nelze zapnout současně s **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** pro pokračování. Zobrazuje se, když je zapnuto **Continue a conversation**. Podporuje výrazy. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Ve výchozím nastavení vypnuto. |

Výběr workflow je prohledávatelný rozbalovací seznam obsahující všechna workflows, ke kterým máte přístup. U Get Execution History je jeho první položkou **All workflows**.

Pomocí prohledávatelného výběru zvolte dostupný board podle názvu. Pro sloupec nebo kartu nejprve zvolte jejich board, poté vyberte sloupec podle názvu nebo kartu podle názvu. Volba vyplní odpovídající pole ID. Do tohoto pole můžete také přímo zadat UUID nebo výraz. Pokud je Heym připojen jako nástroj Agent, použijte ikonu Agent vedle ID, aby jej agent mohl dodat za běhu.

## Rozsah přístupu

Výsledky jsou omezeny na **uživatele, kterému spuštění patří**, tedy stejného uživatele, pro kterého se vyhodnocují jeho přihlašovací údaje a globální proměnné:

- **Workflow spustí někdo.** Běh zahájený z canvasu, API, spouštěcího tokenu, Chatu nebo MCP čte s dosahem osoby, která jej zahájila. Spolupracovník, který spustí sdílené workflow, vidí workflows, která může sám otevřít, nikoli workflows vlastníka.
- **Workflow nespustí nikdo.** Běhy z Cronu, portálu, platformové události, anonymního webhooku a další spouštěné běhy patří **vlastníkovi workflow**, takže uzel čte s dosahem vlastníka.

Pro tohoto uživatele je viditelná množina:

- workflows, které vlastní,
- workflows sdílená přímo s ním,
- workflows sdílená s týmem, do kterého patří,
- všechna workflows v instanci, pokud je [správcem instance](../tabs/workflows-tab.md#instance-administration).

Stejné workflow tedy může vracet různé výsledky podle toho, kdo jej spustí. Naplánovaný report postavený na tomto uzlu vrací při každém běhu Cronu pohled vlastníka, zatímco kolega, který jej testuje z editoru, vidí svůj vlastní.

> **Právo zápisu dosáhne i na spouštěné běhy.** Kdokoli s právem **Write** na workflow může před uzel Heym umístit Cron nebo jiný trigger. Takový běh patří vlastníkovi, takže čte s jeho dosahem, a jeho výstup se zapisuje do historie spuštění workflow, kterou mohou spolupracovníci otevřít. Udělte **Read** lidem, kteří by se neměli dostat k tomu, co vy; viz [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). Chcete-li udržet data běhů workflow mimo všechny uzly Heym, zapněte [Encrypt run history](../reference/run-history-encryption.md): šifrované běhy se počítají, ale nikdy se nezobrazují. Uchovávejte tajné údaje v přihlašovacích údajích, místo abyste je vkládali do polí uzlu, protože **Get Workflow** vrací konfiguraci uzlu tak, jak byla uložena.

Workflow, ke kterému se nemůžete dostat, a workflow, které neexistuje, vracejí stejnou chybovou zprávu, takže uzel nelze použít ke zjišťování ID workflow.

Operace s boardem používají oprávnění boardu. Uživatel spuštění může číst boardy, které vlastní nebo které jsou sdílené přímo s ním nebo prostřednictvím týmu. Sloupce a karty dědí přístup z nadřazeného boardu.

**Send Chat Message** se řídí stejným pravidlem: zpráva jde do Chatu osoby, která workflow spustila, a při běhu z Cronu, portálu, události nebo jiného triggeru do Chatu vlastníka workflow. Spolupracovník, který spustí sdílené workflow, píše do svého vlastního Chatu se svým výchozím modelem, nikdy do Chatu vlastníka. Protože spolupracovník s **Write** může před uzel umístit trigger, může přimět Chat vlastníka jednat, včetně vytváření workflows, stejně jako spouštěné běhy používají přihlašovací údaje vlastníka. Sdílejte **Read** s lidmi, kteří by to neměli dělat.

## Operace

### List Workflows

Vrací každé workflow, ke kterému se uživatel spuštění dostane, od naposledy upraveného.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.workflows` | Pole souhrnů workflow |
| `$nodeLabel.workflows[0].id` | UUID workflow |
| `$nodeLabel.workflows[0].name` | Název workflow |
| `$nodeLabel.workflows[0].description` | Popis, nebo `null` |
| `$nodeLabel.workflows[0].active` | Zda je workflow aktivní |
| `$nodeLabel.workflows[0].folder_id` | UUID složky, nebo `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO časové razítko posledního uložení |
| `$nodeLabel.workflows[0].node_count` | Kolik uzlů workflow obsahuje |
| `$nodeLabel.total` | Úplný počet dostupných položek **před** aplikováním limitu |

`total` je záměrně neomezený počet, takže `$inventory.total` stále hlásí skutečnou velikost, i když omezíte vrácené řádky. Vymazání pole **Limit** nebo jeho nastavení na `0` vrátí všechna workflows — což je výchozí hodnota.

### Get Workflow

Vrací identitu a strukturu jednoho workflow.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identita workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadata workflow |
| `$nodeLabel.node_count` | Počet uzlů |
| `$nodeLabel.nodes` | Pole `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Pole `{ id, source, target, sourceHandle, targetHandle }` |

`data` je **úplná konfigurace uzlu** — každé pole tak, jak bylo uloženo. To umožňuje auditování: nemůžete prohledávat workflow kvůli API klíči, který někdo vložil do pole, pokud uzel odmítne pole zobrazit.

To neposkytuje žádný přístup, který uživatel spuštění již neměl. Uzel je omezen na workflows, která tento uživatel může stejně otevřít v editoru (u spouštěného běhu vlastník), a uložená tajemství přihlašovacích údajů zde stále nejsou: data uzlu obsahují pouze **ID** přihlašovacích údajů, zatímco samotná tajemství jsou uložena šifrovaně v tabulce přihlašovacích údajů.

### Vyhledávání pevně zapsaných tajemství

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Předejte agentovi `$detail.nodes` a požádejte ho, aby označil jakoukoli hodnotu v `data`, která vypadá jako živý klíč nebo token. Pole, která stojí za pozornost, jsou ta s volným textem — `curl` na uzlech HTTP, `userMessage` a `systemInstruction` na uzlech LLM a Agent a těla Python nástrojů — protože ID přihlašovacích údajů je neškodné UUID, ale vložený `sk-…` nikoli.

### Získání historie spuštění

Vrací záznamy historie spuštění pro jedno workflow, nebo pro každé workflow, ke kterému se dostanete, když zvolíte **All workflows**, od nejnovějších.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.executions` | Pole záznamů historie |
| `$nodeLabel.executions[0].id` | UUID spuštění |
| `$nodeLabel.executions[0].status` | `success`, `error` a podobně |
| `$nodeLabel.executions[0].started_at` | ISO časové razítko |
| `$nodeLabel.executions[0].execution_time_ms` | Doba běhu v reálném čase |
| `$nodeLabel.executions[0].trigger_source` | Co spuštění zahájilo, například `cron` nebo `heym_event` |
| `$nodeLabel.executions[0].recovered` | Zda bylo spuštění obnoveno po pádu |
| `$nodeLabel.executions[0].inputs` | Co spuštění přijalo – trigger payload nebo vstup volajícího |
| `$nodeLabel.executions[0].outputs` | Výstup workflow pro dané spuštění |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, ke kterému historie patří, nebo `null` u **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | U **All workflows**, workflow, ke kterému patří každé spuštění |
| `$nodeLabel.total` | Celkový počet odpovídajících spuštění **před** aplikací limitu |
| `$nodeLabel.by_status` | Počty podle statusu, například `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Začátek okna, nebo `null` pro celou historii |
| `$nodeLabel.encrypted_skipped` | Spuštění vynechaná z `executions`, protože jejich workflow [šifruje historii spuštění](../reference/run-history-encryption.md) |

Záznamy obsahují jak `inputs`, tak `outputs` – co spuštění přijalo a co odpovědělo – ale nikdy `node_results`: trace po jednotlivých uzlech je největší sloupec v tabulce a zastínil by vše navazující. Potřebujete-li úplný trace, načtěte jedno spuštění přes API.

`total` a `by_status` vždy popisují **celou** odpovídající historii, i když **Limit** omezuje vrácené záznamy – můžete tedy načíst pět nejnovějších spuštění a přesto hlásit přesný počet selhání.

Ponechte **Since (days)** prázdné pro pokrytí všeho, **Status filter** prázdný pro zahrnutí všech statusů a **Limit** prázdný nebo `0` pro vrácení všech záznamů.

**All workflows** pokrývá stejnou množinu jako [List Workflows](#list-workflows) a `total` a `by_status` pak počítají spuštění v celé této množině. Odpovídá na otázky týkající se celé instance v jediném uzlu, například kolik běhů selhalo za poslední den, bez předchozího procházení seznamu workflow.

### Čtení z boardu

| Operace | Výsledek |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` a `columns` boardu v pořadí boardu. Každý sloupec má `id`, `board_id`, `name`, `position` a `color`. |
| **Get Board Column** (`getBoardColumn`) | Pole sloupce, `ai_instructions` a `cards` v pořadí sloupce. Každá karta má `id`, `board_id`, `column_id`, `title`, `position`, `run_status` a `path`. Prázdný sloupec vrací `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Pole karty plus `content`, `card_metadata`, `created_at` a `updated_at`. Objekt `fields` obsahuje `assignee_user_id`, `priority`, `due_date` a `labels`. |

Například nastavte **Board ID** na `$input.board_id` v uzlu s popiskem `board`. V dalším uzlu Heym s popiskem `column` nastavte **Column ID** na `$board.columns[0].id`. Pokud sloupec obsahuje karty, předejte `$column.cards[0].id` do **Get Board Card by ID**. Použijte vrácenou `path` spolu s adresou Heym k přímému odkazu na kartu.

Použijte `$board.columns[0].name` pro název sloupce a `$column.cards[0].title` pro zobrazovaný název karty.

### Send Chat Message

Odesílá jednu zprávu do [Heym Chat](../tabs/chat-tab.md), tedy stejného asistenta jako karta Chat, MCP `heym_chat` a A2A. Umí odpovídat, používat své nástroje, spouštět workflows a vytvářet: ukládat, testovat a dokončovat workflows a vytvářet dovednosti. Tah používá **Chat default model** uživatele, kterému spuštění patří, takže uzel nemá pole modelu ani přihlašovacích údajů. Tento model zvolte na kartě Chat; bez něj uzel selže a oznámí to.

| Přepínač | Vypnuto (výchozí) | Zapnuto |
|--------|---------------|----|
| **Don't save chat history** | Tah se uloží jako konverzace na kartě Chat a zobrazí se s ikonou workflow | Tah běží v dočasné konverzaci, která se nikdy nezobrazí a po skončení tahu se smaže |
| **Continue a conversation** | Zahájí se nová konverzace | Zpráva se zapíše do konverzace v **Conversation ID** |
| **Don't wait for the reply** | Uzel čeká na odpověď | Uzel vrátí výsledek, jakmile je zpráva přijata; tah dokončí v pozadí |

**Don't save chat history** a **Continue a conversation** nemohou být zapnuty současně: pokračovaná konverzace se ukládá.

Při zapnutém **Continue a conversation** konverzace, která byla smazána, neexistuje nebo patří někomu jinému, způsobí selhání uzlu s `Conversation not found or not accessible`. Uzel nikdy místo ní nezahájí novou konverzaci. Konverzace, která stále běží, také způsobí selhání uzlu. Při **Don't wait for the reply** se tyto kontroly provedou ještě před návratem uzlu.

**Výstupy.** Zatímco uzel čeká na odpověď a ukládá historii chatu, má dva výstupy:

| Tah končí | Výstup | `status` |
|--------------------|--------|----------|
| Odpovědí | OUT | `completed` |
| Zastavením na kartě Chat, zatímco uzel čeká | OUT | `canceled` |
| Doplněním otázky | QUESTION | `input_required` |
| Formulářem přihlašovacích údajů k vyplnění | QUESTION | `auth_required` |

Výstup QUESTION běh nepozastaví. Připojte jej k uzlu, který se ptá osoby, například Slack nebo e-mail, a odpovězte v pozdějším běhu pomocí **Continue a conversation** a stejného `conversation_id`.

Při **Don't wait for the reply** se odpověď k uzlu nikdy nedostane a při **Don't save chat history** se konverzace smaže, takže na otázku by nešlo později odpovědět. V obou případech má uzel pouze OUT: aktivuje se se `status: "started"` bez čekání a se všemi `status`, včetně `input_required`, bez historie. Zapnutí kteréhokoli přepínače odstraní hrany vycházející z QUESTION.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.conversation_id` | Konverzace, do které zpráva odešla, nebo `null` bez historie |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` nebo `started` |
| `$nodeLabel.reply` | Odpověď asistenta |
| `$nodeLabel.questions` | U QUESTION doplňující otázky, které položil, každá s `id`, `text` (samotná otázka) a `type`, plus `options`, když nabízí možnosti; jinak `[]` |
| `$nodeLabel.tool_names` | Nástroje, které tah použil |
| `$nodeLabel.verified` | `true`, když tah uložil workflow, jehož poslední testovací běh prošel |
| `$nodeLabel.workflow_links` | `{ name, url }` pro každé workflow, které tah uložil |
| `$nodeLabel.eval_suite_links` | `{ name, url }` pro každý eval suite, který tah uložil |
| `$nodeLabel.credential_form_urls` | Formuláře přihlašovacích údajů k otevření v Heymu, u `auth_required` |

Bez čekání obsahuje výstup pouze `conversation_id` a `status: "started"`.

**Zastavení a časové limity.** Zastavení běhu nebo dosažení časového limitu workflow, zatímco uzel čeká, také zastaví tah chatu. Tah zahájený s **Don't wait for the reply** pokračuje i po skončení workflow. S uloženou historií chatu jej zastavte na kartě Chat, kde se jeho konverzace zobrazí. Je-li zapnuto také **Don't save chat history**, konverzace se nikdy nezobrazí, takže tah běží až do konce.

**Smyčky.** Tah chatu může spustit workflow, které znovu odešle zprávu chatu. Každý takový skok a každé volání sub-workflow se počítá do limitu 5; další zpráva selže s `Max Heym Chat call depth exceeded`.

**Clustery.** Workflow s touto operací běží na hlavní instanci.

## Příklad workflow

**Denní přehled instancí**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` s označením `inventory`
- **Loop** přes `$inventory.workflows`
- **Heym** `getExecutionHistory` s `heymWorkflowId` nastaveným na `id` položky cyklu, `heymSinceDays` na `1` a `heymLimit` na `5`
- **LLM** převede shromážděná spuštění a počty statusů na čitelný souhrn

## Poznámky

- Není potřeba žádné přihlašovací údaje; uzel čte stejnou databázi, na které běží Heym. Send Chat Message používá výchozí model Chatu uživatele spuštění.
- **Limit** je stejné pole pro obě operace výpisu a v obou znamená totéž: prázdné nebo `0` vrací vše.
- Uzel přijímá běžný vstup a lze jej připojit k uzlu Agent jako nástroj, takže agent může odpovídat na otázky o vaší instanci Heym – nebo ji auditovat.
- Payloady `getWorkflow` rostou s workflow: dlouhé prompty i těla Python nástrojů cestují uvnitř `data`.
- Zkombinujte jej s [Heym Trigger](./heym-trigger-node.md) pro reakci na změny workflow v okamžiku, kdy nastanou, místo dotazování podle plánu.

## Související

- [Heym Trigger](./heym-trigger-node.md) – Spuštění workflow z událostí platformy
- [Execute](./execute-node.md) – Spuštění jiného workflow namísto jeho popisu
- [Loop](./loop-node.md) – Iterace přes vrácený seznam workflow
