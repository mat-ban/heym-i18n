# Вкладка Vectorstores

Вкладка **Vectorstores** керує векторними сховищами, які використовуються вузлами [RAG](../nodes/rag-node.md). Створюйте сховища, завантажуйте документи та діліться ними зі своєю командою.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Переглянути демонстрацію Vectorstores</a></p>

## Створення векторного сховища

1. Натисніть **New Vector Store**
2. Введіть назву та необов'язковий опис
3. Виберіть **credential** векторного сховища – *RAG: Qdrant + OpenAI* (зовнішній сервер Qdrant), *RAG: Psql + OpenAI* (власна база даних Postgres від Heym через pgvector) або *RAG: Custom Embeddings* (будь-який endpoint вбудовування, сумісний з OpenAI, що працює з будь-яким бекендом). Credential визначає бекенд сховища.
4. За бажанням задайте власну назву колекції (за замовчуванням генерується автоматично)
5. Збережіть

> Бекенд сховища фіксується його credential під час створення. У вузлі RAG випадаючий список **Database** фільтрує сховища за відповідним бекендом.

## Завантаження документів

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Документи Word** – тіло читається по порядку: абзаци, рядки таблиць, елементи керування вмістом і текстові поля. Відстежені зміни вважаються прийнятими. Верхні та нижні колонтитули, виноски й коментарі пропускаються
- **Робочі книги Excel** – читається кожен аркуш. Його перший непорожній рядок задає назви стовпців, а кожен наступний рядок стає одним chunk, `Column: value | Column: value`, як рядок CSV. Кожен chunk зберігає свій `sheet` і номер `row` так, як їх показує Excel. Стовпець без назви позначається своєю літерою, а формули читаються як останнє збережене Excel значення
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Виберіть, перезаписувати чи пропускати файли з однаковими назвами
- **Progress** – Під час ingestion відображається прогрес завантаження

Зображення без читабельного тексту, документ Word або робоча книга Excel без тексту, аудіофайл без мовлення та двійковий файл іншого типу відхиляються з повідомленням.

## Керування вмістом

- **View items** – Перегляньте групи джерел і кількість документів у кожному сховищі. Завантажені файли групуються
  за назвою файлу; документи, які [вузол RAG](../nodes/rag-node.md) зберіг без власного
  `source`, групуються під **Added workflow: _name_**, де вказано назву workflow, що
  їх записав
- **Delete sources** – Видаліть окремі файли або групи джерел зі сховища, включно
  з усім, що додав один workflow
- **Edit store** – Змініть назву, опис або credential
- **Search** – `POST /api/vector-stores/{id}/search` із параметром `query` (та `limit` від 1 до 20,
  за замовчуванням 5) повертає фрагменти (chunks), які повернув би пошук вузла RAG, починаючи з найкращого збігу, кожен із його
  оцінкою та джерелом. Екран RAG у Heym Work використовує це для тестування вибірки

## Спільний доступ

Власник надає спільний доступ до store користувачам електронною поштою або команді та вибирає дозвіл для кожного спільного доступу:

| Дозвіл | Що користувач може робити |
|------------|----------------------|
| **Read** | Бачити store та його документи, шукати в ньому й використовувати його в операціях RAG `search` |
| **Write** | Усе, що дозволяє Read, а також завантаження документів, видалення документів і chunk, відхилення невдалих фонових завантажень і виконання операцій RAG `insert`, `upsert` та `delete` |

Змінити дозвіл спільного доступу в розкривному списку діалогу або видалити спільний доступ
Перейменування, видалення та надання спільного доступу до store залишаються за власником
Спільні доступи, створені до появи дозволів, мають **Read**
Користувач, який отримує доступ до store через кілька спільних доступів, отримує найсильніший
Спільні store показують свій дозвіл на картці (**Shared · Read** або **Shared · Write**)
`POST /api/vector-stores/{id}/shares` і `/team-shares` приймають `permission` (`read` або `write`, типово `read`); повторна публікація наявного користувача чи команди оновлює його дозвіл

## З Chat і MCP

[Chat](./chat-tab.md), Chat Heym Work, [інструмент MCP](./mcp-tab.md) `heym_chat` і [A2A](../reference/a2a.md) розглядають ваші vector stores як бази знань:

- **Поставити запитання** – Коли назва або опис store відповідає запитанню, наприклад «що наша політика повернення каже про цифрові товари?», Chat шукає в цьому store перед запуском workflow і відповідає з відповідних chunk, називаючи використані документи. Він може шукати до п'яти store за один крок і повідомляє, коли жоден із них не охоплює запитання
- **Перелік store і документів** – Запитайте, які бази знань ви маєте або які документи є в одній із них; Chat перелічує кожен документ із кількістю його chunk
- **Доступ** – Chat дістається до store, які ви володієте, і тих, що поширені з вами безпосередньо або через команду, і шукає в них через той самий search endpoint, що й Heym Work
- **Описи мають значення** – Кожного ходу Chat бачить назву та перші 200 символів опису до 50 store (решту він перелічує на запит), тож короткий опис того, що містить store, допомагає йому вибрати правильний

## Використання у Workflow

У [вузлі RAG](../nodes/rag-node.md) виберіть векторне сховище за назвою. Вузол отримує відповідні фрагменти та доповнює ними контекст LLM.

## Пов'язане

- [Вкладка Credentials](./credentials-tab.md) – Налаштування credential векторного сховища (Qdrant, Postgres або власні вбудовування)
- [Вузол RAG](../nodes/rag-node.md) – Довідка про вузол
- [Вкладка Workflows](./workflows-tab.md) – Створення workflow, що використовують RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Компактний посібник зі сторінок дашборду
