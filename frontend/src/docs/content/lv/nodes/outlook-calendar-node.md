# Outlook kalendārs

Atrodiet pieejamo laiku Outlook.com vai Microsoft 365 kalendārā un izveidojiet, atjauniniet vai dzēsiet sapulču ielūgumus ar Microsoft Teams saitēm, dalībnieku e-pastiem un izvēlētajiem laikiem. Pievienotais Microsoft konts ir notikuma īpašnieks; dalībnieki saņem Outlook ielūgumus pa e-pastu. Tas darbojas personīgajiem Outlook.com, Hotmail un Live kontiem un darba vai skolas kalendāriem Microsoft 365 (Exchange Online).

## Konta pievienošana

1. [Microsoft Entra administrēšanas centrā](https://entra.microsoft.com) atveriet **Lietojumprogrammu reģistrācijas** un atlasiet lietotni, ko izmantojat [Outlook Mail](outlook-trigger-node.md), vai izveidojiet jaunu reģistrāciju. Izvēlieties atbalstītos kontu tipus, kas atbilst tiem, kuri pievienosies.
2. Pievienojiet **Tīmekļa** novirzīšanas URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Vietējai izstrādei izmantojiet pārlūkprogrammas Heym izcelsmi ar to pašu ceļu.
3. Sadaļā **API atļaujas** pievienojiet Microsoft Graph deleģētās atļaujas `Calendars.ReadWrite`, `User.Read` un `offline_access`. Piešķiriet administratora piekrišanu, kad Jūsu organizācija to pieprasa.
4. Sadaļā **Sertifikāti un noslēpumi** izveidojiet klienta noslēpumu un nokopējiet tā **Vērtību**.
5. Atveriet **Dashboard → Akreditācijas dati → Jauns → Outlook kalendārs (OAuth2)**, ievadiet nosaukumu, Lietojumprogrammas (klienta) ID, klienta noslēpumu un nomnieku, pēc tam noklikšķiniet uz **Savienot** un piesakieties ar kalendāra kontu. Atlasiet šos akreditācijas datus mezglā.

**Nomnieks** pēc noklusējuma ir `common`, kas pieņem darba, skolas un personīgos kontus. Ievadiet `organizations`, `consumers` vai savas organizācijas nomnieka ID vai domēnu (piemēram, `contoso.com`), lai sašaurinātu, kas var pievienoties. Piekļuves pilnvaras tiek šifrētas krātuvē un automātiski atjauninātas. Tie ir atsevišķi akreditācijas dati no Outlook Mail, tāpēc kalendāra workflow nekad neiegūst piekļuvi pastkastei.

## Darbības

| Darbība | Rīcība | Nepieciešamie lauki |
| --- | --- | --- |
| `read` | Atgriež kalendāra pieejamos un aizņemtos intervālus | Akreditācijas dati |
| `create` | Izveido plānotu notikumu, pievieno Teams sapulci un nosūta ielūgumus pa e-pastu | Nosaukums, sākuma laiks, beigu laiks |
| `update` | Atjaunina norādītos notikuma laukus un informē viesus | Notikuma ID un vismaz viens mainīts lauks |
| `delete` | Dzēš notikumu un informē viesus par atcelšanu | Notikuma ID |

## Konfigurācija

Tālāk norādītie teksta lauki pieņem izteiksmes. Visus laukus, tostarp abas izvēles rūtiņas, var nodrošināt Agent, kad šis mezgls ir pievienots kā rīks.

| Lauks | Noklusējums | Mērķis |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, pievienotā adrese, viens no Jūsu kalendāru nosaukumiem (piemēram, `Work`) vai kalendāra ID. Darbībai `read` arī citas personas e-pasta adrese |
| `ocTimeZone` | `UTC` | IANA josla, piemēram, `Europe/Berlin`, ko izmanto vietējiem datumiem un atbildes laikiem |
| `ocStartDate` | Pašreizējais laiks | Lasīšanas diapazona sākums kā ISO datums vai datetime |
| `ocEndDate` | Nākamā mēneša pirmā diena pusnaktī | Izslēdzošas lasīšanas diapazona beigas; maksimālais diapazons ir 60 kalendārās dienas |
| `ocIncludeBusyDetails` | `false` | Tikai read: iekļaut notikumu nosaukumus un dalībniekus `busy_slots`; Būla vērtība, nevis izteiksmes lauks |
| `ocEventId` | Tukšs | Notikuma ID darbībām update/delete; izmantojiet atgriezto `event_id`, nevis Teams saiti |
| `ocTitle` | Tukšs | Ielūguma nosaukums; nepieciešams darbībā create |
| `ocDescription` | Tukšs | Ielūguma teksts |
| `ocStartTime` | Tukšs | Sapulces sākums, piemēram, `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tukšs | Sapulces beigas; jābūt pēc sākuma |
| `ocAttendees` | Tukšs | Ar komatu/semikolu/rindiņas pārtraukumu atdalīti e-pasti vai JSON masīvs ar e-pasta virknēm |
| `ocLocation` | Tukšs | Neobligāta telpa vai adrese līdzās Teams sapulcei |
| `ocTeamsMeeting` | `true` | Tikai create: pievienot Teams sapulci, kad kalendārs to atļauj; Būla vērtība, nevis izteiksmes lauks |

### Kurš kalendārs

- `primary` (vai Jūsu paša adrese) ir konta noklusējuma kalendārs.
- Kalendāra nosaukums, piemēram, `Work` vai `Family`, atlasa vienu no Jūsu citiem kalendāriem; nosaukumi tiek saskaņoti, neņemot vērā lielo/mazo burtu. Kad diviem kalendāriem ir vienāds nosaukums, izmantojiet kalendāra ID.
- Citas personas e-pasta adrese darbojas tikai darbībā `read`. Heym lasa viņu brīvos/aizņemtos laikus caur Microsoft grafika API, tāpat kā Outlook plānošanas palīgā. Microsoft 365 tas aptver organizācijas kolēģus; ārpus tās personai ir jākoplieto savs kalendārs ar Jums. Notikumi tiek izveidoti tikai pievienotā konta paša kalendāros.
- `update` un `delete` atrod notikumu pēc tā ID jebkurā no Jūsu kalendāriem, tāpēc tie šo lauku neizmanto.

### Pieejamie laika posmi

Noklusējuma lasīšana 6. novembrī aptver laiku no 6. novembra pašreizējā laika līdz **1. decembrim plkst. 00:00** izvēlētajā laika joslā. Nododiet `ocEndDate`, lai pieprasītu septiņas dienas, paplašinātu līdz nākamajam mēnesim vai saīsinātu logu. Diapazons, kas pārsniedz 60 dienas, apgriezts diapazons vai nederīgs datums tiek noraidīts pirms Microsoft izsaukšanas.

Notikumi, kas parādīti kā **Aizņemts**, **Provizorisks**, **Prombūtnē** (ārpus biroja) vai ar nezināmu statusu, aizņem laiku. **Brīvs** un **Strādā citur** neaizņem, un atceltas sapulces nekad neaizņem. Atkārtotas sapulces tiek izvērstas to norisēs, un visas dienas notikums aizņem visas savas dienas izvēlētajā laika joslā. Aizņemtie intervāli tiek apvienoti un atņemti no pieprasītā loga. `available_slots` satur nepārtrauktas nepilnības ar `start` un `end` laika zīmogiem; tas nesadala tās sapulces izmēra spraugās un nepiemēro darba laiku.

Kalendārs vai kolēģis, kura pieejamību nevar nolasīt, atgriež kļūdu, nekad tukšu aizņemto sarakstu. Pieejamības lasīšana neaizņem laiku.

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

### Iekļaut aizņemto notikumu detaļas

Opcijā **Lasīt pieejamos laika posmus** iespējojiet **Iekļaut aizņemto notikumu detaļas** (`ocIncludeBusyDetails: true`), lai katram aizņemtajam posmam pievienotu notikuma `title` un `attendees`. Tā **pēc noklusējuma ir izslēgta**: tad notikumu nosaukumi netiek pieprasīti vispār un aizņemtie posmi saglabā formu `{start, end}`.

Kad tā ir iespējota, katrs bloķējošais notikums kļūst par atsevišķu aizņemtu posmu ar `{start, end, title, attendees}`; pārklājošies notikumi paliek atsevišķi, lai katrs saglabātu savas detaļas. `attendees` uzskaita viesu e-pasta adreses bez telpām un citiem resursiem, un ir tukšs saraksts notikumam bez viesiem. Citas personas kalendārā `title` parādās tikai tad, kad viņu organizācija koplieto notikumu tematus, un ir `null` privātiem notikumiem, un `attendees` vienmēr ir `null`. `available_slots` un `count` ir vienādi abos gadījumos.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Publiskam rezervācijas workflow turiet opciju izslēgtu, ja vien nevēlaties iekļaut notikumu detaļas workflow izvadē un vēsturē.

### Sapulces rezervēšana

1. Izpildiet `read` mezglu ar workflow īpašnieka akreditācijas datiem un `ocCalendarId: "primary"`.
2. Parādiet `available_slots` savā rezervācijas saskarnē. Apmeklētājs izvēlas sākuma/beigu laikus un ievada e-pasta adresi.
3. Nododiet `email`, `startTime` un `endTime` kā workflow ievades. Pirms notikuma izveides vēlreiz pārbaudiet izvēlēto diapazonu, jo pieejamība var būt mainījusies.
4. Izpildiet `create` ar **tā paša īpašnieka akreditācijas datiem**. Apmeklētājam nav nepieciešams Microsoft konts; viņa e-pasts ir dalībnieks un saņem Teams ielūgumu.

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

Outlook nosūta ielūgumus pa e-pastu, kad notikums tiek izveidots, izmaiņas, kad tas tiek atjaunināts, un atcelšanas, kad tas tiek dzēsts, ja vien pievienotais konts organizēja sapulci. Kāda cita organizētas sapulces dzēšana noņem to tikai no šī kalendāra. Brīvo/aizņemto laiku pārbaude un notikuma izveide ir atsevišķi pieprasījumi, tāpēc vienlaicīgas rezervācijas prasa koordināciju rezervācijas lietotnē.

### Teams sapulces

**Pievienot Teams sapulci** pēc noklusējuma ir ieslēgts. Darba un skolas konti saņem Teams sapulci ar pievienošanās saiti ielūgumā. Personīgie Outlook.com konti nevar izveidot Teams sapulces caur Microsoft Graph, tāpēc notikums tiek izveidots bez tās un `teams_status` ir `unavailable`. Izslēdziet opciju klātienes sapulcēm.

### Exchange Server (on-premises)

`outlook_calendar` akreditācijas dati var pieteikties organizācijas pašas Exchange Server, nevis Microsoft kontā (**Pieteikties → Exchange Server (on-premises)**: e-pasta adrese un Windows parole; neobligāts lietotājvārds un serveris). Katra darbība darbojas tāpat; kolēģa brīvie/aizņemtie laiki nāk no Exchange pieejamības. Exchange Server nav Teams, tāpēc notikumi tiek izveidoti bez saites un `teams_status` ir `unavailable`.

### Atjauninājumi

Tukši lauki saglabā savas esošās vērtības. Nododiet gan sākuma, gan beigu laiku, lai pārplānotu. Nodrošinātais dalībnieku saraksts aizstāj pašreizējos viesus; izmantojiet JSON virkni `[]`, lai tos visus noņemtu. Teams sapulce tiek saglabāta. Teams sapulces apraksta aizstāšana aizstāj ielūguma tekstu, tostarp Teams pievienoto pievienošanās informāciju; `teams_url` turpina darboties.

## Izvade

| Darbība | Izvades lauki |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` ir `ready`, kad pievienošanās saite ir pieejama, `pending`, kad Teams to vēl nav atgriezis, `unavailable`, kad konts nevar izveidot Teams sapulces, un `off`, kad notikumam tādas nav. `web_link` atver notikumu Outlook tīmeklī. Notikumu ID paliek tie paši, kad notikums pārvietojas uz citu kalendāru.

Izmantojiet `$Availability.available_slots` vai `$Booking.teams_url` lejupstraumes mezglos. Katra darbība arī atgriež `status: "success"` un savu `operation`.

## Saistītie

- [Google Meet](google-meet-node.md) Google kalendāram
- [Outlook Trigger](outlook-trigger-node.md)
- [Akreditācijas dati](../reference/credentials.md)
- [Trešo Pušu Integrācijas](../reference/integrations.md)
- [Akreditācijas datu koplietošana](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
