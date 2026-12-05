# Gmail Trigger

**Gmail Trigger** mazgas stebi Gmail arba Google Workspace pašto dėžutę per Gmail API ir paleidžia workflow vieną kartą kiekvienam naujam el. laiškui. Jis daro viską, ką daro [IMAP Trigger](./imap-trigger-node.md), su ta pačia `email` išvestimi, ir prideda tai, ką turi tik Gmail: gautųjų skirtukus (Pagrindinis, Akcijos ir kitus), etiketes, pseudonimus ir veiksmą, kurį Heym atlieka su el. laišku po vykdymo pradžios, pavyzdžiui, pažymi jį kaip perskaitytą.

## Apžvalga

| Ypatybė | Vertė |
|----------|-------|
| Įvestys | 0 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` kredencialas (Google OAuth) |
| `pollIntervalMinutes` | Sveikasis skaičius | Kaip dažnai Heym tikrina pašto dėžutę. Minimumas ir numatytasis `1` |
| `gmailMailbox` | String | Kuris el. laiškas pradeda vykdymą. Žr. [Pašto dėžutės](#mailboxes). Numatytasis `inbox` |
| `gmailLabelId` | String | Gmail etiketės ID, kai `gmailMailbox` yra `label`. `gmailLabelName` išsaugo jos rodomą pavadinimą |
| `gmailAliases` | String[] | Tik į vieną iš šių adresų išsiųsti arba pristatyti el. laiškai pradeda vykdymą. Tuščias reiškia bet kurį adresą |
| `gmailAfterAction` | String | Ką Heym daro su el. laišku, kai jo vykdymas prasidėjo. Žr. [Po vykdymo pradžios](#after-the-run-starts). Numatytasis `none` |
| `gmailDownloadAttachments` | Boolean | **Atsisiųsti priedus į Drive**. Vykdymo metu išsaugo kiekvieną priedą workflow savininko Heym Drive. Pagal numatytuosius nustatymus išjungta |

Šie laukai turi paprastas vertes, o ne išraiškas: apklausos procesas juos nuskaito prieš atsirandant bet kuriam vykdymui.

## Nustatymo vadovas

### 1. Sukurkite `gmail` kredencialą

1. [Google Cloud Console](https://console.cloud.google.com) įgalinkite **Gmail API**.
2. Sukonfigūruokite OAuth sutikimo ekraną ir sukurkite **Žiniatinklio programos** tipo OAuth klientą. Jei programa veikia testavimo režimu, pridėkite Google paskyrą kaip bandomąjį naudotoją.
3. Užregistruokite `https://your-heym-domain/api/credentials/gmail/oauth/callback` kaip įgaliotą peradresavimo URI. Vietiniam kūrimui naudokite naršyklės Heym kilmę su tuo pačiu keliu.
4. Atidarykite **Dashboard → Kredencialai → Naujas → Gmail (OAuth2)**, įveskite pavadinimą, Client ID ir Client Secret, tada spustelėkite **Prisijungti** ir prisijunkite su Gmail paskyra, kurią norite stebėti.
5. Leiskite Heym skaityti, siųsti ir tvarkyti el. laiškus (`gmail.modify`). Tada kredencialas rodo prijungtą adresą.

Prieigos raktai šifruojami saugykloje ir automatiškai atnaujinami. `gmail.modify` leidžia Heym skaityti el. laiškus, keisti etiketes ir perkelti el. laiškus į šiukšliadėžę, o [Siuntimas per Gmail](./gmail-send-node.md) gali siųsti iš paskyros. Jis negali negrįžtamai ištrinti el. laiškų.

### 2. Pridėkite mazgą į savo workflow

1. Nutempkite **Gmail Trigger** į drobę ir pasirinkite `gmail` kredencialą.
2. Pasirinkite **Pašto dėžutė**. Parinkčiai **Etiketė…** pasirinkite vieną iš paskyros etikečių sąraše.
3. Jei norite, išvardinkite adresus skiltyje **Tik el. laiškai, siunčiami į**. Pačios paskyros adresai (pagrindinis ir jo **Siųsti laiškus kaip** pseudonimai) rodomi kaip spustelėjami žetonai.
4. Pasirinkite, kas vyksta **Po vykdymo pradžios**, ir įjunkite **Atsisiųsti priedus į Drive**, jei vėlesniam mazgui reikia failų.

