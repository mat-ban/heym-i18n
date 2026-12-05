# Outlook Calendar

Znajdź dostępny czas w kalendarzu Outlook.com lub Microsoft 365 i twórz, aktualizuj lub usuwaj zaproszenia na spotkania z linkami Microsoft Teams, adresami e-mail uczestników i wybranymi godzinami. Wydarzenie należy do połączonego konta Microsoft; uczestnicy otrzymują zaproszenia Outlooka e-mailem. Działa dla osobistych kont Outlook.com, Hotmail i Live oraz dla kalendarzy służbowych lub szkolnych w Microsoft 365 (Exchange Online).

## Połącz swoje konto

1. W [Microsoft Entra admin center](https://entra.microsoft.com) otwórz **App registrations** i wybierz aplikację używaną dla [Outlook Mail](outlook-trigger-node.md) albo utwórz nową rejestrację. Wybierz typy obsługiwanych kont zgodne z tym, kto będzie się łączyć.
2. Dodaj identyfikator URI przekierowania typu **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. W środowisku lokalnym użyj źródła Heym w przeglądarce z tą samą ścieżką.
3. W obszarze **API permissions** dodaj delegowane uprawnienia Microsoft Graph `Calendars.ReadWrite`, `User.Read` i `offline_access`. Przyznaj zgodę administratora, jeśli organizacja tego wymaga.
4. W obszarze **Certificates & secrets** utwórz sekret klienta i skopiuj jego **Value**.
5. Otwórz **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, wprowadź nazwę, Application (client) ID, sekret klienta i dzierżawę, następnie kliknij **Connect** i zaloguj się na konto kalendarza. Wybierz te dane logowania w węźle.

**Tenant** ma domyślnie wartość `common`, która akceptuje konta służbowe, szkolne i osobiste. Wpisz `organizations`, `consumers` albo identyfikator lub domenę dzierżawy organizacji (na przykład `contoso.com`), aby ograniczyć, kto może się łączyć. Tokeny są szyfrowane w magazynie i odnawiane automatycznie. To osobne dane logowania niż Outlook Mail, więc workflow kalendarza nigdy nie uzyskuje dostępu do skrzynki pocztowej.

## Operacje

| Operacja | Zachowanie | Wymagane pola |
| --- | --- | --- |
| `read` | Zwraca wolne i zajęte przedziały dla kalendarza | Dane logowania |
| `create` | Tworzy wydarzenie w określonym czasie, dodaje spotkanie Teams i wysyła zaproszenia e-mailem | Tytuł, czas rozpoczęcia, czas zakończenia |
| `update` | Aktualizuje podane pola wydarzenia i powiadamia gości | ID wydarzenia i co najmniej jedno zmienione pole |
| `delete` | Usuwa wydarzenie i powiadamia gości o odwołaniu | ID wydarzenia |

## Konfiguracja

Poniższe pola tekstowe akceptują wyrażenia. Wszystkie pola, łącznie z dwoma polami wyboru, mogą być dostarczone przez Agenta, gdy ten węzeł jest dołączony jako narzędzie.

| Pole | Domyślnie | Przeznaczenie |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, połączony adres, jedna z nazw kalendarzy (na przykład `Work`) lub ID kalendarza. W przypadku `read` również adres e-mail innej osoby |
| `ocTimeZone` | `UTC` | Strefa IANA, na przykład `Europe/Berlin`, używana dla lokalnych dat i czasów odpowiedzi |
| `ocStartDate` | Bieżący czas | Początek zakresu odczytu jako data ISO lub data i godzina |
| `ocEndDate` | Pierwszy dzień następnego miesiąca o północy | Wyłączny koniec zakresu odczytu; maksymalny zakres wynosi 60 dni kalendarzowych |
| `ocIncludeBusyDetails` | `false` | Tylko odczyt: włącza tytuły wydarzeń i uczestników w `busy_slots`; wartość logiczna, nie pole wyrażenia |
| `ocEventId` | Puste | ID wydarzenia do update/delete; użyj zwróconego `event_id`, a nie linku Teams |
| `ocTitle` | Puste | Tytuł zaproszenia; wymagany przy create |
| `ocDescription` | Puste | Treść zaproszenia |
| `ocStartTime` | Puste | Początek spotkania, na przykład `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Puste | Koniec spotkania; musi następować po rozpoczęciu |
| `ocAttendees` | Puste | Adresy e-mail rozdzielone przecinkami/średnikami/znakami nowej linii lub tablica JSON ciągów e-mail |
| `ocLocation` | Puste | Opcjonalna sala lub adres obok spotkania Teams |
| `ocTeamsMeeting` | `true` | Tylko create: dodaj spotkanie Teams, gdy kalendarz na to pozwala; wartość logiczna, nie pole wyrażenia |

### Który kalendarz

- `primary` (lub własny adres) to domyślny kalendarz konta.
- Nazwa kalendarza, taka jak `Work` lub `Family`, wybiera jeden z pozostałych kalendarzy; nazwy są dopasowywane bez rozróżniania wielkości liter. Gdy dwa kalendarze mają tę samą nazwę, użyj ID kalendarza.
- Adres e-mail innej osoby działa tylko dla `read`. Heym odczytuje jej dostępność przez API harmonogramu Microsoftu, ten sam widok co Asystent planowania Outlooka. W Microsoft 365 obejmuje to współpracowników w organizacji; poza nią dana osoba musi udostępnić swój kalendarz. Wydarzenia są tworzone wyłącznie w kalendarzach połączonego konta.
- `update` i `delete` znajdują wydarzenie po jego ID w dowolnym kalendarzu użytkownika, więc nie używają tego pola.

### Dostępne przedziały czasowe

6 listopada domyślny odczyt obejmuje okres od bieżącej godziny 6 listopada do **1 grudnia, 00:00** w wybranej strefie czasowej. Przekaż `ocEndDate`, aby zażądać siedmiu dni, wydłużyć zakres do następnego miesiąca lub skrócić okno. Zakres przekraczający 60 dni, zakres odwrócony lub nieprawidłowa data są odrzucane przed wywołaniem Microsoftu.

Wydarzenia oznaczone jako **Busy**, **Tentative**, **Away** (poza biurem) lub o nieznanym statusie blokują czas. Wydarzenia **Free** i **Working elsewhere** tego nie robią, a odwołane spotkania nigdy. Spotkania cykliczne są rozwijane na wystąpienia, a wydarzenie całodniowe blokuje całe dni w wybranej strefie czasowej. Zajęte przedziały są scalane i odejmowane od żądanego okna. `available_slots` zawiera ciągłe luki ze znacznikami czasu `start` i `end`; nie dzieli ich na sloty wielkości spotkania ani nie stosuje godzin pracy.

Kalendarz lub współpracownik, których dostępności nie można odczytać, zwraca błąd, nigdy pustą listę zajętości. Odczyt dostępności nie rezerwuje slotu.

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

### Uwzględnianie szczegółów zajętych wydarzeń

W sekcji **Read Available Time Slots** włącz **Include Busy Event Details** (`ocIncludeBusyDetails: true`), aby dodać `title` i `attendees` każdego wydarzenia do zajętych slotów. Opcja jest **domyślnie wyłączona**: tytuły wydarzeń nie są wtedy w ogóle pobierane, a zajęte sloty zachowują kształt `{start, end}`.

Po włączeniu każde blokujące wydarzenie staje się osobnym zajętym slotem `{start, end, title, attendees}`; nakładające się wydarzenia pozostają osobne, dzięki czemu każde zachowuje swoje szczegóły. `attendees` zawiera adresy e-mail gości bez sal i innych zasobów i jest pustą listą dla wydarzenia bez gości. W kalendarzu innej osoby `title` pojawia się tylko wtedy, gdy jej organizacja udostępnia tematy wydarzeń, i ma wartość `null` dla wydarzeń prywatnych, a `attendees` zawsze ma wartość `null`. `available_slots` i `count` są takie same w obu przypadkach.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

W publicznym workflow rezerwacji pozostaw tę opcję wyłączoną, chyba że szczegóły wydarzeń mają trafić do wyjścia i historii workflow.

### Rezerwacja spotkania ze mną

1. Uruchom węzeł `read` z danymi logowania właściciela workflow i `ocCalendarId: "primary"`.
2. Wyświetl `available_slots` w swoim interfejsie rezerwacji. Odwiedzający wybiera godziny rozpoczęcia i zakończenia oraz podaje adres e-mail.
3. Przekaż `email`, `startTime` i `endTime` jako wejścia workflow. Ponownie sprawdź wybrany zakres przed utworzeniem wydarzenia, ponieważ dostępność mogła się zmienić.
4. Uruchom `create` z **tymi samymi danymi logowania właściciela**. Odwiedzający nie potrzebuje konta Microsoft; jego adres e-mail jest uczestnikiem i otrzymuje zaproszenie Teams.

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

Outlook wysyła zaproszenia przy utworzeniu wydarzenia, zmiany przy aktualizacji i odwołania przy usunięciu, o ile spotkanie zorganizowało połączone konto. Usunięcie spotkania zorganizowanego przez kogoś innego usuwa je tylko z tego kalendarza. Sprawdzenie dostępności i utworzenie wydarzenia to osobne żądania, więc równoczesne rezerwacje wymagają koordynacji w aplikacji rezerwacyjnej.

### Spotkania Teams

**Add Teams meeting** jest domyślnie włączone. Konta służbowe i szkolne otrzymują spotkanie Teams z linkiem do dołączenia w zaproszeniu. Osobiste konta Outlook.com nie mogą tworzyć spotkań Teams przez Microsoft Graph, więc wydarzenie powstaje bez niego, a `teams_status` ma wartość `unavailable`. Wyłącz tę opcję dla spotkań osobistych.

### Exchange Server (on-premises)

Dane logowania `outlook_calendar` mogą logować się do własnego serwera Exchange organizacji zamiast do konta Microsoft (**Sign in with → Exchange Server (on-premises)**: adres e-mail i hasło Windows; opcjonalna nazwa użytkownika i serwer). Każda operacja działa tak samo; dostępność współpracownika pochodzi z dostępności Exchange. Exchange Server nie ma Teams, więc wydarzenia są tworzone bez linku, a `teams_status` ma wartość `unavailable`.

### Aktualizacje

Puste pola zachowują dotychczasowe wartości. Aby zmienić termin, podaj oba czasy: rozpoczęcia i zakończenia. Podana lista uczestników zastępuje obecnych gości; użyj ciągu JSON `[]`, aby usunąć ich wszystkich. Spotkanie Teams zostaje zachowane. Zastąpienie opisu spotkania Teams zastępuje tekst zaproszenia, łącznie ze szczegółami dołączania dodanymi przez Teams; `teams_url` nadal działa.

## Wyjście

| Operacja | Pola wyjściowe |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` ma wartość `ready`, gdy link do dołączenia jest dostępny, `pending`, gdy Teams jeszcze go nie zwrócił, `unavailable`, gdy konto nie może tworzyć spotkań Teams, oraz `off`, gdy wydarzenie nie ma żadnego. `web_link` otwiera wydarzenie w Outlooku w przeglądarce. ID wydarzeń pozostają takie same, gdy wydarzenie przenosi się do innego kalendarza.

Użyj `$Availability.available_slots` lub `$Booking.teams_url` w kolejnych węzłach. Każda operacja zwraca również `status: "success"` i swoją wartość `operation`.

## Powiązane

- [Google Meet](google-meet-node.md) dla Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Dane logowania](../reference/credentials.md)
- [Integracje](../reference/integrations.md)
- [Udostępnianie danych logowania](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
