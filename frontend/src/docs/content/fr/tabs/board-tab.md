# Board

L'onglet **Board** est un tableau kanban agentique. Le travail progresse de colonne en colonne, et chaque colonne peut exécuter des workflows Heym. Une carte n'est pas une simple tâche — c'est une tâche agentique persistante qui porte un contexte, un historique de conversation, un état d'exécution, des sorties et des exécutions de workflow.

<video src="/features/showcase/board.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/board.webm">▶ Watch Board demo</a></p>
-->

## Boards et colonnes

- Vous pouvez créer autant de boards que nécessaire. Un nouveau board démarre avec les colonnes par défaut **Backlog → Planning → Development → Done**.
- Chaque board nécessite un **Agentic Kanban Model** (un identifiant plus un modèle). Il est obligatoire — la boîte de dialogue de création d'un board refuse de créer un board sans lui, et un board qui n'en possède pas conserve ses actions désactivées — car c'est ce modèle qui mappe chaque carte vers les entrées des workflows qu'elle exécute et retransforme leur sortie en texte lisible.
- L'icône d'engrenage dans l'en-tête du board ouvre les paramètres du board : nom, description (affichée sous l'en-tête) et Agentic Kanban Model.
- Les colonnes sont entièrement modifiables : ajoutez, renommez, recolorez, réordonnez ou supprimez-les depuis les paramètres de colonne (une colonne doit être vide avant de pouvoir être supprimée).
- Les cartes sont ordonnées verticalement par priorité — faites-les glisser pour les réordonner.
- Vous pouvez également créer une carte depuis l'[onglet Chat](./chat-tab.md) avec une requête en langage naturel. Le Chat vous demande de sélectionner un board lorsque c'est nécessaire et ajoute toujours la carte à la première colonne de ce board.

## Partager un board

Les paramètres du board permettent également de partager celui-ci avec des **utilisateurs** (par e-mail) et avec des **équipes**, avec la permission `read` ou `write` :

- **read** — le board et ses cartes sont visibles, mais rien ne peut être modifié : aucune nouvelle carte, aucun déplacement, aucun commentaire, aucune exécution.
- **write** — utilisation complète du board : cartes, déplacements, commentaires et exécutions.
- Seul le **propriétaire** voit l'engrenage et les boutons de suppression, et seul le propriétaire peut modifier les paramètres du board, son Agentic Kanban Model ou ses partages.

### Quels identifiants utilise une exécution

Une chaîne s'exécute en tant qu'utilisateur qui l'a **démarrée** : la personne qui a déplacé la carte, appuyé sur **Run** ou répondu à une carte en attente à l'étape de planification. Ses workflows utilisent les identifiants et les variables globales de cet utilisateur, comme une exécution qu'il démarre depuis l'éditeur, quel que soit le propriétaire du board ou la personne ayant ajouté le workflow à la colonne. Les variables globales écrites par un workflow sont également enregistrées pour cet utilisateur.

- L'avancement automatique conserve le même utilisateur : une carte déplacée par une personne exécute la chaîne de chaque colonne suivante en tant que cette personne.
- Une fois une [revue ou une question Codex](#human-in-the-loop-and-codex-questions) traitée, le reste de la chaîne s'exécute toujours en tant qu'utilisateur qui l'a démarrée, et non en tant que personne ayant répondu.
- Un workflow de la chaîne doit être **partagé avec** l'utilisateur qui a démarré l'exécution (ou lui appartenir). Sinon, cette étape ne s'exécute pas : la carte affiche « *Workflow* did not run: it is not shared with the user who started the run », devient rouge et les étapes restantes sont ignorées.
- Un workflow qui lit `$credentials.<name>` ou utilise un identifiant sélectionné dans un nœud ne fonctionne que pour les collaborateurs autorisés à utiliser cet identifiant : partagez-le avec eux, ou chaque collaborateur ajoute son propre identifiant portant le même nom.
- L'Agentic Kanban Model reste un paramètre du board : le mappage des cartes et les résumés de sortie utilisent le modèle du propriétaire pour tout le monde.

## Pièces jointes des cartes

Ouvrez une carte et utilisez **Attach file** pour y ajouter des fichiers — déposez-les sur la zone ou sélectionnez-les avec le bouton, puis retirez-les depuis la même liste. Les pièces jointes sont stockées dans [Drive](./drive-tab.md).

Chaque exécution **résout les pièces jointes avant le démarrage des workflows**, selon leur type :

- **Documents** (pdf, markdown, csv, json, text) sont extraits en texte, plafonné à 20 000 caractères par fichier, dans le champ `text` de la pièce jointe.
- **Images** sont transmises sous forme d'`url` que le chemin vision charge directement (l'entrée image d'un nœud LLM l'accepte telle quelle).
- **Tout le reste** est transmis sous forme de simple référence (`name`, `url`, `mime_type`).

