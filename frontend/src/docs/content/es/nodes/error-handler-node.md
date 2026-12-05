# Manejador de Errores

El nodo **Error Handler** captura errores de cualquier nodo del workflow. Cuando está presente, se ejecuta automáticamente cuando falla cualquier nodo. No se necesitan conexiones entrantes: lo activa el motor del workflow.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 0 (se activa al producirse un error) |
| Salidas | 1 |
| Salida | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, y `$nodeLabel.message` cuando `message` está definido |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `label` | string | Identificador del nodo (camelCase) |
| `message` | expression | Opcional. Valor predeterminado (precargado en el lienzo): `$error.message`. Su texto se añade a la salida como `message`. Dentro de él, `$error.message`, `$error.node_label`, `$error.node_type` y `$error.node_id` describen el fallo |

## Contexto de error

Cuando se ejecuta el manejador de errores, estos campos están disponibles:

| Campo | Descripción |
|-------|-------------|
| `$errorHandler.error.message` | Cadena con el mensaje de error |
| `$errorHandler.error.node_label` | Etiqueta del nodo que falló |
| `$errorHandler.error.node_type` | Tipo del nodo que falló |
| `$errorHandler.error.node_id` | ID del nodo que falló |

## Casos de uso

- Enviar notificaciones por [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [Send Email](./send-email-node.md) ante un fallo
- Registrar errores en sistemas externos
- Devolver una respuesta de error personalizada mediante [Output](./output-node.md)

Solo se permite un Error Handler por workflow.

## Ejemplo

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Conecte a Output para una respuesta de error personalizada:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

O conecte a Slack para notificaciones:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Relacionado

- [Node Types](../reference/node-types.md) – Descripción general de todos los tipos de nodo
- [Telegram Node](./telegram-node.md) – Notificar ante errores
- [Slack Node](./slack-node.md) – Notificar ante errores
- [Send Email Node](./send-email-node.md) – Alertas por correo electrónico
- [Throw Error Node](./throw-error-node.md) – Errores intencionales
