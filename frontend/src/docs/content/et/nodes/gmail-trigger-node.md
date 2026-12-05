# Gmail Trigger

Sõlm **Gmail Trigger** jälgib Gmaili või Google Workspace'i postkasti Gmail API kaudu ja käivitab workflow' üks kord iga uue e-kirja kohta. See teeb kõike, mida teeb [IMAP Trigger](./imap-trigger-node.md), sama `email` väljundiga, ja lisab selle, mis on ainult Gmailil: postkasti vahekaardid (Peamine, Kampaaniad ja muud), sildid, aliased ja toimingu, mille Heym e-kirjaga pärast käivituse algust teeb, näiteks märgib selle loetuks.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 0 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` mandaat (Google OAuth) |
| `pollIntervalMinutes` | Täisarv | Kui sageli Heym postkasti kontrollib. Miinimum ja vaikeväärtus `1` |
| `gmailMailbox` | String | Milline e-kiri käivituse algatab. Vt [Postkastid](#mailboxes). Vaikeväärtus `inbox` |
| `gmailLabelId` | String | Gmaili sildi ID, kui `gmailMailbox` on `label`. `gmailLabelName` säilitab oma kuvanime |
| `gmailAliases` | String[] | Ainult ühele neist aadressidest saadetud või toimetatud e-kirjad algatavad käivituse. Tühi tähendab mis tahes aadressi |
| `gmailAfterAction` | String | Mida Heym e-kirjaga teeb, kui selle käivitus on alanud. Vt [Pärast käivituse algust](#after-the-run-starts). Vaikeväärtus `none` |
| `gmailDownloadAttachments` | Boolean | **Laadi manused Drive'i**. Salvestab iga manuse käivituse ajal workflow omaniku Heymi Drive'i. Vaikimisi väljas |

Need väljad sisaldavad tavalisi väärtusi, mitte avaldisi: küsitleja loeb neid enne, kui ükski käivitus on olemas.

## Seadistamise juhend

### 1. Looge `gmail` mandaat

1. Lubage [Google Cloud Console'is](https://console.cloud.google.com) **Gmail API**.
2. Seadistage OAuth nõusolekuekraan ja looge **Veebirakenduse** tüüpi OAuth klient. Kui rakendus on testimisrežiimis, lisage Google'i konto testkasutajaks.
3. Registreerige `https://your-heym-domain/api/credentials/gmail/oauth/callback` autoriseeritud ümbersuunamise URI-na. Kohaliku arenduse jaoks kasutage brauseri Heymi originit sama teega.
4. Avage **Dashboard → Mandaadid → Uus → Gmail (OAuth2)**, sisestage nimi, Client ID ja Client Secret, klõpsake seejärel **Ühenda** ja logige sisse Gmaili kontoga, mida jälgida.
5. Lubage Heymil e-kirju lugeda, saata ja korraldada (`gmail.modify`). Mandaat näitab seejärel ühendatud aadressi.

Tokenid krüpteeritakse salvestusruumis ja uuendatakse automaatselt. `gmail.modify` lubab Heymil e-kirju lugeda, silte muuta ja e-kirju prügikasti viia ning [Gmaili saatmine](./gmail-send-node.md) saab kontolt saata. See ei saa e-kirju jäädavalt kustutada.

### 2. Lisage sõlm workflow'sse

1. Lohistage **Gmail Trigger** lõuendile ja valige `gmail` mandaat.
2. Valige **Postkast**. Valiku **Silt…** jaoks valige loendist üks konto siltidest.
3. Soovi korral loetlege aadressid jaotises **Ainult e-kirjad aadressile**. Konto enda aadressid (peamine ja selle **Saada kiri nimega** aliased) kuvatakse klõpsatavate žetoonidena.
4. Valige, mis juhtub **Pärast käivituse algust**, ja lülitage sisse **Laadi manused Drive'i**, kui hilisem sõlm vajab faile.

## Postkastid

| `gmailMailbox` | Algatab käivituse |
|----------------|------------------|
| `inbox` | Iga postkastis olev e-kiri, olenemata vahekaardist |
| `primary` | Postkasti e-kirjad vahekaardil **Peamine**, st mitte jaotistes Sotsiaalne, Kampaaniad, Värskendused või Foorumid |
| `social`, `promotions`, `updates`, `forums` | Postkasti e-kirjad sellel vahekaardil |
| `important` | E-kirjad, mille Gmail märgib oluliseks |
| `starred` | Tähega märgitud e-kirjad |
| `sent` | E-kirjad, mille konto saadab |
| `all` | Kõik vastuvõetud e-kirjad, sealhulgas arhiveeritud (näiteks e-kirjad, mille puhul Gmaili filter jätab postkasti vahele). Konto enda saadetud e-kirjad jäetakse välja |
| `label` | Valitud sildiga e-kirjad |

Käivitus algab, kui e-kiri postkasti saabub, ja ka siis, kui see hiljem sinna liigutatakse või sellele silt lisatakse: e-kirja tähega märkimine algatab `starred` käivituse ja silti rakendav Gmaili filter algatab `label` käivituse. Postkastist lahkunud ja tagasi tulnud e-kiri algatab uue käivituse, nagu IMAP kausta tagasi liigutatud sõnum. Mustandid, Rämpspost ja Prügikast ei algata kunagi käivitusi.

## Aliased

