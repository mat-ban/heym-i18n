# Sortie de graphique

Le nœud **Sortie de graphique** est le nœud terminal d'un workflow de [widget de tableau de bord](../tabs/dashboard-tab.md). Il prend les lignes produites par les nœuds en amont et les transforme en un payload de graphique standardisé que le tableau de bord affiche.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 1 |
| Sorties | 0 (terminal) |
| Sortie | Payload de graphique standardisé |

Placez ce nœud **en dernier** dans un workflow de widget de tableau de bord. Pour les relations d'entités, le nœud précédent produit un objet graphe (voir [Entity relationships](#entity-relationships-db)). Les autres graphiques pilotés par les données utilisent un tableau d'objets ligne, par exemple :

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Lorsque vous ne disposez que de données d'exemple (sans source réelle), produisez ces lignes avec un nœud **Set** en utilisant `$array(dict(...), dict(...))` — par exemple `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. N'utilisez **pas** `${...}` ni de littéraux d'objet `{...}` bruts ; Heym construit les objets uniquement avec `dict(key=value)`.

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `label` | string | Identifiant du nœud (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` ou `hitl` |
| `orientation` | string | `vertical` ou `horizontal` (graphiques à barres uniquement) |
| `dataPath` | string | Chemin pointé vers le tableau de lignes (ou objet graphe pour `erDiagram`) dans la sortie en amont (par ex. `data` ou `result.items`). Laissez vide pour une détection automatique. |
| `labelField` | string | Clé de ligne utilisée comme libellé de catégorie (pie/bar/line) |
| `valueField` | string | Clé de ligne utilisée comme valeur numérique (pie/bar/line/numeric/gauge) |
| `series` | array | Définition optionnelle multi-séries `[{ "name": "Sent", "field": "sent" }]` pour bar/line (remplace `valueField`) |
| `columns` | array | Liste optionnelle de colonnes pour `table` (par défaut, les clés de la première ligne) |
| `statusColumn` | string | Colonne facultative de `table` affichée sous forme de [puces de statut](#status-chips) colorées. Elle doit faire partie des colonnes affichées. |
| `statusTones` | object | Correspondance facultative entre une valeur de statut et une teinte (`success`, `attention`, `failure`, `waiting`, `neutral`) pour les valeurs non couvertes par les valeurs par défaut |
| `linkColumn` | string | Colonne `table` facultative dont les cellules contiennent une URL, affichée sous forme de [bouton de lien](#link-buttons) qui l'ouvre dans un nouvel onglet. Elle doit faire partie des colonnes affichées. |
| `linkLabel` | string | Texte facultatif du bouton de lien. S'il est vide, le bouton n'affiche qu'une icône de lien. |
| `xField` / `yField` | string | Clés de ligne pour les axes numériques X et Y (scatter) |
| `min` / `max` | number | Plage numérique pour `gauge` (par défaut `0` / `100`) |
| `unit` | string | Unité optionnelle affichée à côté d'une valeur `numeric` ou `gauge` |
| `text` | string | Message markdown statique pour le type de graphique `text` (aucune expression). Laissez vide et définissez `valueField` pour afficher un message dynamique issu des données en amont. |
| `html` | string | Modèle HTML pour le type de graphique `html`. Les expressions `$nodeLabel.field` sont remplies comme dans le [mappeur de sortie HTML](./html-output-mapper-node.md). Laissez vide et définissez `valueField` pour afficher du HTML produit en amont. |
| `title` | string | Titre de graphique optionnel |
| `hitlWorkflowId` | string | `hitl` uniquement. Affiche uniquement les revues de ce workflow. Si le champ est vide, le widget affiche toutes les revues. |
| `hitlNodeId` | string | `hitl` uniquement. Restreint `hitlWorkflowId` à une étape : un Agent avec revue humaine, ou une étape Slack d'approbation, de boutons ou de formulaire. |

### Expressions dans les paramètres

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` et `linkLabel` acceptent des références `$`, remplies à l'exécution du widget, tout comme `html`. Par exemple `"title": "Orders for $page.record"` sur une page de détail, ou un `max` de jauge défini sur `$stats.target` depuis un nœud Set en amont nommé `stats`, qui est toujours lu comme un nombre. Un texte qui n'est pas une référence, comme `$5` ou `$PATH`, reste tel quel.

`text` est l'exception : c'est un message markdown statique qui n'accepte aucune expression, car les cases à cocher d'un widget texte le modifient. Pour afficher un message construit en amont, laissez `text` vide et définissez `valueField`.

## Types de graphiques

- **bar / line / area / pie** — graphiques catégoriels pilotés par `labelField` + `valueField` (ou `series` pour les bar/line/area multi-séries). `area` est un graphique de tendance rempli.
- **table** — lignes brutes affichées sous forme de tableau défilable à l'aide de `columns`. Une colonne peut être affichée sous forme de [puces de statut](#status-chips) et les lignes peuvent ouvrir une [page de détail](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — une valeur KPI unique issue de la première ligne, avec une `unit` optionnelle.
- **gauge** — une valeur unique affichée sur une plage `min`–`max` (par ex. un pourcentage). Utilise `valueField`.
- **scatter** — points X/Y issus de `xField` et `yField` pour des graphiques de corrélation.
- **proportion** — une barre horizontale unique divisée en parts avec une légende en pourcentage (par ex. une répartition linguistique). Utilise `labelField` + `valueField`.
- **barGauge** — une jauge horizontale par ligne avec un dégradé rouge→vert et une valeur (par ex. l'espace disque libre). Utilise `labelField` + `valueField`, avec `unit` et `max` optionnels (par défaut, la valeur de ligne la plus élevée).
- **gantt** — plannings de tâches avec dates, progression et dépendances ; voir [Plannings Gantt](#gantt-schedules).
- **erDiagram** — entités de base de données, champs, clés et relations ; voir [Entity relationships](#entity-relationships-db).
- **text** — un message markdown (par ex. une note de statut comme « Dernière exécution à 19:47 »). Placez le markdown dans `text` pour un message statique, ou laissez `text` vide et définissez `valueField` pour afficher une chaîne produite en amont. Prend en charge les titres, le gras/l'italique, les [listes](../nodes/chart-output-node.md#interactive-task-lists), les liens et le code en ligne.
- **html** : votre propre HTML, CSS et JavaScript, affiché dans un cadre sandboxé ; voir [widgets HTML](#html-widgets).
- **hitl** — un carrousel de vos revues humaines en attente. L'en-tête affiche `1/n pending` ; la flèche gauche est désactivée sur la première carte et la flèche droite sur la dernière. Le nom du workflow ouvre cette exécution sur le canvas. **Approve**, **Request changes** et **Reject** la résolvent, et l'icône d'historique à côté du titre du widget ouvre cette exécution dans la boîte de dialogue d'historique sur la même page. Ce type de graphique ignore les lignes en amont, de sorte que le workflow du widget se compose uniquement du nœud Sortie de graphique. Chaque personne connectée voit les revues des workflows dont elle est propriétaire. Choisissez un **Workflow** (et **Select agent** lorsqu'il comporte plusieurs étapes de revue) dans les propriétés du nœud ou dans les paramètres du widget pour afficher à la place les revues de ce workflow, pour toutes les personnes qui peuvent l'ouvrir ; voir [widgets HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Plannings Gantt

Choisissez **Gantt** (`gantt`) pour les plannings de projets et les chronologies de tâches. Définissez `dataPath` sur le tableau de tâches, par exemple `tasks`. Les lignes utilisent des noms de champs fixes :

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` et `end` acceptent des dates ou des horodatages ISO. Les valeurs sans fuseau horaire utilisent UTC ; les décalages horaires sont convertis en UTC. `end` doit être supérieur ou égal à `start`. `progress` est optionnel (0–100, valeur par défaut 0) ; `dependencies` contient les identifiants de tâches existantes. Les identifiants doivent être uniques. Survolez une tâche pour lire ses dates complètes, sa progression et ses dépendances. Les graphiques volumineux défilent dans le widget. 500 tâches au maximum sont acceptées.

Pour des données d'exemple, un mappage Set nommé `tasks` peut utiliser `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Connectez-le à Chart Output avec `chartType: "gantt"` et `dataPath: "tasks"`. Mappez les colonnes sources dans ces noms fixes à l'aide d'un nœud Set ; `labelField` et `valueField` ne sont pas utilisés.

### Entity relationships (DB)

Choisissez **Entity relationships (DB)** (`erDiagram`) pour les schémas de base de données et les liaisons d'entités. Définissez `dataPath` sur un **objet** graphe, tel que `graph`, contenant les deux tableaux :

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

Les champs comportent un `name`, un `type` optionnel et une `key` optionnelle (`PK`, `FK`, `PK/FK` ou vide). Les relations référencent des identifiants d'entités existants ; les champs optionnels `sourceField` et `targetField` ancrent la liaison aux champs nommés. `cardinality` accepte `one-to-one`, `one-to-many` (par défaut), `many-to-one` ou `many-to-many`. Les identifiants d'entités et les noms de champs dans chaque entité doivent être uniques. 100 entités, 100 champs par entité et 500 relations au maximum sont acceptés.

Avec un nœud Set, construisez `graph` à l'aide de `$dict(entities=array(dict(...)), relations=array(dict(...)))` ; utilisez `chartType: "erDiagram"` et `dataPath: "graph"`. Il s'agit d'une visualisation du schéma fourni ; elle n'inspecte pas automatiquement une base de données active.

Les deux types apparaissent dans **Ajouter un widget** avec un aperçu et dans le sélecteur de type de graphique du nœud sur le canevas. Heym Work peut proposer ces types lorsque vous décrivez un planning ou un schéma de base de données, en dessinant les tâches ou entités proposées avant que vous ne construisiez la page.

### Listes de tâches interactives

Utilisez la syntaxe de liste de tâches Markdown de type GitHub dans le champ statique `text` :

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Sur le [Dashboard](../tabs/dashboard-tab.md), les cases à cocher s'affichent sous forme de contrôles cliquables (compatibles mode sombre et mode clair). Le fait de cocher une case met à jour le champ `text` du workflow du widget (sur une page de détail, la liste de contrôle de cet enregistrement) et persiste après actualisation.

**Édition en ligne :** double-cliquez sur le libellé d'une tâche pour le modifier sur place. Appuyez sur Entrée ou cliquez ailleurs pour enregistrer ; appuyez sur Échap pour annuler. Effacez complètement le libellé pour supprimer cet élément de la liste.

**Liens dans les éléments de tâche :** lorsqu'un libellé contient un lien Markdown (`[title](url)`), cliquer sur le lien ouvre l'URL sans cocher la case. Cliquez ailleurs sur la ligne pour basculer l'état.

**Texte statique uniquement :** l'interactivité nécessite la syntaxe de liste de tâches GFM (`- [ ]` / `- [x]`). Les messages de statut dynamiques simples, sans éléments de tâche, restent en lecture seule. Sur le tableau de bord ouvert sans enregistrement, lorsque le markdown provient de `valueField`, le premier basculement le copie dans le champ statique `text` afin que les modifications persistent.

**Sur une page de détail :** sur un tableau de bord ouvert avec un enregistrement (voir [Pages de détail](#detail-pages-pagerecord)), les cases cochées et les modifications sont enregistrées pour cet enregistrement uniquement. Le premier cochage d'un enregistrement part de ce que sa page affiche, y compris les cases déjà enregistrées dans `text` ; ensuite, l'enregistrement affiche sa propre liste de contrôle au lieu du markdown calculé, que celui-ci provienne de `text` ou de `valueField`. Les champs `text` et `valueField` du workflow ne changent pas, de sorte que le tableau de bord sans enregistrement et tous les autres enregistrements conservent leur affichage. Un enregistrement que personne n'a encore coché s'affiche comme avant.

Heym conserve ces listes de contrôle sur le nœud Sortie de graphique sous la forme `recordData`, une entrée par enregistrement (`{"ACME-1": {"text": "- [x] Call"}}`). Seuls les cochages et les modifications de cases l'écrivent : une sauvegarde depuis le canvas, un affinage par l'IA, une restauration ou l'historique des modifications conserve la valeur stockée, et le workflow lu par l'IA l'en exclut.

### Listes numérotées

Les widgets de texte affichent le Markdown en **préservant les numéros de ligne explicites**. Préfixez chaque ligne avec le numéro que vous souhaitez afficher (par ex. `9.`, `8.`, `7.`). Heym ne renumérote pas les lignes à votre place.

**Pourquoi des numéros explicites ?** Les listes ordonnées Markdown standard (`1.`, `2.`, `3.`) deviennent des listes HTML `<ol>`, qui ne comptent que **vers le haut** à partir du premier numéro. Une liste écrite sous la forme `9.` / `8.` / `7.` s'afficherait comme `9`, `10`, `11` dans un rendu Markdown classique. Préfixer chaque ligne avec le numéro souhaité évite ce problème.

**Listes décroissantes (par ex. du plus récent au plus ancien) :** construisez le Markdown dans une boucle de workflow et calculez le numéro d'affichage pour chaque élément :

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Schéma type :

1. Récupérez ou construisez un tableau d'éléments (par ex. HTTP → `body.videos`).
2. Effectuez une [Boucle](./loop-node.md) sur le tableau ; à l'intérieur du corps, utilisez une [Variable](./variable-node.md) avec `.add()` pour ajouter une ligne numérotée par itération.
3. Après la branche **done** de la boucle, utilisez [Set](./set-node.md) avec `join("\n")` sur le tableau accumulé (ou équivalent) pour produire une seule chaîne Markdown.
4. Pointez le `valueField` de **Chart Output** vers cette chaîne (ou définissez le `text` statique).

Exemple d'expression de ligne à l'intérieur de la boucle (libellé `processVideos`, éléments avec `title` et `id`) :

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown résultant :

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Pour une liste croissante simple commençant à 1, préfixez chaque ligne (`1.`, `2.`, `3.`) ou utilisez une boucle avec `$loop.index + 1`. Utilisez des [listes à puces](#interactive-task-lists) (`- item`) lorsque vous n'avez pas besoin de numéros.

## Widgets HTML

Choisissez **HTML** (`html`) pour une carte qu'aucun autre type de graphique ne dessine. Placez le balisage dans `html`. Ses expressions `$nodeLabel.field` se résolvent exactement comme dans un nœud [mappeur de sortie HTML](./html-output-mapper-node.md), de sorte qu'un modèle passe d'une page à un widget sans modification. Pour afficher du HTML produit en amont, comme la réponse d'un nœud [LLM](./llm-node.md), laissez `html` vide et définissez `valueField` (avec `dataPath` lorsque les lignes sont imbriquées).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Sortie d'action

La Sortie de graphique HTML initiale possède une connexion **Action** sur la droite. Connectez-la à la première étape qui doit s'exécuter lorsqu'une personne interagit avec la carte. Les nœuds Sortie de graphique atteints via cette branche doivent utiliser le type HTML et terminer leurs chemins.

Pour une carte étiquetée `colorChanger`, câblez **Action → Switch**. Connectez le cas `color_change` à **HTTP → Chart Output (HTML)** et le cas `redraw` directement à sa propre Sortie de graphique HTML. Dans le modèle HTML, envoyez l'événement depuis le gestionnaire de clic de votre bouton.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` est un texte que vous choisissez, jusqu'à 1 024 caractères. Placez un **Switch** immédiatement après la connexion Action et utilisez `$colorChanger.message` pour router des messages tels que `color_change` et `redraw` vers leurs propres chemins.
- `data` peut être un objet, un tableau, une chaîne, un nombre, un booléen ou `null`. Lisez-le comme `$colorChanger.data`, ou utilisez `$colorChanger.data.color` pour une propriété. Appelez `window.heym.action(null, data)` pour envoyer des données seules. Le serveur accepte jusqu'à 64 Kio de données JSON.
- Le [nœud HTTP](./http-node.md) exécute la requête sur le serveur avec les identifiants du workflow. Une Sortie de graphique HTML peut afficher la réponse à l'aide de `$request.body` si le nœud HTTP est nommé `request`. Les boutons du HTML renvoyé envoient des événements à la connexion Action du graphique initial. Une branche qui ne renvoie aucun HTML laisse la carte telle quelle.

Dans le JSON du workflow, définissez `sourceHandle` sur l'arête sortant du nœud HTML initial.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

La branche Action ne démarre que sur une action. L'ouverture ou l'actualisation du tableau de bord exécute le rendu initial. Chaque action démarre une nouvelle exécution en utilisant l'accès au workflow du propriétaire du tableau de bord. La réponse de l'action est affichée au spectateur qui l'a envoyée. Sur une page de détail, la branche reçoit également `$page.record`. Traitez le message et les données comme une entrée du spectateur.

### Sandbox

Le tableau de bord affiche le HTML dans un `<iframe sandbox="allow-scripts">` avec sa propre Content Security Policy. Le contenu du widget peut provenir de données contrôlées par quelqu'un d'autre, comme une ligne de table, une réponse HTTP ou une réponse LLM, de sorte que le cadre le tient à l'écart de la personne qui consulte le tableau de bord :

| Fonctionne | Bloqué |
|-------|---------|
| `<style>`, `<script>` et SVG en ligne | Les cookies, le localStorage et la session de Heym : le cadre a une origine opaque |
| Styles, scripts, images et polices via des URL `https:` et `data:` | `fetch`, XHR, WebSocket, EventSource et balises beacon |
| Liens, qui s'ouvrent dans un nouvel onglet (URL http(s) et chemins internes à Heym uniquement) | Formulaires, popups, dialogues, téléchargements et navigation dans l'onglet Heym |
| Animations et minuteurs | Cadres imbriqués, workers, plugins et `<base>` |

Le cadre obtient ses valeurs initiales via des expressions telles que `$stats.open`. Une [branche Action](#action-output) peut fournir du HTML mis à jour après une interaction sur le tableau de bord Heym. Le cadre suit le thème clair ou sombre du tableau de bord via `color-scheme`, a un arrière-plan transparent et défile lorsque le contenu est plus haut que le widget. Les mêmes règles de sandbox s'appliquent sur les pages [Heym Work](../reference/heym-work.md).

## Puces de statut

Une `table` peut afficher une colonne sous forme de puces colorées. Définissez **Status column** dans les propriétés du nœud (ou `statusColumn` dans le DSL) sur le nom d'une colonne. Chaque valeur reçoit l'une des cinq teintes, et les termes courants en reçoivent une sans configuration :

| Teinte | Mots par défaut |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | tout le reste |

La correspondance ignore la casse, `_` et `-`, de sorte que `IN_PROGRESS` et `in-progress` donnent tous deux `waiting`. Ajoutez **Status tones** pour d'autres valeurs ; une entrée remplace la valeur par défaut pour ce statut :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

Le serveur résout chaque valeur vers sa teinte, de sorte que Heym et Heym Work affichent les mêmes couleurs.

## Boutons de lien

Une `table` peut transformer une colonne en boutons qui ouvrent un lien. Définissez **Link column** dans les propriétés du nœud (ou `linkColumn` dans le DSL) sur une colonne dont les cellules contiennent une URL, et éventuellement **Link button text** (`linkLabel`). Chaque cellule devient un bouton qui ouvre son URL dans un nouvel onglet. Sans texte de bouton, celui-ci n'affiche qu'une icône de lien :

| Valeur de la cellule | Ouvre |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Un autre site, dans un nouvel onglet |
| `/dashboards` | Une page de Heym, dans un nouvel onglet |

Seules les adresses `http://` et `https://` ainsi que les chemins commençant par un seul `/` deviennent des boutons. Toute autre valeur, comme `javascript:` ou `//host`, reste du texte brut, et une cellule vide n'affiche rien.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

Le bouton fonctionne à côté d'un [lien de ligne](../tabs/dashboard-tab.md#detail-pages) : un clic sur le bouton ouvre son lien dans un nouvel onglet, et un clic ailleurs sur la ligne ouvre toujours la page de détail.

## Pages de détail : `$page.record`

Un tableau de bord ouvert avec `?record=<value>` exécute chaque Workflow de widget avec cette valeur dans `$page.record`. Un lien de ligne de tableau ouvre une telle page ; voir [Pages de détail](../tabs/dashboard-tab.md#detail-pages). Sur un tableau de bord ouvert sans enregistrement, ainsi que dans la boîte de dialogue d'expression, `$page.record` vaut null. Un nœud nommé `page` a priorité sur cette valeur.

Utilisez-la pour récupérer l'enregistrement précis concerné par la page, par exemple dans un nœud [HTTP](./http-node.md) :

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` est la valeur même de la ligne cliquée, telle que `V-1002`, et non un objet contenant des champs. Pour trouver cet enregistrement dans une [DataTable](./datatable-node.md), filtrez sa colonne d'enregistrement par cette valeur : opération `find` avec le filtre `{"vendor_id": "$page.record"}`. Un chemin tel que `$page.record.id` ne résout rien ; un widget généré ou affiné par l'IA supprime donc ces sous-champs et lit directement `$page.record`.

La valeur provient d'une URL que n'importe qui peut modifier. Le tableau de bord n'accepte que les valeurs conformes au format d'enregistrement (lettres, chiffres, `-`, `_` et `.` par défaut), mais traitez-la néanmoins comme une entrée non fiable : passez-la là où le nœud échappe les valeurs, comme un paramètre de requête HTTP ou une valeur de filtre [DataTable](./datatable-node.md) ou ClickHouse, et ne construisez jamais de texte de requête par concaténation de chaînes. Les widgets s'exécutent toujours au nom du propriétaire du tableau de bord, quelle que soit la personne qui ouvre la page.

## Comment les données sont résolues

1. Si `dataPath` est défini, le nœud suit ce chemin pointé dans la sortie en amont.
2. Sinon, il recherche un tableau : une liste de premier niveau, un tableau `data`, ou le premier champ de type liste.
3. Les lignes provenant directement d'un nœud [Data Table](./datatable-node.md) (`{id, data, created_at}`) sont lues avec leurs colonnes au premier niveau à côté de `id`, de sorte que `labelField`, `valueField` et `columns` désignent directement les colonnes de la table.
4. Pour `table`, chaque ligne devient une ligne de tableau en utilisant `columns` (ou les clés de la première ligne). Avec `statusColumn`, le Payload transporte également la teinte associée à chaque valeur de cette colonne, et avec `linkColumn` il transporte la colonne de lien et le texte du bouton.
5. Pour `numeric` et `gauge`, la valeur provient de `valueField` sur la première ligne (ou du premier champ numérique).
6. Pour `scatter`, chaque ligne devient un point `[xField, yField]`.
7. Pour `text`, le message est extrait de `valueField` sur la première ligne lorsqu'il est défini, sinon de la configuration statique `text` (ou, à défaut, du premier champ de type chaîne de la première ligne).
8. Pour `html`, le balisage est le modèle `html` lorsqu'il est défini, sinon `valueField` sur la première ligne. Contrairement à `text`, il ne se rabat jamais sur un autre champ de type chaîne.

## Exemple

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (valeur unique vs. une plage) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (points X/Y) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proportion (une barre segmentée par part + légende en pourcentage) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (tendance multi-séries remplie) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (jauge à dégradé par ligne avec valeurs) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (un message markdown statique — aucune ligne en amont requise) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (dynamique — la chaîne du message est produite en amont et récupérée via `valueField`) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (une carte personnalisée ; les valeurs proviennent d'expressions en amont) :

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Exemples de prompts IA

Lors de la génération d'un widget avec l'**IA**, des prompts comme ceux-ci correspondent directement à chaque type :

- **Bar** — « Affichez le chiffre d'affaires mensuel des 6 derniers mois sous forme de graphique à barres verticales avec des données d'exemple. »
- **Line** — « Tracez les utilisateurs actifs quotidiens sur les 14 derniers jours sous forme de graphique en courbes. »
- **Area** — « Affichez l'utilisation de la mémoire et du CPU sur les dernières 24 heures sous forme de graphique en aires avec deux séries. Utilisez des données d'exemple. »
- **Pie** — « Décomposez le statut d'exécution (succès, erreur, annulé) sous forme de graphique circulaire. »
- **Table** — « Affichez les 10 principaux workflows par nombre d'exécutions sous forme de tableau défilable avec les colonnes nom et exécutions. Utilisez des données d'exemple. »
- **Numeric** — « Affichez le total des exécutions de workflows du jour sous forme d'un KPI unique avec l'unité 'runs'. Utilisez des données d'exemple. »
- **Gauge** — « Affichez l'utilisation actuelle du CPU sous forme de jauge de 0 à 100 pour cent. »
- **Scatter** — « Tracez la latence des requêtes en fonction de la taille du payload sous forme de graphique en nuage de points avec des données d'exemple. »
- **Proportion** — « Affichez mes langages les plus utilisés sous forme de barre de proportion : Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Utilisez des données d'exemple. »
- **Bar gauge** — « Affichez l'espace disque libre par volume (sda1 à sda7) sous forme de bar gauge en GB. Utilisez des données d'exemple. »
- **HTML** : « Ajoutez une carte HTML avec un arrière-plan dégradé qui affiche l'état de préparation de la release à 86 % avec une barre de progression et 12 vérifications réussies sur 14. Utilisez des données d'exemple. »
- **Text** — « Ajoutez un widget texte avec une liste de contrôle markdown (un élément coché, deux non cochés), ou listez les 5 dernières vidéos de tutoriel par ordre décroissant (de 5. à 1.) avec des liens YouTube — préfixez chaque ligne par un numéro explicite (`5. Title`, `4. Title`, …). »

## Voir aussi

- [Onglet Dashboard](../tabs/dashboard-tab.md) — construire et organiser les widgets
- [Nœud Output](output-node.md) — nœud terminal pour les workflows classiques
