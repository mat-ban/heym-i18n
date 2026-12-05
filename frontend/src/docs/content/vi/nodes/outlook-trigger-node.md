# Outlook Trigger

Node **Outlook Trigger** theo dõi hộp thư Outlook.com hoặc Microsoft 365 (công việc hoặc trường học) qua Microsoft Graph và khởi chạy workflow một lần cho mỗi email mới. Node thực hiện mọi việc mà [IMAP Trigger](./imap-trigger-node.md) làm, với cùng đầu ra `email`, và bổ sung những gì Outlook có: Hộp thư đến Tập trung và Khác, thư mục thư, email được đánh dấu, bí danh, và một hành động Heym thực hiện trên email sau khi lần chạy của nó bắt đầu, chẳng hạn như đánh dấu là đã đọc.

## Tổng quan

| Thuộc tính | Giá trị |
|----------|-------|
| Đầu vào | 0 |
| Đầu ra | 1 |
| Đầu ra | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Tham số

| Tham số | Kiểu | Mô tả |
|-----------|------|-------------|
| `credentialId` | UUID | Thông tin xác thực `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Tần suất Heym kiểm tra hộp thư. Tối thiểu và mặc định là `1` |
| `outlookMailbox` | String | Thư nào bắt đầu một lần chạy. Xem [Hộp thư](#mailboxes). Mặc định là `inbox` |
| `outlookFolderId` | String | Id thư mục thư khi `outlookMailbox` là `folder`. `outlookFolderName` giữ đường dẫn của nó, như `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Chỉ email được đánh dấu**. Chỉ email được đánh dấu trong hộp thư mới bắt đầu một lần chạy. Xem [Email được đánh dấu](#flagged-email). Tắt theo mặc định |
| `outlookAliases` | String[] | Chỉ email được gửi hoặc chuyển đến một trong các địa chỉ này mới bắt đầu một lần chạy. Để trống nghĩa là mọi địa chỉ |
| `outlookAfterAction` | String | Điều Heym làm với email sau khi lần chạy của nó đã bắt đầu. Xem [Sau khi lần chạy bắt đầu](#after-the-run-starts). Mặc định là `none` |
| `outlookDownloadAttachments` | Boolean | **Tải tệp đính kèm lên Drive**. Lưu từng tệp đính kèm vào Heym Drive của chủ sở hữu workflow trong lần chạy. Tắt theo mặc định |

Các trường này chứa giá trị thuần, không phải biểu thức: trình thăm dò đọc chúng trước khi bất kỳ lần chạy nào tồn tại.

## Hướng dẫn thiết lập

### 1. Tạo thông tin xác thực `outlook`

1. Trong [Microsoft Entra admin center](https://entra.microsoft.com), mở **App registrations → New registration**. Dưới **Supported account types**, chọn tài khoản cần kết nối: mọi tổ chức cộng với tài khoản Microsoft cá nhân, hoặc chỉ tổ chức của bạn.
2. Thêm URI chuyển hướng **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Đối với phát triển cục bộ, dùng origin Heym của trình duyệt với cùng đường dẫn.
3. Dưới **API permissions**, thêm các quyền delegated Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` và `offline_access`. Nếu tổ chức của bạn không cho phép người dùng đồng ý ứng dụng, quản trị viên nhấp **Grant admin consent**.
4. Dưới **Certificates & secrets**, tạo client secret và sao chép **Value** của nó.
5. Mở **Dashboard → Credentials → Mới → Outlook Mail (OAuth2)**, nhập tên, **Application (client) ID**, client secret và **Tenant**, sau đó nhấp **Kết nối** và đăng nhập bằng hộp thư cần theo dõi.

| Tenant | Ai có thể kết nối |
|--------|-----------------|
| `common` (mặc định) | Tài khoản Microsoft công việc, trường học và cá nhân |
| `organizations` | Mọi tài khoản công việc hoặc trường học |
| `consumers` | Chỉ tài khoản Outlook.com, Hotmail và Live |
| Id tenant hoặc tên miền, như `contoso.com` | Tài khoản của một tổ chức đó |

Token được mã hóa trong kho lưu trữ và tự động làm mới. `Mail.ReadWrite` cho phép Heym đọc thư, đánh dấu đã đọc và di chuyển thư giữa các thư mục, còn `Mail.Send` cho phép [Gửi Outlook](./outlook-send-node.md) gửi từ hộp thư. Heym không bao giờ xóa thư vĩnh viễn. Thông tin xác thực hiển thị địa chỉ đã kết nối sau khi kết nối.

### 2. Thêm node vào workflow của bạn

1. Kéo **Outlook Trigger** vào canvas và chọn thông tin xác thực `outlook` của bạn.
2. Chọn **Hộp thư**. Với **Một thư mục…**, chọn một trong các thư mục của tài khoản từ danh sách; thư mục lồng nhau hiển thị đường dẫn của chúng.
3. Bật **Chỉ email được đánh dấu** để chỉ bắt đầu lần chạy cho email bạn đánh dấu.
4. Tùy chọn liệt kê địa chỉ trong **Chỉ email được gửi đến**. Các địa chỉ của chính tài khoản (địa chỉ chính và các bí danh của nó) xuất hiện dưới dạng chip có thể nhấp.
5. Chọn điều xảy ra **Sau khi lần chạy bắt đầu**, và bật **Tải tệp đính kèm lên Drive** khi node phía sau cần các tệp đó.

### Exchange Server (on-premises)

Với tổ chức chạy Exchange Server riêng thay vì Microsoft 365, chọn **Đăng nhập bằng → Exchange Server (on-premises)** trong thông tin xác thực `outlook` và nhập địa chỉ email cùng mật khẩu Windows; tên người dùng (để trống sẽ đăng nhập bằng địa chỉ email) và server là tùy chọn. Heym đọc hộp thư qua Exchange Web Services; xem [đăng nhập Exchange Server](../reference/integrations.md#exchange-server-on-premises). Mọi hộp thư đều hoạt động trừ **Tập trung** và **Khác**, những mục mà Exchange Server không có. Nếu Exchange từ chối mật khẩu, trigger ngừng thăm dò cho đến khi thông tin xác thực được cập nhật.

## Hộp thư

| `outlookMailbox` | Bắt đầu một lần chạy cho |
|------------------|------------------|
| `inbox` | Mọi email nhận được trong hộp thư đến |
| `focused` | Email hộp thư đến trong **Tập trung** |
| `other` | Email hộp thư đến trong **Khác** |
| `important` | Email được đánh dấu mức quan trọng cao, trong bất kỳ thư mục nào nhận thư |
| `sent` | Email tài khoản gửi đi (Mục Đã gửi) |
| `all` | Mọi email nhận được, bao gồm đã lưu trữ và đã phân loại. Mục Đã gửi, Thư nháp, Mục Đã xóa, Email rác và Hộp thư đi không được tính |
| `folder` | Email trong thư mục đã chọn, ví dụ thư mục mà quy tắc Outlook phân loại thư vào |

Một lần chạy bắt đầu khi email được nhận vào hộp thư. Thư mà quy tắc Outlook phân loại vào một thư mục được tính cho thư mục đó. Di chuyển email cũ vào thư mục bằng tay không bắt đầu lần chạy; dùng **Chỉ email được đánh dấu** khi bạn muốn tự chọn email cũ.

## Email được đánh dấu

Với **Chỉ email được đánh dấu** (`outlookFlaggedOnly`) bật, chỉ email được đánh dấu trong hộp thư đã chọn mới bắt đầu lần chạy:

- Đánh dấu một email sẽ bắt đầu lần chạy của nó ở lần thăm dò tiếp theo, bất kể email cũ đến đâu.
- Email đến đã được đánh dấu sẵn (ví dụ bởi quy tắc) cũng bắt đầu lần chạy.
- Email được đánh dấu trước khi trigger được bật không bắt đầu lần chạy.
- Bỏ đánh dấu email rồi đánh dấu lại sẽ bắt đầu một lần chạy khác. Đánh dấu cờ là hoàn tất được tính là bỏ đánh dấu.

Nó kết hợp với mọi hộp thư: **Hộp thư đến** cộng **Chỉ email được đánh dấu** phản ứng với cờ trong hộp thư đến, **Tất cả thư** với cờ ở bất kỳ đâu. Trigger theo dõi tối đa 1.000 email được đánh dấu mỗi hộp thư.

## Bí danh

Với các địa chỉ trong **Chỉ email được gửi đến** (`outlookAliases`), email chỉ bắt đầu một lần chạy khi một trong các địa chỉ đó nằm trong số các địa chỉ `To`, `Cc`, `Delivered-To`, `X-Original-To` hoặc `X-Forwarded-To` của nó. Việc khớp bỏ qua chữ hoa/chữ thường.

Dùng cho:

- bí danh Microsoft 365 (địa chỉ bổ sung của hộp thư), như `sales@contoso.com`,
- địa chỉ plus như `me+invoices@contoso.com`. Địa chỉ plus chỉ khớp với chính nó.

## Sau khi lần chạy bắt đầu

| `outlookAfterAction` | Tác dụng trong Outlook |
|----------------------|-------------------|
| `none` | Không làm gì. Email giữ nguyên như cũ (mặc định) |
| `markRead` | Đánh dấu email là đã đọc |
| `archive` | Chuyển email vào thư mục Lưu trữ |
| `markReadAndArchive` | Cả hai |
| `delete` | Chuyển email vào Mục Đã xóa, nơi email vẫn có thể khôi phục |

Heym áp dụng hành động sau khi lần chạy của email đã bắt đầu, bất kể kết quả của lần chạy, kể cả khi lần chạy chờ con người xem xét hoặc chạy trên [instance](../reference/cluster.md) khác. Nếu lần chạy hoàn toàn không thể bắt đầu, email được để nguyên. Hành động bị Outlook từ chối (ví dụ **Lưu trữ** trên hộp thư không có thư mục Lưu trữ) sẽ được ghi log và email tiếp theo vẫn chạy. Heym không bao giờ xóa thư vĩnh viễn.

## Ngữ nghĩa trigger

- Lần thăm dò đầu tiên ghi lại vị trí hộp thư và **không** phát lại email cũ.
- Mỗi email mới bắt đầu một lần chạy riêng biệt với `trigger_source = "outlook"`, tối đa một lần, kể cả trên các cài đặt đa worker và đa instance.
- Email xuất hiện trong hộp thư tối đa 10 phút sau khi được nhận vẫn bắt đầu lần chạy của nó.
- Một lần thăm dò chạy tối đa 50 email; phần còn lại chạy ở lần thăm dò tiếp theo.
- Thay đổi tài khoản, hộp thư, thư mục hoặc **Chỉ email được đánh dấu** sẽ ghi lại vị trí hộp thư mà không bắt đầu lần chạy nào.
- Tắt rồi bật lại trigger sẽ bắt đầu từ hộp thư như hiện tại.

## Trường đầu ra

Payload `email` có cùng các trường như [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), không có `uid` của IMAP, cộng thêm:

| Biểu thức | Mô tả |
|------------|-------------|
| `$nodeLabel.email.id` | Id thư Outlook (giữ nguyên khi email di chuyển giữa các thư mục) |
| `$nodeLabel.email.conversationId` | Id hội thoại Outlook |
| `$nodeLabel.email.folderId` | Id của thư mục chứa email |
| `$nodeLabel.email.categories` | Danh mục Outlook của email, ví dụ `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` hoặc `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` hoặc `other` |
| `$nodeLabel.email.flagged` | Email có được đánh dấu hay không |
| `$nodeLabel.email.isRead` | Email đã được đọc hay chưa khi lần thăm dò nhìn thấy nó |
| `$nodeLabel.email.webLink` | Liên kết mở email trong Outlook trên web |
| `$nodeLabel.email.snippet` | Bản xem trước ngắn của Outlook cho nội dung thư |
| `$nodeLabel.attachments` | Một mục cho mỗi tệp đính kèm, theo thứ tự trong email |
| `$nodeLabel.file_ids` | Id tệp Drive của các tệp đính kèm đã lưu; `[]` khi tùy chọn tắt |
| `$nodeLabel.triggered_at` | Dấu thời gian ISO cho lần thực thi workflow |

## Tệp đính kèm trong Heym Drive

**Tải tệp đính kèm lên Drive** hoạt động như trên [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): cùng các trường mục `attachments` và giá trị `skipped_reason`, tối đa 10 tệp đính kèm mỗi email, mỗi tệp trong giới hạn kích thước tệp của Drive. Heym tải lại email theo id Outlook của nó trong lần chạy, nên email đã bị hành động sau lần chạy chuyển vào Lưu trữ hoặc Mục Đã xóa vẫn có thể đọc được. Những lần chạy này ở lại trên [instance chính](../reference/cluster.md), nơi lưu trữ tệp Drive.

## Workflow ví dụ

**Hộp thư đến Tập trung → tóm tắt → đánh dấu đã đọc**

```
outlookTrigger → llm → slack
```

- Nhãn **Outlook Trigger** `supportOutlook`, Hộp thư **Hộp thư đến Tập trung**, Sau khi lần chạy bắt đầu **Đánh dấu là đã đọc**
- Tin nhắn người dùng **LLM**: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Đánh dấu email → tạo nhiệm vụ theo dõi**

```
outlookTrigger (Flagged email only) → agent → linear
```

- Nhãn **Outlook Trigger** `flaggedOutlook`, Hộp thư **Hộp thư đến**, **Chỉ email được đánh dấu** bật
- Tin nhắn người dùng **Agent**: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Thư mục hóa đơn → đọc PDF → lưu trữ**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- Nhãn **Outlook Trigger** `invoiceOutlook`, Hộp thư **Một thư mục…** `Inbox / Invoices`, **Đánh dấu là đã đọc và chuyển vào Lưu trữ**
- Tin nhắn người dùng **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Lưu ý

- Dùng [Gmail Trigger](./gmail-trigger-node.md) cho Gmail và [IMAP Trigger](./imap-trigger-node.md) cho các nhà cung cấp thư khác. Microsoft 365 không còn chấp nhận mật khẩu qua IMAP, nên ưu tiên node này cho hộp thư Outlook.
- Trigger đọc hộp thư của chính người dùng đang đăng nhập.
- Nội dung tệp đính kèm không bao giờ đi vào đầu vào workflow hay lịch sử thực thi; chỉ metadata đi vào.
- Workflow theo dõi `sent` đồng thời gửi email qua cùng tài khoản sẽ tự khởi chạy lại. Hãy lọc theo người nhận hoặc tiêu đề trước.

## Liên quan

- [Triggers](../reference/triggers.md): mọi điểm vào của workflow
- [Tích hợp bên thứ ba](../reference/integrations.md#outlook-mail-oauth2): thiết lập thông tin xác thực Outlook
- [Chia sẻ thông tin xác thực](../reference/credentials-sharing.md#outlook-mailbox-access): chia sẻ thông tin xác thực Outlook cho phép những gì
- [Gửi Outlook](./outlook-send-node.md): trả lời từ cùng hộp thư Outlook
- [Gửi email](./send-email-node.md): trả lời hoặc chuyển tiếp email đến qua SMTP
