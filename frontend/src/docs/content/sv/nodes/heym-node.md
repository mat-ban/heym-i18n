# Heym

**Heym**-noden läser workflows, körningshistorik och [kanbantavlor](../tabs/board-tab.md) samt skickar meddelanden till [Heym Chat](../tabs/chat-tab.md). Använd den för att bygga instansöversikter, körningssammanställningar eller rapporter om kort på en tavla, eller för att lämna över en uppgift till Heym-assistenten från ett workflow.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Ingångar | 1 |
| Utgångar | 1, eller 2 (OUT och QUESTION) med Send Chat Message medan den väntar på svaret och sparar chatthistorik |
| Åtgärder | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Autentiseringsuppgift | Ingen krävs |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `heymOperation` | Select | Vilken läsning som ska utföras |
| `heymWorkflowId` | UUID | Målworkflow. Krävs för `getWorkflow` och `getExecutionHistory`. Sätt det till `all` på `getExecutionHistory` för att läsa varje workflow du kan nå. Uttryckskapabel. |
| `heymLimit` | String | Maximalt antal rader att returnera. **Lämna det tomt eller ange `0` för att returnera allt** – det är standard. Uttryckskapabel. |
| `heymStatus` | String | Valfritt statusfilter för `getExecutionHistory`. Uttryckskapabel. |
| `heymSinceDays` | String | Valfri tillbakablick i dagar för `getExecutionHistory`. Uttryckskapabel. |
| `heymBoardId` | UUID | **Board ID** för `getBoard`. Använd tavlans UUID från fliken Boards URL. |
| `heymBoardColumnId` | UUID | **Column ID** för `getBoardColumn`. Använd en kolumns UUID från `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** för `getBoardCardId`. Använd ett korts UUID från `getBoardColumn` eller sista segmentet i kortets URL. |
| `heymChatMessage` | String | **Message** för `sendChatMessage`. Krävs, upp till 20 000 tecken. Uttryckskapabel. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Av som standard. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Av som standard. Kan inte vara på tillsammans med **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** att fortsätta. Visas när **Continue a conversation** är på. Uttryckskapabel. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Av som standard. |

Workflowväljaren är en sökbar rullgardinsmeny som listar varje workflow du kan nå. För Get Execution History är dess första post **All workflows**.

Använd den sökbara väljaren för att välja en åtkomlig tavla efter namn. För en kolumn eller ett kort väljer du först dess tavla och sedan kolumnen efter namn eller kortet efter titel. Valet fyller i motsvarande ID-fält. Du kan också skriva ett UUID eller ett uttryck direkt i fältet. När Heym är ansluten som ett Agent-verktyg använder du Agent-ikonen bredvid ID:t så att agenten kan tillhandahålla det vid körning.

## Åtkomstomfång

Resultaten är begränsade till **användaren som körningen tillhör**, samma användare som dess autentiseringsuppgifter och globala variabler löses för:

- **Någon kör workflowet.** En körning som startas från canvasen, API:et, en execution token, Chat eller MCP läser med räckvidden hos personen som startade den. En medarbetare som kör ett delat workflow ser de workflows de själva kan öppna, inte ägarens.
- **Ingen kör det.** Cron, portal, platform event, anonym webhook och andra utlösta körningar tillhör **workflowets ägare**, så noden läser med ägarens räckvidd.

För den användaren är den synliga mängden:

- workflows de äger,
- workflows som delats med dem direkt,
- workflows som delats med ett team de tillhör,
- varje workflow på instansen när de är en [instansadministratör](../tabs/workflows-tab.md#instance-administration).

Samma workflow kan därför returnera olika resultat beroende på vem som kör den. En schemalagd rapport byggd på denna nod returnerar ägarens vy vid varje Cron-körning, medan en lagkamrat som testar den från redigeraren ser sin egen.

> **Skrivåtkomst når utlösta körningar.** Alla med **Write** på ett workflow kan sätta en Cron eller en annan trigger framför en Heym-nod. Den körningen tillhör ägaren, så den läser med ägarens räckvidd, och dess utdata hamnar i workflowets körningshistorik, som medarbetare kan öppna. Ge **Read** till personer som inte ska nå det du kan; se [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). För att hålla ett workflows körningsdata borta från varje Heym-nod slår du på [Encrypt run history](../reference/run-history-encryption.md): krypterade körningar räknas men listas aldrig. Förvara hemligheter i autentiseringsuppgifter i stället för att klistra in dem i nodfält, eftersom **Get Workflow** returnerar nodkonfigurationen som den sparades.

Ett workflow du inte kan nå och ett workflow som inte finns ger samma felmeddelande, så noden kan inte användas för att sondera efter workflow-id:n.

Tavleåtgärder använder tavlans behörigheter. Körningens användare kan läsa tavlor de äger eller som delats med dem direkt eller via ett team. Kolumner och kort ärver åtkomst från sin överordnade tavla.

**Send Chat Message** följer samma regel: meddelandet går till Chatten hos personen som körde workflowet, och till workflowägarens Chat vid en Cron-, portal-, event- eller annan utlöst körning. En medarbetare som kör ett delat workflow skriver till sin egen Chat med sin egen standardmodell, aldrig till ägarens. Eftersom en **Write**-medarbetare kan sätta en trigger framför noden kan de få ägarens Chat att agera, inklusive bygga workflows, på samma sätt som utlösta körningar använder ägarens autentiseringsuppgifter. Dela **Read** med personer som inte ska.

## Åtgärder

### List Workflows

Returnerar varje workflow som körningens användare kan nå, senast uppdaterade först.

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.workflows` | Array av workflowsammanfattningar |
| `$nodeLabel.workflows[0].id` | Workflow-UUID |
| `$nodeLabel.workflows[0].name` | Workflownamn |
| `$nodeLabel.workflows[0].description` | Beskrivning eller `null` |
| `$nodeLabel.workflows[0].active` | Om workflowet är aktivt |
| `$nodeLabel.workflows[0].folder_id` | Mapp-UUID eller `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO-tidsstämpel för senaste sparningen |
| `$nodeLabel.workflows[0].node_count` | Hur många noder workflowet innehåller |
| `$nodeLabel.total` | Fullt åtkomligt antal **före** tillämpad gräns |

`total` är medvetet det obegränsade antalet, så `$inventory.total` rapporterar fortfarande den verkliga storleken när du begränsar de returnerade raderna. Om du rensar **Limit** eller sätter det till `0` returneras varje workflow – vilket är standard.

### Get Workflow

Returnerar ett workflows identitet och form.

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflowets identitet |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflowets metadata |
| `$nodeLabel.node_count` | Antal noder |
| `$nodeLabel.nodes` | Array av `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array av `{ id, source, target, sourceHandle, targetHandle }` |

