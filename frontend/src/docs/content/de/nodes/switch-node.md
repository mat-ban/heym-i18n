# Switch-Knoten

Der **Switch-Knoten** leitet die Ausführung basierend auf der Übereinstimmung eines Werts mit Fällen auf verschiedene Pfade. Unterstützt N Fälle plus einen Standardfall.

## Übersicht

| Eigenschaft | Wert |
|---|---|
| Eingänge | 1 |
| Ausgänge | n (ein Ausgang pro Fall + `default`) |
| Ausgabe | `$nodeLabel.branch` (`case-0`, `case-1`, … oder `default`) und `$nodeLabel.value`. Die Eingabe wird nicht weitergegeben: Lesen Sie die Felder eines früheren Knotens über dessen Label |

## Parameter

| Parameter | Typ | Beschreibung |
|---|---|---|
| `label` | string | Knoten-Bezeichner (camelCase) |
| `expression` | expression | Auszuwertender Wert (z. B. `$input.category`) |
| `cases` | string[] | Zu vergleichende Fallwerte (z. B. `["case1", "case2", "case3"]`) |

## Edge-Handles

- Jeder Fall erhält einen Quell-Handle, benannt nach seinem Index: `case-0`, `case-1`, `case-2`, …
- `default` für Werte ohne Übereinstimmung

## Beispiel

```json
{
  "type": "switch",
  "data": {
    "label": "routeByCategory",
    "expression": "$classifier.category",
    "cases": ["sales", "support", "billing"]
  }
}
```

Verbinden Sie Kanten mit `sourceHandle` auf `case-0`, `case-1`, `case-2`, … für die Fälle in Reihenfolge oder `default` für Werte ohne Übereinstimmung.

## Verwandte Themen

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Bedingungs-Knoten](./condition-node.md) – If/else-Verzweigung
- [Ausdrucks-DSL](../reference/expression-dsl.md) – Ausdruckssyntax
