# RabbitMQ

Le nœud **RabbitMQ** envoie ou reçoit des messages depuis des files et des exchanges RabbitMQ. Utilisez-le pour les Workflows pilotés par les messages et le traitement d'événements.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 1 |
| Sorties | 1 |
| Sortie | `$nodeLabel.status`, `$nodeLabel.message_id` (envoi) ; `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (réception) |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant RabbitMQ depuis [Identifiants](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Type d'opération |
| `rabbitmqExchange` | string | Nom de l'exchange (facultatif pour l'envoi) |
| `rabbitmqRoutingKey` | string | Routing key (pour l'envoi) |
| `rabbitmqQueueName` | string | Nom de la file (requis pour la réception, facultatif pour l'envoi) |
| `rabbitmqMessageBody` | expression | Corps du message pour l'envoi (prend en charge les expressions) |
| `rabbitmqDelayMs` | number | En-tête x-delay en ms (plugin de messages différés) |

## Opérations

### Envoi

Publie un message vers une file ou un exchange.

| Champ | Requis | Description |
|-------|----------|-------------|
| `rabbitmqMessageBody` | oui | Corps JSON ou chaîne |
| `rabbitmqQueueName` | facultatif | Cible directe de la file |
| `rabbitmqExchange` | facultatif | Nom de l'exchange |
| `rabbitmqRoutingKey` | facultatif | Routing key |
| `rabbitmqDelayMs` | facultatif | Délai en millisecondes |

**Sortie :** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Réception

Mode déclencheur : le workflow démarre lorsqu'un message arrive de la file configurée. Aucune arête entrante n'est nécessaire lorsqu'il est utilisé comme déclencheur.

**Champs de sortie :**
- `$nodeLabel.body` : Payload du message (valeur JSON analysée, ou texte d'origine si le JSON est invalide)
- `$nodeLabel.headers` : Dictionnaire des en-têtes du message (valeurs normalisées pour la compatibilité JSON)
- `$nodeLabel.message_id` : ID du message sous forme de chaîne ou `null`
- `$nodeLabel.routing_key` : Clé de routage sous forme de chaîne
- `$nodeLabel.exchange` : Nom de l'échange sous forme de chaîne
- `$nodeLabel.timestamp` : Horodatage du message au format chaîne ISO 8601 ou `null`

#### Normalisation des en-têtes

Les en-têtes RabbitMQ sont normalisés lors de la livraison des messages afin de garantir une compatibilité JSON complète :
- **datetime / date** : convertis en chaînes ISO 8601
- **bytes / bytearray** : décodés en texte UTF-8 avec remplacement des séquences d'octets invalides
- **Decimal** : convertis en chaînes pour préserver la précision numérique exacte sans arrondi flottant
- **Conteneurs imbriqués** : les dictionnaires, tableaux et listes sont convertis récursivement

#### Gestion des nouvelles tentatives et des lettres mortes

Lorsque des messages sont routés depuis un échange de lettres mortes RabbitMQ (DLX), RabbitMQ attache un tableau `x-death` aux en-têtes. Les nœuds en aval (comme un nœud Condition) peuvent inspecter les compteurs de nouvelles tentatives ou les métadonnées de routage à l'aide d'expressions (où `trigger` est le libellé du nœud de réception) :

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Exemple – Envoi

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "publishMessage",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "send",
    "rabbitmqQueueName": "tasks",
    "rabbitmqMessageBody": "$userInput.body"
  }
}
```

## Exemple – Réception

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "incomingTask",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "receive",
    "rabbitmqQueueName": "tasks"
  }
}
```

## Voir aussi

- [Types de nœuds](../reference/node-types.md) – Aperçu de tous les types de nœuds
- [Triggers](../reference/triggers.md) – RabbitMQ comme Trigger de Workflow
- [Onglet Identifiants](../tabs/credentials-tab.md) – Ajouter des Identifiants RabbitMQ
- [Intégrations tierces](../reference/integrations.md#rabbitmq) – Configuration des Identifiants RabbitMQ et détails du plugin de délai