`data` är **hela nodkonfigurationen** – varje fält som det sparades. Det är det som gör granskning möjlig: du kan inte skanna ett workflow efter en API-nyckel som någon klistrat in i ett fält om noden vägrar visa fältet.

Detta ger ingen räckvidd som körningens användare inte redan hade. Noden är begränsad till workflows som användaren ändå kan öppna i redigeraren (ägaren, vid en utlöst körning), och lagrade hemligheter i autentiseringsuppgifter finns fortfarande inte här: noddata innehåller endast autentiseringsuppgifternas **id:n**, medan hemligheterna själva ligger krypterade i autentiseringsuppgiftstabellen.

### Sökning efter hårdkodade hemligheter

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Ge agenten `$detail.nodes` och be den flagga varje `data`-värde som ser ut som en levande nyckel eller token. Fält värda att bevaka är de fritextfält – `curl` på HTTP-noder, `userMessage` och `systemInstruction` på LLM- och Agent-noder samt Python-verktygskroppar – eftersom ett credential-id är ett ofarligt UUID, men en inklistrad `sk-…` är det inte.

### Get Execution History

Returnerar körningshistorikposter för ett workflow, eller för varje workflow du kan nå när du väljer **All workflows**, nyast först.

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.executions` | Array av historikposter |
| `$nodeLabel.executions[0].id` | Körnings-UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` och så vidare |
| `$nodeLabel.executions[0].started_at` | ISO-tidsstämpel |
| `$nodeLabel.executions[0].execution_time_ms` | Väggklockans varaktighet |
| `$nodeLabel.executions[0].trigger_source` | Vad som startade körningen, till exempel `cron` eller `heym_event` |
| `$nodeLabel.executions[0].recovered` | Om körningen återställdes efter en krasch |
| `$nodeLabel.executions[0].inputs` | Vad körningen tog emot – triggerns payload eller anroparens indata |
| `$nodeLabel.executions[0].outputs` | Workflowets utdata för den körningen |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflowet som historiken tillhör, eller `null` med **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Med **All workflows**, workflowet som varje körning tillhör |
| `$nodeLabel.total` | Totalt antal matchande körningar **före** gränsen |
| `$nodeLabel.by_status` | Antal nycklade efter status, till exempel `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Fönstrets början, eller `null` för hela historiken |
| `$nodeLabel.encrypted_skipped` | Körningar som uteslutits från `executions` eftersom deras workflow [krypterar sin körningshistorik](../reference/run-history-encryption.md) |

Poster innehåller både `inputs` och `outputs` – vad körningen tog emot och vad den svarade – men aldrig `node_results`: spåret per nod är tabellens största kolumn och skulle förminska allt nedströms. Hämta en enskild körning via API:et när du behöver hela spåret.

`total` och `by_status` beskriver alltid den **hela** matchande historiken, även när **Limit** begränsar de returnerade posterna – så du kan hämta de fem senaste körningarna och ändå rapportera ett korrekt antal misslyckanden.

Lämna **Since (days)** tomt för att täcka allt, **Status filter** tomt för att inkludera varje status och **Limit** tomt eller `0` för att returnera varje post.

**All workflows** täcker samma mängd som [List Workflows](#list-workflows), och `total` och `by_status` räknar då körningar över hela den. Det besvarar instansövergripande frågor i en enda nod, till exempel hur många körningar som misslyckades det senaste dygnet, utan att först loopa över workflowlistan.

### Board-läsningar

| Åtgärd | Resultat |
|-----------|--------|
| **Get Board** (`getBoard`) | Tavlans `id`, `name`, `description`, `auto_advance` och `columns` i tavlans ordning. Varje kolumn har `id`, `board_id`, `name`, `position` och `color`. |
| **Get Board Column** (`getBoardColumn`) | Kolumnens fält, `ai_instructions` och `cards` i kolumnordning. Varje kort har `id`, `board_id`, `column_id`, `title`, `position`, `run_status` och `path`. En tom kolumn returnerar `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kortets fält plus `content`, `card_metadata`, `created_at` och `updated_at`. Objektet `fields` innehåller `assignee_user_id`, `priority`, `due_date` och `labels`. |

