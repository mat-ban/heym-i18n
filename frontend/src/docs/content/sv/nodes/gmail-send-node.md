# Gmail-skicka

Noden **Gmail-skicka** skickar ett e-postmeddelande från ett Gmail- eller Google Workspace-konto via Gmail API, med samma `gmail`-autentiseringsuppgift som [Gmail Trigger](./gmail-trigger-node.md). Den har alla fält från noden [Skicka e-post](./send-email-node.md) (Till, Kopia, Dold kopia, Ämne, Brödtext och Drive-bilagor), och det finns ingen App Password eller SMTP-server att konfigurera. Det skickade e-postmeddelandet visas i kontots **Skickat**.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 1 |
| Utdata | 1 |
| Utdata | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-autentiseringsuppgift (Google OAuth) |
| `fromAddress` | uttryck | Valfritt. En av kontots adresser under **Skicka e-post som**. Tomt fält skickar som kontot, med det namn Gmail visar för det |
| `to` | uttryck | Mottagare. Kommaseparerade vid flera; ett citerat namn som `"Doe, John" <john@example.com>` räknas som en |
| `cc` | uttryck | Kopia till mottagare |
| `bcc` | uttryck | Dold kopia till mottagare. Dold för övriga mottagare |
| `subject` | uttryck | E-postämne |
| `emailBody` | uttryck | E-postens brödtext. En brödtext med HTML-taggar som `<p>`, `<div>`, `<table>` eller `<br>` skickas som HTML med ett klartextalternativ |
| `attachments` | uttryck | Kommaseparerade [Drive](./drive-node.md)-fil-ID:n att bifoga. Endast filer som ägs av workflowets ägare eller som delats med en av dennes team kan bifogas |

Ett tomt Ämne eller Brödtext förblir tomt. Varje textfält accepterar `$`-uttryck, och vart och ett kan lämnas till en [Agent-nod](./agent-node.md) när noden kopplas som ett verktyg.

## Installationsguide

1. Skapa en `gmail`-autentiseringsuppgift enligt beskrivningen i [installationen för Gmail Trigger](./gmail-trigger-node.md#setup-guide). Samma autentiseringsuppgift läser och skickar e-post: `gmail.modify` täcker båda, så en autentiseringsuppgift som redan kör en Gmail Trigger kan skicka utan att återansluta.
2. Dra **Gmail-skicka** till canvas och välj autentiseringsuppgiften.
3. Lämna **Från** tomt för att skicka som kontot, eller klicka på en av kontots adresser som visas under fältet. Listan innehåller den primära adressen och de **Skicka e-post som**-alias som angetts i Gmails inställningar.
4. Fyll i **Till**, **Ämne** och **Brödtext** samt eventuellt **Kopia**, **Dold kopia** och **Bilagor**.

## Från-adress

Gmail skickar endast som en adress som kontot äger: sin primära adress eller ett verifierat **Skicka e-post som**-alias. När **Från** anger någon annan adress misslyckas noden med ett tydligt fel innan något skickas, i stället för att Gmail tyst skickar från den primära adressen.

## Exempel

Svara på ett e-postmeddelande som en Gmail Trigger med etiketten `supportGmail` startade körningen med:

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

## Anteckningar

- Gmail accepterar meddelanden upp till 35 MB, bilagor inräknade.
- `message_id` och `thread_id` är Gmails ID:n för det skickade e-postmeddelandet, för en senare nod som märker eller slår upp det.
- En körning med bilagor körs på huvudinstansen i ett kluster, där Drive-filer lagras. Utan bilagor kan den köras på vilken instans som helst.
- Använd [Skicka e-post](./send-email-node.md) för andra e-postleverantörer.

## Relaterat

- [Gmail Trigger](./gmail-trigger-node.md): starta en workflow vid ny e-post i Gmail
- [Outlook-skicka](./outlook-send-node.md): samma nod för Outlook och Microsoft 365
- [Skicka e-post](./send-email-node.md): skicka via valfri SMTP-server
- [Tredjepartsintegrationer](../reference/integrations.md#gmail-oauth2): konfiguration av Gmail-autentiseringsuppgift
- [Delning av autentiseringsuppgifter](../reference/credentials-sharing.md#gmail-mailbox-access): vad delning av en Gmail-autentiseringsuppgift tillåter
