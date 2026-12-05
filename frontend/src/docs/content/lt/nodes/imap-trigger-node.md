# IMAP Trigger

**IMAP Trigger** mazgas periodiškai tikrina el. pašto dėžutę nustatytu intervalu ir pradeda workflow kiekvienam naujai aptiktam pranešimui. Tai yra nulinio įvesties tipo trigger mazgas, skirtas įeinančiai el. pašto automatizacijai, tokioms kaip pagalbos triagavimas, bendros pašto dėžutės stebėjimas ir patvirtinimo pašto dėžutės.

## Apžvalga

| Ypatybė | Vertė |
|---------|-------|
| Įvestys | 0 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|------------|-------|-----------|
| `credentialId` | UUID | `imap` kredencialas, kuriame yra serverio, prisijungimo, pašto dėžutės ir SSL nustatymai |
| `pollIntervalMinutes` | Sveikasis skaičius | Kaip dažnai Heym tikrina pašto dėžutę dėl naujų el. laiškų |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Vykdymo metu išsaugo kiekvieną priedą workflow savininko Heym Drive. Pagal numatytuosius nustatymus išjungta |

## Nustatymo vadovas

### 1. Sukurkite `imap` Kredencialą

1. Eikite į **Nustatymai → Kredencialai → Naujas kredencialas**
2. Pasirinkite tipą **IMAP El. pašto dėžutė**
3. Įveskite:
   - **IMAP Host** (pavyzdžiui, `imap.gmail.com`)
   - **IMAP Port** (`993` SSL/TLS daugumoje tiekėjų)
   - **Vartotojo vardas / El. paštas**
   - **Slaptažodis / Programos slaptažodis**
   - Pasirinktinė **Pašto dėžutė** (numatytoji: `INBOX`)
4. Palikite **Naudoti SSL / TLS** įjungtą, nebent jūsų pašto serveris aiškiai reikalauja ne-SSL IMAP
5. Išsaugokite kredencialą

### 2. Pridėkite Mazgą prie Savo Workflow

1. Vilkite **IMAP Trigger** ant drobės
2. Pasirinkite mazgą, kad atidarytumėte Ypatybių skydelį
3. Pasirinkite savo `imap` kredencialą
4. Nustatykite **Tikrinimo intervalą (minutėmis)** su sveikuoju skaičiumi, pavyzdžiui, `1`, `5` arba `15`
5. Įjunkite **Download attachments to Drive**, kai vėlesniam mazgui reikia prikabintų failų, o ne tik jų pavadinimų

## Trigger Semantika

- Pirmasis tikrinimas nustato dabartinės pašto dėžutės turinio bazinę liniją ir **ne** peržiūri senesnių el. laiškų.
- Vėlesni tikrinimai suaktyvina kartą už kiekvieną pranešimą, kurio IMAP UID yra naujesnis nei išsaugotas žymeklis.
- Jei pašto dėžutės `UIDVALIDITY` keičiasi, Heym atnaujina žymeklį ir vėl nustato bazinę liniją, kad išvengtų dvigubo apdorojimo.
- Nukreipus triggerį į kitą pašto dėžutę (prisijungimo duomenys, host, naudotojo vardas arba aplankas), nustatoma nauja bazinė linija, todėl esami tos dėžutės pranešimai nevykdomi.
- Kiekvienas naujas el. laiškas pradeda atskirą workflow vykdymą su `trigger_source = "imap"`.

## Išvesties Laukai

Po to, kai mazgas suaktyvinamas, žemiau esantys mazgai gali pasiekti:

