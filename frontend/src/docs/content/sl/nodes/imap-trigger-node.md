# IMAP Trigger

**IMAP Trigger** vozlišče preverja e-poštni predal v fiksnih intervalih in zažene workflow enkrat za vsako novo zaznano sporočilo. Je vozlišče brez vhodnih podatkov, zasnovano za avtomatizacijo prejetih e-pošt, kot so razporejanje podpore, spremljanje skupnih predalov in predali za odobritve.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 0 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` poverilnica, ki vsebuje nastavitve strežnika, prijave, predala in SSL |
| `pollIntervalMinutes` | Celo število | Kako pogosto Heym preverja predal za novo e-pošto |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Shrani vsako prilogo med izvajanjem v Heym Drive lastnika workflowa. Privzeto izklopljeno |

## Navodila za nastavitev

### 1. Ustvarite `imap` Poverilnico

1. Pojdite na **Nastavitve → Poverilnice → Nova poverilnica**
2. Izberite tip **IMAP Email Inbox**
3. Vnesite:
   - **IMAP Gostitelj** (na primer `imap.gmail.com`)
   - **IMAP Pristanišče** (`993` za SSL/TLS pri večini ponudnikov)
   - **Uporabniško ime / E-pošta**
   - **Geslo / Geslo za aplikacijo**
   - Neobvezno **Predal** (privzeto: `INBOX`)
4. Pustite **Uporabi SSL / TLS** omogočeno, razen če vaš strežnik za e-pošto izrecno zahteva ne-SSL IMAP
5. Shranite poverilnico

### 2. Dodajte Vozlišče v Vaš Workflow

1. Povlecite **IMAP Trigger** na platno
2. Izberite vozlišče, da odprete ploščo lastnosti
3. Izberite svojo `imap` poverilnico
4. Nastavite **Interval preverjanja (minute)** z celo število, kot je `1`, `5` ali `15`
5. Vklopite **Download attachments to Drive**, ko kasnejše vozlišče potrebuje priložene datoteke, ne le njihova imena

## Semantika Triggerja

- Prvo preverjanje vzpostavi osnovno stanje trenutne vsebine predala in **ne** predvaja starejše e-pošte.
- Kasnejša preverjanja sprožijo enkrat na sporočilo, katerega IMAP UID je novejši od shranjenega kazalca.
- Če se `UIDVALIDITY` predala spremeni, Heym ponastavi kazalec in ponovno vzpostavi osnovno stanje, da se izogne podvajanju obdelave.
- Usmeritev triggerja na drugo poštno nabiralnik (poverilnica, host, uporabniško ime ali mapa) vzpostavi novo izhodišče, tako da se obstoječa sporočila v tem nabiralniku ne izvedejo.
- Vsaka nova e-pošta zažene ločeno izvajanje workflow z `trigger_source = "imap"`.

## Izhodne Polja

Po sprožitvi vozlišča lahko spodnja vozlišča dostopajo do:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email` | Polno razčlenjen payload e-pošte |
| `$nodeLabel.email.subject` | Dekodiran predmet |
| `$nodeLabel.email.from` | Neobdelana glava `From` |
| `$nodeLabel.email.fromAddresses` | Razčlenjen seznam pošiljateljev |
| `$nodeLabel.email.toAddresses` | Razčlenjen seznam prejemnikov |
| `$nodeLabel.email.ccAddresses` | Razčlenjen seznam CC |
| `$nodeLabel.email.replyToAddresses` | Razčlenjen seznam za odgovor |
| `$nodeLabel.email.text` | Besedilo telesa |
| `$nodeLabel.email.html` | HTML telo |
| `$nodeLabel.email.attachments` | Množica metapodatkov o priponkah (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekodiran objekt glave |
| `$nodeLabel.email.uid` | IMAP UID za preprečevanje podvajanja ali beleženje |
| `$nodeLabel.attachments` | En element na prilogo, v vrstnem redu e-pošte (glejte spodaj) |
| `$nodeLabel.file_ids` | ID-ji datotek Drive shranjenih prilog; `[]`, ko je stikalo izklopljeno |
| `$nodeLabel.triggered_at` | ISO časovna oznaka za izvajanje workflow |

## Priloge v Heym Drive

Z vklopljenim **Download attachments to Drive** se vsaka priloga shrani v [Drive](../tabs/drive-tab.md) lastnika workflowa, z IMAP Trigger kot virom. Vsak element v `$nodeLabel.attachments` ima:

| Polje | Opis |
|-------|-------------|
| `id` | ID datoteke Drive, ali `null`, ko datoteka ni bila shranjena |
| `filename` | Ime datoteke priloge |
| `content_type` | Vrsta MIME, na primer `application/pdf` |
| `size_bytes` | Velikost v bajtih |
| `download_url` | Povezava za prenos iz Drivea, ali `null`, ko datoteka ni bila shranjena |
| `skipped_reason` | `null` za shranjeno datoteko, sicer `too_large`, `too_many` ali `unavailable` |

`$nodeLabel.file_ids` ima enako obliko kot `file_ids` vozlišča Slack. Vstavite jih v uporabniško sporočilo vozlišča [Agent](./agent-node.md) in agent odpre datoteke z analizo datotek, ali jih posredujte vozlišču [Converter](./converter-node.md) ali [Drive](./drive-node.md).

Ko je stikalo izklopljeno, `$nodeLabel.attachments` vsebuje enake metapodatke kot `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), zato izrazi, ki berejo `attachments`, delujejo v obeh načinih. `email.attachments` se nikoli ne spremeni.

**Omejitve:**

- Priloga, večja od omejitve velikosti datoteke v Driveu, se preskoči z `too_large`; ostale se vseeno shranijo.
- Na e-pošto se shrani največ 10 prilog. Ostale so navedene s `too_many`.
- Heym ob začetku izvajanja znova pridobi e-pošto. Če je bila izbrisana ali premaknjena, ali je bil nabiralnik znova zgrajen (`UIDVALIDITY` se je spremenil), se nič ne shrani in vsak element je `unavailable`. Izvajanje se nadaljuje z besedilom e-pošte.
- Napaka shranjevanja, kot je poln disk, povzroči neuspeh koraka in ne pusti delnih datotek.
- E-pošta ostane neprebrana: Heym odpre nabiralnik samo za branje.
- Ta izvajanja ostanejo na [glavni instanci](../reference/cluster.md), kjer so datoteke Drive.

## Primer Workflow

**Prejeta podpora e-pošta → povzetek → usmeritev**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** oznaka: `supportInbox`
- **LLM** uporabniška sporočila: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Pogoji**: `$supportInbox.email.subject.lower().contains("urgent")`

**Nabiralnik računov → branje PDF → beleženje**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Oznaka **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** vklopljeno
- Uporabniško sporočilo **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** vstavi eno vrstico na račun

## Opombe

- Mnogi ponudniki za dostop IMAP zahtevajo **geslo aplikacije** namesto gesla glavnega računa.
- Vsebina prilog nikoli ne pride v vhod workflowa ali zgodovino izvajanj; samo metapodatki. Vklopite **Download attachments to Drive**, da delate s samimi datotekami.
- Vgrajene slike z imenom datoteke, kot je logotip v podpisu, štejejo kot priloge.
- Uporabite [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ali [DataTable](./datatable-node.md) naprej v toku za usmerjanje ali beleženje novih e-poštnih sporočil.

## Sorodno

- [Triggers](../reference/triggers.md) – Pregled vseh vstopnih točk workflow
- [Third-Party Integrations](../reference/integrations.md) – Nastavitev `imap` poverilnice
- [Credentials Tab](../tabs/credentials-tab.md) – Dodajte in upravljajte `imap` poverilnice
- [Send Email](./send-email-node.md) – Odgovorite ali posredujte prejeta sporočila
