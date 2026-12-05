# Gmail Trigger

Čvor **Gmail Trigger** nadzire poštanski sandučić Gmail ili Google Workspace putem Gmail API-ja i pokreće workflow jednom za svaku novu e-poštu. Radi sve što radi [IMAP Trigger](./imap-trigger-node.md), s istim izlazom `email`, i dodaje ono što ima samo Gmail: kartice pristigle pošte (Primary, Promotions i ostale), oznake, aliase i radnju koju Heym poduzima na e-pošti nakon što se njezino izvršavanje pokrene, kao što je označavanje kao pročitane.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 0 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Vjerodajnica `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Koliko često Heym provjerava poštanski sandučić. Minimalno i zadano `1` |
| `gmailMailbox` | String | Koja pošta pokreće izvršavanje. Pogledajte [Poštanski sandučići](#mailboxes). Zadano `inbox` |
| `gmailLabelId` | String | ID Gmail oznake kada je `gmailMailbox` postavljen na `label`. `gmailLabelName` zadržava njezin prikazani naziv |
| `gmailAliases` | String[] | Samo e-pošta poslana ili dostavljena na jednu od ovih adresa pokreće izvršavanje. Prazno znači bilo koja adresa |
| `gmailAfterAction` | String | Što Heym radi s e-poštom nakon što se njezino izvršavanje pokrene. Pogledajte [Nakon što se izvršavanje pokrene](#after-the-run-starts). Zadano `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Sprema svaki privitak u Heym Drive vlasnika workflowa tijekom izvršavanja. Isključeno prema zadanim postavkama |

Ova polja sadrže obične vrijednosti, ne izraze: poller ih čita prije nego što bilo koje izvršavanje postoji.

## Vodič za postavljanje

### 1. Izradite `gmail` vjerodajnicu

