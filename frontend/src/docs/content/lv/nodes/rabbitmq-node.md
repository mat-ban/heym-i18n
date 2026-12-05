# RabbitMQ

**RabbitMQ** mezgls sūta vai saņem ziņojumus no RabbitMQ rindām un apmaiņām. Izmantojiet to uz ziņojumiem balstītiem workflow un notikumu apstrādei.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 1 |
| Izvade | `$nodeLabel.status`, `$nodeLabel.message_id` (sūtīšana); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (saņemšana) |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ akreditācijas dati no [Akreditācijas dati](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Darbības tips |
| `rabbitmqExchange` | string | Apmaiņas nosaukums (neobligāts sūtīšanai) |
| `rabbitmqRoutingKey` | string | Maršrutēšanas atslēga (sūtīšanai) |
| `rabbitmqQueueName` | string | Rindas nosaukums (obligāts saņemšanai, neobligāts sūtīšanai) |
| `rabbitmqMessageBody` | expression | Ziņojuma pamatteksts sūtīšanai (atbalsta izteiksmes) |
| `rabbitmqDelayMs` | number | x-delay galvene milisekundēs (aizturēto ziņojumu spraudnis) |

## Darbības

### Sūtīšana

Publicē ziņojumu rindā vai apmaiņā.

| Lauks | Obligāts | Apraksts |
|-------|----------|-------------|
| `rabbitmqMessageBody` | jā | JSON vai string pamatteksts |
| `rabbitmqQueueName` | neobligāts | Tiešās rindas mērķis |
| `rabbitmqExchange` | neobligāts | Apmaiņas nosaukums |
| `rabbitmqRoutingKey` | neobligāts | Maršrutēšanas atslēga |
| `rabbitmqDelayMs` | neobligāts | Aizture milisekundēs |

**Izvade:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Saņemšana

Trigerra režīms: workflow sākas, kad no konfigurētās rindas pienāk ziņojums. Izmantojot kā trigeri, ienākoša mala nav nepieciešama.

**Izvades lauki:**
- `$nodeLabel.body`: Ziņojuma payload (parsēta JSON vērtība vai oriģinālais teksts, ja JSON nav derīgs)
- `$nodeLabel.headers`: Ziņojuma galveņu vārdnīca (vērtības normalizētas JSON saderībai)
- `$nodeLabel.message_id`: Ziņojuma ID kā virkne vai `null`
- `$nodeLabel.routing_key`: Routing key kā virkne
- `$nodeLabel.exchange`: Exchange nosaukums kā virkne
- `$nodeLabel.timestamp`: Ziņojuma laika zīmogs ISO 8601 virknes formātā vai `null`

#### Galveņu normalizēšana

RabbitMQ galvenes tiek normalizētas ziņojumu piegādes laikā, lai nodrošinātu pilnīgu JSON saderību:
- **datetime / date**: Pārvērstas ISO 8601 virknēs
- **bytes / bytearray**: Dekodētas kā UTF-8 teksts, nederīgas baitu secības aizstātas
- **Decimal**: Pārvērstas virknēs, lai saglabātu precīzu skaitlisko precizitāti bez peldošā komata noapaļošanas
- **Iekļautie konteineri**: Vārdnīcas, masīvi un saraksti tiek pārveidoti rekursīvi

#### Atkārtojumu un dead-letter apstrāde

Kad ziņojumi tiek maršrutēti no RabbitMQ dead-letter exchange (DLX), RabbitMQ pievieno galvenēm `x-death` masīvu. Turpmākie mezgli (piemēram, Condition mezgls) var pārbaudīt atkārtojumu skaitu vai maršrutēšanas metadatus, izmantojot izteiksmes (kur `trigger` ir saņēmēja mezgla etiķete):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Piemērs – Sūtīšana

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

## Piemērs – Saņemšana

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

## Saistītais

- [Mezglu tipi](../reference/node-types.md) – Visu mezglu tipu pārskats
- [Triggers](../reference/triggers.md) – RabbitMQ kā workflow trigger
- [Akreditācijas datu cilne](../tabs/credentials-tab.md) – Pievienot RabbitMQ akreditācijas datus
- [Trešo pušu integrācijas](../reference/integrations.md#rabbitmq) – RabbitMQ akreditācijas datu iestatīšana un aiztures spraudņa informācija
