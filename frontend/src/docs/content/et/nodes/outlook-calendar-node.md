# Outlooki kalender

Leidke vaba aeg Outlook.com-i või Microsoft 365 kalendrist ning looge, värskendage või kustutage koosolekukutseid Microsoft Teamsi linkide, osalejate e-posti aadresside ja valitud aegadega. Ühendatud Microsofti konto omab sündmust; osalejad saavad Outlooki kutsed e-posti teel. See töötab isiklike Outlook.com-i, Hotmaili ja Live'i kontode ning Microsoft 365 (Exchange Online) töö- või koolikalendrite jaoks.

## Ühendage konto

1. Avage [Microsoft Entra halduskeskuses](https://entra.microsoft.com) **Rakenduste registreerimised** ja valige rakendus, mida kasutate [Outlook Maili](outlook-trigger-node.md) jaoks, või looge uus registreerimine. Valige toetatud kontotüübid, mis vastavad neile, kes ühenduvad.
2. Lisage **Veebi** ümbersuunamise URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Kohaliku arenduse jaoks kasutage brauseri Heymi originit sama teega.
3. Jaotises **API õigused** lisage Microsoft Graphi delegeeritud õigused `Calendars.ReadWrite`, `User.Read` ja `offline_access`. Andke administraatori nõusolek, kui teie organisatsioon seda nõuab.
4. Jaotises **Sertifikaadid ja saladused** looge kliendi saladus ja kopeerige selle **Väärtus**.
5. Avage **Dashboard → Mandaadid → Uus → Outlooki kalender (OAuth2)**, sisestage nimi, Rakenduse (kliendi) ID, kliendi saladus ja rentnik, seejärel klõpsake **Ühenda** ja logige sisse kalendri kontoga. Valige see mandaat sõlmel.

**Rentnik** on vaikimisi `common`, mis võtab vastu töö-, kooli- ja isiklikud kontod. Sisestage `organizations`, `consumers` või oma organisatsiooni rentniku ID või domeen (näiteks `contoso.com`), et piirata, kes saab ühenduda. Tokenid krüpteeritakse salvestusruumis ja uuendatakse automaatselt. See on Outlook Mailist eraldi mandaat, seega kalendri workflow ei saa kunagi postkastile juurdepääsu.

## Toimingud

| Toiming | Käitumine | Nõutavad väljad |
| --- | --- | --- |
| `read` | Tagastab kalendri vabad ja hõivatud intervallid | Mandaat |
| `create` | Loob ajastatud sündmuse, lisab Teamsi koosoleku ja saadab kutsed e-posti teel | Pealkiri, algusaeg, lõpuaeg |
| `update` | Värskendab antud sündmuse välju ja teavitab külalisi | Sündmuse ID ja vähemalt üks muudetud väli |
| `delete` | Kustutab sündmuse ja teavitab külalisi tühistamisest | Sündmuse ID |

## Konfiguratsioon

Allpool olevad tekstiväljad aktsepteerivad avaldisi. Kõiki välju, sealhulgas kahte märkeruutu, saab Agent täita, kui see sõlm on tööriistana ühendatud.

| Väli | Vaikeväärtus | Otstarve |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, ühendatud aadress, üks teie kalendrinimedest (näiteks `Work`) või kalendri ID. Toimingu `read` puhul ka teise inimese e-posti aadress |
| `ocTimeZone` | `UTC` | IANA tsoon, näiteks `Europe/Berlin`, mida kasutatakse kohalike kuupäevade ja vastuseaegade jaoks |
| `ocStartDate` | Praegune aeg | Lugemisvahemiku algus ISO kuupäevana või kuupäeva ja kellaajana |
| `ocEndDate` | Järgmise kuu esimene päev keskööl | Lugemisvahemiku välistav lõpp; maksimaalne vahemik on 60 kalendripäeva |
| `ocIncludeBusyDetails` | `false` | Ainult read: kaasake sündmuste pealkirjad ja osalejad väljale `busy_slots`; tõeväärtus, mitte avaldiseväli |
| `ocEventId` | Tühi | Sündmuse ID toimingutele update/delete; kasutage tagastatud `event_id`, mitte Teamsi linki |
| `ocTitle` | Tühi | Kutse pealkiri; kohustuslik toimingul create |
| `ocDescription` | Tühi | Kutse tekst |
| `ocStartTime` | Tühi | Koosoleku algus, näiteks `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tühi | Koosoleku lõpp; peab järgnema algusele |
| `ocAttendees` | Tühi | Komade, semikoolonite või reavahetustega eraldatud e-posti aadressid või JSON-massiiv e-posti stringidest |
| `ocLocation` | Tühi | Valikuline ruum või aadress Teamsi koosoleku kõrval |
| `ocTeamsMeeting` | `true` | Ainult create: lisage Teamsi koosolek, kui kalender seda lubab; tõeväärtus, mitte avaldiseväli |

### Milline kalender

- `primary` (või teie enda aadress) on konto vaikekalender.
- Kalendri nimi, näiteks `Work` või `Family`, valib ühe teie teistest kalendritest; nimesid sobitatakse tähe suurust arvestamata. Kui kahel kalendril on sama nimi, kasutage selle asemel kalendri ID-d.
- Teise inimese e-posti aadress töötab ainult toimingul `read`. Heym loeb nende vabad/hõivatud ajad Microsofti ajakava API kaudu, sama vaatega nagu Outlooki ajakava assistent. Microsoft 365-s katab see organisatsiooni kolleege; väljaspool seda peab inimene oma kalendrit teiega jagama. Sündmused luuakse ainult ühendatud konto enda kalendritesse.
- `update` ja `delete` leiavad sündmuse selle ID järgi mis tahes teie kalendrist, seega nad seda välja ei kasuta.

### Saadaolevad ajavagad

Vaikelugemine 6. novembril katab 6. novembri praegusest ajast kuni **1. detsembrini kell 00:00** valitud ajavööndis. Edastage `ocEndDate`, et taotleda seitset päeva, laiendada järgmisesse kuusse või lühendada akent. Üle 60 päeva ulatuv vahemik, pööratud vahemik või kehtetu kuupäev lükatakse tagasi enne Microsofti kutsumist.

Sündmused, mis on näidatud olekuga **Hõivatud**, **Esialgne**, **Eemal** (väljaspool kontorit) või tundmatu olekuga, blokeerivad aega. **Vaba** ja **Töötab mujal** ei blokeeri ning tühistatud koosolekud ei blokeeri kunagi. Korduvad koosolekud laiendatakse nende esinemisteks ja kogu päeva sündmus blokeerib kõik oma päevad valitud ajavööndis. Hõivatud intervallid ühendatakse ja lahutatakse taotletud aknast. `available_slots` sisaldab pidevaid lünki `start` ja `end` ajatemplitega; see ei jaota neid koosolekusuurusteks vahedeks ega rakenda tööaegu.

Kalender või kolleeg, kelle saadavust ei saa lugeda, tagastab vea, mitte kunagi tühja hõivatud loendi. Saadavuse lugemine ei broneeri aega.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### Kaasake hõivatud sündmuste üksikasjad

Jaotises **Lugege saadaolevaid ajavagasid** lubage **Kaasake hõivatud sündmuste üksikasjad** (`ocIncludeBusyDetails: true`), et lisada iga sündmuse `title` ja `attendees` hõivatud aegadele. See on **vaikimisi väljas**: siis ei küsita sündmuste pealkirju üldse ja hõivatud ajad säilitavad kuju `{start, end}`.

Kui see on lubatud, muutub iga blokeeriv sündmus eraldi hõivatud ajaks kujuga `{start, end, title, attendees}`; kattuvad sündmused jäävad eraldi, et igaüks säilitaks oma üksikasjad. `attendees` loetleb külaliste e-posti aadressid ilma ruumide ja muude ressurssideta ning on tühi loend sündmusel, millel pole külalisi. Teise inimese kalendris kuvatakse `title` ainult siis, kui nende organisatsioon jagab sündmuste teemasid, ja on privaatsete sündmuste puhul `null`, ning `attendees` on alati `null`. `available_slots` ja `count` on mõlemal juhul samad.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Avaliku broneerimisworkflow jaoks hoidke see valik väljas, kui te ei kavatse sündmuste üksikasju workflow' väljundisse ja ajalukku kaasata.

### Broneerige aeg minuga

1. Käitage `read` sõlme workflow omaniku mandaadiga ja väärtusega `ocCalendarId: "primary"`.
2. Kuvage `available_slots` oma broneerimisliideses. Külastaja valib algus- ja lõpuaja ning sisestab e-posti aadressi.
3. Edastage `email`, `startTime` ja `endTime` workflow' sisenditena. Kontrollige valitud vahemikku enne sündmuse loomist uuesti, sest saadavus võib olla muutunud.
4. Käitage `create` **sama omaniku mandaadiga**. Külastaja ei vaja Microsofti kontot; nende e-post on osaleja ja saab Teamsi kutse.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

Outlook saadab kutsed e-posti teel, kui sündmus luuakse, muudatused, kui seda värskendatakse, ja tühistamised, kui see kustutatakse, kui ühendatud konto korraldas koosoleku. Kellegi teise korraldatud koosoleku kustutamine eemaldab selle ainult sellest kalendrist. Vaba/hõivatud kontroll ja sündmuse loomine on eraldi päringud, seega samaaegsed broneeringud nõuavad koordineerimist broneerimisrakenduses.

### Teamsi koosolekud

**Lisage Teamsi koosolek** on vaikimisi sees. Töö- ja koolikontod saavad Teamsi koosoleku, mille liitumislink on kutsel. Isiklikud Outlook.com-i kontod ei saa Microsoft Graphi kaudu Teamsi koosolekuid luua, seega luuakse sündmus ilma selleta ja `teams_status` on `unavailable`. Füüsiliste koosolekute jaoks lülitage see valik välja.

### Exchange Server (on-premises)

`outlook_calendar` mandaat saab Microsofti konto asemel sisse logida organisatsiooni enda Exchange Serverisse (**Logi sisse → Exchange Server (on-premises)**: e-posti aadress ja Windowsi parool; valikuline kasutajanimi ja server). Iga toiming töötab samamoodi; kolleegi vabad/hõivatud ajad tulevad Exchange'i saadavusest. Exchange Serveris pole Teamsi, seega luuakse sündmused ilma lingita ja `teams_status` on `unavailable`.

### Värskendused

Tühjad väljad säilitavad oma olemasolevad väärtused. Koosoleku ümberajastamiseks edastage nii algus- kui ka lõpuaeg. Antud osalejate loend asendab praegused külalised; kasutage JSON-stringi `[]`, et need kõik eemaldada. Teamsi koosolek säilitatakse. Teamsi koosoleku kirjelduse asendamine asendab kutse teksti, sealhulgas Teamsi lisatud liitumisteabe; `teams_url` töötab edasi.

## Väljund

| Toiming | Väljundväljad |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` on `ready`, kui liitumislink on saadaval, `pending`, kui Teams pole seda veel tagastanud, `unavailable`, kui konto ei saa Teamsi koosolekuid luua, ja `off`, kui sündmusel pole ühtegi. `web_link` avab sündmuse Outlookis veebis. Sündmuste ID-d jäävad samaks, kui sündmus liigub teise kalendrisse.

Kasutage allavoolu sõlmedes väärtusi `$Availability.available_slots` või `$Booking.teams_url`. Iga toiming tagastab ka `status: "success"` ja oma `operation`.

## Seotud

- [Google Meet](google-meet-node.md) Google'i kalendri jaoks
- [Outlook Trigger](outlook-trigger-node.md)
- [Mandaadid](../reference/credentials.md)
- [Integratsioonid](../reference/integrations.md)
- [Mandaatide jagamine](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
