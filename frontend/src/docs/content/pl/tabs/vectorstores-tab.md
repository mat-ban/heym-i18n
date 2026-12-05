# Zakładka Magazyny wektorowe

Zakładka **Magazyny wektorowe** zarządza magazynami wektorowymi używanymi przez węzły [RAG](../nodes/rag-node.md). Twórz magazyny, przesyłaj dokumenty i udostępniaj je zespołowi.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Obejrzyj demonstrację Magazynów wektorowych</a></p>

## Tworzenie magazynu wektorowego

1. Kliknij **Nowy magazyn wektorowy**
2. Wprowadź nazwę i opcjonalny opis
3. Wybierz **dane logowania** magazynu wektorowego – *RAG: Qdrant + OpenAI* (zewnętrzny serwer Qdrant), *RAG: Psql + OpenAI* (własna baza danych Postgres Heym z rozszerzeniem pgvector) lub *RAG: Custom Embeddings* (dowolny endpoint embeddingów zgodny z OpenAI, kierowany do wybranego backendu). Dane logowania określają backend magazynu.
4. Opcjonalnie ustaw niestandardową nazwę kolekcji (domyślnie generowana automatycznie)
5. Zapisz

> Backend magazynu jest ustalany przez jego dane logowania w momencie tworzenia. W węźle RAG lista rozwijana **Database** filtruje magazyny do pasującego backendu.

## Przesyłanie dokumentów

- **Przesyłanie plików** – Przeciągnij i upuść lub wybierz pliki (PDF, TXT itp.)
- **Obsługa duplikatów** – Wybierz nadpisanie lub pominięcie zduplikowanych nazw plików
- **Postęp** – Postęp przesyłania jest wyświetlany podczas przetwarzania
- **Dokumenty Word** – treść jest czytana w kolejności: akapity, wiersze tabel, kontrolki zawartości i pola tekstowe. Śledzone zmiany liczą się jako zaakceptowane. Nagłówki, stopki, przypisy i komentarze są pomijane
- **Skoroszyty Excel** – czytany jest każdy arkusz. Jego pierwszy niepusty wiersz nazywa kolumny, a każdy kolejny wiersz staje się jednym fragmentem, `Column: value | Column: value`, jak wiersz CSV. Każdy fragment zachowuje swój `sheet` i numer `row` tak, jak pokazuje je Excel. Kolumna bez nazwy jest oznaczana swoją literą, a formuły są czytane jako ostatnia wartość zapisana przez Excel

Obraz bez czytelnego tekstu, dokument Word lub skoroszyt Excel bez tekstu, plik audio bez mowy oraz plik binarny innego typu są odrzucane z komunikatem.

## Zarządzanie zawartością

- **Wyświetlanie elementów** – Zobacz grupy źródeł i liczbę dokumentów w każdym magazynie. Przesłane pliki są grupowane
  pod nazwą pliku; dokumenty zapisane przez [węzeł RAG](../nodes/rag-node.md) bez własnego
  `source` są grupowane pod **Added workflow: _nazwa_**, wskazując workflow, który
  je zapisał
- **Usuwanie źródeł** – Usuń określone pliki lub grupy źródeł z magazynu, w tym
  wszystko, co dodał dany workflow
- **Edycja magazynu** – Zmień nazwę, opis lub dane logowania
- **Wyszukiwanie** – `POST /api/vector-stores/{id}/search` z parametrem `query` (oraz `limit` od 1 do 20,
  domyślnie 5) zwraca fragmenty, które zwróciłoby wyszukiwanie węzła RAG, od najlepszego dopasowania, każdy z jego
  wynikiem i źródłem. Ekran RAG w Heym Work używa tego do testowania wyszukiwania

## Udostępnianie

Właściciel udostępnia magazyn użytkownikom przez e-mail lub zespołowi i wybiera uprawnienie dla każdego udostępnienia:

| Uprawnienie | Co użytkownik może robić |
|------------|----------------------|
| **Read** | Wyświetlać magazyn i jego dokumenty, przeszukiwać go i używać w operacjach RAG `search` |
| **Write** | Wszystko, co pozwala Read, plus przesyłanie dokumentów, usuwanie dokumentów i fragmentów, odrzucanie nieudanych przesyłań w tle oraz wykonywanie operacji RAG `insert`, `upsert` i `delete` |

Zmienić uprawnienie udostępnienia z listy rozwijanej w oknie lub usunąć udostępnienie
Zmiana nazwy, usuwanie i udostępnianie magazynu pozostają przy właścicielu
Udostępnienia utworzone przed wprowadzeniem uprawnień są **Read**
Użytkownik, który dociera do magazynu przez kilka udostępnień, otrzymuje najsilniejsze
Udostępnione magazyny pokazują uprawnienie na karcie (**Shared · Read** lub **Shared · Write**)
`POST /api/vector-stores/{id}/shares` i `/team-shares` przyjmują `permission` (`read` lub `write`, domyślnie `read`); ponowne opublikowanie istniejącego użytkownika lub zespołu aktualizuje jego uprawnienie

## Z Chatu i MCP

[Chat](./chat-tab.md), Chat Heym Work, [narzędzie MCP](./mcp-tab.md) `heym_chat` i [A2A](../reference/a2a.md) traktują Twoje vector stores jako bazy wiedzy:

- **Zadawanie pytania** – Gdy nazwa lub opis magazynu pasuje do pytania, na przykład „co nasza polityka zwrotów mówi o produktach cyfrowych?”, Chat przeszukuje ten magazyn przed uruchomieniem workflow i odpowiada na podstawie pasujących fragmentów, wskazując użyte dokumenty. Może przeszukać do pięciu magazynów w jednym kroku i mówi o tym, gdy żaden nie obejmuje pytania
- **Wyświetlanie magazynów i dokumentów** – Zapytaj, jakie masz bazy wiedzy lub jakie dokumenty znajdują się w danej bazie; Chat wymienia każdy dokument wraz z liczbą fragmentów
- **Dostęp** – Chat dociera do magazynów, których jesteś właścicielem, oraz udostępnionych Ci bezpośrednio lub przez zespół, i przeszukuje je przez ten sam endpoint wyszukiwania co Heym Work
- **Opisy mają znaczenie** – W każdej turze Chat widzi nazwę i pierwsze 200 znaków opisu maksymalnie 50 magazynów (pozostałe wymienia na żądanie), więc krótki opis zawartości magazynu pomaga mu wybrać właściwy

## Używanie w workflow

W [węźle RAG](../nodes/rag-node.md) wybierz magazyn wektorowy po nazwie. Węzeł pobiera odpowiednie fragmenty i wzbogaca kontekst LLM o ich treść.

## Powiązane

- [Zakładka Dane logowania](./credentials-tab.md) – Konfiguracja danych logowania magazynu wektorowego (Qdrant, Postgres lub niestandardowe embeddingi)
- [Węzeł RAG](../nodes/rag-node.md) – Dokumentacja węzła
- [Zakładka Workflows](./workflows-tab.md) – Twórz workflow korzystające z RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Zwięzły przewodnik po stronach panelu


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
