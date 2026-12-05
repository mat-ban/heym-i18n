# Gmail Trigger

Node **Gmail Trigger** theo dõi hộp thư Gmail hoặc Google Workspace qua Gmail API và khởi chạy workflow một lần cho mỗi email mới. Node thực hiện mọi việc mà [IMAP Trigger](./imap-trigger-node.md) làm, với cùng đầu ra `email`, và bổ sung những thứ chỉ Gmail có: các tab hộp thư đến (Chính, Quảng cáo và các tab còn lại), nhãn, bí danh, và một hành động Heym thực hiện trên email sau khi lần chạy của nó bắt đầu, chẳng hạn như đánh dấu là đã đọc.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 0 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Tần suất Heym kiểm tra hộp thư. Tối thiểu và mặc định là `1` |
| `gmailMailbox` | String | Thư nào bắt đầu một lần chạy. Xem [Hộp thư](#mailboxes). Mặc định là `inbox` |
| `gmailLabelId` | String | Id nhãn Gmail khi `gmailMailbox` là `label`. `gmailLabelName` giữ tên hiển thị của nhãn |
| `gmailAliases` | String[] | Chỉ email được gửi hoặc chuyển đến một trong các địa chỉ này mới bắt đầu một lần chạy. Để trống nghĩa là mọi địa chỉ |
| `gmailAfterAction` | String | Điều Heym làm với email sau khi lần chạy của nó đã bắt đầu. Xem [Sau khi lần chạy bắt đầu](#after-the-run-starts). Mặc định là `none` |
| `gmailDownloadAttachments` | Boolean | **Tải tệp đính kèm lên Drive**. Lưu từng tệp đính kèm vào Heym Drive của chủ sở hữu workflow trong lần chạy. Tắt theo mặc định |

Các trường này chứa giá trị thuần, không phải biểu thức: trình thăm dò đọc chúng trước khi bất kỳ lần chạy nào tồn tại.

## Hướng dẫn thiết lập

### 1. Tạo thông tin xác thực `gmail`

1. Trong [Google Cloud Console](https://console.cloud.google.com), bật **Gmail API**.
2. Cấu hình màn hình đồng ý OAuth và tạo OAuth client **Ứng dụng web**. Thêm tài khoản Google của bạn làm người dùng thử nghiệm nếu ứng dụng đang ở chế độ thử nghiệm.
3. Đăng ký `https://your-heym-domain/api/credentials/gmail/oauth/callback` làm URI chuyển hướng được ủy quyền. Đối với phát triển cục bộ, dùng origin Heym của trình duyệt với cùng đường dẫn.
4. Mở **Dashboard → Credentials → Mới → Gmail (OAuth2)**, nhập tên, Client ID và Client Secret, sau đó nhấp **Kết nối** và đăng nhập bằng tài khoản Gmail cần theo dõi.
5. Cho phép Heym đọc, gửi và sắp xếp thư của bạn (`gmail.modify`). Sau đó thông tin xác thực hiển thị địa chỉ đã kết nối.

Token được mã hóa trong kho lưu trữ và tự động làm mới. `gmail.modify` cho phép Heym đọc thư, đổi nhãn và chuyển thư vào Thùng rác, đồng thời cho phép [Gửi Gmail](./gmail-send-node.md) gửi từ tài khoản. Quyền này không thể xóa thư vĩnh viễn.

### 2. Thêm node vào workflow của bạn

1. Kéo **Gmail Trigger** vào canvas và chọn thông tin xác thực `gmail` của bạn.
2. Chọn **Hộp thư**. Với **Một nhãn…**, chọn một trong các nhãn của tài khoản từ danh sách.
3. Tùy chọn liệt kê địa chỉ trong **Chỉ email được gửi đến**. Các địa chỉ của chính tài khoản (địa chỉ chính và các bí danh **Gửi thư dưới tên**) xuất hiện dưới dạng chip có thể nhấp.
4. Chọn điều xảy ra **Sau khi lần chạy bắt đầu**, và bật **Tải tệp đính kèm lên Drive** khi node phía sau cần các tệp đó.

## Hộp thư

| `gmailMailbox` | Bắt đầu một lần chạy cho |
|----------------|------------------|
| `inbox` | Mọi email trong hộp thư đến, bất kể tab nào |
| `primary` | Email hộp thư đến trong tab **Chính**, tức là không nằm trong Mạng xã hội, Quảng cáo, Cập nhật hoặc Diễn đàn |
| `social`, `promotions`, `updates`, `forums` | Email hộp thư đến trong tab đó |
| `important` | Email được Gmail đánh dấu là quan trọng |
| `starred` | Email bạn gắn dấu sao |
| `sent` | Email tài khoản gửi đi |
| `all` | Mọi email nhận được, bao gồm cả email đã lưu trữ (ví dụ thư mà bộ lọc Gmail bỏ qua hộp thư đến). Thư do chính tài khoản gửi không được tính |
| `label` | Email có nhãn đã chọn |

Một lần chạy bắt đầu khi email đến hộp thư, và cả khi email được chuyển hoặc gắn nhãn vào đó sau này: gắn dấu sao cho email sẽ bắt đầu lần chạy `starred`, và bộ lọc Gmail áp dụng nhãn sẽ bắt đầu lần chạy `label`. Email rời khỏi hộp thư rồi quay lại sẽ bắt đầu lần chạy mới, giống như thư được chuyển trở lại thư mục IMAP. Thư nháp, Thư rác và Thùng rác không bao giờ bắt đầu lần chạy.

## Bí danh

Với các địa chỉ trong **Chỉ email được gửi đến** (`gmailAliases`), email chỉ bắt đầu một lần chạy khi một trong các địa chỉ đó nằm trong số các địa chỉ `To`, `Cc`, `Delivered-To`, `X-Original-To` hoặc `X-Forwarded-To` của nó. Việc khớp bỏ qua chữ hoa/chữ thường, và với địa chỉ `gmail.com` còn bỏ qua các dấu chấm mà Gmail bỏ qua, nên `jane.doe@gmail.com` khớp với `janedoe@gmail.com`.

Dùng cho:

- bí danh **Gửi thư dưới tên** hoặc bí danh Google Workspace, như `sales@example.com`,
- địa chỉ plus như `me+invoices@gmail.com`. Địa chỉ plus chỉ khớp với chính nó: `me@gmail.com` không khớp với thư gửi đến `me+invoices@gmail.com`, và ngược lại.

## Sau khi lần chạy bắt đầu

| `gmailAfterAction` | Tác dụng trong Gmail |
|--------------------|-----------------|
| `none` | Không làm gì. Email giữ nguyên như cũ (mặc định) |
| `markRead` | Đánh dấu email là đã đọc |
| `archive` | Xóa email khỏi hộp thư đến |
| `markReadAndArchive` | Cả hai |
| `trash` | Chuyển email vào Thùng rác, nơi Gmail giữ thư trong 30 ngày |

Heym áp dụng hành động sau khi lần chạy của email đã bắt đầu, bất kể kết quả của lần chạy, kể cả khi lần chạy chờ con người xem xét hoặc chạy trên [instance](../reference/cluster.md) khác. Nếu lần chạy hoàn toàn không thể bắt đầu, email được để nguyên. Hành động bị Gmail từ chối sẽ được ghi log và email tiếp theo vẫn chạy. Heym không bao giờ xóa thư vĩnh viễn.

Trigger có hành động chuyển email ra khỏi hộp thư (lưu trữ, Thùng rác) có thể khiến một Gmail Trigger khác trên cùng hộp thư bỏ lỡ email đó nếu trigger kia thăm dò muộn hơn. Hãy cho các workflow như vậy dùng chung một trigger, hoặc dùng `markRead` thay thế.

## Ngữ nghĩa trigger

- Lần thăm dò đầu tiên ghi lại vị trí hộp thư và **không** phát lại email cũ.
- Mỗi email mới bắt đầu một lần chạy riêng biệt với `trigger_source = "gmail"`, tối đa một lần, kể cả trên các cài đặt đa worker và đa instance.
- Một lần thăm dò chạy tối đa 50 email; phần còn lại chạy ở lần thăm dò tiếp theo.
- Khi thông tin xác thực được kết nối lại với một tài khoản Google khác, hoặc Gmail không còn giữ lịch sử hộp thư từ lần thăm dò cuối (sau khoảng một tuần tắt), trigger ghi lại vị trí hộp thư mà không bắt đầu lần chạy nào.
- Tắt rồi bật lại trigger sẽ bắt đầu từ hộp thư như hiện tại.

## Trường đầu ra

Payload `email` có cùng các trường như [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), không có `uid` của IMAP, cộng thêm:

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.email.id` | Id thư Gmail |
| `$nodeLabel.email.threadId` | Id luồng Gmail |
| `$nodeLabel.email.labelIds` | Các nhãn Gmail của thư, ví dụ `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Bản xem trước ngắn của Gmail cho nội dung thư |
| `$nodeLabel.attachments` | Một mục cho mỗi tệp đính kèm, theo thứ tự trong email |
| `$nodeLabel.file_ids` | Id tệp Drive của các tệp đính kèm đã lưu; `[]` khi tùy chọn tắt |
| `$nodeLabel.triggered_at` | Dấu thời gian ISO cho lần thực thi workflow |

## Tệp đính kèm trong Heym Drive

**Tải tệp đính kèm lên Drive** hoạt động như trên [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): cùng các trường mục `attachments` và giá trị `skipped_reason`, tối đa 10 tệp đính kèm mỗi email, mỗi tệp trong giới hạn kích thước tệp của Drive. Heym tải lại email theo id Gmail của nó trong lần chạy, nên email đã bị hành động sau lần chạy chuyển vào Thùng rác vẫn có thể đọc được. Những lần chạy này ở lại trên [instance chính](../reference/cluster.md), nơi lưu trữ tệp Drive.

## Workflow ví dụ

**Hộp thư đến Chính → tóm tắt → đánh dấu đã đọc**

```
gmailTrigger → llm → slack
```

- Nhãn **Gmail Trigger** `supportGmail`, Hộp thư **Tab Chính**, Sau khi lần chạy bắt đầu **Đánh dấu là đã đọc**
- Tin nhắn người dùng **LLM**: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Nhãn hóa đơn → đọc PDF → lưu trữ**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- Nhãn **Gmail Trigger** `invoiceGmail`, Hộp thư **Một nhãn…** `Invoices`, **Đánh dấu là đã đọc và lưu trữ**
- Tin nhắn người dùng **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Lưu ý

- Dùng [IMAP Trigger](./imap-trigger-node.md) cho các nhà cung cấp thư không phải Gmail.
- Nội dung tệp đính kèm không bao giờ đi vào đầu vào workflow hay lịch sử thực thi; chỉ metadata đi vào.
- Workflow theo dõi `sent` đồng thời gửi email qua cùng tài khoản sẽ tự khởi chạy lại. Hãy lọc theo người nhận hoặc tiêu đề trước.

## Liên quan

- [Triggers](../reference/triggers.md): mọi điểm vào của workflow
- [Tích hợp bên thứ ba](../reference/integrations.md#gmail-oauth2): thiết lập thông tin xác thực Gmail
- [Chia sẻ thông tin xác thực](../reference/credentials-sharing.md#gmail-mailbox-access): chia sẻ thông tin xác thực Gmail cho phép những gì
- [Gửi Gmail](./gmail-send-node.md): trả lời từ cùng tài khoản Gmail
- [Gửi email](./send-email-node.md): trả lời hoặc chuyển tiếp email đến qua SMTP
