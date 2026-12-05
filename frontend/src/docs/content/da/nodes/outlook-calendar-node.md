# Outlook-kalender

Find ledig tid i en Outlook.com- eller Microsoft 365-kalender, og opret, opdater eller slet mødeinvitationer med Microsoft Teams-links, deltagernes e-mailadresser og valgte tider. Den forbundne Microsoft-konto ejer begivenheden; deltagerne modtager Outlook-invitationer via e-mail. Det virker til personlige Outlook.com-, Hotmail- og Live-konti og til kalendere til arbejde eller skole i Microsoft 365 (Exchange Online).

## Tilslut kontoen

1. Åbn **App-registreringer** i [Microsoft Entra-administrationscenter](https://entra.microsoft.com), og vælg den app, der bruges til [Outlook Mail](outlook-trigger-node.md), eller opret en ny registrering. Vælg de understøttede kontotyper, der matcher, hvem der skal oprette forbindelse.
2. Tilføj en **Web**-omdirigerings-URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Brug browserens Heym-origin med samme sti til lokal udvikling.
3. Tilføj under **API-tilladelser** de delegerede Microsoft Graph-tilladelser `Calendars.ReadWrite`, `User.Read` og `offline_access`. Giv administratorsamtykke, når organisationen kræver det.
4. Opret under **Certifikater og hemmeligheder** en klienthemmelighed, og kopiér dens **Værdi**.
5. Åbn **Dashboard → Legitimationsoplysninger → Ny → Outlook-kalender (OAuth2)**, indtast et navn, Applikations-id (klient), klienthemmeligheden og lejeren, klik derefter på **Opret forbindelse**, og log på med kalenderens konto. Vælg disse legitimationsoplysninger på noden.

**Lejer** er `common` som standard, hvilket accepterer arbejds-, skole- og personlige konti. Indtast `organizations`, `consumers` eller organisationens lejer-id eller domæne (f.eks. `contoso.com`) for at begrænse, hvem der kan oprette forbindelse. Tokens krypteres i lageret og fornyes automatisk. Dette er separate legitimationsoplysninger fra Outlook Mail, så et kalenderworkflow får aldrig adgang til postkassen.

## Handlinger

| Handling | Adfærd | Påkrævede felter |
| --- | --- | --- |
| `read` | Returnér ledige og optagede intervaller for en kalender | Legitimationsoplysninger |
| `create` | Opret en tidsbestemt begivenhed, tilføj et Teams-møde og send invitationer via e-mail | Titel, starttid, sluttid |
| `update` | Opdatér angivne begivenhedsfelter og underret gæster | Begivenheds-id og mindst ét ændret felt |
| `delete` | Slet begivenheden, og underret gæsterne om aflysning | Begivenheds-id |

## Konfiguration

Tekstfelterne nedenfor accepterer udtryk. Alle felter, inklusive de to afkrydsningsfelter, kan angives af en Agent, når noden er tilknyttet som værktøj.

| Felt | Standard | Formål |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, den forbundne adresse, et af kalendernes navne (f.eks. `Work`) eller et kalender-id. For `read` også en anden persons e-mailadresse |
| `ocTimeZone` | `UTC` | IANA-zone, f.eks. `Europe/Berlin`, der bruges til lokale datoer og svartider |
| `ocStartDate` | Aktuel tid | Start på læseintervallet som ISO-dato eller dato og tid |
| `ocEndDate` | Første dag i den følgende måned ved midnat | Eksklusiv slutning på læseintervallet; det maksimale interval er 60 kalenderdage |
| `ocIncludeBusyDetails` | `false` | Kun read: tilvælg begivenhedstitler og deltagere i `busy_slots`; boolsk, ikke et udtryksfelt |
| `ocEventId` | Tomt | Begivenheds-id til update/delete; brug det returnerede `event_id`, ikke Teams-linket |
| `ocTitle` | Tomt | Invitationens titel; påkrævet ved create |
| `ocDescription` | Tomt | Invitationens tekst |
| `ocStartTime` | Tomt | Mødets start, f.eks. `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tomt | Mødets slutning; skal komme efter starten |
| `ocAttendees` | Tomt | E-mails adskilt med komma, semikolon eller linjeskift eller et JSON-array af e-mailstrenge |
| `ocLocation` | Tomt | Valgfrit lokale eller adresse ud over Teams-mødet |
| `ocTeamsMeeting` | `true` | Kun create: tilføj et Teams-møde, når kalenderen tillader det; boolsk, ikke et udtryksfelt |

### Hvilken kalender

- `primary` (eller den egne adresse) er kontoens standardkalender.
- Et kalendernavn som `Work` eller `Family` vælger en af kontoens andre kalendere; navne matches uden hensyn til store og små bogstaver. Når to kalendere har samme navn, bruges kalender-id'et i stedet.
- En anden persons e-mailadresse virker kun til `read`. Heym læser personens ledige/optagede tider via Microsofts skema-API, samme visning som Outlooks planlægningsassistent. I Microsoft 365 dækker det kolleger i organisationen; uden for den skal personen dele sin kalender. Begivenheder oprettes kun i den forbundne kontos egne kalendere.
- `update` og `delete` finder begivenheden via dens id i enhver af kontoens kalendere, så de bruger ikke dette felt.

### Ledige tidsintervaller

Den 6. november dækker standardlæsningen det aktuelle tidspunkt den 6. november til og med **1. december 00:00** i den valgte tidszone. Angiv `ocEndDate` for at anmode om syv dage, forlænge ind i den næste måned eller forkorte vinduet. Et interval over 60 dage, et omvendt interval eller en ugyldig dato afvises, før Microsoft kaldes.

Begivenheder, der vises som **Optaget**, **Foreløbig**, **Ude** (uden for kontoret) eller med ukendt status, blokerer tid. **Ledig** og **Arbejder andre steder** gør ikke, og aflyste møder gør aldrig. Tilbagevendende møder udvides til deres forekomster, og en heldagsbegivenhed blokerer hele sine dage i den valgte tidszone. Optagede intervaller flettes og trækkes fra det anmodede vindue. `available_slots` indeholder sammenhængende huller med tidsstemplerne `start` og `end`; det opdeler dem ikke i mødestore intervaller eller anvender arbejdstider.

En kalender eller kollega, hvis tilgængelighed ikke kan læses, returnerer en fejl, aldrig en tom optaget-liste. Læsning af tilgængelighed reserverer ingen tid.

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

### Medtag detaljer om optagede begivenheder

Aktivér **Medtag detaljer om optagede begivenheder** (`ocIncludeBusyDetails: true`) under **Læs ledige tidsintervaller** for at føje hver begivenheds `title` og `attendees` til de optagede intervaller. Det er **slået fra som standard**: så anmodes der slet ikke om begivenhedstitler, og optagede intervaller beholder formen `{start, end}`.

Når det er aktiveret, bliver hver blokerende begivenhed sit eget optagede interval med `{start, end, title, attendees}`; overlappende begivenheder forbliver separate, så hver beholder sine detaljer. `attendees` viser gæsternes e-mailadresser uden lokaler og andre ressourcer og er en tom liste for en begivenhed uden gæster. For en anden persons kalender vises `title` kun, når personens organisation deler begivenhedsemner, og er `null` for private begivenheder, og `attendees` er altid `null`. `available_slots` og `count` er de samme uanset.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Til et offentligt bookingworkflow bør indstillingen være slået fra, medmindre begivenhedsdetaljer skal indgå i workflowets output og historik.

### Book tid med mig

1. Kør en `read`-node med workflow-ejerens legitimationsoplysninger og `ocCalendarId: "primary"`.
2. Vis `available_slots` i bookinggrænsefladen. Den besøgende vælger start- og sluttider og indtaster en e-mailadresse.
3. Send `email`, `startTime` og `endTime` som workflow-input. Kontrollér det valgte interval igen, før begivenheden oprettes, fordi tilgængeligheden kan være ændret.
4. Kør `create` med **samme ejers legitimationsoplysninger**. Den besøgende behøver ikke en Microsoft-konto; deres e-mail er en deltager og modtager en Teams-invitation.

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

Outlook sender invitationerne via e-mail, når begivenheden oprettes, ændringerne, når den opdateres, og aflysningerne, når den slettes, så længe den forbundne konto arrangerede mødet. Sletning af et møde, som en anden arrangerede, fjerner det kun fra denne kalender. En ledig/optaget-kontrol og oprettelsen af begivenheden er separate forespørgsler, så samtidige bookinger kræver koordinering i bookingapplikationen.

### Teams-møder

**Tilføj Teams-møde** er slået til som standard. Arbejds- og skolekonti får et Teams-møde med deltagelseslinket i invitationen. Personlige Outlook.com-konti kan ikke oprette Teams-møder via Microsoft Graph, så begivenheden oprettes uden, og `teams_status` er `unavailable`. Slå indstillingen fra til fysiske møder.

### Exchange Server (on-premises)

`outlook_calendar`-legitimationsoplysninger kan logge på en organisations egen Exchange Server i stedet for en Microsoft-konto (**Log på med → Exchange Server (on-premises)**: e-mailadresse og Windows-adgangskode; valgfrit brugernavn og server). Hver handling virker på samme måde; en kollegas ledige/optagede tider kommer fra Exchange-tilgængelighed. Exchange Server har ingen Teams, så begivenheder oprettes uden link, og `teams_status` er `unavailable`.

### Opdateringer

Tomme felter beholder deres eksisterende værdier. Angiv både start- og sluttid for at flytte mødet. En angivet deltagerliste erstatter de nuværende gæster; brug JSON-strengen `[]` til at fjerne dem alle. Teams-mødet bevares. Erstatning af beskrivelsen af et Teams-møde erstatter invitationsteksten, inklusive de deltagelsesdetaljer, Teams tilføjede; `teams_url` bliver ved med at virke.

## Output

| Handling | Outputfelter |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` er `ready`, når deltagelseslinket er tilgængeligt, `pending`, når Teams endnu ikke har returneret det, `unavailable`, når kontoen ikke kan oprette Teams-møder, og `off`, når begivenheden ikke har noget. `web_link` åbner begivenheden i Outlook på nettet. Begivenheds-id'er forbliver de samme, når begivenheden flyttes til en anden kalender.

Brug `$Availability.available_slots` eller `$Booking.teams_url` i downstream-noder. Hver handling returnerer også `status: "success"` og sin `operation`.

## Relateret

- [Google Meet](google-meet-node.md) til Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Legitimationsoplysninger](../reference/credentials.md)
- [Integrationer](../reference/integrations.md)
- [Deling af legitimationsoplysninger](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
