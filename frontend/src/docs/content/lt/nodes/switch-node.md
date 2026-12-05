# Switch

**Switch** mazgas nukreipia vykdymą į skirtingus kelius, remiantis vertės atitikimu su atvejais. Palaiko N atvejų plius numatytąjį.

## Apžvalga

| Ypatybė | Vertė |
|---------|-------|
| Įvestys | 1 |
| Išvestys | n (po vieną kiekvienam atvejui + numatytasis) |
| Išvestis | `$nodeLabel.branch` (`case-0`, `case-1`, … arba `default`) ir `$nodeLabel.value`. Įvestis neperduodama: skaitykite ankstesnio mazgo laukus pagal jo žymę |

## Parametrai

| Parametras | Tipas | Aprašymas |
|------------|-------|-----------|
| `label` | string | Mazgo identifikatorius (camelCase) |
| `expression` | expression | Vertė, kurią reikia įvertinti (pvz., `$input.category`) |
| `cases` | string[] | Atvejų vertės, su kuriomis reikia atitikti (pvz., `["case1", "case2", "case3"]`) |

## Kraštų valdymas

- Kiekvienam atvejui priskiriama šaltinio rankenėlė, pavadinta pagal jo indeksą: `case-0`, `case-1`, `case-2`, …
- `default` nesutampančioms vertėms

## Pavyzdys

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

Sujunkite kraštus, nustatydami `sourceHandle` į `case-0`, `case-1`, `case-2`, … atvejams iš eilės arba `default` nesutampančioms vertėms.

## Susiję

- [Node Types](../reference/node-types.md) – Visų mazgų tipų apžvalga
- [Condition Node](./condition-node.md) – If/else šakos
- [Expression DSL](../reference/expression-dsl.md) – Išraiškos sintaksė
