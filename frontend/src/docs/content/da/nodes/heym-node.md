# Heym

**Heym**-noden læser workflows, kørselshistorik og [kanbanboards](../tabs/board-tab.md) og sender meddelelser til [Heym Chat](../tabs/chat-tab.md). Brug den til at bygge instansoversigter, kørselssammendrag eller rapporter om kort på en board, eller til at overdrage en opgave til Heym-assistenten fra et workflow.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 eller 2 (OUT og QUESTION) med Send Chat Message, mens den venter på svaret og gemmer chat-historik |
| Handlinger | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Legitimationsoplysning | Ingen påkrævet |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `heymOperation` | Select | Hvilken læsning der skal udføres |
| `heymWorkflowId` | UUID | Målworkflow. Påkrævet for `getWorkflow` og `getExecutionHistory`. Sæt den til `all` på `getExecutionHistory` for at læse alle workflows, du kan nå. Udtryksdygtig. |
| `heymLimit` | String | Maksimalt antal rækker at returnere. **Lad den stå tom eller indtast `0` for at returnere alt** – det er standarden. Udtryksdygtig. |
| `heymStatus` | String | Valgfrit statusfilter for `getExecutionHistory`. Udtryksdygtig. |
| `heymSinceDays` | String | Valgfrit tilbageblik i dage for `getExecutionHistory`. Udtryksdygtig. |
| `heymBoardId` | UUID | **Board ID** for `getBoard`. Brug boardets UUID fra URL'en for Board-fanen. |
| `heymBoardColumnId` | UUID | **Column ID** for `getBoardColumn`. Brug en kolonnes UUID fra `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** for `getBoardCardId`. Brug et korts UUID fra `getBoardColumn` eller det sidste segment af kortets URL. |
| `heymChatMessage` | String | **Message** for `sendChatMessage`. Påkrævet, op til 20.000 tegn. Udtryksdygtig. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Slået fra som standard. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Slået fra som standard. Kan ikke være slået til sammen med **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID**, der skal fortsættes. Vises, når **Continue a conversation** er slået til. Udtryksdygtig. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Slået fra som standard. |

Workflowvælgeren er en søgbar rullemenu, der viser alle workflows, du kan nå. For Get Execution History er dens første element **All workflows**.

Brug den søgbare vælger til at vælge en tilgængelig board ved navn. For en kolonne eller et kort vælges først dens board, og derefter vælges kolonnen ved navn eller kortet ved titel. Valget udfylder det tilsvarende ID-felt. Du kan også indtaste et UUID eller et udtryk direkte i feltet. Når Heym er forbundet som et Agent-værktøj, brug Agent-ikonet ved siden af ID'et, så agenten kan levere det ved kørsel.

## Adgangsomfang

Resultaterne er begrænset til **den bruger, som kørslen tilhører**, den samme bruger, som dens legitimationsoplysninger og globale variabler opløses for:

- **Nogen kører workflowet.** En kørsel startet fra canvas, API'et, et execution token, Chat eller MCP læser med rækkevidden af den person, der startede den. En samarbejdspartner, der kører et delt workflow, ser de workflows, de selv kan åbne, ikke ejerens.
- **Ingen kører det.** Cron, portal, platform event, anonym webhook og andre udløste kørsler tilhører **workflowets ejer**, så noden læser med ejerens rækkevidde.

For den bruger er det synlige sæt:

- workflows, de ejer,
- workflows, der er delt med dem direkte,
- workflows, der er delt med et team, de tilhører,
- alle workflows på instansen, når de er [instansadministrator](../tabs/workflows-tab.md#instance-administration).

Det samme workflow kan derfor returnere forskellige resultater afhængigt af, hvem der kører det. En planlagt rapport bygget på denne node returnerer ejerens visning ved hver Cron-kørsel, mens en kollega, der tester den fra editoren, ser sin egen.

> **Skriveadgang når udløste kørsler.** Alle med **Write** på et workflow kan sætte en Cron eller en anden trigger foran en Heym-node. Den kørsel tilhører ejeren, så den læser med ejerens rækkevidde, og dens output lander i workflowets kørselshistorik, som samarbejdspartnere kan åbne. Giv **Read** til personer, der ikke bør nå det, du kan; se [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). For at holde et workflows kørselsdata ude af enhver Heym-node slår du [Encrypt run history](../reference/run-history-encryption.md) til: krypterede kørsler tælles, men listes aldrig. Opbevar hemmeligheder i legitimationsoplysninger i stedet for at indsætte dem i nodefelter, fordi **Get Workflow** returnerer nodekonfigurationen, som den blev gemt.

Et workflow, du ikke kan nå, og et workflow, der ikke findes, giver den samme fejlmeddelelse, så noden kan ikke bruges til at sondere efter workflow-id'er.

Board-handlinger bruger boardtilladelser. Kørselens bruger kan læse boards, de ejer, eller som er delt med dem direkte eller via et team. Kolonner og kort arver adgang fra deres overordnede board.

**Send Chat Message** følger samme regel: meddelelsen går til Chatten hos den person, der kørte workflowet, og til workflowejerens Chat ved en Cron-, portal-, event- eller anden udløst kørsel. En samarbejdspartner, der kører et delt workflow, skriver til deres egen Chat med deres egen standardmodel, aldrig til ejerens. Fordi en **Write**-samarbejdspartner kan sætte en trigger foran noden, kan de få ejerens Chat til at handle, inklusive at bygge workflows, på samme måde som udløste kørsler bruger ejerens legitimationsoplysninger. Del **Read** med personer, der ikke bør.

## Handlinger

### List Workflows

Returnerer alle workflows, som kørslens bruger kan nå, senest opdaterede først.

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.workflows` | Array af workflowsammendrag |
| `$nodeLabel.workflows[0].id` | Workflow-UUID |
| `$nodeLabel.workflows[0].name` | Workflownavn |
| `$nodeLabel.workflows[0].description` | Beskrivelse eller `null` |
| `$nodeLabel.workflows[0].active` | Om workflowet er aktivt |
| `$nodeLabel.workflows[0].folder_id` | Mappe-UUID eller `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO-tidsstempel for den seneste gemning |
| `$nodeLabel.workflows[0].node_count` | Hvor mange noder workflowet indeholder |
| `$nodeLabel.total` | Fuld tilgængelig optælling **før** grænsen anvendes |

`total` er bevidst den ubegrænsede optælling, så `$inventory.total` stadig rapporterer den reelle størrelse, når du begrænser de returnerede rækker. Hvis du rydder **Limit** eller sætter det til `0`, returneres alle workflows – hvilket er standarden.

### Get Workflow

Returnerer et workflows identitet og form.

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflowets identitet |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflowets metadata |
| `$nodeLabel.node_count` | Antal noder |
| `$nodeLabel.nodes` | Array af `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array af `{ id, source, target, sourceHandle, targetHandle }` |

