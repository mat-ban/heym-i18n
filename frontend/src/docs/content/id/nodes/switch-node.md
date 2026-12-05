# Switch

Node **Switch** mengarahkan eksekusi ke jalur yang berbeda berdasarkan pencocokan nilai terhadap case. Mendukung N case ditambah default.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | n (satu per case + default) |
| Output | `$nodeLabel.branch` (`case-0`, `case-1`, … atau `default`) dan `$nodeLabel.value`. Input tidak diteruskan: baca field node sebelumnya berdasarkan labelnya |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `label` | string | Pengidentifikasi node (camelCase) |
| `expression` | expression | Nilai yang akan dievaluasi (misalnya `$input.category`) |
| `cases` | string[] | Nilai case yang akan dicocokkan (misalnya `["case1", "case2", "case3"]`) |

## Edge Handle

- Setiap case mendapatkan source handle yang dinamai sesuai indeksnya: `case-0`, `case-1`, `case-2`, …
- `default` untuk nilai yang tidak cocok

## Contoh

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

Hubungkan edge dengan `sourceHandle` yang diatur ke `case-0`, `case-1`, `case-2`, … untuk case secara berurutan, atau `default` untuk nilai yang tidak cocok.

## Terkait

- [Node Types](../reference/node-types.md) – Ikhtisar semua tipe node
- [Condition Node](./condition-node.md) – Percabangan If/else
- [Expression DSL](../reference/expression-dsl.md) – Sintaks ekspresi