Kui jaotises **Ainult e-kirjad aadressile** (`gmailAliases`) on aadressid, algatab e-kiri käivituse ainult siis, kui üks neist on selle `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- või `X-Forwarded-To`-aadresside hulgas. Sobitamine ei arvesta tähe suurust ja `gmail.com` aadresside puhul ei arvesta punkte, mida Gmail ei arvesta, seega `jane.doe@gmail.com` vastab aadressile `janedoe@gmail.com`.

Kasutage seda:

- **Saada kiri nimega** aliase või Google Workspace'i aliase jaoks, näiteks `sales@example.com`,
- pluss-aadressi jaoks, näiteks `me+invoices@gmail.com`. Pluss-aadress vastab ainult iseendale: `me@gmail.com` ei vasta aadressile `me+invoices@gmail.com` saadetud e-kirjale ja vastupidi.

## Pärast käivituse algust

| `gmailAfterAction` | Mõju Gmailis |
|--------------------|-----------------|
| `none` | Ei midagi. E-kiri jääb selliseks, nagu see on (vaikeväärtus) |
| `markRead` | Märgib e-kirja loetuks |
| `archive` | Eemaldab selle postkastist |
| `markReadAndArchive` | Mõlemad |
| `trash` | Viib selle Prügikasti, kus Gmail hoiab seda 30 päeva |

Heym rakendab toimingu, kui e-kirja käivitus on alanud, olenemata käivituse tulemusest, ka siis, kui käivitus ootab inimlikku ülevaatamist või töötab teisel [instantsil](../reference/cluster.md). Kui käivitust ei saanud üldse alustada, jäetakse e-kiri puutumata. Toiming, millest Gmail keeldub, logitakse ja järgmine e-kiri käivitatakse siiski. Heym ei kustuta e-kirju kunagi jäädavalt.

Trigger, mille toiming viib e-kirja postkastist välja (arhiveerimine, Prügikast), võib põhjustada selle, et teine sama postkasti Gmail Trigger jätab selle hilisemal küsitlemisel vahele. Andke sellistele workflow'dele sama trigger või kasutage selle asemel `markRead`.

## Triggeri semantika

- Esimene küsitlus registreerib postkasti asukoha ega **mängi** vanu e-kirju uuesti.
- Iga uus e-kiri algatab eraldi käivituse väärtusega `trigger_source = "gmail"`, maksimaalselt üks kord, ka mitme workeri ja mitme instantsiga paigaldustes.
- Üks küsitlus käivitab kuni 50 e-kirja; ülejäänud käivitatakse järgmisel küsitlusel.
- Kui mandaat ühendatakse uuesti teise Google'i kontoga või Gmail ei säilita enam postkasti ajalugu viimasest küsitlusest (umbes nädalase väljalülitamise järel), registreerib trigger postkasti asukoha uuesti ilma käivitusi algatamata.
- Triggeri välja- ja uuesti sisselülitamine alustab tolle hetke postkasti seisust.

## Väljundväljad

`email` payload'il on samad väljad nagu [IMAP Triggeril](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ilma IMAP-i `uid` väljata, pluss:

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.email.id` | Gmaili sõnumi ID |
| `$nodeLabel.email.threadId` | Gmaili lõime ID |
| `$nodeLabel.email.labelIds` | Sõnumi Gmaili sildid, näiteks `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmaili lühike sisu eelvaade |
| `$nodeLabel.attachments` | Üks üksus manuse kohta e-kirja järjekorras |
| `$nodeLabel.file_ids` | Salvestatud manuste Drive'i faili ID-d; `[]`, kui lüliti on väljas |
| `$nodeLabel.triggered_at` | Workflow' käivituse ISO ajatempel |

## Manused Heymi Drive'is

**Laadi manused Drive'i** toimib nagu [IMAP Triggeril](./imap-trigger-node.md#attachments-in-heym-drive): samad `attachments` üksuse väljad ja samad `skipped_reason` väärtused, kuni 10 manust e-kirja kohta, igaüks Drive'i faili suurusepiiri sees. Heym toob e-kirja käivituse ajal selle Gmaili ID järgi uuesti, seega pärast käivitust tehtud toimingu tõttu Prügikasti viidud e-kirja saab siiski lugeda. Need käivitused jäävad [peainstantsile](../reference/cluster.md), kus Drive'i failid asuvad.

## Näidisworkflow'd

**Peamine postkast → võta kokku → märgi loetuks**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** silt `supportGmail`, Postkast **Peamine vahekaart**, Pärast käivituse algust **Märgi loetuks**
- **LLM** kasutajasõnum: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Arve silt → loe PDF-id → arhiveeri**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** silt `invoiceGmail`, Postkast **Silt…** `Invoices`, **Märgi loetuks ja arhiveeri**
- **Agent** kasutajasõnum: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Märkused

- Muude e-posti pakkujate kui Gmaili jaoks kasutage [IMAP Triggerit](./imap-trigger-node.md).
- Manuste sisu ei jõua kunagi workflow' sisendisse ega käivituste ajalukku; ainult metaandmed jõuavad.
- Workflow, mis jälgib `sent` postkasti ja saadab ka sama konto kaudu e-kirju, käivitab end uuesti. Filtreerige esmalt adressaadi või teema järgi.

## Seotud

- [Triggerid](../reference/triggers.md): kõik workflow' sisendpunktid
- [Kolmandate osapoolte integratsioonid](../reference/integrations.md#gmail-oauth2): Gmaili mandaadi seadistamine
- [Mandaatide jagamine](../reference/credentials-sharing.md#gmail-mailbox-access): mida Gmaili mandaadi jagamine lubab
- [Gmaili saatmine](./gmail-send-node.md): vastake samalt Gmaili kontolt
- [E-kirja saatmine](./send-email-node.md): vastake sissetulevale e-kirjale või edastage see SMTP kaudu