`data` er **den fulde nodekonfiguration** – hvert felt, som det blev gemt. Det er det, der gør revision mulig: du kan ikke scanne et workflow for en API-nøgle, som nogen har indsat i et felt, hvis noden nægter at vise feltet.

Dette giver ingen rækkevidde, som kørslens bruger ikke allerede havde. Noden er begrænset til workflows, som brugeren alligevel kan åbne i editoren (ejeren, ved en udløst kørsel), og gemte hemmeligheder i legitimationsoplysninger er stadig ikke her: nodedata indeholder kun legitimationsoplysningernes **id'er**, mens hemmelighederne selv ligger krypteret i tabellen over legitimationsoplysninger.

### Søgning efter hårdkodede hemmeligheder

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Giv agenten `$detail.nodes`, og bed den markere enhver `data`-værdi, der ligner en levende nøgle eller token. Felter, der er værd at holde øje med, er de fritekstfelter – `curl` på HTTP-noder, `userMessage` og `systemInstruction` på LLM- og Agent-noder samt Python-værktøjslegemer – fordi et credential-id er et harmløst UUID, men et indsat `sk-…` er det ikke.

### Get Execution History

Returnerer kørselshistorikposter for et workflow, eller for alle workflows, du kan nå, når du vælger **All workflows**, nyeste først.

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.executions` | Array af historikposter |
| `$nodeLabel.executions[0].id` | Kørsels-UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` og så videre |
| `$nodeLabel.executions[0].started_at` | ISO-tidsstempel |
| `$nodeLabel.executions[0].execution_time_ms` | Varighed i vægur-tid |
| `$nodeLabel.executions[0].trigger_source` | Hvad startede kørslen, for eksempel `cron` eller `heym_event` |
| `$nodeLabel.executions[0].recovered` | Om kørslen blev gendannet efter et nedbrud |
| `$nodeLabel.executions[0].inputs` | Hvad kørslen modtog – triggerens payload eller kalderens input |
| `$nodeLabel.executions[0].outputs` | Workflowets output for den kørsel |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflowet, som historikken tilhører, eller `null` med **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Med **All workflows**, det workflow som hver kørsel tilhører |
| `$nodeLabel.total` | Samlet antal matchende kørsler **før** grænsen |
| `$nodeLabel.by_status` | Optællinger nøglet efter status, for eksempel `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Starten af vinduet, eller `null` for hele historikken |
| `$nodeLabel.encrypted_skipped` | Kørsler udeladt af `executions`, fordi deres workflow [krypterer sin kørselshistorik](../reference/run-history-encryption.md) |

Poster indeholder både `inputs` og `outputs` – hvad kørslen modtog, og hvad den svarede – men aldrig `node_results`: sporet pr. node er tabellens største kolonne og ville overskygge alt nedstrøms. Hent en enkelt kørsel via API'et, når du har brug for hele sporet.

`total` og `by_status` beskriver altid den **hele** matchende historik, også når **Limit** begrænser de returnerede poster – så du kan hente de fem seneste kørsler og stadig rapportere et præcist antal fejl.

Lad **Since (days)** stå tom for at dække alt, **Status filter** tom for at inkludere enhver status, og **Limit** tom eller `0` for at returnere hver post.

**All workflows** dækker samme sæt som [List Workflows](#list-workflows), og `total` og `by_status` tæller så kørsler over hele det. Det besvarer instansdækkende spørgsmål i en enkelt node, for eksempel hvor mange kørsler der fejlede det seneste døgn, uden først at loope over workflowlisten.

### Board-læsninger

| Handling | Resultat |
|-----------|--------|
| **Get Board** (`getBoard`) | Boardets `id`, `name`, `description`, `auto_advance` og `columns` i boardets rækkefølge. Hver kolonne har `id`, `board_id`, `name`, `position` og `color`. |
| **Get Board Column** (`getBoardColumn`) | Kolonnens felter, `ai_instructions` og `cards` i kolonnerækkefølge. Hvert kort har `id`, `board_id`, `column_id`, `title`, `position`, `run_status` og `path`. En tom kolonne returnerer `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Kortets felter plus `content`, `card_metadata`, `created_at` og `updated_at`. Objektet `fields` indeholder `assignee_user_id`, `priority`, `due_date` og `labels`. |

