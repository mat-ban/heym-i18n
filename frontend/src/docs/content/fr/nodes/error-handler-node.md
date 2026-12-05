# Error Handler

Le nœud **Error Handler** intercepte les erreurs provenant de n'importe quel nœud du workflow. Lorsqu'il est présent, il s'exécute automatiquement dès qu'un nœud échoue. Aucune connexion entrante n'est nécessaire : il est déclenché par le moteur du workflow.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 0 (déclenché en cas d'erreur) |
| Sorties | 1 |
| Sortie | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, et `$nodeLabel.message` lorsque `message` est défini |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `label` | string | Identifiant du nœud (camelCase) |
| `message` | expression | Facultatif. Valeur par défaut (préremplie sur le canvas) : `$error.message`. Son texte est ajouté à la sortie sous le nom `message`. À l'intérieur, `$error.message`, `$error.node_label`, `$error.node_type` et `$error.node_id` décrivent l'échec |

## Contexte d'erreur

Lorsque l'Error Handler s'exécute, les champs suivants sont disponibles :

| Champ | Description |
|-------|-------------|
| `$errorHandler.error.message` | Chaîne du message d'erreur |
| `$errorHandler.error.node_label` | Libellé du nœud qui a échoué |
| `$errorHandler.error.node_type` | Type du nœud en échec |
| `$errorHandler.error.node_id` | ID du nœud qui a échoué |

## Cas d'usage

- Envoyer des notifications [Telegram](./telegram-node.md), [Slack](./slack-node.md) ou [Send Email](./send-email-node.md) en cas d'échec
- Journaliser les erreurs vers des systèmes externes
- Renvoyer une réponse d'erreur personnalisée via [Output](./output-node.md)

Un seul Error Handler par workflow.

## Exemple

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Connectez-le à Output pour une réponse d'erreur personnalisée :
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Ou connectez-le à Slack pour les notifications :
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Voir aussi

- [Node Types](../reference/node-types.md) – Aperçu de tous les types de nœuds
- [Telegram Node](./telegram-node.md) – Notifier en cas d'erreur
- [Slack Node](./slack-node.md) – Notifier en cas d'erreur
- [Send Email Node](./send-email-node.md) – Alertes par e-mail
- [Throw Error Node](./throw-error-node.md) – Erreurs intentionnelles
