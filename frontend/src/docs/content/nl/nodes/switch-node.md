# Switch

De **Switch**-node routeert de uitvoering naar verschillende paden op basis van het matchen van een waarde tegen cases. Ondersteunt N cases plus een standaardoptie.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | n (één per case + standaard) |
| Uitvoer | `$nodeLabel.branch` (`case-0`, `case-1`, … of `default`) en `$nodeLabel.value`. De invoer wordt niet doorgegeven: lees de velden van een eerdere node via het label |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `label` | string | Node-identificatie (camelCase) |
| `expression` | expression | Waarde om te evalueren (bijv. `$input.category`) |
| `cases` | string[] | Case-waarden om te matchen (bijv. `["case1", "case2", "case3"]`) |

## Edge-handles

- Elke case krijgt een source-handle genoemd naar zijn index: `case-0`, `case-1`, `case-2`, …
- `default` voor niet-overeenkomende waarden

## Voorbeeld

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

Verbind edges met `sourceHandle` ingesteld op `case-0`, `case-1`, `case-2`, … voor de cases in volgorde, of `default` voor niet-overeenkomende waarden.

## Gerelateerd

- [Node-typen](../reference/node-types.md) – Overzicht van alle node-typen
- [Condition-node](./condition-node.md) – If/else-vertakking
- [Expression DSL](../reference/expression-dsl.md) – Expressiesyntaxis