For eksempel: sæt **Board ID** til `$input.board_id` på en node med etiketten `board`. På den næste Heym-node, med etiketten `column`, sætter du **Column ID** til `$board.columns[0].id`. Hvis kolonnen har kort, sendes `$column.cards[0].id` til **Get Board Card by ID**. Brug den returnerede `path` med din Heym-adresse til at linke direkte til kortet.

Brug `$board.columns[0].name` til kolonnenavnet og `$column.cards[0].title` til kortets visningsnavn.

### Send Chat Message

Sender én meddelelse til [Heym Chat](../tabs/chat-tab.md), den samme assistent som Chat-fanen, MCP `heym_chat` og A2A. Den kan svare, bruge sine værktøjer, køre workflows og bygge: gemme, teste og færdiggøre workflows samt oprette skills. Turen bruger **Chat default model** for den bruger, kørslen tilhører, så noden har intet model- eller legitimationsfelt. Vælg den model i Chat-fanen; uden den fejler noden og siger det.

| Omskifter | Fra (standard) | Til |
|--------|---------------|----|
| **Don't save chat history** | Turen gemmes som en samtale i Chat-fanen, vist med et workflow-ikon | Turen kører i en midlertidig samtale, der aldrig listes, og som slettes, når turen slutter |
| **Continue a conversation** | En ny samtale starter | Meddelelsen skrives ind i samtalen i **Conversation ID** |
| **Don't wait for the reply** | Noden venter på svaret | Noden vender tilbage, så snart meddelelsen er accepteret; turen færdiggøres i baggrunden |

**Don't save chat history** og **Continue a conversation** kan ikke begge være slået til: en samtale, der fortsættes, gemmes.

Med **Continue a conversation** fejler noden med `Conversation not found or not accessible`, hvis en samtale blev slettet, ikke findes eller tilhører en anden. Noden starter aldrig en ny samtale i stedet. En samtale, der stadig kører, får også noden til at fejle. Med **Don't wait for the reply** sker disse kontroller stadig, før noden vender tilbage.

