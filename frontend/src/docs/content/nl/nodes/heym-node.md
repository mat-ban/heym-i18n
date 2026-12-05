# Heym

De **Heym**-node leest workflows, uitvoeringsgeschiedenis en [kanbanboards](../tabs/board-tab.md), en verstuurt berichten naar [Heym Chat](../tabs/chat-tab.md). Gebruik deze node om instance-inventarissen, uitvoeringssamenvattingen of rapporten over kaarten op een board te bouwen, of om een taak vanuit een workflow aan de Heym-assistent over te dragen.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | 1, of 2 (OUT en QUESTION) met Send Chat Message terwijl de node op het antwoord wacht en de chatgeschiedenis opslaat |
| Bewerkingen | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Referentie | Geen vereist |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `heymOperation` | Select | Welke leesbewerking moet worden uitgevoerd |
| `heymWorkflowId` | UUID | Doelworkflow. Vereist voor `getWorkflow` en `getExecutionHistory`. Stel dit in op `all` bij `getExecutionHistory` om elke workflow te lezen die u kunt bereiken. Ondersteunt expressies. |
| `heymLimit` | String | Maximaal aantal terug te geven rijen. **Laat dit leeg of voer `0` in om alles terug te geven** — dat is de standaardwaarde. Ondersteunt expressies. |
| `heymStatus` | String | Optionele statusfilter voor `getExecutionHistory`. Ondersteunt expressies. |
| `heymSinceDays` | String | Optionele terugkijkperiode in dagen voor `getExecutionHistory`. Ondersteunt expressies. |
| `heymBoardId` | UUID | **Board ID** voor `getBoard`. Gebruik de board-UUID uit de URL van het tabblad Board. |
| `heymBoardColumnId` | UUID | **Column ID** voor `getBoardColumn`. Gebruik een kolom-UUID uit `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** voor `getBoardCardId`. Gebruik een kaart-UUID uit `getBoardColumn` of het laatste segment van de kaart-URL. |
| `heymChatMessage` | String | **Message** voor `sendChatMessage`. Vereist, maximaal 20.000 tekens. Ondersteunt expressies. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Standaard uit. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Standaard uit. Kan niet samen met **Don't save chat history** aan staan. |
| `heymChatConversationId` | UUID | **Conversation ID** om voort te zetten. Wordt getoond wanneer **Continue a conversation** aan staat. Ondersteunt expressies. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Standaard uit. |

De workflow-kiezer is een doorzoekbare dropdown met elke workflow die u kunt bereiken. Bij Get Execution History is het eerste item **All workflows**.

Gebruik de doorzoekbare kiezer om een toegankelijk board op naam te selecteren. Selecteer voor een kolom of kaart eerst het board en kies vervolgens de kolom op naam of de kaart op titel. De selectie vult het bijbehorende ID-veld in. U kunt ook rechtstreeks een UUID of een expressie in dat veld typen. Wanneer Heym als Agent-tool is gekoppeld, gebruikt u het Agent-pictogram naast het ID om de agent deze tijdens de uitvoering te laten aanleveren.

## Toegangsbereik

Resultaten zijn beperkt tot **de gebruiker aan wie de uitvoering toebehoort**, dezelfde gebruiker voor wie de referenties en globale variabelen van de uitvoering worden geresolveerd:

- **Iemand voert de workflow uit.** Een uitvoering die vanaf het canvas, de API, een uitvoeringstoken, Chat of MCP is gestart, leest met het bereik van de persoon die deze heeft gestart. Een medewerker die een gedeelde workflow uitvoert, ziet de workflows die hij zelf kan openen, niet die van de eigenaar.
- **Niemand voert deze uit.** Door Cron, portaal, platformgebeurtenis, anonieme webhook en andere getriggerde uitvoeringen behoren toe aan de **workflow-eigenaar**, dus leest de node met het bereik van de eigenaar.

Voor die gebruiker bestaat de zichtbare set uit:

- workflows die hij bezit,
- workflows die rechtstreeks met hem zijn gedeeld,
- workflows die zijn gedeeld met een team waartoe hij behoort,
- elke workflow op de instance wanneer hij een [instance-beheerder](../tabs/workflows-tab.md#instance-administration) is.

Dezelfde workflow kan dus verschillende resultaten opleveren, afhankelijk van wie deze uitvoert. Een gepland rapport op basis van deze node retourneert bij elke Cron-uitvoering de weergave van de eigenaar, terwijl een teamgenoot die het vanuit de editor test de eigen weergave ziet.

> **Schrijftoegang reikt tot getriggerde uitvoeringen.** Iedereen met **Write** op een workflow kan een Cron of een andere trigger voor een Heym-node plaatsen. Die uitvoering behoort toe aan de eigenaar, leest dus met het bereik van de eigenaar, en de uitvoer ervan belandt in de uitvoeringsgeschiedenis van de workflow, die medewerkers kunnen openen. Geef **Read** aan mensen die niet mogen bereiken wat u kunt bereiken, zie [Workflows delen](../reference/workflow-organization.md#sharing-workflows). Om de uitvoeringsgegevens van een workflow uit elke Heym-node te houden, schakelt u [Uitvoeringsgeschiedenis versleutelen](../reference/run-history-encryption.md) in: versleutelde uitvoeringen worden geteld maar nooit vermeld. Bewaar geheimen in referenties in plaats van ze in nodevelden te plakken, want **Get Workflow** retourneert de node-configuratie zoals deze is opgeslagen.

Een workflow die u niet kunt bereiken en een workflow die niet bestaat, produceren dezelfde foutmelding, zodat de node niet kan worden gebruikt om workflow-id's te sonderen.

Boardbewerkingen gebruiken boardmachtigingen. De gebruiker van de uitvoering kan boards lezen die hij bezit of die rechtstreeks of via een team met hem zijn gedeeld. Kolommen en kaarten erven toegang van hun bovenliggende board.

**Send Chat Message** volgt dezelfde regel: het bericht gaat naar de Chat van de persoon die de workflow heeft uitgevoerd, en bij een Cron-, portaal-, gebeurtenis- of andere getriggerde uitvoering naar de Chat van de workflow-eigenaar. Een medewerker die een gedeelde workflow uitvoert, schrijft naar zijn eigen Chat met zijn eigen standaardmodel, nooit naar die van de eigenaar. Omdat een medewerker met **Write** een trigger voor de node kan plaatsen, kan hij de Chat van de eigenaar laten handelen, inclusief het bouwen van workflows, net zoals getriggerde uitvoeringen de referenties van de eigenaar gebruiken. Deel **Read** met mensen die dat niet zouden moeten kunnen.

## Bewerkingen

### Workflows weergeven

Retourneert elke workflow die de gebruiker van de uitvoering kan bereiken, met de meest recent bijgewerkte eerst.

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.workflows` | Array van workflowsamenvattingen |
| `$nodeLabel.workflows[0].id` | Workflow-UUID |
| `$nodeLabel.workflows[0].name` | Workflownaam |
| `$nodeLabel.workflows[0].description` | Beschrijving, of `null` |
| `$nodeLabel.workflows[0].active` | Of de workflow actief is |
| `$nodeLabel.workflows[0].folder_id` | Map-UUID, of `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO-tijdstempel van de laatste opslag |
| `$nodeLabel.workflows[0].node_count` | Hoeveel nodes de workflow bevat |
| `$nodeLabel.total` | Volledige toegankelijke telling **voordat** de limiet wordt toegepast |

`total` is bewust de onbeperkte telling, zodat `$inventory.total` nog steeds de werkelijke omvang rapporteert wanneer u het aantal teruggegeven rijen beperkt. Het wissen van **Limit**, of het instellen op `0`, geeft elke workflow terug — wat de standaardwaarde is.

### Workflow ophalen

Geeft de identiteit en vorm van één workflow terug.

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow-identiteit |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow-metadata |
| `$nodeLabel.node_count` | Aantal nodes |
| `$nodeLabel.nodes` | Array van `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array van `{ id, source, target, sourceHandle, targetHandle }` |

