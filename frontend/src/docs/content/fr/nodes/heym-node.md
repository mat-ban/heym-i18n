# Heym

Le nœud **Heym** lit les workflows, l'historique des exécutions et les [tableaux kanban](../tabs/board-tab.md), et envoie des messages à [Heym Chat](../tabs/chat-tab.md). Utilisez-le pour construire des inventaires d'instances, des synthèses d'exécutions ou des rapports sur les cartes d'un board, ou pour confier une tâche à l'assistant Heym depuis un workflow.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 1 |
| Sorties | 1, ou 2 (OUT et QUESTION) avec Send Chat Message pendant qu'il attend la réponse et enregistre l'historique de chat |
| Opérations | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Identifiant | Aucun requis |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `heymOperation` | Select | Lecture à effectuer |
| `heymWorkflowId` | UUID | Workflow cible. Requis pour `getWorkflow` et `getExecutionHistory`. Définissez-le sur `all` pour `getExecutionHistory` afin de lire chaque workflow auquel vous pouvez accéder. Compatible avec les expressions. |
| `heymLimit` | String | Nombre maximal de lignes à renvoyer. **Laissez vide ou saisissez `0` pour tout renvoyer** — c'est la valeur par défaut. Compatible avec les expressions. |
| `heymStatus` | String | Filtre de statut facultatif pour `getExecutionHistory`. Compatible avec les expressions. |
| `heymSinceDays` | String | Fenêtre de recherche facultative en jours pour `getExecutionHistory`. Compatible avec les expressions. |
| `heymBoardId` | UUID | **ID du board** pour `getBoard`. Utilisez l'UUID du board depuis l'URL de l'onglet Board. |
| `heymBoardColumnId` | UUID | **ID de colonne** pour `getBoardColumn`. Utilisez l'UUID d'une colonne issu de `getBoard`. |
| `heymBoardCardId` | UUID | **ID de carte** pour `getBoardCardId`. Utilisez l'UUID d'une carte issu de `getBoardColumn` ou du dernier segment de l'URL de la carte. |
| `heymChatMessage` | String | **Message** pour `sendChatMessage`. Requis, jusqu'à 20 000 caractères. Compatible avec les expressions. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Désactivé par défaut. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Désactivé par défaut. Ne peut pas être activé en même temps que **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** à poursuivre. Affiché lorsque **Continue a conversation** est activé. Compatible avec les expressions. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Désactivé par défaut. |

Le sélecteur de workflow est une liste déroulante avec recherche qui répertorie chaque workflow auquel vous pouvez accéder. Pour Get Execution History, son premier élément est **All workflows**.

Utilisez le sélecteur avec recherche pour choisir un board accessible par son nom. Pour une colonne ou une carte, sélectionnez d'abord son board, puis choisissez la colonne par son nom ou la carte par son titre. La sélection remplit le champ d'ID correspondant. Vous pouvez également saisir un UUID ou une expression directement dans ce champ. Lorsque Heym est connecté comme outil Agent, utilisez l'icône Agent à côté de l'ID pour permettre à l'agent de le fournir au moment de l'exécution.

## Périmètre d'accès

Les résultats sont limités à **l'utilisateur auquel appartient l'exécution**, le même utilisateur pour lequel ses identifiants et variables globales sont résolus :

- **Quelqu'un lance le workflow.** Une exécution démarrée depuis le canvas, l'API, un token d'exécution, Chat ou MCP lit avec la portée de la personne qui l'a lancée. Un collaborateur qui exécute un workflow partagé voit les workflows qu'il peut ouvrir lui-même, pas ceux du propriétaire.
- **Personne ne le lance.** Les exécutions Cron, portail, événement de plateforme, webhook anonyme et autres exécutions déclenchées appartiennent au **propriétaire du workflow**, de sorte que le nœud lit avec la portée du propriétaire.

Pour cet utilisateur, l'ensemble visible est constitué :

