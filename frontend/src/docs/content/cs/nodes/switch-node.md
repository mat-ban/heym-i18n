# Switch

Uzel **Switch** směruje spuštění do různých cest na základě porovnání hodnoty s případy. Podporuje N případů plus výchozí větev.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | n (jeden pro každý případ + výchozí) |
| Výstup | `$nodeLabel.branch` (`case-0`, `case-1`, … nebo `default`) a `$nodeLabel.value`. Vstup se nepředává dál: čtěte pole dřívějšího uzlu podle jeho popisku |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `label` | string | Identifikátor uzlu (camelCase) |
| `expression` | expression | Hodnota k vyhodnocení (např. `$input.category`) |
| `cases` | string[] | Hodnoty případů k porovnání (např. `["case1", "case2", "case3"]`) |

## Handly hran

- Každý případ získá zdrojový handle pojmenovaný podle svého indexu: `case-0`, `case-1`, `case-2`, …
- `default` pro neodpovídající hodnoty

## Příklad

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

Propojte hrany s `sourceHandle` nastaveným na `case-0`, `case-1`, `case-2`, … pro případy v pořadí, nebo `default` pro neodpovídající hodnoty.

## Související

- [Typy uzlů](../reference/node-types.md) – Přehled všech typů uzlů
- [Uzel Condition](./condition-node.md) – Větvení if/else
- [Expression DSL](../reference/expression-dsl.md) – Syntaxe výrazů
