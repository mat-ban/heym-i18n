# Execute

Der **Execute**-Knoten ruft einen anderen Workflow (Sub-Workflow) auf und übergibt Eingaben an ihn. Verwende ihn für wiederverwendbare Logik, nicht für Datentransformationen – dafür ist [Set](./set-node.md) zuständig.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.outputs.output.result`, `$nodeLabel.status`, `$nodeLabel.workflow_id` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `label` | string | Knoten-ID (camelCase) |
| `executeWorkflowId` | UUID | ID des auszuführenden Workflows |
| `executeInput` | expression | Einzelne Eingabe (für Workflows mit einem Eingabefeld) |
| `executeInputMappings` | array | `{ key, value }` für mehrere Eingaben. `key` = Name des Eingabefelds im Ziel-Workflow. |
| `executeDoNotWait` | boolean | Wenn `true`, wird der Sub-Workflow im Hintergrund ausgelöst, ohne darauf zu warten. Ausgabe: `{ "status": "dispatched", "workflow_id": "..." }`. Standard: `false`. |

## Antwortformat

```json
{
  "workflow_id": "uuid",
  "status": "success",
  "outputs": {
    "output": { "result": "the output value" }
  },
  "execution_time_ms": 1297.63
}
```

## Fehlerbehandlung

Wenn der ausgeführte Sub-Workflow fehlschlägt, schlägt der Execute-Knoten mit der Fehlermeldung des Sub-Workflows fehl und markiert den aufrufenden Lauf als fehlgeschlagen (`status: "error"`). Um Fehler von Sub-Workflows zu behandeln, ohne den übergeordneten Workflow fehlschlagen zu lassen, aktiviere **On Error** (`onErrorEnabled`) in den Einstellungen des Knotens, um die Ausführung über den Fehler-Branch zu leiten.

> **Hinweis zu Wiederholungen:** Wenn **Retry on failure** am Execute-Knoten aktiviert ist, führt jeder Versuch den gesamten Sub-Workflow erneut von Anfang an aus. Alle Schritte mit Nebenwirkungen (etwa das Erstellen von Tabellenzeilen, das Schreiben von Dateien oder das Senden externer Benachrichtigungen), die vor dem Fehlschlag des Sub-Workflows ausgeführt wurden, werden bei jedem Wiederholungsversuch erneut ausgeführt.

## Nicht warten

Wenn `executeDoNotWait: true` gesetzt ist, löst der Knoten den Sub-Workflow in einem Hintergrund-Thread aus und gibt sofort zurück:

```json
{
  "status": "dispatched",
  "workflow_id": "uuid"
}
```

Der übergeordnete Workflow fährt mit dem nächsten Knoten fort, ohne zu warten. Der Ausführungsdatensatz des Sub-Workflows wird asynchron in das Trace geschrieben, wenn er abgeschlossen ist. Verwende dies, wenn das Ergebnis des Sub-Workflows nachgelagert nicht benötigt wird.

## Einzelne Eingabe

```json
{
  "type": "execute",
  "data": {
    "label": "callWorkflow",
    "executeWorkflowId": "workflow-uuid",
    "executeInput": "$userInput.body.text"
  }
}
```

## Mehrere Eingaben

Wenn der Ziel-Workflow mehrere Eingabefelder hat, verwende `executeInputMappings`:
```json
{
  "type": "execute",
  "data": {
    "label": "callWorkflow",
    "executeWorkflowId": "workflow-uuid",
    "executeInputMappings": [
      {"key": "text", "value": "$userInput.body.prompt"},
      {"key": "imageUrl", "value": "$userInput.body.image"}
    ]
  }
}
```

Der `key` muss mit den Schlüsseln von `inputFields` im [Eingabe-Knoten](./input-node.md) des Ziel-Workflows übereinstimmen.

## Verwandtes

- [Canvas-Funktionen](../reference/canvas-features.md) – In Sub-Workflow auslagern, um Execute-Knoten aus ausgewählten Knoten zu erstellen
- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Eingabe-Knoten](./input-node.md) – Eingabefelder des Ziel-Workflows
- [Set-Knoten](./set-node.md) – Datentransformation (keine Workflow-Aufrufe)
