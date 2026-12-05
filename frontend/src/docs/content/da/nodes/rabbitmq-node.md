# RabbitMQ

**RabbitMQ**-noden sender eller modtager beskeder fra RabbitMQ-køer og -exchanges. Den anvendes til message-driven workflows og event processing.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.message_id` (send); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (modtag) |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ-legitimationsoplysninger fra [Legitimationsoplysninger](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Operationstype |
| `rabbitmqExchange` | string | Exchange-navn (valgfrit for send) |
| `rabbitmqRoutingKey` | string | Routing-nøgle (for send) |
| `rabbitmqQueueName` | string | Kønavn (påkrævet for modtag, valgfrit for send) |
| `rabbitmqMessageBody` | expression | Beskedkrop for send (understøtter expressions) |
| `rabbitmqDelayMs` | number | x-delay header i ms (delayed message plugin) |

## Operationer

### Send

Publicerer en besked til en kø eller exchange.

| Felt | Påkrævet | Beskrivelse |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ja | JSON eller strengkrop |
| `rabbitmqQueueName` | valgfrit | Direkte kømål |
| `rabbitmqExchange` | valgfrit | Exchange-navn |
| `rabbitmqRoutingKey` | valgfrit | Routing-nøgle |
| `rabbitmqDelayMs` | valgfrit | Forsinkelse i millisekunder |

**Output:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Triggertilstand: workflowet starter, når en meddelelse ankommer fra den konfigurerede kø. Der er ikke behov for en indgående kant, når den bruges som trigger.

**Outputfelter:**
- `$nodeLabel.body`: Meddelelsens payload (parset JSON-værdi eller originaltekst, hvis JSON er ugyldig)
- `$nodeLabel.headers`: Ordbog med meddelelsesheaders (værdier normaliseret for JSON-kompatibilitet)
- `$nodeLabel.message_id`: Meddelelses-ID som streng eller `null`
- `$nodeLabel.routing_key`: Routing key som streng
- `$nodeLabel.exchange`: Exchange-navn som streng
- `$nodeLabel.timestamp`: Meddelelsens tidsstempel formateret som en ISO 8601-streng eller `null`

#### Normalisering af headers

RabbitMQ-headers normaliseres ved meddelelseslevering for at sikre fuld JSON-kompatibilitet:
- **datetime / date**: Konverteres til ISO 8601-strenge
- **bytes / bytearray**: Afkodes som UTF-8-tekst med ugyldige bytsekvenser erstattet
- **Decimal**: Konverteres til strenge for at bevare den nøjagtige numeriske præcision uden flydende komma-afrunding
- **Indlejrede containere**: Ordbøger, arrays og lister konverteres rekursivt

#### Håndtering af genforsøg og dead-letter

Når meddelelser routes fra en RabbitMQ dead-letter exchange (DLX), vedhæfter RabbitMQ et `x-death`-array til headrene. Efterfølgende noder (såsom en Condition-node) kan inspicere genforsøgsantal eller routingmetadata ved hjælp af udtryk (hvor `trigger` er den modtagende nodes etiket):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Eksempel – Send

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

## Eksempel – Modtag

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

## Relateret

- [Node-typer](../reference/node-types.md) – Oversigt over alle node-typer
- [Triggers](../reference/triggers.md) – RabbitMQ som workflow-trigger
- [Legitimationsoplysninger-fanen](../tabs/credentials-tab.md) – Tilføj RabbitMQ-legitimationsoplysninger
- [Tredjepartsintegrationer](../reference/integrations.md#rabbitmq) – Opsætning af RabbitMQ-legitimationsoplysninger og detaljer om delay plugin
