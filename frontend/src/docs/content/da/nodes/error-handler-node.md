# Error Handler

**Error Handler**-noden fanger fejl fra enhver node i workflowet. Når den er til stede, køres den automatisk, når en node fejler. Der kræves ingen indgående forbindelser - den udløses af workflow-motoren.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 0 (udløses ved fejl) |
| Outputs | 1 |
| Output | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` og `$nodeLabel.message`, når `message` er angivet |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `label` | string | Node-identifikator (camelCase) |
| `message` | expression | Valgfri. Standard (forudfyldt på canvas): `$error.message`. Dens tekst føjes til outputtet som `message`. Indeni beskriver `$error.message`, `$error.node_label`, `$error.node_type` og `$error.node_id` fejlen |

## Fejlkontekst

Når error handler kører, er disse felter tilgængelige:

| Felt | Beskrivelse |
|-------|-------------|
| `$errorHandler.error.message` | Fejlmeddelelse som streng |
| `$errorHandler.error.node_label` | Label på den node, der fejlede |
| `$errorHandler.error.node_type` | Type af den fejlende node |
| `$errorHandler.error.node_id` | ID på den node, der fejlede |

## Anvendelsestilfælde

- Send notifikationer ved fejl via [Telegram](./telegram-node.md), [Slack](./slack-node.md) eller [Send Email](./send-email-node.md)
- Log fejl til eksterne systemer
- Returner en tilpasset fejlrespons via [Output](./output-node.md)

Kun én Error Handler pr. workflow.

## Eksempel

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Forbind til Output for tilpasset fejlrespons:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Eller forbind til Slack for notifikationer:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Relateret

- [Node-typer](../reference/node-types.md) – Oversigt over alle node-typer
- [Telegram Node](./telegram-node.md) – Notifikation ved fejl
- [Slack Node](./slack-node.md) – Notifikation ved fejl
- [Send Email Node](./send-email-node.md) – Email-advarsler
- [Throw Error Node](./throw-error-node.md) – Bevidst udløste fejl
