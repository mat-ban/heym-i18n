# RabbitMQ

**RabbitMQ** ノードは、RabbitMQ のキューおよび exchange との間でメッセージを送受信します。メッセージ駆動型の Workflow やイベント処理にご利用ください。

## 概要

| プロパティ | 値 |
|----------|-------|
| 入力 | 1 |
| 出力 | 1 |
| 出力 | `$nodeLabel.status`、`$nodeLabel.message_id`（送信）; `$nodeLabel.body`、`$nodeLabel.headers`、`$nodeLabel.message_id`、`$nodeLabel.routing_key`、`$nodeLabel.exchange`、`$nodeLabel.timestamp`（受信） |

## パラメータ

| パラメータ | 型 | 説明 |
|-----------|------|-------------|
| `credentialId` | UUID | [Credentials](../tabs/credentials-tab.md) で設定した RabbitMQ の credential |
| `rabbitmqOperation` | `"send"` \| `"receive"` | 操作タイプ |
| `rabbitmqExchange` | string | Exchange 名（送信時は任意） |
| `rabbitmqRoutingKey` | string | Routing key（送信時） |
| `rabbitmqQueueName` | string | キュー名（受信時は必須、送信時は任意） |
| `rabbitmqMessageBody` | expression | 送信するメッセージ本文（式をサポート） |
| `rabbitmqDelayMs` | number | x-delay ヘッダー（ミリ秒単位、遅延メッセージプラグイン用） |

## 操作

### 送信

キューまたは exchange にメッセージをパブリッシュします。

| フィールド | 必須 | 説明 |
|-------|----------|-------------|
| `rabbitmqMessageBody` | はい | JSON または文字列の本文 |
| `rabbitmqQueueName` | 任意 | 直接のキュー送信先 |
| `rabbitmqExchange` | 任意 | Exchange 名 |
| `rabbitmqRoutingKey` | 任意 | Routing key |
| `rabbitmqDelayMs` | 任意 | 遅延時間（ミリ秒単位） |

**Output:** `$nodeLabel.status`（"published"）、`$nodeLabel.message_id`、`$nodeLabel.exchange`、`$nodeLabel.routing_key`

### 受信

トリガーモード: 設定されたキューからメッセージが到着すると workflow が開始されます。トリガーとして使用する場合、受信エッジは不要です。

**出力フィールド:**
- `$nodeLabel.body`: メッセージ payload（パースされた JSON 値、または JSON が無効な場合は生のテキスト）
- `$nodeLabel.headers`: メッセージヘッダーのディクショナリ（JSON 互換性のために正規化された値）
- `$nodeLabel.message_id`: メッセージ ID 文字列、または `null`
- `$nodeLabel.routing_key`: Routing key 文字列
- `$nodeLabel.exchange`: Exchange 名の文字列
- `$nodeLabel.timestamp`: ISO 8601 文字列としてフォーマットされたメッセージのタイムスタンプ、または `null`

#### ヘッダーの正規化

RabbitMQ のヘッダーは、完全な JSON 互換性を確保するためにメッセージ配信時に正規化されます:
- **datetime / date**: ISO 8601 文字列に変換されます
- **bytes / bytearray**: 無効なバイトシーケンスを置換した UTF-8 テキストとしてデコードされます
- **Decimal**: 浮動小数点の丸めを起こさず正確な数値精度を維持するため、文字列に変換されます
- **ネストされたコンテナ**: ディクショナリ、配列、リストは再帰的に変換されます

#### リトライとデッドレター処理

メッセージが RabbitMQ のデッドレター交換機（DLX）からルーティングされると、RabbitMQ は `x-death` 配列をヘッダーに付加します。下流のノード（Condition ノードなど）は、式を使用してリトライ回数やルーティングのメタデータを検査できます（`trigger` は受信ノードのラベルです）:

```javascript
$trigger.headers["x-death"][0].count > 3
```

## 例 – 送信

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

## 例 – 受信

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

## 関連項目

- [Node Types](../reference/node-types.md) – すべてのノードタイプの概要
- [Triggers](../reference/triggers.md) – RabbitMQ を Workflow の Trigger として使用する方法
- [Credentials Tab](../tabs/credentials-tab.md) – RabbitMQ の credential の追加
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – RabbitMQ の credential 設定と遅延プラグインの詳細
