# Error Handler

O nó **Error Handler** captura erros de qualquer nó do workflow. Quando presente, é executado automaticamente quando qualquer nó falha. Não são necessárias conexões de entrada — é acionado pelo motor do workflow.

## Visão geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 0 (acionado em caso de erro) |
| Saídas | 1 |
| Saída | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, e `$nodeLabel.message` quando `message` está definido |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `label` | string | Identificador do nó (camelCase) |
| `message` | expression | Opcional. Padrão (pré-preenchido no canvas): `$error.message`. O seu texto é adicionado à saída como `message`. Dentro dele, `$error.message`, `$error.node_label`, `$error.node_type` e `$error.node_id` descrevem a falha |

## Contexto de erro

Quando o error handler é executado, estes campos estão disponíveis:

| Campo | Descrição |
|-------|-------------|
| `$errorHandler.error.message` | String da mensagem de erro |
| `$errorHandler.error.node_label` | Etiqueta do nó que falhou |
| `$errorHandler.error.node_type` | Tipo do nó que falhou |
| `$errorHandler.error.node_id` | ID do nó que falhou |

## Casos de uso

- Enviar notificações via [Telegram](./telegram-node.md), [Slack](./slack-node.md) ou [Send Email](./send-email-node.md) em caso de falha
- Registar erros em sistemas externos
- Retornar uma resposta de erro personalizada através do [Output](./output-node.md)

Apenas um Error Handler por workflow.

## Exemplo

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Ligue ao Output para uma resposta de erro personalizada:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Ou ligue ao Slack para notificações:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Relacionado

- [Node Types](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Telegram Node](./telegram-node.md) – Notificar em caso de erro
- [Slack Node](./slack-node.md) – Notificar em caso de erro
- [Send Email Node](./send-email-node.md) – Alertas por email
- [Throw Error Node](./throw-error-node.md) – Erros intencionais
