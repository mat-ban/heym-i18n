# IMAP Trigger

Node **IMAP Trigger** thăm dò hộp thư đến theo một khoảng thời gian cố định và khởi chạy workflow một lần cho mỗi thư mới được phát hiện. Đây là một node trigger không có đầu vào, được thiết kế cho tự động hóa email đến như phân loại hỗ trợ, giám sát hộp thư dùng chung và hộp thư phê duyệt.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 0 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực `imap` chứa server, login, mailbox và cài đặt SSL |
| `pollIntervalMinutes` | Integer | Tần suất Heym kiểm tra hộp thư để tìm email mới |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Lưu mọi tệp đính kèm vào Heym Drive của chủ sở hữu workflow trong quá trình chạy. Mặc định tắt |

## Hướng dẫn thiết lập

### 1. Tạo thông tin xác thực `imap`

1. Đi tới **Settings → Credentials → New Credential**
2. Chọn loại **IMAP Email Inbox**
3. Nhập:
   - **IMAP Host** (ví dụ `imap.gmail.com`)
   - **IMAP Port** (`993` cho SSL/TLS trên hầu hết nhà cung cấp)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** tùy chọn (mặc định: `INBOX`)
4. Giữ **Use SSL / TLS** được bật trừ khi máy chủ thư của bạn yêu cầu rõ ràng IMAP không dùng SSL
5. Lưu thông tin xác thực

### 2. Thêm node vào workflow của bạn

1. Kéo **IMAP Trigger** vào canvas
2. Chọn node để mở bảng Properties
3. Chọn thông tin xác thực `imap` của bạn
4. Đặt **Poll Interval (Minutes)** với giá trị số nguyên như `1`, `5` hoặc `15`
5. Bật **Download attachments to Drive** khi một node phía sau cần chính các tệp đính kèm, không chỉ tên của chúng

## Ngữ nghĩa trigger

- Lần thăm dò đầu tiên thiết lập đường cơ sở cho nội dung hộp thư hiện tại và **không** phát lại email cũ hơn.
- Các lần thăm dò sau đó kích hoạt một lần cho mỗi thư có IMAP UID mới hơn con trỏ đã lưu.
- Nếu `UIDVALIDITY` của hộp thư thay đổi, Heym đặt lại con trỏ và thiết lập lại đường cơ sở để tránh xử lý trùng lặp.
- Trỏ trigger đến một hộp thư khác (credential, host, username hoặc folder) sẽ thiết lập baseline mới để các email hiện có trong hộp thư đó không được chạy.
- Mỗi email mới khởi chạy một lần thực thi workflow riêng biệt với `trigger_source = "imap"`.

## Trường đầu ra