Till exempel: sätt **Board ID** till `$input.board_id` på en nod med etiketten `board`. På nästa Heym-nod, med etiketten `column`, sätter du **Column ID** till `$board.columns[0].id`. Om kolumnen har kort skickar du `$column.cards[0].id` till **Get Board Card by ID**. Använd den returnerade `path` med din Heym-adress för att länka direkt till kortet.

Använd `$board.columns[0].name` för kolumnnamnet och `$column.cards[0].title` för kortets visningsnamn.

### Send Chat Message

Skickar ett meddelande till [Heym Chat](../tabs/chat-tab.md), samma assistent som Chat-fliken, MCP `heym_chat` och A2A. Den kan svara, använda sina verktyg, köra workflows och bygga: spara, testa och slutföra workflows samt skapa skills. Turen använder **Chat default model** för användaren som körningen tillhör, så noden har inget modell- eller autentiseringsuppgiftsfält. Välj den modellen i Chat-fliken; utan en misslyckas noden och säger det.

| Omkopplare | Av (standard) | På |
|--------|---------------|----|
| **Don't save chat history** | Turen sparas som en konversation i Chat-fliken, visad med en workflow-ikon | Turen körs i en tillfällig konversation som aldrig listas och raderas när turen slutar |
| **Continue a conversation** | En ny konversation startas | Meddelandet skrivs in i konversationen i **Conversation ID** |
| **Don't wait for the reply** | Noden väntar på svaret | Noden returnerar så snart meddelandet accepterats; turen slutförs i bakgrunden |

**Don't save chat history** och **Continue a conversation** kan inte båda vara på: en konversation som fortsätts sparas.

Med **Continue a conversation** misslyckas noden med `Conversation not found or not accessible` om en konversation raderades, inte finns eller tillhör någon annan. Noden startar aldrig en ny konversation i stället. En konversation som fortfarande körs får också noden att misslyckas. Med **Don't wait for the reply** sker dessa kontroller fortfarande innan noden returnerar.

