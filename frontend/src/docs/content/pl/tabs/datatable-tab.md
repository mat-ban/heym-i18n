# Tabele danych

Zakładka **Tabele danych** umożliwia tworzenie i zarządzanie strukturalnymi tabelami danych bezpośrednio w Heym. Tabele mogą być wykorzystywane w workflow za pośrednictwem [węzła DataTable](../nodes/datatable-node.md) do programistycznych operacji CRUD.

<video src="/features/showcase/datatable.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/datatable.webm">▶ Obejrzyj demonstrację DataTable</a></p>

## Tworzenie tabeli

1. Przejdź do zakładki Tabele danych z poziomu dashboardu
2. Kliknij **Utwórz tabelę danych**
3. Wprowadź nazwę i opcjonalny opis
4. Dodaj kolumny za pomocą edytora kolumn

## Kolumny

Każda kolumna posiada:

| Właściwość | Opis |
|----------|-------------|
| Nazwa | Nazwa wyświetlana kolumny |
| Typ | `string`, `number`, `boolean`, `date` lub `json` |
| Wymagana | Czy nowe wiersze muszą mieć wartość w tej kolumnie. `null` i pusty tekst liczą się jako brak; `0` i `false` są wartościami |
| Unikalna | Czy wartości muszą być unikalne w obrębie wierszy |
| Wartość domyślna | Wypełniane automatycznie, gdy wiersz pomija tę kolumnę lub pozostawia pustą kolumnę wymaganą |

Kolumny można dodawać, edytować lub usuwać z nagłówka widoku szczegółów tabeli.

Reguły obowiązują przy dodawaniu wierszy, imporcie z CSV lub tworzeniu zbiorczym. Edycja wiersza sprawdza tylko wartości zmieniane przez edycję, więc wiersz, który już narusza regułę (np. zapisany przed włączeniem reguły), pozostaje edytowalny. Włączenie **Unique** dla kolumny lub zmiana typu kolumny unikalnej jest odrzucana, dopóki dwa wiersze mają w niej tę samą wartość, a komunikat wskazuje jedną z nich. Porównanie jest takie jak w wierszach: `1` i `1.0` to jedna liczba, a puste wartości i kolumny logiczne są pomijane.

## Generowanie kolumn za pomocą AI

Zamiast dodawać kolumny ręcznie, można opisać tabelę w języku naturalnym (lub wkleić przykładowy JSON) i pozwolić modelowi LLM zaproponować schemat. Oba punkty wejścia otwierają to samo okno dialogowe:

- **Generuj za pomocą AI** (nagłówek listy tabel danych) — tworzy zupełnie nową tabelę na podstawie opisu.
- **Kolumny AI** (widok szczegółów tabeli, obok kontrolek kolumn) — proponuje *nowe* kolumny do dołączenia do otwartej tabeli.

### Jak to działa

1. Wybierz **dane logowania LLM** oraz **model** (domyślnie pierwsze dane logowania LLM i jego najnowszy model).
2. Wpisz opis — na przykład *„Tabela książek z tytułem, autorem, liczbą stron i informacją, czy została przeczytana"* — lub wklej przykładowy JSON/schemat.
3. Kliknij **Generuj**. Model zwróci proponowany schemat.
4. Przejrzyj wygenerowane kolumny w edytowalnym formularzu: zmień **nazwę**, **typ**, **wartość domyślną**, **unikalność** oraz **notEmpty** (wymagana) dla każdej z nich, usuń niepotrzebne kolumny lub **Dodaj kolumnę** ręcznie. W przypadku nowej tabeli można również edytować zaproponowaną przez AI **nazwę** i **opis**.
5. Kliknij **Utwórz tabelę** (nowa tabela) lub **Dodaj kolumny** (istniejąca tabela), aby zapisać. Naciśnij **Esc**, aby w dowolnym momencie zamknąć okno dialogowe.

### Tylko dołączanie dla istniejących tabel

Podczas generowania kolumn dla istniejącej tabeli model widzi bieżące kolumny jako kontekst i proponuje **wyłącznie nowe** kolumny. Istniejące kolumny i ich dane nigdy nie są modyfikowane ani usuwane — wygenerowane kolumny są dołączane. Zduplikowane nazwy (bez rozróżniania wielkości liter) są automatycznie odrzucane.

> Wymagane są dane logowania LLM (OpenAI, Google lub Custom). Jeśli ich brak, należy najpierw dodać je w Ustawieniach.

## Zarządzanie wierszami

- **Dodaj wiersz**: Kliknij przycisk dodawania, aby utworzyć nowy wiersz
- **Edycja w miejscu**: Kliknij dwukrotnie dowolną komórkę, aby edytować jej wartość. Naciśnij Enter lub kliknij poza komórką, aby zapisać, Escape, aby anulować
- **Usuń wiersz**: Użyj menu akcji wiersza, aby usunąć wiersz
- **Paginacja**: Wiersze wyświetlane są po 25 na stronę z nawigacją stron

## Import/Eksport CSV

### Import
1. Kliknij **Importuj CSV** w widoku szczegółów tabeli
2. Wybierz plik CSV do przesłania
3. Przejrzyj pierwsze 5 wierszy i mapowanie kolumn
4. Zielone kolumny są dopasowane do istniejących kolumn tabeli; żółte są niedopasowane
5. Kliknij Importuj, aby zbiorczo wstawić wiersze

### Eksport
Kliknij **Eksportuj CSV**, aby pobrać wszystkie wiersze jako plik CSV.

## Udostępnianie

Udostępniaj tabele innym użytkownikom lub zespołom:

