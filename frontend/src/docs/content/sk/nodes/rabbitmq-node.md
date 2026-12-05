# RabbitMQ

Uzol **RabbitMQ** odosiela alebo prijíma správy z frontov a výmen (exchanges) RabbitMQ. Použite ho pre workflowy riadené správami a spracovanie udalostí.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.message_id` (odoslanie); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (prijímanie) |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Prihlasovacie údaje RabbitMQ z [Prihlasovacích údajov](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Typ operácie |
| `rabbitmqExchange` | string | Názov výmeny (voliteľné pre odosielanie) |
| `rabbitmqRoutingKey` | string | Smerovací kľúč (pre odosielanie) |
| `rabbitmqQueueName` | string | Názov frontu (povinné pre prijímanie, voliteľné pre odosielanie) |
| `rabbitmqMessageBody` | expression | Telo správy pre odoslanie (podporuje výrazy) |
| `rabbitmqDelayMs` | number | Hlavička x-delay v ms (plugin pre oneskorené správy) |

## Operácie

### Odoslanie

Publikuje správu do frontu alebo výmeny.

| Pole | Povinné | Popis |
|-------|----------|-------------|
| `rabbitmqMessageBody` | áno | Telo vo formáte JSON alebo string |
| `rabbitmqQueueName` | voliteľné | Priamy cieľový front |
| `rabbitmqExchange` | voliteľné | Názov výmeny |
| `rabbitmqRoutingKey` | voliteľné | Smerovací kľúč |
| `rabbitmqDelayMs` | voliteľné | Oneskorenie v milisekundách |

**Výstup:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Prijímanie

Režim trigger: workflow sa spustí, keď z nakonfigurovanej fronty príde správa. Pri použití ako trigger nie je potrebná žiadna prichádzajúca hrana.

**Výstupné polia:**
- `$nodeLabel.body`: Payload správy (analyzovaná hodnota JSON alebo pôvodný text, ak je JSON neplatný)
- `$nodeLabel.headers`: Slovník hlavičiek správy (hodnoty normalizované pre kompatibilitu s JSON)
- `$nodeLabel.message_id`: ID správy ako reťazec alebo `null`
- `$nodeLabel.routing_key`: Routing key ako reťazec
- `$nodeLabel.exchange`: Názov exchange ako reťazec
- `$nodeLabel.timestamp`: Časová pečiatka správy vo formáte reťazca ISO 8601 alebo `null`

#### Normalizácia hlavičiek

Hlavičky RabbitMQ sa pri doručovaní správ normalizujú, aby sa zabezpečila plná kompatibilita s JSON:
- **datetime / date**: Prevedené na reťazce ISO 8601
- **bytes / bytearray**: Dekódované ako text UTF-8 s nahradením neplatných bajtových sekvencií
- **Decimal**: Prevedené na reťazce, aby sa zachovala presná číselná presnosť bez zaokrúhľovania s pohyblivou rádovou čiarkou
- **Vnorené kontajnery**: Slovníky, polia a zoznamy sa prevádzajú rekurzívne

#### Spracovanie opakovaní a dead-letter

Keď sa správy smerujú z výmeny dead-letter (DLX) RabbitMQ, RabbitMQ pripojí k hlavičkám pole `x-death`. Nadväzujúce uzly (napríklad uzol Condition) môžu pomocou výrazov kontrolovať počty opakovaní alebo metadáta smerovania (kde `trigger` je označenie prijímajúceho uzla):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Príklad – Odoslanie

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

## Príklad – Príjem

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

## Súvisiace

- [Typy uzlov](../reference/node-types.md) – Prehľad všetkých typov uzlov
- [Triggers](../reference/triggers.md) – RabbitMQ ako trigger workflowu
- [Karta Prihlasovacie údaje](../tabs/credentials-tab.md) – Pridanie prihlasovacích údajov RabbitMQ
- [Integrácie tretích strán](../reference/integrations.md#rabbitmq) – Nastavenie prihlasovacích údajov RabbitMQ a podrobnosti o plugine pre oneskorenie