**Outputs.** Mens noden venter på svaret og gemmer chat-historik, har den to outputs:

| Turen slutter med | Output | `status` |
|--------------------|--------|----------|
| Et svar | OUT | `completed` |
| Stop i Chat-fanen, mens noden venter | OUT | `canceled` |
| Et afklarende spørgsmål | QUESTION | `input_required` |
| En legitimationsformular, der skal udfyldes | QUESTION | `auth_required` |

QUESTION-outputtet pauser ikke kørslen. Forbind det til en node, der spørger en person, for eksempel Slack eller e-mail, og svar i en senere kørsel med **Continue a conversation** og samme `conversation_id`.

Med **Don't wait for the reply** når svaret aldrig noden, og med **Don't save chat history** slettes samtalen, så et spørgsmål ikke kunne besvares senere. I begge tilfælde har noden kun OUT: den udløses med `status: "started"` uden at vente, og med enhver `status`, `input_required` inkluderet, uden historik. Hvis en af omskifterne slås til, fjernes kanterne, der forlod QUESTION.

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.conversation_id` | Samtalen, som meddelelsen gik til, eller `null` uden historik |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` eller `started` |
| `$nodeLabel.reply` | Assistentens svar |
| `$nodeLabel.questions` | På QUESTION de afklarende spørgsmål, den stillede, hvert med `id`, `text` (selve spørgsmålet) og `type`, plus `options`, når den tilbyder valgmuligheder; ellers `[]` |
| `$nodeLabel.tool_names` | De værktøjer, turen brugte |
| `$nodeLabel.verified` | `true`, når turen gemte et workflow, hvis seneste testkørsel bestod |
| `$nodeLabel.workflow_links` | `{ name, url }` for hvert workflow, turen gemte |
| `$nodeLabel.eval_suite_links` | `{ name, url }` for hver eval-suite, turen gemte |
| `$nodeLabel.credential_form_urls` | Legitimationsformularer, der skal åbnes i Heym, ved `auth_required` |

Uden ventetid er outputtet kun `conversation_id` og `status: "started"`.

**Stop og timeouts.** Hvis kørslen stoppes, eller workflowets timeout nås, mens noden venter, stopper chatturen også. En tur startet med **Don't wait for the reply** fortsætter, efter workflowet slutter. Med gemt chat-historik stoppes den fra Chat-fanen, hvor dens samtale vises. Hvis **Don't save chat history** også er slået til, listes samtalen aldrig, så turen kører til sin afslutning.

**Loops.** En chattur kan køre et workflow, der sender en chatmeddelelse igen. Hvert sådant hop, og hvert underworkflow-kald, tæller mod en grænse på 5; den næste meddelelse fejler med `Max Heym Chat call depth exceeded`.

**Clusters.** Et workflow med denne handling kører på hovedinstansen.

## Eksempelworkflow

**Dagligt instanssammendrag**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` med etiketten `inventory`
- **Loop** over `$inventory.workflows`
- **Heym** `getExecutionHistory` med `heymWorkflowId` sat til loopelementets `id`, `heymSinceDays` sat til `1` og `heymLimit` sat til `5`
- **LLM** omdanner de indsamlede kørsler og statusoptællinger til et læsbart sammendrag

## Noter

- Ingen legitimationsoplysning er nødvendig; noden læser den samme database, som Heym kører på. Send Chat Message bruger kørselsbrugerens Chat default model.
- **Limit** er det samme felt for begge listehandlinger og betyder det samme i begge: tom eller `0` returnerer alt.
- Noden tager et normalt input og kan vedhæftes en Agent-node som et værktøj, så en agent kan svare på spørgsmål om din Heym-instans – eller revidere den.
- `getWorkflow`-payloads vokser med workflowet: lange prompts og Python-værktøjslegemer rejser alle inde i `data`.
- Kombiner den med [Heym Trigger](./heym-trigger-node.md) for at reagere på workflowændringer, når de sker, i stedet for at polle efter en tidsplan.

## Relateret

- [Heym Trigger](./heym-trigger-node.md) – Start et workflow fra platformshændelser
- [Execute](./execute-node.md) – Kør et andet workflow i stedet for at beskrive det
- [Loop](./loop-node.md) – Iterer over den returnerede workflowliste
