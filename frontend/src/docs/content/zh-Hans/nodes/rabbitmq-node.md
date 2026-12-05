# RabbitMQ

**RabbitMQ** 节点用于从 RabbitMQ 队列和交换机发送或接收消息。适用于消息驱动的工作流和事件处理。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 1 |
| 输出 | 1 |
| 输出 | `$nodeLabel.status`、`$nodeLabel.message_id`（发送）；`$nodeLabel.body`、`$nodeLabel.headers`、`$nodeLabel.message_id`、`$nodeLabel.routing_key`、`$nodeLabel.exchange`、`$nodeLabel.timestamp`（接收） |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `credentialId` | UUID | 来自[凭证](../tabs/credentials-tab.md)的 RabbitMQ 凭证 |
| `rabbitmqOperation` | `"send"` \| `"receive"` | 操作类型 |
| `rabbitmqExchange` | string | 交换机名称（发送时可选） |
| `rabbitmqRoutingKey` | string | 路由键（用于发送） |
| `rabbitmqQueueName` | string | 队列名称（接收时必填，发送时可选） |
| `rabbitmqMessageBody` | expression | 发送的消息体（支持表达式） |
| `rabbitmqDelayMs` | number | x-delay 头部，单位为毫秒（延迟消息插件） |

## 操作

### 发送

将消息发布到队列或交换机。

| 字段 | 必填 | 描述 |
|-------|----------|-------------|
| `rabbitmqMessageBody` | 是 | JSON 或字符串消息体 |
| `rabbitmqQueueName` | 可选 | 直接队列目标 |
| `rabbitmqExchange` | 可选 | 交换机名称 |
| `rabbitmqRoutingKey` | 可选 | 路由键 |
| `rabbitmqDelayMs` | 可选 | 延迟时间，单位为毫秒 |

**输出：** `$nodeLabel.status`（"published"）、`$nodeLabel.message_id`、`$nodeLabel.exchange`、`$nodeLabel.routing_key`

### 接收

触发模式：当消息从配置的队列到达时，workflow 启动。用作触发器时无需传入边。

**输出字段：**
- `$nodeLabel.body`：消息 payload（解析后的 JSON 值，如果 JSON 无效则为原始文本）
- `$nodeLabel.headers`：消息请求头字典（值经过规范化以兼容 JSON）
- `$nodeLabel.message_id`：消息 ID 字符串或 `null`
- `$nodeLabel.routing_key`：Routing key 字符串
- `$nodeLabel.exchange`：Exchange 名称字符串
- `$nodeLabel.timestamp`：消息时间戳，格式为 ISO 8601 字符串或 `null`

#### 请求头规范化

RabbitMQ 请求头在消息投递过程中会进行规范化，以确保完全兼容 JSON：
- **datetime / date**：转换为 ISO 8601 字符串
- **bytes / bytearray**：解码为 UTF-8 文本，无效的字节序列会被替换
- **Decimal**：转换为字符串，以保留精确的数值精度，避免浮点舍入
- **嵌套容器**：字典、数组和列表会递归转换

#### 重试与死信处理

当消息从 RabbitMQ 死信交换机（DLX）路由时，RabbitMQ 会在请求头中附加一个 `x-death` 数组。下游节点（例如 Condition 节点）可以使用表达式检查重试次数或路由元数据（其中 `trigger` 是接收节点的标签）：

```javascript
$trigger.headers["x-death"][0].count > 3
```

## 示例 – 发送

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

## 示例 – 接收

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

## 相关

- [节点类型](../reference/node-types.md) – 所有节点类型概述
- [Triggers](../reference/triggers.md) – 将 RabbitMQ 用作工作流 Trigger
- [凭证选项卡](../tabs/credentials-tab.md) – 添加 RabbitMQ 凭证
- [第三方集成](../reference/integrations.md#rabbitmq) – RabbitMQ 凭证设置和延迟插件详情
