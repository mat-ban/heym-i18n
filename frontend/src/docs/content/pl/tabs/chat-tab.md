# Zakładka Chat

Zakładka **Chat** udostępnia bezpośredni interfejs czatu z LLM. Służy do testowania modeli, zadawania pytań, uruchamiania istniejących workflow oraz tworzenia nowego workflow na podstawie polecenia w języku naturalnym.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Obejrzyj demonstrację Chat</a></p>

## Konfiguracja

1. Wybierz [dane logowania](./credentials-tab.md) (klucz API dla OpenAI, Google itp.)
2. Wybierz model z listy rozwijanej (modele są ładowane na podstawie wybranych danych logowania)
3. Zacznij pisać, aby wysyłać wiadomości

Rozmowę można również rozpocząć z poziomu pola czatu w zakładce [Workflows](./workflows-tab.md). Wysyła ono pierwszą wiadomość i otwiera nową rozmowę w tym miejscu, z odpowiedzią już strumieniowaną.

## Funkcje

- **Kontekst zmiennych globalnych** – [Zmienne globalne](../reference/global-variables.md) są dostępne dla LLM, dzięki czemu można pytać o zapisane wartości lub się do nich odwoływać
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Kontekst szablonów przestrzeni roboczej** – Udostępniane szablony workflow i węzłów w przestrzeni roboczej są dołączane jako kontekst, dzięki czemu Chat może odpowiadać na pytania o dostępne szablony
- **Długotrwały agent** – Chat kontynuuje pracę w backendzie nawet po zamknięciu przeglądarki, więc można wrócić z innego urządzenia i kontynuować tę samą rozmowę
- **Tworzenie workflow** – Wystarczy poprosić Chat o utworzenie lub skonfigurowanie workflow, a użyje on tego samego silnika Workflow AI Builder co asystent w edytorze, aby wygenerować i zapisać workflow
- **Tworzenie zadań Kanban** – Wystarczy w naturalny sposób poprosić o dodanie zadania lub utworzenie karty. Chat dodaje ją do pierwszej kolumny wskazanej tablicy; gdy istnieje wiele tablic i żadna nie zostanie wskazana, Chat wyświetla selektor tablic przed utworzeniem karty
- **Kolejkowanie kontynuacji** – Więcej wiadomości można wysyłać, gdy odpowiedź jest strumieniowana. Zakolejkowane wiadomości są utrwalane, można je edytować lub usuwać przed rozpoczęciem, a uruchamiają się w kolejności po zakończeniu aktywnej odpowiedzi
- **Pauzy planowania** – Gdy Chat potrzebuje szczegółów planowania, zadaje pytania doprecyzowujące i wstrzymuje zakolejkowane kontynuacje do czasu udzielenia odpowiedzi. Po zakończeniu odpowiedzi planowania zakolejkowane wiadomości są wznawiane
- **Dane logowania** – Gdy workflow tworzony lub edytowany przez Chat wymaga danych logowania, Chat pyta, których użyć, proponuje utworzenie nowych w rozmowie lub pozwala kontynuować bez nich. Można również poprosić Chat o utworzenie danych logowania lub aktualizację posiadanych; otwiera on formularz danych logowania w rozmowie. Model widzi nazwę i typ danych logowania, nigdy ich wartości, zarówno dla danych logowania należących do użytkownika, jak i udostępnionych mu. Węzły LLM i Agent dodawane przez Chat działają na danych logowania i modelu wybranym dla czatu, w tym na udostępnionych danych logowania; gdy Chat edytuje workflow, jego istniejące węzły LLM i Agent zachowują swoje dane logowania i model. Zobacz [AI Assistant › Credentials](../reference/ai-assistant.md#credentials)
- **Dashboards** – Zapytaj, jakie masz [dashboards](./dashboard-tab.md), co znajduje się na danym dashboardzie lub na którym dashboardzie znajduje się workflow. Poproś Chat o dodanie nowego widżetu do dashboardu (umieszcza tam pusty widżet, a następnie buduje i testuje jego workflow), umieszczenie istniejącego workflow na dashboardzie jako widżetu, zmianę nazwy lub usunięcie widżetu albo uporządkowanie układu dashboardu. Heym Work wyświetla te dashboardy jako swoje strony. Zobacz [Dashboard › Z poziomu Chat i MCP](./dashboard-tab.md#z-poziomu-chat-i-mcp)
- **Tabele danych** – Gdy workflow tworzony lub edytowany przez Chat zapisuje rekordy, Chat pyta, której [tabeli danych](./datatable-tab.md) użyć lub proponuje utworzenie nowej z wymaganymi kolumnami. Może również przeglądać wiersze, dodawać lub usuwać kolumny oraz bezpośrednio wstawiać, aktualizować lub usuwać wiersze w tabelach, których jesteś właścicielem lub masz do nich prawa zapisu. Wystarczy podać nazwę tabeli lub link DataTable. Usunięcie kolumn i wyczyszczenie wszystkich wierszy wymaga potwierdzenia; dodawanie kolumn zachowuje istniejące dane. Zobacz [Asystent AI › Tabele danych](../reference/ai-assistant.md#data-tables)
- **Pamięć agenta** – Poproś Chat o dodanie notatek, faktów lub dokumentu do pamięci agenta, na przykład „dodaj te fakty produktowe do pamięci agenta wsparcia”. Model agenta wyodrębnia encje i relacje do swojego [trwałego grafu pamięci](../reference/agent-persistent-memory.md#z-czatu-i-mcp), maksymalnie 24 000 znaków na wstawienie. Jeśli poprosisz bez podania tekstu, Chat zapyta o niego w pytaniu z wolnym tekstem. Jeśli trwała pamięć agenta jest wyłączona, wstawienie włącza ją jak zwykły zapis
- **Bazy wiedzy** – Zadaj pytanie, na które odpowiadają Twoje dokumenty, na przykład „co nasza polityka zwrotów mówi o produktach cyfrowych?”, a Chat przed uruchomieniem workflow przeszuka [vector stores](./vectorstores-tab.md#z-chatu-i-mcp), których nazwa lub opis pasuje, i odpowie na podstawie pasujących fragmentów, wskazując użyte dokumenty. Przeszukuje magazyny, których jesteś właścicielem, oraz udostępnione Ci bezpośrednio lub przez zespół, tak samo jak wyszukiwanie w karcie Vector Stores. Możesz też zapytać, jakie masz bazy wiedzy lub jakie dokumenty znajdują się w danej. Dobry opis każdego magazynu pomaga Chatowi wybrać właściwy. Zobacz [Vector Stores › Z Chatu i MCP](./vectorstores-tab.md#z-chatu-i-mcp)
- **Strumieniowanie odpowiedzi** – Odpowiedź modelu jest widoczna w miarę jej strumieniowania
- **Zatrzymanie odpowiedzi** – Bieżącą strumieniowaną odpowiedź można przerwać w dowolnym momencie; zatrzymanie usuwa również zakolejkowane wiadomości dla tej rozmowy
- **Renderowanie Markdown** – Odpowiedzi obsługują formatowanie Markdown, w tym obrazy w tekście
- **Wyświetlanie obrazów** – Obrazy osadzone w odpowiedziach (np. z generowania obrazów przez LLM) pojawiają się w tekście; kliknięcie dowolnego obrazu otwiera go w trybie pełnoekranowym. Naciśnięcie **Esc** lub przycisku wstecz (na urządzeniu mobilnym) zamyka widok pełnoekranowy
- **Czasy wiadomości** – Pod każdą wiadomością znajduje się czas jej wysłania lub dotarcia odpowiedzi, w strefie czasowej i języku przeglądarki, na przykład `14:32`, `Wczoraj 14:32` lub `27 lis 14:32`. Odpowiedź pokazuje też, ile trwała po Twojej wiadomości, na przykład `14:33 · 48s`. Najedź na czas, aby zobaczyć pełną datę z sekundami i strefą czasową. Chat w Heym Work pokazuje te same czasy
- **Kopiowanie wiadomości** – Dowolną wiadomość można skopiować do schowka
- **Czyszczenie czatu** – Rozpoczęcie nowej rozmowy
- **Wprowadzanie głosowe** – Przycisk mikrofonu umożliwia zamianę mowy na tekst (obsługiwane przez przeglądarkę). Po zakończeniu nagrywania Heym może lekko oczyścić transkrypcję przed jej wysłaniem
- **Harmonogramy workflow** – Można pytać, kiedy uruchamiają się workflow cron (dzisiaj, w tym tygodniu, w tym miesiącu lub w niestandardowym zakresie dat). Asystent korzysta z tych samych danych harmonogramu co zakładka [Scheduled](./scheduled-tab.md) i może ograniczyć wyniki do posiadanych workflow lub uwzględnić te udostępnione
- **Historia uruchomień workflow** – Można pytać o konkretny workflow („ile razy uruchomił się raport dzienny?”, „czy zakończył się błędem?”, „kiedy ostatnio został uruchomiony?”). Chat wyszukuje workflow po jego ID i odpowiada na podstawie liczby uruchomień, podziału statusów, czasu pierwszego i ostatniego uruchomienia oraz średniego czasu trwania. Pytanie o przyczynę błędu uruchomienia lub jego wynik powoduje, że Chat otwiera to pojedyncze uruchomienie, aby odczytać jego dane wejściowe, wyjściowe i błędy poszczególnych węzłów
- **Gdzie wykonania kończą się niepowodzeniem i dlaczego działają wolno** – Zapytaj, gdzie Twoje workflow zawodzą lub dlaczego działają wolno, a Chat wskaże workflow, które uruchamiały się najczęściej, miały najwięcej awarii i działały najwolniej, a także typy węzłów zajmujące najwięcej czasu (średnio na wywołanie i łącznie), ulegające najczęstszym awariom i uruchamiane najczęściej — dokładnie te same wartości, co w zakładce [Analytics](./analytics-tab.md). Typy węzłów są zliczane dla uruchomień począwszy od wersji, która wprowadziła analitykę węzłów. Możesz pytać o ostatnią godzinę, 3 lub 6 godzin, 24 godziny, 7 lub 30 dni bądź cały okres; okna godzinowe zaczynają się o pełnej godzinie, więc „ostatnia godzina” o 15:20 obejmuje zakres od 14:00 do teraz.
- **Bieżący status uruchomień** – Pytanie o to, co działa teraz, skutkuje odpowiedzią Chatu zawierającą liczbę uruchomień, nazwy workflow, czas trwania każdego uruchomienia, węzeł, na którym się znajduje, oraz bezpośredni link do bieżącego uruchomienia
## Korzystanie z Chat z klienta MCP

Silnik Chat można również uruchamiać spoza przeglądarki. Po włączeniu **Heym Agent** w [zakładce MCP / A2A](./mcp-tab.md) klienci MCP (Claude, Cursor i wszelkie inne narzędzia obsługujące MCP) zyskują jedno narzędzie `heym_chat`, które uruchamia ten sam silnik z pełnią jego możliwości. Zaznacz także **Włącz A2A**, aby inni agenci mogli przesyłać zadania za pośrednictwem protokołu [A2A](../reference/a2a.md); takie konwersacje są oznaczone ikoną sieci na liście. Workflow może również wysłać wiadomość do tego silnika poprzez operację **Send Chat Message** [węzła Heym](../nodes/heym-node.md); takie rozmowy pokazują ikonę workflow.

Takie rozmowy trafiają do historii tej zakładki i są oznaczone ikoną wtyczki na liście rozmów. Wystarczy otworzyć jedną z nich, aby przeczytać, o co pytał klient, zobaczyć karty narzędzi, które zostały wywołane, oraz samodzielnie kontynuować wątek. Odpowiadanie na pytanie doprecyzowujące przebiega identycznie niezależnie od tego, czy tura rozpoczęła się tutaj, czy z klienta MCP.

W trybie MCP Chat nie wyświetla, nie wybiera ani nie tworzy danych logowania. Budowane przez niego workflow pozostawiają pola danych logowania puste, a odpowiedź wskazuje węzły wymagające danych logowania, aby można było ustawić je w edytorze.

Tabele danych działają również przez MCP: Chat może bezpośrednio edytować kolumny i wiersze, tworzyć tabele i włączać je do workflow. Pytania dotyczące tabel i potwierdzenia usunięcia pojawiają się jako tekst w wyniku; odpowiedz, podając ten sam `conversation_id`.

Bazy wiedzy działają również przez MCP: zadaj `heym_chat` pytanie, na które odpowiadają Twoje dokumenty, a przeszuka pasujące bazy wiedzy i odpowie wraz z dokumentami źródłowymi.

Pamięć agenta działa również przez MCP. Gdy brakuje tekstu do wstawienia, klient obsługujący elicytację formularzy MCP pyta o niego w polu tekstowym; pozostali klienci otrzymują pytanie w wyniku. Zobacz [Karta MCP › Pamięć agenta](./mcp-tab.md#pamięć-agenta).

## Limit kontekstu

Chat przechowuje w kontekście do 25 ostatnich wiadomości. Starsze wiadomości są usuwane, aby zmieścić się w limitach modelu.

## Tworzenie workflow

Gdy Chat otrzyma polecenie utworzenia, zbudowania, wygenerowania lub skonfigurowania workflow, tworzy nowy zapisany workflow z wygenerowaną nazwą i opisem. Odpowiedź zawiera podgląd canvas w trybie tylko do odczytu z wygenerowanymi węzłami i krawędziami oraz link **Open workflow**, który otwiera edytor workflow w nowej karcie przeglądarki. Aby uruchomić workflow, należy użyć przycisku **Run** na karcie podglądu.

Kolejne uwagi w tej samej rozmowie powodują edycję tego workflow zamiast tworzenia nowego. Na przykład po utworzeniu workflow przez Chat można napisać „add an approval step", „change the output format" lub „şöyle yap", a Chat zaktualizuje zapisany workflow i odświeży podgląd.

Rozwiązanie to sprawdza się najlepiej w przypadku żądań, w których praca ma zostać wykonana jako automatyzacja wielokrotnego użytku, a nie jednorazowa odpowiedź.

## Tworzenie zadań Kanban

Wystarczy zwrócić się do Chat zwykłym językiem, na przykład „Add a task called Fix login bug" lub
„Create a new card Update documentation on the Launch board". Opis można dołączyć w tym samym
żądaniu. Chat zawsze tworzy kartę w pierwszej kolumnie wybranej tablicy.

Jeśli w przestrzeni roboczej znajduje się kilka tablic i żadna nie zostanie wskazana, Chat wstrzymuje
działanie i wyświetla selektor tablicy z pojedynczym wyborem. Należy wybrać tablicę, aby dokończyć
tworzenie karty. Nie jest wymagane żadne polecenie z ukośnikiem ani specjalny format wiadomości.

## Pytanie o Heym Work

Gdy [Heym Work](../reference/heym-work.md) jest połączony, Chat może odpowiadać z niego w Twoim imieniu. Pytaj zwykłym językiem, na przykład „ile mam flowów i jak przebiegły ostatnio?”, „co jest w narożniku Orders mojego świata?”, „ile mam skilli i które są mi udostępnione?”, „co znalazło moje ostatnie wyszukiwanie Discover?” lub „uruchom wyszukiwanie Discover dla skilla, który czyta faktury”.

| Pytasz o | Chat odpowiada |
|---------------|-------------------|
| **World** | Narożniki Twojego świata branżowego wraz z tabelą danych lub workflowami stojącymi za każdym. Aby odczytać wiersze tabeli narożnika, Chat odczytuje tę [tabelę danych](./datatable-tab.md) w Heym, więc Heym ponownie sprawdza Twój dostęp. |
| **Flows** | Ile masz flowów (wszystkie liczą się jako aktywne, ponieważ trigger każdego jest aktywny), trigger, kroki i ostatnie uruchomienie każdego flowu. Dla flowu uruchomionego teraz Chat pyta [co jest uruchomione](#pytania-o-aktualnie-uruchomione-elementy). |
| **Skills** | Ile masz skilli, ile należy do Ciebie i ile jest Ci udostępnionych, liczbę według folderów oraz szczegóły jednego skilla: jego `SKILL.md`, pliki i to, co powiedział o nim Discover. |
| **Discover** | Twoje ostatnie wyszukiwania i to, co każde znalazło, oraz nowe wyszukiwanie na podstawie linku lub opisu. Wyszukiwanie działa w tle w Heym Work; zapytaj ponownie, aby odczytać wyniki, i zaimportuj wynik na ekranie Discover w Heym Work. |
| **Documentation** | Własne artykuły Heym Work, z linkami do Heym Work. |

Heym Work stosuje Twoją rolę w Heym Work, tak jak na swoich ekranach: Viewer może pytać o świat i dokumentację, a Flows, Skills i Discover wymagają Editora lub Ownera. Osoba, która nie jest członkiem Heym Work, lub instalacja z nieaktywną licencją może przeszukiwać tylko dokumentację Heym Work. Dezaktywowane konto Heym nie otrzymuje niczego. Jeśli Heym Work nie odpowie, Chat to powie, zamiast zgadywać.

## Pytania o aktualnie uruchomione elementy

Wystarczy zapytać zwykłym językiem — „what is running?", „how many workflows are active right now?",
„which node is the nightly report on?" — a Chat przedstawi bieżący obraz sytuacji:

- **Ile** wykonań jest w toku, z podziałem na uruchomione oraz oczekujące na przegląd człowieka
- **Do których workflow** należą, według nazwy
- **Jak długo** trwa każde uruchomienie (na przykład `1m 35s`, `3h 25m`)
- **Który węzeł** wykonuje się w danej chwili, według jego etykiety na canvas, oraz ostatni węzeł, który zakończył działanie
- **Link** do każdego aktywnego uruchomienia, który otwiera canvas z odtwarzaniem tego wykonania

Uruchomienia wstrzymane w celu przeglądu [Human-in-the-Loop](../reference/human-in-the-loop.md) lub Codex są raportowane jako
oczekujące na użytkownika, a nie jako uruchomione. Są to te same dane co plakietka aktywnych uruchomień w nagłówku,
dzięki czemu Chat i plakietka nigdy nie są ze sobą sprzeczne. W przypadku uruchomień, które już się zakończyły, należy zapytać
o ostatnie wykonania — są one odczytywane z [Execution History](../reference/execution-history.md).

## Pytania o wykonanie

Wybierz wykonanie Workflow w [Execution History](../reference/execution-history.md#ask-ai), w edytorze lub w All History, i kliknij **Zapytaj AI** obok tytułu okna dialogowego. Chat otwiera nową konwersację z dwoma chipami nad polem wiadomości:

- **Workflow:** nazwę Workflow
- **Execution:** początkowe znaki identyfikatora wybranego wykonania

Usuń chip za pomocą jego **×**, aby go pominąć. Następnie zadaj pytanie, na przykład „dlaczego to wykonanie trwało tak długo?”, „co tutaj zawiodło?” lub „czy możesz to naprawić?”. Pozostałe chipy zostaną dołączone do tej wiadomości z pełnymi identyfikatorami, dzięki czemu Chat bezpośrednio odczyta wejścia, wyjścia i ślad węzłów wykonania zamiast szukać Workflow. Aby naprawić Workflow, Chat zapisuje, testuje i weryfikuje zmianę, jak opisano w [Tworzenie workflow](#tworzenie-workflow).

Wysłana wiadomość wyświetla chipy pod Twoim pytaniem. Należą one wyłącznie do tej wiadomości; kolejne pytania w tej samej konwersacji zachowują kontekst z historii.

## Pytania o alerty

Chat potrafi odpowiadać na pytania dotyczące zdefiniowanych [alertów](./alerts-tab.md):

- **Co istnieje** — „what alerts do I have?", „is there an alert on the invoice workflow?",
  „which alerts are firing right now?"
- **Jak dany alert jest skonfigurowany** — „what is the threshold on the cost alert?", „how is that configured?"
- **Dlaczego i kiedy został wywołany** — „why did the cost alert fire?", „when did this last trigger?"

W przypadku pytania „why did it fire" Chat odczytuje zapis wywołania i podaje rzeczywistą zaobserwowaną
wartość, próg oraz dokładne okno poddane ewaluacji, a także szczegóły przyczyniające się do wyniku:
identyfikatory nieudanych wykonań i komunikaty błędów dla alertów błędów, wydatki według modelu dla alertów kosztowych lub
podział według źródła triggera dla alertów liczby wykonań. Chat raportuje stan z chwili wywołania alertu, zamiast ponownie obliczać okno,
ponieważ okno już minęło, a świeże obliczenie może dać inny wynik.

## Reguły użytkownika

[Reguły użytkownika](../reference/user-settings.md) (konfigurowane w Ustawieniach) są automatycznie wstrzykiwane do każdej rozmowy Chat jako instrukcje na poziomie systemowym. Wystarczy ustawić je raz, aby trwałe preferencje były stosowane do wszystkich żądań w Chat.

## Praca z Ewaluacjami

Chat potrafi tworzyć, modyfikować i uruchamiać zestawy w [Evals](./evals-tab.md), zarówno zestawy promptów, jak i zestawy agentów:

- **Zestaw promptów**: „utwórz zestaw promptów dla mojego promptu odpowiedzi wsparcia z 8 przypadkami testowymi i porównaj gpt-4o z gpt-4.1-mini”. Chat tworzy przypadki testowe z oczekiwanymi odpowiedziami, wybiera metodę oceniania i zapisuje zestaw.
  - Przed utworzeniem zestawu ustala, które dane logowania LLM i modele mają zostać użyte. W przypadku dokładnie jednych danych logowania LLM używa ich i informuje o tym; w przeciwnym razie pyta.
  - W przypadku oceniania LLM-as-Judge pyta także, czy odpowiedzi ma oceniać oddzielny sędzia.
- **Zestaw agenta**: „sprawdź, czy mój agent wsparcia zawsze przeszukuje dokumentację i nigdy nie wysyła wiadomości e-mail”. Chat odnajduje agenta i zapisuje weryfikacje narzędzi oraz progi. Na żądanie uruchamia workflow, generując inne dane wejściowe dla każdego uruchomienia.
  - Uruchomienia zestawów agentów to rzeczywiste wykonania workflow, więc ich efekty uboczne mają miejsce w rzeczywistości. Chat informuje, ile uruchomień rozpoczyna.
- **Baseline**: Chat może pracować z linią bazową agenta na trzy sposoby:
  - Zgłosić ją na podstawie ostatnich uruchomień agenta.
  - Zbudować ją z uruchomień, które sam rozpoczyna („uruchom go 5 razy i użyj tego jako baseline”).
  - Zapisać wartości podane przez użytkownika („ustaw baseline na 3 sekundy p95 i 0,01 $ za uruchomienie”).
- **Wykonania**: Chat czeka do jednej minuty na wykonanie, a następnie raportuje wynik:
  - W przypadku zestawu promptów: liczbę zaliczeń każdego modelu i przypadki zakończone niepowodzeniem.
  - W przypadku zestawu agenta: wskaźnik zaliczeń, testy zakończone niepowodzeniem i odchylenie od linii bazowej.
  - Dłuższe wykonanie jest kontynuowane w Evals; poproś Chat o ponowne sprawdzenie.

Gdy Chat utworzy lub zmodyfikuje zestaw, odpowiedź zawiera kartę z nazwą zestawu, jego typem oraz przyciskiem **Otwórz w Evals**, podobnie jak w przypadku karty zapisanego workflow. Przez MCP wynik `heym_chat` zawiera listę linków do każdego zestawu zapisanego w danym wywołaniu.

To samo działa z poziomu klienta MCP za pośrednictwem `heym_chat` (zobacz [Korzystanie z Chat z klienta MCP](#korzystanie-z-chat-z-klienta-mcp)). Narzędzia ewaluacyjne pozostają wewnątrz `heym_chat`; klienci MCP nie widzą ich jako odrębnych narzędzi.

Asystent AI w edytorze nie tworzy zestawów.

## Powiązane

- [Karta MCP / A2A](./mcp-tab.md) – Udostępnia ten silnik klientom MCP jako narzędzie `heym_chat`
- [Ustawienia](../reference/user-settings.md) – Konfiguracja reguł użytkownika stosowanych do wszystkich żądań Chat
- [Karta Dane logowania](./credentials-tab.md) – Dodawanie i zarządzanie kluczami API
- [Karta Zmienne](./global-variables-tab.md) – Zmienne globalne dostępne dla Chat
- [Typy węzłów](../reference/node-types.md) – Węzły LLM i Agent dla workflow
- [Węzeł Agent](../nodes/agent-node.md) – Agent AI z wywoływaniem narzędzi
- [Asystent AI](../reference/ai-assistant.md) – Asystent edytora oparty na tym samym DSL budowania workflow
- [Historia wykonań](../reference/execution-history.md) – Podgląd wcześniejszych uruchomień (przycisk Historia w nagłówku)
- [Karta Harmonogramy](./scheduled-tab.md) – Kalendarz nadchodzących uruchomień Cron (te same dane, które Chat może podsumować)
- [Karta Alerty](./alerts-tab.md) – Alerty progowe, które Chat może wyświetlić i wyjaśnić
- [Prezentacja kontekstowa](../reference/contextual-showcase.md) – Zwięzła orientacja w aplikacji dla tej strony
- [Głos w Chat (TTS i STT)](../reference/chat-voice.md) – Odczytywanie wiadomości na głos i rozmowa bez użycia rąk z ElevenLabs

## Wywołania narzędzi i rozmiar kontekstu

Za każdym razem, gdy asystent wywołuje narzędzie (uruchamia workflow, wyświetla listę wykonań, buduje nowy workflow), w rozmowie pojawia się zwijana karta. Karta rozwija się automatycznie w trakcie działania narzędzia, pokazując dokładne argumenty. Po zakończeniu działania narzędzia karta zwija się do jednoliniowego podsumowania z czasem wykonania. Kliknięcie dowolnej karty ponownie rozwija argumenty i podsumowanie odpowiedzi.

Mały wskaźnik pierścieniowy pod polem wprowadzania pokazuje bieżące wykorzystanie kontekstu jako procent okna modelu (np. `12% · ~9.2k`). Po najechaniu na wskaźnik wyświetla się szczegółowy podział: prompt systemowy, AGENTS.md, blok workflow, reguły użytkownika, historia oraz bieżący tekst wprowadzony w polu. Gdy wykorzystanie przekroczy 80%, pierścień zmienia kolor na bursztynowy; przy 95% staje się czerwony.

Jeśli wykorzystanie zbliża się do limitu, Heym automatycznie kompresuje starsze wiadomości do krótkiego podsumowania, korzystając z tego samego mechanizmu, którego używają węzły agenta. W tekście pojawia się karta „Kontekst skompresowany", która pokazuje, co się stało.
