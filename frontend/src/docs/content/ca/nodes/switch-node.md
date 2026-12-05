# Switch

El node **Switch** encamina l'execució cap a diferents camins basant-se en la coincidència d'un valor amb els casos definits. Admet N casos més un cas per defecte.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 1 |
| Sortides | n (una per cas + per defecte) |
| Sortida | `$nodeLabel.branch` (`case-0`, `case-1`, … o `default`) i `$nodeLabel.value`. L'entrada no es transmet: llegiu els camps d'un node anterior pel seu label |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `label` | string | Identificador del node (camelCase) |
| `expression` | expression | Valor a avaluar (p. ex. `$input.category`) |
| `cases` | string[] | Valors de cas a comparar (p. ex. `["case1", "case2", "case3"]`) |

## Handles de connexió

- Cada cas obté un handle d'origen amb el nom del seu índex: `case-0`, `case-1`, `case-2`, …
- `default` per als valors que no coincideixen

## Exemple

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

Connecteu les arestes amb `sourceHandle` establert a `case-0`, `case-1`, `case-2`, … per als casos en ordre, o `default` per als valors que no coincideixen.

## Relacionat

- [Node Types](../reference/node-types.md) – Visió general de tots els tipus de node
- [Condition Node](./condition-node.md) – Ramificació if/else
- [Expression DSL](../reference/expression-dsl.md) – Sintaxi d'expressions
