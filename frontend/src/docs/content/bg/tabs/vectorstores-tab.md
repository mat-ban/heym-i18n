# Раздел Векторни хранилища

Разделът **Векторни хранилища** управлява векторните хранилища, използвани от [RAG](../nodes/rag-node.md) възли. Създавайте хранилища, качвайте документи и ги споделяйте с екипа си.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Гледайте демонстрация на Векторни хранилища</a></p>

## Създаване на векторно хранилище

1. Натиснете **Ново векторно хранилище**
2. Въведете име и незадължително описание
3. Изберете **удостоверение** за векторно хранилище – *RAG: Qdrant + OpenAI* (външен Qdrant сървър), *RAG: Psql + OpenAI* (собствената Postgres база данни на Heym чрез pgvector) или *RAG: Custom Embeddings* (всеки OpenAI-съвместим endpoint за embeddings, насочен към един от двата backend-а). Удостоверението определя backend-а на хранилището.
4. По избор задайте персонализирано име на колекция (по подразбиране се генерира автоматично)
5. Запазете

> Backend-ът на хранилището се фиксира от неговото удостоверение към момента на създаване. В RAG възел падащото меню **Database** филтрира хранилищата до съответстващия backend.

## Качване на документи

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word документи** – тялото се чете по ред: абзаци, редове на таблици, контроли за съдържание и текстови полета. Проследените промени се броят за приети. Заглавки, долни колонтитули, бележки под линия и коментари се пропускат
- **Excel работни книги** – всеки лист се чете. Първият му непразен ред именува колоните, а всеки следващ ред става един chunk, `Column: value | Column: value`, както ред в CSV. Всеки chunk запазва своя `sheet` и номера си `row` така, както Excel ги показва. Колона без име се обозначава с буквата си, а формулите се четат като последната стойност, запазена от Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Обработка на дубликати** – Изберете да презапишете или пропуснете дублиращи се имена на файлове
- **Напредък** – Напредъкът на качването се показва по време на ingestion

Изображение без четим текст, Word документ или Excel работна книга без текст, аудио файл без реч и двоичен файл от друг тип се отхвърлят със съобщение.

## Управление на съдържанието

- **Преглед на елементи** – Вижте групите източници и броя документи за всяко хранилище. Качените файлове се групират
  под името на файла си; документи, които [RAG възел](../nodes/rag-node.md) е съхранил без собствен
  `source`, се групират под **Added workflow: _name_**, посочвайки workflow-а, който
  ги е записал
- **Изтриване на източници** – Премахнете конкретни файлове или групи източници от хранилище, включително
  всичко, добавено от даден workflow
- **Редактиране на хранилище** – Променете име, описание или удостоверение
- **Търсене** – `POST /api/vector-stores/{id}/search` с `query` (и `limit` от 1 до 20,
  по подразбиране 5) връща фрагментите, които търсенето на RAG възел би върнало, първо най-доброто съвпадение, всеки със своя
  резултат и източник. Екранът за RAG в Heym Work го използва за тестване на извличането

## Споделяне

Собственикът споделя store с потребители по имейл или с екип и избира разрешение за всяко споделяне:

| Разрешение | Какво може да прави потребителят |
|------------|----------------------|
| **Read** | Да вижда store-а и документите му, да го търси и да го използва в RAG операции `search` |
| **Write** | Всичко, което Read позволява, плюс качване на документи, изтриване на документи и chunk-ове, отхвърляне на неуспешни фонови качвания и изпълнение на RAG операции `insert`, `upsert` и `delete` |

Променете разрешението на споделяне от падащото меню в диалога или премахнете споделянето
Преименуването, изтриването и споделянето на store-а остават за собственика
Споделянията, създадени преди да съществуват разрешения, са **Read**
Потребител, който достига до store чрез няколко споделяния, получава най-силното
Споделените store-ове показват разрешението си на картата (**Shared · Read** или **Shared · Write**)
`POST /api/vector-stores/{id}/shares` и `/team-shares` приемат `permission` (`read` или `write`, по подразбиране `read`); повторното публикуване на съществуващ потребител или екип актуализира разрешението му

## От Chat и MCP

[Chat](./chat-tab.md), Chat на Heym Work, [MCP инструментът](./mcp-tab.md) `heym_chat` и [A2A](../reference/a2a.md) третират вашите vector stores като бази знания:

- **Задаване на въпрос** – Когато името или описанието на store пасват на въпрос, например „какво казва нашата политика за връщане относно цифровите стоки?“, Chat търси в този store, преди да изпълни workflow, и отговаря от съответстващите chunk-ове, като посочва използваните документи. Може да търси в до пет store-а в една стъпка и казва, когато никой от тях не покрива въпроса
- **Изброяване на store-ове и документи** – Попитайте какви бази знания имате или какви документи има в дадена; Chat изброява всеки документ с броя на chunk-овете му
- **Достъп** – Chat достига до store-овете, които притежавате, и тези, споделени с вас директно или чрез екип, и ги търси чрез същия endpoint за търсене като Heym Work
- **Описанията имат значение** – Всеки ход показва на Chat името и първите 200 знака от описанието на до 50 store-а (останалите изброява при заявка), така че кратко описание на съдържанието на store му помага да избере правилния

## Използване в Workflows

В [RAG възел](../nodes/rag-node.md) изберете векторното хранилище по име. Възелът извлича съответните части и допълва контекста на LLM с тях.

## Свързани

- [Раздел Удостоверения](./credentials-tab.md) – Настройка на удостоверения за векторни хранилища (Qdrant, Postgres или custom embeddings)
- [RAG възел](../nodes/rag-node.md) – Справка за възела
- [Раздел Workflows](./workflows-tab.md) – Създавайте workflows, които използват RAG
- [Контекстуална витрина](../reference/contextual-showcase.md) – Компактен наръчник за страниците на таблото
