# Outlook Calendar

Pronađite slobodno vrijeme u kalendaru Outlook.com ili Microsoft 365 i stvorite, ažurirajte ili izbrišite pozive za sastanke sa Teams poveznicama, e-poštom sudionika i odabranim terminima. Povezani Microsoft račun posjeduje događaj; sudionici primaju Outlook pozive e-poštom. Radi za osobne račune Outlook.com, Hotmail i Live te za poslovne ili školske kalendare u Microsoft 365 (Exchange Online).

## Povezivanje računa

1. U [Microsoft Entra admin center](https://entra.microsoft.com) otvorite **App registrations** i odaberite aplikaciju koju koristite za [Outlook Mail](outlook-trigger-node.md) ili izradite novu registraciju. Odaberite podržane tipove računa koji odgovaraju onima koji će se povezati.
2. Dodajte redirect URI **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Za lokalni razvoj upotrijebite origin Heyma u svom pregledniku s istom putanjom.
3. Pod **API permissions** dodajte delegirane dozvole Microsoft Grapha `Calendars.ReadWrite`, `User.Read` i `offline_access`. Dodijelite admin consent kada to vaša organizacija zahtijeva.
4. Pod **Certificates & secrets** izradite client secret i kopirajte njegovu **Value**.
5. Otvorite **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, unesite naziv, Application (client) ID, client secret i tenant, zatim kliknite **Connect** i prijavite se računom kalendara. Odaberite tu vjerodajnicu na čvoru.

**Tenant** je prema zadanim postavkama `common`, što prihvaća poslovne, školske i osobne račune. Unesite `organizations`, `consumers` ili ID tenanta ili domenu svoje organizacije (na primjer `contoso.com`) kako biste suzili tko se može povezati. Tokeni su kriptirani u pohrani i automatski se osvježavaju. Ovo je zasebna vjerodajnica od Outlook Mail, pa workflow kalendara nikada ne dobiva pristup poštanskom sandučiću.

## Operacije

| Operacija | Ponašanje | Obavezna polja |
| --- | --- | --- |
| `read` | Vraća intervale slobodnog i zauzetog vremena za kalendar | Vjerodajnica |
| `create` | Stvara događaj s vremenom, dodaje Teams sastanak i šalje pozive e-poštom | Naslov, vrijeme početka, vrijeme završetka |
| `update` | Ažurira dostavljena polja događaja i obavještava goste | ID događaja i najmanje jedno promijenjeno polje |
| `delete` | Briše događaj i obavještava goste o otkazivanju | ID događaja |

## Konfiguracija

Tekstualna polja u nastavku prihvaćaju izraze. Sva polja, uključujući dva potvrdna okvira, može dostaviti Agent kada je ovaj čvor priložen kao alat.

| Polje | Zadano | Svrha |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, povezana adresa, jedan od naziva vaših kalendara (kao `Work`) ili ID kalendara. Za `read`, također adresa e-pošte druge osobe |
| `ocTimeZone` | `UTC` | IANA zona, kao `Europe/Berlin`, koja se koristi za lokalne datume i vremena odgovora |
| `ocStartDate` | Trenutno vrijeme | Početak raspona čitanja, kao ISO datum ili datum-vrijeme |
| `ocEndDate` | Prvi dan sljedećeg mjeseca u ponoć | Isključivi kraj raspona čitanja; najveći raspon je 60 kalendarskih dana |
| `ocIncludeBusyDetails` | `false` | Samo čitanje: uključivanje naslova događaja i sudionika u `busy_slots`; boolean, ne polje izraza |
| `ocEventId` | Prazno | ID događaja za update/delete; koristite vraćeni `event_id`, ne Teams poveznicu |
| `ocTitle` | Prazno | Naslov poziva; obavezan pri create |
| `ocDescription` | Prazno | Tekst poziva |
| `ocStartTime` | Prazno | Početak sastanka, na primjer `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Prazno | Završetak sastanka; mora slijediti početak |
| `ocAttendees` | Prazno | E-pošte odvojene zarezom/točkom-zarezom/novim redom ili JSON polje e-mail stringova |
| `ocLocation` | Prazno | Neobavezna soba ili adresa uz Teams sastanak |
| `ocTeamsMeeting` | `true` | Samo create: dodavanje Teams sastanka kada to kalendar dopušta; boolean, ne polje izraza |

### Koji kalendar

- `primary` (ili vaša vlastita adresa) zadani je kalendar računa.
- Naziv kalendara kao `Work` ili `Family` odabire jedan od vaših drugih kalendara; nazivi se podudaraju bez obzira na velika i mala slova. Kada dva kalendara dijele naziv, upotrijebite ID kalendara.
- Adresa e-pošte druge osobe radi samo za `read`. Heym čita njihov free/busy putem Microsoftovog schedule API-ja, isti prikaz kao Outlookov **Scheduling Assistant**. U Microsoft 365 to pokriva kolege u vašoj organizaciji; izvan nje osoba mora podijeliti svoj kalendar s vama. Događaji se stvaraju samo u vlastitim kalendarima povezanog računa.
- `update` i `delete` pronalaze događaj prema njegovu ID-u u bilo kojem od vaših kalendara, pa ne koriste ovo polje.

### Dostupni termini

Šestog studenoga zadano čitanje pokriva trenutno vrijeme 6. studenoga do **1. prosinca, 00:00**, u odabranoj vremenskoj zoni. Proslijedite `ocEndDate` da zatražite sedam dana, proširite se na sljedeći mjesec ili skratite prozor. Raspon dulji od 60 dana, obrnuti raspon ili nevažeći datum odbija se prije poziva Microsoftu.

Događaji prikazani kao **Busy**, **Tentative**, **Away** (izvan ureda) ili s nepoznatim statusom blokiraju vrijeme. Događaji **Free** i **Working elsewhere** ne blokiraju, a otkazani sastanci nikada. Ponavljajući sastanci proširuju se u svoje pojave, a cjelodnevni događaj blokira cijele svoje dane u odabranoj vremenskoj zoni. Intervali zauzetosti spajaju se i oduzimaju od zatraženog prozora. `available_slots` sadrži neprekinute praznine s vremenskim oznakama `start` i `end`; ne dijeli ih na termine veličine sastanka ni primjenjuje radno vrijeme.

Kalendar ili kolega čija se dostupnost ne može pročitati vraća grešku, nikada prazan popis zauzetosti. Čitanje dostupnosti ne rezervira termin.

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

### Uključivanje detalja zauzetih događaja

Pod **Read Available Time Slots** omogućite **Include Busy Event Details** (`ocIncludeBusyDetails: true`) da biste dodali `title` i `attendees` svakog događaja u termine zauzetosti. **Isključeno je prema zadanim postavkama**: tada se naslovi događaja uopće ne traže i termini zauzetosti zadržavaju oblik `{start, end}`.

Kada je omogućeno, svaki događaj koji blokira vrijeme postaje vlastiti termin zauzetosti s `{start, end, title, attendees}`; preklapajući događaji ostaju odvojeni kako bi svaki zadržao svoje detalje. `attendees` navodi adrese e-pošte gostiju bez soba i drugih resursa, a prazan je popis za događaj bez gostiju. Za kalendar druge osobe `title` se pojavljuje samo kada njihova organizacija dijeli teme događaja i `null` je za privatne događaje, a `attendees` je uvijek `null`. `available_slots` i `count` isti su u oba slučaja.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Za javni workflow rezervacija ostavite opciju isključenom osim ako namjeravate uključiti detalje događaja u izlaz i povijest workflowa.

### Rezerviranje vremena sa mnom

1. Pokrenite čvor `read` koristeći vjerodajnicu vlasnika workflowa i `ocCalendarId: "primary"`.
2. Prikažite `available_slots` u svom sučelju za rezervacije. Posjetitelj odabire vrijeme početka/završetka i unosi adresu e-pošte.
3. Proslijedite `email`, `startTime` i `endTime` kao ulaze workflowa. Ponovno provjerite odabrani raspon prije stvaranja događaja jer se dostupnost možda promijenila.
4. Pokrenite `create` s **istom vjerodajnicom vlasnika**. Posjetitelj ne treba Microsoft račun; njegova e-pošta je sudionik i prima Teams poziv.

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

Outlook šalje pozive e-poštom kada se događaj stvori, promjene kada se ažurira i otkazivanja kada se izbriše, sve dok je povezani račun organizirao sastanak. Brisanje sastanka koji je organizirao netko drugi uklanja ga samo iz ovog kalendara. Provjera free/busy i stvaranje događaja zasebni su zahtjevi, pa istovremene rezervacije zahtijevaju koordinaciju u aplikaciji za rezervacije.

### Teams sastanci

**Add Teams meeting** uključeno je prema zadanim postavkama. Poslovni i školski računi dobivaju Teams sastanak s poveznicom za pridruživanje u pozivu. Osobni računi Outlook.com ne mogu stvarati Teams sastanke putem Microsoft Grapha, pa se događaj stvara bez njega i `teams_status` je `unavailable`. Isključite opciju za sastanke uživo.

### Exchange Server (on-premises)

Vjerodajnica `outlook_calendar` može se prijaviti na vlastiti Exchange Server organizacije umjesto na Microsoft račun (**Sign in with → Exchange Server (on-premises)**: adresa e-pošte i Windows lozinka; neobavezno korisničko ime i poslužitelj). Svaka operacija radi na isti način; free/busy kolege dolazi iz Exchange dostupnosti. Exchange Server nema Teams, pa se događaji stvaraju bez poveznice i `teams_status` je `unavailable`.

### Ažuriranja

Prazna polja zadržavaju svoje postojeće vrijednosti. Dostavite oba vremena početka/završetka za promjenu rasporeda. Dostavljeni popis sudionika zamjenjuje trenutne goste; upotrijebite JSON string `[]` da ih sve uklonite. Teams sastanak se zadržava. Zamjena opisa Teams sastanka zamjenjuje tekst poziva, uključujući detalje pridruživanja koje je Teams dodao; `teams_url` nastavlja raditi.

## Izlaz

| Operacija | Izlazna polja |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` je `ready` kada je poveznica za pridruživanje dostupna, `pending` kada je Teams još nije vratio, `unavailable` kada račun ne može stvarati Teams sastanke, i `off` kada događaj nema nijedan. `web_link` otvara događaj u Outlooku na webu. ID-ovi događaja ostaju isti kada se događaj premjesti u drugi kalendar.

Upotrijebite `$Availability.available_slots` ili `$Booking.teams_url` u nizvodnim čvorovima. Svaka operacija također vraća `status: "success"` i svoju `operation`.

## Povezano

- [Google Meet](google-meet-node.md) za Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Vjerodajnice](../reference/credentials.md)
- [Integracije s Trećim Stranama](../reference/integrations.md)
- [Dijeljenje Vjerodajnica](../reference/credentials-sharing.md)
- [Agent čvor](agent-node.md)
