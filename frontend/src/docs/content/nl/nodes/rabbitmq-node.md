# RabbitMQ

De **RabbitMQ**-node verzendt of ontvangt berichten van RabbitMQ-wachtrijen en -exchanges. Gebruik deze voor berichtgestuurde workflows en gebeurtenisverwerking.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.status`, `$nodeLabel.message_id` (verzenden); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (ontvangen) |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ-referentie uit [Referenties](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Type bewerking |
| `rabbitmqExchange` | string | Naam van exchange (optioneel voor verzenden) |
| `rabbitmqRoutingKey` | string | Routing key (voor verzenden) |
| `rabbitmqQueueName` | string | Naam van wachtrij (vereist voor ontvangen, optioneel voor verzenden) |
| `rabbitmqMessageBody` | expression | Berichtinhoud voor verzenden (ondersteunt expressies) |
| `rabbitmqDelayMs` | number | x-delay-header in ms (delayed message plugin) |

## Bewerkingen

### Verzenden

Publiceert een bericht naar een wachtrij of exchange.

| Veld | Vereist | Beschrijving |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ja | JSON- of stringinhoud |
| `rabbitmqQueueName` | optioneel | Direct doel van wachtrij |
| `rabbitmqExchange` | optioneel | Naam van exchange |
| `rabbitmqRoutingKey` | optioneel | Routing key |
| `rabbitmqDelayMs` | optioneel | Vertraging in milliseconden |

**Uitvoer:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Ontvangen

Triggermodus: de workflow start wanneer een bericht binnenkomt uit de geconfigureerde wachtrij. Geen inkomende rand nodig wanneer hij als trigger wordt gebruikt.

**Uitvoervelden:**
- `$nodeLabel.body`: Berichtpayload (geparste JSON-waarde, of originele tekst als JSON ongeldig is)
- `$nodeLabel.headers`: Woordenboek met berichtheaders (waarden genormaliseerd voor JSON-compatibiliteit)
- `$nodeLabel.message_id`: Bericht-ID als tekenreeks of `null`
- `$nodeLabel.routing_key`: Routing key als tekenreeks
- `$nodeLabel.exchange`: Naam van de exchange als tekenreeks
- `$nodeLabel.timestamp`: Tijdstempel van het bericht als ISO 8601-tekenreeks of `null`

#### Normalisatie van headers

RabbitMQ-headers worden bij de berichtaflevering genormaliseerd om volledige JSON-compatibiliteit te garanderen:
- **datetime / date**: Omgezet naar ISO 8601-tekenreeksen
- **bytes / bytearray**: Gedecodeerd als UTF-8-tekst met vervanging van ongeldige bytereeksen
- **Decimal**: Omgezet naar tekenreeksen om exacte numerieke precisie te behouden zonder floating-pointafronding
- **Geneste containers**: Woordenboeken, arrays en lijsten worden recursief omgezet

#### Herhaling en dead-letter-afhandeling

Wanneer berichten worden gerouteerd vanuit een RabbitMQ dead-letter-exchange (DLX), voegt RabbitMQ een `x-death`-array toe aan de headers. Downstream-nodes (zoals een Condition-node) kunnen herhalingsaantallen of routingmetadata inspecteren met expressies (waarbij `trigger` het label van de ontvangende node is):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Voorbeeld – Verzenden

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

## Voorbeeld – Ontvangen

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

## Gerelateerd

- [Node Types](../reference/node-types.md) – Overzicht van alle node-typen
- [Triggers](../reference/triggers.md) – RabbitMQ als workflow-trigger
- [Credentials Tab](../tabs/credentials-tab.md) – RabbitMQ-referenties toevoegen
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – Installatie van RabbitMQ-referenties en details van de delay plugin
