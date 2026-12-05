# Trigger IMAP

Węzeł **Trigger IMAP** odpytuje skrzynkę e-mail w ustalonym interwale i uruchamia workflow raz dla każdej nowo wykrytej wiadomości. Jest to węzeł triggera o zerowym wejściu, przeznaczony do automatyzacji poczty przychodzącej, takiej jak triage zgłoszeń, monitorowanie skrzynek współdzielonych oraz skrzynki zatwierdzeń.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 0 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania `imap` zawierające serwer, login, skrzynkę i ustawienia SSL |
| `pollIntervalMinutes` | Integer | Jak często Heym sprawdza skrzynkę w poszukiwaniu nowej poczty |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Zapisuje każdy załącznik w Heym Drive właściciela workflow podczas przebiegu. Domyślnie wyłączone |

## Przewodnik konfiguracji

### 1. Utwórz dane logowania `imap`

1. Przejdź do **Settings → Credentials → New Credential**
2. Wybierz typ **IMAP Email Inbox**
3. Wprowadź:
   - **IMAP Host** (na przykład `imap.gmail.com`)
   - **IMAP Port** (`993` dla SSL/TLS u większości dostawców)
   - **Username / Email**
   - **Password / App Password**
   - Opcjonalnie **Mailbox** (domyślnie: `INBOX`)
4. Pozostaw **Use SSL / TLS** włączone, chyba że serwer pocztowy wyraźnie wymaga IMAP bez SSL
5. Zapisz dane logowania

### 2. Dodaj węzeł do workflow

1. Przeciągnij **IMAP Trigger** na canvas
2. Wybierz węzeł, aby otworzyć panel Properties
3. Wybierz swoje dane logowania `imap`
4. Ustaw **Poll Interval (Minutes)** na wartość całkowitą, taką jak `1`, `5` lub `15`
5. Włącz **Download attachments to Drive**, gdy późniejszy węzeł potrzebuje załączonych plików, a nie tylko ich nazw

## Semantyka triggera

- Pierwsze odpytanie ustala punkt odniesienia dla bieżącej zawartości skrzynki i **nie** odtwarza starszej poczty.
- Kolejne odpytania uruchamiają trigger raz dla każdej wiadomości, której IMAP UID jest nowszy niż zapisany kursor.
- Jeśli `UIDVALIDITY` skrzynki ulegnie zmianie, Heym resetuje kursor i ponownie ustala punkt odniesienia, aby uniknąć duplikatów przetwarzania.
- Wskazanie triggera na inną skrzynkę (poświadczenie, host, nazwa użytkownika lub folder) ustanawia nową linię bazową, dzięki czemu istniejące wiadomości w tej skrzynce nie są uruchamiane.
- Każdy nowy e-mail uruchamia osobne wykonanie workflow z `trigger_source = "imap"`.

## Pola wyjściowe

Po uruchomieniu triggera węzły downstream mogą uzyskać dostęp do:

| Wyrażenie | Opis |
|------------|-------------|
| `$nodeLabel.email` | Pełny sparsowany payload e-mail |
| `$nodeLabel.email.subject` | Zdekodowany temat |
| `$nodeLabel.email.from` | Surowy nagłówek `From` |
| `$nodeLabel.email.fromAddresses` | Sparsowana lista nadawców |
| `$nodeLabel.email.toAddresses` | Sparsowana lista odbiorców |
| `$nodeLabel.email.ccAddresses` | Sparsowana lista CC |
| `$nodeLabel.email.replyToAddresses` | Sparsowana lista reply-to |
| `$nodeLabel.email.text` | Treść w postaci zwykłego tekstu |
| `$nodeLabel.email.html` | Treść HTML |
| `$nodeLabel.email.attachments` | Tablica metadanych załączników (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Zdekodowany obiekt nagłówków |
| `$nodeLabel.email.uid` | IMAP UID do deduplikacji lub logowania |
| `$nodeLabel.attachments` | Jeden element na załącznik, w kolejności e-maili (patrz poniżej) |
| `$nodeLabel.file_ids` | ID plików Drive zapisanych załączników; `[]`, gdy opcja jest wyłączona |
| `$nodeLabel.triggered_at` | Znacznik czasu ISO dla wykonania workflow |

## Załączniki w Heym Drive

Z włączoną opcją **Download attachments to Drive** każdy załącznik jest zapisywany w [Drive](../tabs/drive-tab.md) właściciela workflow, ze źródłem IMAP Trigger. Każdy element w `$nodeLabel.attachments` ma:

| Pole | Opis |
|-------|-------------|
| `id` | ID pliku Drive lub `null`, gdy plik nie został zapisany |
| `filename` | Nazwa pliku załącznika |
| `content_type` | Typ MIME, na przykład `application/pdf` |
| `size_bytes` | Rozmiar w bajtach |
| `download_url` | Link pobierania z Drive lub `null`, gdy plik nie został zapisany |
| `skipped_reason` | `null` dla zapisanego pliku, w przeciwnym razie `too_large`, `too_many` lub `unavailable` |

`$nodeLabel.file_ids` ma taki sam kształt jak `file_ids` węzła Slack. Umieść je w wiadomości użytkownika węzła [Agent](./agent-node.md), a agent otworzy pliki za pomocą analizy plików, albo przekaż je do węzła [Converter](./converter-node.md) lub [Drive](./drive-node.md).

Gdy opcja jest wyłączona, `$nodeLabel.attachments` zawiera te same metadane co `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), więc wyrażenia czytające `attachments` działają w obu trybach. `email.attachments` nigdy się nie zmienia.

**Limity:**

- Załącznik większy niż limit rozmiaru plików Drive jest pomijany z `too_large`; pozostałe nadal są zapisywane.
- Zapisywanych jest maksymalnie 10 załączników na e-mail. Pozostałe są wymieniane z `too_many`.
- Heym pobiera e-mail ponownie przy starcie przebiegu. Jeśli został usunięty lub przeniesiony albo skrzynka została odbudowana (`UIDVALIDITY` się zmienił), nic nie jest zapisywane, a każdy element ma wartość `unavailable`. Przebieg kontynuuje z tekstem e-maila.
- Błąd przechowywania, np. pełny dysk, powoduje niepowodzenie kroku i nie pozostawia częściowych plików.
- E-mail pozostaje nieprzeczytany: Heym otwiera skrzynkę tylko do odczytu.
- Te przebiegi pozostają na [głównej instancji](../reference/cluster.md), gdzie znajdują się pliki Drive.

## Przykładowy workflow

**Przychodzący e-mail do wsparcia → podsumowanie → routing**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** label: `supportInbox`
- **LLM** user message: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Skrzynka faktur → odczyt PDF → zapis w logu**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Etykieta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** włączone
- Wiadomość użytkownika **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** wstawia jeden wiersz na fakturę

## Uwagi

- Wielu dostawców wymaga **hasła aplikacji** do dostępu IMAP zamiast hasła głównego konta.
- Treść załączników nigdy nie trafia do danych wejściowych workflow ani historii wykonania; tylko metadane. Włącz **Download attachments to Drive**, aby pracować z samymi plikami.
- Obrazy osadzone z nazwą pliku, takie jak logo w podpisie, liczą się jako załączniki.
- Użyj [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) lub [DataTable](./datatable-node.md) dalej w przepływie, aby kierować lub rejestrować nowe e-maile.

## Powiązane

- [Triggers](../reference/triggers.md) – Przegląd wszystkich punktów wejścia workflow
- [Third-Party Integrations](../reference/integrations.md) – Konfiguracja danych logowania IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Dodawanie i zarządzanie danymi logowania `imap`
- [Send Email](./send-email-node.md) – Odpowiadanie lub przekazywanie wiadomości przychodzących