Les workflows les lisent à `$input.card.attachments` (et toujours à `$input.board.attachments`, quel que soit le mapping effectué par le mapper). L'Agentic Kanban Model voit également le texte extrait et les URL des images, ce qui lui permet de mapper une pièce jointe directement dans le champ attendu par un workflow.

## Chaînes de workflows des colonnes

Chaque colonne peut être configurée avec une **liste ordonnée de workflows** (la chaîne). Lorsqu'une carte entre dans une colonne dotée d'une chaîne :

1. La chaîne démarre automatiquement en arrière-plan — le déplacement lui-même n'attend jamais.
2. Les workflows s'exécutent **séquentiellement**. La sortie de chaque workflow est ajoutée au contexte de la carte avant le démarrage du suivant.
3. Si un workflow échoue, la chaîne s'arrête : les maillons restants sont ignorés et la carte devient **rouge**.
4. Lorsque chaque maillon réussit, la carte devient **verte**. Pendant l'exécution de la chaîne, la carte pulse en **ambre** ; une exécution mise en pause pour revue humaine affiche un état ambre statique.

Les exécutions sont enregistrées dans l'[Historique des exécutions](../reference/execution-history.md) avec la source de trigger `board`, et chaque carte conserve sa propre liste d'exécutions avec les sorties et erreurs par workflow. Ouvrez une carte pendant qu'un workflow s'exécute et choisissez **Open live** à côté de l'exécution pour rattacher l'éditeur à cette exécution précise. La même animation de canvas, les logs Debug incrémentaux et le résultat final apparaissent sans démarrer une seconde exécution.

## Ce que les workflows reçoivent

La chaîne transmet un payload standard comme entrée du workflow. Lisez-le avec les
[expressions](../reference/expression-dsl.md) habituelles telles que `$input.card.title` :

```json
{
  "triggered_by": "board",
  "rerun": false,
  "card": {
    "id": "…",
    "title": "Write launch email",
    "content": "Draft the launch email for the beta",
    "metadata": { "attachments": [{ "name": "brief", "url": "…" }] },
    "comments": [{ "author": "user", "content": "…", "created_at": "…" }],
    "history": [{ "kind": "event", "content": "…", "created_at": "…" }],
    "previous_outputs": [{ "workflow_name": "…", "output": {}, "finished_at": "…" }]
  },
  "board": { "id": "…", "name": "…" },
  "move": { "from_column": "Backlog", "to_column": "Planning" },
  "chain": { "position": 0, "length": 2, "previous_workflow_outputs": [] }
}
```

- `comments` — tous les commentaires de la carte, du plus ancien au plus récent.
- `history` — la chronologie complète de l'activité (commentaires, déplacements, sorties), limitée aux
  200 entrées les plus récentes.
- `previous_outputs` — les sorties des exécutions terminées précédemment (colonnes précédentes et
  tours de suivi).
- `chain.previous_workflow_outputs` — les sorties des maillons précédents de la chaîne
  *en cours*.
- Lors des tours de suivi, `move` vaut `null` et `rerun` vaut `true`.

## La boucle de planification (tours de suivi)

Un schéma courant consiste à placer un workflow de planification sur la **deuxième colonne** (nommée
par défaut Planning — le nom importe peu ; c'est l'emplacement qui compte). Ce workflow enrichit la
carte et pose des questions de suivi :

1. Déplacez une carte dans la deuxième colonne — le workflow écrit un plan enrichi et ses
   questions sur la carte sous forme de sortie.
2. Répondez dans le fil de commentaires de la carte. La réponse libère la carte : elle passe à la
   colonne suivante, qui la prend en charge avec la réponse en contexte. La chaîne de la deuxième colonne
   n'est pas exécutée à nouveau.
3. Pour améliorer le plan sur place, appuyez sur **Run follow-up round**. La même
   chaîne s'exécute à nouveau avec tout le contexte accumulé, puis la carte attend dans cette colonne
   jusqu'à ce que vous ajoutiez un commentaire pour la libérer.

