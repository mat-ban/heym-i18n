# Onglet Bases vectorielles

L'onglet **Bases vectorielles** gère les bases vectorielles utilisées par les nœuds [RAG](../nodes/rag-node.md). Créez des bases, téléversez des documents et partagez-les avec votre équipe.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Regarder la démo des bases vectorielles</a></p>

## Création d'une base vectorielle

1. Cliquez sur **Nouvelle base vectorielle**
2. Saisissez un nom et une description facultative
3. Sélectionnez un **identifiant** de base vectorielle – *RAG: Qdrant + OpenAI* (serveur Qdrant externe), *RAG: Psql + OpenAI* (base de données Postgres propre à Heym via pgvector), ou *RAG: Custom Embeddings* (tout endpoint d'embedding compatible OpenAI, ciblant l'un ou l'autre backend). L'identifiant détermine le backend de la base.
4. Définissez éventuellement un nom de collection personnalisé (auto-généré par défaut)
5. Enregistrez

> Le backend d'une base est fixé par son identifiant au moment de la création. Dans un nœud RAG, la liste déroulante **Database** filtre les bases selon le backend correspondant.

## Téléversement de documents

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documents Word** – le corps est lu dans l'ordre : paragraphes, lignes de tableau, contrôles de contenu et zones de texte. Les modifications suivies comptent comme acceptées. En-têtes, pieds de page, notes de bas de page et commentaires sont exclus
- **Classeurs Excel** – chaque feuille de calcul est lue. Sa première ligne non vide nomme les colonnes, et chaque ligne suivante devient un chunk, `Column: value | Column: value`, comme une ligne CSV. Chaque chunk conserve son `sheet` et son numéro de `row` tels qu'Excel les affiche. Une colonne sans nom est désignée par sa lettre, et les formules sont lues comme la dernière valeur enregistrée par Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Gestion des doublons** – Choisissez de remplacer ou d'ignorer les noms de fichiers en doublon
- **Progression** – La progression du téléversement est affichée pendant l'ingestion

Une image sans texte lisible, un document Word ou un classeur Excel sans texte, un fichier audio sans parole et un fichier binaire d'un autre type sont refusés avec un message.

## Gestion du contenu

- **Consulter les éléments** – Visualisez les groupes sources et le nombre de documents par base. Les fichiers téléversés sont regroupés
  sous leur nom de fichier ; les documents qu'un [nœud RAG](../nodes/rag-node.md) a stockés sans
  `source` propre sont regroupés sous **Added workflow: _name_**, indiquant le workflow qui
  les a écrits
- **Supprimer des sources** – Retirez des fichiers ou des groupes sources spécifiques d'une base, y compris
  tout ce qu'un workflow a ajouté
- **Modifier la base** – Changez le nom, la description ou l'identifiant
- **Rechercher** – `POST /api/vector-stores/{id}/search` avec une `query` (et une `limit` de 1 à 20,
  5 par défaut) renvoie les chunks qu'une recherche de nœud RAG renverrait, meilleure correspondance en premier, chacun avec son
  score et sa source. L'écran RAG de Heym Work l'utilise pour tester la récupération

## Partage

Le propriétaire partage un store avec des utilisateurs par e-mail ou avec une équipe, et choisit une permission pour chaque partage :

| Permission | Ce que l'utilisateur peut faire |
|------------|----------------------|
| **Read** | Voir le store et ses documents, le rechercher et l'utiliser dans les opérations RAG `search` |
| **Write** | Tout ce que permet Read, plus téléverser des documents, supprimer des documents et des chunks, ignorer les téléversements d'arrière-plan échoués et exécuter les opérations RAG `insert`, `upsert` et `delete` |

Modifier la permission d'un partage depuis la liste déroulante de la boîte de dialogue, ou supprimer le partage
Renommer, supprimer et partager le store restent réservés au propriétaire
Les partages créés avant l'existence des permissions sont **Read**
Un utilisateur qui atteint un store par plusieurs partages obtient le plus fort
Les stores partagés affichent leur permission sur la carte (**Shared · Read** ou **Shared · Write**)
`POST /api/vector-stores/{id}/shares` et `/team-shares` acceptent `permission` (`read` ou `write`, par défaut `read`) ; reposter un utilisateur ou une équipe existant met à jour sa permission

## Depuis Chat et MCP

[Chat](./chat-tab.md), le Chat de Heym Work, l'[outil MCP](./mcp-tab.md) `heym_chat` et [A2A](../reference/a2a.md) traitent vos vector stores comme des bases de connaissances :

- **Poser une question** – Lorsque le nom ou la description d'un store correspond à une question, par exemple « que dit notre politique de remboursement à propos des produits numériques ? », Chat recherche dans ce store avant d'exécuter un workflow et répond à partir des chunks correspondants, en nommant les documents utilisés. Il peut interroger jusqu'à cinq stores en une étape et le signale lorsque aucun ne couvre la question
- **Lister les stores et les documents** – Demandez quelles bases de connaissances vous avez, ou quels documents se trouvent dans l'une d'elles ; Chat liste chaque document avec son nombre de chunks
- **Accès** – Chat atteint les stores que vous possédez et ceux partagés avec vous directement ou via une équipe, et les interroge via le même endpoint de recherche que Heym Work
- **Les descriptions comptent** – Chaque tour montre à Chat le nom et les 200 premiers caractères de la description de jusqu'à 50 stores (il liste les autres sur demande), donc une courte description de ce que contient un store l'aide à choisir le bon

## Utilisation dans les workflows

Dans un [nœud RAG](../nodes/rag-node.md), sélectionnez la base vectorielle par son nom. Le nœud récupère les chunks pertinents et enrichit le contexte du LLM avec ceux-ci.

## Voir aussi

- [Onglet Identifiants](./credentials-tab.md) – Configuration des identifiants de base vectorielle (Qdrant, Postgres ou embeddings personnalisés)
- [Nœud RAG](../nodes/rag-node.md) – Référence du nœud
- [Onglet Workflows](./workflows-tab.md) – Créez des workflows utilisant le RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guide compact des pages du tableau de bord
