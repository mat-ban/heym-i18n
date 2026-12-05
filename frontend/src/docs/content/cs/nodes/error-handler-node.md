# Error Handler

Uzel **Error Handler** zachytává chyby z libovolného uzlu ve workflow. Pokud je přítomen, spustí se automaticky při selhání jakéhokoli uzlu. Nejsou potřeba žádné příchozí spojení – je spouštěn workflow enginem.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 0 (spuštěno při chybě) |
| Výstupy | 1 |
| Výstup | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` a `$nodeLabel.message`, když je `message` nastaveno |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `label` | string | Identifikátor uzlu (camelCase) |
| `message` | expression | Volitelné. Výchozí (předvyplněno na plátně): `$error.message`. Jeho text se přidá do výstupu jako `message`. Uvnitř něj `$error.message`, `$error.node_label`, `$error.node_type` a `$error.node_id` popisují selhání |

## Kontext chyby

Při spuštění error handleru jsou k dispozici následující pole:

| Pole | Popis |
|-------|-------------|
| `$errorHandler.error.message` | Řetězec s chybovou zprávou |
| `$errorHandler.error.node_label` | Label uzlu, který selhal |
| `$errorHandler.error.node_type` | Typ selhaného uzlu |
| `$errorHandler.error.node_id` | ID uzlu, který selhal |

## Případy použití

- Odesílání oznámení přes [Telegram](./telegram-node.md), [Slack](./slack-node.md) nebo [Send Email](./send-email-node.md) při selhání
- Zaznamenávání chyb do externích systémů
- Vrácení vlastní chybové odpovědi přes [Output](./output-node.md)

Pouze jeden Error Handler na workflow.

## Příklad

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Připojení k Output pro vlastní chybovou odpověď:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Nebo připojení k Slack pro oznámení:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Související

- [Node Types](../reference/node-types.md) – Přehled všech typů uzlů
- [Telegram Node](./telegram-node.md) – Oznámení při chybě
- [Slack Node](./slack-node.md) – Oznámení při chybě
- [Send Email Node](./send-email-node.md) – E-mailové výstrahy
- [Throw Error Node](./throw-error-node.md) – Záměrné chyby
