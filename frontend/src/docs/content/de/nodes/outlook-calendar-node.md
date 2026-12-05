# Outlook-Kalender

Finde verfügbare Zeitfenster in einem Outlook.com- oder Microsoft 365-Kalender und erstelle, aktualisiere oder lösche Meeting-Einladungen mit Microsoft Teams-Links, Teilnehmer-E-Mails und ausgewählten Zeiten. Das verbundene Microsoft-Konto ist Eigentümer des Termins; Teilnehmer erhalten Outlook-Einladungen per E-Mail. Es funktioniert für persönliche Outlook.com-, Hotmail- und Live-Konten sowie für geschäftliche oder schulische Kalender in Microsoft 365 (Exchange Online).

## Konto verbinden

1. Öffne im [Microsoft Entra Admin Center](https://entra.microsoft.com) **App registrations** und wähle die App aus, die du für [Outlook Mail](./outlook-trigger-node.md) verwendest, oder erstelle eine neue Registrierung. Wähle die unterstützten Kontotypen, die dazu passen, wer sich verbinden wird.
2. Füge eine **Web**-Weiterleitungs-URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback` hinzu. Verwende für die lokale Entwicklung die Heym-Origin deines Browsers mit demselben Pfad.
3. Füge unter **API permissions** die delegierten Microsoft Graph-Berechtigungen `Calendars.ReadWrite`, `User.Read` und `offline_access` hinzu. Erteile die Administratorzustimmung, wenn deine Organisation sie verlangt.
4. Erstelle unter **Certificates & secrets** ein Client Secret und kopiere dessen **Value**.
5. Öffne **Dashboard → Anmeldedaten → Neu → Outlook Calendar (OAuth2)**, gib einen Namen, die Application (client) ID, das Client Secret und den Tenant ein, klicke dann auf **Verbinden** und melde dich mit dem Konto des Kalenders an. Wähle diese Anmeldedaten im Knoten aus.

**Tenant** ist standardmäßig `common`, was geschäftliche, schulische und persönliche Konten akzeptiert. Gib `organizations`, `consumers` oder die Tenant-ID bzw. Domain deiner Organisation ein (zum Beispiel `contoso.com`), um einzuschränken, wer sich verbinden kann. Tokens werden verschlüsselt gespeichert und automatisch aktualisiert. Dies sind eigene, von Outlook Mail getrennte Anmeldedaten, sodass ein Kalender-Workflow nie Zugriff auf das Postfach erhält.

## Operationen

| Operation | Verhalten | Erforderliche Felder |
| --- | --- | --- |
| `read` | Verfügbare und belegte Intervalle für einen Kalender zurückgeben | Anmeldedaten |
| `create` | Einen zeitgesteuerten Termin erstellen, eine Teams-Besprechung hinzufügen und Einladungen per E-Mail senden | Titel, Startzeit, Endzeit |
| `update` | Übergebene Terminfelder anpassen und Gäste benachrichtigen | Termin-ID und mindestens ein geändertes Feld |
| `delete` | Den Termin löschen und Gäste über die Absage benachrichtigen | Termin-ID |

## Konfiguration

Die folgenden Textfelder akzeptieren Ausdrücke. Alle Felder, einschließlich der beiden Kontrollkästchen, können von einem Agent bereitgestellt werden, wenn dieser Knoten als Tool angehängt ist.

| Feld | Standard | Zweck |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, die verbundene Adresse, einer deiner Kalendernamen (wie `Work`) oder eine Kalender-ID. Für `read` auch die E-Mail-Adresse einer anderen Person |
| `ocTimeZone` | `UTC` | IANA-Zeitzone, wie `Europe/Berlin`, verwendet für lokale Datumsangaben und Antwortzeiten |
| `ocStartDate` | Aktuelle Zeit | Start des Lesezeitraums als ISO-Datum oder Datetime |
| `ocEndDate` | Erster Tag des Folgemonats um Mitternacht | Exklusives Ende des Lesezeitraums; maximaler Bereich sind 60 Kalendertage |
| `ocIncludeBusyDetails` | `false` | Nur Lesen: Termintitel und Teilnehmer in `busy_slots` einbeziehen; Boolean, kein Ausdrucksfeld |
| `ocEventId` | Leer | Termin-ID für Update/Delete; verwende die zurückgegebene `event_id`, nicht den Teams-Link |
| `ocTitle` | Leer | Titel der Einladung; erforderlich beim Erstellen |
| `ocDescription` | Leer | Text der Einladung |
| `ocStartTime` | Leer | Beginn der Besprechung, zum Beispiel `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Leer | Ende der Besprechung; muss nach dem Start liegen |
| `ocAttendees` | Leer | Durch Komma/Semikolon/Zeilenumbruch getrennte E-Mails oder ein JSON-Array von E-Mail-Strings |
| `ocLocation` | Leer | Optionaler Raum oder Adresse zusätzlich zur Teams-Besprechung |
| `ocTeamsMeeting` | `true` | Nur Erstellen: eine Teams-Besprechung hinzufügen, wenn der Kalender es erlaubt; Boolean, kein Ausdrucksfeld |

### Welcher Kalender

- `primary` (oder deine eigene Adresse) ist der Standardkalender des Kontos.
- Ein Kalendername wie `Work` oder `Family` wählt einen deiner anderen Kalender aus; Namen werden ohne Berücksichtigung der Groß-/Kleinschreibung abgeglichen. Wenn zwei Kalender denselben Namen haben, verwende stattdessen die Kalender-ID.
- Die E-Mail-Adresse einer anderen Person funktioniert nur für `read`. Heym liest deren Free/Busy-Status über die Schedule-API von Microsoft, dieselbe Ansicht wie der Planungsassistent von Outlook. In Microsoft 365 deckt das Kollegen in deiner Organisation ab; außerhalb davon muss die Person ihren Kalender mit dir teilen. Termine werden nur in den eigenen Kalendern des verbundenen Kontos erstellt.
- `update` und `delete` finden den Termin über seine ID in jedem deiner Kalender und verwenden dieses Feld daher nicht.

### Verfügbare Zeitfenster

Am 6. November umfasst der Standard-Lesezeitraum die aktuelle Uhrzeit am 6. November bis **1. Dezember, 00:00**, in der ausgewählten Zeitzone. Gib `ocEndDate` an, um sieben Tage anzufordern, bis in den nächsten Monat zu reichen oder das Fenster zu verkürzen. Ein Bereich über 60 Tage, ein umgekehrter Bereich oder ein ungültiges Datum wird abgelehnt, bevor Microsoft aufgerufen wird.

Als **Busy**, **Tentative**, **Away** (außer Haus) angezeigte Termine oder Termine mit unbekanntem Status blockieren Zeit. **Free** und **Working elsewhere** tun das nicht, und abgesagte Besprechungen nie. Wiederkehrende Besprechungen werden in ihre Vorkommen aufgelöst, und ein ganztägiger Termin blockiert seine ganzen Tage in der ausgewählten Zeitzone. Belegte Intervalle werden zusammengeführt und vom angeforderten Zeitfenster abgezogen. `available_slots` enthält durchgehende Lücken mit `start`- und `end`-Zeitstempeln; es teilt sie nicht in besprechungsgroße Slots auf und wendet keine Arbeitszeiten an.

Ein Kalender oder Kollege, dessen Verfügbarkeit nicht gelesen werden kann, gibt einen Fehler zurück, nie eine leere Liste belegter Zeiten. Das Lesen der Verfügbarkeit reserviert keinen Slot.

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

### Details belegter Termine einbeziehen

Schalte unter **Read Available Time Slots** die Option **Include Busy Event Details** (`ocIncludeBusyDetails: true`) ein, um `title` und `attendees` jedes Termins zu den belegten Slots hinzuzufügen. Die Option ist **standardmäßig aus**: Termintitel werden dann gar nicht abgefragt, und belegte Slots behalten die Form `{start, end}`.

Wenn aktiviert, wird jeder blockierende Termin zu seinem eigenen belegten Slot mit `{start, end, title, attendees}`; überlappende Termine bleiben getrennt, damit jeder seine Details behält. `attendees` listet die E-Mail-Adressen der Gäste ohne Räume und andere Ressourcen auf und ist für einen Termin ohne Gäste eine leere Liste. Bei fremden Kalendern erscheint `title` nur, wenn deren Organisation Terminbetreffs teilt, und ist bei privaten Terminen `null`, und `attendees` ist immer `null`. `available_slots` und `count` bleiben in beiden Fällen gleich.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Für einen öffentlichen Buchungs-Workflow lässt du die Option aus, es sei denn, du möchtest Termindetails in der Ausgabe und im Verlauf des Workflows aufnehmen.

### Zeit mit mir buchen

1. Führe einen `read`-Knoten mit den Anmeldedaten des Workflow-Eigentümers und `ocCalendarId: "primary"` aus.
2. Zeige `available_slots` in deiner Buchungsoberfläche an. Der Besucher wählt Start-/Endzeiten und gibt eine E-Mail-Adresse ein.
3. Übergib `email`, `startTime` und `endTime` als Workflow-Eingaben. Prüfe den ausgewählten Bereich erneut, bevor du den Termin erstellst, da sich die Verfügbarkeit geändert haben kann.
4. Führe `create` mit den **Anmeldedaten desselben Eigentümers** aus. Der Besucher benötigt kein Microsoft-Konto; seine E-Mail ist ein Teilnehmer und erhält eine Teams-Einladung.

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

Outlook sendet die Einladungen per E-Mail, wenn der Termin erstellt wird, die Änderungen, wenn er aktualisiert wird, und Absagen, wenn er gelöscht wird, solange das verbundene Konto die Besprechung organisiert hat. Das Löschen einer Besprechung, die jemand anderes organisiert hat, entfernt sie nur aus diesem Kalender. Eine Free/Busy-Prüfung und das Erstellen von Terminen sind getrennte Anfragen, daher erfordern gleichzeitige Buchungen eine Koordination in der Buchungsanwendung.

### Teams-Besprechungen

**Add Teams meeting** ist standardmäßig eingeschaltet. Geschäftliche und schulische Konten erhalten eine Teams-Besprechung mit dem Beitrittslink in der Einladung. Persönliche Outlook.com-Konten können über Microsoft Graph keine Teams-Besprechungen erstellen, daher wird der Termin ohne eine solche erstellt und `teams_status` ist `unavailable`. Schalte die Option für persönliche Treffen aus.

### Exchange Server (On-Premises)

`outlook_calendar`-Anmeldedaten können sich bei einem eigenen Exchange Server einer Organisation anstelle eines Microsoft-Kontos anmelden (**Sign in with → Exchange Server (on-premises)**: E-Mail-Adresse und Windows-Passwort; optionaler Benutzername und Server). Jede Operation funktioniert auf dieselbe Weise; der Free/Busy-Status eines Kollegen kommt aus der Exchange-Verfügbarkeit. Exchange Server hat kein Teams, daher werden Termine ohne Link erstellt und `teams_status` ist `unavailable`.

### Aktualisierungen

Leere Felder behalten ihre bestehenden Werte. Gib beide Start-/Endzeiten an, um zu verschieben. Eine übergebene Teilnehmerliste ersetzt die aktuellen Gäste; verwende den JSON-String `[]`, um alle zu entfernen. Die Teams-Besprechung bleibt erhalten. Das Ersetzen der Beschreibung einer Teams-Besprechung ersetzt den Einladungstext einschließlich der Beitrittsdetails, die Teams hinzugefügt hat; `teams_url` funktioniert weiterhin.

## Ausgabe

| Operation | Ausgabefelder |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` ist `ready`, wenn der Beitrittslink verfügbar ist, `pending`, wenn Teams ihn noch nicht zurückgegeben hat, `unavailable`, wenn das Konto keine Teams-Besprechungen erstellen kann, und `off`, wenn der Termin keine hat. `web_link` öffnet den Termin in Outlook im Web. Termin-IDs bleiben gleich, wenn der Termin in einen anderen Kalender verschoben wird.

Verwende `$Availability.available_slots` oder `$Booking.teams_url` in nachgelagerten Knoten. Jede Operation gibt außerdem `status: "success"` und ihre `operation` zurück.

## Verwandte Themen

- [Google Meet](google-meet-node.md) für Google Calendar
- [Outlook-Trigger](outlook-trigger-node.md)
- [Anmeldedaten](../reference/credentials.md)
- [Integrationen](../reference/integrations.md)
- [Freigabe von Anmeldedaten](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
