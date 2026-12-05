# Outlook Calendar

Keressen szabad időpontokat egy Outlook.com- vagy Microsoft 365-naptárban, és hozzon létre, frissítsen vagy töröljön értekezlet-meghívókat Microsoft Teams-hivatkozásokkal, a résztvevők e-mail-címeivel és a kiválasztott időpontokkal. A kapcsolódó Microsoft-fiók az esemény tulajdonosa; a résztvevők e-mailben kapják meg az Outlook-meghívókat. Működik személyes Outlook.com-, Hotmail- és Live-fiókokkal, valamint munkahelyi vagy iskolai naptárakkal a Microsoft 365-ben (Exchange Online).

## Fiók csatlakoztatása

1. A [Microsoft Entra admin center](https://entra.microsoft.com) felületén nyissa meg az **App registrations** menüpontot, és válassza ki az [Outlook Mail](outlook-trigger-node.md) számára használt alkalmazást, vagy hozzon létre egy új regisztrációt. Válassza ki a csatlakozni kívánó felhasználókhoz illő támogatott fióktípusokat.
2. Adjon hozzá egy **Web** átirányítási URI-t: `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Helyi fejlesztéshez használja a böngésző Heym-eredetét ugyanezzel az útvonallal.
3. Az **API permissions** alatt adja hozzá a Microsoft Graph `Calendars.ReadWrite`, `User.Read` és `offline_access` delegált engedélyeit. Adjon rendszergazdai hozzájárulást, ha a szervezete ezt megköveteli.
4. A **Certificates & secrets** alatt hozzon létre egy ügyfélkulcsot, és másolja ki annak **Value** értékét.
5. Nyissa meg a **Dashboard → Credentials → New → Outlook Calendar (OAuth2)** menüpontot, adjon meg egy nevet, az Application (client) ID értékét, az ügyfélkulcsot és a bérlőt, majd kattintson a **Connect** gombra, és jelentkezzen be a naptár fiókjával. Válassza ki ezt a hitelesítési adatot a csomóponton.

A **Tenant** alapértelmezés szerint `common`, amely munkahelyi, iskolai és személyes fiókokat fogad el. Adja meg az `organizations`, `consumers` értéket, vagy szervezete bérlőazonosítóját vagy tartományát (például `contoso.com`), hogy szűkítse, ki csatlakozhat. A tokenek titkosítva tárolódnak a tárhelyen, és automatikusan frissülnek. Ez külön hitelesítési adat az Outlook Mailtól, így egy naptár-workflow soha nem kap hozzáférést a postafiókhoz.

## Műveletek

| Művelet | Viselkedés | Kötelező mezők |
| --- | --- | --- |
| `read` | Szabad és foglalt intervallumok visszaadása egy naptárhoz | Hitelesítési adat |
| `create` | Időpontos esemény létrehozása, Teams-értekezlet hozzáadása és meghívók küldése e-mailben | Cím, kezdési időpont, befejezési időpont |
| `update` | A megadott eseménymezők módosítása és a vendégek értesítése | Eseményazonosító és legalább egy módosított mező |
| `delete` | Az esemény törlése és a vendégek értesítése a lemondásról | Eseményazonosító |

## Konfiguráció

Az alábbi szöveges mezők kifejezéseket is elfogadnak. Minden mezőt, beleértve a két jelölőnégyzetet is, biztosíthat egy Agent, amikor ez a csomópont eszközként van csatolva.

| Mező | Alapértelmezett | Cél |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, a csatlakoztatott cím, az egyik naptárneve (például `Work`) vagy egy naptár-azonosító. `read` esetén egy másik személy e-mail-címe is lehet |
| `ocTimeZone` | `UTC` | IANA zóna, például `Europe/Berlin`, a helyi dátumokhoz és válaszidőkhöz |
| `ocStartDate` | Jelenlegi idő | Az olvasási tartomány kezdete, ISO-dátumként vagy datetime-ként |
| `ocEndDate` | A következő hónap első napja éjfélkor | Az olvasási tartomány kizárólagos vége; a maximális tartomány 60 naptári nap |
| `ocIncludeBusyDetails` | `false` | Csak olvasás: eseménycímek és résztvevők bevonása a `busy_slots` mezőbe; boolean, nem kifejezésmező |
| `ocEventId` | Üres | Eseményazonosító update/delete művelethez; a visszakapott `event_id` értéket használja, ne a Teams-hivatkozást |
| `ocTitle` | Üres | A meghívó címe; kötelező létrehozáskor |
| `ocDescription` | Üres | A meghívó szövege |
| `ocStartTime` | Üres | Az értekezlet kezdete, például `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Üres | Az értekezlet vége; a kezdet után kell lennie |
| `ocAttendees` | Üres | Vesszővel/pontosvesszővel/újsorral elválasztott e-mail-címek vagy e-mail-karakterláncok JSON-tömbje |
| `ocLocation` | Üres | Opcionális terem vagy cím a Teams-értekezlet mellett |
| `ocTeamsMeeting` | `true` | Csak létrehozás: Teams-értekezlet hozzáadása, ha a naptár engedélyezi; boolean, nem kifejezésmező |

### Melyik naptár

- A `primary` (vagy a saját címe) a fiók alapértelmezett naptára.
- Egy naptárnév, például a `Work` vagy a `Family`, az Ön egyik másik naptárát választja ki; a nevek egyeztetése kis- és nagybetűtől független. Ha két naptár azonos nevet visel, használja helyette a naptár-azonosítót.
- Egy másik személy e-mail-címe csak `read` művelethez működik. A Heym a Microsoft schedule API-ján keresztül olvassa a szabad/foglalt állapotukat, ugyanazt a nézetet, mint az Outlook Scheduling Assistant eszköze. A Microsoft 365-ben ez a szervezetén belüli kollégákat fedi le; azon kívül a személynek meg kell osztania Önnel a naptárát. Események csak a csatlakoztatott fiók saját naptáraiban hozhatók létre.
- Az `update` és a `delete` az eseményt az azonosítója alapján keresi meg bármelyik naptárában, így nem használják ezt a mezőt.

### Szabad időpontok

November 6-án az alapértelmezett olvasás november 6-a aktuális idejétől **december 1. 00:00**-ig tartó időszakot fedi le a kiválasztott időzónában. Adja meg az `ocEndDate` értéket hét nap kéréséhez, a következő hónapra való kiterjesztéshez vagy az időablak rövidítéséhez. A 60 napnál hosszabb tartományt, a fordított tartományt vagy az érvénytelen dátumot a rendszer a Microsoft hívása előtt elutasítja.

A **Busy**, **Tentative**, **Away** (irodán kívül) állapotú vagy ismeretlen állapotú események blokkolják az időt. A **Free** és **Working elsewhere** események nem, a lemondott értekezletek pedig soha. Az ismétlődő értekezletek az előfordulásaikra bontva jelennek meg, és egy egész napos esemény az egész napjait blokkolja a kiválasztott időzónában. A foglalt intervallumok összevonásra és a kért időablakból való levonásra kerülnek. Az `available_slots` folyamatos réseket tartalmaz `start` és `end` időbélyegekkel; nem bontja fel őket értekezlet méretű időpontokra, és nem alkalmaz munkaidőt.

Egy olyan naptár vagy kolléga, amelynek elérhetősége nem olvasható, hibát ad vissza, soha nem üres foglalt listát. Az elérhetőség olvasása nem foglal le időpontot.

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

### Foglalt eseményrészletek bevonása

A **Read Available Time Slots** alatt engedélyezze az **Include Busy Event Details** (`ocIncludeBusyDetails: true`) opciót, hogy minden esemény `title` és `attendees` adatait hozzáadja a foglalt időpontokhoz. Ez **alapértelmezés szerint ki van kapcsolva**: ilyenkor az eseménycímek egyáltalán nem kerülnek lekérésre, és a foglalt időpontok megőrzik a `{start, end}` alakot.

Ha engedélyezve van, minden blokkoló esemény saját foglalt időponttá válik `{start, end, title, attendees}` formában; az átfedő események külön maradnak, így mindegyik megőrzi a részleteit. Az `attendees` a vendégek e-mail-címeit sorolja fel tárgyalók és egyéb erőforrások nélkül, és üres lista egy vendégek nélküli esemény esetében. Egy másik személy naptára esetén a `title` csak akkor jelenik meg, ha a szervezetük megosztja az események tárgyát, és privát eseményeknél `null`, az `attendees` pedig mindig `null`. Az `available_slots` és a `count` mindkét esetben ugyanaz.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Nyilvános foglalási workflow esetén tartsa kikapcsolva az opciót, hacsak nem szándékozik az eseményrészleteket a workflow kimenetébe és előzményeibe foglalni.

### Időpont foglalása velem

1. Futtasson egy `read` csomópontot a workflow tulajdonosának hitelesítési adataival és az `ocCalendarId: "primary"` értékkel.
2. Jelenítse meg az `available_slots` elemet a foglalási felületén. A látogató kiválasztja a kezdési és befejezési időpontot, és megad egy e-mail-címet.
3. Adja át az `email`, `startTime` és `endTime` értékeket a workflow bemeneteként. Az esemény létrehozása előtt ellenőrizze újra a kiválasztott tartományt, mert az elérhetőség megváltozhatott.
4. Futtassa a `create` műveletet **ugyanazon tulajdonos hitelesítési adataival**. A látogatónak nincs szüksége Microsoft-fiókra; az e-mail-címe résztvevőként szerepel, és Teams-meghívót kap.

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

Az Outlook e-mailben küldi el a meghívókat az esemény létrehozásakor, a módosításokat frissítéskor, a lemondásokat pedig törléskor, feltéve, hogy a kapcsolódó fiók szervezte az értekezletet. Egy más által szervezett értekezlet törlése csak ebből a naptárból távolítja el azt. A szabad/foglalt ellenőrzés és az esemény létrehozása külön kérések, így az egyidejű foglalásokhoz koordináció szükséges a foglalási alkalmazásban.

### Teams-értekezletek

Az **Add Teams meeting** alapértelmezés szerint be van kapcsolva. A munkahelyi és iskolai fiókok Teams-értekezletet kapnak a csatlakozási hivatkozással a meghívóban. A személyes Outlook.com-fiókok a Microsoft Graphon keresztül nem hozhatnak létre Teams-értekezleteket, ezért az esemény nélküle jön létre, és a `teams_status` értéke `unavailable`. Személyes találkozókhoz kapcsolja ki az opciót.

### Exchange Server (on-premises)

Egy `outlook_calendar` hitelesítési adat a Microsoft-fiók helyett egy szervezet saját Exchange Serverébe is bejelentkezhet (**Sign in with → Exchange Server (on-premises)**: e-mail-cím és Windows-jelszó; opcionális felhasználónév és kiszolgáló). Minden művelet ugyanúgy működik; egy kolléga szabad/foglalt állapota az Exchange elérhetőségéből származik. Az Exchange Servernek nincs Teams funkciója, ezért az események hivatkozás nélkül jönnek létre, és a `teams_status` értéke `unavailable`.

### Frissítések

Az üres mezők megtartják a meglévő értékeiket. Az átütemezéshez adja meg mindkét kezdési/befejezési időpontot. A megadott résztvevőlista lecseréli a jelenlegi vendégeket; a `[]` JSON-karakterlánccal távolíthatja el mindegyiket. A Teams-értekezlet megmarad. Egy Teams-értekezlet leírásának lecserélése lecseréli a meghívó szövegét is, beleértve a Teams által hozzáadott csatlakozási részleteket; a `teams_url` továbbra is működik.

## Kimenet

| Művelet | Kimeneti mezők |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

A `teams_status` értéke `ready`, amikor a csatlakozási hivatkozás elérhető, `pending`, amikor a Teams még nem adta vissza, `unavailable`, amikor a fiók nem tud Teams-értekezletet létrehozni, és `off`, amikor az eseményhez nem tartozik ilyen. A `web_link` megnyitja az eseményt az Outlook webes felületén. Az eseményazonosítók ugyanazok maradnak, amikor az esemény másik naptárba kerül.

A következő csomópontokban használja a `$Availability.available_slots` vagy a `$Booking.teams_url` kifejezést. Minden művelet visszaadja a `status: "success"` értéket és a hozzá tartozó `operation` értéket is.

## Kapcsolódó

- [Google Meet](google-meet-node.md) a Google Calendarhez
- [Outlook Trigger](outlook-trigger-node.md)
- [Hitelesítési adatok](../reference/credentials.md)
- [Integrációk](../reference/integrations.md)
- [Hitelesítési adatok megosztása](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
