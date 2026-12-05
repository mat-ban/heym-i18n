# IMAP Trigger

**IMAP Trigger** mezgls ar fiksētu intervālu aptaujā e-pasta iesūtni un palaiž workflow vienu reizi katram jaunatklātajam ziņojumam. Tas ir trigger mezgls bez ievades, kas paredzēts ienākošā e-pasta automatizācijai, piemēram, atbalsta pieprasījumu šķirošanai, koplietojamo pastkastu uzraudzībai un apstiprināšanas pastkastēm.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 0 |
| Izvades | 1 |
| Izvade | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` akreditācijas dati, kas satur servera, pieteikšanās, pastkastes un SSL iestatījumus |
| `pollIntervalMinutes` | Integer | Cik bieži Heym pārbauda pastkasti, vai nav jaunu e-pastu |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Izpildes laikā saglabā katru pielikumu workflow īpašnieka Heym Drive. Pēc noklusējuma izslēgts |

## Iestatīšanas pamācība

### 1. Izveidojiet `imap` akreditācijas datus

1. Dodieties uz **Settings → Credentials → New Credential**
2. Izvēlieties tipu **IMAP Email Inbox**
3. Ievadiet:
   - **IMAP Host** (piemēram, `imap.gmail.com`)
   - **IMAP Port** (`993` SSL/TLS lielākajai daļai pakalpojumu sniedzēju)
   - **Username / Email**
   - **Password / App Password**
   - Neobligāts **Mailbox** (pēc noklusējuma: `INBOX`)
4. Atstājiet **Use SSL / TLS** iespējotu, ja vien jūsu pasta serveris nepārprotami nepieprasa IMAP bez SSL
5. Saglabājiet akreditācijas datus

### 2. Pievienojiet mezglu savam workflow

1. Velciet **IMAP Trigger** uz kanvas
2. Atlasiet mezglu, lai atvērtu Properties paneli
3. Izvēlieties savus `imap` akreditācijas datus
4. Iestatiet **Poll Interval (Minutes)** ar veselu skaitli, piemēram, `1`, `5` vai `15`
5. Ieslēdziet **Download attachments to Drive**, kad vēlākam mezglam ir nepieciešami pievienotie faili, nevis tikai to nosaukumi

## Trigger darbības semantika

- Pirmā aptauja nosaka pašreizējā pastkastes satura bāzes līniju un **neatkārto** vecākus e-pastus.
- Turpmākās aptaujas izraisa trigger vienu reizi katram ziņojumam, kura IMAP UID ir jaunāks par saglabāto kursoru.
- Ja pastkastes `UIDVALIDITY` mainās, Heym atiestata kursoru un atkal nosaka bāzes līniju, lai izvairītos no dublētas apstrādes.
- Triggera norādīšana uz citu pastkasti (akreditācijas dati, host, lietotājvārds vai mape) izveido jaunu bāzes līniju, tāpēc esošie ziņojumi šajā pastkastē netiek izpildīti.
- Katrs jauns e-pasts sāk atsevišķu workflow izpildi ar `trigger_source = "imap"`.

## Izvades lauki

Pēc tam, kad mezgls ir izraisījis trigger, lejupstraumes mezgli var piekļūt:

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.email` | Pilns parsēts e-pasta payload |
| `$nodeLabel.email.subject` | Atkodēts temats |
| `$nodeLabel.email.from` | Neapstrādāts `From` galvene |
| `$nodeLabel.email.fromAddresses` | Parsēts sūtītāju saraksts |
| `$nodeLabel.email.toAddresses` | Parsēts saņēmēju saraksts |
| `$nodeLabel.email.ccAddresses` | Parsēts CC saraksts |
| `$nodeLabel.email.replyToAddresses` | Parsēts reply-to saraksts |
| `$nodeLabel.email.text` | Vienkārša teksta pamatteksts |
| `$nodeLabel.email.html` | HTML pamatteksts |
| `$nodeLabel.email.attachments` | Pielikumu metadatu masīvs (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Atkodēts galveņu objekts |
| `$nodeLabel.email.uid` | IMAP UID dublēšanās novēršanai vai žurnālēšanai |
| `$nodeLabel.attachments` | Viena vienība uz pielikumu, e-pasta secībā (skatiet tālāk) |
| `$nodeLabel.file_ids` | Saglabāto pielikumu Drive failu ID; `[]`, kad slēdzis ir izslēgts |
| `$nodeLabel.triggered_at` | ISO laika zīmogs workflow izpildei |

## Pielikumi Heym Drive

Kad **Download attachments to Drive** ir ieslēgts, katrs pielikums tiek saglabāts workflow īpašnieka [Drive](../tabs/drive-tab.md), ar IMAP Trigger kā avotu. Katram elementam `$nodeLabel.attachments` ir:

| Lauks | Apraksts |
|-------|-------------|
| `id` | Drive faila ID vai `null`, kad fails netika saglabāts |
| `filename` | Pielikuma faila nosaukums |
| `content_type` | MIME tips, piemēram, `application/pdf` |
| `size_bytes` | Izmērs baitos |
| `download_url` | Drive lejupielādes saite vai `null`, kad fails netika saglabāts |
| `skipped_reason` | `null` saglabātam failam, citādi `too_large`, `too_many` vai `unavailable` |

`$nodeLabel.file_ids` ir tādā pašā formā kā Slack mezgla `file_ids`. Ievietojiet tos [Agent](./agent-node.md) mezgla lietotāja ziņojumā, un aģents atvērs failus ar failu analīzi, vai nododiet tos [Converter](./converter-node.md) vai [Drive](./drive-node.md) mezglam.

Kad slēdzis ir izslēgts, `$nodeLabel.attachments` satur tos pašus metadatus kā `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), tāpēc izteiksmes, kas lasa `attachments`, darbojas abos režīmos. `email.attachments` nekad nemainās.

**Ierobežojumi:**

- Pielikums, kas lielāks par Drive faila izmēra ierobežojumu, tiek izlaists ar `too_large`; pārējie tomēr tiek saglabāti.
- Vienā e-pastā saglabā ne vairāk kā 10 pielikumus. Pārējie tiek uzskaitīti ar `too_many`.
- Heym izpildes sākumā e-pastu iegūst vēlreiz. Ja tas ir dzēsts vai pārvietots, vai pastkaste ir pārbūvēta (`UIDVALIDITY` mainījies), nekas netiek saglabāts un katrs elements ir `unavailable`. Izpilde turpinās ar e-pasta tekstu.
- Glabāšanas kļūda, piemēram, pilns disks, izraisa soļa neizdošanos un neatstāj daļējus failus.
- E-pasts paliek neizlasīts: Heym atver pastkasti tikai lasīšanai.
- Šīs izpildes paliek [galvenajā instancē](../reference/cluster.md), kur atrodas Drive faili.

## Workflow piemērs

**Ienākošais atbalsta e-pasts → kopsavilkums → maršrutēšana**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** apzīmējums: `supportInbox`
- **LLM** lietotāja ziņojums: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Rēķinu pastkaste → PDF lasīšana → reģistrēšana**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** birka: `invoiceInbox`, **Download attachments to Drive** ieslēgts
- **Agent** lietotāja ziņojums: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** ievieto vienu rindu uz rēķinu

## Piezīmes

- Daudzi pakalpojumu sniedzēji IMAP piekļuvei pieprasa **lietotnes paroli** galvenā konta paroles vietā.
- Pielikumu saturs nekad nenokļūst workflow ievadē vai izpildes vēsturē; tikai metadati. Ieslēdziet **Download attachments to Drive**, lai strādātu ar pašiem failiem.
- Iekļautie attēli ar faila nosaukumu, piemēram, paraksta logotips, skaitās pielikumi.
- Izmantojiet [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) vai [DataTable](./datatable-node.md) mezglu lejupstraumē, lai maršrutētu vai reģistrētu jaunus e-pastus.

## Saistītie

- [Triggers](../reference/triggers.md) – Visu workflow ievades punktu pārskats
- [Third-Party Integrations](../reference/integrations.md) – IMAP akreditācijas datu iestatīšana
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` akreditācijas datu pievienošana un pārvaldība
- [Send Email](./send-email-node.md) – Atbildēt vai pārsūtīt ienākošos ziņojumus
