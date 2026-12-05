# RabbitMQ

El nodo **RabbitMQ** envía o recibe mensajes desde colas e intercambios de RabbitMQ. Utilícelo para Workflows basados en mensajes y procesamiento de eventos.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 1 |
| Salidas | 1 |
| Salida | `$nodeLabel.status`, `$nodeLabel.message_id` (envío); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (recepción) |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial de RabbitMQ desde [Credenciales](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipo de operación |
| `rabbitmqExchange` | string | Nombre del exchange (opcional para send) |
| `rabbitmqRoutingKey` | string | Routing key (para send) |
| `rabbitmqQueueName` | string | Nombre de la cola (obligatorio para receive, opcional para send) |
| `rabbitmqMessageBody` | expression | Cuerpo del mensaje para send (admite expresiones) |
| `rabbitmqDelayMs` | number | Cabecera x-delay en ms (plugin de mensajes retardados) |

## Operaciones

### Send

Publica un mensaje en una cola o exchange.

| Campo | Obligatorio | Descripción |
|-------|----------|-------------|
| `rabbitmqMessageBody` | sí | Cuerpo en JSON o string |
| `rabbitmqQueueName` | opcional | Destino directo de la cola |
| `rabbitmqExchange` | opcional | Nombre del exchange |
| `rabbitmqRoutingKey` | opcional | Routing key |
| `rabbitmqDelayMs` | opcional | Retardo en milisegundos |

**Salida:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Modo de activación: el workflow se inicia cuando llega un mensaje desde la cola configurada. No se necesita una arista entrante cuando se usa como activador.

**Campos de salida:**
- `$nodeLabel.body`: Carga útil del mensaje (valor JSON analizado o texto original si el JSON no es válido)
- `$nodeLabel.headers`: Diccionario de encabezados del mensaje (valores normalizados para compatibilidad con JSON)
- `$nodeLabel.message_id`: ID del mensaje como cadena o `null`
- `$nodeLabel.routing_key`: Clave de enrutamiento como cadena
- `$nodeLabel.exchange`: Nombre del exchange como cadena
- `$nodeLabel.timestamp`: Marca de tiempo del mensaje formateada como cadena ISO 8601 o `null`

#### Normalización de encabezados

Los encabezados de RabbitMQ se normalizan durante la entrega de mensajes para garantizar una compatibilidad JSON completa:
- **datetime / date**: Convertidos a cadenas ISO 8601
- **bytes / bytearray**: Decodificados como texto UTF-8 con las secuencias de bytes no válidas sustituidas
- **Decimal**: Convertidos a cadenas para preservar la precisión numérica exacta sin redondeo de coma flotante
- **Contenedores anidados**: Los diccionarios, arrays y listas se convierten de forma recursiva

#### Manejo de reintentos y mensajes muertos

Cuando los mensajes se enrutan desde un exchange de mensajes muertos (DLX) de RabbitMQ, RabbitMQ adjunta un array `x-death` a los encabezados. Los nodos descendentes (como un nodo Condition) pueden inspeccionar los recuentos de reintentos o los metadatos de enrutamiento mediante expresiones (donde `trigger` es la etiqueta del nodo de recepción):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Ejemplo – Send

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

## Ejemplo – Recepción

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

## Relacionado

- [Tipos de nodo](../reference/node-types.md) – Descripción general de todos los tipos de nodo
- [Triggers](../reference/triggers.md) – RabbitMQ como Trigger de Workflow
- [Pestaña Credenciales](../tabs/credentials-tab.md) – Añadir Credenciales de RabbitMQ
- [Integraciones de terceros](../reference/integrations.md#rabbitmq) – Configuración de Credenciales de RabbitMQ y detalles del plugin de retardo
