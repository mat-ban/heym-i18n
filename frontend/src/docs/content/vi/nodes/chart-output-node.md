# Đầu ra biểu đồ

Node **Chart Output** là node đầu cuối của workflow [dashboard widget](../tabs/dashboard-tab.md). Node này nhận các hàng do các node thượng nguồn tạo ra và chuyển chúng thành payload biểu đồ chuẩn hóa để dashboard hiển thị.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 1 |
| Đầu ra | 0 (đầu cuối) |
| Output | Payload biểu đồ chuẩn hóa |

Đặt node này **cuối cùng** trong workflow dashboard-widget. Đối với entity relationships, node đứng trước nó tạo ra một đối tượng đồ thị (xem [Entity relationships](#entity-relationships-db)). Các biểu đồ hướng dữ liệu khác sử dụng một mảng các đối tượng hàng, ví dụ:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Khi bạn chỉ có dữ liệu ví dụ/mẫu (không có nguồn thực), hãy tạo các hàng này bằng node **Set** sử dụng `$array(dict(...), dict(...))` — ví dụ `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **Không** sử dụng `${...}` hoặc literal đối tượng `{...}` trần; Heym chỉ xây dựng đối tượng bằng `dict(key=value)`.

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `label` | string | Định danh node (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` hoặc `hitl` |
| `orientation` | string | `vertical` hoặc `horizontal` (chỉ biểu đồ bar) |
| `dataPath` | string | Đường dẫn dot tới mảng hàng (hoặc đối tượng đồ thị cho `erDiagram`) bên trong output thượng nguồn (ví dụ `data` hoặc `result.items`). Để trống để tự động phát hiện. |
| `labelField` | string | Khóa hàng được dùng làm nhãn danh mục (pie/bar/line) |
| `valueField` | string | Khóa hàng được dùng làm giá trị số (pie/bar/line/numeric/gauge) |
| `series` | array | Định nghĩa đa chuỗi tùy chọn `[{ "name": "Sent", "field": "sent" }]` cho bar/line (ghi đè `valueField`) |
| `columns` | array | Danh sách cột tùy chọn cho `table` (mặc định là các khóa của hàng đầu tiên) |
| `statusColumn` | string | Cột `table` tùy chọn được hiển thị dưới dạng [nhãn trạng thái](#status-chips) có màu. Phải là một trong các cột được hiển thị. |
| `statusTones` | object | Ánh xạ tùy chọn từ giá trị trạng thái sang sắc thái (`success`, `attention`, `failure`, `waiting`, `neutral`) cho các giá trị không nằm trong mặc định |
| `linkColumn` | string | Cột `table` tùy chọn có các ô chứa URL, được hiển thị dưới dạng [nút liên kết](#link-buttons) mở URL đó trong tab mới. Phải là một trong các cột được hiển thị. |
| `linkLabel` | string | Văn bản tùy chọn của nút liên kết. Nếu để trống, nút chỉ hiển thị biểu tượng liên kết. |
| `xField` / `yField` | string | Khóa hàng cho trục X và Y số (scatter) |
| `min` / `max` | number | Phạm vi số cho `gauge` (mặc định `0` / `100`) |
| `unit` | string | Đơn vị tùy chọn hiển thị bên cạnh giá trị `numeric` hoặc `gauge` |
| `text` | string | Thông điệp markdown tĩnh cho loại biểu đồ `text` (không có biểu thức). Để trống và đặt `valueField` để hiển thị thông điệp động lấy từ dữ liệu thượng nguồn. |
| `html` | string | Template HTML cho loại biểu đồ `html`. Các biểu thức `$nodeLabel.field` được điền như trong [HTML output mapper](./html-output-mapper-node.md). Để trống và đặt `valueField` để hiển thị HTML được tạo ở thượng nguồn. |
| `title` | string | Tiêu đề biểu đồ tùy chọn |
| `hitlWorkflowId` | string | Chỉ dành cho `hitl`. Chỉ hiển thị các bản review của Workflow này. Nếu để trống, widget hiển thị mọi bản review. |
| `hitlNodeId` | string | Chỉ dành cho `hitl`. Thu hẹp `hitlWorkflowId` về một bước: Agent có review của con người, hoặc bước phê duyệt, nút bấm hay biểu mẫu trên Slack. |

### Biểu thức trong phần cài đặt

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` và `linkLabel` chấp nhận tham chiếu `$`, được điền khi widget chạy, giống như `html`. Ví dụ `"title": "Orders for $page.record"` trên một trang chi tiết, hoặc `max` của gauge là `$stats.target` từ một node Set thượng nguồn tên `stats`, vẫn được đọc dưới dạng số. Văn bản không phải tham chiếu, chẳng hạn `$5` hoặc `$PATH`, được giữ nguyên như khi viết.

`text` là ngoại lệ: đây là thông điệp markdown tĩnh và không nhận biểu thức, vì các checkbox của widget text chỉnh sửa nó. Để hiển thị thông điệp được xây dựng ở thượng nguồn, hãy để trống `text` và đặt `valueField`.

## Các loại biểu đồ

- **bar / line / area / pie** — biểu đồ phân loại được điều khiển bởi `labelField` + `valueField` (hoặc `series` cho bar/line/area đa chuỗi). `area` là biểu đồ xu hướng có tô nền.
- **table** — các hàng thô được hiển thị dưới dạng bảng cuộn sử dụng `columns`. Một cột có thể hiển thị dưới dạng [nhãn trạng thái](#status-chips), và các hàng có thể mở một [trang chi tiết](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — một giá trị KPI đơn từ hàng đầu tiên, với `unit` tùy chọn.
- **gauge** — một giá trị đơn được hiển thị theo phạm vi `min`–`max` (ví dụ phần trăm). Sử dụng `valueField`.
- **scatter** — các điểm X/Y từ `xField` và `yField` cho biểu đồ tương quan.
- **proportion** — một thanh ngang đơn được chia thành các phần với chú thích phần trăm (ví dụ phân bố ngôn ngữ). Sử dụng `labelField` + `valueField`.
- **barGauge** — một gauge ngang cho mỗi hàng với gradient đỏ→xanh và một giá trị (ví dụ dung lượng đĩa trống). Sử dụng `labelField` + `valueField`, `unit` và `max` tùy chọn (mặc định là giá trị hàng lớn nhất).
- **gantt** — lịch biểu nhiệm vụ với ngày tháng, tiến độ và các phụ thuộc; xem [Lịch biểu Gantt](#gantt-schedules).
- **erDiagram** — thực thể cơ sở dữ liệu, trường, khóa và mối quan hệ; xem [Entity relationships](#entity-relationships-db).
- **text** — một thông điệp markdown (ví dụ ghi chú trạng thái như "Lần thực thi cuối lúc 19:47"). Đặt markdown trong `text` cho thông điệp tĩnh, hoặc để trống `text` và đặt `valueField` để hiển thị chuỗi được tạo từ thượng nguồn. Hỗ trợ tiêu đề, in đậm/in nghiêng, [danh sách](../nodes/chart-output-node.md#interactive-task-lists), liên kết và inline code.
- **html**: HTML, CSS và JavaScript của riêng bạn, được hiển thị trong một frame sandbox; xem [Widget HTML](#html-widgets).
- **hitl** — băng chuyền các đánh giá thủ công đang chờ của bạn. Tiêu đề hiển thị `1/n pending`; mũi tên trái bị vô hiệu hóa ở thẻ đầu tiên và mũi tên phải ở thẻ cuối cùng. Tên workflow mở lần chạy đó trên canvas. **Approve**, **Request changes**, và **Reject** giải quyết nó, và biểu tượng lịch sử bên cạnh tiêu đề widget mở lần chạy đó trong hộp thoại lịch sử trên cùng trang. Loại biểu đồ này bỏ qua các hàng thượng nguồn, vì vậy workflow widget chỉ là node Chart Output. Mỗi người đã đăng nhập sẽ thấy các đánh giá trên các workflow mà họ sở hữu. Hãy chọn một **Workflow** (và **Select agent** khi nó có nhiều bước review) trong thuộc tính của node hoặc trong phần cài đặt của widget để hiển thị các bản review của Workflow đó, cho mọi người có thể mở nó; xem [widget HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Lịch biểu Gantt

Chọn **Gantt** (`gantt`) cho lịch biểu dự án và tiến trình nhiệm vụ. Đặt `dataPath` thành mảng nhiệm vụ, chẳng hạn như `tasks`. Các hàng sử dụng tên trường cố định:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` và `end` chấp nhận ngày hoặc datetime theo chuẩn ISO. Các giá trị không có múi giờ sẽ sử dụng UTC; độ lệch múi giờ được chuyển đổi sang UTC. `end` phải bằng hoặc sau `start`. `progress` là tùy chọn (0–100, mặc định 0); `dependencies` chứa id của các nhiệm vụ hiện có. Các id phải là duy nhất. Di chuột qua một nhiệm vụ để xem đầy đủ ngày tháng, tiến độ và phụ thuộc. Biểu đồ lớn có thể cuộn bên trong widget. Tối đa 500 nhiệm vụ được chấp nhận.

Đối với dữ liệu mẫu, ánh xạ Set có tên `tasks` có thể sử dụng `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Kết nối nó với Chart Output bằng `chartType: "gantt"` và `dataPath: "tasks"`. Ánh xạ các cột nguồn vào các tên cố định này bằng node Set; `labelField` và `valueField` không được sử dụng.

### Entity relationships (DB)

Chọn **Entity relationships (DB)** (`erDiagram`) cho lược đồ cơ sở dữ liệu và kết nối thực thể. Đặt `dataPath` thành một **đối tượng** đồ thị, chẳng hạn như `graph`, chứa cả hai mảng:

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

Các trường có `name`, `type` tùy chọn và `key` tùy chọn (`PK`, `FK`, `PK/FK` hoặc để trống). Các quan hệ tham chiếu đến các id thực thể hiện có; `sourceField` và `targetField` tùy chọn neo kết nối vào các trường được đặt tên. `cardinality` chấp nhận `one-to-one`, `one-to-many` (mặc định), `many-to-one` hoặc `many-to-many`. Id thực thể và tên trường trong mỗi thực thể phải là duy nhất. Tối đa 100 thực thể, 100 trường trên mỗi thực thể và 500 quan hệ được chấp nhận.

Với node Set, hãy xây dựng `graph` bằng `$dict(entities=array(dict(...)), relations=array(dict(...)))`; sử dụng `chartType: "erDiagram"` và `dataPath: "graph"`. Đây là hình ảnh trực quan hóa lược đồ bạn cung cấp; nó không tự động kiểm tra cơ sở dữ liệu thực tế.

Cả hai loại đều xuất hiện trong **Thêm widget** kèm bản xem trước và trong bộ chọn loại biểu đồ của node trên canvas. Heym Work có thể đề xuất các loại này khi bạn mô tả một lịch biểu hoặc lược đồ cơ sở dữ liệu, hiển thị trước các nhiệm vụ hoặc thực thể đề xuất trước khi bạn xây dựng trang.

### Danh sách tác vụ tương tác

Sử dụng cú pháp danh sách tác vụ markdown kiểu GitHub trong trường `text` tĩnh:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Trên [Dashboard](../tabs/dashboard-tab.md), các checkbox hiển thị dưới dạng điều khiển có thể nhấp (thân thiện với chế độ tối và sáng). Việc bật/tắt checkbox cập nhật trường `text` của workflow widget (trên trang chi tiết, là danh sách kiểm tra của bản ghi đó) và được lưu giữ qua các lần làm mới.

**Chỉnh sửa nội tuyến:** nhấp đúp vào nhãn của một mục tác vụ để chỉnh sửa tại chỗ. Nhấn Enter hoặc nhấp ra ngoài để lưu; nhấn Escape để hủy. Xóa hoàn toàn nhãn để loại bỏ mục đó khỏi danh sách.

**Liên kết trong mục tác vụ:** khi nhãn chứa liên kết markdown (`[title](url)`), nhấp vào liên kết sẽ mở URL mà không bật/tắt checkbox. Nhấp vào chỗ khác trên hàng để bật/tắt.

**Chỉ văn bản tĩnh:** tính tương tác yêu cầu cú pháp danh sách tác vụ GFM (`- [ ]` / `- [x]`). Các thông điệp trạng thái động thuần túy không có mục tác vụ vẫn chỉ đọc. Trên dashboard được mở mà không có bản ghi, khi markdown đến từ `valueField`, lần bật/tắt đầu tiên sẽ sao chép nó vào trường `text` tĩnh để các thay đổi được lưu giữ.

**Trên một trang chi tiết:** trên dashboard được mở với một bản ghi (xem [Trang chi tiết](#detail-pages-pagerecord)), các dấu tích và chỉnh sửa chỉ được lưu cho bản ghi đó. Dấu tích đầu tiên trên một bản ghi bắt đầu từ những gì trang của nó hiển thị, bao gồm các dấu tích đã được lưu trong `text`; sau đó bản ghi hiển thị danh sách kiểm tra của riêng nó thay vì markdown được tính toán, dù markdown đó đến từ `text` hay `valueField`. Các trường `text` và `valueField` của workflow không thay đổi, vì vậy dashboard không có bản ghi và mọi bản ghi khác vẫn giữ những gì chúng hiển thị. Một bản ghi chưa ai tích vẫn hiển thị như trước.

Heym lưu các danh sách kiểm tra này trên node Chart Output dưới dạng `recordData`, một mục cho mỗi bản ghi (`{"ACME-1": {"text": "- [x] Call"}}`). Chỉ các dấu tích và chỉnh sửa checkbox mới ghi vào đó: một lần lưu từ canvas, một lần tinh chỉnh AI, một lần hoàn nguyên hay Edit History đều giữ nguyên giá trị đã lưu, và workflow mà AI đọc sẽ bỏ qua nó.

### Danh sách có đánh số

Text widget hiển thị markdown với **số dòng được chỉ định rõ ràng và giữ nguyên**. Thêm tiền tố số bạn muốn hiển thị vào đầu mỗi dòng (ví dụ: `9.`, `8.`, `7.`). Heym không tự động đánh số lại các dòng cho bạn.

**Tại sao cần số chỉ định rõ ràng?** Danh sách có thứ tự trong markdown tiêu chuẩn (`1.`, `2.`, `3.`) sẽ trở thành danh sách HTML `<ol>`, chỉ đếm **tăng dần** từ số đầu tiên. Một danh sách được viết là `9.` / `8.` / `7.` sẽ hiển thị thành `9`, `10`, `11` trong trình render markdown thông thường. Thêm tiền tố số mong muốn vào mỗi dòng sẽ tránh được vấn đề đó.

**Danh sách giảm dần (ví dụ: mới nhất trước):** xây dựng markdown trong một vòng lặp workflow và tính số hiển thị cho từng mục:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Mẫu điển hình:

1. Lấy hoặc xây dựng một mảng các mục (ví dụ: HTTP → `body.videos`).
2. [Loop](./loop-node.md) qua mảng; bên trong body, sử dụng [Variable](./variable-node.md) với `.add()` để thêm một dòng có đánh số cho mỗi lần lặp.
3. Sau nhánh **done** của loop, [Set](./set-node.md) `join("\n")` trên mảng đã tích lũy (hoặc tương đương) thành một chuỗi markdown duy nhất.
4. Trỏ **Chart Output** `valueField` vào chuỗi đó (hoặc đặt `text` tĩnh).

Ví dụ biểu thức dòng bên trong loop (label `processVideos`, các mục có `title` và `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown kết quả:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Đối với danh sách tăng dần đơn giản bắt đầu từ 1, hoặc thêm tiền tố vào mỗi dòng (`1.`, `2.`, `3.`) hoặc sử dụng loop với `$loop.index + 1`. Sử dụng [danh sách bullet](#interactive-task-lists) (`- item`) khi bạn không cần số.

## Widget HTML

Chọn **HTML** (`html`) cho một thẻ mà không loại biểu đồ nào khác vẽ được. Đặt markup trong `html`. Các biểu thức `$nodeLabel.field` của nó phân giải chính xác như trong node [HTML output mapper](./html-output-mapper-node.md), vì vậy một template có thể chuyển giữa một trang và một widget mà không cần thay đổi. Để hiển thị HTML được xây dựng ở thượng nguồn, chẳng hạn câu trả lời của node [LLM](./llm-node.md), hãy để trống `html` và đặt `valueField` (cùng `dataPath` khi các hàng lồng nhau).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Output Action

Chart Output HTML ban đầu có một kết nối **Action** ở bên phải. Kết nối nó với bước đầu tiên cần chạy khi ai đó tương tác với thẻ. Các node Chart Output được đến qua nhánh đó phải dùng loại HTML và kết thúc đường đi của chúng.

Với một thẻ có nhãn `colorChanger`, hãy nối **Action → Switch**. Kết nối nhánh `color_change` với **HTTP → Chart Output (HTML)** và nhánh `redraw` trực tiếp với Chart Output HTML của riêng nó. Trong template HTML, hãy gửi sự kiện từ trình xử lý nhấp của nút.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` là văn bản bạn chọn, tối đa 1.024 ký tự. Đặt một **Switch** ngay sau kết nối Action và dùng `$colorChanger.message` để định tuyến các thông điệp như `color_change` và `redraw` đến đường đi riêng của chúng.
- `data` có thể là một đối tượng, mảng, chuỗi, số, boolean hoặc `null`. Đọc nó dưới dạng `$colorChanger.data`, hoặc dùng `$colorChanger.data.color` cho một thuộc tính. Gọi `window.heym.action(null, data)` để chỉ gửi data. Máy chủ chấp nhận tối đa 64 KiB dữ liệu JSON.
- Node [HTTP](./http-node.md) chạy request trên máy chủ với credential của workflow. Một Chart Output HTML có thể hiển thị phản hồi bằng `$request.body` nếu node HTTP có tên `request`. Các nút trong HTML được trả về sẽ gửi sự kiện trở lại kết nối Action của chart ban đầu. Một nhánh không trả về HTML sẽ để thẻ như cũ.

Trong JSON workflow, đặt `sourceHandle` trên edge rời khỏi node HTML ban đầu.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Nhánh Action chỉ bắt đầu khi có một action. Việc mở hoặc làm mới dashboard sẽ chạy render ban đầu. Mỗi action bắt đầu một lượt chạy mới sử dụng quyền truy cập workflow của chủ sở hữu dashboard. Phản hồi của action được hiển thị cho người xem đã gửi nó. Trên một trang chi tiết, nhánh này cũng nhận `$page.record`. Hãy coi message và data là đầu vào của người xem.

### Sandbox

Dashboard hiển thị HTML trong một `<iframe sandbox="allow-scripts">` với Content Security Policy riêng. Nội dung widget có thể đến từ dữ liệu do người khác kiểm soát, chẳng hạn một hàng bảng, một phản hồi HTTP hay một câu trả lời LLM, vì vậy frame giữ nó tránh xa người xem dashboard:

| Hoạt động | Bị chặn |
|-------|---------|
| `<style>`, `<script>` và SVG nội tuyến | Cookie, localStorage và session của Heym: frame có origin mờ |
| Style, script, hình ảnh và font qua URL `https:` và `data:` | `fetch`, XHR, WebSocket, EventSource và beacon |
| Liên kết, mở trong tab mới (chỉ URL http(s) và đường dẫn bên trong Heym) | Biểu mẫu, popup, hộp thoại, tải xuống và điều hướng tab Heym |
| Hoạt ảnh và timer | Frame lồng nhau, worker, plugin và `<base>` |

Frame nhận các giá trị ban đầu của nó qua các biểu thức như `$stats.open`. Một [nhánh Action](#action-output) có thể cung cấp HTML cập nhật sau một tương tác trên dashboard Heym. Frame tuân theo chủ đề sáng hoặc tối của dashboard qua `color-scheme`, có nền trong suốt và cuộn khi nội dung cao hơn widget. Các quy tắc sandbox tương tự áp dụng trên các trang [Heym Work](../reference/heym-work.md).

## Nhãn trạng thái

Một `table` có thể hiển thị một cột dưới dạng các nhãn (chips) có màu. Đặt **Status column** trong thuộc tính của node (hoặc `statusColumn` trong DSL) thành tên một cột. Mỗi giá trị sẽ nhận một trong năm sắc thái, và các từ thông dụng sẽ tự động nhận sắc thái mà không cần cấu hình:

| Sắc thái | Các từ mặc định |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | bất kỳ giá trị nào khác |

Việc so khớp không phân biệt chữ hoa/thường, dấu `_` và `-`, vì vậy `IN_PROGRESS` và `in-progress` đều là `waiting`. Thêm **Status tones** cho các giá trị khác; một mục nhập sẽ ghi đè mặc định cho giá trị đó:

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

Máy chủ phân giải mỗi giá trị thành sắc thái tương ứng, nhờ đó Heym và Heym Work hiển thị cùng màu sắc.

## Nút liên kết

Một `table` có thể biến một cột thành các nút mở liên kết. Hãy đặt **Link column** trong thuộc tính của node (hoặc `linkColumn` trong DSL) thành một cột có các ô chứa URL, và tùy chọn đặt **Link button text** (`linkLabel`). Mỗi ô trở thành một nút mở URL của nó trong tab mới. Nếu không có văn bản nút, nút chỉ hiển thị biểu tượng liên kết:

| Giá trị ô | Mở |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Một trang web khác, trong tab mới |
| `/dashboards` | Một trang bên trong Heym, trong tab mới |

Chỉ các địa chỉ `http://` và `https://` cùng các đường dẫn bắt đầu bằng một dấu `/` duy nhất mới trở thành nút. Mọi giá trị khác, chẳng hạn `javascript:` hoặc `//host`, vẫn là văn bản thuần, và ô trống không hiển thị gì.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

Nút hoạt động cùng với [liên kết hàng](../tabs/dashboard-tab.md#detail-pages): nhấp vào nút sẽ mở liên kết của nó trong tab mới, còn nhấp vào bất kỳ vị trí nào khác trên hàng vẫn mở trang chi tiết.

## Trang chi tiết: `$page.record`

Một bảng điều khiển được mở với `?record=<value>` sẽ chạy mọi Workflow của widget với giá trị đó dưới dạng `$page.record`. Liên kết trên hàng của bảng sẽ mở một trang như vậy; xem [Trang chi tiết](../tabs/dashboard-tab.md#detail-pages). Trên bảng điều khiển được mở mà không có bản ghi và trong hộp thoại biểu thức, `$page.record` có giá trị null. Một node có nhãn `page` sẽ được ưu tiên hơn.

Sử dụng nó để lấy đúng bản ghi mà trang đang đề cập tới, ví dụ trong một node [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` chính là giá trị của hàng được nhấp vào, chẳng hạn như `V-1002`, chứ không phải một đối tượng có các trường. Để tìm bản ghi đó trong [DataTable](./datatable-node.md), hãy lọc cột bản ghi theo giá trị này: thao tác `find` với bộ lọc `{"vendor_id": "$page.record"}`. Một đường dẫn như `$page.record.id` sẽ không phân giải ra kết quả nào, vì vậy widget do AI tạo hoặc tinh chỉnh sẽ loại bỏ các trường đó và đọc trực tiếp `$page.record`.

Giá trị này đến từ một URL mà bất kỳ ai cũng có thể chỉnh sửa. Bảng điều khiển chỉ chấp nhận các giá trị theo định dạng bản ghi của nó (mặc định là chữ cái, chữ số, `-`, `_` và `.`), nhưng hãy luôn coi đó là đầu vào không đáng tin cậy: truyền nó vào nơi node thực hiện escape giá trị, chẳng hạn như tham số truy vấn HTTP hoặc giá trị bộ lọc [DataTable](./datatable-node.md) hay ClickHouse, và không bao giờ tạo văn bản truy vấn bằng cách nối chuỗi với nó. Các widget vẫn chạy dưới quyền của chủ sở hữu bảng điều khiển, bất kể ai là người mở trang.

## Cách dữ liệu được xử lý

1. Nếu `dataPath` được đặt, node sẽ đi theo đường dẫn dot đó vào output thượng nguồn.
2. Ngược lại, nó tìm một mảng: danh sách cấp cao nhất, mảng `data`, hoặc trường có giá trị danh sách đầu tiên.
3. Các hàng lấy trực tiếp từ node [Data Table](./datatable-node.md) (`{id, data, created_at}`) được đọc cùng các cột ở cấp cao nhất bên cạnh `id`, do đó `labelField`, `valueField` và `columns` chỉ định trực tiếp các cột của chính bảng đó.
4. Đối với `table`, mỗi hàng trở thành một hàng bảng sử dụng `columns` (hoặc các key của hàng đầu tiên). Với `statusColumn`, payload cũng mang theo sắc thái của từng giá trị trong cột đó, và với `linkColumn` nó cũng mang theo cột liên kết và văn bản nút.
5. Đối với `numeric` và `gauge`, giá trị đến từ `valueField` trên hàng đầu tiên (hoặc trường số đầu tiên).
6. Đối với `scatter`, mỗi hàng trở thành một điểm `[xField, yField]`.
7. Đối với `text`, thông điệp được lấy từ `valueField` trên hàng đầu tiên khi được đặt, ngược lại từ cấu hình `text` tĩnh (nếu không thì từ trường chuỗi đầu tiên của hàng đầu tiên).
8. Đối với `html`, markup là template `html` khi được đặt, ngược lại là `valueField` trên hàng đầu tiên. Không giống `text`, nó không bao giờ quay về một trường chuỗi khác.

## Ví dụ

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (giá trị đơn so với một khoảng):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (điểm X/Y):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proportion (một thanh được chia theo tỷ lệ + chú thích phần trăm):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (xu hướng đa chuỗi được tô đầy):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (gauge gradient theo từng hàng với các giá trị):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (thông điệp markdown tĩnh — không yêu cầu hàng thượng nguồn):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (động — chuỗi thông điệp được tạo ở thượng nguồn và lấy qua `valueField`):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (một thẻ tùy chỉnh; các giá trị đến từ biểu thức thượng nguồn):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Ví dụ về AI prompt

Khi tạo một widget bằng **AI**, những prompt như sau sẽ ánh xạ rõ ràng tới từng loại:

- **Bar** — "Hiển thị doanh thu hàng tháng trong 6 tháng gần nhất dưới dạng biểu đồ cột dọc với dữ liệu ví dụ."
- **Line** — "Vẽ biểu đồ số người dùng hoạt động hàng ngày trong 14 ngày gần nhất dưới dạng biểu đồ đường."
- **Area** — "Hiển thị mức sử dụng bộ nhớ và CPU trong 24 giờ gần nhất dưới dạng biểu đồ vùng với hai chuỗi. Sử dụng dữ liệu ví dụ."
- **Pie** — "Phân tách trạng thái thực thi (success, error, cancelled) dưới dạng biểu đồ tròn."
- **Table** — "Hiển thị top 10 workflow theo số lần thực thi dưới dạng bảng cuộn được với các cột name và runs. Sử dụng dữ liệu ví dụ."
- **Numeric** — "Hiển thị tổng số lần thực thi workflow hôm nay dưới dạng một KPI duy nhất với đơn vị 'runs'. Sử dụng dữ liệu ví dụ."
- **Gauge** — "Hiển thị mức sử dụng CPU hiện tại dưới dạng gauge từ 0 đến 100 phần trăm."
- **Scatter** — "Vẽ biểu đồ độ trễ yêu cầu so với kích thước payload dưới dạng biểu đồ phân tán với dữ liệu ví dụ."
- **Proportion** — "Hiển thị các ngôn ngữ tôi dùng nhiều nhất dưới dạng thanh tỷ lệ: Kotlin 49.64%, JavaScript 23.73%, TypeScript 11.64%, Java 8.92%, Python 6.06%. Sử dụng dữ liệu ví dụ."
- **Bar gauge** — "Hiển thị dung lượng đĩa trống theo từng volume (sda1 đến sda7) dưới dạng bar gauge theo GB. Sử dụng dữ liệu ví dụ."
- **HTML**: "Thêm một thẻ HTML có nền gradient hiển thị mức sẵn sàng phát hành 86% với thanh tiến trình và 12 trên 14 bước kiểm tra đã vượt qua. Sử dụng dữ liệu ví dụ."
- **Text** — "Thêm một widget văn bản với danh sách kiểm tra markdown (một mục đã đánh dấu, hai mục chưa đánh dấu), hoặc liệt kê 5 video hướng dẫn mới nhất theo thứ tự giảm dần (5. xuống 1.) kèm liên kết YouTube — thêm số rõ ràng vào đầu mỗi dòng (`5. Title`, `4. Title`, …)."

## Liên quan

- [Tab Dashboard](../tabs/dashboard-tab.md) — xây dựng và sắp xếp widget
- [Node đầu ra](output-node.md) — node kết thúc cho các workflow thông thường
