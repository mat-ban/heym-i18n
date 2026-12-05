# Gửi Gmail

Node **Gửi Gmail** gửi email từ tài khoản Gmail hoặc Google Workspace qua Gmail API, sử dụng cùng thông tin xác thực `gmail` như [Gmail Trigger](./gmail-trigger-node.md). Node có đầy đủ các trường của node [Gửi email](./send-email-node.md) (To, Cc, Bcc, Subject, Body và tệp đính kèm Drive), và không cần thiết lập App Password hay SMTP server. Email đã gửi xuất hiện trong **Đã gửi** của tài khoản.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 1 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực `gmail` (Google OAuth) |
| `fromAddress` | expression | Tùy chọn. Một trong các địa chỉ **Gửi thư dưới tên** của tài khoản. Để trống sẽ gửi dưới tên tài khoản, với tên mà Gmail hiển thị cho tài khoản đó |
| `to` | expression | Người nhận. Phân tách bằng dấu phẩy nếu có nhiều người; tên trong dấu ngoặc kép như `"Doe, John" <john@example.com>` được tính là một người nhận |
| `cc` | expression | Người nhận carbon-copy |
| `bcc` | expression | Người nhận blind carbon-copy. Ẩn khỏi những người nhận khác |
| `subject` | expression | Tiêu đề email |
| `emailBody` | expression | Nội dung thân email. Nội dung có thẻ HTML như `<p>`, `<div>`, `<table>` hoặc `<br>` được gửi dưới dạng HTML kèm phương án thay thế văn bản thuần |
| `attachments` | expression | Danh sách ID tệp [Drive](./drive-node.md) phân tách bằng dấu phẩy để đính kèm. Chỉ có thể đính kèm các tệp thuộc sở hữu của chủ sở hữu workflow hoặc được chia sẻ với một trong các nhóm của họ |

Subject hoặc Body để trống sẽ vẫn trống. Mọi trường văn bản đều chấp nhận biểu thức `$`, và mỗi trường có thể được giao cho [Agent](./agent-node.md) khi node được gắn làm công cụ.

## Hướng dẫn thiết lập

1. Tạo thông tin xác thực `gmail` như mô tả trong [thiết lập Gmail Trigger](./gmail-trigger-node.md#setup-guide). Cùng thông tin xác thực này đọc và gửi thư: `gmail.modify` bao gồm cả hai, nên thông tin xác thực đã chạy Gmail Trigger có thể gửi mà không cần kết nối lại.
2. Kéo **Gửi Gmail** vào canvas và chọn thông tin xác thực.
3. Để trống **From** để gửi dưới tên tài khoản, hoặc nhấp vào một trong các địa chỉ của tài khoản được hiển thị bên dưới. Danh sách chứa địa chỉ chính và các bí danh **Gửi thư dưới tên** được thiết lập trong cài đặt Gmail.
4. Điền **To**, **Subject** và **Body**, tùy chọn **Cc**, **Bcc** và **Attachments**.

## Địa chỉ người gửi

Gmail chỉ gửi dưới tên địa chỉ mà tài khoản sở hữu: địa chỉ chính hoặc bí danh **Gửi thư dưới tên** đã được xác minh. Khi **From** chỉ định bất kỳ địa chỉ nào khác, node thất bại với lỗi rõ ràng trước khi bất cứ thứ gì được gửi, thay vì Gmail âm thầm gửi từ địa chỉ chính.

## Ví dụ

Trả lời một email mà Gmail Trigger có nhãn `supportGmail` đã bắt đầu lần chạy:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Lưu ý

- Gmail chấp nhận thư lên tới 35 MB, bao gồm cả tệp đính kèm.
- `message_id` và `thread_id` là id Gmail của email đã gửi, dành cho node phía sau gắn nhãn hoặc tra cứu email đó.
- Lần chạy có tệp đính kèm chạy trên instance chính của cluster, nơi lưu trữ tệp Drive. Không có tệp đính kèm, nó có thể chạy trên bất kỳ instance nào.
- Dùng [Gửi email](./send-email-node.md) cho các nhà cung cấp thư khác.

## Liên quan

- [Gmail Trigger](./gmail-trigger-node.md): khởi chạy workflow khi có email Gmail mới
- [Gửi Outlook](./outlook-send-node.md): node tương tự cho Outlook và Microsoft 365
- [Gửi email](./send-email-node.md): gửi qua bất kỳ SMTP server nào
- [Tích hợp bên thứ ba](../reference/integrations.md#gmail-oauth2): thiết lập thông tin xác thực Gmail
- [Chia sẻ thông tin xác thực](../reference/credentials-sharing.md#gmail-mailbox-access): chia sẻ thông tin xác thực Gmail cho phép những gì