- des workflows dont il est propriétaire,
- des workflows partagés directement avec lui,
- des workflows partagés avec une équipe à laquelle il appartient,
- de chaque workflow de l'instance lorsqu'il est [administrateur d'instance](../tabs/workflows-tab.md#instance-administration).

Le même workflow peut donc renvoyer des résultats différents selon qui l'exécute. Un rapport planifié construit sur ce nœud renvoie la vue du propriétaire à chaque exécution Cron, tandis qu'un coéquipier qui le teste depuis l'éditeur voit la sienne.

> **L'accès en écriture atteint les exécutions déclenchées.** Toute personne disposant de **Write** sur un workflow peut placer un Cron ou un autre trigger devant un nœud Heym. Cette exécution appartient au propriétaire, elle lit donc avec la portée du propriétaire, et sa sortie atterrit dans l'historique d'exécution du workflow, que les collaborateurs peuvent ouvrir. Accordez **Read** aux personnes qui ne doivent pas accéder à ce que vous pouvez voir, voir [Partage de workflows](../reference/workflow-organization.md#sharing-workflows). Pour tenir les données d'exécution d'un workflow hors de chaque nœud Heym, activez [Chiffrer l'historique d'exécution](../reference/run-history-encryption.md) : les exécutions chiffrées sont comptées mais jamais listées. Gardez les secrets dans les identifiants plutôt que de les coller dans les champs de nœud, car **Get Workflow** renvoie la configuration du nœud telle qu'elle a été enregistrée.

Un workflow auquel vous ne pouvez pas accéder et un workflow inexistant produisent le même message d'erreur, de sorte que le nœud ne peut pas servir à sonder des identifiants de workflow.

Les opérations de board utilisent les permissions du board. L'utilisateur de l'exécution peut lire les boards dont il est propriétaire ou qui lui sont partagés directement ou via une équipe. Les colonnes et les cartes héritent de l'accès de leur board parent.

**Send Chat Message** suit la même règle : le message va au Chat de la personne qui a exécuté le workflow, et au Chat du propriétaire du workflow lors d'une exécution Cron, portail, événement ou autre exécution déclenchée. Un collaborateur qui exécute un workflow partagé écrit dans son propre Chat avec son propre modèle par défaut, jamais dans celui du propriétaire. Comme un collaborateur disposant de **Write** peut placer un trigger devant le nœud, il peut faire agir le Chat du propriétaire, construction de workflows comprise, de la même manière que les exécutions déclenchées utilisent les identifiants du propriétaire. Partagez en **Read** avec les personnes qui ne le devraient pas.

## Opérations

### List Workflows

Renvoie chaque workflow auquel l'utilisateur de l'exécution peut accéder, les plus récemment mis à jour en premier.

| Expression | Description |
|------------|-------------|
| `$nodeLabel.workflows` | Tableau de résumés de workflows |
| `$nodeLabel.workflows[0].id` | UUID du workflow |
| `$nodeLabel.workflows[0].name` | Nom du workflow |
| `$nodeLabel.workflows[0].description` | Description, ou `null` |
| `$nodeLabel.workflows[0].active` | Indique si le workflow est actif |
| `$nodeLabel.workflows[0].folder_id` | UUID du dossier, ou `null` |
| `$nodeLabel.workflows[0].updated_at` | Horodatage ISO de la dernière sauvegarde |
| `$nodeLabel.workflows[0].node_count` | Nombre de nœuds contenus dans le workflow |
| `$nodeLabel.total` | Nombre total accessible **avant** application de la limite |

`total` correspond délibérément au nombre sans limite, afin que `$inventory.total` continue de rapporter la taille réelle même lorsque vous plafonnez les lignes renvoyées. Vider **Limit**, ou le définir à `0`, renvoie tous les workflows — c'est la valeur par défaut.

### Get Workflow

Renvoie l'identité et la forme d'un workflow.

| Expression | Description |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identité du workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Métadonnées du workflow |
| `$nodeLabel.node_count` | Nombre de nœuds |
| `$nodeLabel.nodes` | Tableau de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Tableau de `{ id, source, target, sourceHandle, targetHandle }` |

`data` est la **configuration complète du nœud** — chaque champ tel qu'il a été enregistré. C'est ce qui rend l'audit possible : vous ne pouvez pas analyser un workflow à la recherche d'une clé API que quelqu'un aurait collée dans un champ si le nœud refuse d'afficher ce champ.

Cela n'accorde aucun accès que l'utilisateur de l'exécution ne possédait pas déjà. Le nœud est limité aux workflows que cet utilisateur peut de toute façon ouvrir dans l'éditeur (le propriétaire, lors d'une exécution déclenchée), et les secrets d'identifiants stockés ne s'y trouvent toujours pas : les données de nœud ne contiennent que les **ids** d'identifiants, tandis que les secrets eux-mêmes résident chiffrés dans la table des identifiants.

### Détection de secrets codés en dur

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Fournissez `$detail.nodes` à l'agent et demandez-lui de signaler toute valeur de `data` qui ressemble à une clé ou un token actif. Les champs à surveiller sont ceux en texte libre — `curl` sur les nœuds HTTP, `userMessage` et `systemInstruction` sur les nœuds LLM et Agent, ainsi que les corps d'outils Python — car un id d'identifiant est un UUID inoffensif, mais un `sk-…` collé ne l'est pas.

### Get Execution History

Renvoie les entrées de l'historique des exécutions pour un workflow, ou pour chaque workflow auquel vous pouvez accéder lorsque vous choisissez **All workflows**, les plus récentes en premier.

| Expression | Description |
|------------|-------------|
| `$nodeLabel.executions` | Tableau des entrées de l'historique |
| `$nodeLabel.executions[0].id` | UUID de l'exécution |
| `$nodeLabel.executions[0].status` | `success`, `error`, etc. |
| `$nodeLabel.executions[0].started_at` | Horodatage ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Durée réelle |
| `$nodeLabel.executions[0].trigger_source` | Ce qui a démarré l'exécution, par exemple `cron` ou `heym_event` |
| `$nodeLabel.executions[0].recovered` | Indique si l'exécution a été récupérée après un crash |
| `$nodeLabel.executions[0].inputs` | Ce que l'exécution a reçu - le payload du trigger ou l'entrée de l'appelant |
| `$nodeLabel.executions[0].outputs` | La sortie du workflow pour cette exécution |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Le workflow auquel appartient l'historique, ou `null` avec **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Avec **All workflows**, le workflow auquel appartient chaque exécution |
| `$nodeLabel.total` | Total des exécutions correspondantes **avant** la limite |
| `$nodeLabel.by_status` | Comptages indexés par statut, par exemple `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Début de la fenêtre, ou `null` pour l'historique complet |
| `$nodeLabel.encrypted_skipped` | Exécutions exclues de `executions` parce que leur workflow [chiffre son historique d'exécution](../reference/run-history-encryption.md) |

Les entrées contiennent à la fois `inputs` et `outputs` - ce que l'exécution a reçu et ce qu'elle a renvoyé - mais jamais `node_results` : la trace par nœud est la colonne la plus volumineuse de la table et écraserait tout ce qui se trouve en aval. Récupérez une exécution unique via l'API lorsque vous avez besoin de la trace complète.

`total` et `by_status` décrivent toujours l'**intégralité** de l'historique correspondant, même lorsque **Limit** plafonne les entrées renvoyées — vous pouvez ainsi récupérer les cinq exécutions les plus récentes et tout de même rapporter un décompte précis des échecs.

Laissez **Since (days)** vide pour couvrir l'ensemble, **Status filter** vide pour inclure tous les statuts, et **Limit** vide ou à `0` pour renvoyer toutes les entrées.

**All workflows** couvre le même ensemble que [List Workflows](#list-workflows), et `total` et `by_status` comptent alors les exécutions sur l'ensemble. Il répond aux questions à l'échelle de l'instance en un seul nœud, par exemple combien d'exécutions ont échoué au cours de la dernière journée, sans boucler d'abord sur la liste des workflows.

### Lecture des boards

| Opération | Résultat |
|-----------|--------|
| **Get Board** (`getBoard`) | Les `id`, `name`, `description`, `auto_advance` et `columns` du board dans l'ordre du board. Chaque colonne possède `id`, `board_id`, `name`, `position` et `color`. |
| **Get Board Column** (`getBoardColumn`) | Les champs de la colonne, `ai_instructions` et `cards` dans l'ordre de la colonne. Chaque carte possède `id`, `board_id`, `column_id`, `title`, `position`, `run_status` et `path`. Une colonne vide renvoie `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Les champs de la carte plus `content`, `card_metadata`, `created_at` et `updated_at`. L'objet `fields` contient `assignee_user_id`, `priority`, `due_date` et `labels`. |

Par exemple, définissez **Board ID** sur `$input.board_id` sur un nœud étiqueté `board`. Sur le nœud Heym suivant, étiqueté `column`, définissez **Column ID** sur `$board.columns[0].id`. Si la colonne contient des cartes, passez `$column.cards[0].id` à **Get Board Card by ID**. Utilisez le `path` renvoyé avec votre adresse Heym pour créer un lien direct vers la carte.

Utilisez `$board.columns[0].name` pour le nom de la colonne et `$column.cards[0].title` pour le nom d'affichage de la carte.

### Send Chat Message

Envoie un message à [Heym Chat](../tabs/chat-tab.md), le même assistant que l'onglet Chat, MCP `heym_chat` et A2A. Il peut répondre, utiliser ses outils, exécuter des workflows et construire : enregistrer, tester et finaliser des workflows, et créer des skills. Le tour utilise le **Chat default model** de l'utilisateur auquel appartient l'exécution, le nœud n'a donc aucun champ de modèle ni d'identifiant. Choisissez ce modèle dans l'onglet Chat ; sans lui, le nœud échoue et le signale.

| Interrupteur | Désactivé (par défaut) | Activé |
|--------|---------------|----|
| **Don't save chat history** | Le tour est enregistré comme une conversation dans l'onglet Chat, affichée avec une icône de workflow | Le tour s'exécute dans une conversation temporaire qui n'est jamais listée et est supprimée à la fin du tour |
| **Continue a conversation** | Une nouvelle conversation démarre | Le message est écrit dans la conversation indiquée par **Conversation ID** |
| **Don't wait for the reply** | Le nœud attend la réponse | Le nœud renvoie dès que le message est accepté ; le tour se termine en arrière-plan |

**Don't save chat history** et **Continue a conversation** ne peuvent pas être activés ensemble : une conversation poursuivie est enregistrée.

Avec **Continue a conversation**, une conversation supprimée, inexistante ou appartenant à quelqu'un d'autre fait échouer le nœud avec `Conversation not found or not accessible`. Le nœud ne démarre jamais une nouvelle conversation à la place. Une conversation encore en cours fait également échouer le nœud. Avec **Don't wait for the reply**, ces vérifications ont toujours lieu avant que le nœud ne renvoie.

**Sorties.** Pendant que le nœud attend la réponse et enregistre l'historique de chat, il a deux sorties :

| Le tour se termine par | Sortie | `status` |
|--------------------|--------|----------|
| Une réponse | OUT | `completed` |
| Arrêt dans l'onglet Chat pendant que le nœud attend | OUT | `canceled` |
| Une question de clarification | QUESTION | `input_required` |
| Un formulaire d'identifiant à remplir | QUESTION | `auth_required` |

La sortie QUESTION ne met pas l'exécution en pause. Connectez-la à un nœud qui interroge une personne, par exemple Slack ou e-mail, et répondez lors d'une exécution ultérieure avec **Continue a conversation** et le même `conversation_id`.

Avec **Don't wait for the reply**, la réponse n'atteint jamais le nœud, et avec **Don't save chat history**, la conversation est supprimée, de sorte qu'une question ne pourrait pas recevoir de réponse plus tard. Dans les deux cas, le nœud n'a que OUT : il se déclenche avec `status: "started"` sans attendre, et avec chaque `status`, `input_required` inclus, sans historique. Activer l'un ou l'autre interrupteur supprime les arêtes qui partaient de QUESTION.

| Expression | Description |
|------------|-------------|
| `$nodeLabel.conversation_id` | La conversation vers laquelle le message a été envoyé, ou `null` sans historique |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required`, ou `started` |
| `$nodeLabel.reply` | La réponse de l'assistant |
| `$nodeLabel.questions` | Sur QUESTION, les questions de clarification posées, chacune avec `id`, `text` (la question elle-même) et `type`, plus `options` lorsqu'elle propose des choix ; `[]` sinon |
| `$nodeLabel.tool_names` | Les outils utilisés pendant le tour |
| `$nodeLabel.verified` | `true` lorsque le tour a enregistré un workflow dont la dernière exécution de test a réussi |
| `$nodeLabel.workflow_links` | `{ name, url }` pour chaque workflow enregistré pendant le tour |
| `$nodeLabel.eval_suite_links` | `{ name, url }` pour chaque suite d'évaluation enregistrée pendant le tour |
| `$nodeLabel.credential_form_urls` | Formulaires d'identifiant à ouvrir dans Heym, sur `auth_required` |

Sans attente, la sortie se limite à `conversation_id` et `status: "started"`.

**Arrêt et délais d'expiration.** Arrêter l'exécution, ou atteindre le délai d'expiration du workflow, pendant que le nœud attend arrête aussi le tour de chat. Un tour démarré avec **Don't wait for the reply** continue après la fin du workflow. Avec l'historique de chat enregistré, arrêtez-le depuis l'onglet Chat, où sa conversation apparaît. Avec **Don't save chat history** également activé, la conversation n'est jamais listée, le tour va donc jusqu'au bout.

**Boucles.** Un tour de chat peut exécuter un workflow qui envoie à nouveau un message de chat. Chaque saut de ce type, et chaque appel de sous-workflow, compte dans une limite de 5 ; le message suivant échoue avec `Max Heym Chat call depth exceeded`.

**Clusters.** Un workflow avec cette opération s'exécute sur l'instance principale.

## Exemple de workflow

**Synthèse quotidienne de l'instance**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` étiqueté `inventory`
- **Loop** sur `$inventory.workflows`
- **Heym** `getExecutionHistory` avec `heymWorkflowId` défini sur l'`id` de l'élément de la boucle, `heymSinceDays` à `1` et `heymLimit` à `5`
- **LLM** transforme les exécutions collectées et les comptages de statuts en un résumé lisible

## Remarques

- Aucun identifiant n'est nécessaire ; le nœud lit la même base de données que celle sur laquelle Heym s'exécute. Send Chat Message utilise le **Chat default model** de l'utilisateur de l'exécution.
- **Limit** est le même champ pour les deux opérations de liste, et il signifie la même chose dans les deux cas : vide ou `0` renvoie tout.
- Le nœud accepte une entrée normale et peut être attaché à un nœud Agent en tant qu'outil, afin qu'un agent puisse répondre à des questions sur votre instance Heym — ou l'auditer.
- Les payloads de `getWorkflow` augmentent avec le workflow : les longs prompts et les corps d'outils Python voyagent tous dans `data`.
- Associez-le au [Heym Trigger](./heym-trigger-node.md) pour réagir aux changements de workflow au moment où ils se produisent, plutôt que d'interroger selon une planification.

## Voir aussi

- [Heym Trigger](./heym-trigger-node.md) – Démarrer un workflow à partir d'événements de la plateforme
- [Execute](./execute-node.md) – Exécuter un autre workflow plutôt que de le décrire
- [Loop](./loop-node.md) – Itérer sur la liste de workflows renvoyée
