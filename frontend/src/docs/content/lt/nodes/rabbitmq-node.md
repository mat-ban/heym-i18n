# RabbitMQ

**RabbitMQ** mazgas siunčia arba priima žinutes iš RabbitMQ eilių ir mainų. Naudokite jį žinučių valdomiems workflows ir įvykių apdorojimui.

## Apžvalga

| Ypatybė | Vertė |
|---------|-------|
| Įvestys | 1 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.status`, `$nodeLabel.message_id` (siuntimas); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (gavimas) |

## Parametrai

| Parametras | Tipas | Aprašymas |
|------------|-------|-----------|
| `credentialId` | UUID | RabbitMQ kredencialas iš [Kredencialai](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Veiklos tipas |
| `rabbitmqExchange` | string | Mainų pavadinimas (neprivalomas siunčiant) |
| `rabbitmqRoutingKey` | string | Maršruto raktas (siunčiant) |
| `rabbitmqQueueName` | string | Eilės pavadinimas (privalomas priimant, neprivalomas siunčiant) |
| `rabbitmqMessageBody` | expression | Žinutės turinys siunčiant (palaiko išraiškas) |
| `rabbitmqDelayMs` | number | x-delay antraštė ms (atidedamos žinutės papildinys) |

## Veiklos

### Siųsti

Paskelbia žinutę į eilę arba mainus.

| Laukas | Privalomas | Aprašymas |
|--------|------------|-----------|
| `rabbitmqMessageBody` | taip | JSON arba eilutės turinys |
| `rabbitmqQueueName` | neprivalomas | Tiesioginė eilės tikslas |
| `rabbitmqExchange` | neprivalomas | Mainų pavadinimas |
| `rabbitmqRoutingKey` | neprivalomas | Maršruto raktas |
| `rabbitmqDelayMs` | neprivalomas | Atidėjimas milisekundėmis |

**Išvestis:** `$nodeLabel.status` ("paskelbta"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Priimti

Trigerio režimas: workflow pradedamas, kai iš sukonfigūruotos eilės ateina pranešimas. Naudojant kaip trigerį, įeinanti briauna nereikalinga.

**Išvesties laukai:**
- `$nodeLabel.body`: Pranešimo payload (apdorota JSON reikšmė arba originalus tekstas, jei JSON netinkamas)
- `$nodeLabel.headers`: Pranešimo antraščių žodynas (reikšmės normalizuotos JSON suderinamumui)
- `$nodeLabel.message_id`: Pranešimo ID kaip eilutė arba `null`
- `$nodeLabel.routing_key`: Routing key kaip eilutė
- `$nodeLabel.exchange`: Exchange pavadinimas kaip eilutė
- `$nodeLabel.timestamp`: Pranešimo laiko žymė ISO 8601 eilutės formatu arba `null`

#### Antraščių normalizavimas

RabbitMQ antraštės normalizuojamos pristatant pranešimus, siekiant užtikrinti visišką JSON suderinamumą:
- **datetime / date**: Konvertuojamos į ISO 8601 eilutes
- **bytes / bytearray**: Dekoduojamos kaip UTF-8 tekstas, netinkamos baitų sekos pakeičiamos
- **Decimal**: Konvertuojamos į eilutes, kad būtų išsaugotas tikslus skaitmeninis tikslumas be slankiojo kablelio apvalinimo
- **Įdėti konteineriai**: Žodynai, masyvai ir sąrašai konvertuojami rekursyviai

#### Pakartojimų ir dead-letter tvarkymas

Kai pranešimai nukreipiami iš RabbitMQ dead-letter exchange (DLX), RabbitMQ prideda `x-death` masyvą prie antraščių. Tolesni mazgai (pavyzdžiui, Condition mazgas) gali tikrinti pakartojimų skaičių arba maršrutizavimo metaduomenis naudodami išraiškas (kur `trigger` yra priimančiojo mazgo etiketė):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Pavyzdys – Siųsti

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

## Pavyzdys – Gavimas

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

## Susiję

- [Mazgų tipai](../reference/node-types.md) – Visų mazgų tipų apžvalga
- [Triggeriai](../reference/triggers.md) – RabbitMQ kaip workflow trigger
- [Kredencialų skirtukas](../tabs/credentials-tab.md) – Pridėti RabbitMQ kredencialus
- [Trečiųjų šalių integracijos](../reference/integrations.md#rabbitmq) – RabbitMQ kredencialų nustatymas ir atidėjimo papildinio detalės
