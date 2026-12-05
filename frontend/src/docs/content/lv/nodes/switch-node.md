# Switch

**Switch** mezgls maršrutē izpildi uz dažādiem ceļiem, pamatojoties uz vērtības saskaņošanu ar gadījumiem. Atbalsta N gadījumus plus noklusējuma gadījumu.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | n (pa vienai katram gadījumam + noklusējuma) |
| Izvade | `$nodeLabel.branch` (`case-0`, `case-1`, … vai `default`) un `$nodeLabel.value`. Ievade netiek nodota tālāk: lasiet iepriekšējā mezgla laukus pēc tā label |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `label` | string | Mezglu identifikators (camelCase) |
| `expression` | expression | Novērtējamā vērtība (piem., `$input.category`) |
| `cases` | string[] | Saskaņojamās gadījumu vērtības (piem., `["case1", "case2", "case3"]`) |

## Malu rokturi

- Katrs gadījums iegūst avota rokturi, kas nosaukts pēc tā indeksa: `case-0`, `case-1`, `case-2`, …
- `default` vērtībām, kas neatbilst nevienam gadījumam

## Piemērs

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

Savienojiet malas ar `sourceHandle`, kas iestatīts uz `case-0`, `case-1`, `case-2`, … gadījumiem to secībā, vai `default` vērtībām, kas neatbilst nevienam gadījumam.

## Saistītais

- [Mezglu tipi](../reference/node-types.md) – Visu mezglu tipu pārskats
- [Condition mezgls](./condition-node.md) – If/else zarošana
- [Expression DSL](../reference/expression-dsl.md) – Izteiksmju sintakse
