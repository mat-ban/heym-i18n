# Outlook Send

Węzeł **Outlook Send** wysyła e-mail ze skrzynki Outlook.com lub Microsoft 365 (służbowej albo szkolnej) przez Microsoft Graph. Ma wszystkie pola węzła [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body i załączniki z Drive) i używa tych samych danych logowania `outlook` co [Outlook Trigger](./outlook-trigger-node.md). Microsoft wycofuje logowanie hasłem przez SMTP, więc jest to sposób wysyłania z poczty Microsoft. Wysłany e-mail pojawia się w skrzynce **Sent Items**.

## Przegląd

| Właściwość | Wartość |
|----------|-------|
| Wejścia | 1 |
| Wyjścia | 1 |
| Wyjście | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametry

| Parametr | Typ | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Dane logowania `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Opcjonalnie. Inny adres, z którego ma być wysyłka: alias konta lub skrzynka współdzielona, z której konto może wysyłać. Puste pole oznacza wysyłkę jako zalogowane konto |
| `to` | expression | Odbiorca lub odbiorcy. Wiele adresów należy rozdzielić przecinkami; nazwa w cudzysłowie, taka jak `"Doe, John" <john@example.com>`, liczy się jako jeden adres |
| `cc` | expression | Odbiorca lub odbiorcy w kopii (CC) |
| `bcc` | expression | Odbiorca lub odbiorcy w kopii ukrytej (BCC). Ukryte przed pozostałymi odbiorcami |
| `subject` | expression | Temat e-maila |
| `emailBody` | expression | Treść e-maila. Treść zawierająca znaczniki HTML, takie jak `<p>`, `<div>`, `<table>` lub `<br>`, jest wysyłana jako HTML, a wszystko inne jako tekst |
| `attachments` | expression | Rozdzielone przecinkami identyfikatory plików [Drive](./drive-node.md) do załączenia. Załączyć można wyłącznie pliki należące do właściciela workflow lub udostępnione jednemu z jego zespołów |

Puste pole Subject lub Body pozostaje puste. Każde pole tekstowe akceptuje wyrażenia `$`, a każde z nich można pozostawić [Agentowi](./agent-node.md), gdy węzeł jest dołączony jako narzędzie.

## Przewodnik konfiguracji

1. Utwórz dane logowania `outlook` zgodnie z opisem w sekcji [konfiguracji Outlook Trigger](./outlook-trigger-node.md#setup-guide). Wysyłanie wymaga delegowanego uprawnienia Microsoft Graph `Mail.Send` obok `Mail.ReadWrite`, `User.Read` i `offline_access`.
2. Przeciągnij **Outlook Send** na canvas i wybierz dane logowania.
3. Pozostaw pole **From** puste, aby wysłać jako konto, lub wprowadź inny adres. Adresy własne konta są wyświetlane pod polem.
4. Wypełnij pola **To**, **Subject** i **Body**, a opcjonalnie **Cc**, **Bcc** i **Attachments**.

### Dane logowania połączone przed Outlook Send

Dane logowania Outlook połączone, zanim ten węzeł powstał, otrzymały tylko `Mail.ReadWrite`, co nie pozwala wysyłać. Ich triggery nadal działają. Aby wysyłać za ich pomocą, dodaj `Mail.Send` do uprawnień API aplikacji, a następnie otwórz dane logowania w **Credentials** i ponownie kliknij **Connect**. Do tego czasu węzeł wyświetla przypomnienie pod danymi logowania, a uruchomienie kończy się błędem przed wysłaniem.

### Exchange Server (on-premises)

Dane logowania `outlook`, które logują się do własnego serwera Exchange organizacji, wysyłają przez Exchange Web Services i zachowują kopię w Sent Items. Nie wymaga to uprawnienia `Mail.Send` ani ponownego połączenia; zobacz [logowanie do Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Adres nadawcy

Exchange decyduje, kto może wysyłać z jakiego adresu. Wysyłka z aliasu działa, gdy organizacja na to pozwala, a wysyłka ze skrzynki współdzielonej wymaga uprawnienia **Send As** na tej skrzynce. Gdy Microsoft odrzuci adres From, węzeł kończy się błędem z podaniem przyczyny.

## Przykład

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Uwagi

- Duże załączniki (3 MB i więcej) są przesyłane w częściach, więc wiadomość może mieć rozmiar dozwolony przez skrzynkę (domyślnie 35 MB w Microsoft 365).
- Uruchomienie z załącznikami działa na instancji głównej klastra, gdzie przechowywane są pliki Drive. Bez załączników może działać na dowolnej instancji.
- W przypadku innych dostawców poczty użyj węzła [Send Email](./send-email-node.md).

## Powiązane

- [Outlook Trigger](./outlook-trigger-node.md): uruchamianie workflow po nowym e-mailu w Outlooku
- [Gmail Send](./gmail-send-node.md): ten sam węzeł dla Gmaila
- [Send Email](./send-email-node.md): wysyłka przez dowolny serwer SMTP
- [Integracje zewnętrzne](../reference/integrations.md#outlook-mail-oauth2): konfiguracja danych logowania Outlook
- [Udostępnianie danych logowania](../reference/credentials-sharing.md#outlook-mailbox-access): co umożliwia udostępnienie danych logowania Outlook
