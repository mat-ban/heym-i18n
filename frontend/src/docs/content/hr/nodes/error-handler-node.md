# Error Handler

Čvor **Error Handler** hvata greške iz bilo kojeg čvora u workflowu. Kada je prisutan, automatski se pokreće kada bilo koji čvor ne uspije. Dolazne veze nisu potrebne—pokreće ga workflow engine.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 0 (pokreće se pri grešci) |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` i `$nodeLabel.message` kada je `message` postavljen |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `label` | string | Identifikator čvora (camelCase) |
| `message` | expression | Neobavezno. Zadano (unaprijed popunjeno na platnu): `$error.message`. Njegov tekst dodaje se izlazu kao `message`. Unutar njega `$error.message`, `$error.node_label`, `$error.node_type` i `$error.node_id` opisuju neuspjeh |

## Kontekst greške

Kada se error handler pokrene, dostupna su sljedeća polja:

| Polje | Opis |
|-------|-------------|
| `$errorHandler.error.message` | Tekst poruke greške |
| `$errorHandler.error.node_label` | Oznaka čvora koji nije uspio |
| `$errorHandler.error.node_type` | Tip neuspjelog čvora |
| `$errorHandler.error.node_id` | ID čvora koji nije uspio |

## Primjeri upotrebe

- Pošaljite [Telegram](./telegram-node.md), [Slack](./slack-node.md) ili [Send Email](./send-email-node.md) obavijesti pri neuspjehu
- Zabilježite greške u vanjske sustave
- Vratite prilagođeni odgovor o grešci putem [Output](./output-node.md)

Samo jedan Error Handler po workflowu.

## Primjer

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Povežite s Output za prilagođeni odgovor o grešci:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Ili povežite sa Slack za obavijesti:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Povezano

- [Tipovi čvorova](../reference/node-types.md) – Pregled svih tipova čvorova
- [Čvor Telegram](./telegram-node.md) – Obavijest pri grešci
- [Čvor Slack](./slack-node.md) – Obavijest pri grešci
- [Čvor Send Email](./send-email-node.md) – Email upozorenja
- [Čvor Throw Error](./throw-error-node.md) – Namjerne greške
