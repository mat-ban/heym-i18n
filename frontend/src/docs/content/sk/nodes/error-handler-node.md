# Error Handler

Uzol **Error Handler** zachytáva chyby z akéhokoľvek uzla vo workflow. Ak je prítomný, spustí sa automaticky, keď zlyhá ktorýkoľvek uzol. Nie sú potrebné žiadne prichádzajúce prepojenia — spúšťa ho engine workflowu.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 0 (spúšťa sa pri chybe) |
| Výstupy | 1 |
| Výstup | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` a `$nodeLabel.message`, keď je nastavené `message` |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `label` | string | Identifikátor uzla (camelCase) |
| `message` | expression | Voliteľné. Predvolené (predvyplnené na plátne): `$error.message`. Jeho text sa pridá do výstupu ako `message`. V ňom `$error.message`, `$error.node_label`, `$error.node_type` a `$error.node_id` opisujú zlyhanie |

## Kontext chyby

Keď sa spustí Error Handler, sú dostupné tieto polia:

| Pole | Popis |
|-------|-------------|
| `$errorHandler.error.message` | Reťazec s chybovou správou |
| `$errorHandler.error.node_label` | Označenie uzla, ktorý zlyhal |
| `$errorHandler.error.node_type` | Typ zlyhaného uzla |
| `$errorHandler.error.node_id` | ID uzla, ktorý zlyhal |

## Prípady použitia

- Odosielanie upozornení cez [Telegram](./telegram-node.md), [Slack](./slack-node.md) alebo [Send Email](./send-email-node.md) pri zlyhaní
- Zaznamenávanie chýb do externých systémov
- Vrátenie vlastnej chybovej odpovede cez [Output](./output-node.md)

Iba jeden Error Handler na workflow.

## Príklad

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Prepojenie na Output pre vlastnú chybovú odpoveď:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Alebo prepojenie na Slack pre upozornenia:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Súvisiace

- [Typy uzlov](../reference/node-types.md) – Prehľad všetkých typov uzlov
- [Uzol Telegram](./telegram-node.md) – Upozornenie pri chybe
- [Uzol Slack](./slack-node.md) – Upozornenie pri chybe
- [Uzol Send Email](./send-email-node.md) – E-mailové upozornenia
- [Uzol Throw Error](./throw-error-node.md) – Zámerné chyby