## Pašto dėžutės

| `gmailMailbox` | Pradeda vykdymą |
|----------------|------------------|
| `inbox` | Kiekvienas gautuosiuose esantis el. laiškas, nepriklausomai nuo skirtuko |
| `primary` | Gautųjų el. laiškai skirtuke **Pagrindinis**, t. y. ne skiltyse Socialiniai, Akcijos, Naujienos ar Forumai |
| `social`, `promotions`, `updates`, `forums` | Gautųjų el. laiškai atitinkamame skirtuke |
| `important` | El. laiškai, kuriuos Gmail pažymi kaip svarbius |
| `starred` | El. laiškai su žvaigždute |
| `sent` | El. laiškai, kuriuos paskyra siunčia |
| `all` | Visi gauti el. laiškai, įskaitant archyvuotus (pavyzdžiui, el. laiškus, kuriuos Gmail filtras praleidžia gautuosiuose). Pačios paskyros išsiųsti el. laiškai neįtraukiami |
| `label` | El. laiškai su pasirinkta etikete |

Trigger paleidžiamas, kai el. laiškas gaunamas į pašto dėžutę, ir tada, kai jis vėliau į ją perkeliamas arba jam pridedama etiketė: el. laiško pažymėjimas žvaigždute paleidžia `starred` vykdymą, o Gmail filtras, pridedantis etiketę, paleidžia `label` vykdymą. El. laiškas, kuris palieka pašto dėžutę ir grįžta, pradeda naują vykdymą, kaip žinutė, grąžinta į IMAP aplanką. Juodraščiai, Nepageidaujamas el. paštas ir Šiukšliadėžė niekada nepaleidžia vykdymų.

## Pseudonimai

Kai skiltyje **Tik el. laiškai, siunčiami į** (`gmailAliases`) nurodyti adresai, el. laiškas pradeda vykdymą tik tada, kai vienas iš jų yra tarp jo `To`, `Cc`, `Delivered-To`, `X-Original-To` ar `X-Forwarded-To` adresų. Sutapatinimas neatsižvelgia į didžiųjų ir mažųjų raidžių skirtumą, o `gmail.com` adresams jis neatsižvelgia į taškus, kurių neatsižvelgia Gmail, todėl `jane.doe@gmail.com` atitinka `janedoe@gmail.com`.

Naudokite jį:

- **Siųsti laiškus kaip** pseudonimui arba Google Workspace pseudonimui, pavyzdžiui, `sales@example.com`,
- plus adresui, pavyzdžiui, `me+invoices@gmail.com`. Plus adresas atitinka tik save patį: `me@gmail.com` neatitinka į `me+invoices@gmail.com` išsiųsto el. laiško ir atvirkščiai.

## Po vykdymo pradžios

| `gmailAfterAction` | Poveikis Gmail |
|--------------------|-----------------|
| `none` | Niekas. El. laiškas lieka toks, koks yra (numatytasis) |
| `markRead` | Pažymi el. laišką kaip perskaitytą |
| `archive` | Pašalina jį iš gautųjų |
| `markReadAndArchive` | Abu |
| `trash` | Perkelia jį į Šiukšliadėžę, kur Gmail saugo jį 30 dienų |

Heym taiko veiksmą, kai el. laiško vykdymas prasidėjo, neatsižvelgiant į vykdymo rezultatą, taip pat kai vykdymas laukia žmogaus peržiūros arba vyksta kitoje [instancijoje](../reference/cluster.md). Jei vykdymo apskritai nepavyko pradėti, el. laiškas paliekamas nepakeistas. Veiksmas, kurio Gmail atsisako, registruojamas, ir kitas el. laiškas vis tiek paleidžiamas. Heym niekada negrįžtamai neištrina el. laiškų.

Trigger, kurio veiksmas pašalina el. laišką iš pašto dėžutės (archyvavimas, Šiukšliadėžė), gali sukelti, kad kitas tos pačios pašto dėžutės Gmail Trigger jį praleis kitoje apklausoje. Tokiems workflow skirkite vieną trigger arba naudokite `markRead`.

