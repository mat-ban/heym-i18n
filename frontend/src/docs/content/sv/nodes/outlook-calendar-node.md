# Outlook-kalender

Hitta ledig tid i en Outlook.com- eller Microsoft 365-kalender och skapa, uppdatera eller ta bort mötesinbjudningar med Microsoft Teams-länkar, deltagarnas e-postadresser och valda tider. Det anslutna Microsoft-kontot äger händelsen; deltagarna får Outlook-inbjudningar via e-post. Det fungerar för personliga Outlook.com-, Hotmail- och Live-konton och för kalendrar för arbete eller skola i Microsoft 365 (Exchange Online).

## Anslut kontot

1. Öppna **Appregistreringar** i [Microsoft Entra administrationscenter](https://entra.microsoft.com) och välj den app som används för [Outlook Mail](outlook-trigger-node.md), eller skapa en ny registrering. Välj de kontotyper som stöds och som matchar vilka som ska ansluta.
2. Lägg till en **Webb**-omdirigerings-URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Använd webbläsarens Heym-origin med samma sökväg för lokal utveckling.
3. Lägg till de delegerade Microsoft Graph-behörigheterna `Calendars.ReadWrite`, `User.Read` och `offline_access` under **API-behörigheter**. Bevilja administratörens medgivande när organisationen kräver det.
4. Skapa en klienthemlighet under **Certifikat och hemligheter** och kopiera dess **Värde**.
5. Öppna **Dashboard → Autentiseringsuppgifter → Ny → Outlook-kalender (OAuth2)**, ange ett namn, applikations-ID (klient), klienthemligheten och klientorganisationen, klicka sedan på **Anslut** och logga in med kalenderns konto. Välj denna autentiseringsuppgift på noden.

**Klientorganisation** är `common` som standard, vilket accepterar arbets-, skol- och personliga konton. Ange `organizations`, `consumers` eller organisationens klientorganisations-ID eller domän (till exempel `contoso.com`) för att begränsa vilka som kan ansluta. Tokens krypteras i lagringen och uppdateras automatiskt. Detta är en separat autentiseringsuppgift från Outlook Mail, så en kalenderworkflow får aldrig åtkomst till brevlådan.

## Åtgärder

| Åtgärd | Beteende | Obligatoriska fält |
| --- | --- | --- |
| `read` | Returnera lediga och upptagna intervall för en kalender | Autentiseringsuppgift |
| `create` | Skapa en tidsatt händelse, lägg till ett Teams-möte och e-posta inbjudningar | Titel, starttid, sluttid |
| `update` | Uppdatera angivna händelsefält och meddela gäster | Händelse-ID och minst ett ändrat fält |
| `delete` | Ta bort händelsen och meddela gästerna om avbokning | Händelse-ID |

## Konfiguration

Textfälten nedan accepterar uttryck. Alla fält, inklusive de två kryssrutorna, kan anges av en Agent när noden är kopplad som ett verktyg.

| Fält | Standard | Syfte |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, den anslutna adressen, ett av kalenderns namn (till exempel `Work`) eller ett kalender-ID. För `read` även en annan persons e-postadress |
| `ocTimeZone` | `UTC` | IANA-zon, till exempel `Europe/Berlin`, som används för lokala datum och svarstider |
| `ocStartDate` | Aktuell tid | Start för läsintervallet, som ISO-datum eller datum och tid |
| `ocEndDate` | Första dagen i följande månad vid midnatt | Exklusivt slut på läsintervallet; maximalt intervall är 60 kalenderdagar |
| `ocIncludeBusyDetails` | `false` | Endast read: välj att ta med händelsetitlar och deltagare i `busy_slots`; booleskt, inte ett uttrycksfält |
| `ocEventId` | Tomt | Händelse-ID för update/delete; använd det returnerade `event_id`, inte Teams-länken |
| `ocTitle` | Tomt | Inbjudningens titel; obligatoriskt vid create |
| `ocDescription` | Tomt | Inbjudningens text |
| `ocStartTime` | Tomt | Mötets start, till exempel `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tomt | Mötets slut; måste vara efter starten |
| `ocAttendees` | Tomt | E-postadresser separerade med kommatecken, semikolon eller radbrytning, eller en JSON-array med e-poststrängar |
| `ocLocation` | Tomt | Valfritt rum eller adress vid sidan av Teams-mötet |
| `ocTeamsMeeting` | `true` | Endast create: lägg till ett Teams-möte när kalendern tillåter det; booleskt, inte ett uttrycksfält |

### Vilken kalender

- `primary` (eller den egna adressen) är kontots standardkalender.
- Ett kalendernamn som `Work` eller `Family` väljer en av kontots andra kalendrar; namn matchas utan hänsyn till skiftläge. När två kalendrar har samma namn används kalender-ID:t i stället.
- En annan persons e-postadress fungerar endast för `read`. Heym läser personens ledig/upptagen via Microsofts schema-API, samma vy som Outlooks schemaläggningsassistent. I Microsoft 365 omfattar det kollegor i organisationen; utanför den måste personen dela sin kalender. Händelser skapas endast i det anslutna kontots egna kalendrar.
- `update` och `delete` hittar händelsen via dess ID i vilken av kontots kalendrar som helst, så de använder inte detta fält.

### Tillgängliga tidsluckor

Den 6 november omfattar standardläsningen den aktuella tiden den 6 november till och med **1 december 00:00**, i den valda tidszonen. Ange `ocEndDate` för att begära sju dagar, förlänga in i nästa månad eller förkorta fönstret. Ett intervall över 60 dagar, ett inverterat intervall eller ett ogiltigt datum avvisas innan Microsoft anropas.

Händelser som visas som **Upptaget**, **Preliminärt**, **Borta** (utanför kontoret) eller med okänd status blockerar tid. **Ledig** och **Arbetar någon annanstans** gör det inte, och avbokade möten gör det aldrig. Återkommande möten expanderas till sina förekomster, och en heldagshändelse blockerar hela sina dagar i den valda tidszonen. Upptagna intervall slås samman och subtraheras från det begärda fönstret. `available_slots` innehåller sammanhängande luckor med tidsstämplar `start` och `end`; det delar inte upp dem i mötesstora luckor eller tillämpar arbetstider.

En kalender eller kollega vars tillgänglighet inte kan läsas returnerar ett fel, aldrig en tom upptagenlista. Att läsa tillgänglighet reserverar ingen tid.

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

### Inkludera detaljer för upptagna händelser

Aktivera **Inkludera detaljer för upptagna händelser** (`ocIncludeBusyDetails: true`) under **Läs tillgängliga tidsluckor** för att lägga till varje händelses `title` och `attendees` i de upptagna luckorna. Det är **avstängt som standard**: då begärs händelsetitlar inte alls och upptagna luckor behåller formen `{start, end}`.

När det är aktiverat blir varje blockerande händelse en egen upptagen lucka med `{start, end, title, attendees}`; överlappande händelser förblir separata så att var och en behåller sina detaljer. `attendees` listar gästernas e-postadresser utan rum och andra resurser, och är en tom lista för en händelse utan gäster. För en annan persons kalender visas `title` endast när personens organisation delar händelseämnen och är `null` för privata händelser, och `attendees` är alltid `null`. `available_slots` och `count` är desamma oavsett.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

För en offentlig bokningsworkflow bör alternativet vara avstängt om inte händelsedetaljer ska ingå i workflowets utdata och historik.

### Boka tid med mig

1. Kör en `read`-nod med workflowets ägares autentiseringsuppgift och `ocCalendarId: "primary"`.
2. Visa `available_slots` i bokningsgränssnittet. Besökaren väljer start- och sluttider och anger en e-postadress.
3. Skicka `email`, `startTime` och `endTime` som workflow-indata. Kontrollera det valda intervallet igen innan händelsen skapas, eftersom tillgängligheten kan ha ändrats.
4. Kör `create` med **samma ägares autentiseringsuppgift**. Besökaren behöver inget Microsoft-konto; dennes e-post är en deltagare och får en Teams-inbjudan.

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

Outlook e-postar inbjudningarna när händelsen skapas, ändringarna när den uppdateras och avbokningarna när den tas bort, så länge det anslutna kontot organiserade mötet. Att ta bort ett möte som någon annan organiserade tar bara bort det från denna kalender. En ledig/upptagen-kontroll och skapandet av händelsen är separata förfrågningar, så samtidiga bokningar kräver samordning i bokningsprogrammet.

### Teams-möten

**Lägg till Teams-möte** är på som standard. Arbets- och skolkonton får ett Teams-möte med deltagarlänken i inbjudan. Personliga Outlook.com-konton kan inte skapa Teams-möten via Microsoft Graph, så händelsen skapas utan ett och `teams_status` är `unavailable`. Stäng av alternativet för fysiska möten.

### Exchange Server (lokal installation)

En `outlook_calendar`-autentiseringsuppgift kan logga in på en organisations egen Exchange Server i stället för ett Microsoft-konto (**Logga in med → Exchange Server (lokal installation)**: e-postadress och Windows-lösenord; valfritt användarnamn och server). Varje åtgärd fungerar på samma sätt; en kollegas ledig/upptagen kommer från Exchange-tillgänglighet. Exchange Server har inga Teams, så händelser skapas utan länk och `teams_status` är `unavailable`.

### Uppdateringar

Tomma fält behåller sina befintliga värden. Ange både start- och sluttid för att boka om. En angiven deltagarlista ersätter de nuvarande gästerna; använd JSON-strängen `[]` för att ta bort dem alla. Teams-mötet behålls. Om beskrivningen av ett Teams-möte ersätts ersätts inbjudningstexten, inklusive de deltagardetaljer som Teams lade till; `teams_url` fortsätter att fungera.

## Utdata

| Åtgärd | Utdatafält |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` är `ready` när deltagarlänken är tillgänglig, `pending` när Teams ännu inte har returnerat den, `unavailable` när kontot inte kan skapa Teams-möten och `off` när händelsen inte har något. `web_link` öppnar händelsen i Outlook på webben. Händelse-ID:n förblir desamma när händelsen flyttas till en annan kalender.

Använd `$Availability.available_slots` eller `$Booking.teams_url` i nedströmsnoder. Varje åtgärd returnerar även `status: "success"` och sin `operation`.

## Relaterat

- [Google Meet](google-meet-node.md) för Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Autentiseringsuppgifter](../reference/credentials.md)
- [Integrationer](../reference/integrations.md)
- [Delning av autentiseringsuppgifter](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
