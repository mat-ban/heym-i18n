# Outlook Trigger

**Outlook Trigger**-noden overvåger en Outlook.com- eller Microsoft 365-postkasse (arbejde eller skole) via Microsoft Graph og starter et workflow én gang for hver ny e-mail. Den gør alt, hvad [IMAP Trigger](./imap-trigger-node.md) gør, med samme `email`-output, og tilføjer det, som Outlook har: den fokuserede indbakke og Andet, e-mailmapper, markerede e-mails, aliasser og en handling, som Heym udfører på e-mailen, efter at kørslen er startet, f.eks. at markere den som læst.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 0 |
| Outputs | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-legitimationsoplysninger (Microsoft OAuth) |
| `pollIntervalMinutes` | Heltal | Hvor ofte Heym kontrollerer postkassen. Minimum og standard er `1` |
| `outlookMailbox` | Streng | Hvilken e-mail der starter en kørsel. Se [Postkasser](#mailboxes). Standard `inbox` |
| `outlookFolderId` | Streng | E-mailmappens id, når `outlookMailbox` er `folder`. `outlookFolderName` beholder sin sti, f.eks. `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Kun markerede e-mails**. Kun markerede e-mails i postkassen starter en kørsel. Se [Markerede e-mails](#flagged-email). Slået fra som standard |
| `outlookAliases` | Streng[] | Kun e-mails sendt eller leveret til en af disse adresser starter en kørsel. Tomt betyder enhver adresse |
| `outlookAfterAction` | Streng | Hvad Heym gør ved e-mailen, når kørslen er startet. Se [Efter kørslen starter](#after-the-run-starts). Standard `none` |
| `outlookDownloadAttachments` | Boolean | **Hent vedhæftninger til Drive**. Gemmer hver vedhæftning i workflow-ejerens Heym Drive under kørslen. Slået fra som standard |

Disse felter indeholder almindelige værdier, ikke udtryk: polleren læser dem, før der findes en kørsel.

## Opsætningsvejledning

### 1. Opret `outlook`-legitimationsoplysninger

1. Åbn **App-registreringer → Ny registrering** i [Microsoft Entra-administrationscenter](https://entra.microsoft.com). Vælg under **Understøttede kontotyper** de konti, der skal kunne oprette forbindelse: enhver organisation plus personlige Microsoft-konti eller kun den egne organisation.
2. Tilføj en **Web**-omdirigerings-URI: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Brug browserens Heym-origin med samme sti til lokal udvikling.
3. Tilføj under **API-tilladelser** de delegerede Microsoft Graph-tilladelser `Mail.ReadWrite`, `Mail.Send`, `User.Read` og `offline_access`. Hvis organisationen ikke tillader, at brugere giver samtykke til apps, klikker en administrator på **Giv administratorsamtykke**.
4. Opret under **Certifikater og hemmeligheder** en klienthemmelighed, og kopiér dens **Værdi**.
5. Åbn **Dashboard → Legitimationsoplysninger → Ny → Outlook Mail (OAuth2)**, indtast et navn, **Applikations-id (klient)**, klienthemmeligheden og **Lejer**, klik derefter på **Opret forbindelse**, og log på med den postkasse, der skal overvåges.

| Lejer | Hvem kan oprette forbindelse |
|--------|-----------------|
| `common` (standard) | Arbejds-, skole- og personlige Microsoft-konti |
| `organizations` | Enhver arbejds- eller skolekonto |
| `consumers` | Kun Outlook.com-, Hotmail- og Live-konti |
| Et lejer-id eller domæne, f.eks. `contoso.com` | Konti i den ene organisation |

Tokens krypteres i lageret og fornyes automatisk. `Mail.ReadWrite` lader Heym læse e-mail, markere den som læst og flytte den mellem mapper, og `Mail.Send` lader [Outlook-send](./outlook-send-node.md) sende fra postkassen. Heym sletter aldrig mail permanent. Legitimationsoplysningerne viser den forbundne adresse, når forbindelsen er oprettet.

### 2. Tilføj noden til workflowet

1. Træk **Outlook Trigger** ind på canvas, og vælg de opsatte `outlook`-legitimationsoplysninger.
2. Vælg en **Postkasse**. Vælg for **En mappe…** en af kontoens mapper på listen; indlejrede mapper viser deres sti.
3. Slå **Kun markerede e-mails** til for kun at starte kørsler for e-mails, der markeres.
4. Angiv eventuelt adresser under **Kun e-mail sendt til**. Kontoens egne adresser (den primære og dens aliasser) vises som chips, der kan klikkes på.
5. Vælg, hvad der sker **Efter kørslen starter**, og slå **Hent vedhæftninger til Drive** til, når en senere node har brug for filerne.

### Exchange Server (on-premises)

Til en organisation, der kører sin egen Exchange Server i stedet for Microsoft 365, vælges **Log på med → Exchange Server (on-premises)** i `outlook`-legitimationsoplysningerne, og e-mailadressen og Windows-adgangskoden angives; brugernavnet (tomt logger på med e-mailadressen) og serveren er valgfrie. Heym læser postkassen via Exchange Web Services; se [Exchange Server-logon](../reference/integrations.md#exchange-server-on-premises). Alle postkasser virker undtagen **Fokuseret** og **Andet**, som Exchange Server ikke har. Hvis Exchange afviser adgangskoden, stopper triggeren med at polle, indtil legitimationsoplysningerne opdateres.

## Postkasser

| `outlookMailbox` | Starter en kørsel for |
|------------------|------------------|
| `inbox` | Alle e-mails, der modtages i indbakken |
| `focused` | Indbakkens e-mails i **Fokuseret** |
| `other` | Indbakkens e-mails i **Andet** |
| `important` | E-mails markeret med høj prioritet i enhver mappe, der modtager mail |
| `sent` | E-mails, som kontoen sender (Sendte elementer) |
| `all` | Alle modtagne e-mails, inklusive arkiverede og journalførte. Sendte elementer, Kladder, Slettede elementer, Spam og Udbakke udelades |
| `folder` | E-mails i den valgte mappe, f.eks. en mappe, som en Outlook-regel placerer mail i |

En kørsel starter, når en e-mail modtages i postkassen. Mail, som en Outlook-regel arkiverer i en mappe, tæller for den mappe. Flytning af ældre e-mails til en mappe manuelt starter ikke en kørsel; brug **Kun markerede e-mails**, når ældre e-mails selv skal vælges.

## Markerede e-mails

Med **Kun markerede e-mails** (`outlookFlaggedOnly`) slået til starter kun markerede e-mails i den valgte postkasse en kørsel:

- Markering af en e-mail starter dens kørsel ved næste poll, uanset hvor gammel e-mailen er.
- En e-mail, der ankommer allerede markeret (f.eks. via en regel), starter også en kørsel.
- E-mails, der blev markeret, før triggeren blev slået til, starter ikke kørsler.
- Fjernelse af markeringen og ny markering af en e-mail starter en ny kørsel. Afslutning af en markering tæller som fjernelse af markeringen.

Det kombineres med enhver postkasse: **Indbakke** plus **Kun markerede e-mails** reagerer på markeringer i indbakken, **Alle mails** på markeringer overalt. Triggeren følger op til 1.000 markerede e-mails pr. postkasse.

## Aliasser

Med adresser i **Kun e-mail sendt til** (`outlookAliases`) starter en e-mail kun en kørsel, når en af dem findes blandt dens `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- eller `X-Forwarded-To`-adresser. Matchningen ignorerer store og små bogstaver.

Brug det til:

- et Microsoft 365-alias (en ekstra adresse til postkassen), f.eks. `sales@contoso.com`,
- en plusadresse som `me+invoices@contoso.com`. En plusadresse matcher kun sig selv.

## Efter kørslen starter

| `outlookAfterAction` | Virkning i Outlook |
|----------------------|-------------------|
| `none` | Intet. E-mailen forbliver, som den er (standard) |
| `markRead` | Markerer e-mailen som læst |
| `archive` | Flytter den til mappen Arkiv |
| `markReadAndArchive` | Begge |
| `delete` | Flytter den til Slettede elementer, hvor den kan gendannes |

Heym anvender handlingen, når e-mailens kørsel er startet, uanset kørslens resultat, også når kørslen venter på menneskelig gennemgang eller kører på en anden [instans](../reference/cluster.md). Hvis kørslen slet ikke kunne startes, lades e-mailen være. En handling, som Outlook afviser (f.eks. **Arkiv** på en postkasse uden mappen Arkiv), logges, og den næste e-mail kører stadig. Heym sletter aldrig mail permanent.

## Trigger-semantik

- Det første poll registrerer, hvor postkassen er, og afspiller **ikke** ældre e-mails.
- Hver ny e-mail starter en separat kørsel med `trigger_source = "outlook"`, højst én gang, også på installationer med flere workers og flere instanser.
- E-mails, der dukker op i postkassen op til 10 minutter efter modtagelsen, starter stadig deres kørsel.
- Et poll kører højst 50 e-mails; resten kører ved næste poll.
- Ændring af konto, postkasse, mappe eller **Kun markerede e-mails** registrerer, hvor postkassen er, igen uden at starte kørsler.
- Slå triggeren fra og til igen, og den starter fra postkassen, som den er da.

## Outputfelter

`email`-payloaden har de samme felter som [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), uden IMAP's `uid`, plus:

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook-meddelelsens id (forbliver det samme, når e-mailen flyttes mellem mapper) |
| `$nodeLabel.email.conversationId` | Outlook-konversations-id |
| `$nodeLabel.email.folderId` | Id for den mappe, e-mailen ligger i |
| `$nodeLabel.email.categories` | E-mailens Outlook-kategorier, f.eks. `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` eller `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` eller `other` |
| `$nodeLabel.email.flagged` | Om e-mailen er markeret |
| `$nodeLabel.email.isRead` | Om e-mailen var læst, da polleren så den |
| `$nodeLabel.email.webLink` | Link, der åbner e-mailen i Outlook på nettet |
| `$nodeLabel.email.snippet` | Outlooks korte forhåndsvisning af brødteksten |
| `$nodeLabel.attachments` | Ét element pr. vedhæftning i e-mailens rækkefølge |
| `$nodeLabel.file_ids` | Drive-fil-id'er for de gemte vedhæftninger; `[]`, når kontakten er slået fra |
| `$nodeLabel.triggered_at` | ISO-tidsstempel for workflow-kørslen |

## Vedhæftninger i Heym Drive

**Hent vedhæftninger til Drive** fungerer som på [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): de samme felter for `attachments`-elementer og de samme `skipped_reason`-værdier, højst 10 vedhæftninger pr. e-mail, hver inden for Drive-filens størrelsesgrænse. Heym henter e-mailen igen via dens Outlook-id under kørslen, så en e-mail, der flyttes til Arkiv eller Slettede elementer af handlingen efter kørslen, stadig kan læses. Disse kørsler forbliver på [main-instansen](../reference/cluster.md), hvor Drive-filerne ligger.

## Eksempelworkflows

**Fokuseret indbakke → opsummer → markér som læst**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** label `supportOutlook`, Postkasse **Fokuseret indbakke**, Efter kørslen starter **Markér som læst**
- **LLM** brugermeddelelse: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Markér en e-mail → opret en opfølgningsopgave**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** label `flaggedOutlook`, Postkasse **Indbakke**, **Kun markerede e-mails** slået til
- **Agent** brugermeddelelse: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Fakturamappe → læs PDF-filerne → arkivér**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** label `invoiceOutlook`, Postkasse **En mappe…** `Inbox / Invoices`, **Markér som læst og flyt til Arkiv**
- **Agent** brugermeddelelse: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Bemærkninger

- Brug [Gmail Trigger](./gmail-trigger-node.md) til Gmail og [IMAP Trigger](./imap-trigger-node.md) til andre e-mailudbydere. Microsoft 365 accepterer ikke længere adgangskoder over IMAP, så foretræk denne node til Outlook-postkasser.
- Triggeren læser den påloggede brugers egen postkasse.
- Vedhæftningers indhold ender aldrig i workflowets input eller kørselshistorik; kun metadata gør.
- Et workflow, der overvåger `sent` og også sender e-mail via samme konto, starter sig selv igen. Filtrér på modtageren eller emnet først.

## Relateret

- [Triggers](../reference/triggers.md): alle workflowets indgangspunkter
- [Tredjepartsintegrationer](../reference/integrations.md#outlook-mail-oauth2): opsætning af Outlook-legitimationsoplysninger
- [Deling af legitimationsoplysninger](../reference/credentials-sharing.md#outlook-mailbox-access): hvad deling af Outlook-legitimationsoplysninger tillader
- [Outlook-send](./outlook-send-node.md): svar fra den samme Outlook-postkasse
- [Send Email](./send-email-node.md): svar på eller videresend indgående e-mail via SMTP
