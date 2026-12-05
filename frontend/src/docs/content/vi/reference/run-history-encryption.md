# Mã hóa lịch sử thực thi

Mã hóa lịch sử thực thi giữ đầu vào, đầu ra và kết quả node của các lần chạy workflow được mã hóa khi lưu trữ. Mặc định không ai nhìn thấy chúng, kể cả chủ sở hữu workflow và quản trị viên instance. Khi ai đó cần một lần chạy, họ mở khóa nó trong [Lịch sử thực thi](./execution-history.md), server giải mã nó cho đúng yêu cầu đó, và lần mở khóa được ghi vào [nhật ký kiểm toán](./audit.md).

## Khi nào nên dùng

Dùng cho các workflow production mà các lần chạy mang dữ liệu mọi người không nên duyệt: dữ liệu cá nhân từ biểu mẫu, chat và hộp thư, các bước HR và tính lương, hồ sơ bệnh nhân hoặc khách hàng, chi tiết thanh toán. Workflow tiếp tục chạy và tiếp tục lưu lịch sử; chỉ nội dung bị niêm phong, và việc mở nó là một quyết định được ghi lại thay vì một cú nhấp mà ai cũng có thể thực hiện.

Báo cáo [Phân tích Workflow](./workflow-analysis.md) gợi ý bật tính năng này khi một workflow có vẻ xử lý dữ liệu cá nhân hoặc được chia sẻ với người khác.

## Bật tính năng

Mở workflow, bỏ chọn tất cả node và bật **Encrypt run history** trong panel **Properties** cấp workflow. Chỉ chủ sở hữu workflow có thể thay đổi; cộng tác viên thấy trạng thái của nó. Mỗi thay đổi được kiểm toán dưới dạng `workflow.run_history_encryption` với `enabled=true` hoặc `enabled=false`.

Cài đặt áp dụng từ thời điểm đó:

- Các lần chạy được ghi khi tính năng bật sẽ được mã hóa, bất kể điều gì khởi chạy chúng: webhook, trigger, cron, MCP, Portal, board, widget dashboard và các lần chạy thử trong trình chỉnh sửa trên canvas.
- Các lần chạy sub-workflow do một lần chạy được mã hóa khởi chạy cũng được mã hóa.
- Tắt tính năng không giải mã bất cứ thứ gì. Các lần chạy được ghi khi tính năng bật vẫn được mã hóa.

## Nội dung được lưu trữ

| Phần của lần chạy | Lưu dưới dạng |
|-----------------|-----------|
| Đầu vào, đầu ra | Được mã hóa |
| Đầu ra node, lỗi, lệnh gọi công cụ, chi tiết xem xét | Được mã hóa |
| Những node nào đã chạy, trạng thái và thời lượng của chúng | Không mã hóa, để timeline, phân tích và cảnh báo tiếp tục hoạt động |
| Trạng thái, thời gian bắt đầu, thời lượng, trigger, instance | Không mã hóa, như với mọi lần chạy |

Khi một lần chạy vẫn đang diễn ra, dòng registry mà các instance khác đọc nó giữ đầu vào và kết quả node của nó được niêm phong theo cùng cách.

