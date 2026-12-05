# Gmail Send

Węzeł **Gmail Send** wysyła e-mail z konta Gmail lub Google Workspace przez Gmail API, używając tych samych danych logowania `gmail` co [Gmail Trigger](./gmail-trigger-node.md). Ma wszystkie pola węzła [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body i załączniki z Drive) i nie wymaga konfigurowania App Password ani serwera SMTP. Wysłany e-mail pojawia się w skrzynce **Sent** danego konta.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 1 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania `gmail` (Google OAuth) |
| `fromAddress` | expression | Opcjonalne. Jeden z adresów **Send mail as** konta. Puste pole powoduje wysyłkę jako konto, z nazwą wyświetlaną przez Gmail |
| `to` | expression | Odbiorca lub odbiorcy. Wiele adresów należy rozdzielić przecinkami; nazwa w cudzysłowie, taka jak `"Doe, John" <john@example.com>`, liczy się jako jeden adres |
| `cc` | expression | Odbiorca lub odbiorcy w kopii (CC) |
| `bcc` | expression | Odbiorca lub odbiorcy w kopii ukrytej (BCC). Ukryte przed pozostałymi odbiorcami |
| `subject` | expression | Temat e-maila |
| `emailBody` | expression | Treść e-maila. Treść zawierająca znaczniki HTML, takie jak `<p>`, `<div>`, `<table>` lub `<br>`, jest wysyłana jako HTML z alternatywną wersją tekstową |
| `attachments` | expression | Rozdzielone przecinkami identyfikatory plików [Drive](./drive-node.md) do załączenia. Załączyć można wyłącznie pliki należące do właściciela workflow lub udostępnione jednemu z jego zespołów |

Puste pole Subject lub Body pozostaje puste. Każde pole tekstowe akceptuje wyrażenia `$`, a każde z nich można pozostawić [Agentowi](./agent-node.md), gdy węzeł jest dołączony jako narzędzie.

## Przewodnik konfiguracji

1. Utwórz dane logowania `gmail` zgodnie z opisem w sekcji [konfiguracji Gmail Trigger](./gmail-trigger-node.md#setup-guide). Te same dane logowania odczytują i wysyłają pocztę: `gmail.modify` obejmuje oba przypadki, więc dane logowania, które już obsługują Gmail Trigger, mogą wysyłać bez ponownego łączenia.
2. Przeciągnij **Gmail Send** na canvas i wybierz dane logowania.
3. Pozostaw pole **From** puste, aby wysłać jako konto, lub kliknij jeden z adresów konta wyświetlanych pod polem. Lista zawiera adres główny oraz aliasy **Send mail as** skonfigurowane w ustawieniach Gmaila.
4. Wypełnij pola **To**, **Subject** i **Body**, a opcjonalnie **Cc**, **Bcc** i **Attachments**.

## Adres nadawcy

Gmail wysyła wiadomości wyłącznie z adresu należącego do konta: jego adresu głównego lub zweryfikowanego aliasu **Send mail as**. Gdy pole **From** wskazuje inny adres, węzeł kończy się czytelnym błędem, zanim cokolwiek zostanie wysłane, zamiast cichej wysyłki z adresu głównego przez Gmail.

## Przykład

Odpowiedź na e-mail, od którego Gmail Trigger z etykietą `supportGmail` rozpoczął uruchomienie:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Uwagi

- Gmail przyjmuje wiadomości do 35 MB, łącznie z załącznikami.
- `message_id` i `thread_id` to identyfikatory wysłanego e-maila w Gmailu, przydatne dla późniejszego węzła, który nada mu etykietę lub go wyszuka.
- Uruchomienie z załącznikami działa na instancji głównej klastra, gdzie przechowywane są pliki Drive. Bez załączników może działać na dowolnej instancji.
- W przypadku innych dostawców poczty użyj węzła [Send Email](./send-email-node.md).

## Powiązane

- [Gmail Trigger](./gmail-trigger-node.md): uruchamianie workflow po nowym e-mailu w Gmailu
- [Outlook Send](./outlook-send-node.md): ten sam węzeł dla Outlook i Microsoft 365
- [Send Email](./send-email-node.md): wysyłka przez dowolny serwer SMTP
- [Integracje zewnętrzne](../reference/integrations.md#gmail-oauth2): konfiguracja danych logowania Gmail
- [Udostępnianie danych logowania](../reference/credentials-sharing.md#gmail-mailbox-access): co umożliwia udostępnienie danych logowania Gmail
