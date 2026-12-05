# RabbitMQ

Node **RabbitMQ** mengirim atau menerima pesan dari queue dan exchange RabbitMQ. Gunakan node ini untuk workflow yang digerakkan oleh pesan dan pemrosesan event.

## Ikhtisar

| Properti | Nilai |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.message_id` (kirim); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (terima) |

## Parameter

| Parameter | Tipe | Deskripsi |
|-----------|------|-------------|
| `credentialId` | UUID | Kredensial RabbitMQ dari [Credentials](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Jenis operasi |
| `rabbitmqExchange` | string | Nama exchange (opsional untuk send) |
| `rabbitmqRoutingKey` | string | Routing key (untuk send) |
| `rabbitmqQueueName` | string | Nama queue (wajib untuk receive, opsional untuk send) |
| `rabbitmqMessageBody` | expression | Isi pesan untuk send (mendukung expression) |
| `rabbitmqDelayMs` | number | Header x-delay dalam ms (plugin delayed message) |

## Operasi

### Send

Mempublikasikan pesan ke queue atau exchange.

| Field | Wajib | Deskripsi |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ya | Body JSON atau string |
| `rabbitmqQueueName` | opsional | Target queue langsung |
| `rabbitmqExchange` | opsional | Nama exchange |
| `rabbitmqRoutingKey` | opsional | Routing key |
| `rabbitmqDelayMs` | opsional | Delay dalam milidetik |

**Output:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Mode trigger: workflow dimulai saat pesan tiba dari antrean yang dikonfigurasi. Tidak perlu edge masuk saat digunakan sebagai trigger.

**Kolom keluaran:**
- `$nodeLabel.body`: Payload pesan (nilai JSON yang diurai, atau teks asli jika JSON tidak valid)
- `$nodeLabel.headers`: Kamus header pesan (nilai dinormalisasi untuk kompatibilitas JSON)
- `$nodeLabel.message_id`: ID pesan sebagai string atau `null`
- `$nodeLabel.routing_key`: Routing key sebagai string
- `$nodeLabel.exchange`: Nama exchange sebagai string
- `$nodeLabel.timestamp`: Stempel waktu pesan diformat sebagai string ISO 8601 atau `null`

#### Normalisasi Header

Header RabbitMQ dinormalisasi selama pengiriman pesan untuk memastikan kompatibilitas JSON penuh:
- **datetime / date**: Dikonversi menjadi string ISO 8601
- **bytes / bytearray**: Didekode sebagai teks UTF-8 dengan urutan byte tidak valid diganti
- **Decimal**: Dikonversi menjadi string untuk mempertahankan presisi numerik yang tepat tanpa pembulatan floating point
- **Kontainer bersarang**: Kamus, array, dan daftar dikonversi secara rekursif

#### Penanganan Retry dan Dead-Letter

Saat pesan dirutekan dari dead-letter exchange (DLX) RabbitMQ, RabbitMQ melampirkan array `x-death` ke header. Node hilir (seperti node Condition) dapat memeriksa jumlah retry atau metadata perutean menggunakan ekspresi (di mana `trigger` adalah label node penerima):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Contoh – Send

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

## Contoh – Menerima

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

## Terkait

- [Node Types](../reference/node-types.md) – Ikhtisar semua jenis node
- [Triggers](../reference/triggers.md) – RabbitMQ sebagai trigger workflow
- [Credentials Tab](../tabs/credentials-tab.md) – Menambahkan kredensial RabbitMQ
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – Penyiapan kredensial RabbitMQ dan detail plugin delay
