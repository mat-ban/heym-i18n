# Outlook-agenda

Vind beschikbare tijdvakken in een Outlook.com- of Microsoft 365-agenda en maak, werk bij of verwijder vergaderuitnodigingen met Microsoft Teams-links, e-mailadressen van genodigden en geselecteerde tijden. Het gekoppelde Microsoft-account is eigenaar van de afspraak; genodigden ontvangen Outlook-uitnodigingen per e-mail. Het werkt voor persoonlijke Outlook.com-, Hotmail- en Live-accounts en voor werk- of schoolagenda's in Microsoft 365 (Exchange Online).

## Uw account koppelen

1. Open in het [Microsoft Entra-beheercentrum](https://entra.microsoft.com) **App registrations** en selecteer de app die u voor [Outlook Mail](./outlook-trigger-node.md) gebruikt, of maak een nieuwe registratie. Kies de ondersteunde accounttypen die passen bij wie zich gaat verbinden.
2. Voeg een **Web**-omleidings-URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback` toe. Gebruik voor lokale ontwikkeling de Heym-origin van uw browser met hetzelfde pad.
3. Voeg onder **API permissions** de gedelegeerde Microsoft Graph-machtigingen `Calendars.ReadWrite`, `User.Read` en `offline_access` toe. Verleen beheerderstoestemming wanneer uw organisatie dat vereist.
4. Maak onder **Certificates & secrets** een client secret aan en kopieer de **Value** ervan.
5. Open **Dashboard → Referenties → Nieuw → Outlook Calendar (OAuth2)**, voer een naam, de Application (client) ID, het client secret en de tenant in, klik op **Verbinden** en meld u aan met het account van de agenda. Selecteer deze referentie op de node.

**Tenant** is standaard `common`, wat werk-, school- en persoonlijke accounts accepteert. Voer `organizations`, `consumers` of de tenant-ID of het domein van uw organisatie in (bijvoorbeeld `contoso.com`) om te beperken wie zich kan verbinden. Tokens worden versleuteld opgeslagen en automatisch vernieuwd. Dit is een afzonderlijke referentie naast Outlook Mail, dus een agendaworkflow krijgt nooit toegang tot de mailbox.

## Bewerkingen

| Bewerking | Gedrag | Vereiste velden |
| --- | --- | --- |
| `read` | Beschikbare en bezette intervallen voor een agenda retourneren | Referentie |
| `create` | Een geplande afspraak maken, een Teams-vergadering toevoegen en uitnodigingen per e-mail versturen | Titel, starttijd, eindtijd |
| `update` | Opgegeven afspraakvelden bijwerken en gasten op de hoogte stellen | Afspraak-ID en ten minste één gewijzigd veld |
| `delete` | De afspraak verwijderen en gasten over de annulering informeren | Afspraak-ID |

## Configuratie

De onderstaande tekstvelden accepteren expressies. Alle velden, inclusief de twee selectievakjes, kunnen door een Agent worden geleverd wanneer deze node als tool is gekoppeld.

| Veld | Standaard | Doel |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, het verbonden adres, een van uw agendanamen (zoals `Work`) of een agenda-ID. Voor `read` ook het e-mailadres van iemand anders |
| `ocTimeZone` | `UTC` | IANA-zone, zoals `Europe/Berlin`, gebruikt voor lokale datums en reactietijden |
| `ocStartDate` | Huidige tijd | Start van het leesbereik, als ISO-datum of datetime |
| `ocEndDate` | Eerste dag van de volgende maand om middernacht | Exclusief einde van het leesbereik; maximaal bereik is 60 kalenderdagen |
| `ocIncludeBusyDetails` | `false` | Alleen-lezen: afspraaktitels en deelnemers opnemen in `busy_slots`; boolean, geen expressieveld |
| `ocEventId` | Leeg | Afspraak-ID voor update/delete; gebruik de geretourneerde `event_id`, niet de Teams-link |
| `ocTitle` | Leeg | Titel van de uitnodiging; vereist bij create |
| `ocDescription` | Leeg | Tekst van de uitnodiging |
| `ocStartTime` | Leeg | Start van de vergadering, bijvoorbeeld `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Leeg | Einde van de vergadering; moet na de start liggen |
| `ocAttendees` | Leeg | Door komma's/puntkomma's/regeleinden gescheiden e-mails of een JSON-array van e-mailstrings |
| `ocLocation` | Leeg | Optionele ruimte of adres naast de Teams-vergadering |
| `ocTeamsMeeting` | `true` | Alleen maken: een Teams-vergadering toevoegen wanneer de agenda dit toestaat; boolean, geen expressieveld |

### Welke agenda

- `primary` (of uw eigen adres) is de standaardagenda van het account.
- Een agendanaam zoals `Work` of `Family` selecteert een van uw andere agenda's; namen worden zonder onderscheid van hoofdletters en kleine letters vergeleken. Wanneer twee agenda's dezelfde naam hebben, gebruikt u in plaats daarvan de agenda-ID.
- Het e-mailadres van iemand anders werkt alleen voor `read`. Heym leest diens free/busy via de Schedule-API van Microsoft, dezelfde weergave als de planningsassistent van Outlook. In Microsoft 365 omvat dit collega's in uw organisatie; daarbuiten moet de persoon de agenda met u delen. Afspraken worden alleen gemaakt in de eigen agenda's van het gekoppelde account.
- `update` en `delete` vinden de afspraak op basis van de ID in elk van uw agenda's en gebruiken dit veld daarom niet.

### Beschikbare tijdvakken

Op 6 november omvat de standaard leesbewerking de huidige tijd op 6 november tot **1 december, 00:00**, in de geselecteerde tijdzone. Geef `ocEndDate` op om zeven dagen aan te vragen, tot in de volgende maand te reiken of het venster te verkorten. Een bereik van meer dan 60 dagen, een omgekeerd bereik of een ongeldige datum wordt geweigerd voordat Microsoft wordt aangeroepen.

Afspraken die als **Busy**, **Tentative**, **Away** (buiten kantoor) of met een onbekende status worden weergegeven, blokkeren tijd. **Free** en **Working elsewhere** doen dat niet, en geannuleerde vergaderingen nooit. Terugkerende vergaderingen worden uitgevouwen naar hun voorkomen, en een hele dag durende afspraak blokkeert de volledige dagen in de geselecteerde tijdzone. Bezette intervallen worden samengevoegd en van het aangevraagde venster afgetrokken. `available_slots` bevat aaneengesloten gaten met tijdstempels voor `start` en `end`; het splitst ze niet in vergaderformaat-slots en past geen werktijden toe.

Een agenda of collega waarvan de beschikbaarheid niet kan worden gelezen, retourneert een fout, nooit een lege lijst met bezette tijden. Het lezen van beschikbaarheid reserveert geen slot.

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

### Details van bezette afspraken toevoegen

Schakel onder **Read Available Time Slots** de optie **Include Busy Event Details** (`ocIncludeBusyDetails: true`) in om de `title` en `attendees` van elke afspraak aan de bezette slots toe te voegen. De optie staat **standaard uit**: afspraaktitels worden dan helemaal niet opgevraagd en bezette slots behouden de vorm `{start, end}`.

Wanneer ingeschakeld, wordt elke blokkerende afspraak een eigen bezet slot met `{start, end, title, attendees}`; overlappende afspraken blijven gescheiden zodat elk de eigen details behoudt. `attendees` vermeldt de e-mailadressen van de gasten zonder ruimtes en andere resources, en is een lege lijst voor een afspraak zonder gasten. Bij andermans agenda verschijnt `title` alleen wanneer de organisatie van die persoon afspraakonderwerpen deelt en is deze `null` voor privéafspraken, en `attendees` is altijd `null`. `available_slots` en `count` zijn in beide gevallen hetzelfde.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Voor een openbare boekingsworkflow laat u de optie uit, tenzij u afspraakdetails wilt opnemen in de uitvoer en geschiedenis van de workflow.

### Tijd met mij boeken

1. Voer een `read`-node uit met de referentie van de workflow-eigenaar en `ocCalendarId: "primary"`.
2. Toon `available_slots` in uw boekingsinterface. De bezoeker kiest start- en eindtijden en voert een e-mailadres in.
3. Geef `email`, `startTime` en `endTime` door als workflow-invoer. Controleer dat geselecteerde bereik opnieuw voordat u de afspraak maakt, omdat de beschikbaarheid kan zijn veranderd.
4. Voer `create` uit met de **referentie van dezelfde eigenaar**. De bezoeker heeft geen Microsoft-account nodig; diens e-mailadres is een deelnemer en ontvangt een Teams-uitnodiging.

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

Outlook verstuurt de uitnodigingen per e-mail wanneer de afspraak wordt gemaakt, de wijzigingen wanneer deze wordt bijgewerkt en annuleringen wanneer deze wordt verwijderd, zolang het gekoppelde account de vergadering heeft georganiseerd. Een vergadering verwijderen die iemand anders heeft georganiseerd, verwijdert deze alleen uit deze agenda. Een free/busy-controle en het maken van een afspraak zijn afzonderlijke verzoeken, dus gelijktijdige boekingen vereisen coördinatie in de boekingsapplicatie.

### Teams-vergaderingen

**Add Teams meeting** staat standaard aan. Werk- en schoolaccounts krijgen een Teams-vergadering met de deelnamelink in de uitnodiging. Persoonlijke Outlook.com-accounts kunnen via Microsoft Graph geen Teams-vergaderingen maken, dus wordt de afspraak zonder gemaakt en is `teams_status` `unavailable`. Schakel de optie uit voor fysieke vergaderingen.

### Exchange Server (on-premises)

Een `outlook_calendar`-referentie kan aanmelden bij een eigen Exchange Server van een organisatie in plaats van bij een Microsoft-account (**Sign in with → Exchange Server (on-premises)**: e-mailadres en Windows-wachtwoord; optionele gebruikersnaam en server). Elke bewerking werkt hetzelfde; de free/busy van een collega komt uit de Exchange-beschikbaarheid. Exchange Server heeft geen Teams, dus afspraken worden zonder link gemaakt en `teams_status` is `unavailable`.

### Updates

Lege velden behouden hun bestaande waarden. Geef beide start-/eindtijden op om te verplaatsen. Een opgegeven deelnemerslijst vervangt de huidige gasten; gebruik de JSON-string `[]` om ze allemaal te verwijderen. De Teams-vergadering blijft behouden. Het vervangen van de beschrijving van een Teams-vergadering vervangt de tekst van de uitnodiging, inclusief de deelnamegegevens die Teams eraan heeft toegevoegd; `teams_url` blijft werken.

## Uitvoer

| Bewerking | Uitvoervelden |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` is `ready` wanneer de deelnamelink beschikbaar is, `pending` wanneer Teams deze nog niet heeft geretourneerd, `unavailable` wanneer het account geen Teams-vergaderingen kan maken, en `off` wanneer de afspraak er geen heeft. `web_link` opent de afspraak in Outlook op het web. Afspraak-ID's blijven gelijk wanneer de afspraak naar een andere agenda verhuist.

Gebruik `$Availability.available_slots` of `$Booking.teams_url` in downstream-nodes. Elke bewerking retourneert ook `status: "success"` en de bijbehorende `operation`.

## Gerelateerd

- [Google Meet](google-meet-node.md) voor Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Referenties](../reference/credentials.md)
- [Integraties](../reference/integrations.md)
- [Referenties delen](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
