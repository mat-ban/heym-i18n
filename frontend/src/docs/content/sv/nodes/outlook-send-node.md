# Outlook-skicka

Noden **Outlook-skicka** skickar ett e-postmeddelande från en Outlook.com- eller Microsoft 365-brevlåda (arbete eller skola) via Microsoft Graph. Den har alla fält från noden [Skicka e-post](./send-email-node.md) (Till, Kopia, Dold kopia, Ämne, Brödtext och Drive-bilagor) och använder samma `outlook`-autentiseringsuppgift som [Outlook Trigger](./outlook-trigger-node.md). Microsoft avvecklar lösenordsinloggning för SMTP, så detta är sättet att skicka från en Microsoft-brevlåda. Det skickade e-postmeddelandet visas i brevlådans **Skickade objekt**.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 1 |
| Utdata | 1 |
| Utdata | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-autentiseringsuppgift (Microsoft OAuth) |
| `fromAddress` | uttryck | Valfritt. En annan adress att skicka från: ett alias för kontot eller en delad brevlåda som det får skicka som. Tomt fält skickar som det inloggade kontot |
| `to` | uttryck | Mottagare. Kommaseparerade vid flera; ett citerat namn som `"Doe, John" <john@example.com>` räknas som en |
| `cc` | uttryck | Kopia till mottagare |
| `bcc` | uttryck | Dold kopia till mottagare. Dold för övriga mottagare |
| `subject` | uttryck | E-postämne |
| `emailBody` | uttryck | E-postens brödtext. En brödtext med HTML-taggar som `<p>`, `<div>`, `<table>` eller `<br>` skickas som HTML, allt annat som text |
| `attachments` | uttryck | Kommaseparerade [Drive](./drive-node.md)-fil-ID:n att bifoga. Endast filer som ägs av workflowets ägare eller som delats med en av dennes team kan bifogas |

Ett tomt Ämne eller Brödtext förblir tomt. Varje textfält accepterar `$`-uttryck, och vart och ett kan lämnas till en [Agent-nod](./agent-node.md) när noden kopplas som ett verktyg.

## Installationsguide

1. Skapa en `outlook`-autentiseringsuppgift enligt beskrivningen i [installationen för Outlook Trigger](./outlook-trigger-node.md#setup-guide). För att skicka krävs den delegerade Microsoft Graph-behörigheten `Mail.Send` utöver `Mail.ReadWrite`, `User.Read` och `offline_access`.
2. Dra **Outlook-skicka** till canvas och välj autentiseringsuppgiften.
3. Lämna **Från** tomt för att skicka som kontot, eller ange en annan adress. Kontots egna adresser visas under fältet.
4. Fyll i **Till**, **Ämne** och **Brödtext** samt eventuellt **Kopia**, **Dold kopia** och **Bilagor**.

### Autentiseringsuppgifter anslutna före Outlook-skicka

En Outlook-autentiseringsuppgift som anslöts innan denna nod fanns beviljades endast `Mail.ReadWrite`, vilket inte kan skicka. Dess triggers fortsätter att fungera. För att skicka med den läggs `Mail.Send` till i appens API-behörigheter, varefter autentiseringsuppgiften öppnas under **Autentiseringsuppgifter** och **Anslut** klickas igen. Tills dess visar noden en påminnelse under autentiseringsuppgiften och en körning misslyckas innan något skickas.

### Exchange Server (lokal installation)

En `outlook`-autentiseringsuppgift som loggar in på en organisations egen Exchange Server skickar via Exchange Web Services och behåller en kopia i Skickade objekt. Ingen `Mail.Send`-behörighet eller återanslutning behövs; se [Exchange Server-inloggning](../reference/integrations.md#exchange-server-on-premises).

## Från-adress

Exchange avgör vem som får skicka som vilken adress. Att skicka från ett alias fungerar när organisationen tillåter det, och att skicka från en delad brevlåda kräver behörigheten **Skicka som** på den brevlådan. När Microsoft nekar Från-adressen misslyckas noden med Microsofts orsak.

## Exempel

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

## Anteckningar

- Stora bilagor (3 MB och mer) laddas upp i delar, så ett meddelande kan vara så stort som brevlådan tillåter (35 MB som standard i Microsoft 365).
- En körning med bilagor körs på huvudinstansen i ett kluster, där Drive-filer lagras. Utan bilagor kan den köras på vilken instans som helst.
- Använd [Skicka e-post](./send-email-node.md) för andra e-postleverantörer.

## Relaterat

- [Outlook Trigger](./outlook-trigger-node.md): starta en workflow vid ny e-post i Outlook
- [Gmail-skicka](./gmail-send-node.md): samma nod för Gmail
- [Skicka e-post](./send-email-node.md): skicka via valfri SMTP-server
- [Tredjepartsintegrationer](../reference/integrations.md#outlook-mail-oauth2): konfiguration av Outlook-autentiseringsuppgift
- [Delning av autentiseringsuppgifter](../reference/credentials-sharing.md#outlook-mailbox-access): vad delning av en Outlook-autentiseringsuppgift tillåter
