# Merge

Der **Merge**-Knoten wartet auf mehrere parallele Eingaben und kombiniert sie zu einer einzigen Ausgabe. Verwende ihn, wenn du Ergebnisse aus parallelen Branches zusammenführen musst, bevor du fortfährst.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | n (konfigurierbar) |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.merged` – Objekt mit den Eingaben aus jedem Branch |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `label` | string | Knoten-ID (camelCase) |
| `inputCount` | number | Anzahl der Eingaben, auf die gewartet wird (Standard: 2) |

## Wann verwenden

- Verwende ihn, wenn du Ergebnisse aus parallelen Branches **kombinieren** oder **zusammenführen** musst
- Verwende ihn **nicht** für parallele Workflows, die mit separaten [Output](./output-node.md)-Knoten enden
- Jeder Eingabe-Branch trägt zur zusammengeführten Ausgabe bei

## Beispiel

```json
{
  "type": "merge",
  "data": {
    "label": "combineResults",
    "inputCount": 2
  }
}
```

Verbinde mehrere Branches mit dem Merge-Knoten. Der Knoten wartet auf alle Eingaben, bevor er eine Ausgabe erzeugt. Wenn ein Condition oder Switch den Branch hinter einigen Eingaben überspringt, läuft der Merge mit den Eingaben, die ankommen, und die übersprungenen fehlen in `merged`. Wenn jede Eingabe übersprungen wird, werden auch der Merge und die nachfolgenden Knoten übersprungen.

## Verwandtes

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Parallele Ausführung](../reference/parallel-execution.md) – Wie parallele Branches ausgeführt werden
- [Workflow-Struktur](../reference/workflow-structure.md) – Kanten und Handles
