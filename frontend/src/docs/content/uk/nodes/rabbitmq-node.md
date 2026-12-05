# RabbitMQ

**Вузол RabbitMQ** надсилає або отримує повідомлення з черг та обмінників RabbitMQ. Використовуйте його для workflow, керованих повідомленнями, та обробки подій.

## Огляд

| Властивість | Значення |
|----------|-------|
| Входи | 1 |
| Виходи | 1 |
| Вихід | `$nodeLabel.status`, `$nodeLabel.message_id` (надсилання); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (отримання) |

## Параметри

| Параметр | Тип | Опис |
|-----------|------|-------------|
| `credentialId` | UUID | Облікові дані RabbitMQ з [Облікові дані](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Тип операції |
| `rabbitmqExchange` | string | Назва обмінника (необов'язково для надсилання) |
| `rabbitmqRoutingKey` | string | Ключ маршрутизації (для надсилання) |
| `rabbitmqQueueName` | string | Назва черги (обов'язково для отримання, необов'язково для надсилання) |
| `rabbitmqMessageBody` | expression | Тіло повідомлення для надсилання (підтримує вирази) |
| `rabbitmqDelayMs` | number | Заголовок x-delay у мс (плагін відкладених повідомлень) |

## Операції

### Надсилання

Публікує повідомлення в чергу або обмінник.

| Поле | Обов'язково | Опис |
|-------|----------|-------------|
| `rabbitmqMessageBody` | так | Тіло у форматі JSON або рядок |
| `rabbitmqQueueName` | необов'язково | Пряма цільова черга |
| `rabbitmqExchange` | необов'язково | Назва обмінника |
| `rabbitmqRoutingKey` | необов'язково | Ключ маршрутизації |
| `rabbitmqDelayMs` | необов'язково | Затримка в мілісекундах |

**Вихід:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Отримання

Режим trigger: workflow запускається, коли з налаштованої черги надходить повідомлення. Вхідне ребро не потрібне, якщо він використовується як trigger.

**Поля виводу:**
- `$nodeLabel.body`: Payload повідомлення (проаналізоване значення JSON або оригінальний текст, якщо JSON недійсний)
- `$nodeLabel.headers`: Словник заголовків повідомлення (значення нормалізовано для сумісності з JSON)
- `$nodeLabel.message_id`: ID повідомлення як рядок або `null`
- `$nodeLabel.routing_key`: Routing key як рядок
- `$nodeLabel.exchange`: Назва exchange як рядок
- `$nodeLabel.timestamp`: Позначка часу повідомлення у форматі рядка ISO 8601 або `null`

#### Нормалізація заголовків

Заголовки RabbitMQ нормалізуються під час доставки повідомлень для забезпечення повної сумісності з JSON:
- **datetime / date**: Перетворюються на рядки ISO 8601
- **bytes / bytearray**: Декодуються як текст UTF-8 із заміною недійсних байтових послідовностей
- **Decimal**: Перетворюються на рядки, щоб зберегти точну числову точність без округлення з плаваючою комою
- **Вкладені контейнери**: Словники, масиви та списки перетворюються рекурсивно

#### Обробка повторних спроб і dead-letter

Коли повідомлення маршрутизуються з RabbitMQ dead-letter exchange (DLX), RabbitMQ додає масив `x-death` до заголовків. Наступні вузли (наприклад, вузол Condition) можуть переглядати кількість повторних спроб або метадані маршрутизації за допомогою виразів (де `trigger` — це мітка вузла отримання):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Приклад – Надсилання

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

## Приклад – Отримання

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

## Пов'язане

- [Типи вузлів](../reference/node-types.md) – Огляд усіх типів вузлів
- [Triggers](../reference/triggers.md) – RabbitMQ як trigger workflow
- [Вкладка «Облікові дані»](../tabs/credentials-tab.md) – Додавання облікових даних RabbitMQ
- [Сторонні інтеграції](../reference/integrations.md#rabbitmq) – Налаштування облікових даних RabbitMQ та деталі плагіна затримки
