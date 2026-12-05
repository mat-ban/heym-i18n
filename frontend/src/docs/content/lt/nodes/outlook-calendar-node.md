# Outlook kalendorius

Raskite laisvą laiką Outlook.com arba Microsoft 365 kalendoriuje ir kurkite, atnaujinkite ar ištrinkite susitikimų kvietimus su Microsoft Teams nuorodomis, dalyvių el. paštais ir pasirinktais laikais. Prijungta Microsoft paskyra yra įvykio organizatorius; dalyviai gauna Outlook kvietimus el. paštu. Tai veikia su asmeninėmis Outlook.com, Hotmail ir Live paskyromis ir su darbo ar mokyklos kalendoriais Microsoft 365 (Exchange Online).

## Paskyros prijungimas

1. [Microsoft Entra administravimo centre](https://entra.microsoft.com) atidarykite **Programų registracijos** ir pasirinkite programą, kurią naudojate [Outlook Mail](outlook-trigger-node.md), arba sukurkite naują registraciją. Pasirinkite palaikomus paskyrų tipus, atitinkančius tuos, kurie prisijungs.
2. Pridėkite **Žiniatinklio** peradresavimo URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Vietiniam kūrimui naudokite naršyklės Heym kilmę su tuo pačiu keliu.
3. Skiltyje **API leidimai** pridėkite Microsoft Graph deleguotus leidimus `Calendars.ReadWrite`, `User.Read` ir `offline_access`. Suteikite administratoriaus sutikimą, kai to reikalauja Jūsų organizacija.
4. Skiltyje **Sertifikatai ir slaptieji raktai** sukurkite kliento paslaptį ir nukopijuokite jos **Vertę**.
5. Atidarykite **Dashboard → Kredencialai → Naujas → Outlook kalendorius (OAuth2)**, įveskite pavadinimą, Programos (kliento) ID, kliento paslaptį ir nuomininką, tada spustelėkite **Prisijungti** ir prisijunkite su kalendoriaus paskyra. Pasirinkite šį kredencialą mazge.

**Nuomininkas** pagal numatytuosius nustatymus yra `common`, kuris priima darbo, mokyklos ir asmenines paskyras. Įveskite `organizations`, `consumers` arba savo organizacijos nuomininko ID ar domeną (pavyzdžiui, `contoso.com`), kad susiaurintumėte, kas gali prisijungti. Prieigos raktai šifruojami saugykloje ir automatiškai atnaujinami. Tai atskiras kredencialas nuo Outlook Mail, todėl kalendoriaus workflow niekada negauna prieigos prie pašto dėžutės.

## Operacijos

| Operacija | Veiksmas | Reikalingi laukai |
| --- | --- | --- |
| `read` | Grąžina kalendoriaus laisvus ir užimtus intervalus | Kredencialas |
| `create` | Sukuria suplanuotą įvykį, prideda Teams susitikimą ir siunčia kvietimus el. paštu | Pavadinimas, pradžios laikas, pabaigos laikas |
| `update` | Atnaujina nurodytus įvykio laukus ir informuoja svečius | Įvykio ID ir bent vienas pakeistas laukas |
| `delete` | Ištrina įvykį ir praneša svečiams apie atšaukimą | Įvykio ID |

## Konfigūracija

Žemiau esantys teksto laukai priima išraiškas. Visus laukus, įskaitant du žymimuosius langelius, gali pateikti Agent, kai šis mazgas pridedamas kaip įrankis.

| Laukas | Numatytasis | Paskirtis |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, prijungtas adresas, vienas iš Jūsų kalendorių pavadinimų (pavyzdžiui, `Work`) arba kalendoriaus ID. Operacijai `read` taip pat kito asmens el. pašto adresas |
| `ocTimeZone` | `UTC` | IANA zona, pavyzdžiui, `Europe/Berlin`, naudojama vietinėms datoms ir atsakymo laikams |
| `ocStartDate` | Dabartinis laikas | Skaitymo diapazono pradžia kaip ISO data arba data ir laikas |
| `ocEndDate` | Kito mėnesio pirmoji diena vidurnaktį | Išskirtinė skaitymo diapazono pabaiga; didžiausias diapazonas – 60 kalendorinių dienų |
| `ocIncludeBusyDetails` | `false` | Tik read: įtraukti įvykių pavadinimus ir dalyvius į `busy_slots`; loginė reikšmė, o ne išraiškos laukas |
| `ocEventId` | Tuščias | Įvykio ID operacijoms update/delete; naudokite grąžintą `event_id`, o ne Teams nuorodą |
| `ocTitle` | Tuščias | Kvietimo pavadinimas; privalomas operacijoje create |
| `ocDescription` | Tuščias | Kvietimo tekstas |
| `ocStartTime` | Tuščias | Susitikimo pradžia, pavyzdžiui, `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tuščias | Susitikimo pabaiga; turi būti vėliau nei pradžia |
| `ocAttendees` | Tuščias | Kableliais/kabliataškiais/eilutės lūžiais atskirti el. laiškai arba JSON masyvas su el. pašto eilutėmis |
| `ocLocation` | Tuščias | Pasirenkama patalpa arba adresas šalia Teams susitikimo |
| `ocTeamsMeeting` | `true` | Tik create: pridėti Teams susitikimą, kai kalendorius tai leidžia; loginė reikšmė, o ne išraiškos laukas |

### Kuris kalendorius

- `primary` (arba Jūsų pačių adresas) yra numatytasis paskyros kalendorius.
- Kalendoriaus pavadinimas, pavyzdžiui, `Work` ar `Family`, pasirenka vieną iš Jūsų kitų kalendorių; pavadinimai lyginami neatsižvelgiant į didžiųjų ir mažųjų raidžių skirtumą. Kai du kalendoriai turi tą patį pavadinimą, naudokite kalendoriaus ID.
- Kito asmens el. pašto adresas veikia tik operacijoje `read`. Heym nuskaito jo laisvą/užimtą laiką per Microsoft tvarkaraščio API, tuo pačiu vaizdu kaip Outlook planavimo asistentas. Microsoft 365 tai apima organizacijos kolegas; už jos ribų asmuo turi bendrinti savo kalendorių su Jumis. Įvykiai kuriami tik prijungtos paskyros pačiuose kalendoriuose.
- `update` ir `delete` randa įvykį pagal jo ID bet kuriame iš Jūsų kalendorių, todėl šio lauko nenaudoja.

### Laisvi laiko intervalai

Lapkričio 6 d. numatytasis skaitymas apima laiką nuo lapkričio 6 d. dabartinio laiko iki **gruodžio 1 d. 00:00** pasirinktoje laiko juostoje. Perduokite `ocEndDate`, kad prašytumėte septynių dienų, pratęstumėte į kitą mėnesį arba sutrumpintumėte langą. Ilgesnis nei 60 dienų diapazonas, atvirkštinis diapazonas arba netinkama data atmetami prieš kreipiantis į Microsoft.

Įvykiai, rodomi kaip **Užimtas**, **Preliminarus**, **Nebūsiu** (ne biure) arba su nežinoma būsena, užima laiką. **Laisvas** ir **Dirba kitur** neužima, o atšaukti susitikimai niekada neužima. Pasikartojantys susitikimai išplečiami į jų pasikartojimus, o visos dienos įvykis užima visas savo dienas pasirinktoje laiko juostoje. Užimti intervalai sujungiami ir atimami iš prašomo lango. `available_slots` pateikia nepertraukiamus tarpus su `start` ir `end` laiko žymomis; jis neskaido jų į susitikimo dydžio intervalus ir netaiko darbo valandų.

Kalendorius ar kolega, kurio užimtumo negalima nuskaityti, grąžina klaidą, o niekada tuščią užimtų sąrašą. Užimtumo skaitymas nerezervuoja laiko.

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

### Įtraukti užimtų įvykių informaciją

Skiltyje **Skaityti laisvus laiko intervalus** įjunkite **Įtraukti užimtų įvykių informaciją** (`ocIncludeBusyDetails: true`), kad prie kiekvieno užimto intervalo būtų pridėtas įvykio `title` ir `attendees`. Ji **pagal numatytuosius nustatymus išjungta**: tada įvykių pavadinimai visai neprašomi, o užimti intervalai išlaiko formą `{start, end}`.

Kai ji įjungta, kiekvienas blokuojantis įvykis tampa atskiru užimtu intervalu su `{start, end, title, attendees}`; persidengiantys įvykiai lieka atskiri, kad kiekvienas išlaikytų savo informaciją. `attendees` išvardija svečių el. pašto adresus be patalpų ir kitų išteklių, ir yra tuščias sąrašas įvykiui be svečių. Kito asmens kalendoriuje `title` rodomas tik tada, kai jo organizacija bendrina įvykių temas, ir yra `null` privatiems įvykiams, o `attendees` visada yra `null`. `available_slots` ir `count` abiem atvejais yra tokie patys.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Viešo rezervavimo workflow atveju palikite šią parinktį išjungtą, nebent ketinate įtraukti įvykių informaciją į workflow išvestį ir istoriją.

### Susitikimo rezervavimas

1. Vykdykite `read` mazgą naudodami workflow savininko kredencialą ir `ocCalendarId: "primary"`.
2. Parodykite `available_slots` savo rezervavimo sąsajoje. Lankytojas pasirenka pradžios/pabaigos laikus ir įveda el. pašto adresą.
3. Perduokite `email`, `startTime` ir `endTime` kaip workflow įvestis. Prieš kurdami įvykį dar kartą patikrinkite pasirinktą diapazoną, nes užimtumas galėjo pasikeisti.
4. Vykdykite `create` su **to paties savininko kredencialu**. Lankytojui nereikia Microsoft paskyros; jo el. paštas yra dalyvis ir gauna Teams kvietimą.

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

Outlook siunčia kvietimus el. paštu, kai įvykis sukuriamas, pakeitimus, kai jis atnaujinamas, ir atšaukimus, kai jis ištrinamas, jei prijungta paskyra organizavo susitikimą. Kito asmens organizuoto susitikimo ištrynimas pašalina jį tik iš šio kalendoriaus. Laisvo/užimto laiko patikra ir įvykio kūrimas yra atskiros užklausos, todėl vienalaikės rezervacijos reikalauja koordinavimo rezervavimo programoje.

### Teams susitikimai

**Pridėti Teams susitikimą** pagal numatytuosius nustatymus įjungta. Darbo ir mokyklos paskyros gauna Teams susitikimą su prisijungimo nuoroda kvietime. Asmeninės Outlook.com paskyros negali kurti Teams susitikimų per Microsoft Graph, todėl įvykis sukuriamas be jo ir `teams_status` yra `unavailable`. Išjunkite parinktį susitikimams vietoje.

### Exchange Server (on-premises)

`outlook_calendar` kredencialas gali prisijungti prie organizacijos Exchange Server vietoj Microsoft paskyros (**Prisijungti → Exchange Server (on-premises)**: el. pašto adresas ir Windows slaptažodis; pasirenkamas naudotojo vardas ir serveris). Kiekviena operacija veikia taip pat; kolegos laisvas/užimtas laikas gaunamas iš Exchange užimtumo. Exchange Server neturi Teams, todėl įvykiai kuriami be nuorodos ir `teams_status` yra `unavailable`.

### Atnaujinimai

Tušti laukai išlaiko savo esamas vertes. Norėdami perkelti susitikimą, pateikite ir pradžios, ir pabaigos laiką. Pateiktas dalyvių sąrašas pakeičia dabartinius svečius; naudokite JSON eilutę `[]`, kad pašalintumėte juos visus. Teams susitikimas išsaugomas. Teams susitikimo aprašymo pakeitimas pakeičia kvietimo tekstą, įskaitant Teams pridėtą prisijungimo informaciją; `teams_url` toliau veikia.

## Išvestis

| Operacija | Išvesties laukai |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` yra `ready`, kai prisijungimo nuoroda prieinama, `pending`, kai Teams jos dar negrąžino, `unavailable`, kai paskyra negali kurti Teams susitikimų, ir `off`, kai įvykis jo neturi. `web_link` atidaro įvykį Outlook žiniatinklyje. Įvykių ID išlieka tie patys, kai įvykis perkeliamas į kitą kalendorių.

Naudokite `$Availability.available_slots` arba `$Booking.teams_url` tolesniuose mazguose. Kiekviena operacija taip pat grąžina `status: "success"` ir savo `operation`.

## Susiję

- [Google Meet](google-meet-node.md) Google kalendoriui
- [Outlook Trigger](outlook-trigger-node.md)
- [Kredencialai](../reference/credentials.md)
- [Trečiųjų Šalių Integracijos](../reference/integrations.md)
- [Kredencialų Dalijimasis](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
