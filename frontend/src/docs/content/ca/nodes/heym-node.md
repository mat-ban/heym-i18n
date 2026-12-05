# Heym

El node **Heym** llegeix workflows, l'historial d'execucions i [taulers kanban](../tabs/board-tab.md), i envia missatges a [Heym Chat](../tabs/chat-tab.md). Utilitzeu-lo per crear inventaris d'instàncies, resums d'execucions o informes sobre les targetes d'un tauler, o per lliurar una tasca a l'assistent de Heym des d'un workflow.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 1 |
| Sortides | 1, o 2 (OUT i QUESTION) amb Send Chat Message mentre espera la resposta i desa l'historial del xat |
| Operacions | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credencial | Cap de necessària |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `heymOperation` | Select | Quina lectura cal dur a terme |
| `heymWorkflowId` | UUID | Workflow de destinació. Obligatori per a `getWorkflow` i `getExecutionHistory`. Establiu-lo a `all` a `getExecutionHistory` per llegir tots els workflows als quals podeu arribar. Admet expressions. |
| `heymLimit` | String | Nombre màxim de files a retornar. **Deixeu-lo buit o introduïu `0` per retornar-ho tot** — aquest és el valor per defecte. Admet expressions. |
| `heymStatus` | String | Filtre d'estat opcional per a `getExecutionHistory`. Admet expressions. |
| `heymSinceDays` | String | Retrospectiva opcional en dies per a `getExecutionHistory`. Admet expressions. |
| `heymBoardId` | UUID | **Board ID** per a `getBoard`. Utilitzeu l'UUID del tauler de l'URL de la pestanya Tauler. |
| `heymBoardColumnId` | UUID | **Column ID** per a `getBoardColumn`. Utilitzeu un UUID de columna de `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** per a `getBoardCardId`. Utilitzeu un UUID de targeta de `getBoardColumn` o l'últim segment de l'URL de la targeta. |
| `heymChatMessage` | String | **Message** per a `sendChatMessage`. Obligatori, fins a 20.000 caràcters. Admet expressions. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Desactivat per defecte. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Desactivat per defecte. No es pot activar alhora que **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** a continuar. Es mostra quan **Continue a conversation** està activat. Admet expressions. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Desactivat per defecte. |

El selector de workflows és un desplegable cercable que llista tots els workflows als quals podeu arribar. A Get Execution History, el primer element és **All workflows**.

Utilitzeu el selector cercable per triar un tauler accessible pel nom. Per a una columna o una targeta, trieu primer el seu tauler i, després, la columna pel nom o la targeta pel títol. La selecció omple el camp ID corresponent. També podeu escriure un UUID o una expressió directament en aquest camp. Quan Heym està connectat com a eina Agent, utilitzeu la icona Agent al costat de l'ID perquè l'agent el proporcioni en temps d'execució.

## Abast d'accés

Els resultats estan limitats a **l'usuari al qual pertany l'execució**, el mateix usuari per al qual es resolen les seves credencials i variables globals:

- **Algú executa el workflow.** Una execució iniciada des del llenç, l'API, un token d'execució, Chat o MCP llegeix amb l'abast de la persona que l'ha iniciada. Un col·laborador que executa un workflow compartit veu els workflows que pot obrir ell mateix, no els del propietari.
- **Ningú l'executa.** Les execucions de Cron, portal, esdeveniment de plataforma, webhook anònim i altres execucions activades pertanyen al **propietari del workflow**, de manera que el node llegeix amb l'abast del propietari.

Per a aquest usuari, el conjunt visible és:

- workflows que posseeix,
- workflows compartits directament amb ell,
- workflows compartits amb un equip al qual pertany,
- tots els workflows de la instància quan és [administrador d'instància](../tabs/workflows-tab.md#instance-administration).

El mateix workflow pot, per tant, retornar resultats diferents segons qui l'executa. Un informe programat construït sobre aquest node retorna la visió del propietari a cada execució de Cron, mentre que un company que el prova des de l'editor veu la seva pròpia.

> **L'accés d'escriptura arriba a les execucions activades.** Qualsevol persona amb **Write** en un workflow pot posar un Cron o un altre trigger davant d'un node Heym. Aquesta execució pertany al propietari, de manera que llegeix amb l'abast del propietari, i la seva sortida acaba a l'historial d'execucions del workflow, que els col·laboradors poden obrir. Doneu **Read** a les persones que no haurien d'arribar al que vosaltres podeu; vegeu [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). Per mantenir les dades d'execució d'un workflow fora de tots els nodes Heym, activeu [Encrypt run history](../reference/run-history-encryption.md): les execucions xifrades es compten però no es llisten mai. Manteniu els secrets a les credencials en lloc d'enganxar-los als camps del node, perquè **Get Workflow** retorna la configuració del node tal com es va desar.

Un workflow al qual no podeu arribar i un workflow que no existeix produeixen el mateix missatge d'error, de manera que el node no es pot utilitzar per sondejar ids de workflows.

Les operacions de tauler utilitzen els permisos del tauler. L'usuari de l'execució pot llegir els taulers que posseeix o que es comparteixen amb ell directament o mitjançant un equip. Les columnes i les targetes hereten l'accés del tauler pare.

**Send Chat Message** segueix la mateixa regla: el missatge va al Chat de la persona que ha executat el workflow, i al Chat del propietari del workflow en una execució de Cron, portal, esdeveniment o qualsevol altra execució activada. Un col·laborador que executa un workflow compartit escriu al seu propi Chat amb el seu propi model per defecte, mai al del propietari. Com que un col·laborador amb **Write** pot posar un trigger davant del node, pot fer que el Chat del propietari actuï, inclosa la construcció de workflows, de la mateixa manera que les execucions activades utilitzen les credencials del propietari. Compartiu **Read** amb les persones que no ho haurien de fer.

## Operacions

### List Workflows

Retorna tots els workflows als quals l'usuari de l'execució pot arribar, ordenats pel més recentment actualitzat.

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.workflows` | Array de resums de workflows |
| `$nodeLabel.workflows[0].id` | UUID del workflow |
| `$nodeLabel.workflows[0].name` | Nom del workflow |
| `$nodeLabel.workflows[0].description` | Descripció, o `null` |
| `$nodeLabel.workflows[0].active` | Si el workflow està actiu |
| `$nodeLabel.workflows[0].folder_id` | UUID de la carpeta, o `null` |
| `$nodeLabel.workflows[0].updated_at` | Marca de temps ISO del darrer desament |
| `$nodeLabel.workflows[0].node_count` | Quants nodes conté el workflow |
| `$nodeLabel.total` | Recompte complet accessible **abans** d'aplicar el límit |

