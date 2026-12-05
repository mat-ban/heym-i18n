# Tab Vectorstores

Tab **Vectorstores** quản lý các vector store được sử dụng bởi các node [RAG](../nodes/rag-node.md). Tạo store, tải lên tài liệu và chia sẻ chúng với nhóm của bạn.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Xem demo Vectorstores</a></p>

## Tạo một Vector Store

1. Nhấp vào **New Vector Store**
2. Nhập tên và mô tả tùy chọn
3. Chọn **credential** vector store – *RAG: Qdrant + OpenAI* (máy chủ Qdrant bên ngoài), *RAG: Psql + OpenAI* (cơ sở dữ liệu Postgres của chính Heym thông qua pgvector), hoặc *RAG: Custom Embeddings* (bất kỳ endpoint embedding tương thích OpenAI nào, nhắm đến một trong hai backend). Credential quyết định backend của store.
4. Tùy chọn đặt tên collection tùy chỉnh (mặc định là tự động tạo)
5. Lưu

> Backend của một store được cố định bởi credential của nó tại thời điểm tạo. Trong một node RAG, dropdown **Database** lọc các store theo backend tương ứng.

## Tải lên Tài liệu

- **Tải lên tệp** – Kéo và thả hoặc chọn tệp (PDF, TXT, v.v.)
- **Xử lý trùng lặp** – Chọn ghi đè hoặc bỏ qua tên tệp trùng lặp
- **Tiến trình** – Tiến trình tải lên được hiển thị trong quá trình ingestion
- **Tài liệu Word** – phần thân được đọc theo thứ tự: đoạn văn, hàng bảng, điều khiển nội dung và hộp văn bản. Thay đổi được theo dõi được tính là đã chấp nhận. Đầu trang, chân trang, chú thích cuối trang và nhận xét được bỏ qua
- **Sổ làm việc Excel** – mỗi trang tính đều được đọc. Hàng đầu tiên không trống đặt tên cho các cột, và mỗi hàng sau đó trở thành một chunk, `Column: value | Column: value`, như một hàng CSV. Mỗi chunk giữ `sheet` và số `row` của nó như Excel hiển thị. Cột không có tên được gọi bằng chữ cái của nó, và công thức được đọc dưới dạng giá trị Excel lưu lần cuối

Hình ảnh không có văn bản đọc được, tài liệu Word hoặc sổ làm việc Excel không có văn bản, tệp âm thanh không có tiếng nói và tệp nhị phân thuộc loại khác bị từ chối kèm thông báo.

## Quản lý Nội dung

- **Xem các mục** – Xem các nhóm nguồn và số lượng tài liệu trên mỗi store. Các tệp đã tải lên được nhóm
  theo tên tệp của chúng; các tài liệu mà một [node RAG](../nodes/rag-node.md) lưu trữ không có
  `source` riêng sẽ được nhóm dưới **Added workflow: _name_**, đặt tên theo workflow đã
  ghi chúng
- **Xóa nguồn** – Xóa các tệp cụ thể hoặc nhóm nguồn khỏi một store, bao gồm
  mọi thứ mà một workflow đã thêm
- **Chỉnh sửa store** – Thay đổi tên, mô tả hoặc credential
- **Tìm kiếm** – `POST /api/vector-stores/{id}/search` với một `query` (và `limit` từ 1 đến 20,
  mặc định là 5) trả về các đoạn (chunk) mà tìm kiếm của nút RAG sẽ trả về, kết quả khớp nhất đầu tiên, mỗi đoạn kèm theo
  điểm số và nguồn của nó. Màn hình RAG của Heym Work sử dụng tính năng này để kiểm tra truy xuất

## Chia sẻ

Chủ sở hữu chia sẻ store với người dùng qua email hoặc với một nhóm, và chọn quyền cho mỗi lần chia sẻ:

| Quyền | Người dùng có thể làm gì |
|------------|----------------------|
| **Read** | Xem store và các tài liệu của nó, tìm kiếm trong đó và sử dụng nó trong các thao tác RAG `search` |
| **Write** | Mọi thứ Read cho phép, cộng thêm tải tài liệu lên, xóa tài liệu và chunk, bỏ qua các lần tải nền thất bại và chạy các thao tác RAG `insert`, `upsert` và `delete` |

Thay đổi quyền của một lần chia sẻ từ menu thả xuống trong hộp thoại, hoặc xóa lần chia sẻ
Đổi tên, xóa và chia sẻ store vẫn thuộc về chủ sở hữu
Các lần chia sẻ được tạo trước khi có quyền là **Read**
Người dùng tiếp cận store qua nhiều lần chia sẻ sẽ nhận quyền mạnh nhất
Các store được chia sẻ hiển thị quyền trên thẻ (**Shared · Read** hoặc **Shared · Write**)
`POST /api/vector-stores/{id}/shares` và `/team-shares` chấp nhận `permission` (`read` hoặc `write`, mặc định `read`); đăng lại một người dùng hoặc nhóm hiện có sẽ cập nhật quyền của họ

## Từ Chat và MCP

[Chat](./chat-tab.md), Chat của Heym Work, [công cụ MCP](./mcp-tab.md) `heym_chat` và [A2A](../reference/a2a.md) coi vector store của bạn như các cơ sở tri thức:

- **Đặt câu hỏi** – Khi tên hoặc mô tả của một store phù hợp với câu hỏi, chẳng hạn "chính sách hoàn tiền của chúng ta nói gì về hàng kỹ thuật số?", Chat tìm kiếm trong store đó trước khi chạy workflow và trả lời từ các chunk khớp, nêu tên các tài liệu đã dùng. Nó có thể tìm trong tối đa năm store trong một bước và cho biết khi không store nào bao quát câu hỏi
- **Liệt kê store và tài liệu** – Hỏi bạn có những cơ sở tri thức nào, hoặc có những tài liệu nào trong một cơ sở; Chat liệt kê từng tài liệu kèm số chunk của nó
- **Truy cập** – Chat tiếp cận các store bạn sở hữu và những store được chia sẻ với bạn trực tiếp hoặc qua một nhóm, và tìm kiếm chúng qua cùng endpoint tìm kiếm như Heym Work
- **Mô tả rất quan trọng** – Mỗi lượt hiển thị cho Chat tên và 200 ký tự đầu tiên của mô tả của tối đa 50 store (phần còn lại nó liệt kê khi được yêu cầu), vì vậy một mô tả ngắn về nội dung store giúp nó chọn đúng

## Sử dụng trong Workflow

Trong một [node RAG](../nodes/rag-node.md), chọn vector store theo tên. Node truy xuất các chunk liên quan và bổ sung chúng vào ngữ cảnh LLM.

## Liên quan

- [Tab Credentials](./credentials-tab.md) – Thiết lập credential vector store (Qdrant, Postgres hoặc custom embeddings)
- [Node RAG](../nodes/rag-node.md) – Tham chiếu node
- [Tab Workflows](./workflows-tab.md) – Tạo workflow sử dụng RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Hướng dẫn trang gọn gàng cho các bề mặt dashboard


## Uploading Documents

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
