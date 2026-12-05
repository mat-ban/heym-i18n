# Heym

Uzol **Heym** číta workflowy, históriu spustení a [kanbanové boardy](../tabs/board-tab.md) a odosiela správy do [Heym Chat](../tabs/chat-tab.md). Použite ho na zostavenie inventára inštancií, prehľadov spustení alebo reportov o kartách na boarde, alebo na odovzdanie úlohy asistentovi Heym z workflowu.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 alebo 2 (OUT a QUESTION) pri Send Chat Message, kým čaká na odpoveď a ukladá históriu chatu |
| Operácie | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Prihlasovacie údaje | Žiadne sa nevyžadujú |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `heymOperation` | Select | Ktoré čítanie sa má vykonať |
| `heymWorkflowId` | UUID | Cieľový workflow. Vyžaduje sa pre `getWorkflow` a `getExecutionHistory`. Pri `getExecutionHistory` ho nastavte na `all`, aby ste načítali každý workflow, ku ktorému máte prístup. Podporuje výrazy. |
| `heymLimit` | String | Maximálny počet vrátených riadkov. **Nechajte prázdne alebo zadajte `0` pre vrátenie všetkého** — to je predvolená hodnota. Podporuje výrazy. |
| `heymStatus` | String | Voliteľný filter stavu pre `getExecutionHistory`. Podporuje výrazy. |
| `heymSinceDays` | String | Voliteľné obdobie spätného pohľadu v dňoch pre `getExecutionHistory`. Podporuje výrazy. |
| `heymBoardId` | UUID | **ID boardu** pre `getBoard`. Použite UUID boardu z URL adresy karty Board. |
| `heymBoardColumnId` | UUID | **ID stĺpca** pre `getBoardColumn`. Použite UUID stĺpca z `getBoard`. |
| `heymBoardCardId` | UUID | **ID karty** pre `getBoardCardId`. Použite UUID karty z `getBoardColumn` alebo posledný segment URL adresy karty. |
| `heymChatMessage` | String | **Správa** pre `sendChatMessage`. Povinná, maximálne 20 000 znakov. Podporuje výrazy. |
| `heymChatNoHistory` | Boolean | **Neukladať históriu chatu**. Predvolene vypnuté. |
| `heymChatContinue` | Boolean | **Pokračovať v konverzácii**. Predvolene vypnuté. Nemožno zapnúť spolu s **Neukladať históriu chatu**. |
| `heymChatConversationId` | UUID | **ID konverzácie**, v ktorej sa má pokračovať. Zobrazí sa, keď je zapnuté **Pokračovať v konverzácii**. Podporuje výrazy. |
| `heymChatFireAndForget` | Boolean | **Nečakať na odpoveď**. Predvolene vypnuté. |

Výber workflowu je prehľadávateľný rozbaľovací zoznam obsahujúci každý workflow, ku ktorému máte prístup. Pri Get Execution History je jeho prvou položkou **All workflows**.

Pomocou prehľadávateľného výberu vyberte dostupný board podľa názvu. Pre stĺpec alebo kartu najprv vyberte jej board, potom zvoľte stĺpec podľa názvu alebo kartu podľa titulu. Výber vyplní príslušné pole ID. UUID alebo výraz môžete do tohto poľa zadať aj priamo. Keď je Heym pripojený ako nástroj Agent, použite ikonu Agent vedľa ID, aby ho agent mohol dodať za behu.

## Rozsah prístupu

Výsledky sú obmedzené na **používateľa, ktorému beh patrí**, teda na toho istého používateľa, pre ktorého sa vyhodnocujú jeho prihlasovacie údaje a globálne premenné:

- **Workflow spustí niekto.** Beh spustený z plátna, cez API, pomocou exekučného tokenu, z Chatu alebo cez MCP číta s dosahom osoby, ktorá ho spustila. Spolupracovník, ktorý spustí zdieľaný workflow, vidí workflowy, ktoré môže otvoriť sám, nie tie, ktoré vlastní vlastník.
- **Workflow nespustí nikto.** Beh Cron, z portálu, platformovej udalosti, anonymného webhooku a iné spustené behy patria **vlastníkovi workflowu**, takže uzol číta s dosahom vlastníka.

