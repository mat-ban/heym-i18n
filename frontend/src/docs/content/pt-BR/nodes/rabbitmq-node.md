# RabbitMQ

O nó **RabbitMQ** envia ou recebe mensagens de filas e exchanges do RabbitMQ. Utilize-o para workflows orientados a mensagens e processamento de eventos.

## Visão Geral

| Propriedade | Valor |
|----------|-------|
| Entradas | 1 |
| Saídas | 1 |
| Saída | `$nodeLabel.status`, `$nodeLabel.message_id` (envio); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (recebimento) |

## Parâmetros

| Parâmetro | Tipo | Descrição |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial do RabbitMQ em [Credentials](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Tipo de operação |
| `rabbitmqExchange` | string | Nome do exchange (opcional para send) |
| `rabbitmqRoutingKey` | string | Routing key (para send) |
| `rabbitmqQueueName` | string | Nome da fila (obrigatório para receive, opcional para send) |
| `rabbitmqMessageBody` | expression | Corpo da mensagem para send (suporta expressões) |
| `rabbitmqDelayMs` | number | Cabeçalho x-delay em ms (plugin de mensagem atrasada) |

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

Modo de gatilho: o workflow inicia quando uma mensagem chega da fila configurada. Nenhuma aresta de entrada é necessária quando usado como gatilho.

**Campos de saída:**
- `$nodeLabel.body`: Payload da mensagem (valor JSON analisado, ou texto original se o JSON for inválido)
- `$nodeLabel.headers`: Dicionário de cabeçalhos da mensagem (valores normalizados para compatibilidade com JSON)
- `$nodeLabel.message_id`: ID da mensagem como string ou `null`
- `$nodeLabel.routing_key`: Routing key como string
- `$nodeLabel.exchange`: Nome da exchange como string
- `$nodeLabel.timestamp`: Carimbo de data/hora da mensagem formatado como string ISO 8601 ou `null`

#### Normalização de cabeçalhos

Os cabeçalhos do RabbitMQ são normalizados durante a entrega das mensagens para garantir compatibilidade total com JSON:
- **datetime / date**: Convertidos em strings ISO 8601
- **bytes / bytearray**: Decodificados como texto UTF-8 com sequências de bytes inválidas substituídas
- **Decimal**: Convertidos em strings para preservar a precisão numérica exata sem arredondamento de ponto flutuante
- **Contêineres aninhados**: Dicionários, arrays e listas são convertidos recursivamente

#### Tratamento de tentativas e de mensagens mortas

Quando mensagens são roteadas a partir de uma exchange de mensagens mortas (DLX) do RabbitMQ, o RabbitMQ anexa um array `x-death` aos cabeçalhos. Os nós downstream (como um nó Condition) podem inspecionar contagens de tentativas ou metadados de roteamento por meio de expressões (em que `trigger` é o rótulo do nó de recebimento):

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

## Exemplo – Recebimento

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

- [Node Types](../reference/node-types.md) – Visão geral de todos os tipos de nó
- [Triggers](../reference/triggers.md) – RabbitMQ como Trigger de workflow
- [Credentials Tab](../tabs/credentials-tab.md) – Adicionar credenciais do RabbitMQ
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – Configuração de credenciais do RabbitMQ e detalhes do plugin de atraso
