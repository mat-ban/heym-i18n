# IMAP-Trigger

Noden **IMAP-Trigger** pollar en e-postinkorg med ett fast intervall och startar en workflow en gång för varje nytt meddelande som upptäcks. Det är en trigger-nod utan indata som är utformad för automatisering av inkommande e-post, såsom supportärenden, övervakning av delade brevlådor och godkännandebrevlådor.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 0 |
| Utdata | 1 |
| Utdata | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|-----|-------------|
| `credentialId` | UUID | `imap`-autentiseringsuppgift som innehåller server, inloggning, brevlåda och SSL-inställningar |
| `pollIntervalMinutes` | Heltal | Hur ofta Heym kontrollerar brevlådan för ny e-post |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Sparar varje bilaga i workflow-ägarens Heym Drive under körningen. Av som standard |

## Installationsguide

### 1. Skapa en `imap`-autentiseringsuppgift

1. Gå till **Settings → Credentials → New Credential**
2. Välj typen **IMAP Email Inbox**
3. Ange:
   - **IMAP Host** (till exempel `imap.gmail.com`)
   - **IMAP Port** (`993` för SSL/TLS hos de flesta leverantörer)
   - **Username / Email**
   - **Password / App Password**
   - Valfri **Mailbox** (standard: `INBOX`)
4. Låt **Use SSL / TLS** vara aktiverat om inte e-postservern uttryckligen kräver IMAP utan SSL
5. Spara autentiseringsuppgiften

### 2. Lägg till noden i ett workflow

1. Dra **IMAP-Trigger** till canvas
2. Välj noden för att öppna panelen Egenskaper
3. Välj konfigurerad `imap`-autentiseringsuppgift
4. Ange **Poll Interval (Minutes)** med ett heltalsvärde såsom `1`, `5` eller `15`
5. Slå på **Download attachments to Drive** när en senare nod behöver de bifogade filerna, inte bara deras namn

## Trigger-semantik

- Den första pollningen upprättar en baslinje för brevlådans aktuella innehåll och spelar **inte** upp äldre e-post igen.
- Senare pollningar triggar en gång per meddelande vars IMAP UID är nyare än den sparade markören.
- Om brevlådans `UIDVALIDITY` ändras återställer Heym markören och upprättar en ny baslinje för att undvika dubbelbearbetning.
- Om triggern pekar på en annan brevlåda (autentiseringsuppgift, värd, användarnamn eller mapp) upprättas en ny baslinje så att befintliga meddelanden i den brevlådan inte körs.
- Varje nytt e-postmeddelande startar en separat workflow-körning med `trigger_source = "imap"`.

## Utdatafält

Efter att noden har triggat kan efterföljande noder komma åt:

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.email` | Fullständig parsad e-postpayload |
| `$nodeLabel.email.subject` | Avkodat ämne |
| `$nodeLabel.email.from` | Rå `From`-header |
| `$nodeLabel.email.fromAddresses` | Parsad avsändarlista |
| `$nodeLabel.email.toAddresses` | Parsad mottagarlista |
| `$nodeLabel.email.ccAddresses` | Parsad CC-lista |
| `$nodeLabel.email.replyToAddresses` | Parsad reply-to-lista |
| `$nodeLabel.email.text` | Brödtext i klartext |
| `$nodeLabel.email.html` | HTML-brödtext |
| `$nodeLabel.email.attachments` | Array med metadata för bilagor (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Avkodat header-objekt |
| `$nodeLabel.email.uid` | IMAP UID för deduplicering eller loggning |
| `$nodeLabel.attachments` | Ett objekt per bilaga, i e-postens ordning (se nedan) |
| `$nodeLabel.file_ids` | Drive-fil-ID:n för de sparade bilagorna; `[]` när växeln är av |
| `$nodeLabel.triggered_at` | ISO-tidsstämpel för workflow-körningen |

## Bilagor i Heym Drive

Med **Download attachments to Drive** på sparas varje bilaga i workflow-ägarens [Drive](../tabs/drive-tab.md), med IMAP Trigger som källa. Varje objekt i `$nodeLabel.attachments` har:

| Fält | Beskrivning |
|-------|-------------|
| `id` | Drive-fil-ID, eller `null` när filen inte sparades |
| `filename` | Bilagans filnamn |
| `content_type` | MIME-typ, till exempel `application/pdf` |
| `size_bytes` | Storlek i byte |
| `download_url` | Drive-nedladdningslänk, eller `null` när filen inte sparades |
| `skipped_reason` | `null` för en sparad fil, annars `too_large`, `too_many` eller `unavailable` |

`$nodeLabel.file_ids` har samma form som Slack-nodens `file_ids`. Lägg dem i ett [Agent](./agent-node.md)-användarmeddelande och agenten öppnar filerna med filanalys, eller skicka dem till en [Converter](./converter-node.md)- eller [Drive](./drive-node.md)-nod.

Med växeln av innehåller `$nodeLabel.attachments` samma metadata som `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), så uttryck som läser `attachments` fungerar i båda lägena. `email.attachments` ändras aldrig.

**Gränser:**

- En bilaga som är större än Drive-filens storleksgräns hoppas över med `too_large`; de övriga sparas ändå.
- Högst 10 bilagor per e-post sparas. Resten listas med `too_many`.
- Heym hämtar e-posten igen när körningen startar. Om den har raderats eller flyttats, eller brevlådan har byggts om (`UIDVALIDITY` ändrats), sparas ingenting och varje objekt är `unavailable`. Körningen fortsätter med e-postens text.
- Ett lagringsfel, till exempel en full disk, gör att steget misslyckas och lämnar inga partiella filer.
- E-posten förblir oläst: Heym öppnar brevlådan skrivskyddat.
- Dessa körningar stannar på [huvudinstansen](../reference/cluster.md), där Drive-filerna finns.

## Exempel på workflow

**Inkommande supportmejl → sammanfatta → dirigera**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP-Trigger**-etikett: `supportInbox`
- **LLM** användarmeddelande: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Fakturabrevlåda → läsa PDF:en → logga den**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger**-etikett: `invoiceInbox`, **Download attachments to Drive** på
- **Agent**-användarmeddelande: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** infogar en rad per faktura

## Anteckningar

- Många leverantörer kräver ett **applösenord** för IMAP-åtkomst i stället för lösenordet till huvudkontot.
- Bilagornas innehåll hamnar aldrig i workflowets indata eller körningshistoriken; bara metadata. Slå på **Download attachments to Drive** för att arbeta med själva filerna.
- Inline-bilder med ett filnamn, som en signaturlogotyp, räknas som bilagor.
- Använd [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) eller [DataTable](./datatable-node.md) nedströms för att dirigera eller logga ny e-post.

## Relaterat

- [Triggers](../reference/triggers.md) – Översikt över alla workflow-ingångspunkter
- [Third-Party Integrations](../reference/integrations.md) – Konfiguration av IMAP-autentiseringsuppgifter
- [Credentials Tab](../tabs/credentials-tab.md) – Lägg till och hantera `imap`-autentiseringsuppgifter
- [Send Email](./send-email-node.md) – Svara på eller vidarebefordra inkommande meddelanden
