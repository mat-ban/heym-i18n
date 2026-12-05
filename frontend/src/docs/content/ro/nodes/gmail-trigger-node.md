# Gmail Trigger

Nodul **Gmail Trigger** monitorizează o căsuță poștală Gmail sau Google Workspace prin Gmail API și pornește un workflow o dată pentru fiecare email nou. Face tot ce face [IMAP Trigger](./imap-trigger-node.md), cu aceeași ieșire `email`, și adaugă ceea ce are doar Gmail: filele căsuței de recepție (Primary, Promotions și restul), etichetele, aliasurile și o acțiune pe care Heym o aplică emailului după ce rularea sa pornește, cum ar fi marcarea ca citit.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 0 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Cât de des verifică Heym căsuța poștală. Minim și implicit `1` |
| `gmailMailbox` | String | Ce emailuri pornesc o rulare. Consultați [Căsuțe poștale](#mailboxes). Implicit `inbox` |
| `gmailLabelId` | String | ID-ul etichetei Gmail când `gmailMailbox` este `label`. `gmailLabelName` păstrează numele afișat |
| `gmailAliases` | String[] | Doar emailurile trimise sau livrate la una dintre aceste adrese pornesc o rulare. Gol înseamnă orice adresă |
| `gmailAfterAction` | String | Ce face Heym cu emailul după ce rularea sa a pornit. Consultați [După pornirea rulării](#after-the-run-starts). Implicit `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Salvează fiecare atașament în Drive-ul Heym al proprietarului workflow-ului în timpul rulării. Dezactivat implicit |

Aceste câmpuri conțin valori simple, nu expresii: poller-ul le citește înainte de a exista vreo rulare.

## Ghid de configurare

### 1. Creați o acreditare `gmail`

1. În [Google Cloud Console](https://console.cloud.google.com), activați **Gmail API**.
2. Configurați ecranul de consimțământ OAuth și creați un client OAuth de tip **Web application**. Adăugați contul dumneavoastră Google ca utilizator de test dacă aplicația se află în modul de testare.
3. Înregistrați `https://your-heym-domain/api/credentials/gmail/oauth/callback` ca URI de redirecționare autorizat. Pentru dezvoltare locală, utilizați originea Heym din browserul dumneavoastră cu aceeași cale.
4. Deschideți **Dashboard → Credentials → New → Gmail (OAuth2)**, introduceți un nume, Client ID și Client Secret, apoi faceți clic pe **Connect** și autentificați-vă cu contul Gmail pe care doriți să îl monitorizați.
5. Permiteți Heym să citească, să trimită și să organizeze emailurile dumneavoastră (`gmail.modify`). Acreditarea afișează apoi adresa conectată.

Tokenurile sunt criptate în spațiul de stocare și reîmprospătate automat. `gmail.modify` îi permite Heym să citească emailuri, să modifice etichete și să mute emailuri în Trash și îi permite nodului [Gmail Send](./gmail-send-node.md) să trimită din cont. Nu poate șterge emailurile definitiv.

### 2. Adăugați nodul în workflow-ul dumneavoastră

1. Trageți **Gmail Trigger** pe canvas și selectați acreditarea dumneavoastră `gmail`.
2. Alegeți o **Mailbox**. Pentru **A label…**, alegeți una dintre etichetele contului din listă.
3. Opțional, listați adrese la **Only email sent to**. Adresele proprii ale contului (cea principală și aliasurile **Send mail as**) apar ca cipuri pe care puteți face clic.
4. Alegeți ce se întâmplă **After the run starts** și activați **Download attachments to Drive** când un nod ulterior are nevoie de fișiere.

## Căsuțe poștale

| `gmailMailbox` | Pornește o rulare pentru |
|----------------|------------------|
| `inbox` | Fiecare email din căsuța de recepție, indiferent de filă |
| `primary` | Emailurile din căsuța de recepție aflate în fila **Primary**, adică nu în Social, Promotions, Updates sau Forums |
| `social`, `promotions`, `updates`, `forums` | Emailurile din căsuța de recepție aflate în fila respectivă |
| `important` | Emailurile marcate de Gmail ca importante |
| `starred` | Emailurile pe care le marcați cu stea |
| `sent` | Emailurile trimise de cont |
| `all` | Toate emailurile primite, inclusiv cele arhivate (de exemplu, mesajele pe care un filtru Gmail le omite din căsuța de recepție). Emailurile trimise ale contului sunt excluse |
| `label` | Emailurile cu eticheta aleasă |

O rulare pornește când un email ajunge în căsuța poștală și, de asemenea, când este mutat sau etichetat în ea mai târziu: marcarea cu stea a unui email pornește o rulare `starred`, iar un filtru Gmail care aplică o etichetă pornește o rulare `label`. Un email care părăsește căsuța poștală și revine pornește o rulare nouă, la fel ca un mesaj mutat înapoi într-un folder IMAP. Ciornele, Spam și Trash nu pornesc niciodată rulări.

## Aliasuri

Cu adrese la **Only email sent to** (`gmailAliases`), un email pornește o rulare doar când una dintre ele se află printre adresele sale `To`, `Cc`, `Delivered-To`, `X-Original-To` sau `X-Forwarded-To`. Potrivirea ignoră majusculele, iar pentru adresele `gmail.com` ignoră punctele pe care Gmail le ignoră, astfel încât `jane.doe@gmail.com` corespunde cu `janedoe@gmail.com`.

Utilizați-o pentru:

- un alias **Send mail as** sau un alias Google Workspace, precum `sales@example.com`,
- o adresă plus precum `me+invoices@gmail.com`. O adresă plus corespunde doar cu ea însăși: `me@gmail.com` nu corespunde cu emailurile trimise la `me+invoices@gmail.com` și nici invers.

## După pornirea rulării

| `gmailAfterAction` | Efect în Gmail |
|--------------------|-----------------|
| `none` | Nimic. Emailul rămâne așa cum este (implicit) |
| `markRead` | Marchează emailul ca citit |
| `archive` | Îl elimină din căsuța de recepție |
| `markReadAndArchive` | Ambele |
| `trash` | Îl mută în Trash, unde Gmail îl păstrează 30 de zile |

Heym aplică acțiunea după ce rularea emailului a pornit, indiferent de rezultatul rulării, inclusiv când rularea așteaptă o revizuire umană sau rulează pe altă [instanță](../reference/cluster.md). Dacă rularea nu a putut fi pornită deloc, emailul rămâne neatins. O acțiune refuzată de Gmail este jurnalizată, iar următorul email rulează în continuare. Heym nu șterge niciodată emailuri definitiv.

Un trigger a cărui acțiune mută emailul în afara căsuței poștale (archive, Trash) poate face ca un alt Gmail Trigger de pe aceeași căsuță poștală să îl rateze dacă acela interoghează mai târziu. Oferiți unor astfel de workflow-uri același trigger sau utilizați în schimb `markRead`.

## Semantica trigger-ului

- Prima interogare înregistrează starea căsuței poștale și **nu** reia emailurile mai vechi.
- Fiecare email nou pornește o rulare separată cu `trigger_source = "gmail"`, cel mult o dată, inclusiv pe instalările cu mai mulți workeri și mai multe instanțe.
- O interogare procesează cel mult 50 de emailuri; restul rulează la următoarea interogare.
- Când acreditarea este reconectată la un alt cont Google sau Gmail nu mai păstrează istoricul căsuței poștale de la ultima interogare (după aproximativ o săptămână de oprire), trigger-ul înregistrează din nou starea căsuței poștale fără a porni rulări.
- Dezactivarea și reactivarea trigger-ului pornește de la starea căsuței poștale de la acel moment.

## Câmpuri de ieșire

Payload-ul `email` are aceleași câmpuri ca [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), fără `uid`-ul IMAP, plus:

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.email.id` | ID-ul mesajului Gmail |
| `$nodeLabel.email.threadId` | ID-ul firului Gmail |
| `$nodeLabel.email.labelIds` | Etichetele Gmail ale mesajului, de exemplu `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Previzualizarea scurtă a corpului oferită de Gmail |
| `$nodeLabel.attachments` | Un element per atașament, în ordinea emailului |
| `$nodeLabel.file_ids` | ID-urile de fișiere Drive ale atașamentelor salvate; `[]` când opțiunea este dezactivată |
| `$nodeLabel.triggered_at` | Marcaj temporal ISO pentru execuția workflow-ului |

## Atașamente în Drive-ul Heym

**Download attachments to Drive** funcționează ca la [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): aceleași câmpuri ale elementelor `attachments` și aceleași valori `skipped_reason`, cel mult 10 atașamente per email, fiecare în limita de dimensiune a fișierelor Drive. Heym preia din nou emailul după ID-ul său Gmail în timpul rulării, astfel încât un email mutat în Trash de acțiunea de după rulare poate fi citit în continuare. Aceste rulări rămân pe [instanța principală](../reference/cluster.md), unde se află fișierele Drive.

## Workflow-uri exemplu

**Căsuță de recepție principală → rezumare → marcare ca citit**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etichetă `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** mesaj utilizator: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etichetă facturi → citirea PDF-urilor → arhivare**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etichetă `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** mesaj utilizator: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Note

- Utilizați [IMAP Trigger](./imap-trigger-node.md) pentru furnizori de email alții decât Gmail.
- Conținutul atașamentelor nu ajunge niciodată în intrarea workflow-ului sau în istoricul execuțiilor; doar metadatele.
- Un workflow care monitorizează `sent` și trimite totodată emailuri prin același cont se pornește singur din nou. Filtrați mai întâi după destinatar sau subiect.

## Resurse conexe

- [Trigger-e](../reference/triggers.md): fiecare punct de intrare în workflow
- [Integrări terțe](../reference/integrations.md#gmail-oauth2): configurarea acreditării Gmail
- [Partajarea Acreditărilor](../reference/credentials-sharing.md#gmail-mailbox-access): ce permite partajarea unei acreditări Gmail
- [Gmail Send](./gmail-send-node.md): răspundeți din același cont Gmail
- [Trimitere Email](./send-email-node.md): răspundeți sau redirecționați emailurile primite prin SMTP
