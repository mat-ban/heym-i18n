# Outlook Trigger

**Outlook Trigger** mezgls pārrauga Outlook.com vai Microsoft 365 (darba vai skolas) pastkasti, izmantojot Microsoft Graph, un palaiž workflow vienu reizi katram jaunam e-pastam. Tas dara visu, ko dara [IMAP Trigger](./imap-trigger-node.md), ar tādu pašu `email` izvadi, un pievieno to, kas ir Outlook: iesūtnes sadaļas Fokusētie un Citi, e-pasta mapes, e-pastus ar karodziņu, aizstājvārdus un darbību, ko Heym veic ar e-pastu pēc izpildes sākuma, piemēram, atzīmē to kā lasītu.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 0 |
| Izvades | 1 |
| Izvade | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` akreditācijas dati (Microsoft OAuth) |
| `pollIntervalMinutes` | Vesels skaitlis | Cik bieži Heym pārbauda pastkasti. Minimums un noklusējums `1` |
| `outlookMailbox` | String | Kurš e-pasts sāk izpildi. Skatiet [Pastkastes](#mailboxes). Noklusējums `inbox` |
| `outlookFolderId` | String | E-pasta mapes ID, kad `outlookMailbox` ir `folder`. `outlookFolderName` saglabā tās ceļu, piemēram, `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Tikai e-pasti ar karodziņu**. Izpildi sāk tikai pastkastes e-pasti ar karodziņu. Skatiet [E-pasti ar karodziņu](#flagged-email). Pēc noklusējuma izslēgts |
| `outlookAliases` | String[] | Tikai uz vienu no šīm adresēm nosūtīti vai piegādāti e-pasti sāk izpildi. Tukšs nozīmē jebkuru adresi |
| `outlookAfterAction` | String | Ko Heym dara ar e-pastu, kad tā izpilde ir sākusies. Skatiet [Pēc izpildes sākuma](#after-the-run-starts). Noklusējums `none` |
| `outlookDownloadAttachments` | Boolean | **Lejupielādēt pielikumus uz Drive**. Izpildes laikā saglabā katru pielikumu workflow īpašnieka Heym Drive. Pēc noklusējuma izslēgts |

Šie lauki satur vienkāršas vērtības, nevis izteiksmes: aptaujas process tos nolasa pirms jebkuras izpildes pastāvēšanas.

## Iestatīšanas pamācība

### 1. Izveidojiet `outlook` akreditācijas datus

1. [Microsoft Entra administrēšanas centrā](https://entra.microsoft.com) atveriet **Lietojumprogrammu reģistrācijas → Jauna reģistrācija**. Sadaļā **Atbalstītie kontu tipi** izvēlieties kontus, kuriem jāpievienojas: jebkura organizācija un personīgie Microsoft konti vai tikai Jūsu organizācija.
2. Pievienojiet **Tīmekļa** novirzīšanas URI: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Vietējai izstrādei izmantojiet pārlūkprogrammas Heym izcelsmi ar to pašu ceļu.
3. Sadaļā **API atļaujas** pievienojiet Microsoft Graph deleģētās atļaujas `Mail.ReadWrite`, `Mail.Send`, `User.Read` un `offline_access`. Ja Jūsu organizācija neļauj lietotājiem piekrist lietotnēm, administrators noklikšķina uz **Piešķirt administratora piekrišanu**.
4. Sadaļā **Sertifikāti un noslēpumi** izveidojiet klienta noslēpumu un nokopējiet tā **Vērtību**.
5. Atveriet **Dashboard → Akreditācijas dati → Jauns → Outlook Mail (OAuth2)**, ievadiet nosaukumu, **Lietojumprogrammas (klienta) ID**, klienta noslēpumu un **Nomnieku**, pēc tam noklikšķiniet uz **Savienot** un piesakieties ar pastkasti, ko vēlaties pārraudzīt.

| Nomnieks | Kas var pievienoties |
|--------|-----------------|
| `common` (noklusējums) | Darba, skolas un personīgie Microsoft konti |
| `organizations` | Jebkurš darba vai skolas konts |
| `consumers` | Tikai Outlook.com, Hotmail un Live konti |
| Nomnieka ID vai domēns, piemēram, `contoso.com` | Vienas organizācijas konti |

Piekļuves pilnvaras tiek šifrētas krātuvē un automātiski atjauninātas. `Mail.ReadWrite` ļauj Heym lasīt e-pastus, atzīmēt tos kā lasītus un pārvietot starp mapēm, un `Mail.Send` ļauj [Outlook sūtīšanai](./outlook-send-node.md) sūtīt no pastkastes. Heym nekad neatgriezeniski nedzēš e-pastus. Pēc savienošanas akreditācijas dati parāda pievienoto adresi.

### 2. Pievienojiet mezglu savam workflow

1. Velciet **Outlook Trigger** uz kanvas un atlasiet `outlook` akreditācijas datus.
2. Izvēlieties **Pastkaste**. Opcijai **Mape…** izvēlieties vienu no konta mapēm sarakstā; ligzdotās mapes parāda savu ceļu.
3. Ieslēdziet **Tikai e-pasti ar karodziņu**, lai izpildes sāktu tikai tiem e-pastiem, kurus Jūs atzīmējat ar karodziņu.
4. Ja vēlaties, uzskaitiet adreses sadaļā **Tikai e-pasti, kas nosūtīti uz**. Konta paša adreses (primārā un tās aizstājvārdi) parādās kā noklikšķināmas čipas.
5. Izvēlieties, kas notiek **Pēc izpildes sākuma**, un ieslēdziet **Lejupielādēt pielikumus uz Drive**, ja vēlākam mezglam ir nepieciešami faili.

### Exchange Server (on-premises)

Organizācijai, kas Microsoft 365 vietā uztur savu Exchange Server, `outlook` akreditācijas datos izvēlieties **Pieteikties → Exchange Server (on-premises)** un ievadiet e-pasta adresi un Windows paroli; lietotājvārds (tukšs piesakās ar e-pasta adresi) un serveris ir neobligāti. Heym lasa pastkasti caur Exchange Web Services; skatiet [Exchange Server pieteikšanos](../reference/integrations.md#exchange-server-on-premises). Darbojas visas pastkastes, izņemot **Fokusētie** un **Citi**, kuru Exchange Server nav. Ja Exchange atsakās no paroles, trigger pārtrauc aptauju, līdz akreditācijas dati tiek atjaunināti.

## Pastkastes

| `outlookMailbox` | Sāk izpildi |
|------------------|------------------|
| `inbox` | Katrs iesūtnē saņemtais e-pasts |
| `focused` | Iesūtnes e-pasti sadaļā **Fokusētie** |
| `other` | Iesūtnes e-pasti sadaļā **Citi** |
| `important` | E-pasti, kas atzīmēti ar augstu svarīgumu, jebkurā pastu saņemošā mapē |
| `sent` | E-pasti, ko konts nosūta (Nosūtītie vienumi) |
| `all` | Visi saņemtie e-pasti, ieskaitot arhivētos un mapēs ievietotos. Nosūtītie vienumi, Melnraksti, Dzēstie vienumi, Nevēlamais e-pasts un Outbox tiek izlaisti |
| `folder` | E-pasti izvēlētajā mapē, piemēram, mapē, kurā Outlook noteikums ievieto e-pastus |

Trigger sākas, kad e-pasts tiek saņemts pastkastē. E-pasts, ko Outlook noteikums ievieto mapē, skaitās šai mapei. Vecāku e-pastu pārvietošana mapē ar roku izpildi nesāk; izmantojiet **Tikai e-pasti ar karodziņu**, ja vēlaties vecākus e-pastus izvēlēties paši.

## E-pasti ar karodziņu

Kad **Tikai e-pasti ar karodziņu** (`outlookFlaggedOnly`) ir ieslēgts, izpildi sāk tikai izvēlētās pastkastes e-pasti ar karodziņu:

- E-pasta atzīmēšana ar karodziņu sāk tā izpildi nākamajā aptaujā neatkarīgi no tā, cik e-pasts ir vecs.
- E-pasts, kas ierodas jau ar karodziņu (piemēram, noteikuma dēļ), arī sāk izpildi.
- E-pasti, kas atzīmēti ar karodziņu pirms trigger ieslēgšanas, izpildes nesāk.
- Karodziņa noņemšana un atkārtota atzīmēšana sāk vēl vienu izpildi. Karodziņa atzīmēšana par pabeigtu skaitās karodziņa noņemšana.

Tas apvienojas ar katru pastkasti: **Iesūtne** un **Tikai e-pasti ar karodziņu** reaģē uz karodziņiem iesūtnē, **Visi e-pasti** uz karodziņiem jebkur. Trigger seko līdzi ne vairāk kā 1000 e-pastiem ar karodziņu uz pastkasti.

## Aizstājvārdi

Sadaļā **Tikai e-pasti, kas nosūtīti uz** (`outlookAliases`) norādītajām adresēm e-pasts sāk izpildi tikai tad, ja viena no tām ir starp tā `To`, `Cc`, `Delivered-To`, `X-Original-To` vai `X-Forwarded-To` adresēm. Saskaņošana neņem vērā lielo/mazo burtu atšķirību.

Izmantojiet to:

- Microsoft 365 aizstājvārdam (pastkastes papildu adresei), piemēram, `sales@contoso.com`,
- plus adresei, piemēram, `me+invoices@contoso.com`. Plus adrese atbilst tikai pati sev.

## Pēc izpildes sākuma

| `outlookAfterAction` | Ietekme Outlook |
|----------------------|-------------------|
| `none` | Nekas. E-pasts paliek tāds, kāds tas ir (noklusējums) |
| `markRead` | Atzīmē e-pastu kā lasītu |
| `archive` | Pārvieto to uz mapi Arhīvs |
| `markReadAndArchive` | Abi |
| `delete` | Pārvieto to uz Dzēstajiem vienumiem, kur to joprojām var atgūt |

Heym piemēro darbību, kad e-pasta izpilde ir sākusies, neatkarīgi no izpildes rezultāta, arī tad, ja izpilde gaida cilvēka pārskatīšanu vai darbojas citā [instancē](../reference/cluster.md). Ja izpildi vispār nevarēja sākt, e-pasts tiek atstāts neskarts. Darbība, ko Outlook atsakās veikt (piemēram, **Arhīvs** pastkastē, kurai nav mapes Arhīvs), tiek reģistrēta žurnālā, un nākamais e-pasts joprojām tiek palaists. Heym nekad neatgriezeniski nedzēš e-pastus.

## Triggera semantika

- Pirmā aptauja reģistrē pastkastes atrašanās vietu un **neatkārto** vecākus e-pastus.
- Katrs jauns e-pasts sāk atsevišķu izpildi ar `trigger_source = "outlook"`, ne vairāk kā vienu reizi, arī vairāku worker un vairāku instanču instalācijās.
- E-pasts, kas pastkastē parādās līdz 10 minūtēm pēc saņemšanas, joprojām sāk savu izpildi.
- Viena aptauja palaiž ne vairāk kā 50 e-pastus; pārējie tiek palaisti nākamajā aptaujā.
- Konta, pastkastes, mapes vai **Tikai e-pasti ar karodziņu** maiņa atkārtoti reģistrē pastkastes atrašanās vietu, nesākot izpildes.
- Triggera izslēgšana un atkārtota ieslēgšana sākas no pastkastes stāvokļa tajā brīdī.

## Izvades lauki

`email` payload ir tie paši lauki kā [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid` lauka, un papildus:

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook ziņojuma ID (paliek tāds pats, kad e-pasts pārvietojas starp mapēm) |
| `$nodeLabel.email.conversationId` | Outlook sarunas ID |
| `$nodeLabel.email.folderId` | Mapes ID, kurā e-pasts atrodas |
| `$nodeLabel.email.categories` | E-pasta Outlook kategorijas, piemēram, `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` vai `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` vai `other` |
| `$nodeLabel.email.flagged` | Vai e-pasts ir atzīmēts ar karodziņu |
| `$nodeLabel.email.isRead` | Vai e-pasts bija lasīts, kad aptauja to ieraudzīja |
| `$nodeLabel.email.webLink` | Saite, kas atver e-pastu Outlook tīmeklī |
| `$nodeLabel.email.snippet` | Outlook īss satura priekšskatījums |
| `$nodeLabel.attachments` | Viens vienums katram pielikumam e-pasta secībā |
| `$nodeLabel.file_ids` | Saglabāto pielikumu Drive failu ID; `[]`, ja slēdzis ir izslēgts |
| `$nodeLabel.triggered_at` | Workflow izpildes ISO laika zīmogs |

## Pielikumi Heym Drive

**Lejupielādēt pielikumus uz Drive** darbojas tāpat kā [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): tie paši `attachments` vienuma lauki un tie paši `skipped_reason` lielumi, ne vairāk kā 10 pielikumi uz e-pastu, katrs Drive faila izmēra ierobežojuma robežās. Heym izpildes laikā atkal ielādē e-pastu pēc tā Outlook ID, tāpēc e-pastu, kas pēc izpildes darbības pārvietots uz Arhīvu vai Dzēstajiem vienumiem, joprojām var nolasīt. Šīs izpildes paliek [galvenajā instancē](../reference/cluster.md), kur atrodas Drive faili.

## Workflow piemēri

**Fokusētā iesūtne → kopsavilkums → atzīmēt kā lasītu**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** apzīmējums `supportOutlook`, Pastkaste **Fokusētā iesūtne**, Pēc izpildes sākuma **Atzīmēt kā lasītu**
- **LLM** lietotāja ziņojums: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Atzīmēt e-pastu ar karodziņu → izveidot turpmāko uzdevumu**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** apzīmējums `flaggedOutlook`, Pastkaste **Iesūtne**, **Tikai e-pasti ar karodziņu** ieslēgts
- **Agent** lietotāja ziņojums: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Rēķinu mape → lasīt PDF → arhivēt**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** apzīmējums `invoiceOutlook`, Pastkaste **Mape…** `Inbox / Invoices`, **Atzīmēt kā lasītu un pārvietot uz Arhīvu**
- **Agent** lietotāja ziņojums: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Piezīmes

- Gmail izmantojiet [Gmail Trigger](./gmail-trigger-node.md) un citiem e-pasta pakalpojumu sniedzējiem [IMAP Trigger](./imap-trigger-node.md). Microsoft 365 vairs nepieņem paroles IMAP, tāpēc Outlook pastkastēm priekšroku dodiet šim mezglam.
- Trigger lasa pieteikušā lietotāja paša pastkasti.
- Pielikumu saturs nekad nenokļūst workflow ievadē vai izpildes vēsturē; nokļūst tikai metadati.
- Workflow, kas pārrauga `sent` pastkasti un arī sūta e-pastus caur to pašu kontu, palaiž sevi atkārtoti. Vispirms filtrējiet pēc saņēmēja vai tēmas.

## Saistītie

- [Triggeri](../reference/triggers.md): visi workflow ievades punkti
- [Trešo Pušu Integrācijas](../reference/integrations.md#outlook-mail-oauth2): Outlook akreditācijas datu iestatīšana
- [Akreditācijas datu koplietošana](../reference/credentials-sharing.md#outlook-mailbox-access): ko pieļauj Outlook akreditācijas datu koplietošana
- [Outlook sūtīšana](./outlook-send-node.md): atbildiet no tās pašas Outlook pastkastes
- [Sūtīt e-pastu](./send-email-node.md): atbildiet uz ienākošo e-pastu vai pārsūtiet to caur SMTP
