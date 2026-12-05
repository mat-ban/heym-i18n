# Obvladovalec napak

Vozlišče **Obvladovalec napak** zajame napake iz katerega koli vozlišča v workflowu. Ko je prisotno, se samodejno izvede, ko katero koli vozlišče ne uspe. Vhodne povezave niso potrebne — aktivira ga motor workflowa.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 0 (sproži se ob napaki) |
| Izhodi | 1 |
| Izhod | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` in `$nodeLabel.message`, ko je `message` nastavljen |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `label` | niz | Identifikator vozlišča (camelCase) |
| `message` | izraz | Neobvezno. Privzeto (predizpolnjeno na platnu): `$error.message`. Njegovo besedilo se doda izhodu kot `message`. Znotraj njega `$error.message`, `$error.node_label`, `$error.node_type` in `$error.node_id` opisujejo napako |

## Kontekst napake

Ko se obvladovalec napak izvede, so na voljo naslednja polja:

| Polje | Opis |
|-------|-------------|
| `$errorHandler.error.message` | Niz sporočila o napaki |
| `$errorHandler.error.node_label` | Oznaka vozlišča, ki je odpovedalo |
| `$errorHandler.error.node_type` | Tip odpovedanega vozlišča |
| `$errorHandler.error.node_id` | ID vozlišča, ki je odpovedalo |

## Uporabniški primeri

- Pošljite obvestila prek [Telegram](./telegram-node.md), [Slack](./slack-node.md) ali [Pošlji e-pošto](./send-email-node.md) ob neuspehu
- Beležite napake v zunanje sisteme
- Vrnite prilagojen odgovor o napaki prek [Izhoda](./output-node.md)

Na workflow je dovoljen samo en Obvladovalec napak.

## Primer

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Povežite z Izhodom za prilagojen odgovor o napaki:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Ali povežite s Slackom za obvestila:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Sorodno

- [Tipi vozlišč](../reference/node-types.md) – Pregled vseh tipov vozlišč
- [Telegram vozlišče](./telegram-node.md) – Obvestilo ob napaki
- [Slack vozlišče](./slack-node.md) – Obvestilo ob napaki
- [Pošlji e-pošto vozlišče](./send-email-node.md) – E-poštna opozorila
- [Vrzi napako vozlišče](./throw-error-node.md) – Namerno povzročene napake
