# Heym

Node **Heym** đọc workflow, lịch sử thực thi và [bảng kanban](../tabs/board-tab.md), đồng thời gửi tin nhắn tới [Heym Chat](../tabs/chat-tab.md). Dùng node này để xây dựng bản kiểm kê instance, bản tóm tắt thực thi hoặc báo cáo về các thẻ trên một board, hoặc để giao một tác vụ cho trợ lý Heym từ một workflow.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 1 |
| Đầu ra | 1, hoặc 2 (OUT và QUESTION) với Send Chat Message trong khi node chờ phản hồi và lưu lịch sử chat |
| Thao tác | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credential | Không yêu cầu |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `heymOperation` | Select | Thao tác đọc cần thực hiện |
| `heymWorkflowId` | UUID | Workflow đích. Bắt buộc với `getWorkflow` và `getExecutionHistory`. Đặt thành `all` trên `getExecutionHistory` để đọc mọi workflow bạn có thể truy cập. Hỗ trợ biểu thức. |
| `heymLimit` | String | Số hàng tối đa trả về. **Để trống hoặc nhập `0` để trả về tất cả** — đó là giá trị mặc định. Hỗ trợ biểu thức. |
| `heymStatus` | String | Bộ lọc trạng thái tùy chọn cho `getExecutionHistory`. Hỗ trợ biểu thức. |
| `heymSinceDays` | String | Khoảng thời gian tra cứu ngược tùy chọn tính theo ngày cho `getExecutionHistory`. Hỗ trợ biểu thức. |
| `heymBoardId` | UUID | **Board ID** cho `getBoard`. Dùng UUID của board từ URL tab Board. |
| `heymBoardColumnId` | UUID | **Column ID** cho `getBoardColumn`. Dùng UUID của cột từ `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** cho `getBoardCardId`. Dùng UUID của thẻ từ `getBoardColumn` hoặc đoạn cuối của URL thẻ. |
| `heymChatMessage` | String | **Message** cho `sendChatMessage`. Bắt buộc, tối đa 20.000 ký tự. Hỗ trợ biểu thức. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Tắt theo mặc định. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Tắt theo mặc định. Không thể bật cùng lúc với **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** cần tiếp tục. Hiển thị khi **Continue a conversation** được bật. Hỗ trợ biểu thức. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Tắt theo mặc định. |

Bộ chọn workflow là một dropdown có thể tìm kiếm, liệt kê mọi workflow bạn có thể truy cập. Với Get Execution History, mục đầu tiên của nó là **All workflows**.

Dùng bộ chọn có thể tìm kiếm để chọn một board có thể truy cập theo tên. Với một cột hoặc thẻ, hãy chọn board của nó trước, rồi chọn cột theo tên hoặc thẻ theo tiêu đề. Lựa chọn sẽ điền vào trường ID tương ứng. Bạn cũng có thể gõ UUID hoặc biểu thức trực tiếp vào trường đó. Khi Heym được kết nối như một tool của Agent, hãy dùng biểu tượng Agent bên cạnh ID để agent cung cấp giá trị đó lúc runtime.

## Phạm vi truy cập

Kết quả được giới hạn theo **người dùng mà lượt chạy thuộc về**, cùng người dùng mà credential và biến toàn cục của lượt chạy phân giải theo:

- **Có người chạy workflow.** Một lượt chạy được bắt đầu từ canvas, API, execution token, Chat hoặc MCP sẽ đọc với quyền truy cập của người đã bắt đầu nó. Cộng tác viên chạy một workflow được chia sẻ sẽ thấy các workflow họ có thể tự mở, không phải của chủ sở hữu.
- **Không ai chạy nó.** Các lượt chạy do Cron, portal, sự kiện nền tảng, webhook ẩn danh và các trigger khác thuộc về **chủ sở hữu workflow**, vì vậy node đọc với quyền truy cập của chủ sở hữu.

Với người dùng đó, tập hợp hiển thị bao gồm:

- workflow họ sở hữu,
- workflow được chia sẻ trực tiếp với họ,
- workflow được chia sẻ với một team mà họ là thành viên,
- mọi workflow trên instance khi họ là [quản trị viên instance](../tabs/workflows-tab.md#instance-administration).

Cùng một workflow do đó có thể trả về kết quả khác nhau tùy vào người chạy nó. Một báo cáo theo lịch được xây dựng trên node này trả về góc nhìn của chủ sở hữu trong mọi lượt chạy Cron, trong khi đồng đội thử nghiệm nó từ editor sẽ thấy góc nhìn của chính họ.

> **Quyền Write vươn tới các lượt chạy được trigger.** Bất kỳ ai có **Write** trên một workflow đều có thể đặt một Cron hoặc trigger khác ở phía trước một node Heym. Lượt chạy đó thuộc về chủ sở hữu, nên nó đọc với quyền truy cập của chủ sở hữu, và output của nó nằm trong lịch sử thực thi của workflow, nơi các cộng tác viên có thể mở. Hãy cấp **Read** cho những người không nên truy cập những gì bạn có thể, xem [Chia sẻ Workflow](../reference/workflow-organization.md#sharing-workflows). Để giữ dữ liệu thực thi của một workflow khỏi mọi node Heym, hãy bật [Mã hóa lịch sử thực thi](../reference/run-history-encryption.md): các lượt chạy được mã hóa vẫn được đếm nhưng không bao giờ được liệt kê. Hãy giữ bí mật trong credential thay vì dán chúng vào các trường của node, vì **Get Workflow** trả về cấu hình node đúng như khi được lưu.

Một workflow bạn không thể truy cập và một workflow không tồn tại sẽ tạo ra cùng một thông báo lỗi, nên không thể dùng node này để dò tìm workflow id.

Các thao tác board sử dụng quyền của board. Người dùng của lượt chạy có thể đọc các board họ sở hữu hoặc được chia sẻ trực tiếp với họ hay qua một team. Cột và thẻ thừa hưởng quyền truy cập từ board cha.

**Send Chat Message** tuân theo cùng quy tắc: tin nhắn đi tới Chat của người đã chạy workflow, và tới Chat của chủ sở hữu workflow trong một lượt chạy do Cron, portal, sự kiện hoặc trigger khác. Cộng tác viên chạy một workflow được chia sẻ sẽ ghi vào Chat của chính họ bằng model mặc định của họ, không bao giờ vào của chủ sở hữu. Vì cộng tác viên có quyền **Write** có thể đặt một trigger ở phía trước node, họ có thể khiến Chat của chủ sở hữu hành động, kể cả việc xây dựng workflow, giống như cách các lượt chạy được trigger dùng credential của chủ sở hữu. Hãy chia sẻ **Read** cho những người không nên.

## Các thao tác

### List Workflows

Trả về mọi workflow mà người dùng của lượt chạy có thể truy cập, sắp xếp theo lần cập nhật gần nhất trước.

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.workflows` | Mảng các bản tóm tắt workflow |
| `$nodeLabel.workflows[0].id` | UUID của workflow |
| `$nodeLabel.workflows[0].name` | Tên workflow |
| `$nodeLabel.workflows[0].description` | Mô tả, hoặc `null` |
| `$nodeLabel.workflows[0].active` | Workflow có đang hoạt động hay không |
| `$nodeLabel.workflows[0].folder_id` | UUID của thư mục, hoặc `null` |
| `$nodeLabel.workflows[0].updated_at` | Dấu thời gian ISO của lần lưu cuối cùng |
| `$nodeLabel.workflows[0].node_count` | Số lượng node mà workflow chứa |
| `$nodeLabel.total` | Tổng số lượng có thể truy cập **trước khi** áp dụng giới hạn |