`total` és deliberadament el recompte sense límit, de manera que `$inventory.total` continua reportant la mida real quan limiteu les files retornades. Buidar el camp **Limit**, o establir-lo a `0`, retorna tots els workflows — que és el valor per defecte.

### Get Workflow

Retorna la identitat i la forma d'un workflow.

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identitat del workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadades del workflow |
| `$nodeLabel.node_count` | Nombre de nodes |
| `$nodeLabel.nodes` | Array de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array de `{ id, source, target, sourceHandle, targetHandle }` |

`data` és la **configuració completa del node** — tots els camps tal com es van desar. Això és el que fa possible l'auditoria: no podeu escanejar un workflow a la recerca d'una clau d'API que algú hi ha enganxat en un camp si el node es nega a mostrar el camp.

Això no atorga cap abast que l'usuari de l'execució no tingués ja. El node està limitat als workflows que aquest usuari pot obrir igualment a l'editor (el propietari, en una execució activada), i els secrets de les credencials emmagatzemades tampoc no hi són: les dades del node només contenen **ids** de credencials, mentre que els secrets mateixos resideixen xifrats a la taula de credencials.

### Escanejar secrets codificats en dur

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Proporcioneu a l'agent `$detail.nodes` i demaneu-li que assenyali qualsevol valor de `data` que sembli una clau o un token en actiu. Els camps que cal vigilar són els de text lliure — `curl` als nodes HTTP, `userMessage` i `systemInstruction` als nodes LLM i Agent, i els cossos d'eines Python — perquè un id de credencial és un UUID inofensiu, però un `sk-…` enganxat no ho és.

### Obtenir l'historial d'execucions

