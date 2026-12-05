# Veakäsitleja

**Veakäsitleja** node püüab kinni kõikide workflow'de sõlmede vead. Kui see on olemas, käivitub see automaatselt, kui mõni sõlm ebaõnnestub. Sissetulevaid ühendusi pole vaja – selle käivitab workflow mootor.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 0 (käivitub vea korral) |
| Väljundid | 1 |
| Väljund | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` ja `$nodeLabel.message`, kui `message` on seatud |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `label` | string | Node'i identifikaator (camelCase) |
| `message` | expression | Valikuline. Vaikeväärtus (lõuendil eeltäidetud): `$error.message`. Selle tekst lisatakse väljundisse nimega `message`. Selle sees kirjeldavad `$error.message`, `$error.node_label`, `$error.node_type` ja `$error.node_id` ebaõnnestumist |

## Vea kontekst

Kui veakäsitleja käivitub, on saadaval järgmised väljad:

| Väli | Kirjeldus |
|-------|-------------|
| `$errorHandler.error.message` | Veateate string |
| `$errorHandler.error.node_label` | Ebaõnnestunud sõlme label |
| `$errorHandler.error.node_type` | Ebaõnnestunud sõlme tüüp |
| `$errorHandler.error.node_id` | Ebaõnnestunud sõlme ID |

## Kasutusjuhud

- Saatke [Telegram](./telegram-node.md), [Slack](./slack-node.md) või [Send Email](./send-email-node.md) teavitusi ebaõnnestumise korral
- Logige vead välistesse süsteemidesse
- Tagastage kohandatud veavastus [Output](./output-node.md) kaudu

Ainult üks veakäsitleja workflow kohta.

## Näide

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Ühendage Output'iga kohandatud veavastuse jaoks:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Või ühendage Slack'iga teavituste jaoks:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Seotud

- [Node'i tüübid](../reference/node-types.md) – Ülevaade kõikidest node'i tüüpidest
- [Telegrami node](./telegram-node.md) – Teavita vea korral
- [Slacki node](./slack-node.md) – Teavita vea korral
- [Send Email node](./send-email-node.md) – E-posti teavitused
- [Throw Error node](./throw-error-node.md) – Tahtlikud vead
