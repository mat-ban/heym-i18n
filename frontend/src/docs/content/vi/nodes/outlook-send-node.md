# Gửi Outlook

Node **Gửi Outlook** gửi email từ hộp thư Outlook.com hoặc Microsoft 365 (công việc hoặc trường học) qua Microsoft Graph. Node có đầy đủ các trường của node [Gửi email](./send-email-node.md) (To, Cc, Bcc, Subject, Body và tệp đính kèm Drive) và sử dụng cùng thông tin xác thực `outlook` như [Outlook Trigger](./outlook-trigger-node.md). Microsoft đang ngừng đăng nhập bằng mật khẩu cho SMTP, vì vậy đây là cách để gửi từ hộp thư Microsoft. Email đã gửi xuất hiện trong **Mục Đã gửi** của hộp thư.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 1 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Tùy chọn. Một địa chỉ khác để gửi từ: bí danh của tài khoản hoặc hộp thư dùng chung mà tài khoản được phép gửi thay. Để trống sẽ gửi dưới tên tài khoản đang đăng nhập |
| `to` | expression | Người nhận. Phân tách bằng dấu phẩy nếu có nhiều người; tên trong dấu ngoặc kép như `"Doe, John" <john@example.com>` được tính là một người nhận |
| `cc` | expression | Người nhận carbon-copy |
| `bcc` | expression | Người nhận blind carbon-copy. Ẩn khỏi những người nhận khác |
| `subject` | expression | Tiêu đề email |
| `emailBody` | expression | Nội dung thân email. Nội dung có thẻ HTML như `<p>`, `<div>`, `<table>` hoặc `<br>` được gửi dưới dạng HTML, mọi nội dung khác dưới dạng văn bản |
| `attachments` | expression | Danh sách ID tệp [Drive](./drive-node.md) phân tách bằng dấu phẩy để đính kèm. Chỉ có thể đính kèm các tệp thuộc sở hữu của chủ sở hữu workflow hoặc được chia sẻ với một trong các nhóm của họ |

Subject hoặc Body để trống sẽ vẫn trống. Mọi trường văn bản đều chấp nhận biểu thức `$`, và mỗi trường có thể được giao cho [Agent](./agent-node.md) khi node được gắn làm công cụ.

## Hướng dẫn thiết lập

1. Tạo thông tin xác thực `outlook` như mô tả trong [thiết lập Outlook Trigger](./outlook-trigger-node.md#setup-guide). Việc gửi cần quyền delegated Microsoft Graph `Mail.Send` bên cạnh `Mail.ReadWrite`, `User.Read` và `offline_access`.
2. Kéo **Gửi Outlook** vào canvas và chọn thông tin xác thực.
3. Để trống **From** để gửi dưới tên tài khoản, hoặc nhập địa chỉ khác. Các địa chỉ của chính tài khoản được hiển thị bên dưới trường.
4. Điền **To**, **Subject** và **Body**, tùy chọn **Cc**, **Bcc** và **Attachments**.

### Thông tin xác thực được kết nối trước Gửi Outlook

Thông tin xác thực Outlook được kết nối trước khi node này tồn tại chỉ được cấp `Mail.ReadWrite`, quyền này không thể gửi. Các trigger của nó vẫn hoạt động. Để gửi bằng thông tin xác thực đó, hãy thêm `Mail.Send` vào quyền API của ứng dụng, sau đó mở thông tin xác thực trong **Credentials** và nhấp **Kết nối** lại. Cho đến lúc đó, node hiển thị nhắc nhở bên dưới thông tin xác thực và lần chạy thất bại trước khi gửi.

### Exchange Server (on-premises)

Thông tin xác thực `outlook` đăng nhập vào Exchange Server của chính tổ chức sẽ gửi qua Exchange Web Services và giữ một bản sao trong Mục Đã gửi. Không liên quan đến quyền `Mail.Send` hay kết nối lại; xem [đăng nhập Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Địa chỉ người gửi

Exchange quyết định ai được phép gửi dưới tên địa chỉ nào. Gửi từ bí danh hoạt động khi tổ chức cho phép, và gửi từ hộp thư dùng chung cần quyền **Gửi thay** trên hộp thư đó. Khi Microsoft từ chối địa chỉ From, node thất bại với lý do của Microsoft.

## Ví dụ

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Lưu ý

- Tệp đính kèm lớn (3 MB trở lên) được tải lên theo từng phần, nên thư có thể lớn tới mức hộp thư cho phép (mặc định 35 MB trong Microsoft 365).
- Lần chạy có tệp đính kèm chạy trên instance chính của cluster, nơi lưu trữ tệp Drive. Không có tệp đính kèm, nó có thể chạy trên bất kỳ instance nào.
- Dùng [Gửi email](./send-email-node.md) cho các nhà cung cấp thư khác.

## Liên quan

- [Outlook Trigger](./outlook-trigger-node.md): khởi chạy workflow khi có email Outlook mới
- [Gửi Gmail](./gmail-send-node.md): node tương tự cho Gmail
- [Gửi email](./send-email-node.md): gửi qua bất kỳ SMTP server nào
- [Tích hợp bên thứ ba](../reference/integrations.md#outlook-mail-oauth2): thiết lập thông tin xác thực Outlook
- [Chia sẻ thông tin xác thực](../reference/credentials-sharing.md#outlook-mailbox-access): chia sẻ thông tin xác thực Outlook cho phép những gì
