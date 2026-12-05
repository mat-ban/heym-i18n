# Chiffrement de l'historique des exécutions

Le chiffrement de l'historique des exécutions conserve au repos les entrées, sorties et résultats des nœuds des exécutions d'un workflow sous forme chiffrée. Personne ne les voit par défaut, y compris le propriétaire du workflow et les administrateurs d'instance. Lorsque quelqu'un a besoin d'une exécution, il la déverrouille dans l'[historique des exécutions](./execution-history.md), le serveur la déchiffre pour cette requête unique, et le déverrouillage est écrit dans le [journal d'audit](./audit.md).

## Quand l'utiliser

Utilisez-le pour les workflows de production dont les exécutions transportent des données que les gens ne devraient pas parcourir : données personnelles issues de formulaires, de chats et de boîtes de réception, étapes RH et paie, dossiers de patients ou de clients, détails de paiement. Le workflow continue de s'exécuter et conserve son historique ; seul le contenu est scellé, et son ouverture est une décision enregistrée plutôt qu'un clic à la portée de tous.

Le rapport [Analyse de Workflow](./workflow-analysis.md) suggère de l'activer lorsqu'un workflow semble traiter des données personnelles ou être partagé avec d'autres personnes.

## L'activer

Ouvrez le workflow, désélectionnez tous les nœuds et activez **Encrypt run history** dans le panneau **Properties** au niveau du workflow. Seul le propriétaire du workflow peut le modifier ; les collaborateurs voient son état. Chaque modification est auditée sous `workflow.run_history_encryption` avec `enabled=true` ou `enabled=false`.

Le paramètre s'applique à partir de ce moment :

- Les exécutions écrites tant qu'il est activé sont chiffrées, quel que soit leur déclencheur : webhooks, triggers, cron, MCP, le Portal, les boards, les widgets de dashboard et les exécutions de test dans l'éditeur sur le canvas.
- Les exécutions de sous-workflow démarrées par une exécution chiffrée sont également chiffrées.
- Le désactiver ne déchiffre rien. Les exécutions enregistrées tant qu'il était activé restent chiffrées.

## Ce qui est stocké

| Partie de l'exécution | Stocké comme |
|-----------------|-----------|
| Entrées, sorties | Chiffrées |
| Sorties des nœuds, erreurs, appels d'outils, détails de revue | Chiffrés |
| Quels nœuds se sont exécutés, leur statut et leur durée | En clair, afin que les chronologies, l'analytique et les alertes continuent de fonctionner |
| Statut, heure de début, durée, trigger, instance | En clair, comme pour chaque exécution |

Tant qu'une exécution est en cours, la ligne de registre depuis laquelle les autres instances la lisent contient ses entrées et résultats de nœuds scellés de la même manière.

Une exécution qui attend dans une [file de simultanéité](./webhooks.md#concurrency-limit-and-queued-runs) ou passe par la [distribution de charge](./cluster.md) laisse aussi une ligne de file derrière elle. Ses entrées et la partie sorties de son résultat sont scellées avec la même clé, et l'instance qui l'exécute les déchiffre en mémoire.

Le paramètre couvre l'historique des exécutions. Les appels LLM et Agent sont aussi enregistrés sous forme de [traces](../tabs/traces-tab.md), qui sont conservées séparément de l'historique des exécutions.

Le chiffrement est AES-256-GCM. Chaque exécution est scellée avec une clé qui appartient au propriétaire du workflow et est dérivée d'un secret aléatoire conservé pour cet utilisateur. Le secret est enveloppé avec l'`ENCRYPTION_KEY` du serveur, n'est jamais renvoyé par une API et est rechiffré par la [rotation de clé](./security.md#rotating-the-key) comme les identifiants. Chaque texte chiffré est lié à sa propre exécution, de sorte qu'il ne peut pas être copié sur une autre.

## Déverrouiller une exécution

Les exécutions chiffrées affichent une icône de cadenas dans les deux boîtes de dialogue d'historique. En sélectionner une affiche **Encrypted run** à la place de ses données.

1. Cliquez sur **Unlock**.
2. Confirmez dans la boîte de dialogue. Elle vous indique que votre compte, le workflow, l'exécution et l'heure seront écrits dans le journal d'audit.
3. L'exécution s'ouvre avec ses entrées, sorties et résultats de nœuds pour le reste de la session.

Les boîtes de dialogue d'historique ne reçoivent jamais les données d'une exécution chiffrée avant son déverrouillage, elles ne transitent donc pas sur le réseau au préalable. Le déverrouillage nécessite au moins un accès en lecture au workflow et est audité sous `workflow.history_unlock` pour les propriétaires, les collaborateurs et les administrateurs de la même manière, avec les champs `permission` et `owned`. Un déverrouillage refusé est audité avec `outcome=denied`.

Une exécution verrouillée ne peut pas être amenée sur le canvas, ni par **Bring to Canvas** ni par un double-clic, avant d'être déverrouillée. Un lien d'exécution vers une exécution verrouillée demande d'abord **Open this encrypted run?**, et le confirmer constitue le même déverrouillage audité.

La recherche dans l'historique s'exécute sur le serveur, qui ne fait correspondre une exécution chiffrée qu'à son workflow, son statut et son trigger. Les exécutions que vous avez déverrouillées dans cette session sont aussi mises en correspondance par leur contenu, dans votre navigateur, dans les deux boîtes de dialogue d'historique.

## Suivre une exécution en cours

Lorsque le canvas s'attache à une exécution d'un tel workflow qui est toujours en cours ou en attente d'une [revue](./human-in-the-loop.md), via **Open live**, un lien d'exécution ou le fait de suivre quelqu'un, il demande d'abord **Watch this encrypted run?** (ou **Open this encrypted run?** pour une exécution en pause). Une exécution que vous avez démarrée dans l'éditeur et qui se met en pause pour revue le demande aussi avant que le canvas continue de la suivre. Rien n'est diffusé avant votre confirmation. La confirmation est auditée sous `workflow.live_run_unlock`, et l'exécution est ensuite diffusée avec ses entrées et résultats de nœuds, son résultat final compris. La personne qui a démarré une exécution dans l'éditeur la suit directement.

[Heym Work](./heym-work.md) affiche les exécutions chiffrées de la même manière dans Activity et le Quick Drawer, et les déverrouille via la même étape auditée.

## Ce qui ignore les exécutions chiffrées

Tout le reste de ce qui lit le contenu des exécutions exclut les exécutions chiffrées et indique combien il en a exclu :

| Lecteur | Comportement |
|--------|----------|
| Chat `get_workflow_run_history` (aussi `heym_chat` via MCP) | Liste les exécutions sans les chiffrées, ajoute `encrypted_runs_skipped` ; refuse le détail d'une exécution chiffrée |
| Chat `get_recent_executions` | Exclut les exécutions chiffrées, ajoute `encrypted_runs_skipped` |
| [Nœud Heym](../nodes/heym-node.md) **Get Execution History** | Exclut les exécutions chiffrées de `executions`, ajoute `encrypted_skipped` |
| URL de statut d'exécution et MCP `heym_execution_status` | Renvoient les sorties uniquement à l'appelant qui a démarré l'exécution, avec le `status_token` (MCP : `run_token`) renvoyé par sa réponse mise en file ; tous les autres reçoivent le statut avec `encrypted: true` et sans sorties |
| Entrées d'échantillon des [Évaluations](../tabs/evals-tab.md) | Utilise la dernière exécution non chiffrée |
| Recherche dans l'historique | Fait correspondre le nom du workflow, le statut et le trigger des exécutions chiffrées, jamais leur contenu |

Les décomptes et les durées incluent toujours les exécutions chiffrées, de sorte que l'[Analytics](../tabs/analytics-tab.md), les [Alertes](../tabs/alerts-tab.md) et les répartitions de statut restent inchangés. Le travail qui poursuit une exécution en pause, comme une reprise [Human-in-the-Loop](./human-in-the-loop.md) ou une chaîne [Board](../tabs/board-tab.md), déchiffre sur le serveur pour continuer et ne montre jamais les données.

## Voir aussi

- [Historique des exécutions](./execution-history.md)
- [Journalisation d'audit](./audit.md)
- [Sécurité](./security.md)
- [Analyse de Workflow](./workflow-analysis.md)
