# RabbitMQ

**RabbitMQ** düğümü, RabbitMQ kuyruklarından ve exchange'lerinden mesaj gönderir veya alır. Mesaj güdümlü iş akışları ve olay işleme için kullanın.

## Genel Bakış

| Özellik | Değer |
|----------|-------|
| Girişler | 1 |
| Çıkışlar | 1 |
| Çıktı | `$nodeLabel.status`, `$nodeLabel.message_id` (gönderme); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (alma) |

## Parametreler

| Parametre | Tür | Açıklama |
|-----------|------|-------------|
| `credentialId` | UUID | [Credentials](../tabs/credentials-tab.md) bölümünden RabbitMQ kimlik bilgisi |
| `rabbitmqOperation` | `"send"` \| `"receive"` | İşlem türü |
| `rabbitmqExchange` | string | Exchange adı (gönderme için isteğe bağlı) |
| `rabbitmqRoutingKey` | string | Routing key (gönderme için) |
| `rabbitmqQueueName` | string | Kuyruk adı (alma için zorunlu, gönderme için isteğe bağlı) |
| `rabbitmqMessageBody` | expression | Gönderme için mesaj gövdesi (ifadeleri destekler) |
| `rabbitmqDelayMs` | number | x-delay başlığı (ms cinsinden) (delayed message plugin) |

## İşlemler

### Gönderme

Bir kuyruğa veya exchange'e mesaj yayınlar.

| Alan | Zorunlu | Açıklama |
|-------|----------|-------------|
| `rabbitmqMessageBody` | evet | JSON veya string gövde |
| `rabbitmqQueueName` | isteğe bağlı | Doğrudan kuyruk hedefi |
| `rabbitmqExchange` | isteğe bağlı | Exchange adı |
| `rabbitmqRoutingKey` | isteğe bağlı | Routing key |
| `rabbitmqDelayMs` | isteğe bağlı | Gecikme (milisaniye cinsinden) |

**Çıktı:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Alma

Tetikleme modu: workflow, yapılandırılan kuyruktan bir ileti geldiğinde başlar. Tetikleyici olarak kullanıldığında gelen kenar gerekmez.

**Çıktı alanları:**
- `$nodeLabel.body`: İleti payload'ı (ayrıştırılmış JSON değeri veya JSON geçersizse özgün metin)
- `$nodeLabel.headers`: İleti başlıkları sözlüğü (JSON uyumluluğu için normalleştirilmiş değerler)
- `$nodeLabel.message_id`: İleti kimliği dize olarak veya `null`
- `$nodeLabel.routing_key`: Routing key dize olarak
- `$nodeLabel.exchange`: Exchange adı dize olarak
- `$nodeLabel.timestamp`: İletinin ISO 8601 dizesi olarak biçimlendirilmiş zaman damgası veya `null`

#### Header Normalizasyonu

RabbitMQ header'ları, tam JSON uyumluluğu sağlamak için ileti teslimi sırasında normalleştirilir:
- **datetime / date**: ISO 8601 dizelerine dönüştürülür
- **bytes / bytearray**: Geçersiz bayt dizileri değiştirilerek UTF-8 metni olarak çözülür
- **Decimal**: Kayan nokta yuvarlaması olmadan tam sayısal kesinliği korumak için dizelere dönüştürülür
- **İç içe kapsayıcılar**: Sözlükler, diziler ve listeler özyinelemeli olarak dönüştürülür

#### Yeniden Deneme ve Dead-Letter İşleme

İletiler bir RabbitMQ dead-letter exchange'inden (DLX) yönlendirildiğinde, RabbitMQ header'lara bir `x-death` dizisi ekler. Alt düğümler (örneğin bir Condition düğümü), ifadeler kullanarak yeniden deneme sayılarını veya yönlendirme meta verilerini inceleyebilir (burada `trigger`, alma düğümünün etiketidir):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Örnek – Gönderme

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "publishMessage",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "send",
    "rabbitmqQueueName": "tasks",
    "rabbitmqMessageBody": "$userInput.body"
  }
}
```

## Örnek – Alma

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "incomingTask",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "receive",
    "rabbitmqQueueName": "tasks"
  }
}
```

## İlgili

- [Node Types](../reference/node-types.md) – Tüm düğüm türlerine genel bakış
- [Triggers](../reference/triggers.md) – İş akışı trigger'ı olarak RabbitMQ
- [Credentials Tab](../tabs/credentials-tab.md) – RabbitMQ kimlik bilgilerini ekleme
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – RabbitMQ kimlik bilgisi kurulumu ve delay plugin ayrıntıları
