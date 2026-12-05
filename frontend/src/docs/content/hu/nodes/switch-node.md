# Switch

A **Switch** csomópont a végrehajtást különböző útvonalakra irányítja egy érték és az esetek (cases) összevetése alapján. N darab esetet támogat, valamint egy alapértelmezett (default) ágat.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | n (esetenként egy + alapértelmezett) |
| Kimenet | `$nodeLabel.branch` (`case-0`, `case-1`, … vagy `default`) és `$nodeLabel.value`. A bemenet nem kerül továbbadásra: egy korábbi csomópont mezőit a címkéje alapján olvashatja ki |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `label` | string | A csomópont azonosítója (camelCase) |
| `expression` | expression | A kiértékelendő érték (pl. `$input.category`) |
| `cases` | string[] | Az illesztendő esetértékek (pl. `["case1", "case2", "case3"]`) |

## Élkezelők (Edge Handles)

- Minden eset a saját indexe alapján elnevezett forráskezelőt kap: `case-0`, `case-1`, `case-2`, …
- `default` a nem illeszkedő értékekhez

## Példa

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

Az éleket úgy kapcsolja össze, hogy a `sourceHandle` értéke `case-0`, `case-1`, `case-2`, … legyen a sorrendben következő esetekhez, vagy `default` a nem illeszkedő értékekhez.

## Kapcsolódó

- [Csomóponttípusok](../reference/node-types.md) – Az összes csomóponttípus áttekintése
- [Condition csomópont](./condition-node.md) – If/else elágazás
- [Expression DSL](../reference/expression-dsl.md) – Kifejezés szintaxis
