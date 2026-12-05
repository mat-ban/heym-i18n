# HTTP

**HTTP** 节点使用 cURL 语法发起 HTTP 请求。它既可作为工作流的起点（无入边），也可接收来自上游节点的输入。

## 概述

| 属性 | 值 |
|----------|-------|
| 输入 | 0 或 1 |
| 输出 | 1 |
| 输出 | `$nodeLabel.status`、`$nodeLabel.body`、`$nodeLabel.headers` |

## 参数

| 参数 | 类型 | 描述 |
|-----------|------|-------------|
| `label` | string | 节点标识符（camelCase） |
| `curl` | string | cURL 命令（例如 `curl -X GET https://api.example.com`） |

## 响应格式

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## 访问响应

- `$httpNode.status` – HTTP 状态码
- `$httpNode.body` – 响应体（字符串或解析后的 JSON）
- `$httpNode.body.fieldName` – 访问 JSON 字段
- `$httpNode.headers` – 响应头

## 示例

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

使用 cURL 语法，通过 `-H` 设置请求头，通过 `-d` 设置 POST 请求体等。与 curl 一样，`-XDELETE` 会被读取为 `-X DELETE`，短选项可以组合：`-fsSL` 会跟随重定向，`-sXPOST` 等同于 `-s -X POST`。带 `-L` 跟随到其他协议、主机或端口的重定向只携带命令的 `Accept`、`Content-Type` 和 `User-Agent`；来自 `-H`、`-b`、`-u` 或凭据的请求头会保留在第一个源。重定向回第一个源会保留所有请求头，包括同一主机上从 http 升级到 https 以及访问其他源后返回的重定向，并会随 `-b` cookie 一起发送服务器在运行期间设置的 cookie。`--location-trusted` 会跟随重定向并将命令的请求头发送到每个主机，与 curl 的行为一致；仅对你可以信任这些凭据的主机使用。307 或 308 重定向会将相同的方法和请求体发送到新位置，包括其他源；301、302 和 303 会将 POST 改为不带请求体的 GET。表达式可用于 curl 字符串中的任意位置，包括 URL、请求头或整行请求头。[Header 凭证](../reference/credentials.md)会解析为 `key: value`，因此 `-H "$credentials.MyApiKey"` 会发送完整的请求头：

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password`（如 Stripe、Twilio 和 Mailgun 为其 API 所记录的那样）发送 HTTP Basic 认证；显式的 `-H "Authorization: ..."` 优先级更高，输出会将 Basic 请求头显示为 `Basic **`。`--json '{...}'` 会发送 JSON 请求体，并将 `Content-Type` 和 `Accept` 设置为 `application/json`，除非命令自行设置。JSON 请求体（`application/json` 或任何 `application/*+json` 类型）会以 JSON 安全的方式呈现表达式，因此包含引号或换行符的值仍为有效 JSON。对于 `+json` 类型，引号外本身即为 JSON 的文本值会原样传入，因此 `-d '$json'` 仍可传递现成的 JSON 文档：

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

重复的 `-d` 选项会像 curl 那样以 `&` 连接，因此 `-d name=$input.body.name -d email=$input.body.email` 会发送两个字段。`--data-urlencode "name=value"` 会在其表达式填充后对第一个 `=` 之后的部分进行百分号编码，因此值中的 `+`、`&` 或 `#` 会保留在该值中。`-G` 会将数据作为 GET 的 URL 查询字符串发送，而不是作为请求体，正如 Stripe 为其列表端点所记录的那样；显式的 `-X` 仍会设置方法。`-A`、`-b 'name=value'` 和 `-e` 会设置 `User-Agent`、`Cookie` 和 `Referer`，而用 `-H` 给出的同名请求头优先：

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I`（`--head`）会发送 `HEAD` 请求，除非 `-X` 设置了方法；与 curl 一样，它会拒绝 `-d`、`--data` 或 `--json`（使用 `-G` 时数据会进入查询字符串）。`-x`（`--proxy`、`--proxy1.0`）不使用：节点直接连接到 URL。

表达式内部的引号和空格属于表达式本身，而非 cURL 命令，因此接受字符串参数的方法可以内联使用：

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## 使用凭证进行身份验证

`$credentials.Name` 会针对每种[凭证](../reference/credentials.md)类型解析为不同的值，因此请求头行取决于凭证类型：

| 凭证类型 | `$credentials.Name` 解析为 | 请求头 |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI、Custom、Cohere | 原始 API key | `-H "Authorization: Bearer $credentials.Name"` |
| Google | 原始 API key | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | 原始 API key | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets、Google Drive | 全新的 OAuth 访问 Token，过期时自动刷新 | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub、Notion、Sentry | Token | `-H "Authorization: Bearer $credentials.Name"` |

Bearer 凭证本身已带有 `Bearer ` 前缀，因此再添加一个会发送 `Bearer Bearer …`。Google Sheets 和 Google Drive 凭证允许你在其节点未覆盖的范围内调用 Google API（例如向电子表格添加标签页），前提是在凭证被授予的 scope 内。当名称不是纯标识符时（包含 `-`、以数字开头或为保留字），请使用方括号形式：`-H "Authorization: $credentials["my-api-key"]"`。

当 [AI Assistant](../reference/ai-assistant.md) 或 [Chat](../tabs/chat-tab.md) 构建需要身份验证的 HTTP 请求，且没有专用节点覆盖该服务时，它会询问使用哪个凭证。选择一个凭证，如果 API 期望不同的请求头名称，可修改预填的请求头名称，它会为你编写请求头行。助手只能看到凭证的名称和类型，永远看不到其值。如果你没有合适的凭证，该问题会提供创建凭证的选项。到达节点输出的密钥（例如已发送的 `request.headers`）会在运行结果中被遮蔽。

## 出口安全

- 默认情况下，URL 必须使用 `http://` 或 `https://`，且只能解析为公共地址。Loopback、私有、链路本地、组播以及云元数据目标均被阻止。
- Heym 会验证解析后的地址，并将连接目标固定，以防止 DNS 重绑定。防护激活期间，环境代理将被禁用。默认不跟随重定向；添加 cURL 的 `-L` 选项以跟随重定向。启用后，每个重定向跳转都会根据相同的公共地址策略进行检查，并在连接前固定。
- 有意连接内部服务的受信任自托管部署可设置 `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`。在托管或多租户部署上请保持默认值。

**v0.0.105 升级说明：** 此实例级策略现在还会保护 Jira、Sentry、GitHub、Grist、Supabase、ClickHouse、自定义 LLM 执行与模型发现、AI 助手、guardrails 以及 RAG embeddings 所使用的凭证派生目标。指向 loopback、私有或链路本地地址的现有凭证将被拒绝，除非在受信任的自托管实例上启用了 `HEYM_HTTP_ALLOW_PRIVATE_URLS=true`。防护开启期间，受防护的 HTTP 客户端会忽略 `HTTP_PROXY` 和 `HTTPS_PROXY`；启用退出选项后会恢复它们。通过 `SSL_CERT_FILE` 或 `SSL_CERT_DIR` 配置的运维方 CA 证书包仍然受支持。ClickHouse 在连接打开前进行检查，但不会在拨号时固定，因为 clickhouse-connect 自带 urllib3 传输层。

## 相关

- [节点类型](../reference/node-types.md) – 所有节点类型概览
- [Triggers](../reference/triggers.md) – 将 HTTP 作为工作流入口点
- [凭证标签页](../tabs/credentials-tab.md) – 为需要身份验证的请求添加 API key
