# IMAP Trigger

De **IMAP Trigger**-node pollt een e-mailinbox met een vast interval en start een workflow telkens wanneer een nieuw bericht wordt gedetecteerd. Het is een trigger-node zonder invoer, ontworpen voor inkomende e-mailautomatisering, zoals supporttriage, monitoring van gedeelde mailboxen en goedkeuringsmailboxen.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 0 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | `imap`-referentie met server-, login-, mailbox- en SSL-instellingen |
| `pollIntervalMinutes` | Integer | Hoe vaak Heym de mailbox controleert op nieuwe e-mail |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Slaat elke bijlage tijdens de run op in de Heym Drive van de workflow-eigenaar. Standaard uit |

## Installatiehandleiding

### 1. Een `imap`-referentie aanmaken

1. Ga naar **Settings → Credentials → New Credential**
2. Selecteer type **IMAP Email Inbox**
3. Voer in:
   - **IMAP Host** (bijvoorbeeld `imap.gmail.com`)
   - **IMAP Port** (`993` voor SSL/TLS bij de meeste providers)
   - **Username / Email**
   - **Password / App Password**
   - Optioneel **Mailbox** (standaard: `INBOX`)
4. Laat **Use SSL / TLS** ingeschakeld, tenzij uw mailserver expliciet niet-SSL IMAP vereist
5. Sla de referentie op

### 2. De node toevoegen aan uw workflow

1. Sleep **IMAP Trigger** naar het canvas
2. Selecteer de node om het eigenschappenpaneel te openen
3. Kies uw `imap`-referentie
4. Stel **Poll Interval (Minutes)** in met een geheel getal, zoals `1`, `5` of `15`
5. Zet **Download attachments to Drive** aan wanneer een latere node de bijgevoegde bestanden nodig heeft, niet alleen hun namen

## Trigger-semantiek

- De eerste poll stelt een basislijn vast van de huidige mailboxinhoud en speelt oudere e-mail **niet** opnieuw af.
- Latere polls triggeren één keer per bericht waarvan de IMAP UID nieuwer is dan de opgeslagen cursor.
- Als de `UIDVALIDITY` van de mailbox verandert, stelt Heym de cursor opnieuw in en wordt opnieuw een basislijn vastgesteld om dubbele verwerking te voorkomen.
- Als u de trigger op een ander postvak richt (referentie, host, gebruikersnaam of map), wordt een nieuwe basislijn vastgesteld, zodat bestaande berichten in dat postvak niet worden uitgevoerd.
- Elke nieuwe e-mail start een afzonderlijke workflow-uitvoering met `trigger_source = "imap"`.

## Uitvoervelden

Nadat de node is getriggerd, kunnen downstream-nodes het volgende benaderen:

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.email` | Volledige geparseerde e-mailpayload |
| `$nodeLabel.email.subject` | Gedecodeerd onderwerp |
| `$nodeLabel.email.from` | Ruwe `From`-header |
| `$nodeLabel.email.fromAddresses` | Geparseerde afzenderlijst |
| `$nodeLabel.email.toAddresses` | Geparseerde ontvangerslijst |
| `$nodeLabel.email.ccAddresses` | Geparseerde CC-lijst |
| `$nodeLabel.email.replyToAddresses` | Geparseerde reply-to-lijst |
| `$nodeLabel.email.text` | Platte tekst-body |
| `$nodeLabel.email.html` | HTML-body |
| `$nodeLabel.email.attachments` | Array met metadata van bijlagen (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Gedecodeerd header-object |
| `$nodeLabel.email.uid` | IMAP UID voor deduplicatie of logging |
| `$nodeLabel.attachments` | Eén item per bijlage, in de volgorde van de e-mail (zie hieronder) |
| `$nodeLabel.file_ids` | Drive-bestands-ID's van de opgeslagen bijlagen; `[]` wanneer de optie uit staat |
| `$nodeLabel.triggered_at` | ISO-tijdstempel voor de workflow-uitvoering |

## Bijlagen in Heym Drive

Met **Download attachments to Drive** aan wordt elke bijlage opgeslagen in de [Drive](../tabs/drive-tab.md) van de workflow-eigenaar, met de IMAP Trigger als bron. Elk item in `$nodeLabel.attachments` heeft:

| Veld | Beschrijving |
|-------|-------------|
| `id` | Drive-bestands-ID, of `null` wanneer het bestand niet is opgeslagen |
| `filename` | Bestandsnaam van de bijlage |
| `content_type` | MIME-type, bijvoorbeeld `application/pdf` |
| `size_bytes` | Grootte in bytes |
| `download_url` | Drive-downloadlink, of `null` wanneer het bestand niet is opgeslagen |
| `skipped_reason` | `null` voor een opgeslagen bestand, anders `too_large`, `too_many` of `unavailable` |

`$nodeLabel.file_ids` heeft dezelfde vorm als de `file_ids` van de Slack-node. Zet het in een [Agent](./agent-node.md)-gebruikersbericht en de agent opent de bestanden met bestandsanalyse, of geef het door aan een [Converter](./converter-node.md)- of [Drive](./drive-node.md)-node.

Met de optie uit bevat `$nodeLabel.attachments` dezelfde metadata als `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), zodat expressies die `attachments` lezen in beide modi werken. `email.attachments` verandert nooit.

**Limieten:**

- Een bijlage groter dan de bestandsgroottelimiet van Drive wordt overgeslagen met `too_large`; de andere worden alsnog opgeslagen.
- Per e-mail worden maximaal 10 bijlagen opgeslagen. De rest wordt vermeld met `too_many`.
- Heym haalt de e-mail opnieuw op wanneer de run start. Is hij verwijderd of verplaatst, of is het postvak opnieuw opgebouwd (`UIDVALIDITY` gewijzigd), dan wordt niets opgeslagen en is elk item `unavailable`. De run gaat verder met de e-mailtekst.
- Een opslagfout, zoals een volle schijf, laat de stap mislukken en laat geen gedeeltelijke bestanden achter.
- De e-mail blijft ongelezen: Heym opent het postvak alleen-lezen.
- Deze runs blijven op de [hoofdinstantie](../reference/cluster.md), waar de Drive-bestanden staan.

## Voorbeeldworkflow

**Inkomende support-e-mail → samenvatten → routeren**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger**-label: `supportInbox`
- **LLM**-gebruikersbericht: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Facturenpostvak → de PDF lezen → vastleggen**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger**-label: `invoiceInbox`, **Download attachments to Drive** aan
- **Agent**-gebruikersbericht: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** voegt één rij per factuur in

## Opmerkingen

- Veel providers vereisen een **app-wachtwoord** voor IMAP-toegang in plaats van het wachtwoord van je hoofdaccount.
- De inhoud van bijlagen komt nooit in de workflow-invoer of uitvoeringsgeschiedenis; alleen metadata. Zet **Download attachments to Drive** aan om met de bestanden zelf te werken.
- Inline-afbeeldingen met een bestandsnaam, zoals een handtekeninglogo, tellen als bijlagen.
- Gebruik [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) of [DataTable](./datatable-node.md) stroomafwaarts om nieuwe e-mail te routeren of vast te leggen.

## Gerelateerd

- [Triggers](../reference/triggers.md) – Overzicht van alle workflow-entrypoints
- [Third-Party Integrations](../reference/integrations.md) – IMAP-referentie instellen
- [Credentials Tab](../tabs/credentials-tab.md) – `imap`-referenties toevoegen en beheren
- [Send Email](./send-email-node.md) – Antwoorden op of doorsturen van inkomende berichten
