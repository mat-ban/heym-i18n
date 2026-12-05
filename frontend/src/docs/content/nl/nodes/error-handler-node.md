# Error Handler

De **Error Handler**-node vangt fouten op van elke node in de workflow. Indien aanwezig, wordt deze automatisch uitgevoerd wanneer een node mislukt. Er zijn geen inkomende verbindingen nodig—deze wordt geactiveerd door de workflow-engine.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 0 (geactiveerd bij fout) |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, en `$nodeLabel.message` wanneer `message` is ingesteld |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `label` | string | Node-identificatie (camelCase) |
| `message` | expression | Optioneel. Standaard (vooraf ingevuld op het canvas): `$error.message`. De tekst wordt als `message` aan de uitvoer toegevoegd. Daarin beschrijven `$error.message`, `$error.node_label`, `$error.node_type` en `$error.node_id` de fout |

## Foutcontext

Wanneer de error handler wordt uitgevoerd, zijn deze velden beschikbaar:

| Veld | Beschrijving |
|-------|-------------|
| `$errorHandler.error.message` | Foutmelding als string |
| `$errorHandler.error.node_label` | Label van de node die is mislukt |
| `$errorHandler.error.node_type` | Type van de mislukte node |
| `$errorHandler.error.node_id` | ID van de node die is mislukt |

## Gebruiksscenario's

- Verstuur [Telegram](./telegram-node.md)-, [Slack](./slack-node.md)- of [Send Email](./send-email-node.md)-meldingen bij een fout
- Log fouten naar externe systemen
- Retourneer een aangepaste foutrespons via [Output](./output-node.md)

Slechts één Error Handler per workflow.

## Voorbeeld

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Verbind met Output voor een aangepaste foutrespons:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Of verbind met Slack voor meldingen:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Gerelateerd

- [Node Types](../reference/node-types.md) – Overzicht van alle node-typen
- [Telegram Node](./telegram-node.md) – Melding bij fout
- [Slack Node](./slack-node.md) – Melding bij fout
- [Send Email Node](./send-email-node.md) – E-mailwaarschuwingen
- [Throw Error Node](./throw-error-node.md) – Opzettelijke fouten
