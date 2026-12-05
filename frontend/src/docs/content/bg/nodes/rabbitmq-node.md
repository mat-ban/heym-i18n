# RabbitMQ

**RabbitMQ** node изпраща или получава съобщения от RabbitMQ опашки и exchanges. Използвайте го за workflow, управлявани от съобщения, и обработка на събития.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 1 |
| Изходи | 1 |
| Изход | `$nodeLabel.status`, `$nodeLabel.message_id` (изпращане); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (получаване) |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ удостоверение от [Удостоверения](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Тип операция |
| `rabbitmqExchange` | string | Име на exchange (незадължително за изпращане) |
| `rabbitmqRoutingKey` | string | Routing key (за изпращане) |
| `rabbitmqQueueName` | string | Име на опашка (задължително за получаване, незадължително за изпращане) |
| `rabbitmqMessageBody` | expression | Тяло на съобщението за изпращане (поддържа изрази) |
| `rabbitmqDelayMs` | number | x-delay header в ms (плъгин за отложени съобщения) |

## Операции

### Изпращане

Публикува съобщение към опашка или exchange.

| Поле | Задължително | Описание |
|-------|----------|-------------|
| `rabbitmqMessageBody` | да | JSON или string тяло |
| `rabbitmqQueueName` | незадължително | Директна цел на опашката |
| `rabbitmqExchange` | незадължително | Име на exchange |
| `rabbitmqRoutingKey` | незадължително | Routing key |
| `rabbitmqDelayMs` | незадължително | Отлагане в милисекунди |

**Изход:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Получаване

Режим на trigger: workflow-ът стартира, когато от конфигурираната опашка пристигне съобщение. Не е необходим входящ ръб, когато се използва като trigger.

**Изходни полета:**
- `$nodeLabel.body`: Payload на съобщението (анализирана JSON стойност или оригиналният текст, ако JSON е невалиден)
- `$nodeLabel.headers`: Речник с headers на съобщението (стойности, нормализирани за JSON съвместимост)
- `$nodeLabel.message_id`: ID на съобщението като низ или `null`
- `$nodeLabel.routing_key`: Routing key като низ
- `$nodeLabel.exchange`: Име на exchange като низ
- `$nodeLabel.timestamp`: Времева марка на съобщението като ISO 8601 низ или `null`

#### Нормализиране на headers

Headers на RabbitMQ се нормализират при доставянето на съобщения, за да се осигури пълна JSON съвместимост:
- **datetime / date**: Преобразуват се в ISO 8601 низове
- **bytes / bytearray**: Декодират се като UTF-8 текст с заменени невалидни байтови последователности
- **Decimal**: Преобразуват се в низове, за да се запази точната числова прецизност без закръгляване с плаваща запетая
- **Вложени контейнери**: Речниците, масивите и списъците се преобразуват рекурсивно

#### Обработка на повторни опити и dead-letter

Когато съобщенията се насочват от RabbitMQ dead-letter exchange (DLX), RabbitMQ прикачва масив `x-death` към headers. Следващите nodes (като node Condition) могат да проверяват броя повторни опити или метаданните за насочване чрез изрази (където `trigger` е етикетът на получаващия node):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Пример – Изпращане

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

## Пример – Получаване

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

## Свързани

- [Типове nodes](../reference/node-types.md) – Преглед на всички типове nodes
- [Triggers](../reference/triggers.md) – RabbitMQ като workflow trigger
- [Раздел Удостоверения](../tabs/credentials-tab.md) – Добавяне на RabbitMQ удостоверения
- [Интеграции с трети страни](../reference/integrations.md#rabbitmq) – Настройка на RabbitMQ удостоверения и подробности за плъгина за отлагане
