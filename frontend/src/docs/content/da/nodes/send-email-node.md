# Send Email

**Send Email**-noden sender e-mails via SMTP. Den kan anvendes til notifikationer, advarsler og transaktions-e-mails. For at sende fra en Gmail-konto eller en Outlook- eller Microsoft 365-postkasse uden en SMTP-adgangskode skal du bruge [Gmail Send](./gmail-send-node.md) eller [Outlook Send](./outlook-send-node.md): de har de samme felter.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | SMTP-legitimationsoplysninger fra [Legitimationsoplysninger](../tabs/credentials-tab.md) |
| `to` | expression | Modtager(e). Adskilt med komma for flere modtagere. |
| `cc` | expression | Modtager(e) i kopi. Adskilt med komma for flere modtagere. |
| `bcc` | expression | Modtager(e) i blindkopi. Adskilt med komma for flere modtagere. Skjult for andre modtagere. |
| `subject` | expression | E-mail-emne |
| `emailBody` | expression | E-mail-indhold |
| `attachments` | expression | Adskilt med komma [Drive](./drive-node.md) fil-ID'er til vedhæftning. Kun filer ejet af workflow-ejeren eller delt med et af deres teams kan vedhæftes. |

## Vedhæftninger

For at vedhæfte filer fra [Drive](./drive-node.md) skal en eller flere Drive-fil-ID'er angives i feltet `attachments`. 
Brug et `$`-udtryk til at referere til en upstream Drive-nodes `id`-output (f.eks. `$drive.id`), 
eller angiv statiske ID'er adskilt med komma. Hvert ID løses i workflow-ejerens scope; et ugyldigt eller 
utilgængeligt ID medfører fejl i noden i stedet for at sende en delvis e-mail.

## Opsætning

Tilføj SMTP-legitimationsoplysninger med server, port, e-mail og adgangskode. Den synlige afsender er legitimationsoplysningens valgfrie felt **From**; et tomt From-felt sender som brugernavnet. Almindelige SMTP-servere:

- Gmail: `smtp.gmail.com`, port 587 (App-adgangskode påkrævet). [Gmail Send](./gmail-send-node.md) kræver ingen.
- Outlook: `smtp.office365.com`, port 587. [Outlook Send](./outlook-send-node.md) logger ind med OAuth i stedet.

## Eksempel

```json
{
  "type": "sendEmail",
  "data": {
    "label": "notifyUser",
    "credentialId": "smtp-credential-uuid",
    "to": "$userInput.body.email",
    "cc": "manager@example.com",
    "bcc": "audit@example.com",
    "subject": "Your request has been processed",
    "emailBody": "Hello,\n\nYour request for $userInput.body.text has been completed.",
    "attachments": "$drive.id"
  }
}
```

Værdien `attachments` i ovenstående eksempel refererer til en upstream [Drive](./drive-node.md)-node med label `drive`,
hvorved den producerede fil vedhæftes.

## Relateret

- [Nodetyper](../reference/node-types.md) – Oversigt over alle nodetyper
- [Gmail Send](./gmail-send-node.md) – Send fra en Gmail-konto
- [Outlook Send](./outlook-send-node.md) – Send fra en Outlook- eller Microsoft 365-postkasse
- [Fejlhåndtering](./error-handler-node.md) – Send e-mail ved fejl
- [Legitimationsoplysninger-fanen](../tabs/credentials-tab.md) – Tilføj SMTP-legitimationsoplysninger
- [Tredjepartsintegrationer](../reference/integrations.md#smtp-email) – Opsætning af SMTP-udbydere (Gmail, Outlook, Mailgun, SendGrid)
