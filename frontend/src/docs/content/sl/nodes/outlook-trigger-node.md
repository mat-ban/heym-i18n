# Outlook Trigger

Vozlišče **Outlook Trigger** spremlja poštni predal Outlook.com ali Microsoft 365 (poslovni ali šolski) prek Microsoft Graph in zažene workflow enkrat za vsako novo e-pošto. Počne vse, kar počne [IMAP Trigger](./imap-trigger-node.md), z enakim izhodom `email`, in doda tisto, kar ima Outlook: prejeti predal Focused in Other, mape pošte, označeno e-pošto, vzdevke in dejanje, ki ga Heym izvede na e-pošti, ko se njeno izvajanje začne, na primer označitev kot prebrano.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 0 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poverilnica `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Kako pogosto Heym preveri predal. Najmanj in privzeto `1` |
| `outlookMailbox` | String | Katera pošta zažene izvajanje. Glejte [Poštni predali](#mailboxes). Privzeto `inbox` |
| `outlookFolderId` | String | ID mape pošte, ko je `outlookMailbox` nastavljen na `folder`. `outlookFolderName` ohrani njeno pot, kot je `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Izvajanje zažene le označena e-pošta v predalu. Glejte [Označena e-pošta](#flagged-email). Privzeto izklopljeno |
| `outlookAliases` | String[] | Samo e-pošta, poslana ali dostavljena na enega od teh naslovov, zažene izvajanje. Prazno pomeni kateri koli naslov |
| `outlookAfterAction` | String | Kaj Heym naredi z e-pošto, ko se njeno izvajanje začne. Glejte [Ko se izvajanje začne](#after-the-run-starts). Privzeto `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Shrani vsako priponko v Heym Drive lastnika workflowa med izvajanjem. Privzeto izklopljeno |

Ta polja vsebujejo navadne vrednosti, ne izrazov: poller jih prebere, preden obstaja kakršno koli izvajanje.

## Navodila za nastavitev

### 1. Ustvarite `outlook` poverilnico

1. V [Microsoft Entra admin center](https://entra.microsoft.com) odprite **App registrations → New registration**. Pod **Supported account types** izberite račune, ki se morajo povezati: katero koli organizacijo in osebne Microsoft račune ali samo svojo organizacijo.
2. Dodajte redirect URI **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Za lokalni razvoj uporabite izvor Heyma v svojem brskalniku z isto potjo.
3. Pod **API permissions** dodajte delegirana dovoljenja Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` in `offline_access`. Če vaša organizacija uporabnikom ne dovoli soglasja za aplikacije, skrbnik klikne **Grant admin consent**.
4. Pod **Certificates & secrets** ustvarite client secret in kopirajte njegovo **Value**.
5. Odprite **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, vnesite ime, **Application (client) ID**, client secret in **Tenant**, nato kliknite **Connect** in se prijavite s predalom, ki ga želite spremljati.

| Tenant | Kdo se lahko poveže |
|--------|-----------------|
| `common` (privzeto) | Poslovni, šolski in osebni Microsoft računi |
| `organizations` | Kateri koli poslovni ali šolski račun |
| `consumers` | Samo računi Outlook.com, Hotmail in Live |
| ID najemnika ali domena, kot je `contoso.com` | Računi te ene organizacije |

Tokeni so šifrirani v shrambi in se samodejno osvežijo. `Mail.ReadWrite` omogoča Heymu branje pošte, označevanje kot prebrano in premikanje med mapami, `Mail.Send` pa omogoča [Outlook Send](./outlook-send-node.md) pošiljanje iz predala. Heym pošte nikoli ne izbriše trajno. Poverilnica po povezavi prikaže povezan naslov.

### 2. Dodajte vozlišče v svoj workflow

1. Povlecite **Outlook Trigger** na platno in izberite svojo poverilnico `outlook`.
2. Izberite **Mailbox**. Za **A folder…** izberite eno od map računa s seznama; gnezdene mape prikažejo svojo pot.
3. Vklopite **Flagged email only**, da se izvajanja začnejo le za e-pošto, ki jo označite.
4. Neobvezno navedite naslove pod **Only email sent to**. Lastni naslovi računa (primarni in njegovi vzdevki) se prikažejo kot čipi, na katere lahko kliknete.
5. Izberite, kaj se zgodi **After the run starts**, in vklopite **Download attachments to Drive**, ko poznejše vozlišče potrebuje datoteke.

### Exchange Server (on-premises)

Za organizacijo, ki uporablja lastni Exchange Server namesto Microsoft 365, v poverilnici `outlook` izberite **Sign in with → Exchange Server (on-premises)** in vnesite e-poštni naslov ter geslo Windows; uporabniško ime (prazno se prijavi z e-poštnim naslovom) in strežnik sta neobvezna. Heym bere predal prek Exchange Web Services; glejte [prijavo v Exchange Server](../reference/integrations.md#exchange-server-on-premises). Deluje vsak predal razen **Focused** in **Other**, ki jih Exchange Server nima. Če Exchange zavrne geslo, trigger preneha preverjati, dokler se poverilnica ne posodobi.

## Poštni predali

| `outlookMailbox` | Zažene izvajanje za |
|------------------|------------------|
| `inbox` | Vsako e-pošto, prejeto v prejetem predalu |
| `focused` | E-pošto v prejetem predalu v **Focused** |
| `other` | E-pošto v prejetem predalu v **Other** |
| `important` | E-pošto, označeno z visoko pomembnostjo, v kateri koli mapi, ki prejema pošto |
| `sent` | E-pošto, ki jo pošlje račun (Sent Items) |
| `all` | Vso prejeto e-pošto, vključno z arhivirano in razvrščeno v mape. Sent Items, Drafts, Deleted Items, Junk Email in Outbox so izpuščeni |
| `folder` | E-pošto v izbrani mapi, na primer tisti, v katero pravilo Outlooka razvrsti pošto |

Izvajanje se začne, ko e-pošta prispe v predal. Pošta, ki jo pravilo Outlooka razvrsti v mapo, šteje za to mapo. Ročno premikanje starejše e-pošte v mapo ne zažene izvajanja; uporabite **Flagged email only**, ko želite sami izbrati starejšo e-pošto.

## Označena e-pošta

Ko je vklopljen **Flagged email only** (`outlookFlaggedOnly`), zažene izvajanje le označena e-pošta v izbranem predalu:

- Označitev e-pošte zažene njeno izvajanje ob naslednjem preverjanju, ne glede na to, kako stara je e-pošta.
- E-pošta, ki prispe že označena (na primer s pravilom), prav tako zažene izvajanje.
- E-pošta, ki je bila označena pred vklopom triggerja, ne zažene izvajanj.
- Odstranitev oznake z e-pošte in ponovna označitev zaženeta drugo izvajanje. Označitev oznake kot dokončane šteje kot odstranitev oznake.

Kombinira se z vsakim predalom: **Inbox** plus **Flagged email only** se odziva na oznake v prejetem predalu, **All mail** na oznake kjer koli. Trigger spremlja do 1.000 označenih e-poštnih sporočil na predal.

## Vzdevki

Ko so naslovi navedeni v **Only email sent to** (`outlookAliases`), e-pošta zažene izvajanje le, ko je eden od njih med njenimi naslovi `To`, `Cc`, `Delivered-To`, `X-Original-To` ali `X-Forwarded-To`. Ujemanje ne upošteva velikih in malih črk.

Uporabite ga za:

- vzdevek Microsoft 365 (dodaten naslov predala), kot je `sales@contoso.com`,
- naslov plus, kot je `me+invoices@contoso.com`. Naslov plus ustreza le samemu sebi.

## Ko se izvajanje začne

| `outlookAfterAction` | Učinek v Outlooku |
|----------------------|-------------------|
| `none` | Nič. E-pošta ostane taka, kot je (privzeto) |
| `markRead` | Označi e-pošto kot prebrano |
| `archive` | Premakne jo v mapo Archive |
| `markReadAndArchive` | Oboje |
| `delete` | Premakne jo v Deleted Items, kjer ostane obnovljiva |

Heym dejanje izvede, ko se izvajanje e-pošte začne, ne glede na izid izvajanja, tudi ko izvajanje čaka na človeški pregled ali se izvaja na drugi [instanci](../reference/cluster.md). Če se izvajanje sploh ni moglo začeti, e-pošta ostane nedotaknjena. Dejanje, ki ga Outlook zavrne (na primer **Archive** na predalu brez mape Archive), se zabeleži in naslednja e-pošta se vseeno izvede. Heym pošte nikoli ne izbriše trajno.

## Semantika triggerja

- Prvo preverjanje zabeleži, kje je predal, in **ne** predvaja starejše e-pošte.
- Vsaka nova e-pošta zažene ločeno izvajanje s `trigger_source = "outlook"`, največ enkrat, tudi na namestitvah z več delavci in več instancami.
- E-pošta, ki se pokaže v predalu do 10 minut po prejemu, vseeno zažene svoje izvajanje.
- Eno preverjanje obdela največ 50 e-poštnih sporočil; ostala se izvedejo ob naslednjem preverjanju.
- Sprememba računa, predala, mape ali **Flagged email only** znova zabeleži, kje je predal, ne da bi zagnala izvajanja.
- Izklop in ponoven vklop triggerja se začne od predala, kakršen je takrat.

## Izhodna polja

Payload `email` ima enaka polja kot [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), brez IMAP `uid`, plus:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.email.id` | ID sporočila Outlook (ostane enak, ko se e-pošta premika med mapami) |
| `$nodeLabel.email.conversationId` | ID pogovora Outlook |
| `$nodeLabel.email.folderId` | ID mape, v kateri je e-pošta |
| `$nodeLabel.email.categories` | Kategorije Outlook e-pošte, na primer `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ali `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ali `other` |
| `$nodeLabel.email.flagged` | Ali je e-pošta označena |
| `$nodeLabel.email.isRead` | Ali je bila e-pošta prebrana, ko jo je preverjanje videlo |
| `$nodeLabel.email.webLink` | Povezava, ki odpre e-pošto v Outlooku v spletu |
| `$nodeLabel.email.snippet` | Outlookov kratek predogled telesa |
| `$nodeLabel.attachments` | En element na priponko, v vrstnem redu e-pošte |
| `$nodeLabel.file_ids` | ID-ji datotek Drive shranjenih priponk; `[]`, ko je stikalo izklopljeno |
| `$nodeLabel.triggered_at` | Časovna oznaka ISO za izvajanje workflowa |

## Priponke v Heym Drive

**Download attachments to Drive** deluje kot pri [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): enaka polja elementa `attachments` in enake vrednosti `skipped_reason`, največ 10 priponk na e-poštno sporočilo, vsaka v okviru omejitve velikosti datoteke Drive. Heym med izvajanjem znova pridobi e-pošto po njenem ID-ju Outlook, tako da je e-pošto, ki jo dejanje po izvajanju premakne v Archive ali Deleted Items, še vedno mogoče prebrati. Ta izvajanja ostanejo na [glavni instanci](../reference/cluster.md), kjer so datoteke Drive.

## Primeri workflowov

**Prejeti predal Focused → povzemi → označi kot prebrano**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** oznaka `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** uporabniško sporočilo: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Označite e-pošto → ustvarite nalogo za spremljanje**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** oznaka `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** vklopljeno
- **Agent** uporabniško sporočilo: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Mapa računov → preberi PDF-je → arhiviraj**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** oznaka `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** uporabniško sporočilo: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Opombe

- Uporabite [Gmail Trigger](./gmail-trigger-node.md) za Gmail in [IMAP Trigger](./imap-trigger-node.md) za druge ponudnike pošte. Microsoft 365 ne sprejema več gesel prek IMAP, zato za predale Outlook raje uporabite to vozlišče.
- Trigger bere predal prijavljenega uporabnika samega.
- Vsebina priponk nikoli ne pride v vhod workflowa ali zgodovino izvajanja; vstopijo le metapodatki.
- Workflow, ki spremlja `sent` in tudi pošilja e-pošto prek istega računa, znova zažene samega sebe. Najprej filtrirajte po prejemniku ali zadevi.

## Sorodno

- [Triggers](../reference/triggers.md): vsaka vstopna točka workflowa
- [Integracije Tretjih Oseb](../reference/integrations.md#outlook-mail-oauth2): nastavitev poverilnice Outlook
- [Deljenje Poverilnic](../reference/credentials-sharing.md#outlook-mailbox-access): kaj omogoča deljenje poverilnice Outlook
- [Outlook Send](./outlook-send-node.md): odgovor iz istega predala Outlook
- [Pošlji e-pošto](./send-email-node.md): odgovor ali posredovanje prejete e-pošte prek SMTP
