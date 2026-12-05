# Preklop

**Preklop** vozlišče usmerja izvajanje na različne poti na podlagi ujemanja vrednosti s primeri. Podpira N primerov plus privzeto.

## Pregled

| Lastnost | Vrednost |
|----------|----------|
| Vhodi | 1 |
| Izhodi | n (en za vsak primer + privzeto) |
| Izhod | `$nodeLabel.branch` (`case-0`, `case-1`, … ali `default`) in `$nodeLabel.value`. Vhod se ne posreduje: polja prejšnjega vozlišča berite po njegovi oznaki |

## Parametri

| Parameter | Tip | Opis |
|-----------|-----|------|
| `label` | niz | Identifikator vozlišča (camelCase) |
| `expression` | izraz | Vrednost za oceno (npr. `$input.category`) |
| `cases` | niz[] | Vrednosti primerov za ujemanje (npr. `["case1", "case2", "case3"]`) |

## Ročaji robov

- Vsak primer dobi izvorni ročaj, poimenovan po svojem indeksu: `case-0`, `case-1`, `case-2`, …
- `default` za neujemajoče vrednosti

## Primer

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

Povežite robove z `sourceHandle`, nastavljenim na `case-0`, `case-1`, `case-2`, … za primere po vrstnem redu ali `default` za neujemajoče vrednosti.

## Sorodno

- [Vrste vozlišč](../reference/node-types.md) – Pregled vseh vrst vozlišč
- [Pogojno vozlišče](./condition-node.md) – If/else razvejitve
- [Izrazni DSL](../reference/expression-dsl.md) – Sintaksa izrazov