`data` is de **volledige node-configuratie** — elk veld zoals het is opgeslagen. Dat is wat auditing mogelijk maakt: u kunt een workflow niet scannen op een API-sleutel die iemand in een veld heeft geplakt als de node weigert het veld te tonen.

Dit verleent geen bereik dat de gebruiker van de uitvoering niet al had. De node is beperkt tot workflows die die gebruiker toch al in de editor kan openen (de eigenaar, bij een getriggerde uitvoering), en opgeslagen referentiegeheimen bevinden zich hier nog steeds niet: node-data bevat alleen referentie-**id's**, terwijl de geheimen zelf versleuteld in de referentietabel leven.

### Scannen op hardcoded geheimen

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Geef de agent `$detail.nodes` en vraag hem elke `data`-waarde te markeren die op een live sleutel of token lijkt. Velden om in het oog te houden zijn de vrije-tekstvelden — `curl` op HTTP-nodes, `userMessage` en `systemInstruction` op LLM- en Agent-nodes, en Python-tool-body's — omdat een referentie-id een onschadelijke UUID is, maar een geplakte `sk-…` dat niet is.

### Uitvoeringsgeschiedenis ophalen

Retourneert uitvoeringsgeschiedenisvermeldingen voor één workflow, of voor elke workflow die u kunt bereiken wanneer u **All workflows** kiest, met de nieuwste eerst.

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.executions` | Array met geschiedenisvermeldingen |
| `$nodeLabel.executions[0].id` | UUID van de uitvoering |
| `$nodeLabel.executions[0].status` | `success`, `error`, enzovoort |
| `$nodeLabel.executions[0].started_at` | ISO-tijdstempel |
| `$nodeLabel.executions[0].execution_time_ms` | Werkelijke duur |
| `$nodeLabel.executions[0].trigger_source` | Wat de uitvoering heeft gestart, bijvoorbeeld `cron` of `heym_event` |
| `$nodeLabel.executions[0].recovered` | Of de uitvoering is hersteld na een crash |
| `$nodeLabel.executions[0].inputs` | Wat de uitvoering heeft ontvangen - de trigger-payload of de invoer van de aanroeper |
| `$nodeLabel.executions[0].outputs` | De uitvoer van de workflow voor die uitvoering |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | De workflow waartoe de geschiedenis behoort, of `null` met **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Met **All workflows** de workflow waartoe elke uitvoering behoort |
| `$nodeLabel.total` | Totaal aantal overeenkomende uitvoeringen **vóór** de limiet |
| `$nodeLabel.by_status` | Aantallen per status, bijvoorbeeld `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Begin van het venster, of `null` voor de volledige geschiedenis |
| `$nodeLabel.encrypted_skipped` | Uitvoeringen die buiten `executions` zijn gelaten omdat hun workflow [de uitvoeringsgeschiedenis versleutelt](../reference/run-history-encryption.md) |

