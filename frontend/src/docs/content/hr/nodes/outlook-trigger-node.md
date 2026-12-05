# Outlook Trigger

Čvor **Outlook Trigger** nadzire poštanski sandučić Outlook.com ili Microsoft 365 (poslovni ili školski) putem Microsoft Grapha i pokreće workflow jednom za svaku novu e-poštu. Radi sve što radi [IMAP Trigger](./imap-trigger-node.md), s istim izlazom `email`, i dodaje ono što ima Outlook: pristiglu poštu Focused i Other, mape pošte, označenu e-poštu, aliase i radnju koju Heym poduzima na e-pošti nakon što se njezino izvršavanje pokrene, kao što je označavanje kao pročitane.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 0 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Vjerodajnica `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Koliko često Heym provjerava poštanski sandučić. Minimalno i zadano `1` |
| `outlookMailbox` | String | Koja pošta pokreće izvršavanje. Pogledajte [Poštanski sandučići](#mailboxes). Zadano `inbox` |
| `outlookFolderId` | String | ID mape pošte kada je `outlookMailbox` postavljen na `folder`. `outlookFolderName` zadržava njezinu putanju, kao što je `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Samo označena e-pošta u poštanskom sandučiću pokreće izvršavanje. Pogledajte [Označena e-pošta](#flagged-email). Isključeno prema zadanim postavkama |
| `outlookAliases` | String[] | Samo e-pošta poslana ili dostavljena na jednu od ovih adresa pokreće izvršavanje. Prazno znači bilo koja adresa |
| `outlookAfterAction` | String | Što Heym radi s e-poštom nakon što se njezino izvršavanje pokrene. Pogledajte [Nakon što se izvršavanje pokrene](#after-the-run-starts). Zadano `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Sprema svaki privitak u Heym Drive vlasnika workflowa tijekom izvršavanja. Isključeno prema zadanim postavkama |

Ova polja sadrže obične vrijednosti, ne izraze: poller ih čita prije nego što bilo koje izvršavanje postoji.

## Vodič za postavljanje

### 1. Izradite `outlook` vjerodajnicu

1. U [Microsoft Entra admin center](https://entra.microsoft.com) otvorite **App registrations → New registration**. Pod **Supported account types** odaberite račune koji se trebaju povezati: bilo koju organizaciju plus osobne Microsoft račune ili samo svoju organizaciju.
2. Dodajte redirect URI **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Za lokalni razvoj upotrijebite origin Heyma u svom pregledniku s istom putanjom.
3. Pod **API permissions** dodajte delegirane dozvole Microsoft Grapha `Mail.ReadWrite`, `Mail.Send`, `User.Read` i `offline_access`. Ako vaša organizacija ne dopušta korisnicima davanje suglasnosti aplikacijama, administrator klikne **Grant admin consent**.
4. Pod **Certificates & secrets** izradite client secret i kopirajte njegovu **Value**.
5. Otvorite **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, unesite naziv, **Application (client) ID**, client secret i **Tenant**, zatim kliknite **Connect** i prijavite se poštanskim sandučićem koji želite nadzirati.

| Tenant | Tko se može povezati |
|--------|-----------------|
| `common` (zadano) | Poslovni, školski i osobni Microsoft računi |
| `organizations` | Bilo koji poslovni ili školski račun |
| `consumers` | Samo Outlook.com, Hotmail i Live računi |
| ID tenanta ili domena, kao što je `contoso.com` | Računi te jedne organizacije |

Tokeni su kriptirani u pohrani i automatski se osvježavaju. `Mail.ReadWrite` omogućuje Heymu čitanje pošte, označavanje kao pročitane i premještanje između mapa, a `Mail.Send` omogućuje [Outlook Send](./outlook-send-node.md) da šalje s poštanskog sandučića. Heym nikada ne briše poštu trajno. Vjerodajnica prikazuje povezanu adresu nakon povezivanja.

### 2. Dodajte čvor u svoj workflow

1. Povucite **Outlook Trigger** na platno i odaberite svoju vjerodajnicu `outlook`.
2. Odaberite **Mailbox**. Za **A folder…** odaberite jednu od mapa računa s popisa; ugniježđene mape prikazuju svoju putanju.
3. Uključite **Flagged email only** kako bi se izvršavanja pokretala samo za e-poštu koju označite.
4. Neobavezno navedite adrese pod **Only email sent to**. Vlastite adrese računa (primarna i njezini aliasi) prikazuju se kao čipovi na koje možete kliknuti.
5. Odaberite što se događa **After the run starts** i uključite **Download attachments to Drive** kada kasniji čvor treba datoteke.

### Exchange Server (on-premises)

Za organizaciju koja pokreće vlastiti Exchange Server umjesto Microsoft 365 odaberite **Sign in with → Exchange Server (on-premises)** u vjerodajnici `outlook` i unesite adresu e-pošte i Windows lozinku; korisničko ime (prazno se prijavljuje adresom e-pošte) i poslužitelj su neobavezni. Heym čita poštanski sandučić putem Exchange Web Services; pogledajte [prijavu na Exchange Server](../reference/integrations.md#exchange-server-on-premises). Svaki poštanski sandučić radi osim **Focused** i **Other**, koje Exchange Server nema. Ako Exchange odbije lozinku, trigger prestaje provjeravati dok se vjerodajnica ne ažurira.

## Poštanski sandučići

| `outlookMailbox` | Pokreće izvršavanje za |
|------------------|------------------|
| `inbox` | Svaku e-poštu primljenu u pristiglu poštu |
| `focused` | E-poštu u pristigloj pošti u **Focused** |
| `other` | E-poštu u pristigloj pošti u **Other** |
| `important` | E-poštu označenu visokom važnošću, u bilo kojoj mapi koja prima poštu |
| `sent` | E-poštu koju račun pošalje (Sent Items) |
| `all` | Svu primljenu e-poštu, uključujući arhiviranu i razvrstanu u mape. Sent Items, Drafts, Deleted Items, Junk Email i Outbox izostavljeni su |
| `folder` | E-poštu u odabranoj mapi, na primjer onoj u koju Outlook pravilo razvrstava poštu |

Izvršavanje se pokreće kada e-pošta stigne u poštanski sandučić. Pošta koju Outlook pravilo razvrsta u mapu računa se za tu mapu. Ručno premještanje starije e-pošte u mapu ne pokreće izvršavanje; koristite **Flagged email only** kada želite sami odabrati stariju e-poštu.

## Označena e-pošta

S uključenim **Flagged email only** (`outlookFlaggedOnly`) samo označena e-pošta u odabranom poštanskom sandučiću pokreće izvršavanje:

- Označavanje e-pošte pokreće njezino izvršavanje pri sljedećoj provjeri, koliko god e-pošta bila stara.
- E-pošta koja stigne već označena (na primjer pravilom) također pokreće izvršavanje.
- E-pošta koja je bila označena prije uključivanja triggera ne pokreće izvršavanja.
- Uklanjanje oznake s e-pošte i ponovno označavanje pokreće drugo izvršavanje. Označavanje oznake kao dovršene računa se kao uklanjanje oznake.

Kombinira se sa svakim poštanskim sandučićem: **Inbox** plus **Flagged email only** reagira na oznake u pristigloj pošti, **All mail** na oznake bilo gdje. Trigger prati do 1.000 označenih e-poruka po poštanskom sandučiću.

## Aliasi

Kada su adrese navedene u **Only email sent to** (`outlookAliases`), e-pošta pokreće izvršavanje samo ako je jedna od njih među njezinim adresama `To`, `Cc`, `Delivered-To`, `X-Original-To` ili `X-Forwarded-To`. Podudaranje zanemaruje velika i mala slova.

Koristite to za:

- Microsoft 365 alias (dodatnu adresu poštanskog sandučića), kao što je `sales@contoso.com`,
- plus adresu kao što je `me+invoices@contoso.com`. Plus adresa odgovara samo sebi.

## Nakon što se izvršavanje pokrene

| `outlookAfterAction` | Učinak u Outlooku |
|----------------------|-------------------|
| `none` | Ništa. E-pošta ostaje kakva jest (zadano) |
| `markRead` | Označava e-poštu kao pročitanu |
| `archive` | Premješta je u mapu Archive |
| `markReadAndArchive` | Oboje |
| `delete` | Premješta je u Deleted Items, gdje ostaje obnovljiva |

Heym primjenjuje radnju nakon što se izvršavanje e-pošte pokrene, bez obzira na ishod izvršavanja, također kada izvršavanje čeka ljudski pregled ili se izvodi na drugoj [instanci](../reference/cluster.md). Ako se izvršavanje nije moglo pokrenuti, e-pošta se ostavlja na miru. Radnja koju Outlook odbije (na primjer **Archive** na poštanskom sandučiću bez mape Archive) bilježi se i sljedeća e-pošta se ipak izvršava. Heym nikada ne briše poštu trajno.

## Semantika triggera

- Prva provjera bilježi gdje se poštanski sandučić nalazi i **ne** reproducira stariju e-poštu.
- Svaka nova e-pošta pokreće zasebno izvršavanje s `trigger_source = "outlook"`, najviše jednom, također na instalacijama s više workera i više instanci.
- E-pošta koja se pojavi u poštanskom sandučiću do 10 minuta nakon što je primljena ipak pokreće svoje izvršavanje.
- Jedna provjera obrađuje najviše 50 e-poruka; ostale se izvršavaju u sljedećoj provjeri.
- Promjena računa, poštanskog sandučića, mape ili **Flagged email only** ponovno bilježi gdje se poštanski sandučić nalazi bez pokretanja izvršavanja.
- Isključivanje i ponovno uključivanje triggera počinje od poštanskog sandučića kakav je tada.

## Izlazna polja

Payload `email` ima ista polja kao [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, plus:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID Outlook poruke (ostaje isti kada se e-pošta premješta između mapa) |
| `$nodeLabel.email.conversationId` | ID Outlook razgovora |
| `$nodeLabel.email.folderId` | ID mape u kojoj se e-pošta nalazi |
| `$nodeLabel.email.categories` | Outlook kategorije e-pošte, na primjer `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ili `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ili `other` |
| `$nodeLabel.email.flagged` | Je li e-pošta označena |
| `$nodeLabel.email.isRead` | Je li e-pošta bila pročitana kada ju je provjera vidjela |
| `$nodeLabel.email.webLink` | Poveznica koja otvara e-poštu u Outlooku na webu |
| `$nodeLabel.email.snippet` | Outlookov kratki pregled tijela |
| `$nodeLabel.attachments` | Jedna stavka po privitku, redoslijedom e-pošte |
| `$nodeLabel.file_ids` | ID-ovi Drive datoteka spremljenih privitaka; `[]` kada je prekidač isključen |
| `$nodeLabel.triggered_at` | ISO vremenska oznaka za izvršavanje workflowa |

## Privitci u Heym Driveu

**Download attachments to Drive** radi kao na [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): ista polja stavke `attachments` i iste vrijednosti `skipped_reason`, najviše 10 privitaka po e-poruci, svaki unutar ograničenja veličine Drive datoteke. Heym ponovno dohvaća e-poštu prema njezinu Outlook ID-u tijekom izvršavanja, tako da se e-pošta premještena u Archive ili Deleted Items radnjom nakon izvršavanja još može pročitati. Ta izvršavanja ostaju na [glavnoj instanci](../reference/cluster.md), gdje se nalaze Drive datoteke.

## Primjeri workflowa

**Focused inbox → sažmi → označi kao pročitano**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** oznaka `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** korisnička poruka: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Označite e-poštu → stvorite zadatak za praćenje**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** oznaka `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** uključeno
- **Agent** korisnička poruka: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Mapa računa → pročitaj PDF-ove → arhiviraj**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** oznaka `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** korisnička poruka: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Napomene

- Koristite [Gmail Trigger](./gmail-trigger-node.md) za Gmail i [IMAP Trigger](./imap-trigger-node.md) za druge pružatelje pošte. Microsoft 365 više ne prihvaća lozinke putem IMAP-a, pa za Outlook poštanske sandučiće preferirajte ovaj čvor.
- Trigger čita poštanski sandučić samog prijavljenog korisnika.
- Sadržaj privitaka nikada ne ulazi u ulaz workflowa ni u povijest izvršavanja; ulaze samo metapodaci.
- Workflow koji nadzire `sent` i također šalje e-poštu putem istog računa ponovno pokreće sam sebe. Najprije filtrirajte primatelja ili naslov.

## Povezano

- [Triggers](../reference/triggers.md): svaka ulazna točka workflowa
- [Integracije s Trećim Stranama](../reference/integrations.md#outlook-mail-oauth2): postavljanje Outlook vjerodajnice
- [Dijeljenje Vjerodajnica](../reference/credentials-sharing.md#outlook-mailbox-access): što omogućuje dijeljenje Outlook vjerodajnice
- [Outlook Send](./outlook-send-node.md): odgovor s istog Outlook poštanskog sandučića
- [Slanje e-pošte](./send-email-node.md): odgovor ili prosljeđivanje dolazne e-pošte putem SMTP-a
