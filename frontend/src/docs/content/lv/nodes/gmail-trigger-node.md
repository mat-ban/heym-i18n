# Gmail Trigger

**Gmail Trigger** mezgls pārrauga Gmail vai Google Workspace pastkasti, izmantojot Gmail API, un palaiž workflow vienu reizi katram jaunam e-pastam. Tas dara visu, ko dara [IMAP Trigger](./imap-trigger-node.md), ar tādu pašu `email` izvadi, un pievieno to, kas ir tikai Gmail: iesūtnes cilnes (Primārais, Piedāvājumi un citas), etiķetes, aizstājvārdus un darbību, ko Heym veic ar e-pastu pēc izpildes sākuma, piemēram, atzīmē to kā lasītu.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 0 |
| Izvades | 1 |
| Izvade | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` akreditācijas dati (Google OAuth) |
| `pollIntervalMinutes` | Vesels skaitlis | Cik bieži Heym pārbauda pastkasti. Minimums un noklusējums `1` |
| `gmailMailbox` | String | Kurš e-pasts sāk izpildi. Skatiet [Pastkastes](#mailboxes). Noklusējums `inbox` |
| `gmailLabelId` | String | Gmail etiķetes ID, kad `gmailMailbox` ir `label`. `gmailLabelName` saglabā tās parādāmo nosaukumu |
| `gmailAliases` | String[] | Tikai uz vienu no šīm adresēm nosūtīti vai piegādāti e-pasti sāk izpildi. Tukšs nozīmē jebkuru adresi |
| `gmailAfterAction` | String | Ko Heym dara ar e-pastu, kad tā izpilde ir sākusies. Skatiet [Pēc izpildes sākuma](#after-the-run-starts). Noklusējums `none` |
| `gmailDownloadAttachments` | Boolean | **Lejupielādēt pielikumus uz Drive**. Izpildes laikā saglabā katru pielikumu workflow īpašnieka Heym Drive. Pēc noklusējuma izslēgts |

Šie lauki satur vienkāršas vērtības, nevis izteiksmes: aptaujas process tos nolasa pirms jebkuras izpildes pastāvēšanas.

## Iestatīšanas pamācība

### 1. Izveidojiet `gmail` akreditācijas datus

1. [Google Cloud Console](https://console.cloud.google.com) iespējojiet **Gmail API**.
2. Konfigurējiet OAuth piekrišanas ekrānu un izveidojiet **Tīmekļa lietojumprogrammas** OAuth klientu. Ja lietotne ir testa režīmā, pievienojiet Google kontu kā testa lietotāju.
3. Reģistrējiet `https://your-heym-domain/api/credentials/gmail/oauth/callback` kā autorizētu novirzīšanas URI. Vietējai izstrādei izmantojiet pārlūkprogrammas Heym izcelsmi ar to pašu ceļu.
4. Atveriet **Dashboard → Akreditācijas dati → Jauns → Gmail (OAuth2)**, ievadiet nosaukumu, Client ID un Client Secret, pēc tam noklikšķiniet uz **Savienot** un piesakieties ar Gmail kontu, ko vēlaties pārraudzīt.
5. Atļaujiet Heym lasīt, sūtīt un kārtot e-pastus (`gmail.modify`). Pēc tam akreditācijas dati parāda pievienoto adresi.

Piekļuves pilnvaras tiek šifrētas krātuvē un automātiski atjauninātas. `gmail.modify` ļauj Heym lasīt e-pastus, mainīt etiķetes un pārvietot e-pastus uz atkritni, un [Gmail sūtīšana](./gmail-send-node.md) var sūtīt no konta. Tas nevar neatgriezeniski dzēst e-pastus.

### 2. Pievienojiet mezglu savam workflow

1. Velciet **Gmail Trigger** uz kanvas un atlasiet `gmail` akreditācijas datus.
2. Izvēlieties **Pastkaste**. Opcijai **Etiķete…** izvēlieties vienu no konta etiķetēm sarakstā.
3. Ja vēlaties, uzskaitiet adreses sadaļā **Tikai e-pasti, kas nosūtīti uz**. Paša konta adreses (primārā un tās **Sūtīt pastu kā** aizstājvārdi) parādās kā noklikšķināmas čipas.
4. Izvēlieties, kas notiek **Pēc izpildes sākuma**, un ieslēdziet **Lejupielādēt pielikumus uz Drive**, ja vēlākam mezglam ir nepieciešami faili.

