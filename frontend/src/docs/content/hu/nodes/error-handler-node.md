# Hibakezelő

A **Hibakezelő** csomópont a workflow bármely csomópontjából származó hibákat elkapja. Ha jelen van, automatikusan lefut, amikor bármely csomópont meghibásodik. Nem szükségesek bejövő kapcsolatok — a workflow motor indítja el.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 0 (hiba esetén aktiválódik) |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, valamint `$nodeLabel.message`, ha a `message` be van állítva |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `label` | string | Csomópont-azonosító (camelCase) |
| `message` | expression | Opcionális. Alapértelmezett (a vásznon előre kitöltve): `$error.message`. Szövege `message` néven kerül a kimenetbe. Benne a `$error.message`, `$error.node_label`, `$error.node_type` és `$error.node_id` írja le a hibát |

## Hibakörnyezet

Amikor a hibakezelő lefut, az alábbi mezők érhetők el:

| Mező | Leírás |
|-------|-------------|
| `$errorHandler.error.message` | Hibaüzenet szövege |
| `$errorHandler.error.node_label` | A meghibásodott csomópont címkéje |
| `$errorHandler.error.node_type` | A meghibásodott csomópont típusa |
| `$errorHandler.error.node_id` | A meghibásodott csomópont azonosítója |

## Használati esetek

- [Telegram](./telegram-node.md), [Slack](./slack-node.md) vagy [Send Email](./send-email-node.md) értesítések küldése hiba esetén
- Hibák naplózása külső rendszerekbe
- Egyéni hibaválasz visszaadása a [Kimenet](./output-node.md) segítségével

Workflow-nként csak egy Hibakezelő engedélyezett.

## Példa

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Kapcsolódás a Kimenethez egyéni hibaválaszhoz:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Vagy kapcsolódás a Slackhez értesítésekhez:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Kapcsolódó

- [Csomóponttípusok](../reference/node-types.md) – Az összes csomóponttípus áttekintése
- [Telegram csomópont](./telegram-node.md) – Értesítés hiba esetén
- [Slack csomópont](./slack-node.md) – Értesítés hiba esetén
- [Send Email csomópont](./send-email-node.md) – E-mail riasztások
- [Throw Error csomópont](./throw-error-node.md) – Szándékos hibák
