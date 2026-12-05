# Hata İşleyici

**Error Handler** düğümü, workflow içindeki herhangi bir düğümden gelen hataları yakalar. Mevcut olduğunda, herhangi bir düğüm başarısız olduğunda otomatik olarak çalışır. Gelen bağlantıya gerek yoktur—workflow motoru tarafından tetiklenir.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 0 (hata durumunda tetiklenir) |
| Çıkışlar | 1 |
| Çıkış | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` ve `message` ayarlandığında `$nodeLabel.message` |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `label` | string | Düğüm tanımlayıcısı (camelCase) |
| `message` | expression | İsteğe bağlı. Varsayılan (tuval üzerinde önceden doldurulur): `$error.message`. Metni, çıktıya `message` olarak eklenir. İçindeki `$error.message`, `$error.node_label`, `$error.node_type` ve `$error.node_id` hatayı tanımlar |

## Hata Bağlamı

Error handler çalıştığında, aşağıdaki alanlar kullanılabilir:

| Alan | Açıklama |
|-------|-------------|
| `$errorHandler.error.message` | Hata mesajı dizesi |
| `$errorHandler.error.node_label` | Başarısız olan düğümün etiketi |
| `$errorHandler.error.node_type` | Başarısız düğümün türü |
| `$errorHandler.error.node_id` | Başarısız olan düğümün ID'si |

## Kullanım Senaryoları

- Başarısızlık durumunda [Telegram](./telegram-node.md), [Slack](./slack-node.md) veya [Send Email](./send-email-node.md) bildirimleri gönderin
- Hataları harici sistemlere kaydedin
- [Output](./output-node.md) aracılığıyla özel bir hata yanıtı döndürün

Workflow başına yalnızca bir Error Handler bulunabilir.

## Örnek

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Özel hata yanıtı için Output'a bağlayın:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Veya bildirimler için Slack'e bağlayın:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## İlgili

- [Node Types](../reference/node-types.md) – Tüm düğüm türlerine genel bakış
- [Telegram Node](./telegram-node.md) – Hata durumunda bildirim
- [Slack Node](./slack-node.md) – Hata durumunda bildirim
- [Send Email Node](./send-email-node.md) – E-posta uyarıları
- [Throw Error Node](./throw-error-node.md) – Kasıtlı hatalar
