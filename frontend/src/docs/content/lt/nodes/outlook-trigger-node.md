# Outlook Trigger

**Outlook Trigger** mazgas stebi Outlook.com arba Microsoft 365 (darbo ar mokyklos) pašto dėžutę per Microsoft Graph ir paleidžia workflow vieną kartą kiekvienam naujam el. laiškui. Jis daro viską, ką daro [IMAP Trigger](./imap-trigger-node.md), su ta pačia `email` išvestimi, ir prideda tai, ką turi Outlook: gautųjų skirtukus **Fokusuoti** ir **Kiti**, pašto aplankus, el. laiškus su vėliavėle, pseudonimus ir veiksmą, kurį Heym atlieka su el. laišku po vykdymo pradžios, pavyzdžiui, pažymi jį kaip perskaitytą.

## Apžvalga

| Ypatybė | Vertė |
|----------|-------|
| Įvestys | 0 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` kredencialas (Microsoft OAuth) |
| `pollIntervalMinutes` | Sveikasis skaičius | Kaip dažnai Heym tikrina pašto dėžutę. Minimumas ir numatytasis `1` |
| `outlookMailbox` | String | Kuris el. laiškas pradeda vykdymą. Žr. [Pašto dėžutės](#mailboxes). Numatytasis `inbox` |
| `outlookFolderId` | String | El. pašto aplanko ID, kai `outlookMailbox` yra `folder`. `outlookFolderName` išsaugo jo kelią, pavyzdžiui, `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Tik el. laiškai su vėliavėle**. Vykdymą paleidžia tik pašto dėžutės el. laiškai su vėliavėle. Žr. [El. laiškai su vėliavėle](#flagged-email). Pagal numatytuosius nustatymus išjungta |
| `outlookAliases` | String[] | Tik į vieną iš šių adresų išsiųsti arba pristatyti el. laiškai pradeda vykdymą. Tuščias reiškia bet kurį adresą |
| `outlookAfterAction` | String | Ką Heym daro su el. laišku, kai jo vykdymas prasidėjo. Žr. [Po vykdymo pradžios](#after-the-run-starts). Numatytasis `none` |
| `outlookDownloadAttachments` | Boolean | **Atsisiųsti priedus į Drive**. Vykdymo metu išsaugo kiekvieną priedą workflow savininko Heym Drive. Pagal numatytuosius nustatymus išjungta |

Šie laukai turi paprastas vertes, o ne išraiškas: apklausos procesas juos nuskaito prieš atsirandant bet kuriam vykdymui.

## Nustatymo vadovas

### 1. Sukurkite `outlook` kredencialą

1. [Microsoft Entra administravimo centre](https://entra.microsoft.com) atidarykite **Programų registracijos → Nauja registracija**. Skiltyje **Palaikomi paskyrų tipai** pasirinkite paskyras, kurios turėtų prisijungti: bet kuri organizacija ir asmeninės Microsoft paskyros arba tik Jūsų organizacija.
2. Pridėkite **Žiniatinklio** peradresavimo URI `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Vietiniam kūrimui naudokite naršyklės Heym kilmę su tuo pačiu keliu.
3. Skiltyje **API leidimai** pridėkite Microsoft Graph deleguotus leidimus `Mail.ReadWrite`, `Mail.Send`, `User.Read` ir `offline_access`. Jei Jūsų organizacija neleidžia naudotojams sutikti su programomis, administratorius spustelėja **Suteikti administratoriaus sutikimą**.
4. Skiltyje **Sertifikatai ir slaptieji raktai** sukurkite kliento paslaptį ir nukopijuokite jos **Vertę**.
5. Atidarykite **Dashboard → Kredencialai → Naujas → Outlook Mail (OAuth2)**, įveskite pavadinimą, **Programos (kliento) ID**, kliento paslaptį ir **Nuomininką**, tada spustelėkite **Prisijungti** ir prisijunkite su pašto dėžute, kurią norite stebėti.

| Nuomininkas | Paskyros, kurios gali prisijungti |
|--------|--------------------|
| `common` (numatytasis) | Darbo, mokyklos ir asmeninės Microsoft paskyros |
| `organizations` | Bet kuri darbo ar mokyklos paskyra |
| `consumers` | Tik Outlook.com, Hotmail ir Live paskyros |
| Nuomininko ID arba domenas, pavyzdžiui, `contoso.com` | Tos vienos organizacijos paskyros |

Prieigos raktai šifruojami saugykloje ir automatiškai atnaujinami. `Mail.ReadWrite` leidžia Heym skaityti el. laiškus, pažymėti juos kaip perskaitytus ir perkelti tarp aplankų, o `Mail.Send` leidžia [Siuntimui per Outlooką](./outlook-send-node.md) siųsti iš pašto dėžutės. Heym niekada negrįžtamai neištrina el. laiškų. Prisijungęs kredencialas rodo prijungtą adresą.

### 2. Pridėkite mazgą į savo workflow

1. Nutempkite **Outlook Trigger** į drobę ir pasirinkite `outlook` kredencialą.
2. Pasirinkite **Pašto dėžutė**. Parinkčiai **Aplankas…** pasirinkite vieną iš paskyros aplankų sąraše; įdėtieji aplankai rodo savo kelią.
3. Įjunkite **Tik el. laiškai su vėliavėle**, kad vykdymai būtų paleidžiami tik tiems el. laiškams, kuriuos pažymite vėliavėle.
4. Jei norite, išvardinkite adresus skiltyje **Tik el. laiškai, siunčiami į**. Pačios paskyros adresai (pagrindinis ir jo pseudonimai) rodomi kaip spustelėjami žetonai.
5. Pasirinkite, kas vyksta **Po vykdymo pradžios**, ir įjunkite **Atsisiųsti priedus į Drive**, jei vėlesniam mazgui reikia failų.

### Exchange Server (on-premises)

Organizacijai, kuri vietoj Microsoft 365 naudoja savo Exchange Server, `outlook` kredenciale pasirinkite **Prisijungti → Exchange Server (on-premises)** ir įveskite el. pašto adresą bei Windows slaptažodį; naudotojo vardas (tuščias prisijungia su el. pašto adresu) ir serveris yra pasirenkami. Heym nuskaito pašto dėžutę per Exchange Web Services; žr. [Exchange Server prisijungimą](../reference/integrations.md#exchange-server-on-premises). Veikia visos pašto dėžutės, išskyrus **Fokusuoti** ir **Kiti**, kurių Exchange Server neturi. Jei Exchange atsisako slaptažodžio, trigger sustabdo apklausą, kol kredencialas atnaujinamas.

## Pašto dėžutės

| `outlookMailbox` | Pradeda vykdymą |
|------------------|------------------|
| `inbox` | Kiekvienas gautuosiuose gautas el. laiškas |
| `focused` | Gautųjų el. laiškai skiltyje **Fokusuoti** |
| `other` | Gautųjų el. laiškai skiltyje **Kiti** |
| `important` | El. laiškai, pažymėti dideliu svarbumu, bet kuriame el. paštą gaunančiame aplanke |
| `sent` | El. laiškai, kuriuos paskyra siunčia (Išsiųsti elementai) |
| `all` | Visi gauti el. laiškai, įskaitant archyvuotus ir į aplankus sudėtus. Išsiųsti elementai, Juodraščiai, Pašalinti elementai, Nepageidaujamas el. paštas ir Siunčiamieji neįtraukiami |
| `folder` | El. laiškai pasirinktame aplanke, pavyzdžiui, aplanke, į kurį Outlook taisyklė sudeda el. laiškus |

Trigger paleidžiamas, kai el. laiškas gaunamas į pašto dėžutę. El. laiškas, kurį Outlook taisyklė įdeda į aplanką, skaitomas tam aplankui. Senesnių el. laiškų perkėlimas į aplanką rankiniu būdu vykdymo nepaleidžia; naudokite **Tik el. laiškai su vėliavėle**, jei norite senesnius el. laiškus pasirinkti patys.

## El. laiškai su vėliavėle

Kai įjungta **Tik el. laiškai su vėliavėle** (`outlookFlaggedOnly`), pasirinktoje pašto dėžutėje vykdymą pradeda tik el. laiškai su vėliavėle:

- El. laiško pažymėjimas vėliavėle pradeda jo vykdymą per kitą apklausą, kad ir koks senas el. laiškas būtų.
- El. laiškas, kuris atvyksta jau pažymėtas vėliavėle (pavyzdžiui, taisyklės), taip pat pradeda vykdymą.
- El. laiškai, pažymėti vėliavėle prieš įjungiant trigger, vykdymų nepaleidžia.
- Vėliavėlės nuėmimas ir pakartotinis pažymėjimas pradeda dar vieną vykdymą. Vėliavėlės pažymėjimas kaip atliktos laikomas vėliavėlės nuėmimu.

Jis derinamas su kiekviena pašto dėžute: **Gautieji** su **Tik el. laiškai su vėliavėle** reaguoja į vėliavėles gautuosiuose, **Visi el. laiškai** į vėliavėles bet kur. Trigger seka iki 1000 el. laiškų su vėliavėle vienoje pašto dėžutėje.

## Pseudonimai

Kai skiltyje **Tik el. laiškai, siunčiami į** (`outlookAliases`) nurodyti adresai, el. laiškas pradeda vykdymą tik tada, kai vienas iš jų yra tarp jo `To`, `Cc`, `Delivered-To`, `X-Original-To` ar `X-Forwarded-To` adresų. Sutapatinimas neatsižvelgia į didžiųjų ir mažųjų raidžių skirtumą.

Naudokite jį:

- Microsoft 365 pseudonimui (papildomam pašto dėžutės adresui), pavyzdžiui, `sales@contoso.com`,
- plus adresui, pavyzdžiui, `me+invoices@contoso.com`. Plus adresas atitinka tik save patį.

## Po vykdymo pradžios

| `outlookAfterAction` | Poveikis Outlook |
|----------------------|------------------|
| `none` | Niekas. El. laiškas lieka toks, koks yra (numatytasis) |
| `markRead` | Pažymi el. laišką kaip perskaitytą |
| `archive` | Perkelia jį į aplanką Archyvas |
| `markReadAndArchive` | Abu |
| `delete` | Perkelia jį į Pašalintus elementus, kur jį dar galima atkurti |

Heym taiko veiksmą, kai el. laiško vykdymas prasidėjo, neatsižvelgiant į vykdymo rezultatą, taip pat kai vykdymas laukia žmogaus peržiūros arba vyksta kitoje [instancijoje](../reference/cluster.md). Jei vykdymo apskritai nepavyko pradėti, el. laiškas paliekamas nepakeistas. Veiksmas, kurio Outlook atsisako (pavyzdžiui, **Archyvas** pašto dėžutėje be aplanko Archyvas), registruojamas, ir kitas el. laiškas vis tiek paleidžiamas. Heym niekada negrįžtamai neištrina el. laiškų.

## Trigger semantika

- Pirmoji apklausa užregistruoja pašto dėžutės vietą ir **nekartoja** senų el. laiškų.
- Kiekvienas naujas el. laiškas pradeda atskirą vykdymą su `trigger_source = "outlook"`, ne daugiau kaip vieną kartą, taip pat daugelio worker ir daugelio instancijų diegimuose.
- El. laiškas, kuris pašto dėžutėje pasirodo iki 10 minučių po gavimo, vis tiek pradeda savo vykdymą.
- Viena apklausa paleidžia ne daugiau kaip 50 el. laiškų; likusieji paleidžiami kitoje apklausoje.
- Paskyros, pašto dėžutės, aplanko ar **Tik el. laiškai su vėliavėle** pakeitimas iš naujo užregistruoja pašto dėžutės vietą nepaleisdamas vykdymų.
- Trigger išjungimas ir vėl įjungimas pradedamas nuo tos akimirkos pašto dėžutės būsenos.

## Išvesties laukai

`email` payload turi tuos pačius laukus kaip [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), be IMAP `uid` lauko, ir papildomai:

| Išraiška | Aprašymas |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook žinutės ID (išlieka tas pats, kai el. laiškas perkeliamas tarp aplankų) |
| `$nodeLabel.email.conversationId` | Outlook pokalbio ID |
| `$nodeLabel.email.folderId` | Aplanko, kuriame yra el. laiškas, ID |
| `$nodeLabel.email.categories` | El. laiško Outlook kategorijos, pavyzdžiui, `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` arba `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` arba `other` |
| `$nodeLabel.email.flagged` | Ar el. laiškas pažymėtas vėliavėle |
| `$nodeLabel.email.isRead` | Ar el. laiškas buvo perskaitytas, kai apklausa jį pamatė |
| `$nodeLabel.email.webLink` | Nuoroda, atidaranti el. laišką Outlook žiniatinklyje |
| `$nodeLabel.email.snippet` | Trumpa Outlook turinio peržiūra |
| `$nodeLabel.attachments` | Vienas elementas kiekvienam priedui el. laiško tvarka |
| `$nodeLabel.file_ids` | Išsaugotų priedų Drive failų ID; `[]`, kai jungiklis išjungtas |
| `$nodeLabel.triggered_at` | Workflow vykdymo ISO laiko žyma |

## Priedai Heym Drive

**Atsisiųsti priedus į Drive** veikia kaip [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): tie patys `attachments` elemento laukai ir tos pačios `skipped_reason` vertės, ne daugiau kaip 10 priedų vienam el. laiškui, kiekvienas Drive failo dydžio ribose. Heym vykdymo metu dar kartą gauna el. laišką pagal jo Outlook ID, todėl el. laišką, po vykdymo veiksmo perkeltą į Archyvą ar Pašalintus elementus, vis tiek galima nuskaityti. Šie vykdymai lieka [pagrindinėje instancijoje](../reference/cluster.md), kur yra Drive failai.

## Workflow pavyzdžiai

**Fokusuoti gautieji → santrauka → pažymėti kaip perskaitytą**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** žymuo `supportOutlook`, Pašto dėžutė **Fokusuoti**, Po vykdymo pradžios **Pažymėti kaip perskaitytą**
- **LLM** naudotojo žinutė: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**El. laiškas su vėliavėle → sukurti tolesnę užduotį**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** žymuo `flaggedOutlook`, Pašto dėžutė **Gautieji**, **Tik el. laiškai su vėliavėle** įjungta
- **Agent** naudotojo žinutė: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Sąskaitų aplankas → nuskaityti PDF → archyvuoti**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** žymuo `invoiceOutlook`, Pašto dėžutė **Aplankas…** `Inbox / Invoices`, **Pažymėti kaip perskaitytą ir perkelti į Archyvą**
- **Agent** naudotojo žinutė: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Pastabos

- Gmail naudokite [Gmail Trigger](./gmail-trigger-node.md), o kitiems el. pašto teikėjams – [IMAP Trigger](./imap-trigger-node.md). Microsoft 365 nebepriima slaptažodžių per IMAP, todėl Outlook pašto dėžutėms teikite pirmenybę šiam mazgui.
- Trigger nuskaito prisijungusio naudotojo pačio pašto dėžutę.
- Priedų turinys niekada nepatenka į workflow įvestį ar vykdymo istoriją; patenka tik metaduomenys.
- Workflow, kuris stebi `sent` pašto dėžutę ir taip pat siunčia el. laiškus per tą pačią paskyrą, paleidžia save iš naujo. Pirmiausia filtruokite pagal gavėją ar temą.

## Susiję

- [Triggers](../reference/triggers.md): visi workflow įvesties taškai
- [Trečiųjų Šalių Integracijos](../reference/integrations.md#outlook-mail-oauth2): Outlook kredencialo nustatymas
- [Kredencialų Dalijimasis](../reference/credentials-sharing.md#outlook-mailbox-access): ką leidžia Outlook kredencialo bendrinimas
- [Siuntimas per Outlooką](./outlook-send-node.md): atsakykite iš tos pačios Microsoft paskyros
- [Siųsti el. laišką](./send-email-node.md): atsakykite į gaunamą el. laišką arba persiųskite jį per SMTP
