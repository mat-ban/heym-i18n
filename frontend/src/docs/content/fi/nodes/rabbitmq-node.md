# RabbitMQ

**RabbitMQ**-solmu lähettää tai vastaanottaa viestejä RabbitMQ-jonoista ja -vaihtopisteistä. Sitä voidaan käyttää viestipohjaisissa workflowissa ja tapahtumien käsittelyssä.

## Yleiskatsaus

| Ominaisuus | Arvo |
|-----------|------|
| Syötteet | 1 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.status`, `$nodeLabel.message_id` (lähetys); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (vastaanotto) |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|--------|---------|
| `credentialId` | UUID | RabbitMQ-tunnistetiedot [Tunnistetiedot](../tabs/credentials-tab.md) -välilehdeltä |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Toiminnon tyyppi |
| `rabbitmqExchange` | merkkijono | Vaihtopisteen nimi (valinnainen lähetettäessä) |
| `rabbitmqRoutingKey` | merkkijono | Reititysavain (lähetettäessä) |
| `rabbitmqQueueName` | merkkijono | Jonon nimi (pakollinen vastaanotettaessa, valinnainen lähetettäessä) |
| `rabbitmqMessageBody` | lauseke | Viestin sisältö lähetettäessä (tukee lausekkeita) |
| `rabbitmqDelayMs` | numero | x-delay-otsake millisekunteina (viivästyslisäosa) |

## Toiminnot

### Lähetä

Julkaisee viestin jonoon tai vaihtopisteeseen.

| Kenttä | Pakollinen | Kuvaus |
|--------|------------|---------|
| `rabbitmqMessageBody` | kyllä | JSON- tai merkkijonosisältö |
| `rabbitmqQueueName` | valinnainen | Suora jonon kohde |
| `rabbitmqExchange` | valinnainen | Vaihtopisteen nimi |
| `rabbitmqRoutingKey` | valinnainen | Reititysavain |
| `rabbitmqDelayMs` | valinnainen | Viive millisekunteina |

**Tuloste:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Vastaanota

Trigger-tila: workflow käynnistyy, kun määritetystä jonosta saapuu viesti. Saapuvaa reunaa ei tarvita, kun sitä käytetään triggerinä.

**Tulostekentät:**
- `$nodeLabel.body`: Viestin payload (jäsennetty JSON-arvo tai alkuperäinen teksti, jos JSON on virheellinen)
- `$nodeLabel.headers`: Viestin otsikoiden sanakirja (arvot normalisoitu JSON-yhteensopivuuden vuoksi)
- `$nodeLabel.message_id`: Viestin tunnus merkkijonona tai `null`
- `$nodeLabel.routing_key`: Routing key -merkkijono
- `$nodeLabel.exchange`: Exchangen nimi merkkijonona
- `$nodeLabel.timestamp`: Viestin aikaleima ISO 8601 -merkkijonona tai `null`

#### Otsikoiden normalisointi

RabbitMQ-otsikot normalisoidaan viestin toimituksen aikana täyden JSON-yhteensopivuuden varmistamiseksi:
- **datetime / date**: Muunnetaan ISO 8601 -merkkijonoiksi
- **bytes / bytearray**: Puretaan UTF-8-tekstiksi korvaamalla virheelliset tavujaksot
- **Decimal**: Muunnetaan merkkijonoiksi tarkan numeerisen tarkkuuden säilyttämiseksi ilman liukulukupyöristystä
- **Sisäkkäiset säiliöt**: Sanakirjat, taulukot ja luettelot muunnetaan rekursiivisesti

#### Uudelleenyritysten ja dead-letter-viestien käsittely

Kun viestejä reititetään RabbitMQ:n dead-letter exchange -vaihdosta (DLX), RabbitMQ liittää otsikoihin `x-death`-taulukon. Jatkosolmut (kuten Condition-solmu) voivat tarkastella uudelleenyritysten määriä tai reitityksen metatietoja lausekkeiden avulla (jossa `trigger` on vastaanottavan solmun tunniste):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Esimerkki – Lähetä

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

## Esimerkki – Vastaanotto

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

## Aiheeseen liittyvät

- [Solmutyypit](../reference/node-types.md) – Yleiskatsaus kaikista solmutyypeistä
- [Triggerit](../reference/triggers.md) – RabbitMQ workflow-triggerinä
- [Tunnistetiedot-välilehti](../tabs/credentials-tab.md) – RabbitMQ-tunnistetietojen lisääminen
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#rabbitmq) – RabbitMQ-tunnistetietojen asennus ja viivästyslisäosan tiedot
