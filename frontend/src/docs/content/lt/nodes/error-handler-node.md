# Klaidų Apdorojimo Mazgas

**Klaidų Apdorojimo** mazgas fiksuoja klaidas iš bet kurio workflow mazgo. Kai jis yra, jis automatiškai vykdomas, kai bet kuris mazgas nepavyksta. Nereikia jokių įeinančių ryšių – jį aktyvuoja workflow variklis.

## Apžvalga

| Ypatybė | Vertė |
|---------|-------|
| Įvestys | 0 (aktyvuojama klaidos atveju) |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` ir `$nodeLabel.message`, kai nustatytas `message` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|------------|-------|-----------|
| `label` | string | Mazgo identifikatorius (camelCase) |
| `message` | expression | Pasirinktinai. Numatytoji reikšmė (iš anksto užpildyta drobėje): `$error.message`. Jos tekstas pridedamas prie išvesties kaip `message`. Jos viduje `$error.message`, `$error.node_label`, `$error.node_type` ir `$error.node_id` apibūdina klaidą |

## Klaidų Kontekstas

Kai klaidų apdorojimo mazgas vykdomas, prieinami šie laukai:

| Laukas | Aprašymas |
|--------|-----------|
| `$errorHandler.error.message` | Klaidos pranešimo eilutė |
| `$errorHandler.error.node_label` | Nepavykusio mazgo etiketė |
| `$errorHandler.error.node_type` | Nepavykusio mazgo tipas |
| `$errorHandler.error.node_id` | Nepavykusio mazgo ID |

## Naudojimo Atvejai

- Siųsti [Telegram](./telegram-node.md), [Slack](./slack-node.md) arba [Siųsti El. Laišką](./send-email-node.md) pranešimus apie klaidas
- Registruoti klaidas išorinėse sistemose
- Grąžinti pasirinktą klaidos atsakymą per [Išvestį](./output-node.md)

Per workflow gali būti tik vienas Klaidų Apdorojimo mazgas.

## Pavyzdys

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Prijunkite prie Išvesties, kad gautumėte pasirinktą klaidos atsakymą:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Arba prijunkite prie Slack pranešimams:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Susiję

- [Mazgų Tipai](../reference/node-types.md) – Visų mazgų tipų apžvalga
- [Telegram Mazgas](./telegram-node.md) – Pranešti apie klaidą
- [Slack Mazgas](./slack-node.md) – Pranešti apie klaidą
- [Siųsti El. Laišką Mazgas](./send-email-node.md) – El. laiškų įspėjimai
- [Išmesti Klaidos Mazgas](./throw-error-node.md) – Tyčiniai klaidų atvejai
