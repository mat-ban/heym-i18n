# Virheenkäsittelijä

**Virheenkäsittelijä**-solmu sieppaa virheet mistä tahansa workflown solmusta. Kun se on käytössä, se suoritetaan automaattisesti, kun mikä tahansa solmu epäonnistuu. Saapuvia yhteyksiä ei tarvita – sen käynnistää workflow-moottori.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 0 (käynnistyy virheen yhteydessä) |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` ja `$nodeLabel.message`, kun `message` on asetettu |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `label` | merkkijono | Solmun tunniste (camelCase) |
| `message` | lauseke | Valinnainen. Oletus (esitäytetty canvasilla): `$error.message`. Sen teksti lisätään tulosteeseen nimellä `message`. Sen sisällä `$error.message`, `$error.node_label`, `$error.node_type` ja `$error.node_id` kuvaavat virheen |

## Virhekonteksti

Kun virheenkäsittelijä suoritetaan, seuraavat kentät ovat käytettävissä:

| Kenttä | Kuvaus |
|-------|-------------|
| `$errorHandler.error.message` | Virheviestin merkkijono |
| `$errorHandler.error.node_label` | Epäonnistuneen solmun tunniste |
| `$errorHandler.error.node_type` | Epäonnistuneen solmun tyyppi |
| `$errorHandler.error.node_id` | Epäonnistuneen solmun ID |

## Käyttötapaukset

- Lähetä [Telegram](./telegram-node.md)-, [Slack](./slack-node.md)- tai [Sähköposti](./send-email-node.md)-ilmoituksia virhetilanteessa
- Kirjaa virheet ulkoisiin järjestelmiin
- Palauta mukautettu virhevaste [Tuloste](./output-node.md)-solmun kautta

Workflowssa voi olla vain yksi Virheenkäsittelijä.

## Esimerkki

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Yhdistä Tuloste-solmuun mukautetun virhevasteen palauttamiseksi:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Tai yhdistä Slackiin ilmoitusten lähettämiseksi:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Liittyvät

- [Solmutyypit](../reference/node-types.md) – Yleiskatsaus kaikista solmutyypeistä
- [Telegram-solmu](./telegram-node.md) – Ilmoita virheestä
- [Slack-solmu](./slack-node.md) – Ilmoita virheestä
- [Sähköpostin lähetys -solmu](./send-email-node.md) – Sähköpostihälytykset
- [Virheen aiheuttaminen -solmu](./throw-error-node.md) – Tarkoitukselliset virheet
