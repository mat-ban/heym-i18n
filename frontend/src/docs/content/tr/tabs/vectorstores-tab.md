# Vectorstores Sekmesi

**Vectorstores** sekmesi, [RAG](../nodes/rag-node.md) düğümleri tarafından kullanılan vector store'ları yönetir. Store oluşturun, doküman yükleyin ve bunları ekibinizle paylaşın.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Vectorstores demosunu izleyin</a></p>

## Vector Store Oluşturma

1. **New Vector Store** seçeneğine tıklayın
2. Bir ad ve isteğe bağlı açıklama girin
3. Bir vector store **credential**'ı seçin – *RAG: Qdrant + OpenAI* (harici Qdrant sunucusu), *RAG: Psql + OpenAI* (pgvector aracılığıyla Heym'in kendi Postgres veritabanı) veya *RAG: Custom Embeddings* (her iki backend'i de hedefleyebilen, OpenAI uyumlu herhangi bir embedding endpoint'i). Credential, store'un backend'ini belirler.
4. İsteğe bağlı olarak özel bir collection adı belirleyin (varsayılan olarak otomatik oluşturulur)
5. Kaydedin

> Bir store'un backend'i, oluşturulma anında credential'ı tarafından sabitlenir. Bir RAG düğümünde, **Database** açılır menüsü store'ları eşleşen backend'e göre filtreler.

## Doküman Yükleme

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word belgeleri** – gövde sırayla okunur: paragraflar, tablo satırları, içerik denetimleri ve metin kutuları. İzlenen değişiklikler kabul edilmiş sayılır. Üst bilgiler, alt bilgiler, dipnotlar ve yorumlar dışarıda bırakılır
- **Excel çalışma kitapları** – her çalışma sayfası okunur. İlk boş olmayan satırı sütunları adlandırır ve sonraki her satır bir CSV satırı gibi tek bir chunk olur, `Column: value | Column: value`. Her chunk, Excel'in gösterdiği şekilde `sheet` ve `row` numarasını korur. Adı olmayan bir sütun harfiyle anılır ve formüller Excel'in son kaydettiği değer olarak okunur
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready

Okunabilir metni olmayan bir görsel, metni olmayan bir Word belgesi veya Excel çalışma kitabı, konuşması olmayan bir ses dosyası ve başka türde bir ikili dosya bir mesajla reddedilir.

## İçeriği Yönetme

- **Öğeleri görüntüleme** – Store başına kaynak gruplarını ve doküman sayılarını görün. Yüklenen dosyalar
  dosya adları altında gruplanır; bir [RAG düğümünün](../nodes/rag-node.md) kendi `source`'u olmadan
  kaydettiği dokümanlar **Added workflow: _name_** altında gruplanır ve bunları yazan workflow'un
  adını taşır
- **Kaynakları silme** – Belirli dosyaları veya kaynak gruplarını bir store'dan kaldırın; bir workflow'un
  eklediği her şey dahil
- **Store'u düzenleme** – Adı, açıklamayı veya credential'ı değiştirin
- **Arama** – Bir `query` (ve 1 ile 20 arasında bir `limit`, varsayılan 5) ile `POST /api/vector-stores/{id}/search`,
  bir RAG düğümünün aramasının döndüreceği parçaları (chunk) en iyi eşleşme ilk sırada olacak şekilde, her birinin
  puanı ve kaynağıyla birlikte döndürür. Heym Work'ün RAG ekranı, geri getirmeyi test etmek için bunu kullanır

## Paylaşım

Sahip, bir store'u kullanıcılarla e-posta yoluyla veya bir ekiple paylaşır ve her paylaşım için bir izin seçer:

| İzin | Kullanıcının yapabilecekleri |
|------------|----------------------|
| **Read** | Store'u ve belgelerini görmek, içinde arama yapmak ve RAG `search` işlemlerinde kullanmak |
| **Write** | Read'in izin verdiği her şey, ayrıca belge yüklemek, belgeleri ve chunk'ları silmek, başarısız arka plan yüklemelerini yok saymak ve RAG `insert`, `upsert` ve `delete` işlemlerini çalıştırmak |

Bir paylaşımın iznini iletişim kutusundaki açılır menüden değiştirin veya paylaşımı kaldırın
Store'u yeniden adlandırma, silme ve paylaşma sahibinde kalır
İzinler ortaya çıkmadan önce oluşturulan paylaşımlar **Read**'dir
Bir store'a birden çok paylaşım üzerinden ulaşan kullanıcı en güçlü olanı alır
Paylaşılan store'lar iznini kartta gösterir (**Shared · Read** veya **Shared · Write**)
`POST /api/vector-stores/{id}/shares` ve `/team-shares` `permission` kabul eder (`read` veya `write`, varsayılan `read`); mevcut bir kullanıcı veya ekibin yeniden gönderilmesi iznini günceller

## Chat ve MCP'den

[Chat](./chat-tab.md), Heym Work Chat'i, `heym_chat` [MCP aracı](./mcp-tab.md) ve [A2A](../reference/a2a.md) vector store'larınızı bilgi tabanları olarak ele alır:

- **Soru sorma** – Bir store'un adı veya açıklaması bir soruya uyduğunda, örneğin "iade politikamız dijital ürünler hakkında ne diyor?", Chat bir workflow çalıştırmadan önce o store'da arama yapar ve eşleşen chunk'lardan yanıtlar, kullandığı belgeleri adlandırır. Tek adımda en fazla beş store'da arama yapabilir ve hiçbiri soruyu kapsamadığında bunu belirtir
- **Store'ları ve belgeleri listeleme** – Hangi bilgi tabanlarınız olduğunu veya birinde hangi belgeler bulunduğunu sorun; Chat her belgeyi chunk sayısıyla listeler
- **Erişim** – Chat sahip olduğunuz store'lara ve doğrudan veya bir ekip aracılığıyla sizinle paylaşılanlara erişir ve bunları Heym Work ile aynı search endpoint'i üzerinden arar
- **Açıklamalar önemlidir** – Her turda Chat en fazla 50 store'un adını ve açıklamasının ilk 200 karakterini görür (geri kalanını istendiğinde listeler), bu nedenle bir store'un ne içerdiğine dair kısa bir açıklama doğru olanı seçmesine yardımcı olur

## Workflow'larda Kullanma

Bir [RAG düğümünde](../nodes/rag-node.md), vector store'u adına göre seçin. Düğüm, ilgili chunk'ları alır ve LLM context'ini bunlarla zenginleştirir.

## İlgili

- [Credentials Sekmesi](./credentials-tab.md) – Vector store credential kurulumu (Qdrant, Postgres veya özel embeddings)
- [RAG Düğümü](../nodes/rag-node.md) – Düğüm referansı
- [Workflows Sekmesi](./workflows-tab.md) – RAG kullanan workflow'lar oluşturun
- [Contextual Showcase](../reference/contextual-showcase.md) – Dashboard yüzeyleri için kompakt sayfa kılavuzu
