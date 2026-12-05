# IMAP Trigger

**IMAP Trigger**-noden afsøger en e-mail-indbakke med faste intervaller og starter et workflow for hver nyopdaget besked. Det er en trigger-node uden input, der er designet til automatisering af indgående e-mails såsom support-triagering, overvågning af delte postkasser og godkendelsesmailbokse.

## Oversigt

| Egenskab | Værdi |
|----------|-------|
| Inputs | 0 |
| Outputs | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametre

| Parameter | Type | Beskrivelse |
|-----------|------|-------------|
| `credentialId` | UUID | `imap`-legitimationsoplysninger indeholdende server, login, postkasse og SSL-indstillinger |
| `pollIntervalMinutes` | Integer | Interval i minutter mellem Heyms tjek for ny e-mail |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Gemmer hver vedhæftning i workflow-ejerens Heym Drive under kørslen. Slået fra som standard |

## Opsætningsvejledning

### 1. Opret `imap`-legitimationsoplysninger

1. Gå til **Indstillinger → Legitimationsoplysninger → Ny legitimationsoplysning**
2. Vælg typen **IMAP Email Inbox**
3. Indtast:
   - **IMAP Host** (f.eks. `imap.gmail.com`)
   - **IMAP Port** (`993` for SSL/TLS hos de fleste udbydere)
   - **Brugernavn / E-mail**
   - **Adgangskode / App-adgangskode**
   - Valgfrit **Mailbox** (standard: `INBOX`)
4. Lad **Use SSL / TLS** være aktiveret, medmindre mailserveren eksplicit kræver ikke-SSL IMAP
5. Gem legitimationsoplysningerne

### 2. Tilføj noden til workflowet

1. Træk **IMAP Trigger** ind på canvas
2. Vælg noden for at åbne egenskabspanel
3. Vælg de `imap`-legitimationsoplysninger, der skal bruges
4. Angiv **Poll Interval (Minutes)** med en heltalsværdi som `1`, `5` eller `15`
5. Slå **Download attachments to Drive** til, når en senere node har brug for de vedhæftede filer, ikke kun deres navne

## Trigger-semantik

- Første afsøgning etablerer en baseline for nuværende indhold i postkassen og **genafspiller ikke** ældre e-mails.
- Senere afsøgninger udløser én gang pr. besked, hvis IMAP UID er nyere end den gemte cursor.
- Hvis postkassens `UIDVALIDITY` ændres, nulstiller Heym cursoren og etablerer en ny baseline for at undgå duplikatbehandling.
- Hvis triggeren peger på en anden postkasse (legitimationsoplysning, vært, brugernavn eller mappe), oprettes en ny baseline, så eksisterende meddelelser i den postkasse ikke køres.
- Hver ny e-mail starter en separat workflow-kørsel med `trigger_source = "imap"`.

## Output-felter

Efter noden har udløst, kan downstream-noder tilgå:

| Udtryk | Beskrivelse |
|------------|-------------|
| `$nodeLabel.email` | Fuldt parset e-mail-payload |
| `$nodeLabel.email.subject` | Dekodet emne |
| `$nodeLabel.email.from` | Rå `From`-header |
| `$nodeLabel.email.fromAddresses` | Parset afsenderliste |
| `$nodeLabel.email.toAddresses` | Parset modtagerliste |
| `$nodeLabel.email.ccAddresses` | Parset CC-liste |
| `$nodeLabel.email.replyToAddresses` | Parset reply-to-liste |
| `$nodeLabel.email.text` | Ren tekst-body |
| `$nodeLabel.email.html` | HTML-body |
| `$nodeLabel.email.attachments` | Array med vedhæftningsmetadata (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekodet header-objekt |
| `$nodeLabel.email.uid` | IMAP UID til deduplicering eller logging |
| `$nodeLabel.attachments` | Ét element pr. vedhæftning, i e-mailens rækkefølge (se nedenfor) |
| `$nodeLabel.file_ids` | Drive-fil-ID'er for de gemte vedhæftninger; `[]` når indstillingen er slået fra |
| `$nodeLabel.triggered_at` | ISO-timestamp for workflow-kørslen |

## Vedhæftninger i Heym Drive

Med **Download attachments to Drive** slået til gemmes hver vedhæftning i workflow-ejerens [Drive](../tabs/drive-tab.md), med IMAP Trigger som kilde. Hvert element i `$nodeLabel.attachments` har:

| Felt | Beskrivelse |
|-------|-------------|
| `id` | Drive-fil-ID, eller `null` når filen ikke blev gemt |
| `filename` | Vedhæftningens filnavn |
| `content_type` | MIME-type, for eksempel `application/pdf` |
| `size_bytes` | Størrelse i bytes |
| `download_url` | Drive-downloadlink, eller `null` når filen ikke blev gemt |
| `skipped_reason` | `null` for en gemt fil, ellers `too_large`, `too_many` eller `unavailable` |

`$nodeLabel.file_ids` har samme form som Slack-nodens `file_ids`. Sæt dem i en [Agent](./agent-node.md)-brugermeddelelse, og agenten åbner filerne med filanalyse, eller send dem videre til en [Converter](./converter-node.md)- eller [Drive](./drive-node.md)-node.

Når indstillingen er slået fra, indeholder `$nodeLabel.attachments` de samme metadata som `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), så udtryk, der læser `attachments`, virker i begge tilstande. `email.attachments` ændres aldrig.

**Grænser:**

- En vedhæftning, der er større end Drives filstørrelsesgrænse, springes over med `too_large`; de øvrige gemmes stadig.
- Der gemmes højst 10 vedhæftninger pr. e-mail. Resten vises med `too_many`.
- Heym henter e-mailen igen, når kørslen starter. Hvis den er slettet eller flyttet, eller postkassen er genopbygget (`UIDVALIDITY` ændret), gemmes intet, og hvert element er `unavailable`. Kørslen fortsætter med e-mailens tekst.
- En lagerfejl, som en fuld disk, får trinnet til at fejle og efterlader ingen delvise filer.
- E-mailen forbliver ulæst: Heym åbner postkassen skrivebeskyttet.
- Disse kørsler bliver på [hovedinstansen](../reference/cluster.md), hvor Drive-filerne ligger.

## Eksempel på workflow

**Indgående supportmail → resumé → routing**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger**-label: `supportInbox`
- **LLM**-brugermeddelelse: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Fakturaindbakke → læs PDF'en → log den**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger**-etiket: `invoiceInbox`, **Download attachments to Drive** slået til
- **Agent**-brugermeddelelse: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** indsætter én række pr. faktura

## Bemærkninger

- Mange udbydere kræver en **app-adgangskode** til IMAP-adgang i stedet for adgangskoden til hovedkontoen.
- Vedhæftningernes indhold havner aldrig i workflowets input eller kørselshistorikken; kun metadata. Slå **Download attachments to Drive** til for at arbejde med selve filerne.
- Indlejrede billeder med et filnavn, som et signaturlogo, tæller som vedhæftninger.
- Brug [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) eller [DataTable](./datatable-node.md) nedstrøms til at dirigere eller logge nye e-mails.

## Relateret

- [Triggers](../reference/triggers.md) – Oversigt over alle workflow-indgangspunkter
- [Third-Party Integrations](../reference/integrations.md) – Opsætning af IMAP-legitimationsoplysninger
- [Credentials Tab](../tabs/credentials-tab.md) – Tilføj og håndter `imap`-legitimationsoplysninger
- [Send Email](./send-email-node.md) – Svar eller videresend indgående beskeder
