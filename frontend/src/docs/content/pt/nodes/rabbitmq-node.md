# RabbitMQ

O nó **RabbitMQ** envia ou recebe mensagens de filas e exchanges do RabbitMQ. Utilize-o para Workflows orientados a mensagens e processamento de eventos.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.status`, `$nodeLabel.message_id` (envio); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (receção) |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial do RabbitMQ em [Credenciais](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipo de operação |
| `rabbitmqExchange` | string | Nome do exchange (opcional para send) |
| `rabbitmqRoutingKey` | string | Routing key (para send) |
| `rabbitmqQueueName` | string | Nome da fila (obrigatório para receive, opcional para send) |
| `rabbitmqMessageBody` | expression | Corpo da mensagem para send (suporta expressões) |
| `rabbitmqDelayMs` | number | Cabeçalho x-delay em ms (plugin de mensagens atrasadas) |

## Operações

### Send

Publica uma mensagem em uma fila ou exchange.

| Campo | Obrigatório | Descrição |
|-------|----------|-------------|
| `rabbitmqMessageBody` | sim | Corpo em JSON ou string |
| `rabbitmqQueueName` | opcional | Destino direto da fila |
| `rabbitmqExchange` | opcional | Nome do exchange |
| `rabbitmqRoutingKey` | opcional | Routing key |
| `rabbitmqDelayMs` | opcional | Atraso em milissegundos |

**Saída:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Modo de trigger: o workflow inicia quando chega uma mensagem da fila configurada. Não é necessária uma aresta de entrada quando é usado como trigger.

**Campos de saída:**
- `$nodeLabel.body`: Payload da mensagem (valor JSON analisado, ou texto original se o JSON for inválido)
- `$nodeLabel.headers`: Dicionário de cabeçalhos da mensagem (valores normalizados para compatibilidade JSON)
- `$nodeLabel.message_id`: ID da mensagem como string ou `null`
- `$nodeLabel.routing_key`: Routing key como string
- `$nodeLabel.exchange`: Nome do exchange como string
- `$nodeLabel.timestamp`: Timestamp da mensagem formatado como string ISO 8601 ou `null`

#### Normalização de cabeçalhos

Os cabeçalhos do RabbitMQ são normalizados durante a entrega das mensagens para garantir total compatibilidade JSON:
- **datetime / date**: Convertidos em strings ISO 8601
- **bytes / bytearray**: Descodificados como texto UTF-8 com as sequências de bytes inválidas substituídas
- **Decimal**: Convertidos em strings para preservar a precisão numérica exata sem arredondamento de vírgula flutuante
- **Contentores aninhados**: Dicionários, arrays e listas são convertidos recursivamente

#### Tratamento de tentativas e de mensagens mortas

Quando as mensagens são encaminhadas a partir de um exchange de mensagens mortas (DLX) do RabbitMQ, o RabbitMQ anexa um array `x-death` aos cabeçalhos. Os nós a jusante (como um nó Condition) podem inspecionar contagens de tentativas ou metadados de encaminhamento através de expressões (em que `trigger` é a etiqueta do nó de receção):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Exemplo – Send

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

## Exemplo – Receção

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

## Relacionados

- [Tipos de Nó](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Triggers](../reference/triggers.md) – RabbitMQ como Trigger de Workflow
- [Aba Credenciais](../tabs/credentials-tab.md) – Adicionar Credenciais do RabbitMQ
- [Integrações de Terceiros](../reference/integrations.md#rabbitmq) – Configuração de Credenciais do RabbitMQ e detalhes do plugin de atraso
