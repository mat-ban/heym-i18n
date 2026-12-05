# Gestor d'Errors

El node **Gestor d'Errors** captura errors de qualsevol node del workflow. Quan és present, s'executa automàticament quan falla qualsevol node. No calen connexions entrants—és activat pel motor del workflow.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 0 (s'activa en cas d'error) |
| Sortides | 1 |
| Sortida | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, i `$nodeLabel.message` quan `message` està establert |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `label` | string | Identificador del node (camelCase) |
| `message` | expression | Opcional. Per defecte (prèviament omplert al llenç): `$error.message`. El seu text s'afegeix a la sortida com a `message`. A dins, `$error.message`, `$error.node_label`, `$error.node_type` i `$error.node_id` descriuen la fallada |

## Context d'error

Quan s'executa el gestor d'errors, aquests camps estan disponibles:

| Camp | Descripció |
|-------|-------------|
| `$errorHandler.error.message` | Cadena del missatge d'error |
| `$errorHandler.error.node_label` | Etiqueta del node que ha fallat |
| `$errorHandler.error.node_type` | Tipus del node que ha fallat |
| `$errorHandler.error.node_id` | ID del node que ha fallat |

## Casos d'ús

- Enviar notificacions per [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [Send Email](./send-email-node.md) en cas de fallada
- Registrar errors en sistemes externs
- Retornar una resposta d'error personalitzada mitjançant [Output](./output-node.md)

Només un Gestor d'Errors per workflow.

## Exemple

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Connecteu a Output per a una resposta d'error personalitzada:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

O connecteu a Slack per a notificacions:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Relacionat

- [Node Types](../reference/node-types.md) – Visió general de tots els tipus de node
- [Telegram Node](./telegram-node.md) – Notificar en cas d'error
- [Slack Node](./slack-node.md) – Notificar en cas d'error
- [Send Email Node](./send-email-node.md) – Alertes per correu electrònic
- [Throw Error Node](./throw-error-node.md) – Errors intencionats
