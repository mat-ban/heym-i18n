# Bedingungs-Knoten

Der **Bedingungs-Knoten** (Condition) teilt den Ausführungsfluss basierend auf einem booleschen logischen Ausdruck in einen `true`- und einen `false`-Zweig.

## Übersicht

| Eigenschaft | Wert |
|---|---|
| Eingänge | 1 |
| Ausgänge | 2 (`true`, `false`) |
| Ausgabe | `$nodeLabel.branch` (`"true"` oder `"false"`). Die Eingabe wird nicht weitergegeben: Lesen Sie die Felder eines früheren Knotens über dessen Label, z. B. `$userInput.body.text` |

## Parameter

| Parameter | Typ | Beschreibung |
|---|---|---|
| `label` | string | Knoten-Bezeichner (camelCase) |
| `condition` | expression | JavaScript-ähnlicher Ausdruck (z. B. `$input.text.length > 0`) |

## Edge-Handles

- **Quell-Handle `true`** – wenn die Bedingung truthy ergibt
- **Quell-Handle `false`** – wenn die Bedingung falsy ergibt

## Ausdrucksoperatoren

Unterstützt: `==`, `!=`, `>`, `<`, `>=`, `<=`, `&&`, `||`, `.length`, `.contains()` usw. Siehe [Ausdrucks-DSL](../reference/expression-dsl.md).

## Beispiel

```json
{
  "type": "condition",
  "data": {
    "label": "checkInput",
    "condition": "$userInput.body.text.length > 0"
  }
}
```

Verbinden Sie Kanten mit `sourceHandle: "true"` oder `sourceHandle: "false"`, um zu unterschiedlichen Zweigen zu leiten.

## Verwandte Themen

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Switch-Knoten](./switch-node.md) – Mehrwege-Verzweigung nach Wert
- [Ausdrucks-DSL](../reference/expression-dsl.md) – Bedingungssyntax
- [Ausdrucksauswertungs-Dialog](../reference/expression-evaluation-dialog.md) – Erweiterbarer Editor mit Live-Backend-Vorschau für Bedingungen
