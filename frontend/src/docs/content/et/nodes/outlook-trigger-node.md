# Outlook Trigger

Sõlm **Outlook Trigger** jälgib Outlook.com-i või Microsoft 365 (töö või kool) postkasti Microsoft Graphi kaudu ja käivitab workflow' üks kord iga uue e-kirja kohta. See teeb kõike, mida teeb [IMAP Trigger](./imap-trigger-node.md), sama `email` väljundiga, ja lisab selle, mis on Outlookil: postkasti Fookus ja Muu, e-posti kaustad, lipuga märgitud e-kirjad, aliased ja toimingu, mille Heym e-kirjaga pärast käivituse algust teeb, näiteks märgib selle loetuks.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 0 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` mandaat (Microsoft OAuth) |
| `pollIntervalMinutes` | Täisarv | Kui sageli Heym postkasti kontrollib. Miinimum ja vaikeväärtus `1` |
| `outlookMailbox` | String | Milline e-kiri käivituse algatab. Vt [Postkastid](#mailboxes). Vaikeväärtus `inbox` |
| `outlookFolderId` | String | E-posti kausta ID, kui `outlookMailbox` on `folder`. `outlookFolderName` säilitab selle tee, näiteks `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Ainult lipuga märgitud e-kirjad**. Käivituse algatab ainult postkasti lipuga märgitud e-kiri. Vt [Lipuga märgitud e-kirjad](#flagged-email). Vaikimisi väljas |
| `outlookAliases` | String[] | Ainult ühele neist aadressidest saadetud või toimetatud e-kirjad algatavad käivituse. Tühi tähendab mis tahes aadressi |
| `outlookAfterAction` | String | Mida Heym e-kirjaga teeb, kui selle käivitus on alanud. Vt [Pärast käivituse algust](#after-the-run-starts). Vaikeväärtus `none` |
| `outlookDownloadAttachments` | Boolean | **Laadi manused Drive'i**. Salvestab iga manuse käivituse ajal workflow omaniku Heymi Drive'i. Vaikimisi väljas |

Need väljad sisaldavad tavalisi väärtusi, mitte avaldisi: küsitleja loeb neid enne, kui ükski käivitus on olemas.

## Seadistamise juhend

### 1. Looge `outlook` mandaat

1. Avage [Microsoft Entra halduskeskuses](https://entra.microsoft.com) **Rakenduste registreerimised → Uus registreerimine**. Valige jaotises **Toetatud kontotüübid** kontod, mis peaksid ühenduma: mis tahes organisatsioon pluss isiklikud Microsofti kontod või ainult teie organisatsioon.
2. Lisage **Veebi** ümbersuunamise URI: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Kohaliku arenduse jaoks kasutage brauseri Heymi originit sama teega.
3. Jaotises **API õigused** lisage Microsoft Graphi delegeeritud õigused `Mail.ReadWrite`, `Mail.Send`, `User.Read` ja `offline_access`. Kui teie organisatsioon ei luba kasutajatel rakendustega nõustuda, klõpsab administraator **Anna administraatori nõusolek**.
4. Jaotises **Sertifikaadid ja saladused** looge kliendi saladus ja kopeerige selle **Väärtus**.
5. Avage **Dashboard → Mandaadid → Uus → Outlook Mail (OAuth2)**, sisestage nimi, **Rakenduse (kliendi) ID**, kliendi saladus ja **Rentnik**, seejärel klõpsake **Ühenda** ja logige sisse postkastiga, mida jälgida.

| Rentnik | Kes saab ühenduda |
|--------|-----------------|
| `common` (vaikeväärtus) | Töö-, kooli- ja isiklikud Microsofti kontod |
| `organizations` | Mis tahes töö- või koolikonto |
| `consumers` | Ainult Outlook.com-i, Hotmaili ja Live'i kontod |
| Rentniku ID või domeen, näiteks `contoso.com` | Selle ühe organisatsiooni kontod |

Tokenid krüpteeritakse salvestusruumis ja uuendatakse automaatselt. `Mail.ReadWrite` lubab Heymil e-kirju lugeda, märkida loetuks ja kaustade vahel liigutada ning `Mail.Send` lubab [Outlooki saatmisel](./outlook-send-node.md) postkastist saata. Heym ei kustuta e-kirju kunagi jäädavalt. Mandaat näitab pärast ühendamist ühendatud aadressi.

### 2. Lisage sõlm workflow'sse

1. Lohistage **Outlook Trigger** lõuendile ja valige `outlook` mandaat.
2. Valige **Postkast**. Valiku **Kaust…** jaoks valige loendist üks konto kaustadest; pesastatud kaustad kuvavad oma tee.
3. Lülitage sisse **Ainult lipuga märgitud e-kirjad**, et käivitada ainult e-kirjade puhul, mille te lipuga märgite.
4. Soovi korral loetlege aadressid jaotises **Ainult e-kirjad aadressile**. Konto enda aadressid (peamine ja selle aliased) kuvatakse klõpsatavate žetoonidena.
5. Valige, mis juhtub **Pärast käivituse algust**, ja lülitage sisse **Laadi manused Drive'i**, kui hilisem sõlm vajab faile.

### Exchange Server (on-premises)

Organisatsiooni jaoks, mis haldab Microsoft 365 asemel oma Exchange Serverit, valige `outlook` mandaadis **Logi sisse → Exchange Server (on-premises)** ja sisestage e-posti aadress ja Windowsi parool; kasutajanimi (tühi logib sisse e-posti aadressiga) ja server on valikulised. Heym loeb postkasti Exchange Web Servicesi kaudu; vt [Exchange Serveri sisselogimine](../reference/integrations.md#exchange-server-on-premises). Kõik postkastid töötavad peale **Fookus** ja **Muu**, mida Exchange Serveris ei ole. Kui Exchange keeldub paroolist, lõpetab trigger küsitlemise, kuni mandaat on uuendatud.

## Postkastid

| `outlookMailbox` | Algatab käivituse |
|------------------|------------------|
| `inbox` | Iga postkasti vastuvõetud e-kiri |
| `focused` | Postkasti e-kirjad jaotises **Fookus** |
| `other` | Postkasti e-kirjad jaotises **Muu** |
| `important` | Suure tähtsusega märgitud e-kirjad mis tahes e-kirju vastuvõtvas kaustas |
| `sent` | E-kirjad, mille konto saadab (kaust Saadetud) |
| `all` | Kõik vastuvõetud e-kirjad, sealhulgas arhiveeritud ja kaustadesse paigutatud. Kaustad Saadetud, Mustandid, Kustutatud, Rämpspost ja Väljund jäetakse välja |
| `folder` | Valitud kaustas olevad e-kirjad, näiteks kaust, kuhu Outlooki reegel e-kirju paigutab |

Käivitus algab, kui e-kiri postkasti saabub. E-kiri, mille Outlooki reegel kausta paigutab, loetakse selle kausta jaoks. Vanemate e-kirjade käsitsi kausta liigutamine käivitust ei algata; kasutage **Ainult lipuga märgitud e-kirjad**, kui soovite vanemaid e-kirju ise valida.

## Lipuga märgitud e-kirjad

**Ainult lipuga märgitud e-kirjad** (`outlookFlaggedOnly`) sisselülitamisel algatab käivituse ainult valitud postkasti lipuga märgitud e-kiri:

- E-kirja lipuga märkimine algatab selle käivituse järgmisel küsitlemisel, olenemata e-kirja vanusest.
- Juba lipuga märgituna saabuv e-kiri (näiteks reegli tõttu) algatab samuti käivituse.
- Enne triggeri sisselülitamist lipuga märgitud e-kirjad käivitusi ei algata.
- Lipu eemaldamine ja uuesti märkimine algatab uue käivituse. Lipu lõpetatuks märkimine loetakse lipu eemaldamiseks.

See ühildub iga postkastiga: **Postkast** pluss **Ainult lipuga märgitud e-kirjad** reageerib postkasti lippudele, **Kõik e-kirjad** lippudele kõikjal. Trigger järgib kuni 1000 lipuga märgitud e-kirja postkasti kohta.

## Aliased

Aadressidega jaotises **Ainult e-kirjad aadressile** (`outlookAliases`) algatab e-kiri käivituse ainult siis, kui üks neist on selle `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- või `X-Forwarded-To`-aadresside hulgas. Sobitamine ei arvesta tähe suurust.

Kasutage seda:

- Microsoft 365 aliase (postkasti lisa-aadress) jaoks, näiteks `sales@contoso.com`,
- pluss-aadressi jaoks, näiteks `me+invoices@contoso.com`. Pluss-aadress vastab ainult iseendale.

## Pärast käivituse algust

| `outlookAfterAction` | Mõju Outlookis |
|----------------------|-------------------|
| `none` | Ei midagi. E-kiri jääb selliseks, nagu see on (vaikeväärtus) |
| `markRead` | Märgib e-kirja loetuks |
| `archive` | Liigutab selle kausta Arhiiv |
| `markReadAndArchive` | Mõlemad |
| `delete` | Liigutab selle kausta Kustutatud, kust selle saab taastada |

Heym rakendab toimingu, kui e-kirja käivitus on alanud, olenemata käivituse tulemusest, ka siis, kui käivitus ootab inimlikku ülevaatamist või töötab teisel [instantsil](../reference/cluster.md). Kui käivitust ei saanud üldse alustada, jäetakse e-kiri puutumata. Toiming, millest Outlook keeldub (näiteks **Arhiiv** postkastis, kus Arhiivi kausta pole), logitakse ja järgmine e-kiri käivitatakse siiski. Heym ei kustuta e-kirju kunagi jäädavalt.

## Triggeri semantika

- Esimene küsitlus registreerib postkasti asukoha ega **mängi** vanemaid e-kirju uuesti.
- Iga uus e-kiri algatab eraldi käivituse väärtusega `trigger_source = "outlook"`, maksimaalselt üks kord, ka mitme workeri ja mitme instantsiga paigaldustes.
- E-kiri, mis ilmub postkasti kuni 10 minutit pärast selle vastuvõtmist, algatab siiski oma käivituse.
- Üks küsitlus käivitab kuni 50 e-kirja; ülejäänud käivitatakse järgmisel küsitlemisel.
- Konto, postkasti, kausta või **Ainult lipuga märgitud e-kirjad** muutmine registreerib postkasti asukoha uuesti ilma käivitusi algatamata.
- Triggeri välja- ja uuesti sisselülitamine alustab tolle hetke postkasti seisust.

## Väljundväljad

`email` payload'il on samad väljad nagu [IMAP Triggeril](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ilma IMAP-i `uid` väljata, pluss:

| Avaldis | Kirjeldus |
|------------|-------------|
| `$nodeLabel.email.id` | Outlooki sõnumi ID (jääb samaks, kui e-kiri liigub kaustade vahel) |
| `$nodeLabel.email.conversationId` | Outlooki vestluse ID |
| `$nodeLabel.email.folderId` | Kausta ID, milles e-kiri on |
| `$nodeLabel.email.categories` | E-kirja Outlooki kategooriad, näiteks `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` või `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` või `other` |
| `$nodeLabel.email.flagged` | Kas e-kiri on lipuga märgitud |
| `$nodeLabel.email.isRead` | Kas e-kiri oli loetud, kui küsitleja selle nägi |
| `$nodeLabel.email.webLink` | Link, mis avab e-kirja Outlooki veebiversioonis |
| `$nodeLabel.email.snippet` | Outlooki lühike sisu eelvaade |
| `$nodeLabel.attachments` | Üks üksus manuse kohta e-kirja järjekorras |
| `$nodeLabel.file_ids` | Salvestatud manuste Drive'i faili ID-d; `[]`, kui lüliti on väljas |
| `$nodeLabel.triggered_at` | Workflow' käivituse ISO ajatempel |

## Manused Heymi Drive'is

**Laadi manused Drive'i** toimib nagu [IMAP Triggeril](./imap-trigger-node.md#attachments-in-heym-drive): samad `attachments` üksuse väljad ja samad `skipped_reason` väärtused, kuni 10 manust e-kirja kohta, igaüks Drive'i faili suurusepiiri sees. Heym toob e-kirja käivituse ajal selle Outlooki ID järgi uuesti, seega pärast käivitust tehtud toimingu tõttu Arhiivi või Kustutatud kausta liigutatud e-kirja saab siiski lugeda. Need käivitused jäävad [peainstantsile](../reference/cluster.md), kus Drive'i failid asuvad.

## Näidisworkflow'd

**Fookuse postkast → võta kokku → märgi loetuks**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** silt `supportOutlook`, Postkast **Fookuse postkast**, Pärast käivituse algust **Märgi loetuks**
- **LLM** kasutajasõnum: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Märgi e-kiri lipuga → loo järeltegevuse ülesanne**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** silt `flaggedOutlook`, Postkast **Postkast**, **Ainult lipuga märgitud e-kirjad** sees
- **Agent** kasutajasõnum: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Arve kaust → loe PDF-id → arhiveeri**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** silt `invoiceOutlook`, Postkast **Kaust…** `Inbox / Invoices`, **Märgi loetuks ja liiguta arhiivi**
- **Agent** kasutajasõnum: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Märkused

- Gmaili jaoks kasutage [Gmail Triggerit](./gmail-trigger-node.md) ja muude e-posti pakkujate jaoks [IMAP Triggerit](./imap-trigger-node.md). Microsoft 365 ei võta enam vastu paroole IMAP-i kaudu, seega eelistage Outlooki postkastide jaoks seda sõlme.
- Trigger loeb sisselogitud kasutaja enda postkasti.
- Manuste sisu ei jõua kunagi workflow' sisendisse ega käivituste ajalukku; ainult metaandmed jõuavad.
- Workflow, mis jälgib `sent` postkasti ja saadab ka sama konto kaudu e-kirju, käivitab end uuesti. Filtreerige esmalt adressaadi või teema järgi.

## Seotud

- [Triggerid](../reference/triggers.md): kõik workflow' sisendpunktid
- [Kolmandate osapoolte integratsioonid](../reference/integrations.md#outlook-mail-oauth2): Outlooki mandaadi seadistamine
- [Mandaatide jagamine](../reference/credentials-sharing.md#outlook-mailbox-access): mida Outlooki mandaadi jagamine lubab
- [Outlooki saatmine](./outlook-send-node.md): vastake samalt Outlooki postkastilt
- [E-kirja saatmine](./send-email-node.md): vastake sissetulevale e-kirjale või edastage see SMTP kaudu
