# Error Handler

Il nodo **Error Handler** intercetta gli errori provenienti da qualsiasi nodo del workflow. Quando è presente, viene eseguito automaticamente non appena un nodo fallisce. Non sono necessarie connessioni in ingresso: viene attivato dal motore del workflow.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 0 (attivato in caso di errore) |
| Output | 1 |
| Output | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, e `$nodeLabel.message` quando `message` è impostato |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `label` | string | Identificatore del nodo (camelCase) |
| `message` | expression | Opzionale. Valore predefinito (precompilato sul canvas): `$error.message`. Il suo testo viene aggiunto all'output come `message`. Al suo interno, `$error.message`, `$error.node_label`, `$error.node_type` e `$error.node_id` descrivono l'errore |

## Contesto dell'errore

Quando l'Error Handler viene eseguito, sono disponibili i seguenti campi:

| Campo | Descrizione |
|-------|-------------|
| `$errorHandler.error.message` | Stringa del messaggio di errore |
| `$errorHandler.error.node_label` | Label del nodo che ha fallito |
| `$errorHandler.error.node_type` | Tipo del nodo che ha fallito |
| `$errorHandler.error.node_id` | ID del nodo che ha fallito |

## Casi d'uso

- Inviare notifiche tramite [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [Send Email](./send-email-node.md) in caso di errore
- Registrare gli errori su sistemi esterni
- Restituire una risposta di errore personalizzata tramite [Output](./output-node.md)

È possibile configurare un solo Error Handler per workflow.

## Esempio

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Collegare a Output per una risposta di errore personalizzata:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Oppure collegare a Slack per le notifiche:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Correlati

- [Node Types](../reference/node-types.md) – Panoramica di tutti i tipi di nodo
- [Telegram Node](./telegram-node.md) – Notifica in caso di errore
- [Slack Node](./slack-node.md) – Notifica in caso di errore
- [Send Email Node](./send-email-node.md) – Avvisi via email
- [Throw Error Node](./throw-error-node.md) – Errori intenzionali
