# Fehlerbehandlung

Der **Fehlerbehandlung**-Knoten fängt Fehler von jedem Knoten im Workflow ab. Wenn er vorhanden ist, wird er automatisch ausgeführt, wenn ein beliebiger Knoten fehlschlägt. Es sind keine eingehenden Verbindungen erforderlich – er wird von der Workflow-Engine ausgelöst.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 (wird bei Fehler ausgelöst) |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` und `$nodeLabel.message`, wenn `message` gesetzt ist |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `label` | string | Knoten-Bezeichner (camelCase) |
| `message` | expression | Optional. Standard (auf dem Canvas vorausgefüllt): `$error.message`. Sein Text wird der Ausgabe als `message` hinzugefügt. Darin beschreiben `$error.message`, `$error.node_label`, `$error.node_type` und `$error.node_id` den Fehler |

## Fehlerkontext

Wenn der Error Handler ausgeführt wird, sind diese Felder verfügbar:

| Feld | Beschreibung |
|-------|-------------|
| `$errorHandler.error.message` | Fehlermeldungs-String |
| `$errorHandler.error.node_label` | Label des Knotens, der fehlgeschlagen ist |
| `$errorHandler.error.node_type` | Typ des fehlgeschlagenen Knotens |
| `$errorHandler.error.node_id` | ID des Knotens, der fehlgeschlagen ist |

## Anwendungsfälle

- Senden von [Telegram](./telegram-node.md)-, [Slack](./slack-node.md)- oder [Send Email](./send-email-node.md)-Benachrichtigungen bei Fehlschlag
- Fehler in externe Systeme protokollieren
- Zurückgeben einer benutzerdefinierten Fehlerantwort über [Output](./output-node.md)

Nur ein Error Handler pro Workflow.

## Beispiel

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Mit Output für benutzerdefinierte Fehlerantwort verbinden:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Oder mit Slack für Benachrichtigungen verbinden:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Verwandte Themen

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Telegram-Knoten](./telegram-node.md) – Bei Fehler benachrichtigen
- [Slack-Knoten](./slack-node.md) – Bei Fehler benachrichtigen
- [E-Mail senden](./send-email-node.md) – E-Mail-Warnungen
- [Fehler auslösen](./throw-error-node.md) – Absichtliche Fehler