Retorna les entrades de l'historial d'execucions d'un workflow, o de tots els workflows als quals podeu arribar quan trieu **All workflows**, de la més recent a la més antiga.

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.executions` | Array d'entrades de l'historial |
| `$nodeLabel.executions[0].id` | UUID de l'execució |
| `$nodeLabel.executions[0].status` | `success`, `error`, etc. |
| `$nodeLabel.executions[0].started_at` | Marca de temps ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Durada en temps real |
| `$nodeLabel.executions[0].trigger_source` | Què va iniciar l'execució, per exemple `cron` o `heym_event` |
| `$nodeLabel.executions[0].recovered` | Si l'execució es va recuperar després d'una caiguda |
| `$nodeLabel.executions[0].inputs` | Què va rebre l'execució: el payload del trigger o l'entrada del cridador |
| `$nodeLabel.executions[0].outputs` | La sortida del workflow per a aquella execució |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | El workflow al qual pertany l'historial, o `null` amb **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Amb **All workflows**, el workflow al qual pertany cada execució |
| `$nodeLabel.total` | Total d'execucions coincidents **abans** del límit |
| `$nodeLabel.by_status` | Recomptes indexats per estat, per exemple `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Inici de la finestra, o `null` per a l'historial complet |
| `$nodeLabel.encrypted_skipped` | Execucions excloses d'`executions` perquè el seu workflow [xifra l'historial d'execucions](../reference/run-history-encryption.md) |

Les entrades inclouen tant `inputs` com `outputs` —què va rebre l'execució i què va respondre—, però mai `node_results`: la traça per node és la columna més gran de la taula i faria ombra a tota la resta. Obteniu una única execució mitjançant l'API quan necessiteu la traça completa.

`total` i `by_status` sempre descriuen **tot** l'historial coincident, fins i tot quan **Limit** limita les entrades retornades, de manera que podeu obtenir les cinc execucions més recents i seguir informant d'un recompte de fallades exacte.

Deixeu **Since (days)** buit per cobrir-ho tot, **Status filter** buit per incloure tots els estats, i **Limit** buit o `0` per retornar totes les entrades.

