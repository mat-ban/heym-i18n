# RabbitMQ

Uzel **RabbitMQ** odesílá nebo přijímá zprávy z front a exchange RabbitMQ. Použijte jej pro workflows řízené zprávami a zpracování událostí.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.message_id` (odeslání); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (příjem) |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj RabbitMQ z [Přihlašovací údaje](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Typ operace |
| `rabbitmqExchange` | string | Název exchange (volitelné pro odeslání) |
| `rabbitmqRoutingKey` | string | Routing key (pro odeslání) |
| `rabbitmqQueueName` | string | Název fronty (povinné pro příjem, volitelné pro odeslání) |
| `rabbitmqMessageBody` | expression | Tělo zprávy pro odeslání (podporuje výrazy) |
| `rabbitmqDelayMs` | number | Hlavička x-delay v ms (plugin pro zpožděné zprávy) |

## Operace

### Odeslání

Publikuje zprávu do fronty nebo exchange.

| Pole | Povinné | Popis |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ano | Tělo ve formátu JSON nebo string |
| `rabbitmqQueueName` | volitelné | Přímý cíl fronty |
| `rabbitmqExchange` | volitelné | Název exchange |
| `rabbitmqRoutingKey` | volitelné | Routing key |
| `rabbitmqDelayMs` | volitelné | Zpoždění v milisekundách |

**Výstup:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Příjem

Režim trigger: workflow se spustí, když z nakonfigurované fronty dorazí zpráva. Při použití jako trigger není potřeba žádná příchozí hrana.

**Výstupní pole:**
- `$nodeLabel.body`: Payload zprávy (analyzovaná hodnota JSON, nebo původní text, pokud je JSON neplatný)
- `$nodeLabel.headers`: Slovník hlaviček zprávy (hodnoty normalizované pro kompatibilitu s JSON)
- `$nodeLabel.message_id`: ID zprávy jako řetězec nebo `null`
- `$nodeLabel.routing_key`: Routing key jako řetězec
- `$nodeLabel.exchange`: Název exchange jako řetězec
- `$nodeLabel.timestamp`: Časové razítko zprávy ve formátu řetězce ISO 8601 nebo `null`

#### Normalizace hlaviček

Hlavičky RabbitMQ se při doručování zpráv normalizují, aby byla zajištěna plná kompatibilita s JSON:
- **datetime / date**: Převáděny na řetězce ISO 8601
- **bytes / bytearray**: Dekódovány jako text UTF-8 s nahrazením neplatných bajtových sekvencí
- **Decimal**: Převáděny na řetězce, aby byla zachována přesná číselná přesnost bez zaokrouhlování plovoucí desetinné čárky
- **Vnořené kontejnery**: Slovníky, pole a seznamy jsou převáděny rekurzivně

#### Zpracování opakování a dead-letter

Když jsou zprávy směrovány z RabbitMQ výměny dead-letter (DLX), RabbitMQ připojí k hlavičkám pole `x-death`. Navazující uzly (například uzel Condition) mohou pomocí výrazů kontrolovat počty opakování nebo metadata směrování (kde `trigger` je označení přijímajícího uzlu):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Příklad – Odeslání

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

## Příklad – Příjem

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

## Související

- [Typy uzlů](../reference/node-types.md) – Přehled všech typů uzlů
- [Triggers](../reference/triggers.md) – RabbitMQ jako trigger workflow
- [Záložka Přihlašovací údaje](../tabs/credentials-tab.md) – Přidání přihlašovacích údajů RabbitMQ
- [Integrace třetích stran](../reference/integrations.md#rabbitmq) – Nastavení přihlašovacích údajů RabbitMQ a podrobnosti o pluginu pro zpoždění
