# Switch

Ο **node** Switch δρομολογεί την εκτέλεση σε διαφορετικές διαδρομές με βάση την αντιστοίχιση μιας τιμής με περιπτώσεις (cases). Υποστηρίζει N περιπτώσεις συν μια προεπιλεγμένη (default).

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 1 |
| Έξοδοι | n (μία ανά περίπτωση + default) |
| Έξοδος | `$nodeLabel.branch` (`case-0`, `case-1`, … ή `default`) και `$nodeLabel.value`. Η είσοδος δεν μεταβιβάζεται: διαβάστε τα πεδία ενός προηγούμενου node από το label του |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `label` | string | Αναγνωριστικό node (camelCase) |
| `expression` | expression | Τιμή προς αξιολόγηση (π.χ. `$input.category`) |
| `cases` | string[] | Τιμές περιπτώσεων προς αντιστοίχιση (π.χ. `["case1", "case2", "case3"]`) |

## Edge Handles

- Κάθε περίπτωση αποκτά ένα source handle με όνομα βάσει του δείκτη της: `case-0`, `case-1`, `case-2`, …
- `default` για τιμές που δεν αντιστοιχίζονται

## Παράδειγμα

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

Συνδέστε edges με το `sourceHandle` ορισμένο σε `case-0`, `case-1`, `case-2`, … για τις περιπτώσεις με τη σειρά ή σε `default` για τιμές που δεν αντιστοιχίζονται.

## Σχετικά

- [Node Types](../reference/node-types.md) – Επισκόπηση όλων των τύπων node
- [Condition Node](./condition-node.md) – Διακλάδωση If/else
- [Expression DSL](../reference/expression-dsl.md) – Σύνταξη εκφράσεων
