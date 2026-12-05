# Switch

**Switch**-solmu ohjaa suorituksen eri poluille arvon ja vaihtoehtojen perusteella. Tukee N määrää vaihtoehtoja sekä oletuspolkua.

## Yleiskatsaus

| Ominaisuus | Arvo |
|------------|------|
| Syötteet | 1 |
| Tulosteet | n (yksi per vaihtoehto + oletus) |
| Tuloste | `$nodeLabel.branch` (`case-0`, `case-1`, … tai `default`) ja `$nodeLabel.value`. Syöte ei välity eteenpäin: lue aiemman solmun kentät sen labelin perusteella |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|--------|--------|
| `label` | merkkijono | Solmun tunniste (camelCase) |
| `expression` | lauseke | Arvo, jota arvioidaan (esim. `$input.category`) |
| `cases` | merkkijono[] | Vaihtoehtoarvot, joita verrataan (esim. `["case1", "case2", "case3"]`) |

## Reunakäsittely

- Jokaiselle vaihtoehdolle on lähdekahva, joka on nimetty sen indeksin mukaan: `case-0`, `case-1`, `case-2`, …
- `default` arvoille, jotka eivät vastaa mitään vaihtoehtoa

## Esimerkki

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

Yhdistä reunat asettamalla `sourceHandle` arvoon `case-0`, `case-1`, `case-2`, … vaihtoehtojen mukaisessa järjestyksessä tai `default` vastaamattomille arvoille.

## Liittyvät aiheet

- [Solmutyypit](../reference/node-types.md) – Yleiskatsaus kaikista solmutyypeistä
- [Ehtosolmu](./condition-node.md) – If/else-haarautuminen
- [Expression DSL](../reference/expression-dsl.md) – Lausekkeiden syntaksi