| Išraiška | Aprašymas |
|------------|-------------|
| `$nodeLabel.email` | Pilnai apdorotas el. laiško payload |
| `$nodeLabel.email.subject` | Iššifruotas pavadinimas |
| `$nodeLabel.email.from` | Žali `From` antraštė |
| `$nodeLabel.email.fromAddresses` | Apdorotas siuntėjo sąrašas |
| `$nodeLabel.email.toAddresses` | Apdorotas gavėjo sąrašas |
| `$nodeLabel.email.ccAddresses` | Apdorotas CC sąrašas |
| `$nodeLabel.email.replyToAddresses` | Apdorotas atsakymo adresų sąrašas |
| `$nodeLabel.email.text` | Paprasto teksto turinys |
| `$nodeLabel.email.html` | HTML turinys |
| `$nodeLabel.email.attachments` | Prisegtų failų metaduomenų masyvas (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Iššifruotas antraščių objektas |
| `$nodeLabel.email.uid` | IMAP UID dedupingui arba žurnalo vedimui |
| `$nodeLabel.attachments` | Vienas elementas vienam priedui, el. laiško tvarka (žr. toliau) |
| `$nodeLabel.file_ids` | Išsaugotų priedų Drive failų ID; `[]`, kai jungiklis išjungtas |
| `$nodeLabel.triggered_at` | ISO laiko žymė workflow vykdymui |

## Priedai Heym Drive

Įjungus **Download attachments to Drive**, kiekvienas priedas išsaugomas workflow savininko [Drive](../tabs/drive-tab.md), šaltiniu nurodant IMAP Trigger. Kiekvienas `$nodeLabel.attachments` elementas turi:

| Laukas | Aprašymas |
|-------|-------------|
| `id` | Drive failo ID arba `null`, kai failas nebuvo išsaugotas |
| `filename` | Priedo failo pavadinimas |
| `content_type` | MIME tipas, pavyzdžiui, `application/pdf` |
| `size_bytes` | Dydis baitais |
| `download_url` | Drive atsisiuntimo nuoroda arba `null`, kai failas nebuvo išsaugotas |
| `skipped_reason` | `null` išsaugotam failui, kitu atveju `too_large`, `too_many` arba `unavailable` |

`$nodeLabel.file_ids` turi tokią pačią formą kaip Slack mazgo `file_ids`. Įdėkite juos į [Agent](./agent-node.md) mazgo vartotojo žinutę ir agentas atidarys failus naudodamas failų analizę, arba perduokite juos [Converter](./converter-node.md) ar [Drive](./drive-node.md) mazgui.

Kai jungiklis išjungtas, `$nodeLabel.attachments` turi tuos pačius metaduomenis kaip `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), todėl išraiškos, kurios nuskaito `attachments`, veikia abiem režimais. `email.attachments` niekada nesikeičia.

**Apribojimai:**

- Priedas, didesnis už Drive failo dydžio limitą, praleidžiamas su `too_large`; likusieji vis tiek išsaugomi.
- Vienam el. laiškui išsaugoma ne daugiau kaip 10 priedų. Likusieji išvardijami su `too_many`.
- Heym vykdymo pradžioje el. laišką gauna iš naujo. Jei jis buvo ištrintas ar perkeltas, arba pašto dėžutė buvo perkurta (`UIDVALIDITY` pasikeitė), nieko neišsaugoma ir kiekvienas elementas yra `unavailable`. Vykdymas tęsiamas su el. laiško tekstu.
- Saugojimo klaida, pavyzdžiui, pilnas diskas, sukelia žingsnio nepavykimą ir nepalieka dalinių failų.
- El. laiškas lieka neskaitytas: Heym atidaro pašto dėžutę tik skaitymui.
- Šie vykdymai lieka [pagrindinėje instancijoje](../reference/cluster.md), kur yra Drive failai.

## Pavyzdinė Workflow

**Įeinantis pagalbos el. laiškas → apibendrinti → nukreipti**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** etiketė: `supportInbox`
- **LLM** vartotojo žinutė: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Sąlyga**: `$supportInbox.email.subject.lower().contains("urgent")`

**Sąskaitų pašto dėžutė → PDF skaitymas → registravimas**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** žymė: `invoiceInbox`, **Download attachments to Drive** įjungta
- **Agent** vartotojo žinutė: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** įterpia vieną eilutę vienai sąskaitai

## Pastabos

- Daugelis teikėjų IMAP prieigai reikalauja **programos slaptažodžio**, o ne pagrindinės paskyros slaptažodžio.
- Priedų turinys niekada nepatenka į workflow įvestį ar vykdymo istoriją; tik metaduomenys. Įjunkite **Download attachments to Drive**, kad dirbtumėte su pačiais failais.
- Įterpti vaizdai su failo pavadinimu, pavyzdžiui, parašo logotipas, laikomi priedais.
- Naudokite [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) arba [DataTable](./datatable-node.md) mazgą tolesniame sraute naujiems el. laiškams nukreipti ar registruoti.

## Susiję

- [Triggers](../reference/triggers.md) – Visų workflow įėjimo taškų apžvalga
- [Trečiųjų šalių integracijos](../reference/integrations.md) – IMAP kredencialo nustatymas
- [Kredencialų skirtukas](../tabs/credentials-tab.md) – Pridėti ir valdyti `imap` kredencialus
- [Send Email](./send-email-node.md) – Atsakyti arba persiųsti įeinančius pranešimus
