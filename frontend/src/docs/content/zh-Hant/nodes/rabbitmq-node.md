# RabbitMQ

**RabbitMQ** 節點可從 RabbitMQ 佇列與交換器發送或接收訊息。適用於訊息驅動的 Workflow 與事件處理。

## 概觀

| 屬性 | 值 |
|----------|-------|
| 輸入 | 1 |
| 輸出 | 1 |
| 輸出 | `$nodeLabel.status`、`$nodeLabel.message_id`（傳送）；`$nodeLabel.body`、`$nodeLabel.headers`、`$nodeLabel.message_id`、`$nodeLabel.routing_key`、`$nodeLabel.exchange`、`$nodeLabel.timestamp`（接收） |

## 參數

| 參數 | 類型 | 說明 |
|-----------|------|-------------|
| `credentialId` | UUID | 來自 [Credentials](../tabs/credentials-tab.md) 的 RabbitMQ 認證 |
| `rabbitmqOperation` | `"send"` \| `"receive"` | 操作類型 |
| `rabbitmqExchange` | string | 交換器名稱（發送時為選填） |
| `rabbitmqRoutingKey` | string | 路由鍵（用於發送） |
| `rabbitmqQueueName` | string | 佇列名稱（接收時必填，發送時為選填） |
| `rabbitmqMessageBody` | expression | 發送的訊息內容（支援表達式） |
| `rabbitmqDelayMs` | number | 以毫秒為單位的 x-delay 標頭（延遲訊息外掛） |

## 操作

### 發送

將訊息發佈至佇列或交換器。

| 欄位 | 必填 | 說明 |
|-------|----------|-------------|
| `rabbitmqMessageBody` | 是 | JSON 或字串內容 |
| `rabbitmqQueueName` | 選填 | 直接指定佇列目標 |
| `rabbitmqExchange` | 選填 | 交換器名稱 |
| `rabbitmqRoutingKey` | 選填 | 路由鍵 |
| `rabbitmqDelayMs` | 選填 | 延遲毫秒數 |

**輸出：** `$nodeLabel.status`（"published"）、`$nodeLabel.message_id`、`$nodeLabel.exchange`、`$nodeLabel.routing_key`

### 接收

觸發模式：當訊息從設定的佇列抵達時，workflow 便會啟動。作為觸發器使用時不需要傳入邊。

**輸出欄位：**
- `$nodeLabel.body`：訊息 payload（解析後的 JSON 值，若 JSON 無效則為原始文字）
- `$nodeLabel.headers`：訊息標頭字典（值經過正規化以相容於 JSON）
- `$nodeLabel.message_id`：訊息 ID 字串或 `null`
- `$nodeLabel.routing_key`：Routing key 字串
- `$nodeLabel.exchange`：Exchange 名稱字串
- `$nodeLabel.timestamp`：訊息時間戳，格式為 ISO 8601 字串或 `null`

#### 標頭正規化

RabbitMQ 標頭在訊息傳遞過程中會進行正規化，以確保完整相容於 JSON：
- **datetime / date**：轉換為 ISO 8601 字串
- **bytes / bytearray**：解碼為 UTF-8 文字，無效的位元組序列會被取代
- **Decimal**：轉換為字串，以保留精確的數值精度，避免浮點捨入
- **巢狀容器**：字典、陣列與清單會遞迴轉換

#### 重試與死信處理

當訊息從 RabbitMQ 死信交換器（DLX）路由時，RabbitMQ 會在標頭中附加一個 `x-death` 陣列。下游節點（例如 Condition 節點）可以使用運算式檢查重試次數或路由中繼資料（其中 `trigger` 是接收節點的標籤）：

```javascript
$trigger.headers["x-death"][0].count > 3
```

## 範例 – 發送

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

## 範例 – 接收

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

## 相關內容

- [節點類型](../reference/node-types.md) – 所有節點類型概觀
- [Triggers](../reference/triggers.md) – 將 RabbitMQ 作為 Workflow Trigger
- [Credentials 分頁](../tabs/credentials-tab.md) – 新增 RabbitMQ 認證
- [第三方整合](../reference/integrations.md#rabbitmq) – RabbitMQ 認證設定與延遲外掛詳細資訊