## Pastkastes

| `gmailMailbox` | Sāk izpildi |
|----------------|------------------|
| `inbox` | Jebkurš e-pasts iesūtnē neatkarīgi no cilnes |
| `primary` | Iesūtnes e-pasti cilnē **Primārais**, tas ir, nevis sadaļās Sociālie, Piedāvājumi, Atjauninājumi vai Forumi |
| `social`, `promotions`, `updates`, `forums` | Iesūtnes e-pasti attiecīgajā cilnē |
| `important` | E-pasti, ko Gmail atzīmē kā svarīgus |
| `starred` | E-pasti ar zvaigznīti |
| `sent` | E-pasti, ko konts nosūta |
| `all` | Visi saņemtie e-pasti, tostarp arhivētie (piemēram, e-pasti, kurus Gmail filtrs izlaiž no iesūtnes). Paša konta nosūtītie e-pasti tiek izlaisti |
| `label` | E-pasti ar izvēlēto etiķeti |

Trigger sākas, kad e-pasts tiek saņemts pastkastē, un arī tad, ja tas vēlāk tiek pārvietots uz turieni vai tam tiek pievienota etiķete: e-pasta atzīmēšana ar zvaigznīti sāk `starred` izpildi, un Gmail filtrs, kas pievieno etiķeti, sāk `label` izpildi. E-pasts, kas iziet no pastkastes un atgriežas, sāk jaunu izpildi, tāpat kā ziņojums, kas IMAP atgriezts mapē. Melnraksti, Nevēlamais e-pasts un Atkritne nekad nesāk izpildes.

## Aizstājvārdi

Sadaļā **Tikai e-pasti, kas nosūtīti uz** (`gmailAliases`) norādītajām adresēm e-pasts sāk izpildi tikai tad, ja viena no tām ir starp tā `To`, `Cc`, `Delivered-To`, `X-Original-To` vai `X-Forwarded-To` adresēm. Saskaņošana neņem vērā lielo/mazo burtu atšķirību, un `gmail.com` adresēm tā neņem vērā punktus, ko neņem vērā Gmail, tāpēc `jane.doe@gmail.com` atbilst `janedoe@gmail.com`.

Izmantojiet to:

- **Sūtīt pastu kā** aizstājvārdam vai Google Workspace aizstājvārdam, piemēram, `sales@example.com`,
- plus adresei, piemēram, `me+invoices@gmail.com`. Plus adrese atbilst tikai pati sev: `me@gmail.com` neatbilst uz `me+invoices@gmail.com` nosūtītam e-pastam un otrādi.

## Pēc izpildes sākuma

| `gmailAfterAction` | Ietekme Gmail |
|--------------------|-----------------|
| `none` | Nekas. E-pasts paliek tāds, kāds tas ir (noklusējums) |
| `markRead` | Atzīmē e-pastu kā lasītu |
| `archive` | Izņem to no iesūtnes |
| `markReadAndArchive` | Abi |
| `trash` | Pārvieto to uz Atkritni, kur Gmail to glabā 30 dienas |

Heym piemēro darbību, kad e-pasta izpilde ir sākusies, neatkarīgi no izpildes rezultāta, arī tad, ja izpilde gaida cilvēka pārskatīšanu vai darbojas citā [instancē](../reference/cluster.md). Ja izpildi vispār nevarēja sākt, e-pasts tiek atstāts neskarts. Darbība, ko Gmail atsakās veikt, tiek reģistrēta žurnālā, un nākamais e-pasts joprojām tiek palaists. Heym nekad neatgriezeniski nedzēš e-pastus.

Trigger, kura darbība izņem e-pastu no pastkastes (arhivēšana, Atkritne), var izraisīt to, ka cits tās pašas pastkastes Gmail Trigger to izlaiž nākamajā aptaujā. Piešķiriet šādiem workflow vienu trigger vai izmantojiet `markRead`.