`total` được cố ý tính là số lượng không giới hạn, nên `$inventory.total` vẫn báo cáo kích thước thực khi bạn giới hạn số hàng trả về. Xóa **Limit**, hoặc đặt thành `0`, sẽ trả về mọi workflow — đây là giá trị mặc định.

### Get Workflow

Trả về danh tính và cấu trúc của một workflow.

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Danh tính workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadata của workflow |
| `$nodeLabel.node_count` | Số lượng node |
| `$nodeLabel.nodes` | Mảng `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Mảng `{ id, source, target, sourceHandle, targetHandle }` |

`data` là **cấu hình đầy đủ của node** — mọi trường đúng như khi được lưu. Đó là điều khiến việc kiểm toán trở nên khả thi: bạn không thể quét một workflow để tìm API key mà ai đó đã dán vào một trường nếu node từ chối hiển thị trường đó.

Điều này không cấp thêm quyền truy cập nào mà người dùng của lượt chạy chưa có. Node được giới hạn theo các workflow mà người dùng đó vốn có thể mở trong editor (chủ sở hữu, trên một lượt chạy được trigger), và các bí mật credential đã lưu vẫn không xuất hiện ở đây: dữ liệu node chỉ chứa **id** của credential, còn bản thân các bí mật được lưu mã hóa trong bảng credentials.

### Quét tìm bí mật bị hardcode

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Cung cấp cho agent `$detail.nodes` và yêu cầu nó đánh dấu bất kỳ giá trị `data` nào trông giống như key hoặc token đang hoạt động. Những trường đáng chú ý là các trường văn bản tự do — `curl` trên các node HTTP, `userMessage` và `systemInstruction` trên các node LLM và Agent, và phần thân của Python tool — bởi vì một credential id là một UUID vô hại, nhưng một chuỗi `sk-…` bị dán vào thì không.

### Lấy Lịch Sử Thực Thi

Trả về các mục lịch sử thực thi cho một workflow, hoặc cho mọi workflow bạn có thể truy cập khi bạn chọn **All workflows**, mới nhất trước.

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.executions` | Mảng các mục lịch sử |
| `$nodeLabel.executions[0].id` | UUID thực thi |
| `$nodeLabel.executions[0].status` | `success`, `error`, v.v. |
| `$nodeLabel.executions[0].started_at` | Dấu thời gian ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Thời lượng thực tế |
| `$nodeLabel.executions[0].trigger_source` | Yếu tố khởi động lần chạy, ví dụ `cron` hoặc `heym_event` |
| `$nodeLabel.executions[0].recovered` | Liệu lần chạy có được khôi phục sau sự cố hay không |
| `$nodeLabel.executions[0].inputs` | Những gì lần chạy nhận được - payload trigger hoặc đầu vào của bên gọi |
| `$nodeLabel.executions[0].outputs` | Đầu ra của workflow cho lần chạy đó |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow mà lịch sử thuộc về, hoặc `null` với **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Với **All workflows**, workflow mà mỗi lần chạy thuộc về |
| `$nodeLabel.total` | Tổng số thực thi khớp **trước** giới hạn |
| `$nodeLabel.by_status` | Số lượng theo trạng thái, ví dụ `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Bắt đầu cửa sổ, hoặc `null` cho toàn bộ lịch sử |
| `$nodeLabel.encrypted_skipped` | Các lượt chạy bị loại khỏi `executions` vì workflow của chúng [mã hóa lịch sử thực thi](../reference/run-history-encryption.md) |

Các mục mang cả `inputs` và `outputs` - những gì lần chạy nhận được và những gì nó trả lời - nhưng không bao giờ có `node_results`: dấu vết từng node là cột lớn nhất trong bảng và sẽ lấn át mọi thứ phía sau. Truy xuất một thực thi đơn lẻ qua API khi bạn cần dấu vết đầy đủ.

`total` và `by_status` luôn mô tả **toàn bộ** lịch sử khớp, ngay cả khi **Limit** giới hạn các mục được trả về — vì vậy bạn có thể lấy năm lần chạy gần nhất và vẫn báo cáo số lần thất bại chính xác.

Để trống **Since (days)** để bao quát mọi thứ, để trống **Status filter** để bao gồm mọi trạng thái, và để trống **Limit** hoặc `0` để trả về mọi mục.

**All workflows** bao quát cùng tập hợp như [List Workflows](#list-workflows), và `total` cùng `by_status` khi đó đếm các lần chạy trên toàn bộ tập hợp đó. Nó trả lời các câu hỏi toàn instance trong một node duy nhất, chẳng hạn có bao nhiêu lần chạy thất bại trong ngày qua, mà không cần lặp qua danh sách workflow trước.

### Đọc board

| Thao tác | Kết quả |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` và `columns` của board theo thứ tự board. Mỗi cột có `id`, `board_id`, `name`, `position` và `color`. |
| **Get Board Column** (`getBoardColumn`) | Các trường của cột, `ai_instructions` và `cards` theo thứ tự cột. Mỗi thẻ có `id`, `board_id`, `column_id`, `title`, `position`, `run_status` và `path`. Một cột trống trả về `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Các trường của thẻ cùng `content`, `card_metadata`, `created_at` và `updated_at`. Đối tượng `fields` chứa `assignee_user_id`, `priority`, `due_date` và `labels`. |

Ví dụ: đặt **Board ID** thành `$input.board_id` trên một node có nhãn `board`. Trên node Heym tiếp theo, có nhãn `column`, đặt **Column ID** thành `$board.columns[0].id`. Nếu cột có thẻ, truyền `$column.cards[0].id` cho **Get Board Card by ID**. Dùng `path` được trả về cùng địa chỉ Heym của bạn để liên kết trực tiếp tới thẻ.

Dùng `$board.columns[0].name` cho tên cột và `$column.cards[0].title` cho tên hiển thị của thẻ.

### Send Chat Message

Gửi một tin nhắn tới [Heym Chat](../tabs/chat-tab.md), cùng một trợ lý như tab Chat, MCP `heym_chat` và A2A. Trợ lý có thể trả lời, sử dụng các tool của nó, chạy workflow và xây dựng: lưu, kiểm thử và hoàn thiện workflow, cũng như tạo skill. Lượt hội thoại sử dụng **Chat default model** của người dùng mà lượt chạy thuộc về, vì vậy node không có trường model hay credential. Hãy chọn model đó trong tab Chat; nếu không có, node sẽ thất bại và báo rõ.

| Switch | Tắt (mặc định) | Bật |
|--------|---------------|----|
| **Don't save chat history** | Lượt hội thoại được lưu thành một cuộc hội thoại trong tab Chat, hiển thị với biểu tượng workflow | Lượt hội thoại chạy trong một cuộc hội thoại tạm thời không bao giờ được liệt kê và bị xóa khi lượt kết thúc |
| **Continue a conversation** | Một cuộc hội thoại mới bắt đầu | Tin nhắn được ghi vào cuộc hội thoại trong **Conversation ID** |
| **Don't wait for the reply** | Node chờ phản hồi | Node trở về ngay khi tin nhắn được chấp nhận; lượt hội thoại hoàn tất trong nền |

**Don't save chat history** và **Continue a conversation** không thể cùng bật: một cuộc hội thoại được tiếp tục thì sẽ được lưu.

Với **Continue a conversation**, một cuộc hội thoại đã bị xóa, không tồn tại hoặc thuộc về người khác sẽ khiến node thất bại với `Conversation not found or not accessible`. Node không bao giờ bắt đầu một cuộc hội thoại mới thay thế. Một cuộc hội thoại vẫn đang chạy cũng khiến node thất bại. Với **Don't wait for the reply**, các kiểm tra này vẫn diễn ra trước khi node trở về.

**Output.** Trong khi node chờ phản hồi và lưu lịch sử chat, nó có hai output:

| Lượt kết thúc bằng | Output | `status` |
|--------------------|--------|----------|
| Một phản hồi | OUT | `completed` |
| Stop trong tab Chat khi node đang chờ | OUT | `canceled` |
| Một câu hỏi làm rõ | QUESTION | `input_required` |
| Một biểu mẫu credential cần điền | QUESTION | `auth_required` |

Output QUESTION không tạm dừng lượt chạy. Hãy kết nối nó với một node hỏi người, ví dụ Slack hoặc email, và trả lời trong một lượt chạy sau bằng **Continue a conversation** cùng `conversation_id` đó.

Với **Don't wait for the reply**, phản hồi không bao giờ đến node, và với **Don't save chat history**, cuộc hội thoại bị xóa, nên một câu hỏi không thể được trả lời sau đó. Trong cả hai trường hợp, node chỉ có OUT: nó kích hoạt với `status: "started"` mà không chờ, và với mọi `status`, kể cả `input_required`, mà không có lịch sử. Bật một trong hai switch sẽ xóa các edge rời khỏi QUESTION.

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.conversation_id` | Cuộc hội thoại mà tin nhắn đã đi tới, hoặc `null` khi không có lịch sử |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` hoặc `started` |
| `$nodeLabel.reply` | Phản hồi của trợ lý |
| `$nodeLabel.questions` | Trên QUESTION, các câu hỏi làm rõ đã đặt, mỗi câu có `id`, `text` (bản thân câu hỏi) và `type`, cùng `options` khi nó đưa ra lựa chọn; `[]` nếu không có |
| `$nodeLabel.tool_names` | Các tool mà lượt hội thoại đã dùng |
| `$nodeLabel.verified` | `true` khi lượt hội thoại đã lưu một workflow mà lần chạy kiểm thử mới nhất của nó đã vượt qua |
| `$nodeLabel.workflow_links` | `{ name, url }` cho mỗi workflow mà lượt hội thoại đã lưu |
| `$nodeLabel.eval_suite_links` | `{ name, url }` cho mỗi eval suite mà lượt hội thoại đã lưu |
| `$nodeLabel.credential_form_urls` | Các biểu mẫu credential cần mở trong Heym, trên `auth_required` |

Không chờ đợi, output chỉ gồm `conversation_id` và `status: "started"`.

**Dừng và timeout.** Dừng lượt chạy, hoặc chạm timeout của workflow, trong khi node đang chờ cũng dừng lượt hội thoại. Một lượt bắt đầu với **Don't wait for the reply** vẫn tiếp tục chạy sau khi workflow kết thúc. Với lịch sử chat được lưu, hãy dừng nó từ tab Chat, nơi cuộc hội thoại của nó xuất hiện. Nếu **Don't save chat history** cũng được bật, cuộc hội thoại không bao giờ được liệt kê, nên lượt hội thoại chạy đến khi kết thúc.

**Loop.** Một lượt hội thoại có thể chạy một workflow mà lại gửi tin nhắn chat. Mỗi bước nhảy như vậy, và mỗi lần gọi sub-workflow, đều tính vào giới hạn 5; tin nhắn tiếp theo sẽ thất bại với `Max Heym Chat call depth exceeded`.

**Cluster.** Một workflow có thao tác này chạy trên instance chính.

## Workflow Ví Dụ

**Bản tóm tắt instance hàng ngày**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` được gán nhãn `inventory`
- **Loop** qua `$inventory.workflows`
- **Heym** `getExecutionHistory` với `heymWorkflowId` được đặt thành `id` của mục trong loop, `heymSinceDays` là `1`, và `heymLimit` là `5`
- **LLM** chuyển các lần chạy đã thu thập và số lượng trạng thái thành bản tóm tắt dễ đọc

## Ghi Chú

- Không cần credential; node đọc cùng cơ sở dữ liệu mà Heym đang chạy. Send Chat Message sử dụng model mặc định của Chat của người dùng của lượt chạy.
- **Limit** là cùng một trường cho cả hai thao tác liệt kê, và nó có cùng ý nghĩa trong cả hai: để trống hoặc `0` trả về mọi thứ.
- Node nhận đầu vào bình thường và có thể được gắn vào node Agent như một công cụ, để agent có thể trả lời câu hỏi về instance Heym của bạn — hoặc kiểm toán nó.
- Payload của `getWorkflow` tăng theo workflow: các prompt dài và phần thân công cụ Python đều di chuyển bên trong `data`.
- Kết hợp nó với [Heym Trigger](./heym-trigger-node.md) để phản ứng với các thay đổi workflow ngay khi chúng xảy ra thay vì thăm dò theo lịch.

## Liên Quan

- [Heym Trigger](./heym-trigger-node.md) – Khởi động workflow từ các sự kiện nền tảng
- [Execute](./execute-node.md) – Chạy một workflow khác thay vì mô tả nó
- [Loop](./loop-node.md) – Lặp qua danh sách workflow được trả về
