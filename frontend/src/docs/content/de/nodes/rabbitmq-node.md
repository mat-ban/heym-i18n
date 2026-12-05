# RabbitMQ

Der **RabbitMQ**-Knoten sendet oder empfängt Nachrichten aus RabbitMQ-Warteschlangen und -Exchanges. Verwende ihn für nachrichtengetriebene Workflows und Ereignisverarbeitung.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.status`, `$nodeLabel.message_id` (Senden); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (Empfangen) |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | RabbitMQ-Anmeldedaten aus [Anmeldedaten](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Vorgangstyp |
| `rabbitmqExchange` | string | Exchange-Name (optional für Senden) |
| `rabbitmqRoutingKey` | string | Routing-Key (für Senden) |
| `rabbitmqQueueName` | string | Warteschlangenname (erforderlich für Empfangen, optional für Senden) |
| `rabbitmqMessageBody` | expression | Nachrichtenkörper für Senden (unterstützt Ausdrücke) |
| `rabbitmqDelayMs` | number | x-delay-Header in ms (Delayed-Message-Plugin) |

## Vorgänge

### Senden

Veröffentlicht eine Nachricht in einer Warteschlange oder einem Exchange.

| Feld | Erforderlich | Beschreibung |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ja | JSON- oder String-Körper |
| `rabbitmqQueueName` | optional | Direktes Warteschlangenziel |
| `rabbitmqExchange` | optional | Exchange-Name |
| `rabbitmqRoutingKey` | optional | Routing-Key |
| `rabbitmqDelayMs` | optional | Verzögerung in Millisekunden |

**Ausgabe:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Empfangen

Trigger-Modus: Der Workflow startet, wenn eine Nachricht aus der konfigurierten Warteschlange eintrifft. Keine eingehende Kante erforderlich, wenn er als Trigger verwendet wird.

**Ausgabefelder:**
- `$nodeLabel.body`: Nachrichten-Payload (geparster JSON-Wert oder Originaltext, falls JSON ungültig ist)
- `$nodeLabel.headers`: Wörterbuch der Nachrichten-Header (Werte für JSON-Kompatibilität normalisiert)
- `$nodeLabel.message_id`: Nachrichten-ID als String oder `null`
- `$nodeLabel.routing_key`: Routing-Key als String
- `$nodeLabel.exchange`: Exchange-Name als String
- `$nodeLabel.timestamp`: Nachrichten-Zeitstempel als ISO 8601-String oder `null`

#### Header-Normalisierung

RabbitMQ-Header werden bei der Nachrichtenzustellung normalisiert, um vollständige JSON-Kompatibilität sicherzustellen:
- **datetime / date**: In ISO 8601-Strings umgewandelt
- **bytes / bytearray**: Als UTF-8-Text dekodiert, ungültige Bytefolgen werden ersetzt
- **Decimal**: In Strings umgewandelt, um exakte numerische Genauigkeit ohne Float-Rundung zu bewahren
- **Verschachtelte Container**: Wörterbücher, Arrays und Listen werden rekursiv umgewandelt

#### Wiederholungs- und Dead-Letter-Behandlung

Wenn Nachrichten aus einem RabbitMQ Dead-Letter-Exchange (DLX) geroutet werden, hängt RabbitMQ ein `x-death`-Array an die Header an. Nachgelagerte Knoten (etwa ein Condition-Knoten) können Wiederholungszähler oder Routing-Metadaten mit Ausdrücken prüfen (wobei `trigger` die Bezeichnung des Empfangsknotens ist):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Beispiel – Senden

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

## Beispiel – Empfangen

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

## Verwandte Themen

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Trigger](../reference/triggers.md) – RabbitMQ als Workflow-Trigger
- [Reiter „Anmeldedaten“](../tabs/credentials-tab.md) – RabbitMQ-Anmeldedaten hinzufügen
- [Drittanbieter-Integrationen](../reference/integrations.md#rabbitmq) – Einrichtung der RabbitMQ-Anmeldedaten und Details zum Delay-Plugin
