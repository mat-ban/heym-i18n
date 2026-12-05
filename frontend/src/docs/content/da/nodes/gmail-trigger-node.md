# Gmail Trigger

**Gmail Trigger**-noden overvåger en Gmail- eller Google Workspace-postkasse via Gmail API og starter et workflow én gang for hver ny e-mail. Den gør alt, hvad [IMAP Trigger](./imap-trigger-node.md) gør, med samme `email`-output, og tilføjer det, som kun Gmail har: indbakkens faner (Primær, Kampagner og resten), etiketter, aliasser og en handling, som Heym udfører på e-mailen, efter at kørslen er startet, f.eks. at markere den som læst.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 0 |
| Outputs | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-legitimationsoplysninger (Google OAuth) |
| `pollIntervalMinutes` | Heltal | Hvor ofte Heym kontrollerer postkassen. Minimum og standard er `1` |
| `gmailMailbox` | Streng | Hvilken e-mail der starter en kørsel. Se [Postkasser](#mailboxes). Standard `inbox` |
| `gmailLabelId` | Streng | Gmails etiket-id, når `gmailMailbox` er `label`. `gmailLabelName` beholder sit visningsnavn |
| `gmailAliases` | Streng[] | Kun e-mails sendt eller leveret til en af disse adresser starter en kørsel. Tomt betyder enhver adresse |
| `gmailAfterAction` | Streng | Hvad Heym gør ved e-mailen, når kørslen er startet. Se [Efter kørslen starter](#after-the-run-starts). Standard `none` |
| `gmailDownloadAttachments` | Boolean | **Hent vedhæftninger til Drive**. Gemmer hver vedhæftning i workflow-ejerens Heym Drive under kørslen. Slået fra som standard |

Disse felter indeholder almindelige værdier, ikke udtryk: polleren læser dem, før der findes en kørsel.

## Opsætningsvejledning

### 1. Opret `gmail`-legitimationsoplysninger

1. Aktivér **Gmail API** i [Google Cloud Console](https://console.cloud.google.com).
2. Konfigurér OAuth-samtykkeskærmen, og opret en OAuth-klient af typen **Webapplikation**. Tilføj den Google-konto som testbruger, hvis appen er i testtilstand.
3. Registrér `https://your-heym-domain/api/credentials/gmail/oauth/callback` som en autoriseret omdirigerings-URI. Brug browserens Heym-origin med samme sti til lokal udvikling.
4. Åbn **Dashboard → Legitimationsoplysninger → Ny → Gmail (OAuth2)**, indtast et navn, Client ID og Client Secret, klik derefter på **Opret forbindelse**, og log på med den Gmail-konto, der skal overvåges.
5. Tillad Heym at læse, sende og organisere e-mail (`gmail.modify`). Legitimationsoplysningerne viser derefter den forbundne adresse.

Tokens krypteres i lageret og fornyes automatisk. `gmail.modify` lader Heym læse e-mail, ændre etiketter og flytte e-mail til Papirkurven og lader [Gmail-send](./gmail-send-node.md) sende fra kontoen. Det kan ikke slette e-mail permanent.

### 2. Tilføj noden til workflowet

1. Træk **Gmail Trigger** ind på canvas, og vælg de opsatte `gmail`-legitimationsoplysninger.
2. Vælg en **Postkasse**. Vælg for **En etiket…** en af kontoens etiketter på listen.
3. Angiv eventuelt adresser under **Kun e-mail sendt til**. Kontoens egne adresser (den primære og dens **Send mail som**-aliasser) vises som chips, der kan klikkes på.
4. Vælg, hvad der sker **Efter kørslen starter**, og slå **Hent vedhæftninger til Drive** til, når en senere node har brug for filerne.

## Postkasser

| `gmailMailbox` | Starter en kørsel for |
|----------------|------------------|
| `inbox` | Alle e-mails i indbakken, uanset fane |
| `primary` | Indbakkens e-mails i fanen **Primær**, altså ikke i Social, Kampagner, Opdateringer eller Forummer |
| `social`, `promotions`, `updates`, `forums` | Indbakkens e-mails i den fane |
| `important` | E-mails, som Gmail markerer som vigtige |
| `starred` | E-mails, der stjernemarkeres |
| `sent` | E-mails, som kontoen sender |
| `all` | Alle modtagne e-mails, inklusive arkiverede (f.eks. mail, som et Gmail-filter springer indbakken over for). Kontoens egne sendte e-mails udelades |
| `label` | E-mails med den valgte etiket |

En kørsel starter, når en e-mail ankommer til postkassen, og også når den senere flyttes eller mærkes ind i den: stjernemarkering af en e-mail starter en `starred`-kørsel, og et Gmail-filter, der anvender en etiket, starter en `label`-kørsel. En e-mail, der forlader postkassen og kommer tilbage, starter en ny kørsel, ligesom en meddelelse, der flyttes tilbage til en IMAP-mappe. Kladder, Spam og Papirkurv starter aldrig kørsler.

## Aliasser

Med adresser i **Kun e-mail sendt til** (`gmailAliases`) starter en e-mail kun en kørsel, når en af dem findes blandt dens `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- eller `X-Forwarded-To`-adresser. Matchningen ignorerer store og små bogstaver og ignorerer for `gmail.com`-adresser de punkter, som Gmail ignorerer, så `jane.doe@gmail.com` matcher `janedoe@gmail.com`.

Brug det til:

- et **Send mail som**-alias eller et Google Workspace-alias, f.eks. `sales@example.com`,
- en plusadresse som `me+invoices@gmail.com`. En plusadresse matcher kun sig selv: `me@gmail.com` matcher ikke mail sendt til `me+invoices@gmail.com`, og omvendt.

## Efter kørslen starter

| `gmailAfterAction` | Virkning i Gmail |
|--------------------|-----------------|
| `none` | Intet. E-mailen forbliver, som den er (standard) |
| `markRead` | Markerer e-mailen som læst |
| `archive` | Fjerner den fra indbakken |
| `markReadAndArchive` | Begge |
| `trash` | Flytter den til Papirkurven, hvor Gmail beholder den i 30 dage |

Heym anvender handlingen, når e-mailens kørsel er startet, uanset kørslens resultat, også når kørslen venter på menneskelig gennemgang eller kører på en anden [instans](../reference/cluster.md). Hvis kørslen slet ikke kunne startes, lades e-mailen være. En handling, som Gmail afviser, logges, og den næste e-mail kører stadig. Heym sletter aldrig mail permanent.

En trigger, hvis handling flytter e-mailen ud af postkassen (arkivering, Papirkurv), kan få en anden Gmail Trigger på samme postkasse til at overse den, hvis den poller senere. Giv sådanne workflows den samme trigger, eller brug `markRead` i stedet.

## Trigger-semantik

- Det første poll registrerer, hvor postkassen er, og afspiller **ikke** ældre e-mails.
- Hver ny e-mail starter en separat kørsel med `trigger_source = "gmail"`, højst én gang, også på installationer med flere workers og flere instanser.
- Et poll kører højst 50 e-mails; resten kører ved næste poll.
- Når legitimationsoplysningerne genoprettes til en anden Google-konto, eller Gmail ikke længere beholder postkassens historik fra det seneste poll (efter ca. en uge slået fra), registrerer triggeren, hvor postkassen er, igen uden at starte kørsler.
- Slå triggeren fra og til igen, og den starter fra postkassen, som den er da.

## Outputfelter

`email`-payloaden har de samme felter som [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), uden IMAP's `uid`, plus:

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.email.id` | Gmails meddelelses-id |
| `$nodeLabel.email.threadId` | Gmails tråd-id |
| `$nodeLabel.email.labelIds` | Meddelelsens Gmail-etiketter, f.eks. `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmails korte forhåndsvisning af brødteksten |
| `$nodeLabel.attachments` | Ét element pr. vedhæftning i e-mailens rækkefølge |
| `$nodeLabel.file_ids` | Drive-fil-id'er for de gemte vedhæftninger; `[]`, når kontakten er slået fra |
| `$nodeLabel.triggered_at` | ISO-tidsstempel for workflow-kørslen |

## Vedhæftninger i Heym Drive

**Hent vedhæftninger til Drive** fungerer som på [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): de samme felter for `attachments`-elementer og de samme `skipped_reason`-værdier, højst 10 vedhæftninger pr. e-mail, hver inden for Drive-filens størrelsesgrænse. Heym henter e-mailen igen via dens Gmail-id under kørslen, så en e-mail, der flyttes til Papirkurven af handlingen efter kørslen, stadig kan læses. Disse kørsler forbliver på [main-instansen](../reference/cluster.md), hvor Drive-filerne ligger.

## Eksempelworkflows

**Primær indbakke → opsummer → markér som læst**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** label `supportGmail`, Postkasse **Primær fane**, Efter kørslen starter **Markér som læst**
- **LLM** brugermeddelelse: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Fakturaetiket → læs PDF-filerne → arkivér**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** label `invoiceGmail`, Postkasse **En etiket…** `Invoices`, **Markér som læst og arkivér**
- **Agent** brugermeddelelse: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Bemærkninger

- Brug [IMAP Trigger](./imap-trigger-node.md) til andre e-mailudbydere end Gmail.
- Vedhæftningers indhold ender aldrig i workflowets input eller kørselshistorik; kun metadata gør.
- Et workflow, der overvåger `sent` og også sender e-mail via samme konto, starter sig selv igen. Filtrér på modtageren eller emnet først.

## Relateret

- [Triggers](../reference/triggers.md): alle workflowets indgangspunkter
- [Tredjepartsintegrationer](../reference/integrations.md#gmail-oauth2): opsætning af Gmail-legitimationsoplysninger
- [Deling af legitimationsoplysninger](../reference/credentials-sharing.md#gmail-mailbox-access): hvad deling af Gmail-legitimationsoplysninger tillader
- [Gmail-send](./gmail-send-node.md): svar fra den samme Gmail-konto
- [Send Email](./send-email-node.md): svar på eller videresend indgående e-mail via SMTP
