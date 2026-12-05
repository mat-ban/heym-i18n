# Trigger IMAP

Nodul **Trigger IMAP** interoghează periodic o căsuță poștală de email la un interval fix și pornește un workflow o dată pentru fiecare mesaj nou detectat. Este un nod de tip trigger cu intrare zero, conceput pentru automatizarea emailurilor primite, cum ar fi trierea solicitărilor de suport, monitorizarea căsuțelor poștale partajate și căsuțele poștale de aprobare.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 0 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare `imap` care conține serverul, datele de autentificare, căsuța poștală și setările SSL |
| `pollIntervalMinutes` | Integer | Cât de des verifică Heym căsuța poștală pentru emailuri noi |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Salvează fiecare atașament în Heym Drive al proprietarului workflow-ului în timpul execuției. Dezactivat implicit |

## Ghid de configurare

### 1. Creați o acreditare `imap`

1. Accesați **Settings → Credentials → New Credential**
2. Selectați tipul **IMAP Email Inbox**
3. Introduceți:
   - **IMAP Host** (de exemplu `imap.gmail.com`)
   - **IMAP Port** (`993` pentru SSL/TLS la majoritatea furnizorilor)
   - **Username / Email**
   - **Password / App Password**
   - Opțional **Mailbox** (implicit: `INBOX`)
4. Lăsați **Use SSL / TLS** activat, cu excepția cazului în care serverul dvs. de email necesită explicit IMAP fără SSL
5. Salvați acreditarea

### 2. Adăugați nodul în workflow-ul dvs.

1. Trageți **IMAP Trigger** pe canvas
2. Selectați nodul pentru a deschide panoul Properties
3. Alegeți acreditarea `imap`
4. Setați **Poll Interval (Minutes)** cu o valoare întreagă precum `1`, `5` sau `15`
5. Activați **Download attachments to Drive** când un nod ulterior are nevoie de fișierele atașate, nu doar de numele lor

## Semantica trigger-ului

- Prima interogare stabilește o linie de referință a conținutului actual al căsuței poștale și **nu** reia emailurile mai vechi.
- Interogările ulterioare declanșează o dată pentru fiecare mesaj al cărui UID IMAP este mai nou decât cursorul salvat.
- Dacă `UIDVALIDITY` al căsuței poștale se modifică, Heym resetează cursorul și stabilește din nou linia de referință pentru a evita procesarea duplicată.
- Direcționarea triggerului către o altă căsuță poștală (credențială, host, nume de utilizator sau folder) stabilește o nouă linie de bază, astfel încât mesajele existente din acea căsuță să nu fie executate.
- Fiecare email nou pornește o execuție separată a workflow-ului cu `trigger_source = "imap"`.

## Câmpuri de ieșire

După ce nodul se declanșează, nodurile din aval pot accesa:

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.email` | Payload complet al emailului analizat |
| `$nodeLabel.email.subject` | Subiect decodat |
| `$nodeLabel.email.from` | Antetul `From` brut |
| `$nodeLabel.email.fromAddresses` | Lista expeditorilor analizată |
| `$nodeLabel.email.toAddresses` | Lista destinatarilor analizată |
| `$nodeLabel.email.ccAddresses` | Lista CC analizată |
| `$nodeLabel.email.replyToAddresses` | Lista reply-to analizată |
| `$nodeLabel.email.text` | Corpul în text simplu |
| `$nodeLabel.email.html` | Corpul HTML |
| `$nodeLabel.email.attachments` | Matrice de metadate ale atașamentelor (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Obiect de anteturi decodate |
| `$nodeLabel.email.uid` | UID IMAP pentru deduplicare sau jurnalizare |
| `$nodeLabel.attachments` | Un element per atașament, în ordinea e-mailului (vezi mai jos) |
| `$nodeLabel.file_ids` | ID-uri de fișier Drive ale atașamentelor salvate; `[]` când opțiunea este dezactivată |
| `$nodeLabel.triggered_at` | Marcaj temporal ISO pentru execuția workflow-ului |

## Atașamente în Heym Drive

Cu **Download attachments to Drive** activat, fiecare atașament este salvat în [Drive](../tabs/drive-tab.md) al proprietarului workflow-ului, cu IMAP Trigger ca sursă. Fiecare element din `$nodeLabel.attachments` are:

| Câmp | Descriere |
|-------|-------------|
| `id` | ID de fișier Drive, sau `null` când fișierul nu a fost salvat |
| `filename` | Numele fișierului atașat |
| `content_type` | Tip MIME, de exemplu `application/pdf` |
| `size_bytes` | Dimensiune în octeți |
| `download_url` | Link de descărcare Drive, sau `null` când fișierul nu a fost salvat |
| `skipped_reason` | `null` pentru un fișier salvat, altfel `too_large`, `too_many` sau `unavailable` |

`$nodeLabel.file_ids` are aceeași formă ca `file_ids` ale nodului Slack. Puneți-le într-un mesaj de utilizator al unui nod [Agent](./agent-node.md) și agentul deschide fișierele cu analiză de fișiere, sau transmiteți-le unui nod [Converter](./converter-node.md) sau [Drive](./drive-node.md).

Cu opțiunea dezactivată, `$nodeLabel.attachments` conține aceleași metadate ca `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), astfel încât expresiile care citesc `attachments` funcționează în ambele moduri. `email.attachments` nu se schimbă niciodată.

**Limite:**

- Un atașament mai mare decât limita de dimensiune a fișierelor Drive este omis cu `too_large`; celelalte sunt totuși salvate.
- Se salvează cel mult 10 atașamente per e-mail. Restul sunt listate cu `too_many`.
- Heym preia din nou e-mailul la pornirea execuției. Dacă a fost șters sau mutat, sau căsuța a fost reconstruită (`UIDVALIDITY` modificat), nu se salvează nimic și fiecare element este `unavailable`. Execuția continuă cu textul e-mailului.
- O eroare de stocare, cum ar fi un disc plin, face pasul să eșueze și nu lasă fișiere parțiale.
- E-mailul rămâne necitit: Heym deschide căsuța doar pentru citire.
- Aceste execuții rămân pe [instanța principală](../reference/cluster.md), unde se află fișierele Drive.

## Exemplu de workflow

**Email de suport primit → rezumare → rutare**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** etichetă: `supportInbox`
- **LLM** mesaj utilizator: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Căsuța de facturi → citirea PDF-ului → înregistrare**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Eticheta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** activat
- Mesaj de utilizator **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** inserează un rând per factură

## Note

- Mulți furnizori cer o **parolă de aplicație** pentru accesul IMAP în locul parolei contului principal.
- Conținutul atașamentelor nu ajunge niciodată în intrarea workflow-ului sau în istoricul execuțiilor; doar metadatele. Activați **Download attachments to Drive** pentru a lucra cu fișierele în sine.
- Imaginile inline cu nume de fișier, cum ar fi un logo de semnătură, contează ca atașamente.
- Folosiți [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) sau [DataTable](./datatable-node.md) în aval pentru a direcționa sau înregistra e-mailuri noi.

## Resurse conexe

- [Triggers](../reference/triggers.md) – Prezentare generală a tuturor punctelor de intrare în workflow
- [Third-Party Integrations](../reference/integrations.md) – Configurarea acreditării IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Adăugarea și gestionarea acreditărilor `imap`
- [Send Email](./send-email-node.md) – Răspundeți sau redirecționați mesajele primite
