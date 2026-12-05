# Zakładka MCP / A2A / A2A

Zakładka **MCP** służy do konfiguracji integracji z Model Context Protocol (MCP), oraz jako serwery [Agent2Agent](https://github.com/google/A2A) (A2A 1.0), którym inne agenty mogą delegować zadania. MCP pozwala klientom AI (Claude, ChatGPT, Gemini, Cursor oraz dowolnym narzędziom zgodnym z MCP) wywoływać workflow Heym jako narzędzia.

Heym obsługuje dwa tryby: **serwer domyślny**, który udostępnia wszystkie workflow z włączonym MCP pod jednym endpointem, oraz **serwery nazwane**, które nadają każdej logicznej grupie workflow własny dedykowany URL i klucz API.

Oba tryby mogą udostępniać dwa rodzaje narzędzi: pojedyncze **workflow** oraz **narzędzie czatu Heym** — cały mechanizm [zakładki Chat](./chat-tab.md) ukryty za jednym narzędziem `heym_chat`.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Obejrzyj demonstrację MCP</a></p>

## Domyślny serwer MCP

Serwer domyślny jest zawsze dostępny pod adresem `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Wszystkie workflow z włączonym MCP pojawiają się tutaj jako narzędzia.

### Klucz API MCP

- Klucze są przechowywane jako skróty SHA-256, dlatego Heym nie może wyświetlić istniejącego klucza. Zakładka informuje jedynie, czy klucz został ustawiony, a nie jaki jest.
- **Generate** / **Regenerate** – Nowy klucz jest wyświetlany jednorazowo, zaraz po utworzeniu. Należy go wtedy skopiować; ponowne załadowanie zakładki trwale go ukryje.
- Klucz ten służy do łączenia Claude Desktop, Cursor oraz innych klientów MCP z Heym
- Klucz został utracony? Należy go wygenerować ponownie. Poprzedni klucz natychmiast przestaje działać.

### Metody połączenia

- **API Key** – Klucz API MCP służy do połączeń programistycznych. Zakładka umożliwia skopiowanie gotowej konfiguracji JSON i zawiera przycisk **Add to Cursor** do konfiguracji Cursor jednym kliknięciem.
- **Claude** – Zakładka wyświetla URL serwera MCP oraz kroki konfiguracji dla Claude. Pola OAuth Client ID i Secret należy pozostawić puste; Claude rejestruje się automatycznie i uwierzytelnia przez Heym OAuth.
- **ChatGPT** – Zakładka wyświetla adres URL serwera MCP oraz kroki konfiguracji aplikacji ChatGPT. Włącz tryb deweloperski, utwórz aplikację z tym adresem URL i wybierz OAuth; ChatGPT zarejestruje się automatycznie.
- **Gemini** – Zakładka wyświetla adres URL serwera MCP oraz kroki konfiguracji niestandardowej aplikacji Gemini: w gemini.google.com przejdź do **Settings → Connected Apps → Add a custom app**, wklej adres URL i pozostaw sekcję **Advanced features** zamkniętą; Gemini zarejestruje się automatycznie i uwierzytelni przez Heym OAuth. Po połączeniu Heym działa również w aplikacji mobilnej Gemini.

### Przełącznik MCP dla workflow

Każdy workflow może być udostępniony jako narzędzie MCP:

- **Enable** – Narzędzia workflow stają się dostępne dla wszystkich klientów połączonych z serwerem domyślnym
- **Disable** – Workflow nie jest udostępniany

Karty workflow pokazują opis oraz podgląd nazw pól wejściowych, dzięki czemu można sprawdzić, czego oczekuje każde narzędzie, przed jego włączeniem.

Nazwa narzędzia workflow to jego nazwa zapisana małymi literami, ze spacjami i myślnikami zamienionymi na podkreślenia i pozostałą interpunkcją usuniętą: „Invoice sync” staje się `invoice_sync`. Gdy dwa udostępnione workflow mają tę samą nazwę, każde nadal otrzymuje własne narzędzie: jedno zachowuje zwykłą nazwę, a pozostałe dostają `_2`, `_3` i tak dalej. Twoje własne workflow mają pierwszeństwo przed udostępnionymi Tobie (na serwerze o nazwie — te należące do właściciela serwera), a w obrębie każdej grupy najpierw liczy się najstarszy. Workflow o wyższym priorytecie może jednak przejąć zwykłą nazwę: starszy własny workflow przemianowany na tę nazwę albo starszy udostępniony, gdy zwykła nazwa należała do innego udostępnionego. Workflow, którego nazwa staje się jedną z własnych nazw narzędzi Heym, `heym_chat` lub `heym_execution_status`, zaczyna od `_2`. Nadawaj udostępnianym workflow różne nazwy, gdy klienci wywołują je po nazwie.

### Uruchomienia w kolejce i heym_execution_status

Workflow z [limitem współbieżności](../reference/webhooks.md#concurrency-limit-and-queued-runs) może być zajęty, gdy klient go wywołuje. Wywołanie natychmiast zwraca wynik, który nie jest błędem:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Klient odpytuje narzędzie `heym_execution_status` za pomocą tego identyfikatora `execution_id`. Zwraca ono ten sam format co [URL statusu](../reference/webhooks.md#status-url): `queued` z aktualną pozycją, `running`, a następnie `success` lub `error` wraz z wynikami. W przypadku workflow z [zaszyfrowaną historią uruchomień](../reference/run-history-encryption.md) wynik w kolejce zawiera także `run_token`; przekaż go do `heym_execution_status` jako `run_token`, aby otrzymać dane wyjściowe, które w przeciwnym razie wracają jako `null` z `encrypted: true`. Znajduje ono wyłącznie uruchomienia tych workflows, które udostępnia ten sam serwer. Narzędzie jest wymienione na domyślnym serwerze oraz na każdym serwerze o nazwie własnej tylko wtedy, gdy przynajmniej jeden z jego workflows ma ustawiony limit współbieżności. Gdy kolejka jest pełna, wywołanie zwraca błąd „Concurrency queue is full”.
## Agent Heym

Sekcja **Heym Capabilities** zamienia mechanizm zakładki Chat w jedno narzędzie MCP o nazwie `heym_chat`. Można je włączyć na serwerze domyślnym, na dowolnym serwerze nazwanym lub na obu — każda powierzchnia ma własny przełącznik i wybór modelu.

Gdy narzędzie jest włączone, `heym_chat` pojawia się w `tools/list` obok narzędzi workflow. Klient MCP wysyła jedną wiadomość w języku naturalnym, a mechanizm Heym przejmuje zadanie, dysponując tymi samymi możliwościami co zakładka Chat:

- Tworzenie workflow, testowe uruchamianie go z przykładowymi danymi wejściowymi, naprawianie błędów i kończenie po pomyślnym przebiegu (zobacz [Tryb budowania](#build-mode))
- Inspekcja i uruchamianie istniejących workflow
- Raportowanie analityki, ostatnich wykonań oraz nadchodzących harmonogramów cron
- Wyjaśnianie, gdzie workflowy zawodzą i dlaczego działają powoli: workflowy z największą liczbą uruchomień, błędów i najwolniejsze, a także typy węzłów z największym czasem, błędami i wywołaniami w ciągu ostatnich 1, 3 lub 6 godzin, 24 godzin, 7 lub 30 dni bądź w całym okresie
- Raportowanie historii uruchomień jednego workflow: ile razy został uruchomiony, liczby statusów, kiedy był uruchamiany, a na żądanie — dane wejściowe, wyjściowe oraz błędy poszczególnych węzłów pojedynczego uruchomienia
- Raportowanie, co dzieje się w danej chwili: ile wykonań jest aktywnych, ich nazwy workflow, jak długo każde trwa, na którym węźle się obecnie znajduje oraz link do uruchomienia na żywo
- Odczytuj boards, kolumny i szczegóły kart bezpośrednio za pomocą narzędzi board i twórz karty na żądanie. Zobacz [kartę Board](./board-tab.md).
- Wyświetlanie dashboardów (stron Heym Work) i ich widgetów, sprawdzanie, na którym dashboardzie znajduje się dany workflow, dodawanie nowego widgetu i budowanie jego workflowu, umieszczanie istniejącego workflowu jako widgetu, zmiana nazwy lub usuwanie widgetów oraz porządkowanie układu (patrz [Dashboard › Z poziomu Chat i MCP](./dashboard-tab.md#from-chat-and-mcp))
- Inspekcja tabel danych i wierszy, tworzenie tabel, dodawanie lub usuwanie kolumn, wstawianie, aktualizowanie lub usuwanie wierszy oraz łączenie tabel w workflowach
- Wyświetlaj swoje bazy wiedzy ([vector stores](./vectorstores-tab.md)) i dokumenty w każdej z nich oraz odpowiadaj na pytania na podstawie ich treści z dokumentami źródłowymi: gdy nazwa lub opis bazy wiedzy pasuje do pytania, `heym_chat` przeszukuje ją przed uruchomieniem workflow
- Tworzenie, edycja i uruchamianie zestawów ewaluacji promptów i agentów ([Eval suites](./evals-tab.md#from-chat-and-mcp)), w tym linii bazowej agenta: raportowanej, zbudowanej z uruchomień lub podanej liczbowo. Wynik zawiera link Evals każdego zapisanego zestawu.
- Tworzenie lub aktualizowanie danych logowania na dedykowanej stronie Heym (zobacz [Dane logowania](#dane-logowania))
- Odczyt zespołów i zmiennych globalnych oraz przeszukiwanie dokumentacji
- Gdy [Heym Work](../reference/heym-work.md) jest połączony, odpowiadaj z niego jako Ty: zakątki Twojego świata i ich tabele danych, liczba Twoich flows i sposób ich ostatniego uruchomienia, Twoje skills z liczbami i szczegółami, wyszukiwania Discover i ich wyniki, uruchamianie nowego wyszukiwania Discover oraz przeszukiwanie dokumentacji Heym Work (zobacz [Chat › Pytanie o Heym Work](./chat-tab.md#pytanie-o-heym-work))
- Zatwierdzanie, edycja lub odrzucanie oczekujących przeglądów human-in-the-loop

Możliwości dodane później do zakładki Chat stają się automatycznie dostępne przez `heym_chat` — nie ma osobnego przełącznika dla każdej możliwości, który trzeba synchronizować.

Możliwości te działają wewnątrz `heym_chat`: `tools/list` pokazuje `heym_chat` i narzędzia Twoich workflowów, nigdy wewnętrzne narzędzia czatu, takie jak te z zestawów ewaluacyjnych.

### Tryb budowania

`heym_chat` zawsze uruchamia silnik czatu w trybie budowania (build mode). W jednym wywołaniu asystent może zapisać nowy workflow, uruchomić go z realistycznymi przykładowymi danymi wejściowymi, odczytać raport z wykonania, naprawić to, co się nie powiodło, i uruchomić go ponownie — maksymalnie do pięciu uruchomień testowych na wywołanie. Gdy ostatnie uruchomienie ostatnio zapisanej wersji zakończy się powodzeniem, asystent kończy pracę jednozdaniowym podsumowaniem, a odpowiedź kończy się komunikatem `Verified: the latest test run of the saved workflow passed.`

Gdy wywołanie tworzy lub edytuje workflow, odpowiedź zawiera pełny link do edytora dla każdego z nich, na przykład `https://heym.example.com/workflows/<id>`, a linki w odpowiedzi asystenta są również pełnymi odnośnikami. Używają one skonfigurowanego adresu Heym (`FRONTEND_URL`) i otwierają się dla użytkowników zalogowanych w Heym, którzy mają uprawnienia do tego workflow.

- Uruchomienia testowe to prawdziwe uruchomienia. Ich efekty uboczne faktycznie występują i pojawiają się w historii wykonań workflow tak samo jak każde inne uruchomienie.
- Zapisy korzystają ze ścieżki edytora: zmiana grafu zachowuje poprzednią wersję grafu w historii edycji (**Edit History**) danego workflow.
- Aby zmodyfikować wcześniej zbudowany workflow, kontynuuj wątek z tym samym `conversation_id`. Asystent zaktualizuje ten workflow zamiast tworzyć nowy i zmodyfikuje wyłącznie te workflow, które masz uprawnienia edytować.
- Gdy limit pięciu uruchomień testowych zostanie wyczerpany, asystent zatrzymuje się i wyjaśnia, co nadal powoduje błąd.

Tabele danych działają inaczej. Tabela nie zawiera żadnych sekretów, dlatego `heym_chat` może wyświetlać tabele, pytać, której z nich powinien użyć workflow, oraz tworzyć nową tabelę wraz z jej kolumnami. Nigdy nie odczytuje ani nie zapisuje wierszy.

### Dane logowania

`heym_chat` widzi dane logowania należące do użytkownika oraz te mu udostępnione, według nazwy i typu, w taki sam sposób jak zakładka Chat. Gdy tworzony workflow wymaga danych logowania, pyta w wyniku, których z nich użyć. Odpowiedz, podając ten sam `conversation_id`.

Aby dodać dane logowania lub zaktualizować własne, asystent otwiera formularz danych logowania Heym na stronie `/credentials/setup/<id>`. Logujesz się tam do Heym, wprowadzasz klucz lub łączysz konto i zapisujesz. Wartość trafia bezpośrednio do Heym: klient MCP i jego model poznają tylko nazwę i typ danych logowania. Nie wklejaj kluczy do klienta MCP; poproś o formularz.

| Klient | Zachowanie |
|--------|------------|
| Obsługuje elicitację URL MCP | Klient prosi o otwarcie strony Heym. Wywołanie czeka na wypełnienie formularza (do 10 minut), a następnie kontynuuje z nowymi danymi logowania. |
| Dowolny inny | Wynik zawiera link i prosi klienta o ponowne wywołanie `heym_chat` z `wait_for_credential_form`. To wywołanie czeka do 5 minut na wypełnienie formularza, po czym wznawia rozmowę. Jeśli klient nie czeka, zapisz formularz i odpowiedz z tym samym `conversation_id`; kolejne wywołanie rozpozna zapisany formularz i utworzone dane logowania. |

Strona otwiera się tylko dla konta Heym, które zapoczątkowało żądanie, więc przekazany link jest bezużyteczny dla innych. Formularz pozostaje aktywny przez 24 godziny i można go odrzucić ze strony. Po zapisaniu lub odrzuceniu krok w konwersacji w zakładce Chat wyświetla wynik.


### Pamięć agenta

Poproś `heym_chat` o dodanie wiedzy do agenta, na przykład: „Dodaj te fakty produktowe do pamięci agenta pomocy technicznej: …”. Tekst jest wstawiany do [grafu pamięci trwałej](../reference/agent-persistent-memory.md) tego agenta przy użyciu jego własnych danych logowania i modelu, tak jak **AI insert** w edytorze grafu, maksymalnie 24 000 znaków na wstawienie. Jeśli pamięć trwała agenta jest wyłączona, ten sam krok włącza ją jako zwykły zapis, zachowany w Edit History workflow.

Gdy Twoja wiadomość już zawiera wiedzę, jest wstawiana od razu. Gdy nie, na przykład „Włącz pamięć agenta pomocy technicznej, chcę dodać kilka faktów”, Heym pyta, co wstawić:

| Klient | Co się dzieje |
|--------|--------------|
| Obsługuje elicitation formularzy MCP | Klient pokazuje pole swobodnego tekstu wskazujące workflow, agenta i informację, czy pamięć zostanie włączona. Wywołanie czeka do pięciu minut; wpisany tekst zostanie wstawiony. Odmowa lub pozostawienie pustego pola niczego nie zmienia. |
| Wszystko inne | Wynik zawiera pytanie. Odpowiedz tekstem i tym samym `conversation_id`, a asystent go wstawi. |

Wstawienie wymaga uprawnień zapisu do workflow, a agent potrzebuje danych logowania i modelu.

### Dane logowania i model

`heym_chat` uruchamia mechanizm na koncie Heym, dlatego wymaga własnych danych logowania do LLM:

| Pole | Zachowanie |
|-------|----------|
| **Credential** | Należy wybrać dowolne dane logowania OpenAI, Google lub Custom, do których istnieje dostęp. Wstępnie wypełniane na podstawie preferowanych danych logowania w [Settings](../reference/user-settings.md), gdy żadne nie zostały wybrane. |
| **Model** | Ładowany z wybranych danych logowania. Wstępnie wypełniany na podstawie preferowanego modelu, gdy dane logowania są zgodne. |

Jeśli któregokolwiek brakuje, narzędzie nadal pojawia się w `tools/list`, ale każde wywołanie zwraca błąd z informacją, że konfigurację należy dokończyć w tej zakładce.


Węzły LLM i Agent w workflow tworzonym przez `heym_chat` działają na tych danych logowania i modelu, w tym na danych udostępnionych użytkownikowi, więc przebiegi testowe działają bez dodatkowych kroków konfiguracyjnych. Gdy `heym_chat` edytuje workflow, węzły LLM i Agent, które mają już dane logowania, zachowują je wraz ze swoim modelem.
### Argumenty i historia

| Argument | Wymagany | Opis |
|----------|----------|-------------|
| `message` | Tak | Instrukcja lub pytanie w języku naturalnym. |
| `conversation_id` | Nie | Identyfikator `conversation_id` z poprzedniego wyniku `heym_chat`, służący do kontynuowania tego wątku. |
| `wait_for_credential_form` | Nie | Z `conversation_id`: poczekaj, aż użytkownik zapisze lub odrzuci formularz danych logowania otwarty przez wątek, a następnie wyślij `message`. |

Każde wywołanie jest zapisywane w historii [zakładki Chat](./chat-tab.md) jako zwykła rozmowa, oznaczona ikoną wtyczki na liście rozmów. Wiadomości, karty narzędzi i pauzy na doprecyzowanie wyglądają dokładnie tak samo jak rozmowa rozpoczęta samodzielnie, a wątek można otworzyć i kontynuować rozmowę w przeglądarce. Każdy wynik zwraca swój `conversation_id`, dzięki czemu klient MCP może kontynuować ten sam wątek, zamiast otwierać nowy przy każdym wywołaniu.

Gdy asystent potrzebuje doprecyzowania, wstrzymuje się i informuje o tym; odpowiedzi należy przekazać z użyciem tego samego `conversation_id`.
### Włącz A2A

Gdy Agent Heym jest włączony, na karcie widoczne jest pole wyboru **Włącz A2A**. Zaznacz je, a inne agenty będą mogły przesyłać Agentowi Heym zadania za pośrednictwem protokołu Agent2Agent (A2A 1.0). Karta wyświetla wówczas adres URL karty agenta (**Agent Card**) oraz punkt końcowy **JSON-RPC endpoint**, każdy z przyciskiem kopiowania, a także polecenie `curl` pobierające kartę. A2A korzysta z tego samego klucza i logowania OAuth co MCP. Wyłączenie agenta wyłącza również A2A. Szczegółowe informacje o metodach, stanach zadań i przykładach znajdziesz w sekcji [A2A](../reference/a2a.md).

### Postęp

Długotrwałe wywołanie `heym_chat` raportuje bieżące działania agenta jako postęp MCP (`notifications/progress`), przy użyciu tych samych komunikatów co w zakładce Chat, na przykład `Testowanie workflowu · próba 2/5`. Klienci resetujący swój limit czasu przy aktualizacji postępu kontynuują oczekiwanie podczas pracy agenta.

## Serwery MCP o nazwach własnych

Serwery o nazwach własnych pozwalają segmentować workflow na izolowane endpointy MCP. Każdy serwer ma własny URL i klucz API, dzięki czemu różni klienci AI, zespoły lub przypadki użycia mogą łączyć się dokładnie z tymi workflow, których potrzebują.

### Tworzenie serwera o nazwie własnej

1. Wprowadź nazwę w polu tekstowym na dole zakładki MCP (np. **CRM Tools**)
2. Kliknij **Create** — nowa karta serwera pojawi się natychmiast
3. Kliknij kartę, aby ją rozwinąć

### Ustawienia poszczególnych serwerów

Każda karta serwera zawiera:

| Ustawienie | Opis |
|---------|-------------|
| **SSE Endpoint** | Unikalny URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | Niezależny klucz, wyświetlany jednorazowo przy generowaniu lub regeneracji. Należy skopiować go od razu; jest przechowywany w formie zahashowanej i nie może zostać później ujawniony |
| **How to connect** | **Copy JSON** kopiuje gotową do wklejenia konfigurację MCP; **Add to Cursor** instaluje ją jednym kliknięciem |
| **Heym Capabilities** | Przełącz Agenta Heym (`heym_chat`) dla tego serwera i wybierz jego credential oraz model |
| **Włącz A2A** | Własny przełącznik A2A tego serwera, z własną Agent Card pod adresem `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Włącz A2A** | Własny przełącznik A2A tego serwera, z własną Agent Card pod adresem `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Assigned Workflows** | Przełącz, które z workflow mają być udostępniane przez ten serwer |

### Przypisywanie workflow

Przypisywanie workflow odbywa się per serwer i jest niezależne od przełącznika serwera domyślnego. Workflow może być włączony jednocześnie na serwerze domyślnym i na wielu serwerach o nazwach własnych albo na żadnym z nich.

Przełączenie workflow przenosi go na górę listy przypisanych, dzięki czemu właśnie zmodyfikowany wiersz pozostaje widoczny zamiast przewijać się poza ekran.

### Uwierzytelnianie

Serwery o nazwach własnych obsługują te same metody uwierzytelniania co serwer domyślny:

- **Nagłówek X-MCP-Key** – Przekazuje klucz API serwera bezpośrednio (klienci API, Cursor). Wyłącznie jako nagłówek: klucze nie są akceptowane jako parametr zapytania `?key=`, ponieważ URL-e trafiają do logów dostępu, logów proxy i historii przeglądarki.
- **Claude, ChatGPT i Gemini OAuth** – Dodaj URL serwera do konektorów lub niestandardowych aplikacji klienta; pozostaw dane logowania puste, a klient zarejestruje się automatycznie przez OAuth. Token bearer musi być przekazywany w nagłówku `Authorization`, a nie jako `?token=`.
- **Token sesji** – Wydawany podczas handshake SSE; ograniczony do konkretnego serwera, więc tokeny z jednego serwera o nazwie własnej nie mogą uzyskać dostępu do innego. Ten krótkotrwały parametr `?session=` nie podlega tym ograniczeniom.

### Usuwanie serwera o nazwie własnej

Kliknij ikonę **X** w nagłówku karty serwera. Usunięcie powoduje skasowanie serwera i wszystkich jego przypisań workflow; same workflow nie są modyfikowane.

## SSE Endpoint

| Serwer | Endpoint |
|--------|----------|
| Domyślny | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| o nazwie własnej | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Oba endpointy obsługują transport SSE (GET, specyfikacja MCP 2024-11-05) oraz transport Streamable HTTP (POST, specyfikacja MCP 2025-03-26). Claude, ChatGPT i Gemini używają OAuth 2.1 / PKCE do bezpiecznego logowania w obu przypadkach.

## Powiązane

- [Dlaczego Heym](../getting-started/why-heym.md) – MCP jako podstawowy element w Heym
- [Węzeł Agent](../nodes/agent-node.md) – Węzeł Agent z obsługą narzędzi MCP
- [Architektura agenta](../reference/agent-architecture.md) – Klient MCP, dyspozycja narzędzi, orkiestrator
- [Triggery](../reference/triggers.md) – MCP jako punkt wejścia workflow
- [Zakładka Chat](./chat-tab.md) – Silnik stojący za narzędziem `heym_chat`
- [Zakładka Workflows](./workflows-tab.md) – Tworzenie workflow i zarządzanie nimi
- [Typy węzłów](../reference/node-types.md) – Przegląd węzłów AI
- [Contextual Showcase](../reference/contextual-showcase.md) – Zwięzły przewodnik po powierzchniach dashboardu

### Memory tools: get_user_memory and set_user_memory

The default server always lists two more tools, with or without `heym_chat`, so any MCP client shares one memory with Heym's Chat and Heym Work. The memory is your [User Rules](../reference/user-settings.md#user-rules-as-memory).

| Tool | Arguments | Returns |
|------|-----------|---------|
| `get_user_memory` | none | `content` (your User Rules), `revision`, `length`, `max_length` |
| `set_user_memory` | `mode` (`append` or `replace`), `content`, `revision` (required for `replace`) | `status` (`added`, `replaced`, `unchanged`, `conflict`, `refused`) and the memory after the write |

- `append` adds one line.
- `replace` rewrites the whole text and only lands when `revision` matches the stored text. On `conflict`, the result carries the current text and revision to merge and retry.
- Text that looks like an API key, token, password or other credential is refused, and nothing is saved.
- Named servers do not list these tools. A workflow named `get_user_memory` or `set_user_memory` is not listed on the default server.
