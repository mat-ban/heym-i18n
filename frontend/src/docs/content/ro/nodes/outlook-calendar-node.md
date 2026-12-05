# Outlook Calendar

Găsiți timp disponibil într-un calendar Outlook.com sau Microsoft 365 și creați, actualizați sau ștergeți invitații la întâlniri cu linkuri Microsoft Teams, emailuri ale participanților și ore selectate. Contul Microsoft conectat este proprietarul evenimentului; participanții primesc invitațiile Outlook prin email. Funcționează pentru conturi personale Outlook.com, Hotmail și Live și pentru calendare de serviciu sau școlare în Microsoft 365 (Exchange Online).

## Conectați-vă contul

1. În [Microsoft Entra admin center](https://entra.microsoft.com), deschideți **App registrations** și selectați aplicația pe care o utilizați pentru [Outlook Mail](outlook-trigger-node.md) sau creați o înregistrare nouă. Alegeți tipurile de cont acceptate care corespund celor care se vor conecta.
2. Adăugați un URI de redirecționare **Web**: `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Pentru dezvoltare locală, utilizați originea Heym din browserul dumneavoastră cu aceeași cale.
3. La **API permissions**, adăugați permisiunile delegate Microsoft Graph `Calendars.ReadWrite`, `User.Read` și `offline_access`. Acordați consimțământul de administrator când organizația dumneavoastră îl solicită.
4. La **Certificates & secrets**, creați un secret de client și copiați-i **Value**.
5. Deschideți **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, introduceți un nume, Application (client) ID, secretul de client și tenantul, apoi faceți clic pe **Connect** și autentificați-vă cu contul calendarului. Selectați această acreditare pe nod.

**Tenant** este `common` implicit, ceea ce acceptă conturi de serviciu, școlare și personale. Introduceți `organizations`, `consumers` sau ID-ul de tenant ori domeniul organizației dumneavoastră (de exemplu `contoso.com`) pentru a restrânge cine se poate conecta. Tokenurile sunt criptate în spațiul de stocare și reîmprospătate automat. Aceasta este o acreditare separată de Outlook Mail, astfel încât un workflow de calendar nu primește niciodată acces la căsuța poștală.

## Operațiuni

| Operațiune | Comportament | Câmpuri obligatorii |
| --- | --- | --- |
| `read` | Returnează intervalele disponibile și ocupate pentru un calendar | Acreditare |
| `create` | Creează un eveniment programat, adaugă o întâlnire Teams și trimite invitații prin email | Titlu, oră de început, oră de sfârșit |
| `update` | Actualizează câmpurile furnizate ale evenimentului și notifică oaspeții | ID eveniment și cel puțin un câmp modificat |
| `delete` | Șterge evenimentul și notifică oaspeții cu privire la anulare | ID eveniment |

## Configurare

Câmpurile text de mai jos acceptă expresii. Toate câmpurile, inclusiv cele două casete de selectare, pot fi furnizate de un Agent atunci când acest nod este atașat ca instrument.

| Câmp | Implicit | Scop |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, adresa conectată, unul dintre numele calendarelor dumneavoastră (precum `Work`) sau un ID de calendar. Pentru `read`, și adresa de email a unei alte persoane |
| `ocTimeZone` | `UTC` | Zonă IANA, precum `Europe/Berlin`, utilizată pentru date locale și timpi de răspuns |
| `ocStartDate` | Ora curentă | Începutul intervalului de citire, ca dată ISO sau datetime |
| `ocEndDate` | Prima zi a lunii următoare la miezul nopții | Sfârșitul exclusiv al intervalului de citire; intervalul maxim este de 60 de zile calendaristice |
| `ocIncludeBusyDetails` | `false` | Doar citire: includeți titlurile evenimentelor și participanții în `busy_slots`; boolean, nu un câmp de expresie |
| `ocEventId` | Gol | ID de eveniment pentru update/delete; utilizați `event_id` returnat, nu linkul Teams |
| `ocTitle` | Gol | Titlul invitației; obligatoriu la creare |
| `ocDescription` | Gol | Textul invitației |
| `ocStartTime` | Gol | Începutul întâlnirii, de exemplu `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Gol | Sfârșitul întâlnirii; trebuie să fie după început |
| `ocAttendees` | Gol | Emailuri separate prin virgulă/punct și virgulă/linie nouă sau o matrice JSON de șiruri de email |
| `ocLocation` | Gol | Sală sau adresă opțională alături de întâlnirea Teams |
| `ocTeamsMeeting` | `true` | Doar creare: adaugă o întâlnire Teams când calendarul o permite; boolean, nu un câmp de expresie |

### Care calendar

- `primary` (sau propria adresă) este calendarul implicit al contului.
- Un nume de calendar precum `Work` sau `Family` selectează unul dintre celelalte calendare ale dumneavoastră; numele sunt potrivite fără a ține cont de majuscule. Când două calendare au același nume, utilizați ID-ul calendarului.
- Adresa de email a unei alte persoane funcționează doar pentru `read`. Heym citește disponibilitatea acesteia prin API-ul de programări Microsoft, aceeași vedere ca Scheduling Assistant din Outlook. În Microsoft 365, aceasta acoperă colegii din organizația dumneavoastră; în afara ei, persoana trebuie să își partajeze calendarul cu dumneavoastră. Evenimentele sunt create doar în calendarele proprii ale contului conectat.
- `update` și `delete` găsesc evenimentul după ID-ul său în oricare dintre calendarele dumneavoastră, așa că nu utilizează acest câmp.

### Intervale de timp disponibile

Pe 6 noiembrie, citirea implicită acoperă intervalul de la ora curentă din 6 noiembrie până la **1 decembrie, 00:00**, în fusul orar selectat. Transmiteți `ocEndDate` pentru a solicita șapte zile, a extinde în luna următoare sau a scurta fereastra. Un interval de peste 60 de zile, un interval inversat sau o dată nevalidă sunt respinse înainte de a apela Microsoft.

Evenimentele afișate ca **Busy**, **Tentative**, **Away** (absent din birou) sau cu un status necunoscut blochează timpul. Evenimentele **Free** și **Working elsewhere** nu blochează, iar întâlnirile anulate nu blochează niciodată. Întâlnirile recurente sunt extinse în aparițiile lor, iar un eveniment de o zi întreagă blochează toate zilele sale în fusul orar selectat. Intervalele ocupate sunt îmbinate și scăzute din fereastra solicitată. `available_slots` conține goluri continue cu marcaje temporale `start` și `end`; nu le împarte în intervale de dimensiunea unei întâlniri și nu aplică programul de lucru.

Un calendar sau un coleg a cărui disponibilitate nu poate fi citită returnează o eroare, niciodată o listă goală de intervale ocupate. Citirea disponibilității nu rezervă un interval.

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

### Includerea detaliilor evenimentelor ocupate

La **Read Available Time Slots**, activați **Include Busy Event Details** (`ocIncludeBusyDetails: true`) pentru a adăuga `title` și `attendees` ale fiecărui eveniment la intervalele ocupate. Este **dezactivat implicit**: atunci titlurile evenimentelor nu sunt solicitate deloc, iar intervalele ocupate păstrează forma `{start, end}`.

Când este activat, fiecare eveniment care blochează devine propriul interval ocupat cu `{start, end, title, attendees}`; evenimentele care se suprapun rămân separate, astfel încât fiecare își păstrează detaliile. `attendees` enumeră adresele de email ale oaspeților fără săli și alte resurse și este o listă goală pentru un eveniment fără oaspeți. Pentru calendarul unei alte persoane, `title` apare doar când organizația acesteia partajează subiectele evenimentelor și este `null` pentru evenimentele private, iar `attendees` este întotdeauna `null`. `available_slots` și `count` sunt aceleași în ambele cazuri.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Pentru un workflow public de rezervare, păstrați opțiunea dezactivată dacă nu intenționați să includeți detaliile evenimentelor în ieșirea și istoricul workflow-ului.

### Programați o întâlnire cu mine

1. Rulați un nod `read` folosind acreditarea proprietarului workflow-ului și `ocCalendarId: "primary"`.
2. Afișați `available_slots` în interfața dumneavoastră de rezervare. Vizitatorul alege orele de început/sfârșit și introduce o adresă de email.
3. Transmiteți `email`, `startTime` și `endTime` ca intrări de workflow. Reverificați intervalul selectat înainte de a crea evenimentul, deoarece disponibilitatea se poate schimba.
4. Rulați `create` cu **aceeași acreditare a proprietarului**. Vizitatorul nu are nevoie de un cont Microsoft; emailul său este un participant și primește o invitație Teams.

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

Outlook trimite invitațiile prin email când evenimentul este creat, modificările când este actualizat și anulările când este șters, atâta timp cât contul conectat a organizat întâlnirea. Ștergerea unei întâlniri organizate de altcineva o elimină doar din acest calendar. Verificarea disponibilității și crearea evenimentului sunt cereri separate, așa că rezervările simultane necesită coordonare în aplicația de rezervare.

### Întâlniri Teams

**Add Teams meeting** este activat implicit. Conturile de serviciu și școlare primesc o întâlnire Teams cu linkul de alăturare în invitație. Conturile personale Outlook.com nu pot crea întâlniri Teams prin Microsoft Graph, așa că evenimentul este creat fără una și `teams_status` este `unavailable`. Dezactivați opțiunea pentru întâlniri în persoană.

### Exchange Server (on-premises)

O acreditare `outlook_calendar` se poate autentifica la Exchange Server propriu al unei organizații în locul unui cont Microsoft (**Sign in with → Exchange Server (on-premises)**: adresă de email și parolă Windows; nume de utilizator și server opționale). Fiecare operațiune funcționează la fel; disponibilitatea unui coleg provine din disponibilitatea Exchange. Exchange Server nu are Teams, așa că evenimentele sunt create fără link și `teams_status` este `unavailable`.

### Actualizări

Câmpurile goale își păstrează valorile existente. Furnizați ambele ore de început/sfârșit pentru reprogramare. O listă de participanți furnizată îi înlocuiește pe oaspeții actuali; utilizați șirul JSON `[]` pentru a-i elimina pe toți. Întâlnirea Teams este păstrată. Înlocuirea descrierii unei întâlniri Teams înlocuiește textul invitației, inclusiv detaliile de alăturare adăugate de Teams; `teams_url` continuă să funcționeze.

## Ieșire

| Operațiune | Câmpuri de ieșire |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` este `ready` când linkul de alăturare este disponibil, `pending` când Teams nu l-a returnat încă, `unavailable` când contul nu poate crea întâlniri Teams și `off` când evenimentul nu are niciuna. `web_link` deschide evenimentul în Outlook pe web. ID-urile evenimentelor rămân aceleași când evenimentul se mută în alt calendar.

Utilizați `$Availability.available_slots` sau `$Booking.teams_url` în nodurile din aval. Fiecare operațiune returnează de asemenea `status: "success"` și `operation` aferentă.

## Resurse conexe

- [Google Meet](google-meet-node.md) pentru Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Acreditări](../reference/credentials.md)
- [Integrări](../reference/integrations.md)
- [Partajarea Acreditărilor](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
