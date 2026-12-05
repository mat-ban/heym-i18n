# Felhanterare

**Felhanterare**-noden fångar fel från valfri nod i workflowet. När den finns körs den automatiskt när en nod misslyckas. Inga inkommande anslutningar behövs – den utlöses av workflow-motorn.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Ingångar | 0 (utlöses vid fel) |
| Utgångar | 1 |
| Utdata | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` och `$nodeLabel.message` när `message` är angivet |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `label` | string | Nodidentifierare (camelCase) |
| `message` | expression | Valfri. Standard (förifylld på canvasen): `$error.message`. Dess text läggs till i utdata som `message`. Inuti den beskriver `$error.message`, `$error.node_label`, `$error.node_type` och `$error.node_id` felet |

## Felkontext

När felhanteraren körs är följande fält tillgängliga:

| Fält | Beskrivning |
|------|-------------|
| `$errorHandler.error.message` | Felmeddelandesträng |
| `$errorHandler.error.node_label` | Etikett för noden som misslyckades |
| `$errorHandler.error.node_type` | Typ av den misslyckade noden |
| `$errorHandler.error.node_id` | ID för noden som misslyckades |

## Användningsområden

- Skicka aviseringar via [Telegram](./telegram-node.md), [Slack](./slack-node.md) eller [Send Email](./send-email-node.md) vid fel
- Logga fel till externa system
- Returnera ett anpassat felsvar via [Output](./output-node.md)

Endast en felhanterare per workflow.

## Exempel

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Anslut till Output för anpassat felsvar:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Eller anslut till Slack för aviseringar:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Relaterat

- [Nodtyper](../reference/node-types.md) – Översikt över alla nodtyper
- [Telegram-nod](./telegram-node.md) – Avisera vid fel
- [Slack-nod](./slack-node.md) – Avisera vid fel
- [Send Email-nod](./send-email-node.md) – E-postaviseringar
- [Throw Error-nod](./throw-error-node.md) – Avsiktliga fel
