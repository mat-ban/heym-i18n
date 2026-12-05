# Switch

**Switch** düğümü, bir değeri case'lerle eşleştirerek yürütmeyi farklı yollara yönlendirir. N adet case ve bir varsayılan (default) durumu destekler.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | n (her case için bir tane + default) |
| Çıkış | `$nodeLabel.branch` (`case-0`, `case-1`, … veya `default`) ve `$nodeLabel.value`. Girdi aktarılmaz: önceki bir düğümün alanlarını etiketiyle okuyun |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `label` | string | Düğüm tanımlayıcısı (camelCase) |
| `expression` | expression | Değerlendirilecek değer (örn. `$input.category`) |
| `cases` | string[] | Eşleştirilecek case değerleri (örn. `["case1", "case2", "case3"]`) |

## Kenar Tutamaçları (Edge Handles)

- Her case, indeksine göre adlandırılan bir kaynak tutamaç alır: `case-0`, `case-1`, `case-2`, …
- Eşleşmeyen değerler için `default`

## Örnek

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

Kenarları (edge), case'ler için sırasıyla `sourceHandle` değerini `case-0`, `case-1`, `case-2`, … veya eşleşmeyen değerler için `default` olarak ayarlayarak bağlayın.

## İlgili Konular

- [Düğüm Türleri](../reference/node-types.md) – Tüm düğüm türlerine genel bakış
- [Condition Düğümü](./condition-node.md) – If/else dallanması
- [Expression DSL](../reference/expression-dsl.md) – Expression sözdizimi
