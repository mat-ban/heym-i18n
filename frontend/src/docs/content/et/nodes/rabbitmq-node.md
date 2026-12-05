# RabbitMQ

**RabbitMQ** node saadab või võtab vastu sõnumeid RabbitMQ järjekordadest ja exchange'idest. Kasutage seda sõnumipõhiste workflow'de ja sündmuste töötlemise jaoks.

## Ülevaade

| Property | Value |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.message_id` (saatmine); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (vastuvõtmine) |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ mandaat jaotisest [Mandaadid](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Toimingu tüüp |
| `rabbitmqExchange` | string | Exchange'i nimi (valikuline saatmise korral) |
| `rabbitmqRoutingKey` | string | Routing key (saatmise korral) |
| `rabbitmqQueueName` | string | Järjekorra nimi (nõutud vastuvõtmisel, valikuline saatmisel) |
| `rabbitmqMessageBody` | expression | Sõnumi sisu saatmiseks (toetab avaldisi) |
| `rabbitmqDelayMs` | number | x-delay päis millisekundites (delayed message plugin) |

## Toimingud

### Send

Avaldab sõnumi järjekorda või exchange'i.

| Väli | Nõutud | Kirjeldus |
|-------|----------|-------------|
| `rabbitmqMessageBody` | jah | JSON või string sisu |
| `rabbitmqQueueName` | valikuline | Otsene järjekorra sihtmärk |
| `rabbitmqExchange` | valikuline | Exchange'i nimi |
| `rabbitmqRoutingKey` | valikuline | Routing key |
| `rabbitmqDelayMs` | valikuline | Viivitus millisekundites |

**Output:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Triggeri režiim: workflow käivitub, kui konfigureeritud järjekorrast saabub sõnum. Triggerina kasutamisel pole sissetulevat serva vaja.

**Väljundväljad:**
- `$nodeLabel.body`: Sõnumi payload (parsitud JSON-väärtus või algne tekst, kui JSON on kehtetu)
- `$nodeLabel.headers`: Sõnumi päiste sõnastik (JSON-ühilduvuse jaoks normaliseeritud väärtused)
- `$nodeLabel.message_id`: Sõnumi ID stringina või `null`
- `$nodeLabel.routing_key`: Routing key stringina
- `$nodeLabel.exchange`: Exchange'i nimi stringina
- `$nodeLabel.timestamp`: Sõnumi ajatempel ISO 8601 stringina või `null`

#### Päiste normaliseerimine

RabbitMQ päiseid normaliseeritakse sõnumite kohaletoimetamisel täieliku JSON-ühilduvuse tagamiseks:
- **datetime / date**: Teisendatakse ISO 8601 stringideks
- **bytes / bytearray**: Dekodeeritakse UTF-8 tekstiks, kehtetud baidijadad asendatakse
- **Decimal**: Teisendatakse stringideks, et säilitada täpne numbriline täpsus ilma ujukoma ümardamiseta
- **Pesastatud konteinerid**: Sõnastikud, massiivid ja loendid teisendatakse rekursiivselt

#### Korduskatsete ja dead-letteri käsitlemine

Kui sõnumeid suunatakse RabbitMQ dead-letter exchange'ist (DLX), lisab RabbitMQ päistele `x-death` massiivi. Järgnevad sõlmed (näiteks Condition-sõlm) saavad avaldiste abil kontrollida korduskatsete arvu või marsruutimise metaandmeid (kus `trigger` on vastuvõtva sõlme silt):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Näide – Send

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

## Näide – Vastuvõtmine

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

## Seotud

- [Node Types](../reference/node-types.md) – Ülevaade kõigist node tüüpidest
- [Triggers](../reference/triggers.md) – RabbitMQ workflow triggerina
- [Credentials Tab](../tabs/credentials-tab.md) – RabbitMQ mandaatide lisamine
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – RabbitMQ mandaadi seadistamine ja delay plugin details
