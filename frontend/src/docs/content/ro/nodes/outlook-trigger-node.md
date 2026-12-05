# Outlook Trigger

Nodul **Outlook Trigger** monitorizează o căsuță poștală Outlook.com sau Microsoft 365 (de serviciu sau școlară) prin Microsoft Graph și pornește un workflow o dată pentru fiecare email nou. Face tot ce face [IMAP Trigger](./imap-trigger-node.md), cu aceeași ieșire `email`, și adaugă ceea ce are Outlook: căsuțele de recepție Focused și Other, folderele de mail, emailurile semnalate, aliasurile și o acțiune pe care Heym o aplică emailului după ce rularea sa pornește, cum ar fi marcarea ca citit.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 0 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Cât de des verifică Heym căsuța poștală. Minim și implicit `1` |
| `outlookMailbox` | String | Ce emailuri pornesc o rulare. Consultați [Căsuțe poștale](#mailboxes). Implicit `inbox` |
| `outlookFolderId` | String | ID-ul folderului de mail când `outlookMailbox` este `folder`. `outlookFolderName` păstrează calea acestuia, precum `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Doar emailurile semnalate din căsuța poștală pornesc o rulare. Consultați [Emailuri semnalate](#flagged-email). Dezactivat implicit |
| `outlookAliases` | String[] | Doar emailurile trimise sau livrate la una dintre aceste adrese pornesc o rulare. Gol înseamnă orice adresă |
| `outlookAfterAction` | String | Ce face Heym cu emailul după ce rularea sa a pornit. Consultați [După pornirea rulării](#after-the-run-starts). Implicit `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Salvează fiecare atașament în Drive-ul Heym al proprietarului workflow-ului în timpul rulării. Dezactivat implicit |

Aceste câmpuri conțin valori simple, nu expresii: poller-ul le citește înainte de a exista vreo rulare.

## Ghid de configurare

### 1. Creați o acreditare `outlook`

1. În [Microsoft Entra admin center](https://entra.microsoft.com), deschideți **App registrations → New registration**. La **Supported account types**, alegeți conturile care ar trebui să se conecteze: orice organizație plus conturi Microsoft personale sau doar organizația dumneavoastră.
2. Adăugați un URI de redirecționare **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Pentru dezvoltare locală, utilizați originea Heym din browserul dumneavoastră cu aceeași cale.
3. La **API permissions**, adăugați permisiunile delegate Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` și `offline_access`. Dacă organizația dumneavoastră nu le permite utilizatorilor să își dea consimțământul pentru aplicații, un administrator face clic pe **Grant admin consent**.
4. La **Certificates & secrets**, creați un secret de client și copiați-i **Value**.
5. Deschideți **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, introduceți un nume, **Application (client) ID**, secretul de client și **Tenant**, apoi faceți clic pe **Connect** și autentificați-vă cu căsuța poștală pe care doriți să o monitorizați.

| Tenant | Cine se poate conecta |
|--------|-----------------|
| `common` (implicit) | Conturi Microsoft de serviciu, școlare și personale |
| `organizations` | Orice cont de serviciu sau școlar |
| `consumers` | Doar conturi Outlook.com, Hotmail și Live |
| Un ID de tenant sau un domeniu, precum `contoso.com` | Conturile acelei organizații |

Tokenurile sunt criptate în spațiul de stocare și reîmprospătate automat. `Mail.ReadWrite` îi permite Heym să citească emailuri, să le marcheze ca citite și să le mute între foldere, iar `Mail.Send` îi permite nodului [Outlook Send](./outlook-send-node.md) să trimită din căsuța poștală. Heym nu șterge niciodată emailuri definitiv. Acreditarea afișează adresa conectată după conectare.

### 2. Adăugați nodul în workflow-ul dumneavoastră

1. Trageți **Outlook Trigger** pe canvas și selectați acreditarea dumneavoastră `outlook`.
2. Alegeți o **Mailbox**. Pentru **A folder…**, alegeți unul dintre folderele contului din listă; folderele imbricate își afișează calea.
3. Activați **Flagged email only** pentru a porni rulări doar pentru emailurile pe care le semnalați.
4. Opțional, listați adrese la **Only email sent to**. Adresele proprii ale contului (cea principală și aliasurile sale) apar ca cipuri pe care puteți face clic.
5. Alegeți ce se întâmplă **After the run starts** și activați **Download attachments to Drive** când un nod ulterior are nevoie de fișiere.

### Exchange Server (on-premises)

Pentru o organizație care rulează propriul Exchange Server în locul Microsoft 365, alegeți **Sign in with → Exchange Server (on-premises)** în acreditarea `outlook` și introduceți adresa de email și parola Windows; numele de utilizator (gol se autentifică cu adresa de email) și serverul sunt opționale. Heym citește căsuța poștală prin Exchange Web Services; consultați [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises). Funcționează orice căsuță poștală, cu excepția **Focused** și **Other**, pe care Exchange Server nu le are. Dacă Exchange refuză parola, trigger-ul oprește interogarea până când acreditarea este actualizată.

## Căsuțe poștale

| `outlookMailbox` | Pornește o rulare pentru |
|------------------|------------------|
| `inbox` | Fiecare email primit în căsuța de recepție |
| `focused` | Emailurile din căsuța de recepție aflate în **Focused** |
| `other` | Emailurile din căsuța de recepție aflate în **Other** |
| `important` | Emailurile marcate cu importanță ridicată, în orice folder care primește emailuri |
| `sent` | Emailurile trimise de cont (Sent Items) |
| `all` | Toate emailurile primite, inclusiv cele arhivate și îndosariate. Sent Items, Drafts, Deleted Items, Junk Email și Outbox sunt excluse |
| `folder` | Emailurile din folderul ales, de exemplu unul în care o regulă Outlook îndosariază emailuri |

O rulare pornește când un email este primit în căsuța poștală. Emailurile pe care o regulă Outlook le îndosariază într-un folder contează pentru acel folder. Mutarea manuală a emailurilor mai vechi într-un folder nu pornește o rulare; utilizați **Flagged email only** când doriți să selectați dumneavoastră emailurile mai vechi.

## Emailuri semnalate

Cu **Flagged email only** (`outlookFlaggedOnly`) activat, doar emailurile semnalate din căsuța poștală aleasă pornesc o rulare:

- Semnalarea unui email îi pornește rularea la următoarea interogare, indiferent cât de vechi este emailul.
- Un email care sosește deja semnalat (de exemplu printr-o regulă) pornește și el o rulare.
- Emailurile care au fost semnalate înainte de activarea trigger-ului nu pornesc rulări.
- Anularea semnalării unui email și semnalarea lui din nou pornește o altă rulare. Marcarea unui steag ca finalizat contează ca anulare a semnalării.

Se combină cu orice căsuță poștală: **Inbox** plus **Flagged email only** reacționează la semnalările din căsuța de recepție, **All mail** la semnalările de oriunde. Trigger-ul urmărește până la 1.000 de emailuri semnalate per căsuță poștală.

## Aliasuri

Cu adrese la **Only email sent to** (`outlookAliases`), un email pornește o rulare doar când una dintre ele se află printre adresele sale `To`, `Cc`, `Delivered-To`, `X-Original-To` sau `X-Forwarded-To`. Potrivirea ignoră majusculele.

Utilizați-o pentru:

- un alias Microsoft 365 (o adresă suplimentară a căsuței poștale), precum `sales@contoso.com`,
- o adresă plus precum `me+invoices@contoso.com`. O adresă plus corespunde doar cu ea însăși.

## După pornirea rulării

| `outlookAfterAction` | Efect în Outlook |
|----------------------|-------------------|
| `none` | Nimic. Emailul rămâne așa cum este (implicit) |
| `markRead` | Marchează emailul ca citit |
| `archive` | Îl mută în folderul Archive |
| `markReadAndArchive` | Ambele |
| `delete` | Îl mută în Deleted Items, unde rămâne recuperabil |

Heym aplică acțiunea după ce rularea emailului a pornit, indiferent de rezultatul rulării, inclusiv când rularea așteaptă o revizuire umană sau rulează pe altă [instanță](../reference/cluster.md). Dacă rularea nu a putut fi pornită deloc, emailul rămâne neatins. O acțiune refuzată de Outlook (de exemplu **Archive** pe o căsuță poștală fără folder Archive) este jurnalizată, iar următorul email rulează în continuare. Heym nu șterge niciodată emailuri definitiv.

## Semantica trigger-ului

- Prima interogare înregistrează starea căsuței poștale și **nu** reia emailurile mai vechi.
- Fiecare email nou pornește o rulare separată cu `trigger_source = "outlook"`, cel mult o dată, inclusiv pe instalările cu mai mulți workeri și mai multe instanțe.
- Emailurile care apar în căsuța poștală la până la 10 minute după ce au fost primite își pornesc în continuare rularea.
- O interogare procesează cel mult 50 de emailuri; restul rulează la următoarea interogare.
- Schimbarea contului, a căsuței poștale, a folderului sau a opțiunii **Flagged email only** înregistrează din nou starea căsuței poștale fără a porni rulări.
- Dezactivarea și reactivarea trigger-ului pornește de la starea căsuței poștale de la acel moment.

## Câmpuri de ieșire

Payload-ul `email` are aceleași câmpuri ca [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), fără `uid`-ul IMAP, plus:

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.email.id` | ID-ul mesajului Outlook (rămâne același când emailul se mută între foldere) |
| `$nodeLabel.email.conversationId` | ID-ul conversației Outlook |
| `$nodeLabel.email.folderId` | ID-ul folderului în care se află emailul |
| `$nodeLabel.email.categories` | Categoriile Outlook ale emailului, de exemplu `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` sau `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` sau `other` |
| `$nodeLabel.email.flagged` | Dacă emailul este semnalat |
| `$nodeLabel.email.isRead` | Dacă emailul era citit când l-a văzut interogarea |
| `$nodeLabel.email.webLink` | Link care deschide emailul în Outlook pe web |
| `$nodeLabel.email.snippet` | Previzualizarea scurtă a corpului oferită de Outlook |
| `$nodeLabel.attachments` | Un element per atașament, în ordinea emailului |
| `$nodeLabel.file_ids` | ID-urile de fișiere Drive ale atașamentelor salvate; `[]` când opțiunea este dezactivată |
| `$nodeLabel.triggered_at` | Marcaj temporal ISO pentru execuția workflow-ului |

## Atașamente în Drive-ul Heym

**Download attachments to Drive** funcționează ca la [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): aceleași câmpuri ale elementelor `attachments` și aceleași valori `skipped_reason`, cel mult 10 atașamente per email, fiecare în limita de dimensiune a fișierelor Drive. Heym preia din nou emailul după ID-ul său Outlook în timpul rulării, astfel încât un email mutat în Archive sau Deleted Items de acțiunea de după rulare poate fi citit în continuare. Aceste rulări rămân pe [instanța principală](../reference/cluster.md), unde se află fișierele Drive.

## Workflow-uri exemplu

**Căsuță de recepție Focused → rezumare → marcare ca citit**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etichetă `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** mesaj utilizator: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Semnalați un email → creați o sarcină de continuare**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etichetă `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** activat
- **Agent** mesaj utilizator: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Folder facturi → citirea PDF-urilor → arhivare**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etichetă `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** mesaj utilizator: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Note

- Utilizați [Gmail Trigger](./gmail-trigger-node.md) pentru Gmail și [IMAP Trigger](./imap-trigger-node.md) pentru alți furnizori de email. Microsoft 365 nu mai acceptă parole prin IMAP, așa că preferați acest nod pentru căsuțele poștale Outlook.
- Trigger-ul citește căsuța poștală proprie a utilizatorului autentificat.
- Conținutul atașamentelor nu ajunge niciodată în intrarea workflow-ului sau în istoricul execuțiilor; doar metadatele.
- Un workflow care monitorizează `sent` și trimite totodată emailuri prin același cont se pornește singur din nou. Filtrați mai întâi după destinatar sau subiect.

## Resurse conexe

- [Trigger-e](../reference/triggers.md): fiecare punct de intrare în workflow
- [Integrări terțe](../reference/integrations.md#outlook-mail-oauth2): configurarea acreditării Outlook
- [Partajarea Acreditărilor](../reference/credentials-sharing.md#outlook-mailbox-access): ce permite partajarea unei acreditări Outlook
- [Outlook Send](./outlook-send-node.md): răspundeți din aceeași căsuță poștală Outlook
- [Trimitere Email](./send-email-node.md): răspundeți sau redirecționați emailurile primite prin SMTP
