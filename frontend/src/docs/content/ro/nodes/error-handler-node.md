# Error Handler

Nodul **Error Handler** captează erorile de la orice nod din workflow. Când este prezent, rulează automat atunci când orice nod eșuează. Nu sunt necesare conexiuni de intrare — este declanșat de motorul de workflow.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 0 (declanșat la eroare) |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id` și `$nodeLabel.message` când `message` este setat |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `label` | string | Identificatorul nodului (camelCase) |
| `message` | expression | Opțional. Implicit (precompletat pe canvas): `$error.message`. Textul său este adăugat la ieșire ca `message`. În interiorul său, `$error.message`, `$error.node_label`, `$error.node_type` și `$error.node_id` descriu eșecul |

## Contextul erorii

Când rulează error handler-ul, aceste câmpuri sunt disponibile:

| Câmp | Descriere |
|-------|-------------|
| `$errorHandler.error.message` | Șirul mesajului de eroare |
| `$errorHandler.error.node_label` | Eticheta nodului care a eșuat |
| `$errorHandler.error.node_type` | Tipul nodului care a eșuat |
| `$errorHandler.error.node_id` | ID-ul nodului care a eșuat |

## Cazuri de utilizare

- Trimiteți notificări prin [Telegram](./telegram-node.md), [Slack](./slack-node.md) sau [Send Email](./send-email-node.md) la eșec
- Înregistrați erorile în sisteme externe
- Returnați un răspuns de eroare personalizat prin [Output](./output-node.md)

Doar un singur Error Handler per workflow.

## Exemplu

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Conectați la Output pentru un răspuns de eroare personalizat:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Sau conectați la Slack pentru notificări:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Resurse conexe

- [Tipuri de noduri](../reference/node-types.md) – Prezentare generală a tuturor tipurilor de noduri
- [Nod Telegram](./telegram-node.md) – Notificare la eroare
- [Nod Slack](./slack-node.md) – Notificare la eroare
- [Nod Send Email](./send-email-node.md) – Alerte prin e-mail
- [Nod Throw Error](./throw-error-node.md) – Erori intenționate