Sau khi node kích hoạt, các node hạ nguồn có thể truy cập:

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.email` | Payload email đã phân tích đầy đủ |
| `$nodeLabel.email.subject` | Tiêu đề đã giải mã |
| `$nodeLabel.email.from` | Header `From` thô |
| `$nodeLabel.email.fromAddresses` | Danh sách người gửi đã phân tích |
| `$nodeLabel.email.toAddresses` | Danh sách người nhận đã phân tích |
| `$nodeLabel.email.ccAddresses` | Danh sách CC đã phân tích |
| `$nodeLabel.email.replyToAddresses` | Danh sách reply-to đã phân tích |
| `$nodeLabel.email.text` | Nội dung văn bản thuần |
| `$nodeLabel.email.html` | Nội dung HTML |
| `$nodeLabel.email.attachments` | Mảng metadata tệp đính kèm (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Đối tượng header đã giải mã |
| `$nodeLabel.email.uid` | IMAP UID để khử trùng lặp hoặc ghi log |
| `$nodeLabel.attachments` | Một mục cho mỗi tệp đính kèm, theo thứ tự email (xem bên dưới) |
| `$nodeLabel.file_ids` | ID tệp Drive của các tệp đính kèm đã lưu; `[]` khi công tắc tắt |
| `$nodeLabel.triggered_at` | Dấu thời gian ISO cho lần thực thi workflow |

## Tệp đính kèm trong Heym Drive

Khi bật **Download attachments to Drive**, mỗi tệp đính kèm được lưu vào [Drive](../tabs/drive-tab.md) của chủ sở hữu workflow, với IMAP Trigger là nguồn. Mỗi mục trong `$nodeLabel.attachments` có:

| Trường | Mô tả |
|-------|-------------|
| `id` | ID tệp Drive, hoặc `null` khi tệp không được lưu |
| `filename` | Tên tệp của tệp đính kèm |
| `content_type` | Loại MIME, ví dụ `application/pdf` |
| `size_bytes` | Kích thước tính bằng byte |
| `download_url` | Liên kết tải xuống từ Drive, hoặc `null` khi tệp không được lưu |
| `skipped_reason` | `null` với tệp đã lưu, ngược lại là `too_large`, `too_many` hoặc `unavailable` |

`$nodeLabel.file_ids` có cùng dạng với `file_ids` của node Slack. Đặt chúng vào tin nhắn người dùng của node [Agent](./agent-node.md) và agent sẽ mở tệp bằng phân tích tệp, hoặc chuyển chúng cho node [Converter](./converter-node.md) hoặc [Drive](./drive-node.md).

Khi công tắc tắt, `$nodeLabel.attachments` chứa cùng siêu dữ liệu như `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), vì vậy các biểu thức đọc `attachments` hoạt động ở cả hai chế độ. `email.attachments` không bao giờ thay đổi.

**Giới hạn:**

- Tệp đính kèm lớn hơn giới hạn kích thước tệp của Drive bị bỏ qua với `too_large`; các tệp còn lại vẫn được lưu.
- Lưu tối đa 10 tệp đính kèm mỗi email. Phần còn lại được liệt kê với `too_many`.
- Heym lấy lại email khi quá trình chạy bắt đầu. Nếu email đã bị xóa hoặc di chuyển, hoặc hộp thư đã được xây dựng lại (`UIDVALIDITY` thay đổi), không có gì được lưu và mỗi mục là `unavailable`. Quá trình chạy tiếp tục với nội dung văn bản của email.
- Lỗi lưu trữ, chẳng hạn đĩa đầy, khiến bước bị lỗi và không để lại tệp dở dang.
- Email vẫn ở trạng thái chưa đọc: Heym chỉ mở hộp thư để đọc.
- Các lần chạy này vẫn ở [phiên bản chính](../reference/cluster.md), nơi lưu các tệp Drive.

## Workflow ví dụ

**Email hỗ trợ đến → tóm tắt → định tuyến**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Nhãn **IMAP Trigger**: `supportInbox`
- Tin nhắn người dùng **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Hộp thư hóa đơn → đọc PDF → ghi lại**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Nhãn **IMAP Trigger**: `invoiceInbox`, bật **Download attachments to Drive**
- Tin nhắn người dùng **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** chèn một hàng cho mỗi hóa đơn

## Lưu ý

- Nhiều nhà cung cấp yêu cầu **mật khẩu ứng dụng** cho quyền truy cập IMAP thay vì mật khẩu của tài khoản chính.
- Nội dung tệp đính kèm không bao giờ đi vào đầu vào của workflow hay lịch sử chạy; chỉ có siêu dữ liệu. Bật **Download attachments to Drive** để làm việc với chính các tệp.
- Hình ảnh nội tuyến có tên tệp, như logo chữ ký, được tính là tệp đính kèm.
- Dùng [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) hoặc [DataTable](./datatable-node.md) ở phía sau để định tuyến hoặc ghi lại email mới.

## Liên quan

- [Triggers](../reference/triggers.md) – Tổng quan về tất cả các điểm vào của workflow
- [Third-Party Integrations](../reference/integrations.md) – Thiết lập thông tin xác thực IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Thêm và quản lý thông tin xác thực `imap`
- [Send Email](./send-email-node.md) – Trả lời hoặc chuyển tiếp thư đến