## Trigger semantika

- Pirmoji apklausa užregistruoja pašto dėžutės vietą ir **nekartoja** senų el. laiškų.
- Kiekvienas naujas el. laiškas pradeda atskirą vykdymą su `trigger_source = "gmail"`, ne daugiau kaip vieną kartą, taip pat daugelio worker ir daugelio instancijų diegimuose.
- Viena apklausa paleidžia ne daugiau kaip 50 el. laiškų; likusieji paleidžiami kitoje apklausoje.
- Jei kredencialas iš naujo prijungiamas prie kitos Google paskyros arba Gmail nebesaugo pašto dėžutės istorijos nuo paskutinės apklausos (maždaug po savaitės trukusio išjungimo), trigger iš naujo užregistruoja pašto dėžutės vietą nepaleisdamas vykdymų.
- Trigger išjungimas ir vėl įjungimas pradedamas nuo tos akimirkos pašto dėžutės būsenos.

## Išvesties laukai

`email` payload turi tuos pačius laukus kaip [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), be IMAP `uid` lauko, ir papildomai:

| Išraiška | Aprašymas |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail žinutės ID |
| `$nodeLabel.email.threadId` | Gmail gijos ID |
| `$nodeLabel.email.labelIds` | Žinutės Gmail etiketės, pavyzdžiui, `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Trumpa Gmail turinio peržiūra |
| `$nodeLabel.attachments` | Vienas elementas kiekvienam priedui el. laiško tvarka |
| `$nodeLabel.file_ids` | Išsaugotų priedų Drive failų ID; `[]`, kai jungiklis išjungtas |
| `$nodeLabel.triggered_at` | Workflow vykdymo ISO laiko žyma |

## Priedai Heym Drive

**Atsisiųsti priedus į Drive** veikia kaip [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): tie patys `attachments` elemento laukai ir tos pačios `skipped_reason` vertės, ne daugiau kaip 10 priedų vienam el. laiškui, kiekvienas Drive failo dydžio ribose. Heym vykdymo metu dar kartą gauna el. laišką pagal jo Gmail ID, todėl el. laišką, po vykdymo veiksmo perkeltą į Šiukšliadėžę, vis tiek galima nuskaityti. Šie vykdymai lieka [pagrindinėje instancijoje](../reference/cluster.md), kur yra Drive failai.

## Workflow pavyzdžiai

**Pagrindiniai gautieji → santrauka → pažymėti kaip perskaitytą**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** žymuo `supportGmail`, Pašto dėžutė **Pagrindinis skirtukas**, Po vykdymo pradžios **Pažymėti kaip perskaitytą**
- **LLM** naudotojo žinutė: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Sąskaitų etiketė → nuskaityti PDF → archyvuoti**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** žymuo `invoiceGmail`, Pašto dėžutė **Etiketė…** `Invoices`, **Pažymėti kaip perskaitytą ir archyvuoti**
- **Agent** naudotojo žinutė: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Pastabos

- Kitiems el. pašto teikėjams, ne Gmail, naudokite [IMAP Trigger](./imap-trigger-node.md).
- Priedų turinys niekada nepatenka į workflow įvestį ar vykdymo istoriją; patenka tik metaduomenys.
- Workflow, kuris stebi `sent` pašto dėžutę ir taip pat siunčia el. laiškus per tą pačią paskyrą, paleidžia save iš naujo. Pirmiausia filtruokite pagal gavėją ar temą.

## Susiję

- [Triggers](../reference/triggers.md): visi workflow įvesties taškai
- [Trečiųjų Šalių Integracijos](../reference/integrations.md#gmail-oauth2): Gmail kredencialo nustatymas
- [Kredencialų Dalijimasis](../reference/credentials-sharing.md#gmail-mailbox-access): ką leidžia Gmail kredencialo bendrinimas
- [Siuntimas per Gmail](./gmail-send-node.md): atsakykite iš tos pačios Gmail paskyros
- [Siųsti el. laišką](./send-email-node.md): atsakykite į gaunamą el. laišką arba persiųskite jį per SMTP
