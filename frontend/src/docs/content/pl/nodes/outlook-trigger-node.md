# Outlook Trigger

Węzeł **Outlook Trigger** obserwuje skrzynkę Outlook.com lub Microsoft 365 (służbową albo szkolną) przez Microsoft Graph i uruchamia workflow raz dla każdego nowego e-maila. Robi wszystko, co [IMAP Trigger](./imap-trigger-node.md), z tym samym wyjściem `email`, i dodaje to, co ma Outlook: skrzynkę Focused i Other, foldery poczty, oznaczoną pocztę, aliasy oraz akcję, którą Heym wykonuje na e-mailu po rozpoczęciu jego uruchomienia, na przykład oznaczenie go jako przeczytanego.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 0 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Jak często Heym sprawdza skrzynkę. Minimum i wartość domyślna `1` |
| `outlookMailbox` | String | Która poczta rozpoczyna uruchomienie. Zobacz [Skrzynki](#mailboxes). Domyślnie `inbox` |
| `outlookFolderId` | String | ID folderu poczty, gdy `outlookMailbox` ma wartość `folder`. `outlookFolderName` zachowuje swoją ścieżkę, na przykład `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Tylko oznaczona poczta w skrzynce rozpoczyna uruchomienie. Zobacz [Oznaczona poczta](#flagged-email). Domyślnie wyłączone |
| `outlookAliases` | String[] | Tylko e-mail wysłany lub dostarczony na jeden z tych adresów rozpoczyna uruchomienie. Puste oznacza dowolny adres |
| `outlookAfterAction` | String | Co Heym robi z e-mailem po rozpoczęciu jego uruchomienia. Zobacz [Po rozpoczęciu uruchomienia](#after-the-run-starts). Domyślnie `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Zapisuje każdy załącznik w Heym Drive właściciela workflow podczas uruchomienia. Domyślnie wyłączone |

Te pola przechowują zwykłe wartości, a nie wyrażenia: mechanizm odpytujący odczytuje je, zanim powstanie jakiekolwiek uruchomienie.

## Przewodnik konfiguracji

### 1. Utwórz dane logowania `outlook`

1. W [Microsoft Entra admin center](https://entra.microsoft.com) otwórz **App registrations → New registration**. W obszarze **Supported account types** wybierz konta, które mają się łączyć: dowolna organizacja plus osobiste konta Microsoft albo tylko własna organizacja.
2. Dodaj identyfikator URI przekierowania typu **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. W środowisku lokalnym użyj źródła Heym w przeglądarce z tą samą ścieżką.
3. W obszarze **API permissions** dodaj delegowane uprawnienia Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` i `offline_access`. Jeśli organizacja nie pozwala użytkownikom wyrażać zgody na aplikacje, administrator klika **Grant admin consent**.
4. W obszarze **Certificates & secrets** utwórz sekret klienta i skopiuj jego **Value**.
5. Otwórz **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, wprowadź nazwę, **Application (client) ID**, sekret klienta i **Tenant**, następnie kliknij **Connect** i zaloguj się na skrzynkę, która ma być obserwowana.

| Tenant | Kto może się połączyć |
|--------|-----------------|
| `common` (domyślnie) | Służbowe, szkolne i osobiste konta Microsoft |
| `organizations` | Dowolne konto służbowe lub szkolne |
| `consumers` | Tylko konta Outlook.com, Hotmail i Live |
| Identyfikator lub domena dzierżawy, taka jak `contoso.com` | Konta tej jednej organizacji |

Tokeny są szyfrowane w magazynie i odnawiane automatycznie. `Mail.ReadWrite` pozwala Heymowi czytać pocztę, oznaczać ją jako przeczytaną i przenosić między folderami, a `Mail.Send` pozwala węzłowi [Outlook Send](./outlook-send-node.md) wysyłać ze skrzynki. Heym nigdy nie usuwa poczty trwale. Po połączeniu dane logowania pokazują połączony adres.

### 2. Dodaj węzeł do workflow

1. Przeciągnij **Outlook Trigger** na canvas i wybierz swoje dane logowania `outlook`.
2. Wybierz **Mailbox**. W przypadku **A folder…** wybierz jeden z folderów konta z listy; zagnieżdżone foldery pokazują swoją ścieżkę.
3. Włącz **Flagged email only**, aby uruchamiać tylko dla oznaczonych e-maili.
4. Opcjonalnie podaj adresy w polu **Only email sent to**. Adresy własne konta (główny i aliasy) pojawiają się jako klikalne chipy.
5. Wybierz, co ma się dziać **After the run starts**, i włącz **Download attachments to Drive**, gdy późniejszy węzeł potrzebuje plików.

### Exchange Server (on-premises)

Dla organizacji, która używa własnego serwera Exchange zamiast Microsoft 365, wybierz **Sign in with → Exchange Server (on-premises)** w danych logowania `outlook` i wprowadź adres e-mail oraz hasło Windows; nazwa użytkownika (puste pole oznacza logowanie adresem e-mail) i serwer są opcjonalne. Heym odczytuje skrzynkę przez Exchange Web Services; zobacz [logowanie do Exchange Server](../reference/integrations.md#exchange-server-on-premises). Działa każda skrzynka z wyjątkiem **Focused** i **Other**, których Exchange Server nie ma. Jeśli Exchange odrzuci hasło, trigger przestaje odpytować, dopóki dane logowania nie zostaną zaktualizowane.

## Skrzynki

| `outlookMailbox` | Uruchamia dla |
|------------------|------------------|
| `inbox` | Każdy e-mail otrzymany w skrzynce odbiorczej |
| `focused` | E-mail w skrzynce odbiorczej w **Focused** |
| `other` | E-mail w skrzynce odbiorczej w **Other** |
| `important` | E-mail oznaczony jako wysoki priorytet, w dowolnym folderze odbierającym pocztę |
| `sent` | E-mail wysłany przez konto (Sent Items) |
| `all` | Cała otrzymana poczta, łącznie z zarchiwizowaną i uporządkowaną. Sent Items, Drafts, Deleted Items, Junk Email i Outbox są pomijane |
| `folder` | E-mail w wybranym folderze, na przykład w folderze, do którego reguła Outlooka kieruje pocztę |

Uruchomienie rozpoczyna się, gdy e-mail zostanie odebrany do skrzynki. Poczta, którą reguła Outlooka kieruje do folderu, liczy się dla tego folderu. Ręczne przeniesienie starszego e-maila do folderu nie rozpoczyna uruchomienia; użyj **Flagged email only**, gdy chcesz samodzielnie wybierać starsze e-maile.

## Oznaczona poczta

Gdy opcja **Flagged email only** (`outlookFlaggedOnly`) jest włączona, tylko oznaczona poczta w wybranej skrzynce rozpoczyna uruchomienie:

- Oznaczenie e-maila rozpoczyna jego uruchomienie przy następnym odpytaniu, niezależnie od wieku e-maila.
- E-mail, który przychodzi już oznaczony (na przykład przez regułę), również rozpoczyna uruchomienie.
- E-mail oznaczony przed włączeniem triggera nie rozpoczyna uruchomień.
- Odznaczenie e-maila i ponowne oznaczenie rozpoczyna kolejne uruchomienie. Oznaczenie flagi jako ukończonej liczy się jako odznaczenie.

Łączy się z każdą skrzynką: **Inbox** plus **Flagged email only** reaguje na oznaczenia w skrzynce odbiorczej, **All mail** na oznaczenia w dowolnym miejscu. Trigger śledzi do 1000 oznaczonych e-maili na skrzynkę.

## Aliasy

Gdy w polu **Only email sent to** (`outlookAliases`) podano adresy, e-mail rozpoczyna uruchomienie tylko wtedy, gdy jeden z nich znajduje się wśród jego adresów `To`, `Cc`, `Delivered-To`, `X-Original-To` lub `X-Forwarded-To`. Dopasowanie ignoruje wielkość liter.

Użyj tego dla:

- aliasu Microsoft 365 (dodatkowego adresu skrzynki), takiego jak `sales@contoso.com`,
- adresu z plusem, takiego jak `me+invoices@contoso.com`. Adres z plusem pasuje wyłącznie do siebie.

## Po rozpoczęciu uruchomienia

| `outlookAfterAction` | Efekt w Outlooku |
|----------------------|-------------------|
| `none` | Nic. E-mail pozostaje bez zmian (domyślnie) |
| `markRead` | Oznacza e-mail jako przeczytany |
| `archive` | Przenosi go do folderu Archiwum |
| `markReadAndArchive` | Oba działania |
| `delete` | Przenosi go do Deleted Items, skąd można go odzyskać |

Heym wykonuje akcję po rozpoczęciu uruchomienia e-maila, niezależnie od wyniku uruchomienia, również gdy uruchomienie czeka na przegląd człowieka lub działa na innej [instancji](../reference/cluster.md). Jeśli uruchomienia nie można było w ogóle rozpocząć, e-mail pozostaje nietknięty. Akcja odrzucona przez Outlooka (na przykład **Archive** w skrzynce bez folderu Archiwum) jest rejestrowana, a następny e-mail i tak zostanie uruchomiony. Heym nigdy nie usuwa poczty trwale.

## Semantyka triggera

- Pierwsze odpytanie zapisuje bieżący stan skrzynki i **nie** odtwarza starszych e-maili.
- Każdy nowy e-mail rozpoczyna osobne uruchomienie z `trigger_source = "outlook"`, najwyżej raz, również w instalacjach z wieloma workerami i wieloma instancjami.
- E-mail, który pojawi się w skrzynce do 10 minut po odebraniu, nadal rozpoczyna swoje uruchomienie.
- Jedno odpytanie obsługuje najwyżej 50 e-maili; pozostałe zostaną uruchomione przy następnym odpytaniu.
- Zmiana konta, skrzynki, folderu lub opcji **Flagged email only** ponownie zapisuje bieżący stan skrzynki bez rozpoczynania uruchomień.
- Wyłączenie i ponowne włączenie triggera powoduje rozpoczęcie od bieżącego stanu skrzynki.

## Pola wyjściowe

Payload `email` ma te same pola co [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez `uid` z IMAP, oraz dodatkowo:

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID wiadomości Outlook (pozostaje takie samo, gdy e-mail przenosi się między folderami) |
| `$nodeLabel.email.conversationId` | ID konwersacji Outlook |
| `$nodeLabel.email.folderId` | ID folderu, w którym znajduje się e-mail |
| `$nodeLabel.email.categories` | Kategorie Outlook e-maila, na przykład `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` lub `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` lub `other` |
| `$nodeLabel.email.flagged` | Czy e-mail jest oznaczony |
| `$nodeLabel.email.isRead` | Czy e-mail był przeczytany, gdy odpytanie go zobaczyło |
| `$nodeLabel.email.webLink` | Link otwierający e-mail w Outlooku w przeglądarce |
| `$nodeLabel.email.snippet` | Krótki podgląd treści generowany przez Outlook |
| `$nodeLabel.attachments` | Jedna pozycja na załącznik, w kolejności występowania w e-mailu |
| `$nodeLabel.file_ids` | ID plików Drive zapisanych załączników; `[]`, gdy opcja jest wyłączona |
| `$nodeLabel.triggered_at` | Znacznik czasu ISO wykonania workflow |

## Załączniki w Heym Drive

**Download attachments to Drive** działa jak w [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): te same pola pozycji `attachments` i wartości `skipped_reason`, najwyżej 10 załączników na e-mail, każdy w limicie rozmiaru pliku Drive. Heym ponownie pobiera e-mail po jego ID Outlook podczas uruchomienia, więc e-mail przeniesiony do Archiwum lub Deleted Items przez akcję po uruchomieniu nadal można odczytać. Te uruchomienia pozostają na [instancji głównej](../reference/cluster.md), gdzie znajdują się pliki Drive.

## Przykładowe workflow

**Skrzynka Focused → podsumowanie → oznacz jako przeczytane**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** z etykietą `supportOutlook`, skrzynka **Focused Inbox**, po rozpoczęciu uruchomienia **Mark as read**
- **LLM** wiadomość użytkownika: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Oznacz e-mail → utwórz zadanie follow-up**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** z etykietą `flaggedOutlook`, skrzynka **Inbox**, włączone **Flagged email only**
- **Agent** wiadomość użytkownika: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Folder faktur → odczyt plików PDF → archiwizacja**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** z etykietą `invoiceOutlook`, skrzynka **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** wiadomość użytkownika: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Uwagi

- Do Gmaila użyj [Gmail Trigger](./gmail-trigger-node.md), a do innych dostawców poczty [IMAP Trigger](./imap-trigger-node.md). Microsoft 365 nie akceptuje już haseł przez IMAP, więc dla skrzynek Outlook preferuj ten węzeł.
- Trigger odczytuje własną skrzynkę zalogowanego użytkownika.
- Zawartość załączników nigdy nie trafia do wejścia workflow ani historii wykonań; trafiają tam tylko metadane.
- Workflow, który obserwuje `sent` i jednocześnie wysyła e-maile przez to samo konto, uruchamia sam siebie. Najpierw filtruj według odbiorcy lub tematu.

## Powiązane

- [Triggers](../reference/triggers.md): wszystkie punkty wejścia workflow
- [Integracje zewnętrzne](../reference/integrations.md#outlook-mail-oauth2): konfiguracja danych logowania Outlook
- [Udostępnianie danych logowania](../reference/credentials-sharing.md#outlook-mailbox-access): co umożliwia udostępnienie danych logowania Outlook
- [Outlook Send](./outlook-send-node.md): odpowiedź z tej samej skrzynki Outlook
- [Send Email](./send-email-node.md): odpowiedź lub przekazanie wiadomości przychodzącej przez SMTP
