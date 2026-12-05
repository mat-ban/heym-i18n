# Outlook-send

**Outlook-send**-noden sender en e-mail fra en Outlook.com- eller Microsoft 365-postkasse (arbejde eller skole) via Microsoft Graph. Den har alle felter fra [Send Email](./send-email-node.md)-noden (Til, Cc, Bcc, Emne, Brødtekst og Drive-vedhæftninger) og bruger de samme `outlook`-legitimationsoplysninger som [Outlook Trigger](./outlook-trigger-node.md). Microsoft udfaser adgangskodebaseret SMTP-login, så dette er måden at sende fra en Microsoft-postkasse. Den sendte e-mail vises i postkassens **Sendte elementer**.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-legitimationsoplysninger (Microsoft OAuth) |
| `fromAddress` | expression | Valgfrit. En anden adresse at sende fra: et alias for kontoen eller en delt postkasse, som den må sende som. Tomt felt sender som den konto, der er logget på |
| `to` | expression | Modtager(e). Adskilt med komma ved flere; et citeret navn som `"Doe, John" <john@example.com>` tæller som én |
| `cc` | expression | Modtager(e) i kopi |
| `bcc` | expression | Modtager(e) i blindkopi. Skjult for andre modtagere |
| `subject` | expression | E-mail-emne |
| `emailBody` | expression | E-mailens brødtekst. En brødtekst med HTML-tags som `<p>`, `<div>`, `<table>` eller `<br>` sendes som HTML, alt andet som tekst |
| `attachments` | expression | Kommaseparerede [Drive](./drive-node.md)-fil-ID'er, der skal vedhæftes. Kun filer, der ejes af workflow-ejeren eller er delt med et af dennes teams, kan vedhæftes |

Et tomt Emne eller Brødtekst forbliver tomt. Hvert tekstfelt accepterer `$`-udtryk, og hvert af dem kan overlades til en [Agent](./agent-node.md), når noden er tilknyttet som værktøj.

## Opsætningsvejledning

1. Opret `outlook`-legitimationsoplysninger som beskrevet i [opsætningen til Outlook Trigger](./outlook-trigger-node.md#setup-guide). Afsendelse kræver den delegerede Microsoft Graph-tilladelse `Mail.Send` ud over `Mail.ReadWrite`, `User.Read` og `offline_access`.
2. Træk **Outlook-send** ind på canvas, og vælg legitimationsoplysningerne.
3. Lad **Fra** være tomt for at sende som kontoen, eller angiv en anden adresse. Kontoens egne adresser vises under feltet.
4. Udfyld **Til**, **Emne** og **Brødtekst** samt valgfrit **Cc**, **Bcc** og **Vedhæftninger**.

### Legitimationsoplysninger oprettet før Outlook-send

Outlook-legitimationsoplysninger, der blev oprettet, før denne node fandtes, fik kun `Mail.ReadWrite`, som ikke kan sende. Deres triggers fungerer fortsat. For at sende med dem tilføjes `Mail.Send` til appens API-tilladelser, hvorefter legitimationsoplysningerne åbnes under **Legitimationsoplysninger**, og der klikkes på **Opret forbindelse** igen. Indtil da viser noden en påmindelse under legitimationsoplysningerne, og en kørsel fejler, før der sendes.

### Exchange Server (on-premises)

`outlook`-legitimationsoplysninger, der logger på en organisations egen Exchange Server, sender via Exchange Web Services og beholder en kopi i Sendte elementer. Der er ingen `Mail.Send`-tilladelse eller genoprettelse af forbindelsen involveret; se [Exchange Server-logon](../reference/integrations.md#exchange-server-on-premises).

## Fra-adresse

Exchange afgør, hvem der må sende som hvilken adresse. Afsendelse fra et alias virker, når organisationen tillader det, og afsendelse fra en delt postkasse kræver tilladelsen **Send som** på den postkasse. Når Microsoft afviser Fra-adressen, fejler noden med Microsofts årsag.

## Eksempel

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

## Bemærkninger

- Store vedhæftninger (3 MB og mere) uploades i dele, så en meddelelse kan være så stor, som postkassen tillader (35 MB som standard i Microsoft 365).
- En kørsel med vedhæftninger kører på main-instansen af et cluster, hvor Drive-filer opbevares. Uden vedhæftninger kan den køre på enhver instans.
- Brug [Send Email](./send-email-node.md) til andre e-mailudbydere.

## Relateret

- [Outlook Trigger](./outlook-trigger-node.md): start et workflow ved ny Outlook-e-mail
- [Gmail-send](./gmail-send-node.md): den samme node til Gmail
- [Send Email](./send-email-node.md): send via enhver SMTP-server
- [Tredjepartsintegrationer](../reference/integrations.md#outlook-mail-oauth2): opsætning af Outlook-legitimationsoplysninger
- [Deling af legitimationsoplysninger](../reference/credentials-sharing.md#outlook-mailbox-access): hvad deling af Outlook-legitimationsoplysninger tillader
