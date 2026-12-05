# Gmail Trigger

Vozlišče **Gmail Trigger** spremlja poštni predal Gmail ali Google Workspace prek Gmail API in zažene workflow enkrat za vsako novo e-pošto. Počne vse, kar počne [IMAP Trigger](./imap-trigger-node.md), z enakim izhodom `email`, in doda tisto, kar ima samo Gmail: zavihke prejetega predala (Primary, Promotions in ostale), oznake, vzdevke in dejanje, ki ga Heym izvede na e-pošti, ko se njeno izvajanje začne, na primer označitev kot prebrano.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 0 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poverilnica `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Kako pogosto Heym preveri predal. Najmanj in privzeto `1` |
| `gmailMailbox` | String | Katera pošta zažene izvajanje. Glejte [Poštni predali](#mailboxes). Privzeto `inbox` |
| `gmailLabelId` | String | ID oznake Gmail, ko je `gmailMailbox` nastavljen na `label`. `gmailLabelName` ohrani njeno prikazano ime |
| `gmailAliases` | String[] | Samo e-pošta, poslana ali dostavljena na enega od teh naslovov, zažene izvajanje. Prazno pomeni kateri koli naslov |
| `gmailAfterAction` | String | Kaj Heym naredi z e-pošto, ko se njeno izvajanje začne. Glejte [Ko se izvajanje začne](#after-the-run-starts). Privzeto `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Shrani vsako priponko v Heym Drive lastnika workflowa med izvajanjem. Privzeto izklopljeno |

Ta polja vsebujejo navadne vrednosti, ne izrazov: poller jih prebere, preden obstaja kakršno koli izvajanje.

## Navodila za nastavitev

### 1. Ustvarite `gmail` poverilnico