## Triggera semantika

- Pirmā aptauja reģistrē pastkastes atrašanās vietu un **neatkārto** vecos e-pastus.
- Katrs jauns e-pasts sāk atsevišķu izpildi ar `trigger_source = "gmail"`, ne vairāk kā vienu reizi, arī vairāku worker un vairāku instanču instalācijās.
- Viena aptauja palaiž ne vairāk kā 50 e-pastus; pārējie tiek palaisti nākamajā aptaujā.
- Ja akreditācijas dati tiek atkārtoti savienoti ar citu Google kontu vai Gmail vairs neuzglabā pastkastes vēsturi kopš pēdējās aptaujas (aptuveni pēc nedēļu ilgas izslēgšanas), trigger atkārtoti reģistrē pastkastes atrašanās vietu, nesākot izpildes.
- Triggera izslēgšana un atkārtota ieslēgšana sākas no pastkastes stāvokļa tajā brīdī.

## Izvades lauki

`email` payload ir tie paši lauki kā [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid` lauka, un papildus:

| Izteiksme | Apraksts |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail ziņojuma ID |
| `$nodeLabel.email.threadId` | Gmail pavediena ID |
| `$nodeLabel.email.labelIds` | Ziņojuma Gmail etiķetes, piemēram, `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmail īss satura priekšskatījums |
| `$nodeLabel.attachments` | Viens vienums katram pielikumam e-pasta secībā |
| `$nodeLabel.file_ids` | Saglabāto pielikumu Drive failu ID; `[]`, ja slēdzis ir izslēgts |
| `$nodeLabel.triggered_at` | Workflow izpildes ISO laika zīmogs |

## Pielikumi Heym Drive

**Lejupielādēt pielikumus uz Drive** darbojas tāpat kā [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): tie paši `attachments` vienuma lauki un tie paši `skipped_reason` lielumi, ne vairāk kā 10 pielikumi uz e-pastu, katrs Drive faila izmēra ierobežojuma robežās. Heym izpildes laikā atkal ielādē e-pastu pēc tā Gmail ID, tāpēc e-pastu, kas pēc izpildes darbības pārvietots uz Atkritni, joprojām var nolasīt. Šīs izpildes paliek [galvenajā instancē](../reference/cluster.md), kur atrodas Drive faili.

## Workflow piemēri

**Primārā iesūtne → kopsavilkums → atzīmēt kā lasītu**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** apzīmējums `supportGmail`, Pastkaste **Primārā cilne**, Pēc izpildes sākuma **Atzīmēt kā lasītu**
- **LLM** lietotāja ziņojums: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Rēķinu etiķete → lasīt PDF → arhivēt**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** apzīmējums `invoiceGmail`, Pastkaste **Etiķete…** `Invoices`, **Atzīmēt kā lasītu un arhivēt**
- **Agent** lietotāja ziņojums: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Piezīmes

- Citiem e-pasta pakalpojumu sniedzējiem, kas nav Gmail, izmantojiet [IMAP Trigger](./imap-trigger-node.md).
- Pielikumu saturs nekad nenokļūst workflow ievadē vai izpildes vēsturē; nokļūst tikai metadati.
- Workflow, kas pārrauga `sent` pastkasti un arī sūta e-pastus caur to pašu kontu, palaiž sevi atkārtoti. Vispirms filtrējiet pēc saņēmēja vai tēmas.

## Saistītie

- [Triggeri](../reference/triggers.md): visi workflow ievades punkti
- [Trešo Pušu Integrācijas](../reference/integrations.md#gmail-oauth2): Gmail akreditācijas datu iestatīšana
- [Akreditācijas datu koplietošana](../reference/credentials-sharing.md#gmail-mailbox-access): ko pieļauj Gmail akreditācijas datu koplietošana
- [Gmail sūtīšana](./gmail-send-node.md): atbildiet no tā paša Gmail konta
- [Sūtīt e-pastu](./send-email-node.md): atbildiet uz ienākošo e-pastu vai pārsūtiet to caur SMTP
