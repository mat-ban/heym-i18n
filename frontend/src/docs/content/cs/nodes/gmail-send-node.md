# Gmail Send

Uzel **Gmail Send** odesílá e-mail z účtu Gmail nebo Google Workspace prostřednictvím Gmail API se stejným přihlašovacím údajem `gmail` jako [Gmail Trigger](./gmail-trigger-node.md). Má všechna pole uzlu [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body a přílohy z Drive) a není nutné nastavovat App Password ani SMTP server. Odeslaný e-mail se zobrazí ve složce **Sent** daného účtu.

## Přehled

| Vlastnost | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametry

| Parametr | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Přihlašovací údaj `gmail` (Google OAuth) |
| `fromAddress` | expression | Volitelné. Jedna z adres **Send mail as** účtu. Prázdné pole odešle jako účet s názvem, který pro něj Gmail zobrazuje |
| `to` | expression | Příjemce/příjemci. Pro více příjemců je oddělte čárkou; jméno v uvozovkách, například `"Doe, John" <john@example.com>`, se počítá jako jedna adresa |
| `cc` | expression | Příjemce/příjemci v kopii (CC) |
| `bcc` | expression | Příjemce/příjemci v skryté kopii (BCC). Skryté před ostatními příjemci |
| `subject` | expression | Předmět e-mailu |
| `emailBody` | expression | Tělo e-mailu. Tělo s HTML značkami, jako jsou `<p>`, `<div>`, `<table>` nebo `<br>`, se odešle jako HTML s alternativou v prostém textu |
| `attachments` | expression | ID souborů z [Drive](./drive-node.md) oddělená čárkou, která mají být přiložena. Přiložit lze pouze soubory vlastněné vlastníkem workflow nebo sdílené s jedním z jeho týmů |

Prázdné pole Subject nebo Body zůstane prázdné. Každé textové pole přijímá výrazy `$` a každé z nich lze přenechat [Agentovi](./agent-node.md), když je uzel připojen jako nástroj.

## Průvodce nastavením

1. Vytvořte přihlašovací údaj `gmail` podle popisu v části [nastavení Gmail Triggeru](./gmail-trigger-node.md#setup-guide). Stejný přihlašovací údaj čte i odesílá poštu: `gmail.modify` pokrývá obojí, takže přihlašovací údaj, který už obsluhuje Gmail Trigger, může odesílat bez opětovného připojení.
2. Přetáhněte **Gmail Send** na plátno a vyberte přihlašovací údaj.
3. Ponechte **From** prázdné, chcete-li odesílat jako účet, nebo klikněte na jednu z adres účtu zobrazených pod polem. Seznam obsahuje primární adresu a aliasy **Send mail as** nastavené v nastavení Gmailu.
4. Vyplňte **To**, **Subject** a **Body** a volitelně **Cc**, **Bcc** a **Attachments**.

## Adresa odesílatele

Gmail odesílá pouze z adresy, kterou účet vlastní: z primární adresy nebo ověřeného aliasu **Send mail as**. Pokud **From** uvádí jinou adresu, uzel před odesláním selže s jasnou chybou, místo aby Gmail tiše odeslal zprávu z primární adresy.

## Příklad

Odpověď na e-mail, kterým Gmail Trigger s označením `supportGmail` spustil běh:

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

## Poznámky

- Gmail přijímá zprávy do 35 MB včetně příloh.
- `message_id` a `thread_id` jsou ID odeslaného e-mailu v Gmailu pro pozdější uzel, který jej označí nebo vyhledá.
- Běh s přílohami probíhá na hlavní instanci clusteru, kde jsou uloženy soubory Drive. Bez příloh může běžet na kterékoli instanci.
- Pro jiné poskytovatele pošty použijte [Send Email](./send-email-node.md).

## Související

- [Gmail Trigger](./gmail-trigger-node.md): spuštění workflow při novém e-mailu v Gmailu
- [Outlook Send](./outlook-send-node.md): stejný uzel pro Outlook a Microsoft 365
- [Send Email](./send-email-node.md): odesílání přes libovolný SMTP server
- [Integrace třetích stran](../reference/integrations.md#gmail-oauth2): nastavení přihlašovacích údajů Gmail
- [Sdílení přihlašovacích údajů](../reference/credentials-sharing.md#gmail-mailbox-access): co sdílení přihlašovacích údajů Gmail umožňuje