Một lần chạy chờ trong [hàng đợi đồng thời](./webhooks.md#concurrency-limit-and-queued-runs) hoặc đi qua [Phân phối tải](./cluster.md) cũng để lại một dòng hàng đợi. Đầu vào của nó và phần đầu ra trong kết quả được niêm phong bằng cùng khóa, và instance chạy nó giải mã chúng trong bộ nhớ.

Cài đặt bao gồm lịch sử thực thi. Các lệnh gọi LLM và Agent cũng được ghi lại dưới dạng [Traces](../tabs/traces-tab.md), được lưu tách biệt với lịch sử thực thi.

Mã hóa là AES-256-GCM. Mỗi lần chạy được niêm phong bằng một khóa thuộc chủ sở hữu workflow và được dẫn xuất từ một secret ngẫu nhiên được giữ cho người dùng đó. Secret được bọc bằng `ENCRYPTION_KEY` của server, không bao giờ được API nào trả về, và được mã hóa lại bởi [xoay vòng khóa](./security.md#rotating-the-key) giống như thông tin xác thực. Mỗi ciphertext được gắn với lần chạy của riêng nó, nên không thể sao chép sang lần chạy khác.

## Mở khóa một lần chạy

Các lần chạy được mã hóa hiển thị biểu tượng ổ khóa trong cả hai hộp thoại lịch sử. Chọn một lần chạy sẽ hiển thị **Encrypted run** thay cho dữ liệu của nó.

1. Nhấp **Unlock**.
2. Xác nhận trong hộp thoại. Hộp thoại cho biết tài khoản, workflow, lần chạy và thời gian của bạn sẽ được ghi vào nhật ký kiểm toán.
3. Lần chạy mở ra với đầu vào, đầu ra và kết quả node của nó trong phần còn lại của phiên.

Các hộp thoại lịch sử không bao giờ nhận dữ liệu của lần chạy được mã hóa cho đến khi nó được mở khóa, nên dữ liệu không truyền qua mạng trước đó. Mở khóa cần ít nhất quyền đọc workflow và được kiểm toán dưới dạng `workflow.history_unlock` cho chủ sở hữu, cộng tác viên và quản trị viên như nhau, với các trường `permission` và `owned`. Một lần mở khóa bị từ chối được kiểm toán với `outcome=denied`.

Không thể đưa một lần chạy bị khóa lên canvas, bằng **Bring to Canvas** hoặc bằng cách nhấp đúp, cho đến khi nó được mở khóa. Một liên kết thực thi đến lần chạy bị khóa sẽ hỏi **Open this encrypted run?** trước, và xác nhận chính là lần mở khóa được kiểm toán tương tự.

Tìm kiếm lịch sử chạy trên server, chỉ khớp lần chạy được mã hóa theo workflow, trạng thái và trigger của nó. Các lần chạy bạn đã mở khóa trong phiên này cũng được khớp theo nội dung, trong trình duyệt của bạn, trong cả hai hộp thoại lịch sử.

## Theo dõi một lần chạy đang diễn ra

Khi canvas gắn vào một lần chạy của workflow như vậy đang diễn ra hoặc đang chờ [xem xét](./human-in-the-loop.md), thông qua **Open live**, một liên kết thực thi hoặc theo dõi ai đó, trước tiên nó hỏi **Watch this encrypted run?** (hoặc **Open this encrypted run?** với lần chạy đang tạm dừng). Một lần chạy bạn bắt đầu trong trình chỉnh sửa mà tạm dừng để xem xét cũng hỏi trước khi canvas tiếp tục theo dõi. Không có gì được truyền phát cho đến khi bạn xác nhận. Xác nhận được kiểm toán dưới dạng `workflow.live_run_unlock`, và lần chạy sau đó truyền phát với đầu vào và kết quả node, bao gồm kết quả cuối cùng. Người đã bắt đầu lần chạy trong trình chỉnh sửa theo dõi nó trực tiếp.

[Heym Work](./heym-work.md) hiển thị các lần chạy được mã hóa theo cùng cách trong **Activity** và Quick Drawer, và mở khóa chúng qua cùng bước được kiểm toán.

## Nội dung nào bỏ qua lần chạy được mã hóa

Mọi thứ khác đọc nội dung lần chạy đều loại trừ các lần chạy được mã hóa và cho biết đã loại trừ bao nhiêu:

| Trình đọc | Hành vi |
|--------|----------|
| Chat `get_workflow_run_history` (cũng `heym_chat` qua MCP) | Liệt kê các lần chạy không có lần chạy được mã hóa, thêm `encrypted_runs_skipped`; từ chối chi tiết của lần chạy được mã hóa |
| Chat `get_recent_executions` | Loại trừ các lần chạy được mã hóa, thêm `encrypted_runs_skipped` |
| [Node Heym](../nodes/heym-node.md) **Get Execution History** | Loại trừ các lần chạy được mã hóa khỏi `executions`, thêm `encrypted_skipped` |
| URL trạng thái lần chạy và MCP `heym_execution_status` | Chỉ trả đầu ra cho bên gọi đã khởi chạy lần chạy, với `status_token` (MCP: `run_token`) mà phản hồi trong hàng đợi của nó trả về; mọi người khác nhận trạng thái với `encrypted: true` và không có đầu ra |
| Đầu vào mẫu của [Evals](../tabs/evals-tab.md) | Dùng lần chạy mới nhất không được mã hóa |
| Tìm kiếm lịch sử | Khớp tên workflow, trạng thái và trigger của lần chạy được mã hóa, không bao giờ khớp nội dung |

Số lượng và thời lượng vẫn bao gồm các lần chạy được mã hóa, nên [Tab Analytics](../tabs/analytics-tab.md), [Tab Alerts](../tabs/alerts-tab.md) và phân tích trạng thái không thay đổi. Công việc tiếp tục một lần chạy đang tạm dừng, như tiếp tục [Human-in-the-Loop](./human-in-the-loop.md) hoặc chuỗi [Board](../tabs/board-tab.md), giải mã trên server để tiếp tục và không bao giờ hiển thị dữ liệu.

## Liên quan

- [Lịch sử thực thi](./execution-history.md)
- [Nhật ký kiểm toán](./audit.md)
- [Bảo mật](./security.md)
- [Phân tích Workflow](./workflow-analysis.md)
