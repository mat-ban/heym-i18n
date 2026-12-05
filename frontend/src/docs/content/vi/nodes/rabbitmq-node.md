# RabbitMQ

Node **RabbitMQ** gửi hoặc nhận tin nhắn từ các queue và exchange của RabbitMQ. Sử dụng node này cho các workflow hướng sự kiện và xử lý tin nhắn.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 1 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.status`, `$nodeLabel.message_id` (gửi); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (nhận) |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực RabbitMQ từ [Credentials](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Loại thao tác |
| `rabbitmqExchange` | string | Tên exchange (tùy chọn cho send) |
| `rabbitmqRoutingKey` | string | Routing key (cho send) |
| `rabbitmqQueueName` | string | Tên queue (bắt buộc cho receive, tùy chọn cho send) |
| `rabbitmqMessageBody` | expression | Nội dung tin nhắn cho send (hỗ trợ biểu thức) |
| `rabbitmqDelayMs` | number | Header x-delay tính bằng ms (delayed message plugin) |

## Các thao tác

### Send

Gửi một tin nhắn đến queue hoặc exchange.

| Trường | Bắt buộc | Mô tả |
|-------|----------|-------------|
| `rabbitmqMessageBody` | có | Nội dung JSON hoặc string |
| `rabbitmqQueueName` | tùy chọn | Đích queue trực tiếp |
| `rabbitmqExchange` | tùy chọn | Tên exchange |
| `rabbitmqRoutingKey` | tùy chọn | Routing key |
| `rabbitmqDelayMs` | tùy chọn | Độ trễ tính bằng mili giây |

**Đầu ra:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Receive

Chế độ trigger: workflow bắt đầu khi có tin nhắn đến từ hàng đợi đã cấu hình. Không cần cạnh đầu vào khi dùng làm trigger.

**Các trường đầu ra:**
- `$nodeLabel.body`: Payload tin nhắn (giá trị JSON đã phân tích hoặc văn bản gốc nếu JSON không hợp lệ)
- `$nodeLabel.headers`: Từ điển header của tin nhắn (giá trị được chuẩn hóa để tương thích JSON)
- `$nodeLabel.message_id`: ID tin nhắn dưới dạng chuỗi hoặc `null`
- `$nodeLabel.routing_key`: Routing key dưới dạng chuỗi
- `$nodeLabel.exchange`: Tên exchange dưới dạng chuỗi
- `$nodeLabel.timestamp`: Dấu thời gian của tin nhắn được định dạng dưới dạng chuỗi ISO 8601 hoặc `null`

#### Chuẩn hóa header

Header của RabbitMQ được chuẩn hóa trong quá trình gửi tin nhắn để đảm bảo tương thích JSON đầy đủ:
- **datetime / date**: Được chuyển đổi thành chuỗi ISO 8601
- **bytes / bytearray**: Được giải mã thành văn bản UTF-8 với các chuỗi byte không hợp lệ được thay thế
- **Decimal**: Được chuyển đổi thành chuỗi để giữ nguyên độ chính xác số học mà không làm tròn dấu phẩy động
- **Vùng chứa lồng nhau**: Từ điển, mảng và danh sách được chuyển đổi đệ quy

#### Xử lý thử lại và dead-letter

Khi tin nhắn được định tuyến từ một dead-letter exchange (DLX) của RabbitMQ, RabbitMQ đính kèm một mảng `x-death` vào header. Các node tiếp theo (như node Condition) có thể kiểm tra số lần thử lại hoặc siêu dữ liệu định tuyến bằng biểu thức (trong đó `trigger` là nhãn của node nhận):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Ví dụ – Send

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

## Ví dụ – Nhận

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

## Liên quan

- [Node Types](../reference/node-types.md) – Tổng quan về tất cả các loại node
- [Triggers](../reference/triggers.md) – RabbitMQ làm trigger cho workflow
- [Credentials Tab](../tabs/credentials-tab.md) – Thêm thông tin xác thực RabbitMQ
- [Third-Party Integrations](../reference/integrations.md#rabbitmq) – Thiết lập thông tin xác thực RabbitMQ và chi tiết delay plugin