1. U [Google Cloud Console](https://console.cloud.google.com) omogućite **Gmail API**.
2. Konfigurirajte zaslon za suglasnost OAuth i izradite OAuth klijenta **Web application**. Dodajte svoj Google račun kao testnog korisnika ako je aplikacija u načinu testiranja.
3. Registrirajte `https://your-heym-domain/api/credentials/gmail/oauth/callback` kao ovlašteni redirect URI. Za lokalni razvoj upotrijebite origin Heyma u svom pregledniku s istom putanjom.
4. Otvorite **Dashboard → Credentials → New → Gmail (OAuth2)**, unesite naziv, **Client ID** i **Client Secret**, zatim kliknite **Connect** i prijavite se Gmail računom koji želite nadzirati.
5. Dopustite Heymu da čita, šalje i organizira vašu poštu (`gmail.modify`). Vjerodajnica tada prikazuje povezanu adresu.

Tokeni su kriptirani u pohrani i automatski se osvježavaju. `gmail.modify` omogućuje Heymu čitanje pošte, mijenjanje oznaka i premještanje pošte u Smeće te omogućuje [Gmail Send](./gmail-send-node.md) da šalje s računa. Ne može trajno izbrisati poštu.

### 2. Dodajte čvor u svoj workflow

1. Povucite **Gmail Trigger** na platno i odaberite svoju vjerodajnicu `gmail`.
2. Odaberite **Mailbox**. Za **A label…** odaberite jednu od oznaka računa s popisa.
3. Neobavezno navedite adrese pod **Only email sent to**. Vlastite adrese računa (primarna i njezini **Send mail as** aliasi) prikazuju se kao čipovi na koje možete kliknuti.
4. Odaberite što se događa **After the run starts** i uključite **Download attachments to Drive** kada kasniji čvor treba datoteke.

## Poštanski sandučići

| `gmailMailbox` | Pokreće izvršavanje za |
|----------------|------------------|
| `inbox` | Svaku e-poštu u pristigloj pošti, bez obzira na karticu |
| `primary` | E-poštu u pristigloj pošti na kartici **Primary**, dakle ne u Social, Promotions, Updates ili Forums |
| `social`, `promotions`, `updates`, `forums` | E-poštu u pristigloj pošti na toj kartici |
| `important` | E-poštu koju Gmail označi kao važnu |
| `starred` | E-poštu koju označite zvjezdicom |
| `sent` | E-poštu koju račun pošalje |
| `all` | Svu primljenu e-poštu, uključujući arhiviranu (na primjer poštu koju Gmail filtar preskoči u pristigloj pošti). Vlastita poslana pošta računa izostavljena je |
| `label` | E-poštu s odabranom oznakom |

Izvršavanje se pokreće kada e-pošta stigne u poštanski sandučić, a također kada se kasnije premjesti ili označi u njega: označavanje e-pošte zvjezdicom pokreće izvršavanje `starred`, a Gmail filtar koji primijeni oznaku pokreće izvršavanje `label`. E-pošta koja napusti poštanski sandučić i vrati se pokreće novo izvršavanje, kao što poruka premještena natrag u IMAP mapu čini. Skice, Spam i Smeće nikada ne pokreću izvršavanja.

## Aliasi

Kada su adrese navedene u **Only email sent to** (`gmailAliases`), e-pošta pokreće izvršavanje samo ako je jedna od njih među njezinim adresama `To`, `Cc`, `Delivered-To`, `X-Original-To` ili `X-Forwarded-To`. Podudaranje zanemaruje velika i mala slova, a za adrese `gmail.com` zanemaruje točke koje Gmail zanemaruje, pa `jane.doe@gmail.com` odgovara `janedoe@gmail.com`.

Koristite to za:

- **Send mail as** alias ili alias Google Workspace, kao što je `sales@example.com`,
- plus adresu kao što je `me+invoices@gmail.com`. Plus adresa odgovara samo sebi: `me@gmail.com` ne odgovara pošti poslanoj na `me+invoices@gmail.com`, i obrnuto.

## Nakon što se izvršavanje pokrene

| `gmailAfterAction` | Učinak u Gmailu |
|--------------------|-----------------|
| `none` | Ništa. E-pošta ostaje kakva jest (zadano) |
| `markRead` | Označava e-poštu kao pročitanu |
| `archive` | Uklanja je iz pristigle pošte |
| `markReadAndArchive` | Oboje |
| `trash` | Premješta je u Smeće, gdje je Gmail čuva 30 dana |

Heym primjenjuje radnju nakon što se izvršavanje e-pošte pokrene, bez obzira na ishod izvršavanja, također kada izvršavanje čeka ljudski pregled ili se izvodi na drugoj [instanci](../reference/cluster.md). Ako se izvršavanje nije moglo pokrenuti, e-pošta se ostavlja na miru. Radnja koju Gmail odbije bilježi se i sljedeća e-pošta se ipak izvršava. Heym nikada ne briše poštu trajno.

Trigger čija radnja premješta e-poštu izvan poštanskog sandučića (arhiviranje, Smeće) može dovesti do toga da ju drugi Gmail Trigger na istom poštanskom sandučiću propusti ako on provjeri kasnije. Takvim workflowima dajte isti trigger ili umjesto toga koristite `markRead`.

## Semantika triggera

- Prva provjera bilježi gdje se poštanski sandučić nalazi i **ne** reproducira stariju e-poštu.
- Svaka nova e-pošta pokreće zasebno izvršavanje s `trigger_source = "gmail"`, najviše jednom, također na instalacijama s više workera i više instanci.
- Jedna provjera obrađuje najviše 50 e-poruka; ostale se izvršavaju u sljedećoj provjeri.
- Kada se vjerodajnica ponovno poveže s drugim Google računom ili Gmail više ne čuva povijest poštanskog sandučića od posljednje provjere (nakon otprilike tjedan dana isključenosti), trigger ponovno bilježi gdje se poštanski sandučić nalazi bez pokretanja izvršavanja.
- Isključivanje i ponovno uključivanje triggera počinje od poštanskog sandučića kakav je tada.

## Izlazna polja

Payload `email` ima ista polja kao [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), bez IMAP `uid`, plus:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID Gmail poruke |
| `$nodeLabel.email.threadId` | ID Gmail niti |
| `$nodeLabel.email.labelIds` | Gmail oznake poruke, na primjer `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmailov kratki pregled tijela |
| `$nodeLabel.attachments` | Jedna stavka po privitku, redoslijedom e-pošte |
| `$nodeLabel.file_ids` | ID-ovi Drive datoteka spremljenih privitaka; `[]` kada je prekidač isključen |
| `$nodeLabel.triggered_at` | ISO vremenska oznaka za izvršavanje workflowa |

## Privitci u Heym Driveu

**Download attachments to Drive** radi kao na [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): ista polja stavke `attachments` i iste vrijednosti `skipped_reason`, najviše 10 privitaka po e-poruci, svaki unutar ograničenja veličine Drive datoteke. Heym ponovno dohvaća e-poštu prema njezinu Gmail ID-u tijekom izvršavanja, tako da se e-pošta premještena u Smeće radnjom nakon izvršavanja još može pročitati. Ta izvršavanja ostaju na [glavnoj instanci](../reference/cluster.md), gdje se nalaze Drive datoteke.

## Primjeri workflowa

**Primary inbox → sažmi → označi kao pročitano**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** oznaka `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** korisnička poruka: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Oznaka računa → pročitaj PDF-ove → arhiviraj**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** oznaka `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** korisnička poruka: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Napomene

- Koristite [IMAP Trigger](./imap-trigger-node.md) za pružatelje pošte osim Gmaila.
- Sadržaj privitaka nikada ne ulazi u ulaz workflowa ni u povijest izvršavanja; ulaze samo metapodaci.
- Workflow koji nadzire `sent` i također šalje e-poštu putem istog računa ponovno pokreće sam sebe. Najprije filtrirajte primatelja ili naslov.

## Povezano

- [Triggers](../reference/triggers.md): svaka ulazna točka workflowa
- [Integracije s Trećim Stranama](../reference/integrations.md#gmail-oauth2): postavljanje Gmail vjerodajnice
- [Dijeljenje Vjerodajnica](../reference/credentials-sharing.md#gmail-mailbox-access): što omogućuje dijeljenje Gmail vjerodajnice
- [Gmail Send](./gmail-send-node.md): odgovor s istog Gmail računa
- [Slanje e-pošte](./send-email-node.md): odgovor ili prosljeđivanje dolazne e-pošte putem SMTP-a