1. Otwórz okno udostępniania z widoku szczegółów tabeli
2. Dodaj użytkowników według adresu e-mail z uprawnieniem **odczytu** lub **zapisu**
3. Dodaj zespoły z uprawnieniem **odczytu** lub **zapisu**
4. Użytkownicy z uprawnieniami tylko do odczytu mogą przeglądać dane; użytkownicy z prawami zapisu mogą modyfikować wiersze i kolumny. Zmiana nazwy tabeli, zmiana jej opisu oraz zarządzanie udostępnieniami pozostają dostępne wyłącznie dla właściciela.

## Tworzenie tabel z poziomu Asystenta AI

[Asystent AI](../reference/ai-assistant.md#data-tables) canvasu, [Chat](./chat-tab.md) oraz narzędzie `heym_chat` w [zakładce MCP](./mcp-tab.md) mogą wybrać jedną z Twoich tabel dla tworzonego workflow lub utworzyć nową. Proponują nazwę oraz kolumny i tworzą tabelę po przesłaniu karty pytań. Asystent canvasu konfiguruje węzły workflow na podstawie metadanych tabeli. Chat oraz `heym_chat` mogą także przeglądać wiersze, dodawać lub usuwać kolumny oraz bezpośrednio wstawiać, aktualizować lub usuwać wiersze. Wystarczy podać nazwę tabeli lub link do tej zakładki. Zapis wymaga uprawnień właściciela lub bezpośredniego/zespołowego prawa do **zapisu**. Dodawanie kolumn zachowuje istniejące dane; usunięcie kolumn kasuje ich wartości z każdego wiersza. Usunięcie kolumn oraz wyczyszczenie wszystkich wierszy wymaga potwierdzenia, podobnie jak w tej zakładce.

## Wykorzystanie w workflow

[Węzeł DataTable](../nodes/datatable-node.md) łączy tabele z workflow. Operacje obejmują find, getAll, getById, insert, update, remove oraz upsert. Dane logowania nie są wymagane.

## Tabela kosztów LLM (tabela systemowa)

Przypięta sekcja **Tabele systemowe** pojawia się nad tabelami utworzonymi przez użytkownika i zawiera jeden wpis: **Tabela kosztów LLM**. Jest to widok o stałym schemacie, edytowalny per użytkownik, zawierający ceny poszczególnych modeli wykorzystywane przez wykresy kosztów w [Wykonaniach](./traces-tab.md).

### Skąd pochodzą dane

Heym utrzymuje globalną tabelę cen poszczególnych modeli, wypełnianą z publicznego endpointu cenowego Helicone (`https://www.helicone.ai/api/llm-costs`). Synchronizacja uruchamiana jest w tle przy pierwszym otwarciu tabeli lub Wykonań i jest ograniczona do jednego pobrania na 24 godziny. Naciśnij **Odśwież**, aby wymusić natychmiastową ponowną synchronizację. Modele usunięte z listy źródłowej Helicone nie są usuwane lokalnie, dzięki czemu historyczne wyszukiwania kosztów pozostają stabilne.

### Schemat (kolumny tylko do odczytu)

| Kolumna | Znaczenie |
|---|---|
| Provider | `ANTHROPIC`, `OPENAI`, `GOOGLE`, … (informacyjnie, używane przez Helicone) |
| Model | Identyfikator modelu dopasowywany do `trace.model` |
| Op | Operator dopasowania: `equals`, `startsWith` lub `includes` |
| Input $/1M | USD za 1 milion tokenów promptu |
| Output $/1M | USD za 1 milion tokenów uzupełnienia |
| Source | `helicone`, `seed` lub `user` |
### Dostosowywanie cen

- **Edytuj wiersz**, aby nadpisać jego ceny. Nadpisanie jest przypisane do użytkownika i oznaczone plakietką `Customized`; przyszłe synchronizacje Helicone pozostawiają je bez zmian.
- **Reset to default** usuwa nadpisanie i przywraca globalną wartość dla danego wiersza.
- **Add Custom Model** otwiera okno dialogowe umożliwiające utworzenie wiersza widocznego tylko dla użytkownika (na przykład prywatnego modelu dostrojonego, którego Helicone nie wymienia). Wiersze niestandardowe są oznaczone jako `User added`, a ich usunięcie powoduje całkowite ich skasowanie.

### Dopasowywanie do śladów

Gdy pulpit Traces oblicza koszt, dopasowuje każdy `trace.model` do:

1. Nadpisań użytkownika (dokładne dopasowanie nazwy modelu) w pierwszej kolejności
2. W przeciwnym razie do tabeli globalnej — dopasowanie dokładne `equals` ma priorytet nad `startsWith`/`includes`; remisy w obrębie tego samego operatora rozstrzygane są przez najdłuższy pasujący prefiks/podciąg modelu

Jeśli żaden wiersz nie pasuje, model zostaje wymieniony w powiadomieniu **Unpriced models** na stronie Traces; jego wkład w koszt wynosi zero, dopóki nie zostanie dodany wiersz niestandardowy lub nadpisany istniejący.

## Powiązane

- [Węzeł DataTable](../nodes/datatable-node.md) — dokumentacja węzła Workflow
- [Karta Traces](./traces-tab.md) — wykorzystuje tabelę kosztów LLM do wyświetlania wykresu kołowego kosztów i kart KPI
- [Węzeł Grist](../nodes/grist-node.md) — alternatywa dla zewnętrznego arkusza kalkulacyjnego
- [Karta Zmienne](./global-variables-tab.md) — alternatywa dla przechowywania klucz-wartość
## Wyszukiwanie

Użyj pola wyszukiwania nad listą tabel lub naciśnij **Ctrl+F** (lub **Cmd+F**), aby filtrować tabele według nazwy lub opisu w trakcie pisania. Naciśnij **Escape**, aby wyczyścić wyszukiwanie.
