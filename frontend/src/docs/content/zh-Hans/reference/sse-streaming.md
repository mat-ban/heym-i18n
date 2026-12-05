# SSE Streaming

Workflow 可以通过 Server-Sent Events (SSE) 实时流式传输执行事件。

## Endpoint

`POST /api/workflows/{workflow_id}/execute/stream`

此 Endpoint 使用与标准 execute Endpoint 相同的 Workflow 级身份验证、速率限制和响应缓存规则，详见 [Webhooks](./webhooks.md)。

## 在 cURL 对话框中启用 SSE

在编辑器中打开 **Run with cURL** 对话框，并启用 **SSE Streaming**。

启用后，Heym 会：

- 将生成的命令从 `/execute` 切换为 `/execute/stream`
- 添加 `--no-buffer`，使流式事件立即显示在终端输出中
- 添加 `Accept: text/event-stream`
- 允许你直接在对话框中配置每个节点的 `node_start` 消息

## 事件协议

每个 SSE 帧都是以 `data: ` 为前缀的换行分隔 JSON。

| 事件类型 | 触发时机 | 关键字段 |
|------------|--------------------|------------|
| `queued` | 工作流已达到其[并发限制](./webhooks.md#concurrency-limit-and-queued-runs)；每当运行的排位发生变化时会再次发送 | `execution_id`, `position`, `size`, `running`, `limit` |
| `execution_started` | 请求被接受后立即触发，或者在排队的运行启动时触发 | `execution_id`, `server_now_ms` |
| `node_start` | 节点开始执行之前 | `node_id`, `node_label`, `started_at_ms`, 可选 `message` |
| `node_retry` | 节点重试时 | `node_id`, `attempt`, `max_attempts` |
| `node_complete` | 节点完成后 | `node_id`, `node_label`, `status`, `output`, `execution_time_ms` |
| `final_output` | Output 节点提前返回时 | `node_label`, `output` |
| `execution_complete` | Workflow 结束后 | `status`, `outputs`, `execution_time_ms` |

### 排队的运行

当工作流达到并发限制时，数据流保持开启并在运行等待期间发送 `queued` 事件。排队的运行会在后台 worker 中执行（可能在另一个进程中），因此其数据流在运行开始时包含 `execution_started`，在结束时包含 `execution_complete`，但中间不包含 `node_start`、`node_complete` 或 Token 事件。其 `execution_complete` 具有空的 `node_results`；若要查看节点详细信息，请在[执行历史](./execution-history.md)中打开该次运行。关闭连接不会取消排队的运行。当队列已满时，请求将在数据流打开前直接返回 `429`。

## 每个节点的启动消息

cURL 对话框将 SSE 设置存储在工作流本身上：

- **Send start** 控制 `node_start` 事件是否包含 `message`
- **Start message** 默认为 `[START] {nodeLabel}`
- 清除自定义消息后会回退到默认文本
- `node_complete` 始终会被发出，并且始终包含节点输出

存储配置示例：

```json
{
  "node-uuid-llm": {
    "send_start": true,
    "start_message": "[START] Draft reply"
  },
  "node-uuid-http": {
    "send_start": false,
    "start_message": null
  }
}
```

## cURL 示例

```bash
curl -X POST --no-buffer \
  -H "Content-Type: application/json" \
  -H "Accept: text/event-stream" \
  -H "Authorization: Bearer <your-access-token>" \
  "https://app.heym.ai/api/workflows/{workflow_id}/execute/stream" \
  -d '{"message":"Hello"}'
```

事件流示例：

```text
data: {"type":"execution_started","execution_id":"...","server_now_ms":1735660800000}

data: {"type":"node_start","node_id":"...","node_label":"LLM","started_at_ms":1735660800000,"message":"[START] LLM"}

data: {"type":"node_complete","node_id":"...","node_label":"LLM","status":"success","output":{"text":"Hello world"},"execution_time_ms":312}

data: {"type":"execution_complete","status":"success","outputs":{"LLM":{"text":"Hello world"}},"execution_time_ms":315}
```

## 安全说明

- `anonymous`、`jwt` 和 `header_auth` Workflow 的行为与常规 Webhook Endpoint 相同
- 当配置了 `cache_ttl_seconds` 时，响应缓存仍然生效
- 当配置了 `rate_limit_requests` 和 `rate_limit_window_seconds` 时，Workflow 速率限制仍然生效
- 编辑器自身的测试运行会同时绕过缓存和速率限制，与 `/execute` 的行为一致；来自任何其他调用方的 `test_run=true` 都会作为普通调用运行

## 相关内容

- [Webhooks](./webhooks.md) – 标准 execute Endpoint 和 cURL 对话框
- [Parallel Execution](./parallel-execution.md) – 流式传输如何融入 Heym 的 DAG 调度器
- [Canvas Features](./canvas-features.md) – 编辑器控件，包括 Run with cURL
- [Security](./security.md) – 身份验证和密钥处理

## File uploads and run widgets

`POST /api/file-intake/u/{token}` (multipart) and
`POST /api/dashboards/widgets/{widget_id}/run` (JSON inputs) accept
`Accept: text/event-stream`. They send an immediate SSE comment and a heartbeat every
15 seconds while the workflow runs, followed by one JSON event:

```text
data: {"type":"result","result":{"run_id":"...","status":"success","output":{}}}
```

A failure after streaming starts sends `{"type":"error","status":500,"detail":"..."}`.
Validation and access refusals before streaming keep their HTTP status. Without that
Accept header, these endpoints keep their existing JSON response. A disconnected
listener does not cancel a run that has already started; check execution history
before submitting it again. File runs and run widgets appear in active executions
while running and retain the same execution ID in history.