**All workflows** cobreix el mateix conjunt que [List Workflows](#list-workflows), i `total` i `by_status` compten llavors execucions a tot el conjunt. Respon preguntes d'abast d'instància en un sol node, com ara quantes execucions han fallat en el darrer dia, sense recórrer abans la llista de workflows.

### Lectures de tauler

| Operació | Resultat |
|-----------|--------|
| **Get Board** (`getBoard`) | L'`id`, el `name`, la `description`, l'`auto_advance` i les `columns` del tauler en ordre del tauler. Cada columna té `id`, `board_id`, `name`, `position` i `color`. |
| **Get Board Column** (`getBoardColumn`) | Els camps de la columna, `ai_instructions` i les `cards` en ordre de la columna. Cada targeta té `id`, `board_id`, `column_id`, `title`, `position`, `run_status` i `path`. Una columna buida retorna `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Els camps de la targeta més `content`, `card_metadata`, `created_at` i `updated_at`. L'objecte `fields` conté `assignee_user_id`, `priority`, `due_date` i `labels`. |

Per exemple, establiu **Board ID** a `$input.board_id` en un node etiquetat com a `board`. Al node Heym següent, etiquetat com a `column`, establiu **Column ID** a `$board.columns[0].id`. Si la columna té targetes, passeu `$column.cards[0].id` a **Get Board Card by ID**. Utilitzeu el `path` retornat amb la vostra adreça de Heym per enllaçar directament a la targeta.

Utilitzeu `$board.columns[0].name` per al nom de la columna i `$column.cards[0].title` per al nom visible de la targeta.

### Send Chat Message

Envia un missatge a [Heym Chat](../tabs/chat-tab.md), el mateix assistent que la pestanya Chat, MCP `heym_chat` i A2A. Pot respondre, utilitzar les seves eines, executar workflows i construir: desar, provar i acabar workflows, i crear habilitats. El torn utilitza el **Chat default model** de l'usuari al qual pertany l'execució, de manera que el node no té cap camp de model ni de credencial. Trieu aquest model a la pestanya Chat; sense ell, el node falla i ho indica.

| Interruptor | Desactivat (per defecte) | Activat |
|--------|---------------|----|
| **Don't save chat history** | El torn es desa com una conversa a la pestanya Chat, mostrada amb una icona de workflow | El torn s'executa en una conversa temporal que no es llista mai i s'elimina quan acaba el torn |
| **Continue a conversation** | Comença una conversa nova | El missatge s'escriu a la conversa indicada a **Conversation ID** |
| **Don't wait for the reply** | El node espera la resposta | El node retorna tan bon punt el missatge s'accepta; el torn acaba en segon pla |

**Don't save chat history** i **Continue a conversation** no poden estar tots dos activats: una conversa que es continua es desa.

Amb **Continue a conversation**, una conversa que s'ha eliminat, no existeix o pertany a una altra persona fa fallar el node amb `Conversation not found or not accessible`. El node mai no comença una conversa nova. Una conversa que encara s'està executant també fa fallar el node. Amb **Don't wait for the reply**, aquestes comprovacions es fan igualment abans que el node retorni.

**Sortides.** Mentre el node espera la resposta i desa l'historial del xat, té dues sortides:

| El torn acaba amb | Sortida | `status` |
|--------------------|--------|----------|
| Una resposta | OUT | `completed` |
| Aturada a la pestanya Chat mentre el node espera | OUT | `canceled` |
| Una pregunta de clarificació | QUESTION | `input_required` |
| Un formulari de credencial per omplir | QUESTION | `auth_required` |

La sortida QUESTION no atura l'execució. Connecteu-la a un node que pregunti a una persona, per exemple Slack o correu electrònic, i responeu en una execució posterior amb **Continue a conversation** i el mateix `conversation_id`.

Amb **Don't wait for the reply** la resposta no arriba mai al node, i amb **Don't save chat history** la conversa s'elimina, de manera que no es podria respondre cap pregunta més tard. En tots dos casos el node només té OUT: s'activa amb `status: "started"` sense esperar, i amb tots els `status`, inclòs `input_required`, sense historial. Activar qualsevol dels dos interruptors elimina les arestes que sortien de QUESTION.

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.conversation_id` | La conversa a la qual va anar el missatge, o `null` sense historial |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` o `started` |
| `$nodeLabel.reply` | La resposta de l'assistent |
| `$nodeLabel.questions` | Amb QUESTION, les preguntes de clarificació que ha fet, cadascuna amb `id`, `text` (la pregunta mateixa) i `type`, més `options` quan ofereix opcions; `[]` en cas contrari |
| `$nodeLabel.tool_names` | Les eines que ha utilitzat el torn |
| `$nodeLabel.verified` | `true` quan el torn ha desat un workflow la darrera execució de prova del qual ha passat |
| `$nodeLabel.workflow_links` | `{ name, url }` per a cada workflow que el torn ha desat |
| `$nodeLabel.eval_suite_links` | `{ name, url }` per a cada suite d'avaluació que el torn ha desat |
| `$nodeLabel.credential_form_urls` | Formularis de credencial per obrir a Heym, amb `auth_required` |

Sense esperar, la sortida només conté `conversation_id` i `status: "started"`.

**Aturada i temps d'espera.** Aturar l'execució, o arribar al temps d'espera del workflow, mentre el node espera també atura el torn del xat. Un torn iniciat amb **Don't wait for the reply** continua executant-se després que el workflow acabi. Amb l'historial del xat desat, atureu-lo des de la pestanya Chat, on apareix la seva conversa. Amb **Don't save chat history** també activat, la conversa no es llista mai, de manera que el torn s'executa fins al final.

**Bucles.** Un torn de xat pot executar un workflow que torna a enviar un missatge de xat. Cada salt d'aquest tipus, i cada crida a un sub-workflow, compta cap a un límit de 5; el missatge següent falla amb `Max Heym Chat call depth exceeded`.

**Clústers.** Un workflow amb aquesta operació s'executa a la instància principal.

## Workflow d'exemple

**Resum diari d'instàncies**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` etiquetat com a `inventory`
- **Loop** sobre `$inventory.workflows`
- **Heym** `getExecutionHistory` amb `heymWorkflowId` establert a l'`id` de l'element del bucle, `heymSinceDays` a `1` i `heymLimit` a `5`
- **LLM** converteix les execucions recollides i els recomptes d'estats en un resum llegible

## Notes

- No cal cap credencial; el node llegeix la mateixa base de dades on s'executa Heym. Send Chat Message utilitza el model per defecte del Chat de l'usuari de l'execució.
- **Limit** és el mateix camp per a ambdues operacions de llista, i significa el mateix en totes dues: buit o `0` retorna tot.
- El node accepta una entrada normal i es pot adjuntar a un node Agent com a eina, de manera que un agent pot respondre preguntes sobre la vostra instància de Heym —o auditar-la.
- Els payloads de `getWorkflow` creixen amb el workflow: els prompts llargs i els cossos de les eines Python viatgen dins de `data`.
- Combineu-lo amb [Heym Trigger](./heym-trigger-node.md) per reaccionar als canvis del workflow a mesura que es produeixen, en lloc de fer sondejos segons una programació.

## Relacionat

- [Heym Trigger](./heym-trigger-node.md) – Inicia un workflow a partir d'esdeveniments de la plataforma
- [Execute](./execute-node.md) – Executa un altre workflow en lloc de descriure'l
- [Loop](./loop-node.md) – Itera sobre la llista de workflows retornada
