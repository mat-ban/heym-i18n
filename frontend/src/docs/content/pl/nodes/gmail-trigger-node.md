# Gmail Trigger

Węzeł **Gmail Trigger** obserwuje skrzynkę Gmail lub Google Workspace przez Gmail API i uruchamia workflow raz dla każdego nowego e-maila. Robi wszystko, co [IMAP Trigger](./imap-trigger-node.md), z tym samym wyjściem `email`, i dodaje to, co ma tylko Gmail: karty skrzynki odbiorczej (Primary, Promotions i pozostałe), etykiety, aliasy oraz akcję, którą Heym wykonuje na e-mailu po rozpoczęciu jego uruchomienia, na przykład oznaczenie go jako przeczytanego.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 0 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Jak często Heym sprawdza skrzynkę. Minimum i wartość domyślna `1` |
| `gmailMailbox` | String | Która poczta rozpoczyna uruchomienie. Zobacz [Skrzynki](#mailboxes). Domyślnie `inbox` |
| `gmailLabelId` | String | ID etykiety Gmail, gdy `gmailMailbox` ma wartość `label`. `gmailLabelName` zachowuje jej nazwę wyświetlaną |
| `gmailAliases` | String[] | Tylko e-mail wysłany lub dostarczony na jeden z tych adresów rozpoczyna uruchomienie. Puste oznacza dowolny adres |
| `gmailAfterAction` | String | Co Heym robi z e-mailem po rozpoczęciu jego uruchomienia. Zobacz [Po rozpoczęciu uruchomienia](#after-the-run-starts). Domyślnie `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Zapisuje każdy załącznik w Heym Drive właściciela workflow podczas uruchomienia. Domyślnie wyłączone |

Te pola przechowują zwykłe wartości, a nie wyrażenia: mechanizm odpytujący odczytuje je, zanim powstanie jakiekolwiek uruchomienie.

## Przewodnik konfiguracji

### 1. Utwórz dane logowania `gmail`

1. W [Google Cloud Console](https://console.cloud.google.com) włącz **Gmail API**.
2. Skonfiguruj ekran zgody OAuth i utwórz klienta OAuth typu **Web application**. Dodaj swoje konto Google jako użytkownika testowego, jeśli aplikacja działa w trybie testowym.
3. Zarejestruj `https://your-heym-domain/api/credentials/gmail/oauth/callback` jako autoryzowany URI przekierowania. W środowisku lokalnym użyj źródła Heym w przeglądarce z tą samą ścieżką.
4. Otwórz **Dashboard → Credentials → New → Gmail (OAuth2)**, wprowadź nazwę, Client ID i Client Secret, następnie kliknij **Connect** i zaloguj się na konto Gmail, które ma być obserwowane.
5. Zezwól Heymowi na czytanie, wysyłanie i porządkowanie poczty (`gmail.modify`). Dane logowania pokażą następnie połączony adres.

Tokeny są szyfrowane w magazynie i odnawiane automatycznie. `gmail.modify` pozwala Heymowi czytać pocztę, zmieniać etykiety i przenosić pocztę do Kosza, a także pozwala węzłowi [Gmail Send](./gmail-send-node.md) wysyłać z tego konta. Nie umożliwia trwałego usuwania poczty.

### 2. Dodaj węzeł do workflow

1. Przeciągnij **Gmail Trigger** na canvas i wybierz swoje dane logowania `gmail`.
2. Wybierz **Mailbox**. W przypadku **A label…** wybierz jedną z etykiet konta z listy.
3. Opcjonalnie podaj adresy w polu **Only email sent to**. Adresy własne konta (główny i aliasy **Send mail as**) pojawiają się jako klikalne chipy.
4. Wybierz, co ma się dziać **After the run starts**, i włącz **Download attachments to Drive**, gdy późniejszy węzeł potrzebuje plików.

## Skrzynki

| `gmailMailbox` | Uruchamia dla |
|----------------|------------------|
| `inbox` | Każdy e-mail w skrzynce odbiorczej, niezależnie od karty |
| `primary` | E-mail w skrzynce odbiorczej na karcie **Primary**, czyli poza Social, Promotions, Updates i Forums |
| `social`, `promotions`, `updates`, `forums` | E-mail w skrzynce odbiorczej na danej karcie |
| `important` | E-mail oznaczony przez Gmail jako ważny |
| `starred` | E-mail oznaczony gwiazdką |
| `sent` | E-mail wysłany z konta |
| `all` | Cała otrzymana poczta, łącznie z archiwum (na przykład wiadomości, które filtr Gmaila pomija w skrzynce odbiorczej). Własna poczta wysłana z konta nie jest uwzględniana |
| `label` | E-mail z wybraną etykietą |

Uruchomienie rozpoczyna się, gdy e-mail trafi do skrzynki, a także gdy zostanie do niej później przeniesiony lub oznaczony etykietą: dodanie gwiazdki uruchamia `starred`, a filtr Gmaila nadający etykietę uruchamia `label`. E-mail, który opuści skrzynkę i do niej wróci, rozpoczyna nowe uruchomienie, tak jak wiadomość przeniesiona z powrotem do folderu IMAP. Wersje robocze, Spam i Kosz nigdy nie rozpoczynają uruchomień.

## Aliasy

Gdy w polu **Only email sent to** (`gmailAliases`) podano adresy, e-mail rozpoczyna uruchomienie tylko wtedy, gdy jeden z nich znajduje się wśród jego adresów `To`, `Cc`, `Delivered-To`, `X-Original-To` lub `X-Forwarded-To`. Dopasowanie ignoruje wielkość liter, a w przypadku adresów `gmail.com` ignoruje też kropki, które ignoruje Gmail, więc `jane.doe@gmail.com` pasuje do `janedoe@gmail.com`.

Użyj tego dla:

- aliasu **Send mail as** lub aliasu Google Workspace, takiego jak `sales@example.com`,
- adresu z plusem, takiego jak `me+invoices@gmail.com`. Adres z plusem pasuje wyłącznie do siebie: `me@gmail.com` nie pasuje do poczty wysłanej na `me+invoices@gmail.com` ani odwrotnie.

## Po rozpoczęciu uruchomienia

| `gmailAfterAction` | Efekt w Gmailu |
|--------------------|-----------------|
| `none` | Nic. E-mail pozostaje bez zmian (domyślnie) |
| `markRead` | Oznacza e-mail jako przeczytany |
| `archive` | Usuwa go ze skrzynki odbiorczej |
| `markReadAndArchive` | Oba działania |
| `trash` | Przenosi go do Kosza, gdzie Gmail przechowuje go przez 30 dni |

Heym wykonuje akcję po rozpoczęciu uruchomienia e-maila, niezależnie od wyniku uruchomienia, również gdy uruchomienie czeka na przegląd człowieka lub działa na innej [instancji](../reference/cluster.md). Jeśli uruchomienia nie można było w ogóle rozpocząć, e-mail pozostaje nietknięty. Akcja odrzucona przez Gmaila jest rejestrowana, a następny e-mail i tak zostanie uruchomiony. Heym nigdy nie usuwa poczty trwale.

Trigger, którego akcja przenosi e-mail poza skrzynkę (archiwizacja, Kosz), może sprawić, że inny Gmail Trigger na tej samej skrzynce go nie zauważy, jeśli odpyta później. Takim workflow należy dać ten sam trigger lub zamiast tego użyć `markRead`.

## Semantyka triggera

- Pierwsze odpytanie zapisuje bieżący stan skrzynki i **nie** odtwarza starszych e-maili.
- Każdy nowy e-mail rozpoczyna osobne uruchomienie z `trigger_source = "gmail"`, najwyżej raz, również w instalacjach z wieloma workerami i wieloma instancjami.
- Jedno odpytanie obsługuje najwyżej 50 e-maili; pozostałe zostaną uruchomione przy następnym odpytaniu.
- Gdy dane logowania zostaną ponownie połączone z innym kontem Google albo Gmail przestanie przechowywać historię skrzynki od ostatniego odpytania (po około tygodniu wyłączenia), trigger ponownie zapisuje bieżący stan skrzynki, nie rozpoczynając uruchomień.
- Wyłączenie i ponowne włączenie triggera powoduje rozpoczęcie od bieżącego stanu skrzynki.

## Pola wyjściowe

Payload `email` ma te same pola co [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez `uid` z IMAP, oraz dodatkowo:

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID wiadomości Gmail |
| `$nodeLabel.email.threadId` | ID wątku Gmail |
| `$nodeLabel.email.labelIds` | Etykiety Gmail wiadomości, na przykład `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Krótki podgląd treści generowany przez Gmail |
| `$nodeLabel.attachments` | Jedna pozycja na załącznik, w kolejności występowania w e-mailu |
| `$nodeLabel.file_ids` | ID plików Drive zapisanych załączników; `[]`, gdy opcja jest wyłączona |
| `$nodeLabel.triggered_at` | Znacznik czasu ISO wykonania workflow |

## Załączniki w Heym Drive

**Download attachments to Drive** działa jak w [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): te same pola pozycji `attachments` i wartości `skipped_reason`, najwyżej 10 załączników na e-mail, każdy w limicie rozmiaru pliku Drive. Heym ponownie pobiera e-mail po jego ID Gmail podczas uruchomienia, więc e-mail przeniesiony do Kosza przez akcję po uruchomieniu nadal można odczytać. Te uruchomienia pozostają na [instancji głównej](../reference/cluster.md), gdzie znajdują się pliki Drive.

## Przykładowe workflow

**Skrzynka Primary → podsumowanie → oznacz jako przeczytane**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** z etykietą `supportGmail`, skrzynka **Primary tab**, po rozpoczęciu uruchomienia **Mark as read**
- **LLM** wiadomość użytkownika: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etykieta faktur → odczyt plików PDF → archiwizacja**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** z etykietą `invoiceGmail`, skrzynka **A label…** `Invoices`, **Mark as read and archive**
- **Agent** wiadomość użytkownika: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Uwagi

- Do dostawców poczty innych niż Gmail użyj [IMAP Trigger](./imap-trigger-node.md).
- Zawartość załączników nigdy nie trafia do wejścia workflow ani historii wykonań; trafiają tam tylko metadane.
- Workflow, który obserwuje `sent` i jednocześnie wysyła e-maile przez to samo konto, uruchamia sam siebie. Najpierw filtruj według odbiorcy lub tematu.

## Powiązane

- [Triggers](../reference/triggers.md): wszystkie punkty wejścia workflow
- [Integracje zewnętrzne](../reference/integrations.md#gmail-oauth2): konfiguracja danych logowania Gmail
- [Udostępnianie danych logowania](../reference/credentials-sharing.md#gmail-mailbox-access): co umożliwia udostępnienie danych logowania Gmail
- [Gmail Send](./gmail-send-node.md): odpowiedź z tego samego konta Gmail
- [Send Email](./send-email-node.md): odpowiedź lub przekazanie wiadomości przychodzącej przez SMTP
