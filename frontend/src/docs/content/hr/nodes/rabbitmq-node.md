# RabbitMQ

**RabbitMQ** čvor šalje ili prima poruke iz RabbitMQ redova čekanja i exchangeva. Koristite ga za workflows vođene porukama i obradu događaja.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 1 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.status`, `$nodeLabel.message_id` (slanje); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (primanje) |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ vjerodajnica iz [Vjerodajnice](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tip operacije |
| `rabbitmqExchange` | string | Naziv exchangeva (neobavezno za slanje) |
| `rabbitmqRoutingKey` | string | Routing key (za slanje) |
| `rabbitmqQueueName` | string | Naziv reda čekanja (obavezno za primanje, neobavezno za slanje) |
| `rabbitmqMessageBody` | expression | Tijelo poruke za slanje (podržava izraze) |
| `rabbitmqDelayMs` | number | x-delay header u ms (plugin za odgođene poruke) |

## Operacije

### Slanje

Objavljuje poruku u red čekanja ili exchange.

| Polje | Obavezno | Opis |
|-------|----------|-------------|
| `rabbitmqMessageBody` | da | JSON ili string tijelo |
| `rabbitmqQueueName` | neobavezno | Izravni ciljni red čekanja |
| `rabbitmqExchange` | neobavezno | Naziv exchangeva |
| `rabbitmqRoutingKey` | neobavezno | Routing key |
| `rabbitmqDelayMs` | neobavezno | Odgoda u milisekundama |

**Izlaz:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Primanje

Način triggera: workflow se pokreće kada s konfiguriranog reda stigne poruka. Nije potreban dolazni brid kada se koristi kao trigger.

**Izlazna polja:**
- `$nodeLabel.body`: Payload poruke (analizirana JSON vrijednost ili izvorni tekst ako je JSON nevažeći)
- `$nodeLabel.headers`: Rječnik zaglavlja poruke (vrijednosti normalizirane za JSON kompatibilnost)
- `$nodeLabel.message_id`: ID poruke kao string ili `null`
- `$nodeLabel.routing_key`: Routing key kao string
- `$nodeLabel.exchange`: Naziv exchangea kao string
- `$nodeLabel.timestamp`: Vremenska oznaka poruke formatirana kao ISO 8601 string ili `null`

#### Normalizacija zaglavlja

Zaglavlja RabbitMQ-a normaliziraju se tijekom dostave poruka kako bi se osigurala potpuna JSON kompatibilnost:
- **datetime / date**: Pretvaraju se u ISO 8601 stringove
- **bytes / bytearray**: Dekodiraju se kao UTF-8 tekst sa zamijenjenim nevažećim bajt sekvencama
- **Decimal**: Pretvaraju se u stringove kako bi se očuvala točna numerička preciznost bez zaokruživanja pokretnog zareza
- **Ugniježđeni spremnici**: Rječnici, polja i liste pretvaraju se rekurzivno

#### Obrada ponovnih pokušaja i dead-letter

Kada se poruke usmjeravaju iz RabbitMQ dead-letter exchangea (DLX), RabbitMQ prilaže polje `x-death` zaglavljima. Nizvodni čvorovi (poput čvora Condition) mogu pregledavati brojeve ponovnih pokušaja ili metapodatke usmjeravanja pomoću izraza (gdje je `trigger` oznaka čvora za primanje):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Primjer – Slanje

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

## Primjer – Primanje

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

## Povezano

- [Tipovi čvorova](../reference/node-types.md) – Pregled svih tipova čvorova
- [Triggers](../reference/triggers.md) – RabbitMQ kao trigger workflowa
- [Kartica Vjerodajnice](../tabs/credentials-tab.md) – Dodavanje RabbitMQ vjerodajnica
- [Integracije trećih strana](../reference/integrations.md#rabbitmq) – Postavljanje RabbitMQ vjerodajnica i pojedinosti o pluginu za odgodu
