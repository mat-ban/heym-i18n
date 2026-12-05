# RabbitMQ

Il nodo **RabbitMQ** invia o riceve messaggi da code e exchange RabbitMQ. Utilizzarlo per Workflow basati su messaggi e per l'elaborazione di eventi.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.message_id` (invio); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (ricezione) |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale RabbitMQ da [Credenziali](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipo di operazione |
| `rabbitmqExchange` | string | Nome dell'exchange (opzionale per l'invio) |
| `rabbitmqRoutingKey` | string | Routing key (per l'invio) |
| `rabbitmqQueueName` | string | Nome della coda (obbligatorio per la ricezione, opzionale per l'invio) |
| `rabbitmqMessageBody` | expression | Corpo del messaggio per l'invio (supporta le espressioni) |
| `rabbitmqDelayMs` | number | Header x-delay in ms (plugin per messaggi ritardati) |

## Operazioni

### Invio

Pubblica un messaggio su una coda o un exchange.

| Campo | Obbligatorio | Descrizione |
|-------|----------|-------------|
| `rabbitmqMessageBody` | sì | Corpo JSON o stringa |
| `rabbitmqQueueName` | opzionale | Destinazione diretta della coda |
| `rabbitmqExchange` | opzionale | Nome dell'exchange |
| `rabbitmqRoutingKey` | opzionale | Routing key |
| `rabbitmqDelayMs` | opzionale | Ritardo in millisecondi |

**Output:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Ricezione

Modalità trigger: il workflow si avvia quando arriva un messaggio dalla coda configurata. Nessun arco in ingresso necessario quando viene usato come trigger.

**Campi di output:**
- `$nodeLabel.body`: Payload del messaggio (valore JSON analizzato, o testo originale se il JSON non è valido)
- `$nodeLabel.headers`: Dizionario degli header del messaggio (valori normalizzati per la compatibilità JSON)
- `$nodeLabel.message_id`: ID del messaggio come stringa o `null`
- `$nodeLabel.routing_key`: Routing key come stringa
- `$nodeLabel.exchange`: Nome dell'exchange come stringa
- `$nodeLabel.timestamp`: Timestamp del messaggio formattato come stringa ISO 8601 o `null`

#### Normalizzazione degli header

Gli header di RabbitMQ vengono normalizzati durante la consegna dei messaggi per garantire la piena compatibilità JSON:
- **datetime / date**: Convertiti in stringhe ISO 8601
- **bytes / bytearray**: Decodificati come testo UTF-8 con le sequenze di byte non valide sostituite
- **Decimal**: Convertiti in stringhe per preservare la precisione numerica esatta senza arrotondamento in virgola mobile
- **Contenitori annidati**: Dizionari, array e liste vengono convertiti ricorsivamente

#### Gestione dei tentativi e dei messaggi non recapitabili

Quando i messaggi vengono instradati da un exchange dead-letter (DLX) di RabbitMQ, RabbitMQ allega un array `x-death` agli header. I nodi a valle (come un nodo Condition) possono ispezionare i conteggi dei tentativi o i metadati di routing tramite espressioni (dove `trigger` è l'etichetta del nodo di ricezione):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Esempio – Invio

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

## Esempio – Ricezione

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

## Correlati

- [Tipi di nodo](../reference/node-types.md) – Panoramica di tutti i tipi di nodo
- [Trigger](../reference/triggers.md) – RabbitMQ come Trigger di Workflow
- [Scheda Credenziali](../tabs/credentials-tab.md) – Aggiungere credenziali RabbitMQ
- [Integrazioni di terze parti](../reference/integrations.md#rabbitmq) – Configurazione delle credenziali RabbitMQ e dettagli sul plugin per il ritardo