Pre tohto používateľa je viditeľná množina tvorená:

- workflowmi, ktoré vlastní,
- workflowmi zdieľanými priamo s ním,
- workflowmi zdieľanými s tímom, do ktorého patrí,
- každým workflowom na inštancii, keď je [inštitúciovým administrátorom](../tabs/workflows-tab.md#instance-administration).

Ten istý workflow preto môže vrátiť rôzne výsledky podľa toho, kto ho spustí. Plánovaný report postavený na tomto uzle vráti pri každom behu Cron pohľad vlastníka, zatiaľ čo kolega, ktorý ho testuje z editora, vidí svoj vlastný.

> **Prístup na zápis sa vzťahuje na spúšťané behy.** Každý, kto má na workflow **Write**, môže pred uzol Heym umiestniť Cron alebo iný trigger. Takýto beh patrí vlastníkovi, takže číta s dosahom vlastníka a jeho výstup sa zapíše do histórie behov workflowu, ktorú môžu spolupracovníci otvoriť. **Read** dajte ľuďom, ktorí by nemali dosiahnuť na to, na čo dosiahnete vy, pozrite [Zdieľanie workflowov](../reference/workflow-organization.md#sharing-workflows). Ak chcete udržať údaje behov workflowu mimo každého uzla Heym, zapnite [Šifrovanie histórie behov](../reference/run-history-encryption.md): šifrované behy sa počítajú, ale nikdy sa nezobrazujú v zozname. Tajné hodnoty uchovávajte v prihlasovacích údajoch, nie ich vkladajte do polí uzla, pretože **Get Workflow** vráti konfiguráciu uzla tak, ako bola uložená.

Workflow, ku ktorému nemáte prístup, a workflow, ktorý neexistuje, produkujú rovnakú chybovú správu, takže uzol nemožno použiť na zisťovanie ID workflowov.

Operácie s boardmi používajú povolenia boardu. Používateľ behu môže čítať boardy, ktoré vlastní alebo ktoré sú s ním zdieľané priamo alebo prostredníctvom tímu. Stĺpce a karty dedia prístup od svojho nadradeného boardu.

**Send Chat Message** sa riadi rovnakým pravidlom: správa ide do Chatu osoby, ktorá workflow spustila, a pri behu Cron, z portálu, udalosti alebo inom spustenom behu do Chatu vlastníka workflowu. Spolupracovník, ktorý spustí zdieľaný workflow, píše do svojho vlastného Chatu so svojím vlastným predvoleným modelom, nikdy do vlastníkova. Keďže spolupracovník s právom **Write** môže pred uzol umiestniť trigger, môže prinútiť Chat vlastníka konať, vrátane vytvárania workflowov, rovnako ako spúšťané behy používajú prihlasovacie údaje vlastníka. **Read** zdieľajte s ľuďmi, ktorí by nemali.

## Operácie

### List Workflows

Vráti každý workflow, ku ktorému má používateľ behu prístup, najskôr naposledy aktualizované.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.workflows` | Pole súhrnov workflowov |
| `$nodeLabel.workflows[0].id` | UUID workflowu |
| `$nodeLabel.workflows[0].name` | Názov workflowu |
| `$nodeLabel.workflows[0].description` | Popis alebo `null` |
| `$nodeLabel.workflows[0].active` | Či je workflow aktívny |
| `$nodeLabel.workflows[0].folder_id` | UUID priečinka alebo `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO časová značka posledného uloženia |
| `$nodeLabel.workflows[0].node_count` | Koľko uzlov workflow obsahuje |
| `$nodeLabel.total` | Úplný dostupný počet **pred** uplatnením limitu |

`total` je zámerne neobmedzený počet, takže `$inventory.total` stále hlási skutočnú veľkosť, aj keď obmedzíte vrátené riadky. Vymazanie poľa **Limit** alebo jeho nastavenie na `0` vráti všetky workflowy — čo je predvolená hodnota.

### Get Workflow

Vráti identitu a štruktúru jedného workflowu.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identita workflowu |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadáta workflowu |
| `$nodeLabel.node_count` | Počet uzlov |
| `$nodeLabel.nodes` | Pole `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Pole `{ id, source, target, sourceHandle, targetHandle }` |

`data` je **úplná konfigurácia uzla** — každé pole tak, ako bolo uložené. To je to, čo umožňuje auditovanie: nemôžete skenovať workflow na API kľúč, ktorý niekto vložil do poľa, ak uzol odmietne pole zobraziť.

Toto neposkytuje žiadny prístup, ktorý používateľ behu už nemal. Uzol je obmedzený na workflowy, ktoré tento používateľ aj tak môže otvoriť v editore (pri spúšťanom behu vlastník), a uložené tajné hodnoty prihlasovacích údajov tu stále nie sú: dátové polia uzla obsahujú iba **ID** prihlasovacích údajov, zatiaľ čo samotné tajné hodnoty žijú zašifrované v tabuľke prihlasovacích údajov.

### Skenovanie na pevne zakódované tajné hodnoty

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Poskytnite agentovi `$detail.nodes` a požiadajte ho, aby označil akúkoľvek hodnotu v `data`, ktorá vyzerá ako živý kľúč alebo token. Polia, ktoré stoja za pozornosť, sú tie s voľným textom — `curl` na HTTP uzloch, `userMessage` a `systemInstruction` na uzloch LLM a Agent a telá Python nástrojov — pretože ID prihlasovacích údajov je neškodný UUID, ale vložený `sk-…` nie je.

### Získať históriu spustení

Vráti záznamy histórie spustení pre jeden workflow alebo pre každý workflow, ku ktorému máte prístup, keď zvolíte **All workflows**, od najnovšieho po najstarší.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.executions` | Pole záznamov histórie |
| `$nodeLabel.executions[0].id` | UUID spustenia |
| `$nodeLabel.executions[0].status` | `success`, `error` a podobne |
| `$nodeLabel.executions[0].started_at` | ISO časová značka |
| `$nodeLabel.executions[0].execution_time_ms` | Trvanie v reálnom čase |
| `$nodeLabel.executions[0].trigger_source` | Čo spustilo beh, napríklad `cron` alebo `heym_event` |
| `$nodeLabel.executions[0].recovered` | Či bol beh obnovený po páde |
| `$nodeLabel.executions[0].inputs` | Čo beh prijal – payload triggera alebo vstup volajúceho |
| `$nodeLabel.executions[0].outputs` | Výstup workflowu pre daný beh |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow, ku ktorému história patrí, alebo `null` pri **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Pri **All workflows** workflow, ku ktorému patrí každé spustenie |
| `$nodeLabel.total` | Celkový počet zodpovedajúcich spustení **pred** limitom |
| `$nodeLabel.by_status` | Počty podľa statusu, napríklad `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Začiatok okna alebo `null` pre celú históriu |
| `$nodeLabel.encrypted_skipped` | Spustenia vynechané z `executions`, pretože ich workflow [šifruje svoju históriu behov](../reference/run-history-encryption.md) |

Záznamy obsahujú `inputs` aj `outputs` – čo beh prijal a čo vrátil – ale nikdy `node_results`: sledovanie po jednotlivých uzloch je najväčší stĺpec v tabuľke a zatienilo by všetko nasledujúce. Ak potrebujete úplné sledovanie, získajte jedno spustenie prostredníctvom API.

`total` a `by_status` vždy opisujú **celú** zodpovedajúcu históriu, aj keď **Limit** obmedzuje vrátené záznamy — takže môžete získať päť najnovších behov a stále nahlásiť presný počet zlyhaní.

Nechajte **Since (days)** prázdne, aby zahŕňalo všetko, **Status filter** prázdny, aby zahŕňal všetky statusy, a **Limit** prázdny alebo `0`, aby vrátil každý záznam.

**All workflows** pokrýva rovnakú množinu ako [List Workflows](#list-workflows) a `total` a `by_status` potom počítajú behy v celej tejto množine. Odpovedá na otázky týkajúce sa celej inštancie v jedinom uzle, napríklad koľko behov zlyhalo za posledný deň, bez toho, aby ste najprv prechádzali zoznam workflowov.

### Čítanie boardov

| Operácia | Výsledok |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` a `columns` boardu v poradí boardu. Každý stĺpec má `id`, `board_id`, `name`, `position` a `color`. |
| **Get Board Column** (`getBoardColumn`) | Polia stĺpca, `ai_instructions` a `cards` v poradí stĺpca. Každá karta má `id`, `board_id`, `column_id`, `title`, `position`, `run_status` a `path`. Prázdny stĺpec vráti `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Polia karty plus `content`, `card_metadata`, `created_at` a `updated_at`. Objekt `fields` obsahuje `assignee_user_id`, `priority`, `due_date` a `labels`. |

Napríklad nastavte **Board ID** na `$input.board_id` na uzle s označením `board`. Na nasledujúcom uzle Heym s označením `column` nastavte **Column ID** na `$board.columns[0].id`. Ak má stĺpec karty, odovzdajte `$column.cards[0].id` do **Get Board Card by ID**. Vrátenú `path` použite so svojou adresou Heym na priame prepojenie na kartu.

Použite `$board.columns[0].name` pre názov stĺpca a `$column.cards[0].title` pre zobrazovaný názov karty.

### Send Chat Message

Odošle jednu správu do [Heym Chat](../tabs/chat-tab.md), teda tomu istému asistentovi ako karta Chat, MCP `heym_chat` a A2A. Môže odpovedať, používať svoje nástroje, spúšťať workflowy a vytvárať: ukladať, testovať a dokončovať workflowy a vytvárať zručnosti. Kolo používa **predvolený model Chatu** používateľa, ktorému beh patrí, takže uzol nemá pole modelu ani prihlasovacích údajov. Tento model vyberte na karte Chat; bez neho uzol zlyhá a oznámi to.

| Prepínač | Vypnuté (predvolené) | Zapnuté |
|--------|---------------|----|
| **Neukladať históriu chatu** | Kolo sa uloží ako konverzácia na karte Chat a zobrazí sa s ikonou workflowu | Kolo prebehne v dočasnej konverzácii, ktorá sa nikdy nezobrazí v zozname a po skončení kola sa vymaže |
| **Pokračovať v konverzácii** | Začne sa nová konverzácia | Správa sa zapíše do konverzácie v **ID konverzácie** |
| **Nečakať na odpoveď** | Uzol čaká na odpoveď | Uzol vráti výsledok hneď, ako je správa prijatá; kolo sa dokončí na pozadí |

**Neukladať históriu chatu** a **Pokračovať v konverzácii** nemôžu byť zapnuté súčasne: konverzácia, v ktorej sa pokračuje, sa ukladá.

Pri **Pokračovať v konverzácii** konverzácia, ktorá bola vymazaná, neexistuje alebo patrí niekomu inému, spôsobí zlyhanie uzla s `Conversation not found or not accessible`. Uzol nikdy namiesto toho nezačne novú konverzáciu. Konverzácia, ktorá stále prebieha, tiež spôsobí zlyhanie uzla. Pri **Nečakať na odpoveď** sa tieto kontroly vykonajú predtým, ako sa uzol vráti.

**Výstupy.** Kým uzol čaká na odpoveď a ukladá históriu chatu, má dva výstupy:

| Kolo sa skončí s | Výstup | `status` |
|--------------------|--------|----------|
| Odpoveďou | OUT | `completed` |
| Zastavením na karte Chat, kým uzol čaká | OUT | `canceled` |
| Doplňujúcou otázkou | QUESTION | `input_required` |
| Formulárom prihlasovacích údajov na vyplnenie | QUESTION | `auth_required` |

Výstup QUESTION nepozastavuje beh. Prepojte ho s uzlom, ktorý sa pýta osoby, napríklad Slack alebo e-mail, a odpovedzte v neskoršom behu pomocou **Pokračovať v konverzácii** a rovnakého `conversation_id`.

Pri **Nečakať na odpoveď** sa odpoveď nikdy nedostane do uzla a pri **Neukladať históriu chatu** sa konverzácia vymaže, takže na otázku by sa nedalo odpovedať neskôr. V oboch prípadoch má uzol iba OUT: bez čakania sa spustí so `status: "started"` a bez histórie s každým `status`, vrátane `input_required`. Zapnutie ktoréhokoľvek prepínača odstráni hrany, ktoré vychádzali z QUESTION.

| Výraz | Popis |
|------------|-------------|
| `$nodeLabel.conversation_id` | Konverzácia, do ktorej správa išla, alebo `null` bez histórie |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` alebo `started` |
| `$nodeLabel.reply` | Odpoveď asistenta |
| `$nodeLabel.questions` | Pri QUESTION doplňujúce otázky, ktoré položil, každá s `id`, `text` (samotná otázka) a `type`, plus `options`, keď ponúka možnosti; inak `[]` |
| `$nodeLabel.tool_names` | Nástroje, ktoré kolo použilo |
| `$nodeLabel.verified` | `true`, keď kolo uložilo workflow, ktorého posledný testovací beh prešiel |
| `$nodeLabel.workflow_links` | `{ name, url }` pre každý workflow, ktorý kolo uložilo |
| `$nodeLabel.eval_suite_links` | `{ name, url }` pre každú eval suite, ktorú kolo uložilo |
| `$nodeLabel.credential_form_urls` | Formuláre prihlasovacích údajov na otvorenie v Heyeme pri `auth_required` |

Bez čakania je výstupom iba `conversation_id` a `status: "started"`.

**Zastavenie a časové limity.** Zastavenie behu alebo dosiahnutie časového limitu workflowu, kým uzol čaká, tiež zastaví kolo chatu. Kolo spustené s **Nečakať na odpoveď** pokračuje aj po skončení workflowu. S uloženou históriou chatu ho zastavte na karte Chat, kde sa jeho konverzácia zobrazí. Ak je zapnuté aj **Neukladať históriu chatu**, konverzácia sa nikdy nezobrazí v zozname, takže kolo prebehne až do konca.

**Slučky.** Kolo chatu môže spustiť workflow, ktorý znova odošle správu do chatu. Každý takýto skok a každé volanie podworkflowu sa počíta do limitu 5; ďalšia správa zlyhá s `Max Heym Chat call depth exceeded`.

**Clustery.** Workflow s touto operáciou sa spúšťa na hlavnej inštancii.

## Príklad workflow

**Denný prehľad inštancií**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` s označením `inventory`
- **Loop** cez `$inventory.workflows`
- **Heym** `getExecutionHistory` s `heymWorkflowId` nastaveným na `id` položky cyklu, `heymSinceDays` na `1` a `heymLimit` na `5`
- **LLM** premení zozbierané behy a počty statusov na čitateľné zhrnutie

## Poznámky

- Nevyžaduje sa žiadny prihlasovací údaj; uzol číta tú istú databázu, na ktorej beží Heym. Send Chat Message používa predvolený model Chatu používateľa behu.
- **Limit** je rovnaké pole pre obe operácie zoznamu a v oboch znamená to isté: prázdne alebo `0` vráti všetko.
- Uzol prijíma bežný vstup a možno ho pripojiť k uzlu Agent ako nástroj, takže agent môže odpovedať na otázky o vašej inštancii Heym — alebo ju auditovať.
- Payloady `getWorkflow` rastú s workflowom: dlhé prompty a telá Python nástrojov cestujú vnútri `data`.
- Spárujte ho s [Heym Trigger](./heym-trigger-node.md), aby ste reagovali na zmeny workflowu tak, ako sa dejú, namiesto pravidelného dopytovania podľa plánu.

## Súvisiace

- [Heym Trigger](./heym-trigger-node.md) – Spustite workflow z udalostí platformy
- [Execute](./execute-node.md) – Spustite iný workflow namiesto jeho opisu
- [Loop](./loop-node.md) – Iterujte cez vrátený zoznam workflowov
