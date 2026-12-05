# Gmail-send

**Gmail-send**-noden sender en e-mail fra en Gmail- eller Google Workspace-konto via Gmail API med de samme `gmail`-legitimationsoplysninger som [Gmail Trigger](./gmail-trigger-node.md). Den har alle felter fra [Send Email](./send-email-node.md)-noden (Til, Cc, Bcc, Emne, Brødtekst og Drive-vedhæftninger), og der er ingen App Password eller SMTP-server at opsætte. Den sendte e-mail vises i kontoens **Sendt**.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 1 |
| Outputs | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-legitimationsoplysninger (Google OAuth) |
| `fromAddress` | expression | Valgfrit. En af kontoens **Send mail som**-adresser. Tomt felt sender som kontoen med det navn, Gmail viser for den |
| `to` | expression | Modtager(e). Adskilt med komma ved flere; et citeret navn som `"Doe, John" <john@example.com>` tæller som én |
| `cc` | expression | Modtager(e) i kopi |
| `bcc` | expression | Modtager(e) i blindkopi. Skjult for andre modtagere |
| `subject` | expression | E-mail-emne |
| `emailBody` | expression | E-mailens brødtekst. En brødtekst med HTML-tags som `<p>`, `<div>`, `<table>` eller `<br>` sendes som HTML med et klartekst-alternativ |
| `attachments` | expression | Kommaseparerede [Drive](./drive-node.md)-fil-ID'er, der skal vedhæftes. Kun filer, der ejes af workflow-ejeren eller er delt med et af dennes teams, kan vedhæftes |

Et tomt Emne eller Brødtekst forbliver tomt. Hvert tekstfelt accepterer `$`-udtryk, og hvert af dem kan overlades til en [Agent](./agent-node.md), når noden er tilknyttet som værktøj.

## Opsætningsvejledning

1. Opret `gmail`-legitimationsoplysninger som beskrevet i [opsætningen til Gmail Trigger](./gmail-trigger-node.md#setup-guide). De samme legitimationsoplysninger læser og sender e-mail: `gmail.modify` dækker begge, så legitimationsoplysninger, der allerede kører en Gmail Trigger, kan sende uden at genoprette forbindelsen.
2. Træk **Gmail-send** ind på canvas, og vælg legitimationsoplysningerne.
3. Lad **Fra** være tomt for at sende som kontoen, eller klik på en af kontoens adresser, der vises under feltet. Listen indeholder den primære adresse og de **Send mail som**-aliasser, der er oprettet i Gmails indstillinger.
4. Udfyld **Til**, **Emne** og **Brødtekst** samt valgfrit **Cc**, **Bcc** og **Vedhæftninger**.

## Fra-adresse

Gmail sender kun som en adresse, som kontoen ejer: dens primære adresse eller et bekræftet **Send mail som**-alias. Når **Fra** angiver en anden adresse, fejler noden med en tydelig fejl, før noget sendes, i stedet for at Gmail i det stille sender fra den primære adresse.

## Eksempel

Besvar en e-mail, som en Gmail Trigger med labelen `supportGmail` startede kørslen med:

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

## Bemærkninger

- Gmail accepterer meddelelser op til 35 MB inklusive vedhæftninger.
- `message_id` og `thread_id` er Gmails id'er for den sendte e-mail til en senere node, der skal markere eller slå den op.
- En kørsel med vedhæftninger kører på main-instansen af et cluster, hvor Drive-filer opbevares. Uden vedhæftninger kan den køre på enhver instans.
- Brug [Send Email](./send-email-node.md) til andre e-mailudbydere.

## Relateret

- [Gmail Trigger](./gmail-trigger-node.md): start et workflow ved ny Gmail-e-mail
- [Outlook-send](./outlook-send-node.md): den samme node til Outlook og Microsoft 365
- [Send Email](./send-email-node.md): send via enhver SMTP-server
- [Tredjepartsintegrationer](../reference/integrations.md#gmail-oauth2): opsætning af Gmail-legitimationsoplysninger
- [Deling af legitimationsoplysninger](../reference/credentials-sharing.md#gmail-mailbox-access): hvad deling af Gmail-legitimationsoplysninger tillader
