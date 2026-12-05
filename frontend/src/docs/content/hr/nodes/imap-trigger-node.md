# IMAP Trigger

Čvor **IMAP Trigger** provjerava poštanski sandučić e-pošte u fiksnom intervalu i pokreće workflow jednom za svaku novootkrivenu poruku. Riječ je o trigger čvoru bez ulaza, namijenjenom automatizaciji dolazne e-pošte kao što su trijaža korisničke podrške, praćenje zajedničkih poštanskih sandučića i sandučića za odobrenja.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 0 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` vjerodajnica koja sadrži poslužitelj, podatke za prijavu, poštanski sandučić i SSL postavke |
| `pollIntervalMinutes` | Integer | Koliko često Heym provjerava poštanski sandučić za novu e-poštu |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Sprema svaki privitak u Heym Drive vlasnika workflowa tijekom izvršavanja. Zadano isključeno |

## Vodič za postavljanje

### 1. Izradite `imap` vjerodajnicu

1. Idite na **Settings → Credentials → New Credential**
2. Odaberite tip **IMAP Email Inbox**
3. Unesite:
   - **IMAP Host** (na primjer `imap.gmail.com`)
   - **IMAP Port** (`993` za SSL/TLS kod većine pružatelja usluga)
   - **Username / Email**
   - **Password / App Password**
   - Neobavezno **Mailbox** (zadano: `INBOX`)
4. Ostavite **Use SSL / TLS** omogućeno, osim ako vaš poslužitelj e-pošte izričito zahtijeva IMAP bez SSL-a
5. Spremite vjerodajnicu

### 2. Dodajte čvor u svoj workflow

1. Povucite **IMAP Trigger** na platno
2. Odaberite čvor kako biste otvorili ploču Properties
3. Odaberite svoju `imap` vjerodajnicu
4. Postavite **Poll Interval (Minutes)** na cjelobrojnu vrijednost poput `1`, `5` ili `15`
5. Uključite **Download attachments to Drive** kada kasniji čvor treba priložene datoteke, a ne samo njihova imena

## Semantika triggera

- Prva provjera uspostavlja osnovnu razinu trenutnog sadržaja poštanskog sandučića i **ne** reproducira stariju e-poštu.
- Kasnije provjere pokreću se jednom po poruci čiji je IMAP UID noviji od spremljenog kursora.
- Ako se `UIDVALIDITY` poštanskog sandučića promijeni, Heym resetira kursor i ponovno uspostavlja osnovnu razinu kako bi se izbjeglo dvostruko procesuiranje.
- Usmjeravanje triggera na drugi poštanski sandučić (vjerodajnica, host, korisničko ime ili mapa) uspostavlja novu osnovnu liniju pa se postojeće poruke u tom sandučiću ne pokreću.
- Svaka nova e-pošta pokreće zasebno izvršavanje workflowa s `trigger_source = "imap"`.

## Izlazna polja

Nakon što se čvor aktivira, nizvodni čvorovi mogu pristupiti:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email` | Potpuni parsirani payload e-pošte |
| `$nodeLabel.email.subject` | Dekodirani naslov |
| `$nodeLabel.email.from` | Sirovi `From` header |
| `$nodeLabel.email.fromAddresses` | Parsirani popis pošiljatelja |
| `$nodeLabel.email.toAddresses` | Parsirani popis primatelja |
| `$nodeLabel.email.ccAddresses` | Parsirani CC popis |
| `$nodeLabel.email.replyToAddresses` | Parsirani reply-to popis |
| `$nodeLabel.email.text` | Tijelo u običnom tekstu |
| `$nodeLabel.email.html` | HTML tijelo |
| `$nodeLabel.email.attachments` | Polje metapodataka o privicima (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekodirani objekt zaglavlja |
| `$nodeLabel.email.uid` | IMAP UID za deduplikaciju ili bilježenje |
| `$nodeLabel.attachments` | Jedna stavka po privitku, redoslijedom e-pošte (vidi dolje) |
| `$nodeLabel.file_ids` | ID-ovi Drive datoteka spremljenih privitaka; `[]` kada je prekidač isključen |
| `$nodeLabel.triggered_at` | ISO vremenska oznaka izvršavanja workflowa |

## Privici u Heym Drive

S uključenim **Download attachments to Drive**, svaki se privitak sprema u [Drive](../tabs/drive-tab.md) vlasnika workflowa, s IMAP Triggerom kao izvorom. Svaka stavka u `$nodeLabel.attachments` ima:

| Polje | Opis |
|-------|-------------|
| `id` | ID Drive datoteke, ili `null` kada datoteka nije spremljena |
| `filename` | Naziv datoteke privitka |
| `content_type` | MIME vrsta, na primjer `application/pdf` |
| `size_bytes` | Veličina u bajtovima |
| `download_url` | Veza za preuzimanje s Drivea, ili `null` kada datoteka nije spremljena |
| `skipped_reason` | `null` za spremljenu datoteku, inače `too_large`, `too_many` ili `unavailable` |

`$nodeLabel.file_ids` ima isti oblik kao `file_ids` čvora Slack. Stavite ih u korisničku poruku čvora [Agent](./agent-node.md) i agent otvara datoteke analizom datoteka, ili ih proslijedite čvoru [Converter](./converter-node.md) ili [Drive](./drive-node.md).

Kada je prekidač isključen, `$nodeLabel.attachments` sadrži iste metapodatke kao `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), pa izrazi koji čitaju `attachments` rade u oba načina. `email.attachments` nikad se ne mijenja.

**Ograničenja:**

- Privitak veći od ograničenja veličine datoteke na Driveu preskače se s `too_large`; ostali se ipak spremaju.
- Sprema se najviše 10 privitaka po e-pošti. Ostali se navode s `too_many`.
- Heym ponovno dohvaća e-poštu kad izvršavanje počne. Ako je obrisana ili premještena, ili je poštanski sandučić ponovno izgrađen (`UIDVALIDITY` se promijenio), ništa se ne sprema i svaka je stavka `unavailable`. Izvršavanje nastavlja s tekstom e-pošte.
- Pogreška pohrane, poput punog diska, uzrokuje neuspjeh koraka i ne ostavlja djelomične datoteke.
- E-pošta ostaje nepročitana: Heym otvara sandučić samo za čitanje.
- Ta izvršavanja ostaju na [glavnoj instanci](../reference/cluster.md), gdje se nalaze Drive datoteke.

## Primjer workflowa

**Dolazna e-pošta podrške → sažmi → usmjeri**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Oznaka **IMAP Trigger**: `supportInbox`
- Korisnička poruka **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Sandučić računa → čitanje PDF-a → bilježenje**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Oznaka **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** uključeno
- Korisnička poruka **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** umeće jedan redak po računu

## Napomene

- Mnogi pružatelji usluga za IMAP pristup traže **lozinku aplikacije** umjesto lozinke glavnog računa.
- Sadržaj privitaka nikad ne ulazi u ulaz workflowa ni povijest izvršavanja; samo metapodaci. Uključite **Download attachments to Drive** za rad sa samim datotekama.
- Ugrađene slike s nazivom datoteke, poput logotipa u potpisu, računaju se kao privici.
- Upotrijebite [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ili [DataTable](./datatable-node.md) nizvodno za usmjeravanje ili bilježenje nove e-pošte.

## Povezano

- [Triggers](../reference/triggers.md) – Pregled svih ulaznih točaka workflowa
- [Third-Party Integrations](../reference/integrations.md) – Postavljanje `imap` vjerodajnice
- [Credentials Tab](../tabs/credentials-tab.md) – Dodavanje i upravljanje `imap` vjerodajnicama
- [Send Email](./send-email-node.md) – Odgovorite ili proslijedite dolazne poruke