Vermeldingen bevatten zowel `inputs` als `outputs` - wat de uitvoering heeft ontvangen en wat deze heeft geantwoord - maar nooit `node_results`: de trace per node is de grootste kolom in de tabel en zou alles stroomafwaarts overschaduwen. Haal een enkele uitvoering op via de API wanneer de volledige trace nodig is.

`total` en `by_status` beschrijven altijd de **volledige** overeenkomende geschiedenis, zelfs wanneer **Limit** het aantal geretourneerde vermeldingen beperkt — zo kunnen de vijf meest recente uitvoeringen worden opgehaald en toch een nauwkeurig aantal mislukkingen worden gerapporteerd.

Laat **Since (days)** leeg om alles te dekken, **Status filter** leeg om elke status op te nemen, en **Limit** leeg of `0` om elke vermelding te retourneren.

**All workflows** dekt dezelfde set als [List Workflows](#list-workflows), en `total` en `by_status` tellen dan uitvoeringen over die hele set. Het beantwoordt instance-brede vragen in één node, zoals hoeveel uitvoeringen er de afgelopen dag zijn mislukt, zonder eerst over de workflowlijst te lussen.

### Board-uitlezingen

| Bewerking | Resultaat |
|-----------|--------|
| **Get Board** (`getBoard`) | De `id`, `name`, `description`, `auto_advance` en `columns` van het board in boardvolgorde. Elke kolom heeft `id`, `board_id`, `name`, `position` en `color`. |
| **Get Board Column** (`getBoardColumn`) | De velden van de kolom, `ai_instructions` en `cards` in kolomvolgorde. Elke kaart heeft `id`, `board_id`, `column_id`, `title`, `position`, `run_status` en `path`. Een lege kolom retourneert `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | De velden van de kaart plus `content`, `card_metadata`, `created_at` en `updated_at`. Het object `fields` bevat `assignee_user_id`, `priority`, `due_date` en `labels`. |

Stel **Board ID** bijvoorbeeld in op `$input.board_id` op een node met het label `board`. Stel op de volgende Heym-node, met het label `column`, **Column ID** in op `$board.columns[0].id`. Als de kolom kaarten heeft, geeft u `$column.cards[0].id` door aan **Get Board Card by ID**. Gebruik het geretourneerde `path` met uw Heym-adres om rechtstreeks naar de kaart te linken.

Gebruik `$board.columns[0].name` voor de kolomnaam en `$column.cards[0].title` voor de weergavenaam van de kaart.

### Send Chat Message

Stuurt één bericht naar [Heym Chat](../tabs/chat-tab.md), dezelfde assistent als het tabblad Chat, MCP `heym_chat` en A2A. De assistent kan antwoorden, zijn tools gebruiken, workflows uitvoeren en bouwen: workflows opslaan, testen en afronden, en skills aanmaken. De beurt gebruikt het **Chat default model** van de gebruiker aan wie de uitvoering toebehoort, dus de node heeft geen model- of referentieveld. Kies dat model in het tabblad Chat; zonder model mislukt de node en meldt dit.

| Schakelaar | Uit (standaard) | Aan |
|--------|---------------|----|
| **Don't save chat history** | De beurt wordt opgeslagen als een gesprek in het tabblad Chat, weergegeven met een workflowpictogram | De beurt wordt uitgevoerd in een tijdelijk gesprek dat nooit wordt vermeld en wordt verwijderd wanneer de beurt eindigt |
| **Continue a conversation** | Er start een nieuw gesprek | Het bericht wordt in het gesprek met **Conversation ID** geschreven |
| **Don't wait for the reply** | De node wacht op het antwoord | De node retourneert zodra het bericht is geaccepteerd; de beurt voltooit op de achtergrond |

**Don't save chat history** en **Continue a conversation** kunnen niet beide aan staan: een gesprek dat wordt voortgezet, wordt opgeslagen.

Met **Continue a conversation** mislukt de node met `Conversation not found or not accessible` als een gesprek is verwijderd, niet bestaat of aan iemand anders toebehoort. De node start nooit in plaats daarvan een nieuw gesprek. Een gesprek dat nog wordt uitgevoerd, laat de node ook mislukken. Met **Don't wait for the reply** vinden deze controles nog steeds plaats voordat de node retourneert.

**Uitvoer.** Terwijl de node op het antwoord wacht en de chatgeschiedenis opslaat, heeft deze twee uitvoeren:

| De beurt eindigt met | Uitvoer | `status` |
|--------------------|--------|----------|
| Een antwoord | OUT | `completed` |
| Stop in het tabblad Chat terwijl de node wacht | OUT | `canceled` |
| Een verduidelijkende vraag | QUESTION | `input_required` |
| Een referentieformulier om in te vullen | QUESTION | `auth_required` |

De QUESTION-uitvoer pauzeert de uitvoering niet. Verbind deze met een node die een persoon vraagt, bijvoorbeeld Slack of e-mail, en antwoord in een latere uitvoering met **Continue a conversation** en dezelfde `conversation_id`.

Met **Don't wait for the reply** bereikt het antwoord de node nooit, en met **Don't save chat history** wordt het gesprek verwijderd, dus een vraag kan later niet worden beantwoord. In beide gevallen heeft de node alleen OUT: deze wordt geactiveerd met `status: "started"` zonder te wachten, en met elke `status`, inclusief `input_required`, zonder geschiedenis. Het inschakelen van een van beide schakelaars verwijdert de randen die QUESTION verlieten.

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.conversation_id` | Het gesprek waarnaar het bericht is gegaan, of `null` zonder geschiedenis |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` of `started` |
| `$nodeLabel.reply` | Het antwoord van de assistent |
| `$nodeLabel.questions` | Bij QUESTION de gestelde verduidelijkende vragen, elk met `id`, `text` (de vraag zelf) en `type`, plus `options` wanneer er keuzes worden aangeboden; anders `[]` |
| `$nodeLabel.tool_names` | De tools die de beurt heeft gebruikt |
| `$nodeLabel.verified` | `true` wanneer de beurt een workflow heeft opgeslagen waarvan de laatste testuitvoering is geslaagd |
| `$nodeLabel.workflow_links` | `{ name, url }` voor elke workflow die de beurt heeft opgeslagen |
| `$nodeLabel.eval_suite_links` | `{ name, url }` voor elke evalsuite die de beurt heeft opgeslagen |
| `$nodeLabel.credential_form_urls` | Referentieformulieren om in Heym te openen, bij `auth_required` |

Zonder wachten bevat de uitvoer alleen `conversation_id` en `status: "started"`.

**Stoppen en time-outs.** Het stoppen van de uitvoering, of het bereiken van de workflowtime-out, terwijl de node wacht, stopt ook de chatbeurt. Een beurt die met **Don't wait for the reply** is gestart, blijft doorlopen nadat de workflow eindigt. Met opgeslagen chatgeschiedenis stopt u deze vanuit het tabblad Chat, waar het gesprek verschijnt. Met **Don't save chat history** ook aan wordt het gesprek nooit vermeld, dus loopt de beurt door tot het einde.

**Lussen.** Een chatbeurt kan een workflow uitvoeren die opnieuw een chatbericht verstuurt. Elke dergelijke sprong, en elke subworkflowaanroep, telt mee voor een limiet van 5; het volgende bericht mislukt met `Max Heym Chat call depth exceeded`.

**Clusters.** Een workflow met deze bewerking wordt uitgevoerd op de main instance.

## Voorbeeldworkflow

**Dagelijkse instance-digest**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` met label `inventory`
- **Loop** over `$inventory.workflows`
- **Heym** `getExecutionHistory` met `heymWorkflowId` ingesteld op de `id` van het loop-item, `heymSinceDays` op `1` en `heymLimit` op `5`
- **LLM** zet de verzamelde uitvoeringen en statusaantallen om in een leesbare samenvatting

## Opmerkingen

- Er is geen referentie nodig; de node leest dezelfde database waarop Heym draait. Send Chat Message gebruikt het Chat-standaardmodel van de gebruiker van de uitvoering.
- **Limit** is hetzelfde veld voor beide lijstbewerkingen, en het betekent in beide hetzelfde: leeg of `0` retourneert alles.
- De node accepteert een normale invoer en kan als tool aan een Agent-node worden gekoppeld, zodat een agent vragen over uw Heym-instance kan beantwoorden — of deze kan auditen.
- `getWorkflow`-payloads groeien mee met de workflow: lange prompts en Python-tool-bodies reizen allemaal mee in `data`.
- Combineer het met [Heym Trigger](./heym-trigger-node.md) om te reageren op workflowwijzigingen zodra ze plaatsvinden, in plaats van te pollen volgens een schema.

## Gerelateerd

- [Heym Trigger](./heym-trigger-node.md) – Start een workflow vanuit platformgebeurtenissen
- [Execute](./execute-node.md) – Voer een andere workflow uit in plaats van deze te beschrijven
- [Loop](./loop-node.md) – Itereer over de geretourneerde workflowlijst
