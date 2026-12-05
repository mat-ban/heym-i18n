# Error Handler

**Error Handler** mezgls uztver kļūdas no jebkura mezgla workflow. Kad tas ir pievienots, tas tiek palaists automātiski, kad jebkurš mezgls sabojājas. Ienākošie savienojumi nav nepieciešami – to aktivizē workflow dzinējs.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 0 (aktivizēts kļūdas gadījumā) |
| Izvades | 1 |
| Izvade | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` un `$nodeLabel.message`, kad `message` ir iestatīts |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `label` | string | Mezgla identifikators (camelCase) |
| `message` | expression | Neobligāts. Noklusējums (uz audekla iepriekš aizpildīts): `$error.message`. Tā teksts tiek pievienots izvadei kā `message`. Tā iekšienē `$error.message`, `$error.node_label`, `$error.node_type` un `$error.node_id` apraksta kļūdu |

## Kļūdas konteksts

Kad error handler tiek palaists, ir pieejami šie lauki:

| Lauks | Apraksts |
|-------|-------------|
| `$errorHandler.error.message` | Kļūdas ziņojuma virkne |
| `$errorHandler.error.node_label` | Tā mezgla label, kurš sabojājās |
| `$errorHandler.error.node_type` | Sabojātā mezgla tips |
| `$errorHandler.error.node_id` | Tā mezgla ID, kurš sabojājās |

## Lietošanas gadījumi

- Sūtīt [Telegram](./telegram-node.md), [Slack](./slack-node.md) vai [Send Email](./send-email-node.md) paziņojumus kļūdas gadījumā
- Reģistrēt kļūdas ārējās sistēmās
- Atgriezt pielāgotu kļūdas atbildi, izmantojot [Output](./output-node.md)

Tikai viens Error Handler uz vienu workflow.

## Piemērs

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Savienojiet ar Output, lai iegūtu pielāgotu kļūdas atbildi:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Vai savienojiet ar Slack, lai saņemtu paziņojumus:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Saistītie

- [Mezglu tipi](../reference/node-types.md) – Visu mezglu tipu pārskats
- [Telegram mezgls](./telegram-node.md) – Paziņot par kļūdu
- [Slack mezgls](./slack-node.md) – Paziņot par kļūdu
- [Send Email mezgls](./send-email-node.md) – E-pasta brīdinājumi
- [Throw Error mezgls](./throw-error-node.md) – Apzinātas kļūdas
