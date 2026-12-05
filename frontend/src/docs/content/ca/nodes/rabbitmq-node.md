# RabbitMQ

El node **RabbitMQ** envia o rep missatges de cues i intercanviadors de RabbitMQ. Utilitzeu-lo per a workflows basats en missatges i processament d'esdeveniments.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 1 |
| Sortides | 1 |
| Sortida | `$nodeLabel.status`, `$nodeLabel.message_id` (enviament); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (recepció) |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial de RabbitMQ des de [Credencials](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipus d'operació |
| `rabbitmqExchange` | string | Nom de l'intercanviador (opcional per a send) |
| `rabbitmqRoutingKey` | string | Clau d'encaminament (per a send) |
| `rabbitmqQueueName` | string | Nom de la cua (obligatori per a receive, opcional per a send) |
| `rabbitmqMessageBody` | expression | Cos del missatge per a send (admet expressions) |
| `rabbitmqDelayMs` | number | Capçalera x-delay en ms (connector de missatges retardats) |

## Operacions

### Send

Publica un missatge en una cua o intercanviador.

| Camp | Obligatori | Descripció |
|-------|----------|-------------|
| `rabbitmqMessageBody` | sí | Cos en JSON o string |
| `rabbitmqQueueName` | opcional | Destinació directa de la cua |
| `rabbitmqExchange` | opcional | Nom de l'intercanviador |
| `rabbitmqRoutingKey` | opcional | Clau d'encaminament |
| `rabbitmqDelayMs` | opcional | Retard en mil·lisegons |

**Sortida:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Mode de trigger: el workflow s'inicia quan arriba un missatge de la cua configurada. No cal cap aresta d'entrada quan s'utilitza com a trigger.

**Camps de sortida:**
- `$nodeLabel.body`: Payload del missatge (valor JSON analitzat, o text original si el JSON no és vàlid)
- `$nodeLabel.headers`: Diccionari de capçaleres del missatge (valors normalitzats per a la compatibilitat amb JSON)
- `$nodeLabel.message_id`: ID del missatge com a cadena o `null`
- `$nodeLabel.routing_key`: Clau d'encaminament com a cadena
- `$nodeLabel.exchange`: Nom de l'intercanvi com a cadena
- `$nodeLabel.timestamp`: Marca de temps del missatge formatada com a cadena ISO 8601 o `null`

#### Normalització de capçaleres

Les capçaleres de RabbitMQ es normalitzen durant el lliurament dels missatges per garantir una compatibilitat JSON completa:
- **datetime / date**: Convertides en cadenes ISO 8601
- **bytes / bytearray**: Descodificades com a text UTF-8 amb les seqüències de bytes no vàlides substituïdes
- **Decimal**: Convertits en cadenes per preservar la precisió numèrica exacta sense arrodoniment de coma flotant
- **Contenidors imbricats**: Els diccionaris, arrays i llistes es converteixen de manera recursiva

#### Gestió de reintents i de cartes mortes

Quan els missatges s'encaminen des d'un intercanvi de cartes mortes (DLX) de RabbitMQ, RabbitMQ adjunta un array `x-death` a les capçaleres. Els nodes posteriors (com un node Condition) poden inspeccionar els comptes de reintents o les metadades d'encaminament mitjançant expressions (on `trigger` és l'etiqueta del node de recepció):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Exemple – Send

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

## Exemple – Recepció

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

## Relacionat

- [Tipus de nodes](../reference/node-types.md) – Visió general de tots els tipus de nodes
- [Triggers](../reference/triggers.md) – RabbitMQ com a Trigger de workflow
- [Pestanya Credencials](../tabs/credentials-tab.md) – Afegiu credencials de RabbitMQ
- [Integracions de tercers](../reference/integrations.md#rabbitmq) – Configuració de credencials de RabbitMQ i detalls del connector de retard