1. V [Google Cloud Console](https://console.cloud.google.com) omogočite **Gmail API**.
2. Konfigurirajte zaslon za soglasje OAuth in ustvarite odjemalca OAuth **Web application**. Dodajte svoj Google račun kot testnega uporabnika, če je aplikacija v testnem načinu.
3. Registrirajte `https://your-heym-domain/api/credentials/gmail/oauth/callback` kot pooblaščeni redirect URI. Za lokalni razvoj uporabite izvor Heyma v svojem brskalniku z isto potjo.
4. Odprite **Dashboard → Credentials → New → Gmail (OAuth2)**, vnesite ime, **Client ID** in **Client Secret**, nato kliknite **Connect** in se prijavite z računom Gmail, ki ga želite spremljati.
5. Dovolite Heymu branje, pošiljanje in urejanje vaše pošte (`gmail.modify`). Poverilnica nato prikaže povezan naslov.

Tokeni so šifrirani v shrambi in se samodejno osvežijo. `gmail.modify` omogoča Heymu branje pošte, spreminjanje oznak in premikanje pošte v Smeti ter omogoča [Gmail Send](./gmail-send-node.md) pošiljanje z računa. Pošte ne more trajno izbrisati.

### 2. Dodajte vozlišče v svoj workflow

1. Povlecite **Gmail Trigger** na platno in izberite svojo poverilnico `gmail`.
2. Izberite **Mailbox**. Za **A label…** izberite eno od oznak računa s seznama.
3. Neobvezno navedite naslove pod **Only email sent to**. Lastni naslovi računa (primarni in njegovi vzdevki **Send mail as**) se prikažejo kot čipi, na katere lahko kliknete.
4. Izberite, kaj se zgodi **After the run starts**, in vklopite **Download attachments to Drive**, ko poznejše vozlišče potrebuje datoteke.

## Poštni predali

| `gmailMailbox` | Zažene izvajanje za |
|----------------|------------------|
| `inbox` | Vsako e-pošto v prejetem predalu, ne glede na zavihek |
| `primary` | E-pošto v prejetem predalu na zavihku **Primary**, torej ne v Social, Promotions, Updates ali Forums |
| `social`, `promotions`, `updates`, `forums` | E-pošto v prejetem predalu na tem zavihku |
| `important` | E-pošto, ki jo Gmail označi kot pomembno |
| `starred` | E-pošto, ki jo označite z zvezdico |
| `sent` | E-pošto, ki jo pošlje račun |
| `all` | Vso prejeto e-pošto, vključno z arhivirano (na primer pošto, ki jo filter Gmaila preskoči v prejetem predalu). Lastna poslana pošta računa je izpuščena |
| `label` | E-pošto z izbrano oznako |

Izvajanje se začne, ko e-pošta prispe v predal, pa tudi, ko je pozneje premaknjena ali označena vanj: označitev e-pošte z zvezdico zažene izvajanje `starred`, filter Gmaila, ki uporabi oznako, pa zažene izvajanje `label`. E-pošta, ki zapusti predal in se vrne, zažene novo izvajanje, kot sporočilo, premaknjeno nazaj v predal IMAP. Osnutki, Spam in Smeti nikoli ne zaženejo izvajanj.

## Vzdevki

Ko so naslovi navedeni v **Only email sent to** (`gmailAliases`), e-pošta zažene izvajanje le, ko je eden od njih med njenimi naslovi `To`, `Cc`, `Delivered-To`, `X-Original-To` ali `X-Forwarded-To`. Ujemanje ne upošteva velikih in malih črk, pri naslovih `gmail.com` pa ne upošteva pik, ki jih Gmail ne upošteva, zato `jane.doe@gmail.com` ustreza `janedoe@gmail.com`.

Uporabite ga za:

- vzdevek **Send mail as** ali vzdevek Google Workspace, kot je `sales@example.com`,
- naslov plus, kot je `me+invoices@gmail.com`. Naslov plus ustreza le samemu sebi: `me@gmail.com` ne ustreza pošti, poslani na `me+invoices@gmail.com`, in obratno.

## Ko se izvajanje začne

| `gmailAfterAction` | Učinek v Gmailu |
|--------------------|-----------------|
| `none` | Nič. E-pošta ostane taka, kot je (privzeto) |
| `markRead` | Označi e-pošto kot prebrano |
| `archive` | Odstrani jo iz prejetega predala |
| `markReadAndArchive` | Oboje |
| `trash` | Premakne jo v Smeti, kjer jo Gmail hrani 30 dni |

Heym dejanje izvede, ko se izvajanje e-pošte začne, ne glede na izid izvajanja, tudi ko izvajanje čaka na človeški pregled ali se izvaja na drugi [instanci](../reference/cluster.md). Če se izvajanje sploh ni moglo začeti, e-pošta ostane nedotaknjena. Dejanje, ki ga Gmail zavrne, se zabeleži in naslednja e-pošta se vseeno izvede. Heym pošte nikoli ne izbriše trajno.

Trigger, katerega dejanje premakne e-pošto iz predala (arhiviranje, Smeti), lahko povzroči, da jo drug Gmail Trigger v istem predalu zgreši, če ta preveri pozneje. Takim workflowom dajte isti trigger ali namesto tega uporabite `markRead`.

## Semantika triggerja

- Prvo preverjanje zabeleži, kje je predal, in **ne** predvaja starejše e-pošte.
- Vsaka nova e-pošta zažene ločeno izvajanje s `trigger_source = "gmail"`, največ enkrat, tudi na namestitvah z več delavci in več instancami.
- Eno preverjanje obdela največ 50 e-poštnih sporočil; ostala se izvedejo ob naslednjem preverjanju.
- Ko je poverilnica znova povezana z drugim Google računom ali Gmail ne hrani več zgodovine predala od zadnjega preverjanja (po približno tednu dni izklopa), trigger znova zabeleži, kje je predal, ne da bi zagnal izvajanja.
- Izklop in ponoven vklop triggerja se začne od predala, kakršen je takrat.

## Izhodna polja

Payload `email` ima enaka polja kot [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), brez IMAP `uid`, plus:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID sporočila Gmail |
| `$nodeLabel.email.threadId` | ID niti Gmail |
| `$nodeLabel.email.labelIds` | Oznake Gmail sporočila, na primer `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmailov kratek predogled telesa |
| `$nodeLabel.attachments` | En element na priponko, v vrstnem redu e-pošte |
| `$nodeLabel.file_ids` | ID-ji datotek Drive shranjenih priponk; `[]`, ko je stikalo izklopljeno |
| `$nodeLabel.triggered_at` | Časovna oznaka ISO za izvajanje workflowa |

## Priponke v Heym Drive

**Download attachments to Drive** deluje kot pri [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): enaka polja elementa `attachments` in enake vrednosti `skipped_reason`, največ 10 priponk na e-poštno sporočilo, vsaka v okviru omejitve velikosti datoteke Drive. Heym med izvajanjem znova pridobi e-pošto po njenem ID-ju Gmail, tako da je e-pošto, ki jo dejanje po izvajanju premakne v Smeti, še vedno mogoče prebrati. Ta izvajanja ostanejo na [glavni instanci](../reference/cluster.md), kjer so datoteke Drive.

## Primeri workflowov

**Prejeti predal Primary → povzemi → označi kot prebrano**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** oznaka `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** uporabniško sporočilo: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Oznaka računov → preberi PDF-je → arhiviraj**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** oznaka `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** uporabniško sporočilo: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Opombe

- Uporabite [IMAP Trigger](./imap-trigger-node.md) za ponudnike pošte, ki niso Gmail.
- Vsebina priponk nikoli ne pride v vhod workflowa ali zgodovino izvajanja; vstopijo le metapodatki.
- Workflow, ki spremlja `sent` in tudi pošilja e-pošto prek istega računa, znova zažene samega sebe. Najprej filtrirajte po prejemniku ali zadevi.

## Sorodno

- [Triggers](../reference/triggers.md): vsaka vstopna točka workflowa
- [Integracije Tretjih Oseb](../reference/integrations.md#gmail-oauth2): nastavitev poverilnice Gmail
- [Deljenje Poverilnic](../reference/credentials-sharing.md#gmail-mailbox-access): kaj omogoča deljenje poverilnice Gmail
- [Gmail Send](./gmail-send-node.md): odgovor z istega računa Gmail
- [Pošlji e-pošto](./send-email-node.md): odgovor ali posredovanje prejete e-pošte prek SMTP
