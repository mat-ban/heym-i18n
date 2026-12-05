# Switch

Węzeł **Switch** kieruje wykonanie do różnych ścieżek na podstawie dopasowania wartości do przypadków. Obsługuje N przypadków oraz gałąź domyślną.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 1 |
| Wyjścia | n (po jednym na każdy przypadek + domyślne) |
| Wyjście | `$nodeLabel.branch` (`case-0`, `case-1`, … lub `default`) oraz `$nodeLabel.value`. Wejście nie jest przekazywane dalej: odczytaj pola wcześniejszego węzła po jego etykiecie |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `label` | string | Identyfikator węzła (camelCase) |
| `expression` | expression | Wartość do ewaluacji (np. `$input.category`) |
| `cases` | string[] | Wartości przypadków do dopasowania (np. `["case1", "case2", "case3"]`) |

## Uchwyty krawędzi

- Każdy przypadek otrzymuje uchwyt źródłowy nazwany według jego indeksu: `case-0`, `case-1`, `case-2`, …
- `default` dla wartości niedopasowanych

## Przykład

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

Połącz krawędzie z `sourceHandle` ustawionym na `case-0`, `case-1`, `case-2`, … dla kolejnych przypadków lub `default` dla wartości niedopasowanych.

## Powiązane

- [Typy węzłów](../reference/node-types.md) – Przegląd wszystkich typów węzłów
- [Węzeł Condition](./condition-node.md) – Rozgałęzianie if/else
- [Expression DSL](../reference/expression-dsl.md) – Składnia wyrażeń
