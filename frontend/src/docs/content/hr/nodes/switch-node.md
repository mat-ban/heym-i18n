# Switch

**Switch** čvor usmjerava izvršavanje na različite putanje na temelju usklađivanja vrijednosti s slučajevima. Podržava N slučajeva plus zadani.

## Pregled

| Svojstvo | Vrijednost |
|----------|------------|
| Ulazi | 1 |
| Izlazi | n (jedan po slučaju + zadani) |
| Izlaz | `$nodeLabel.branch` (`case-0`, `case-1`, … ili `default`) i `$nodeLabel.value`. Ulaz se ne prosljeđuje: čitajte polja prethodnog čvora prema njegovoj oznaci |

## Parametri

| Parametar | Tip | Opis |
|-----------|-----|------|
| `label` | string | Identifikator čvora (camelCase) |
| `expression` | expression | Vrijednost za evaluaciju (npr. `$input.category`) |
| `cases` | string[] | Vrijednosti slučajeva za usklađivanje (npr. `["case1", "case2", "case3"]`) |

## Ručke rubova

- Svaki slučaj dobiva izvornu ručku nazvanu po svom indeksu: `case-0`, `case-1`, `case-2`, …
- `default` za neusklađene vrijednosti

## Primjer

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

Povežite rubove s `sourceHandle` postavljenim na `case-0`, `case-1`, `case-2`, … za slučajeve redom ili `default` za neusklađene vrijednosti.

## Povezano

- [Node Types](../reference/node-types.md) – Pregled svih tipova čvorova
- [Condition Node](./condition-node.md) – If/else grananje
- [Expression DSL](../reference/expression-dsl.md) – Sintaksa izraza