Le point de contrôle de planification est positionnel, et non basé sur le nom : la colonne la plus à gauche et la colonne
immédiatement à sa droite ne passent jamais à la suite d'elles-mêmes — elles exécutent leur chaîne et attendent
là pour vous (un commentaire libère la deuxième colonne). À partir de la troisième colonne, une
chaîne réussie fait avancer la carte vers la droite d'elle-même, jusqu'à la dernière
colonne. Renommer ou supprimer le libellé « Planning » par défaut ne change pas quel emplacement
constitue le point de contrôle. Une carte ne peut avoir qu'une seule exécution active à la fois.

## Human-in-the-Loop et questions Codex

Si un workflow de chaîne se met en pause — sur un nœud
[Human-in-the-Loop](../reference/human-in-the-loop.md), sur un outil HITL d'un agent, ou parce qu'un nœud
[Codex](../nodes/codex-node.md) a besoin de plus d'informations — l'exécution est conservée comme en attente et la carte affiche
l'état en attente ambre. Chaque pause conserve sa propre surface de réponse : un lien de revue HITL pour HITL, l'écran
de suivi Codex pour Codex.

Une fois que vous avez répondu, la chaîne reprend d'elle-même : le workflow en pause se termine, sa sortie
arrive sur la carte, le reste de la chaîne de cette colonne s'exécute, et la carte avance comme d'habitude.
Si l'exécution reprise échoue, la carte devient rouge et les maillons restants sont ignorés.

## Voir aussi

- [Workflows](./workflows-tab.md)
- [Historique des exécutions](../reference/execution-history.md)
- [Expression DSL](../reference/expression-dsl.md)
- [Human-in-the-Loop](../reference/human-in-the-loop.md)

- **Advance cards automatically** in the board settings is on by default. Turn it off for
  a plain team task board: cards then stay in the column people put them in, and column
  workflows still run when a card enters their column.
- You can also manage the board from the [Chat tab](./chat-tab.md) or any MCP client; see
  [From Chat and MCP](#from-chat-and-mcp).

## Card details

Card details open in a wide dialog on desktop and fit the viewport on phones.

L'ouverture d'une carte met à jour l'adresse en `/b/<board-id>/cards/<card-id>`. Copiez cette URL pour revenir à la carte ou la partager avec une personne ayant accès au board. Le dernier segment est l'UUID que le [nœud Heym](../nodes/heym-node.md#board-reads) utilise dans **Get Board Card by ID**.
Use **Preview** beside **Description** to view Markdown formatting, including unsaved
edits. Choose **Edit** to return to the source text, then **Save description** to keep
your changes. Label chips use brighter text in dark mode; hover over a shortened label
to read its full name.

Open a card to set its **Details**:

- **Assignee** — anyone who can open the board: its owner, and the people and team
  members it is shared with.
- **Priority** — Urgent, High, Medium or Low.
- **Due date** — the card shows it as a chip, amber when it is due today and red when it
  is overdue.
- **Labels** — up to ten short labels, such as a client or a project.

Column workflows receive these fields in the card's `metadata` (`assignee_user_id`,
`priority`, `due_date`, `labels`).

If someone else changes the card while you edit it, saving shows a notice and loads their
version instead of overwriting it. An open board checks for changes made elsewhere (by a
teammate, in Heym Work, from Chat or MCP) every few seconds and redraws.

Moving a card that waits for a review asks first: the move cancels that review. A move
never approves a review; reviews are approved only from the review itself.

## From Chat and MCP

The [Chat tab](./chat-tab.md), Heym Work's chat, and any MCP client through `heym_chat`
can manage boards in plain language, with the same permissions as the Board tab:

- list boards, read a board's columns and cards, and list cards across boards filtered by
  assignee ("my tasks"), column, priority, due date (overdue, today, this week), label or
  review state;
- create a board (Chat turns off automatic advancing for a plain task board), rename it or
  change its settings, and delete it after you confirm its name (owner only). A board Chat
  creates uses the chat's credential and model as its Agentic Kanban Model; ask Chat to
  give its model to one of your boards that has none, such as a board made before this;
- add, rename, reorder and delete columns;
- add, edit, assign, move, reorder and delete cards;
- comment on a card, as you. A comment on a card waiting at the planning step answers its
  agent's questions, and the card moves on, as in the card's own comment box. A comment
  never approves a review.
