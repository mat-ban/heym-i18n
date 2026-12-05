# Lịch Outlook

Tìm thời gian trống trong lịch Outlook.com hoặc Microsoft 365 và tạo, cập nhật hoặc xóa lời mời họp với liên kết Microsoft Teams, email người tham dự và thời gian đã chọn. Tài khoản Microsoft đã kết nối sở hữu sự kiện; người tham dự nhận lời mời Outlook qua email. Node hoạt động với tài khoản Outlook.com, Hotmail và Live cá nhân và với lịch công việc hoặc trường học trong Microsoft 365 (Exchange Online).

## Kết nối tài khoản của bạn

1. Trong [Microsoft Entra admin center](https://entra.microsoft.com), mở **App registrations** và chọn ứng dụng bạn dùng cho [Outlook Mail](outlook-trigger-node.md), hoặc tạo một đăng ký mới. Chọn các loại tài khoản được hỗ trợ phù hợp với người sẽ kết nối.
2. Thêm URI chuyển hướng **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Đối với phát triển cục bộ, dùng origin Heym của trình duyệt với cùng đường dẫn.
3. Dưới **API permissions**, thêm các quyền delegated Microsoft Graph `Calendars.ReadWrite`, `User.Read` và `offline_access`. Cấp admin consent khi tổ chức của bạn yêu cầu.
4. Dưới **Certificates & secrets**, tạo client secret và sao chép **Value** của nó.
5. Mở **Dashboard → Credentials → Mới → Outlook Calendar (OAuth2)**, nhập tên, Application (client) ID, client secret và tenant, sau đó nhấp **Kết nối** và đăng nhập bằng tài khoản của lịch. Chọn thông tin xác thực này trên node.

**Tenant** mặc định là `common`, chấp nhận tài khoản công việc, trường học và cá nhân. Nhập `organizations`, `consumers`, hoặc ID tenant hay tên miền của tổ chức bạn (ví dụ `contoso.com`) để thu hẹp ai có thể kết nối. Token được mã hóa trong kho lưu trữ và tự động làm mới. Đây là thông tin xác thực riêng biệt với Outlook Mail, nên workflow lịch không bao giờ có quyền truy cập hộp thư.

## Thao tác

| Thao tác | Hành vi | Trường bắt buộc |
| --- | --- | --- |
| `read` | Trả về các khoảng trống và bận cho một lịch | Thông tin xác thực |
| `create` | Tạo sự kiện có giờ, thêm cuộc họp Teams và gửi lời mời qua email | Tiêu đề, thời gian bắt đầu, thời gian kết thúc |
| `update` | Vá các trường sự kiện được cung cấp và thông báo cho khách | ID sự kiện và ít nhất một trường được thay đổi |
| `delete` | Xóa sự kiện và thông báo hủy cho khách | ID sự kiện |

## Cấu hình

Các trường văn bản bên dưới chấp nhận biểu thức. Mọi trường, bao gồm hai hộp kiểm, có thể được Agent cung cấp khi node này được gắn làm công cụ.

| Trường | Mặc định | Mục đích |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, địa chỉ đã kết nối, một trong các tên lịch của bạn (như `Work`) hoặc ID lịch. Với `read`, cũng có thể là địa chỉ email của người khác |
| `ocTimeZone` | `UTC` | Vùng IANA, như `Europe/Berlin`, dùng cho ngày cục bộ và thời gian phản hồi |
| `ocStartDate` | Thời gian hiện tại | Điểm bắt đầu khoảng đọc, dưới dạng ngày hoặc datetime ISO |
| `ocEndDate` | Ngày đầu tiên của tháng sau lúc nửa đêm | Điểm kết thúc khoảng đọc (không bao gồm); khoảng tối đa là 60 ngày lịch |
| `ocIncludeBusyDetails` | `false` | Chỉ read: chọn bao gồm tiêu đề và người tham dự sự kiện trong `busy_slots`; boolean, không phải trường biểu thức |
| `ocEventId` | Trống | ID sự kiện cho update/delete; dùng `event_id` được trả về, không dùng liên kết Teams |
| `ocTitle` | Trống | Tiêu đề lời mời; bắt buộc khi create |
| `ocDescription` | Trống | Văn bản lời mời |
| `ocStartTime` | Trống | Thời gian bắt đầu họp, ví dụ `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Trống | Thời gian kết thúc họp; phải sau thời gian bắt đầu |
| `ocAttendees` | Trống | Email phân tách bằng dấu phẩy/chấm phẩy/xuống dòng hoặc mảng JSON gồm các chuỗi email |
| `ocLocation` | Trống | Phòng hoặc địa chỉ tùy chọn bên cạnh cuộc họp Teams |
| `ocTeamsMeeting` | `true` | Chỉ create: thêm cuộc họp Teams khi lịch cho phép; boolean, không phải trường biểu thức |

### Chọn lịch nào

- `primary` (hoặc địa chỉ của chính bạn) là lịch mặc định của tài khoản.
- Tên lịch như `Work` hoặc `Family` chọn một trong các lịch khác của bạn; tên được khớp không phân biệt chữ hoa/chữ thường. Khi hai lịch trùng tên, hãy dùng ID lịch.
- Địa chỉ email của người khác chỉ hoạt động với `read`. Heym đọc free/busy của họ qua API lịch biểu của Microsoft, cùng chế độ xem với Trợ lý Lên lịch của Outlook. Trong Microsoft 365, phạm vi này bao gồm đồng nghiệp trong tổ chức của bạn; ngoài ra, người đó phải chia sẻ lịch của họ với bạn. Sự kiện chỉ được tạo trong lịch của chính tài khoản đã kết nối.
- `update` và `delete` tìm sự kiện theo ID trong bất kỳ lịch nào của bạn, nên chúng không dùng trường này.

### Khung thời gian trống

Vào ngày 6 tháng 11, khoảng đọc mặc định bao gồm thời điểm hiện tại ngày 6 tháng 11 đến **1 tháng 12, 00:00**, trong múi giờ đã chọn. Truyền `ocEndDate` để yêu cầu bảy ngày, kéo dài sang tháng sau hoặc thu hẹp khoảng. Khoảng hơn 60 ngày, khoảng bị đảo ngược hoặc ngày không hợp lệ bị từ chối trước khi gọi Microsoft.

Các sự kiện hiển thị là **Bận**, **Tạm thời**, **Vắng mặt** (ngoài văn phòng) hoặc có trạng thái không xác định sẽ chặn thời gian. Sự kiện **Trống** và **Làm việc ở nơi khác** thì không, và cuộc họp đã hủy không bao giờ chặn. Cuộc họp định kỳ được mở rộng thành từng lần xuất hiện, và sự kiện cả ngày chặn toàn bộ các ngày của nó trong múi giờ đã chọn. Các khoảng bận được hợp nhất và trừ khỏi khoảng được yêu cầu. `available_slots` chứa các khoảng liên tục với dấu thời gian `start` và `end`; nó không chia chúng thành các khe cỡ cuộc họp hay áp dụng giờ làm việc.

Một lịch hoặc đồng nghiệp không thể đọc trạng thái trống sẽ trả về lỗi, không bao giờ trả về danh sách bận rỗng. Việc đọc trạng thái trống không đặt trước khe nào.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### Bao gồm chi tiết sự kiện bận

Dưới **Đọc khung thời gian trống**, bật **Bao gồm chi tiết sự kiện bận** (`ocIncludeBusyDetails: true`) để thêm `title` và `attendees` của từng sự kiện vào các khe bận. Tùy chọn này **tắt theo mặc định**: khi đó tiêu đề sự kiện hoàn toàn không được yêu cầu và các khe bận giữ dạng `{start, end}`.

Khi bật, mỗi sự kiện chặn trở thành một khe bận riêng với `{start, end, title, attendees}`; các sự kiện chồng lấn vẫn tách riêng để mỗi sự kiện giữ chi tiết của nó. `attendees` liệt kê địa chỉ email của khách, không gồm phòng và tài nguyên khác, và là danh sách rỗng với sự kiện không có khách. Với lịch của người khác, `title` chỉ xuất hiện khi tổ chức của họ chia sẻ chủ đề sự kiện và là `null` với sự kiện riêng tư, còn `attendees` luôn là `null`. `available_slots` và `count` giữ nguyên trong cả hai trường hợp.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Đối với workflow đặt lịch công khai, hãy để tùy chọn tắt trừ khi bạn muốn đưa chi tiết sự kiện vào đầu ra và lịch sử của workflow.

### Đặt lịch với tôi

1. Chạy node `read` bằng thông tin xác thực của chủ sở hữu workflow và `ocCalendarId: "primary"`.
2. Hiển thị `available_slots` trong giao diện đặt lịch của bạn. Người truy cập chọn thời gian bắt đầu/kết thúc và nhập địa chỉ email.
3. Truyền `email`, `startTime` và `endTime` làm đầu vào workflow. Kiểm tra lại khoảng đã chọn trước khi tạo sự kiện, vì trạng thái trống có thể đã thay đổi.
4. Chạy `create` với **cùng thông tin xác thực của chủ sở hữu**. Người truy cập không cần tài khoản Microsoft; email của họ là người tham dự và nhận lời mời Teams.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

Outlook gửi lời mời qua email khi sự kiện được tạo, gửi thay đổi khi sự kiện được cập nhật và gửi thông báo hủy khi sự kiện bị xóa, miễn là tài khoản đã kết nối là người tổ chức cuộc họp. Xóa cuộc họp do người khác tổ chức chỉ xóa nó khỏi lịch này. Kiểm tra free/busy và tạo sự kiện là hai yêu cầu riêng biệt, nên các đặt lịch đồng thời cần phối hợp trong ứng dụng đặt lịch.

### Cuộc họp Teams

**Thêm cuộc họp Teams** bật theo mặc định. Tài khoản công việc và trường học nhận cuộc họp Teams với liên kết tham gia trong lời mời. Tài khoản Outlook.com cá nhân không thể tạo cuộc họp Teams qua Microsoft Graph, nên sự kiện được tạo mà không có cuộc họp và `teams_status` là `unavailable`. Tắt tùy chọn cho các cuộc họp trực tiếp.

### Exchange Server (on-premises)

Thông tin xác thực `outlook_calendar` có thể đăng nhập vào Exchange Server của chính tổ chức thay vì tài khoản Microsoft (**Đăng nhập bằng → Exchange Server (on-premises)**: địa chỉ email và mật khẩu Windows; tên người dùng và server tùy chọn). Mọi thao tác hoạt động giống nhau; free/busy của đồng nghiệp lấy từ trạng thái trống của Exchange. Exchange Server không có Teams, nên sự kiện được tạo không có liên kết và `teams_status` là `unavailable`.

### Cập nhật

Các trường để trống giữ nguyên giá trị hiện có. Cung cấp cả thời gian bắt đầu/kết thúc để dời lịch. Danh sách người tham dự được cung cấp thay thế khách hiện tại; dùng chuỗi JSON `[]` để xóa tất cả. Cuộc họp Teams được giữ lại. Thay thế mô tả của cuộc họp Teams sẽ thay thế văn bản lời mời, bao gồm chi tiết tham gia mà Teams đã thêm vào đó; `teams_url` vẫn hoạt động.

## Đầu ra

| Thao tác | Trường đầu ra |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` là `ready` khi có liên kết tham gia, `pending` khi Teams chưa trả về liên kết, `unavailable` khi tài khoản không thể tạo cuộc họp Teams, và `off` khi sự kiện không có cuộc họp Teams. `web_link` mở sự kiện trong Outlook trên web. ID sự kiện giữ nguyên khi sự kiện được chuyển sang lịch khác.

Dùng `$Availability.available_slots` hoặc `$Booking.teams_url` trong các node phía sau. Mỗi thao tác cũng trả về `status: "success"` và `operation` của nó.

## Liên quan

- [Google Meet](google-meet-node.md) cho Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credentials](../reference/credentials.md)
- [Tích hợp bên thứ ba](../reference/integrations.md)
- [Chia sẻ thông tin xác thực](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
