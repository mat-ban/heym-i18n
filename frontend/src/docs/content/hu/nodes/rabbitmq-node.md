# RabbitMQ

A **RabbitMQ** csomópont üzeneteket küld vagy fogad RabbitMQ queue-kból és exchange-ekből. Használja üzenetvezérelt workflow-khoz és eseményfeldolgozáshoz.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 1 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.status`, `$nodeLabel.message_id` (küldés); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (fogadás) |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ hitelesítési adat a [Hitelesítési adatok](../tabs/credentials-tab.md) lapról |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Művelet típusa |
| `rabbitmqExchange` | string | Exchange neve (küldésnél opcionális) |
| `rabbitmqRoutingKey` | string | Routing key (küldéshez) |
| `rabbitmqQueueName` | string | Queue neve (fogadásnál kötelező, küldésnél opcionális) |
| `rabbitmqMessageBody` | expression | Üzenettörzs küldéshez (támogatja a kifejezéseket) |
| `rabbitmqDelayMs` | number | x-delay fejléc ms-ban (delayed message plugin) |

## Műveletek

### Küldés

Üzenetet publikál egy queue-ba vagy exchange-be.

| Mező | Kötelező | Leírás |
|-------|----------|-------------|
| `rabbitmqMessageBody` | igen | JSON vagy string törzs |
| `rabbitmqQueueName` | opcionális | Közvetlen queue cél |
| `rabbitmqExchange` | opcionális | Exchange neve |
| `rabbitmqRoutingKey` | opcionális | Routing key |
| `rabbitmqDelayMs` | opcionális | Késleltetés milliszekundumban |

**Kimenet:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Fogadás

Trigger mód: a workflow akkor indul, amikor üzenet érkezik a beállított sorból. Ha triggerként használja, nincs szükség bejövő élre.

**Kimeneti mezők:**
- `$nodeLabel.body`: Az üzenet payloadja (feldolgozott JSON-érték, vagy az eredeti szöveg, ha a JSON érvénytelen)
- `$nodeLabel.headers`: Az üzenet fejléceinek szótára (a JSON-kompatibilitás érdekében normalizált értékek)
- `$nodeLabel.message_id`: Az üzenet azonosítója sztringként vagy `null`
- `$nodeLabel.routing_key`: A routing key sztringként
- `$nodeLabel.exchange`: Az exchange neve sztringként
- `$nodeLabel.timestamp`: Az üzenet időbélyege ISO 8601 sztringként vagy `null`

#### Fejlécek normalizálása

A RabbitMQ fejlécek az üzenetkézbesítés során normalizálódnak a teljes JSON-kompatibilitás biztosítása érdekében:
- **datetime / date**: ISO 8601 sztringgé alakítva
- **bytes / bytearray**: UTF-8 szövegként dekódolva, az érvénytelen bájtsorozatok lecserélésével
- **Decimal**: Sztringgé alakítva, hogy megőrizze a pontos numerikus precizitást lebegőpontos kerekítés nélkül
- **Beágyazott tárolók**: A szótárak, tömbök és listák rekurzívan átalakulnak

#### Újrapróbálkozások és dead-letter kezelése

Amikor az üzenetek RabbitMQ dead-letter exchange-ből (DLX) érkeznek, a RabbitMQ egy `x-death` tömböt csatol a fejlécekhez. A következő csomópontok (például egy Condition csomópont) kifejezésekkel vizsgálhatják az újrapróbálkozások számát vagy a routing metaadatokat (ahol a `trigger` a fogadó csomópont címkéje):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Példa – Küldés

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

## Példa – Fogadás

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

## Kapcsolódó

- [Csomóponttípusok](../reference/node-types.md) – Az összes csomóponttípus áttekintése
- [Triggerek](../reference/triggers.md) – RabbitMQ mint workflow trigger
- [Hitelesítési adatok lap](../tabs/credentials-tab.md) – RabbitMQ hitelesítési adatok hozzáadása
- [Harmadik féltől származó integrációk](../reference/integrations.md#rabbitmq) – RabbitMQ hitelesítési adatok beállítása és a delay plugin részletei
