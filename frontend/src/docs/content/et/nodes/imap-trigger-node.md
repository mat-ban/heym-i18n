# IMAP Trigger

**IMAP Trigger** node küsitleb e-posti postkasti kindla intervalliga ja käivitab workflow ühe korra iga vastuvõetud uue sõnumi kohta. See on null-sisendiga trigger node, mis on mõeldud sissetuleva e-posti automatiseerimiseks, nagu tugipäringute triaaž, jagatud postkastide jälgimine ja kinnituspostkastid.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 0 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` mandaat, mis sisaldab serveri, sisselogimise, postkasti ja SSL-i seadeid |
| `pollIntervalMinutes` | Täisarv | Kui tihti Heym postkasti uue e-posti suhtes kontrollib |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Salvestab käivitamise ajal iga manuse workflow omaniku Heym Drive'i. Vaikimisi väljas |

## Seadistusjuhend

### 1. Looge `imap` mandaat

1. Minge jaotisse **Settings → Credentials → New Credential**
2. Valige tüübiks **IMAP Email Inbox**
3. Sisestage:
   - **IMAP Host** (näiteks `imap.gmail.com`)
   - **IMAP Port** (`993` SSL/TLS jaoks enamikel teenusepakkujatel)
   - **Username / Email**
   - **Password / App Password**
   - Valikuline **Mailbox** (vaikimisi: `INBOX`)
4. Jätke **Use SSL / TLS** lubatuks, välja arvatud juhul, kui teie meiliserver nõuab selgelt mitte-SSL IMAP-i
5. Salvestage mandaat

### 2. Lisage node oma workflow'sse

1. Lohistage **IMAP Trigger** lõuendile
2. Valige node, et avada Properties paneel
3. Valige oma `imap` mandaat
4. Määrake **Poll Interval (Minutes)** täisarvulise väärtusega, näiteks `1`, `5` või `15`
5. Lülitage sisse **Download attachments to Drive**, kui hilisem sõlm vajab manustatud faile, mitte ainult nende nimesid

## Triggeri semantika

- Esimene küsitlus loob baasjoone postkasti praegusest sisust ega **taasesita** vanemat e-posti.
- Hilisemad küsitlused käivitavad ühe korra iga sõnumi kohta, mille IMAP UID on salvestatud kursorist uuem.
- Kui postkasti `UIDVALIDITY` muutub, lähtestab Heym kursori ja loob baasjoone uuesti, et vältida duplikeeritud töötlemist.
- Triggeri suunamine teisele postkastile (credential, host, kasutajanimi või kaust) loob uue baasjoone, nii et selle postkasti olemasolevaid kirju ei käivitata.
- Iga uus e-kiri käivitab eraldi workflow käivituse, mille `trigger_source = "imap"`.

## Väljundväljad

Pärast node'i käivitumist saavad allavoolu node'id juurde pääseda järgmisele:

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.email` | Täielik parsitud e-posti payload |
| `$nodeLabel.email.subject` | Dekodeeritud teema |
| `$nodeLabel.email.from` | Töötlemata `From` päis |
| `$nodeLabel.email.fromAddresses` | Parsitud saatjate nimekiri |
| `$nodeLabel.email.toAddresses` | Parsitud adressaatide nimekiri |
| `$nodeLabel.email.ccAddresses` | Parsitud CC nimekiri |
| `$nodeLabel.email.replyToAddresses` | Parsitud vastamisaadresside nimekiri |
| `$nodeLabel.email.text` | Lihttekstina sisu |
| `$nodeLabel.email.html` | HTML sisu |
| `$nodeLabel.email.attachments` | Manuste metaandmete massiiv (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekodeeritud päiste objekt |
| `$nodeLabel.email.uid` | IMAP UID duplikaatide tuvastamiseks või logimiseks |
| `$nodeLabel.attachments` | Üks üksus manuse kohta e-kirja järjekorras (vt allpool) |
| `$nodeLabel.file_ids` | Salvestatud manuste Drive-faili ID-d; `[]`, kui lüliti on väljas |
| `$nodeLabel.triggered_at` | Workflow käivituse ISO ajatempel |

## Manused Heym Drive'is

Kui **Download attachments to Drive** on sisse lülitatud, salvestatakse iga manus workflow omaniku [Drive'i](../tabs/drive-tab.md), allikaks IMAP Trigger. Igal üksusel `$nodeLabel.attachments` sees on:

| Väli | Kirjeldus |
|-------|-------------|
| `id` | Drive-faili ID või `null`, kui faili ei salvestatud |
| `filename` | Manuse failinimi |
| `content_type` | MIME-tüüp, näiteks `application/pdf` |
| `size_bytes` | Suurus baitides |
| `download_url` | Drive'i allalaadimislink või `null`, kui faili ei salvestatud |
| `skipped_reason` | `null` salvestatud faili puhul, muidu `too_large`, `too_many` või `unavailable` |

`$nodeLabel.file_ids` on sama kujuga nagu Slacki sõlme `file_ids`. Pange need [Agent](./agent-node.md) sõlme kasutajasõnumisse ja agent avab failid failianalüüsiga, või edastage need [Converter](./converter-node.md) või [Drive](./drive-node.md) sõlmele.

Kui lüliti on väljas, sisaldab `$nodeLabel.attachments` samu metaandmeid nagu `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), seega `attachments`-i lugevad avaldised töötavad mõlemas režiimis. `email.attachments` ei muutu kunagi.

**Piirangud:**

- Drive'i failisuuruse piirist suurem manus jäetakse vahele märkega `too_large`; ülejäänud siiski salvestatakse.
- Ühe e-kirja kohta salvestatakse kuni 10 manust. Ülejäänud loetletakse märkega `too_many`.
- Heym toob e-kirja käivituse alguses uuesti. Kui see on kustutatud või teisaldatud või postkast on ümber ehitatud (`UIDVALIDITY` muutus), ei salvestata midagi ja iga üksus on `unavailable`. Käivitus jätkub e-kirja tekstiga.
- Salvestustõrge, näiteks täis ketas, põhjustab sammu nurjumise ega jäta osalisi faile.
- E-kiri jääb lugemata: Heym avab postkasti ainult lugemiseks.
- Need käivitused jäävad [põhiinstansile](../reference/cluster.md), kus asuvad Drive-failid.

## Näidis-workflow

**Sissetulev tugie-kiri → kokkuvõte → marsruutimine**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** silt: `supportInbox`
- **LLM** kasutaja sõnum: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Arvete postkast → PDF-i lugemine → logimine**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** silt: `invoiceInbox`, **Download attachments to Drive** sees
- **Agent** kasutajasõnum: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** lisab ühe rea arve kohta

## Märkused

- Paljud pakkujad nõuavad IMAP-i juurdepääsuks **rakenduse parooli** peakonto parooli asemel.
- Manuste sisu ei jõua kunagi workflow'i sisendisse ega käivituste ajalukku; ainult metaandmed. Lülitage sisse **Download attachments to Drive**, et töötada failide endiga.
- Failinimega manustatud pildid, näiteks allkirja logo, loetakse manusteks.
- Kasutage allavoolu [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) või [DataTable](./datatable-node.md) sõlme uute e-kirjade suunamiseks või logimiseks.

## Seotud

- [Triggers](../reference/triggers.md) – Ülevaade kõigist workflow sisendpunktidest
- [Third-Party Integrations](../reference/integrations.md) – IMAP mandaadi seadistamine
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` mandaatide lisamine ja haldamine
- [Send Email](./send-email-node.md) – Vastake või edastage sissetulevaid sõnumeid
