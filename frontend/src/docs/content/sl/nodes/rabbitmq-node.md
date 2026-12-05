# RabbitMQ

Vozlišče **RabbitMQ** pošilja ali prejema sporočila iz RabbitMQ vrstic in izmenjav. Uporabite ga za delovne tokove, ki temeljijo na sporočilih, in obdelavo dogodkov.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.status`, `$nodeLabel.message_id` (pošiljanje); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (prejem) |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poverilnica RabbitMQ iz [Poverilnic](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Vrsta operacije |
| `rabbitmqExchange` | niz | Ime izmenjave (neobvezno za pošiljanje) |
| `rabbitmqRoutingKey` | niz | Ključ usmerjanja (za pošiljanje) |
| `rabbitmqQueueName` | niz | Ime vrste (obvezno za prejem, neobvezno za pošiljanje) |
| `rabbitmqMessageBody` | izraz | Telo sporočila za pošiljanje (podpira izraze) |
| `rabbitmqDelayMs` | število | x-delay glava v ms (vtičnik za zamudo sporočila) |

## Operacije

### Pošlji

Objavi sporočilo v vrsto ali izmenjavo.

| Polje | Obvezno | Opis |
|-------|----------|-------------|
| `rabbitmqMessageBody` | da | JSON ali niz telo |
| `rabbitmqQueueName` | neobvezno | Ciljna neposredna vrsta |
| `rabbitmqExchange` | neobvezno | Ime izmenjave |
| `rabbitmqRoutingKey` | neobvezno | Ključ usmerjanja |
| `rabbitmqDelayMs` | neobvezno | Zamuda v milisekundah |

**Izhod:** `$nodeLabel.status` ("objavljeno"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Prejmi

Način triggerja: workflow se zažene, ko s konfigurirane čakalne vrste prispe sporočilo. Ko se uporablja kot trigger, vhodni rob ni potreben.

**Izhodna polja:**
- `$nodeLabel.body`: Payload sporočila (razčlenjena vrednost JSON ali izvirno besedilo, če je JSON neveljaven)
- `$nodeLabel.headers`: Slovar glav sporočila (vrednosti, normalizirane za združljivost z JSON)
- `$nodeLabel.message_id`: ID sporočila kot niz ali `null`
- `$nodeLabel.routing_key`: Routing key kot niz
- `$nodeLabel.exchange`: Ime exchange kot niz
- `$nodeLabel.timestamp`: Časovni žig sporočila, oblikovan kot niz ISO 8601 ali `null`

#### Normalizacija glav

Glave RabbitMQ se med dostavo sporočil normalizirajo za zagotovitev popolne združljivosti z JSON:
- **datetime / date**: Pretvorjene v nize ISO 8601
- **bytes / bytearray**: Dekodirane kot besedilo UTF-8 z nadomeščenimi neveljavnimi zaporedji bajtov
- **Decimal**: Pretvorjene v nize za ohranitev natančne številske natančnosti brez zaokroževanja s plavajočo vejico
- **Gnezdeni vsebniki**: Slovarji, polja in seznami se pretvorijo rekurzivno

#### Obravnava ponovitev in dead-letter

Ko se sporočila usmerjajo iz RabbitMQ dead-letter exchange (DLX), RabbitMQ glavam priloži polje `x-death`. Nadaljnja vozlišča (kot vozlišče Condition) lahko prek izrazov pregledujejo števce ponovitev ali metapodatke usmerjanja (kjer je `trigger` oznaka prejemnega vozlišča):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Primer – Pošlji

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

## Primer – Prejemanje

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

## Sorodno

- [Vrste vozlišč](../reference/node-types.md) – Pregled vseh vrst vozlišč
- [Sprožilci](../reference/triggers.md) – RabbitMQ kot sprožilec delovnega toka
- [Zavihek Poverilnice](../tabs/credentials-tab.md) – Dodajte poverilnice RabbitMQ
- [Integracije tretjih oseb](../reference/integrations.md#rabbitmq) – Nastavitev poverilnic RabbitMQ in podrobnosti o vtičniku za zamudo