**Utdata.** Medan noden väntar på svaret och sparar chatthistorik har den två utgångar:

| Turen slutar med | Utgång | `status` |
|--------------------|--------|----------|
| Ett svar | OUT | `completed` |
| Stopp i Chat-fliken medan noden väntar | OUT | `canceled` |
| En förtydligande fråga | QUESTION | `input_required` |
| Ett autentiseringsformulär att fylla i | QUESTION | `auth_required` |

QUESTION-utgången pausar inte körningen. Anslut den till en nod som frågar en person, till exempel Slack eller e-post, och svara i en senare körning med **Continue a conversation** och samma `conversation_id`.

Med **Don't wait for the reply** når svaret aldrig noden, och med **Don't save chat history** raderas konversationen, så en fråga kunde inte besvaras senare. I båda fallen har noden endast OUT: den utlöses med `status: "started"` utan att vänta, och med varje `status`, `input_required` inkluderat, utan historik. Att slå på någon av omkopplarna tar bort kanterna som lämnade QUESTION.

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.conversation_id` | Konversationen som meddelandet gick till, eller `null` utan historik |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` eller `started` |
| `$nodeLabel.reply` | Assistentens svar |
| `$nodeLabel.questions` | På QUESTION de förtydligande frågor den ställde, var och en med `id`, `text` (själva frågan) och `type`, plus `options` när den erbjuder val; annars `[]` |
| `$nodeLabel.tool_names` | Verktygen som turen använde |
| `$nodeLabel.verified` | `true` när turen sparade ett workflow vars senaste testkörning gick igenom |
| `$nodeLabel.workflow_links` | `{ name, url }` för varje workflow som turen sparade |
| `$nodeLabel.eval_suite_links` | `{ name, url }` för varje evalsvit som turen sparade |
| `$nodeLabel.credential_form_urls` | Autentiseringsformulär att öppna i Heym, vid `auth_required` |

Utan väntan är utdata bara `conversation_id` och `status: "started"`.

**Stopp och tidsgränser.** Att stoppa körningen, eller nå workflowets tidsgräns, medan noden väntar stoppar också chatturen. En tur som startats med **Don't wait for the reply** fortsätter efter att workflowet slutar. Med chatthistorik sparad stoppar du den från Chat-fliken, där dess konversation visas. Om **Don't save chat history** också är på listas konversationen aldrig, så turen körs till sitt slut.

**Loopar.** En chattur kan köra ett workflow som skickar ett chattmeddelande igen. Varje sådant hopp, och varje anrop till ett underworkflow, räknas mot en gräns på 5; nästa meddelande misslyckas med `Max Heym Chat call depth exceeded`.

**Clusters.** Ett workflow med denna åtgärd körs på huvudinstansen.

## Exempelworkflow

**Daglig instanssammanställning**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` med etiketten `inventory`
- **Loop** över `$inventory.workflows`
- **Heym** `getExecutionHistory` med `heymWorkflowId` satt till loopobjektets `id`, `heymSinceDays` på `1` och `heymLimit` på `5`
- **LLM** förvandlar de insamlade körningarna och statusantalen till en läsbar sammanfattning

## Anteckningar

- Ingen autentiseringsuppgift behövs; noden läser samma databas som Heym körs på. Send Chat Message använder körningsanvändarens Chat default model.
- **Limit** är samma fält för båda liståtgärderna och betyder samma sak i båda: tomt eller `0` returnerar allt.
- Noden tar en normal ingång och kan bifogas en Agent-nod som ett verktyg, så en agent kan svara på frågor om din Heym-instans – eller granska den.
- `getWorkflow`-payloads växer med workflowet: långa prompts och Python-verktygskroppar färdas alla inuti `data`.
- Para den med [Heym Trigger](./heym-trigger-node.md) för att reagera på workflowändringar när de händer i stället för att polla enligt schema.

## Relaterat

- [Heym Trigger](./heym-trigger-node.md) – Starta ett workflow från plattformshändelser
- [Execute](./execute-node.md) – Kör ett annat workflow i stället för att beskriva det
- [Loop](./loop-node.md) – Iterera över den returnerade workflowlistan
