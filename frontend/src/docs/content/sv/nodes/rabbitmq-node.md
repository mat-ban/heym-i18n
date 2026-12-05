# RabbitMQ

**RabbitMQ**-noden skickar eller tar emot meddelanden från RabbitMQ-köer och exchanges. Den används för meddelandedrivna workflows och händelsebearbetning.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Inmatningar | 1 |
| Utmatningar | 1 |
| Utdata | `$nodeLabel.status`, `$nodeLabel.message_id` (skicka); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (ta emot) |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|-----|-------------|
| `credentialId` | UUID | RabbitMQ-autentiseringsuppgift från [Autentiseringsuppgifter](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Åtgärdstyp |
| `rabbitmqExchange` | string | Exchange-namn (valfritt för send) |
| `rabbitmqRoutingKey` | string | Routing key (för send) |
| `rabbitmqQueueName` | string | Könamn (krävs för receive, valfritt för send) |
| `rabbitmqMessageBody` | expression | Meddelandetext för send (stöder uttryck) |
| `rabbitmqDelayMs` | number | x-delay-header i ms (plugin för fördröjda meddelanden) |

## Åtgärder

### Send

Publicerar ett meddelande till en kö eller exchange.

| Fält | Krävs | Beskrivning |
|------|-------|-------------|
| `rabbitmqMessageBody` | ja | JSON- eller strängtext |
| `rabbitmqQueueName` | valfritt | Direkt kömål |
| `rabbitmqExchange` | valfritt | Exchange-namn |
| `rabbitmqRoutingKey` | valfritt | Routing key |
| `rabbitmqDelayMs` | valfritt | Fördröjning i millisekunder |

**Utdata:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Triggerläge: workflowet startar när ett meddelande anländer från den konfigurerade kön. Ingen inkommande kant behövs när den används som trigger.

**Utdatafält:**
- `$nodeLabel.body`: Meddelandets payload (tolkad JSON-nyckel eller originaltext om JSON:en är ogiltig)
- `$nodeLabel.headers`: Ordlista med meddelandeheaders (värden normaliserade för JSON-kompatibilitet)
- `$nodeLabel.message_id`: Meddelande-ID som sträng eller `null`
- `$nodeLabel.routing_key`: Routing key som sträng
- `$nodeLabel.exchange`: Exchange-namn som sträng
- `$nodeLabel.timestamp`: Meddelandets tidsstämpel formaterad som en ISO 8601-sträng eller `null`

#### Normalisering av headers

RabbitMQ-headers normaliseras vid meddelandeleverans för att säkerställa full JSON-kompatibilitet:
- **datetime / date**: Omvandlas till ISO 8601-strängar
- **bytes / bytearray**: Avkodas som UTF-8-text med ogiltiga byte-sekvenser ersatta
- **Decimal**: Omvandlas till strängar för att bevara exakt numerisk precision utan flyttalsavrundning
- **Kapslade containrar**: Ordlistor, arrayer och listor omvandlas rekursivt

#### Hantering av återförsök och dead-letter

När meddelanden dirigeras från en RabbitMQ dead-letter exchange (DLX) bifogar RabbitMQ en `x-death`-array till headrarna. Efterföljande noder (som en Condition-nod) kan inspektera återförsöksantal eller routingmetadata med uttryck (där `trigger` är den mottagande nodens etikett):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Exempel – Send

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

## Exempel – Ta emot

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

## Relaterat

- [Nodtyper](../reference/node-types.md) – Översikt över alla nodtyper
- [Triggers](../reference/triggers.md) – RabbitMQ som workflow-trigger
- [Fliken Autentiseringsuppgifter](../tabs/credentials-tab.md) – Lägg till RabbitMQ-autentiseringsuppgifter
- [Tredjepartsintegrationer](../reference/integrations.md#rabbitmq) – Konfiguration av RabbitMQ-autentiseringsuppgifter och information om plugin för fördröjning
