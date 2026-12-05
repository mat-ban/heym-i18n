# Error Handler

**Error Handler** node прихваща грешки от всеки node във workflow. Когато е наличен, той се изпълнява автоматично, когато който и да е node се провали. Не са необходими входящи връзки — той се задейства от workflow engine.

## Преглед

| Свойство | Стойност |
|----------|-------|
| Входове | 0 (задейства се при грешка) |
| Изходи | 1 |
| Изход | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` и `$nodeLabel.message`, когато `message` е зададено |

## Параметри

| Параметър | Тип | Описание |
|-----------|------|-------------|
| `label` | string | Идентификатор на node (camelCase) |
| `message` | expression | Незадължителен. По подразбиране (предварително попълнено на canvas): `$error.message`. Неговият текст се добавя към изхода като `message`. Вътре в него `$error.message`, `$error.node_label`, `$error.node_type` и `$error.node_id` описват грешката |

## Контекст на грешката

Когато error handler се изпълни, следните полета са налични:

| Поле | Описание |
|-------|-------------|
| `$errorHandler.error.message` | Низ на съобщението за грешка |
| `$errorHandler.error.node_label` | Label на node, който се е провалил |
| `$errorHandler.error.node_type` | Тип на неуспешния node |
| `$errorHandler.error.node_id` | ID на node, който се е провалил |

## Сценарии на употреба

- Изпращане на [Telegram](./telegram-node.md), [Slack](./slack-node.md) или [Send Email](./send-email-node.md) известия при провал
- Записване на грешки във външни системи
- Връщане на персонализиран отговор за грешка чрез [Output](./output-node.md)

Само един Error Handler на workflow.

## Пример

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Свързване към Output за персонализиран отговор за грешка:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Или свързване към Slack за известия:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Свързани

- [Типове nodes](../reference/node-types.md) – Преглед на всички типове nodes
- [Telegram Node](./telegram-node.md) – Известие при грешка
- [Slack Node](./slack-node.md) – Известие при грешка
- [Send Email Node](./send-email-node.md) – Известия по имейл
- [Throw Error Node](./throw-error-node.md) – Умишлени грешки
