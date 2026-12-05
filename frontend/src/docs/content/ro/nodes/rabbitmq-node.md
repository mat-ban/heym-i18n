# RabbitMQ

Nodul **RabbitMQ** trimite sau primește mesaje din cozi și exchange-uri RabbitMQ. Utilizați-l pentru workflow-uri bazate pe mesaje și procesarea evenimentelor.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 1 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.status`, `$nodeLabel.message_id` (trimitere); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (recepție) |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare RabbitMQ din [Acreditări](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipul operațiunii |
| `rabbitmqExchange` | string | Numele exchange-ului (opțional pentru send) |
| `rabbitmqRoutingKey` | string | Cheia de rutare (pentru send) |
| `rabbitmqQueueName` | string | Numele cozii (obligatoriu pentru receive, opțional pentru send) |
| `rabbitmqMessageBody` | expression | Corpul mesajului pentru send (acceptă expresii) |
| `rabbitmqDelayMs` | number | Header x-delay în ms (plugin pentru mesaje întârziate) |

## Operațiuni

### Send

Publică un mesaj într-o coadă sau un exchange.

| Câmp | Obligatoriu | Descriere |
|-------|----------|-------------|
| `rabbitmqMessageBody` | da | Corp JSON sau string |
| `rabbitmqQueueName` | opțional | Țintă directă către coadă |
| `rabbitmqExchange` | opțional | Numele exchange-ului |
| `rabbitmqRoutingKey` | opțional | Cheia de rutare |
| `rabbitmqDelayMs` | opțional | Întârziere în milisecunde |

**Ieșire:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Mod trigger: workflow-ul pornește când sosește un mesaj din coada configurată. Nu este necesară o muchie de intrare când este folosit ca trigger.

**Câmpuri de ieșire:**
- `$nodeLabel.body`: Payload-ul mesajului (valoare JSON analizată sau textul original dacă JSON-ul este invalid)
- `$nodeLabel.headers`: Dicționar de antete ale mesajului (valori normalizate pentru compatibilitate JSON)
- `$nodeLabel.message_id`: ID-ul mesajului ca șir sau `null`
- `$nodeLabel.routing_key`: Routing key ca șir
- `$nodeLabel.exchange`: Numele exchange-ului ca șir
- `$nodeLabel.timestamp`: Marca temporală a mesajului formatată ca șir ISO 8601 sau `null`

#### Normalizarea antetelor

Antetele RabbitMQ sunt normalizate la livrarea mesajelor pentru a asigura compatibilitatea completă cu JSON:
- **datetime / date**: Convertite în șiruri ISO 8601
- **bytes / bytearray**: Decodificate ca text UTF-8 cu secvențele de octeți invalide înlocuite
- **Decimal**: Convertite în șiruri pentru a păstra precizia numerică exactă fără rotunjire în virgulă mobilă
- **Containere imbricate**: Dicționarele, array-urile și listele sunt convertite recursiv

#### Gestionarea reîncercărilor și a mesajelor moarte

Când mesajele sunt rutate dintr-un exchange dead-letter (DLX) RabbitMQ, RabbitMQ atașează un array `x-death` la antete. Nodurile din aval (cum ar fi un nod Condition) pot inspecta numărătorile de reîncercări sau metadatele de rutare folosind expresii (unde `trigger` este eticheta nodului de recepție):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Exemplu – Send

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

## Exemplu – Recepție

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

## Resurse conexe

- [Tipuri de noduri](../reference/node-types.md) – Prezentare generală a tuturor tipurilor de noduri
- [Triggers](../reference/triggers.md) – RabbitMQ ca trigger de workflow
- [Fila Acreditări](../tabs/credentials-tab.md) – Adăugarea acreditărilor RabbitMQ
- [Integrări terțe](../reference/integrations.md#rabbitmq) – Configurarea acreditărilor RabbitMQ și detalii despre plugin-ul pentru întârziere
