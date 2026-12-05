# Outlook Calendar

Vyhledejte dostupný čas v kalendáři Outlook.com nebo Microsoft 365 a vytvářejte, aktualizujte nebo mažte pozvánky na schůzky s odkazy Microsoft Teams, e-maily účastníků a vybranými časy. Událost vlastní připojený účet Microsoft; účastníci obdrží pozvánky Outlooku e-mailem. Funguje pro osobní účty Outlook.com, Hotmail a Live i pro pracovní nebo školní kalendáře v Microsoft 365 (Exchange Online).

## Připojení účtu

1. V [Microsoft Entra admin center](https://entra.microsoft.com) otevřete **App registrations** a vyberte aplikaci, kterou používáte pro [Outlook Mail](outlook-trigger-node.md), nebo vytvořte novou registraci. Zvolte podporované typy účtů, které odpovídají tomu, kdo se bude připojovat.
2. Přidejte identifikátor URI pro přesměrování typu **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Pro místní vývoj použijte původ Heym ve svém prohlížeči se stejnou cestou.
3. V části **API permissions** přidejte delegovaná oprávnění Microsoft Graph `Calendars.ReadWrite`, `User.Read` a `offline_access`. Udělte souhlas správce, pokud to vaše organizace vyžaduje.
4. V části **Certificates & secrets** vytvořte tajný klíč klienta a zkopírujte jeho **Value**.
5. Otevřete **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, zadejte název, Application (client) ID, tajný klíč klienta a tenanta, poté klikněte na **Connect** a přihlaste se účtem kalendáře. Vyberte tento přihlašovací údaj v uzlu.

**Tenant** má ve výchozím nastavení hodnotu `common`, která přijímá pracovní, školní a osobní účty. Zadejte `organizations`, `consumers` nebo ID či doménu tenanta vaší organizace (například `contoso.com`), abyste omezili, kdo se může připojit. Tokeny jsou v úložišti šifrovány a automaticky obnovovány. Jde o samostatný přihlašovací údaj oddělený od Outlook Mail, takže workflow kalendáře nikdy nezíská přístup ke schránce.

## Operace

| Operace | Chování | Požadovaná pole |
| --- | --- | --- |
| `read` | Vrátí volné a obsazené intervaly pro kalendář | Přihlašovací údaj |
| `create` | Vytvoří časovanou událost, přidá schůzku Teams a odešle e-mailové pozvánky | Název, čas zahájení, čas ukončení |
| `update` | Upraví zadaná pole události a upozorní hosty | ID události a alespoň jedno změněné pole |
| `delete` | Odstraní událost a upozorní hosty na zrušení | ID události |

## Konfigurace

Níže uvedená textová pole přijímají výrazy. Všechna pole včetně dvou zaškrtávacích polí může poskytnout Agent, pokud je tento uzel připojen jako nástroj.

| Pole | Výchozí | Účel |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, připojená adresa, jeden z názvů vašich kalendářů (například `Work`) nebo ID kalendáře. U `read` také e-mailová adresa jiné osoby |
| `ocTimeZone` | `UTC` | Pásmo IANA, například `Europe/Berlin`, používané pro místní data a časy odpovědí |
| `ocStartDate` | Aktuální čas | Začátek rozsahu čtení jako datum ISO nebo datum a čas |
| `ocEndDate` | První den následujícího měsíce o půlnoci | Exkluzivní konec rozsahu čtení; maximální rozsah je 60 kalendářních dnů |
| `ocIncludeBusyDetails` | `false` | Pouze pro čtení: zapnout názvy událostí a účastníky v `busy_slots`; logická hodnota, nikoli pole výrazu |
| `ocEventId` | Prázdné | ID události pro update/delete; použijte vrácené `event_id`, nikoli odkaz Teams |
| `ocTitle` | Prázdné | Název pozvánky; vyžadováno při create |
| `ocDescription` | Prázdné | Text pozvánky |
| `ocStartTime` | Prázdné | Začátek schůzky, například `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Prázdné | Konec schůzky; musí následovat po začátku |
| `ocAttendees` | Prázdné | E-maily oddělené čárkami/středníky/novými řádky nebo pole JSON řetězců e-mailů |
| `ocLocation` | Prázdné | Volitelná místnost nebo adresa vedle schůzky Teams |
| `ocTeamsMeeting` | `true` | Pouze create: přidat schůzku Teams, pokud to kalendář povoluje; logická hodnota, nikoli pole výrazu |

### Který kalendář

- `primary` (nebo vlastní adresa) je výchozí kalendář účtu.
- Název kalendáře, například `Work` nebo `Family`, vybírá jeden z vašich dalších kalendářů; názvy se porovnávají bez ohledu na velikost písmen. Když mají dva kalendáře stejný název, použijte místo toho ID kalendáře.
- E-mailová adresa jiné osoby funguje pouze pro `read`. Heym čte její volný/obsazený čas prostřednictvím rozhraní API plánování Microsoftu, tedy stejného pohledu jako Asistent plánování v Outlooku. V Microsoft 365 to zahrnuje kolegy ve vaší organizaci; mimo ni musí daná osoba svůj kalendář sdílet s vámi. Události se vytvářejí pouze v kalendářích připojeného účtu.
- `update` a `delete` najdou událost podle jejího ID v kterémkoli z vašich kalendářů, takže toto pole nepoužívají.

### Dostupné časové sloty

Šestého listopadu výchozí čtení pokrývá čas od aktuálního okamžiku 6. listopadu do **1. prosince, 00:00** ve zvoleném časovém pásmu. Předejte `ocEndDate`, chcete-li požádat o sedm dní, prodloužit rozsah do dalšího měsíce nebo zkrátit okno. Rozsah delší než 60 dní, obrácený rozsah nebo neplatné datum jsou před voláním Microsoftu odmítnuty.

Události zobrazené jako **Busy**, **Tentative**, **Away** (mimo kancelář) nebo s neznámým stavem blokují čas. Události **Free** a **Working elsewhere** nikoli a zrušené schůzky nikdy. Opakující se schůzky se rozbalí na jednotlivé výskyty a celodenní událost blokuje celé dny ve zvoleném časovém pásmu. Obsazené intervaly se sloučí a odečtou od požadovaného okna. `available_slots` obsahuje souvislé mezery s časovými razítky `start` a `end`; nedělí je na sloty velikosti schůzky ani neuplatňuje pracovní dobu.

Kalendář nebo kolega, jejichž dostupnost nelze přečíst, vrátí chybu, nikdy prázdný seznam obsazenosti. Čtení dostupnosti slot nerezervuje.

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

### Zahrnutí podrobností obsazených událostí

V části **Read Available Time Slots** zapněte **Include Busy Event Details** (`ocIncludeBusyDetails: true`), čímž ke každému obsazenému slotu přidáte `title` a `attendees` dané události. Ve výchozím nastavení je **vypnuto**: názvy událostí se pak vůbec nenačítají a obsazené sloty si zachovávají tvar `{start, end}`.

Když je možnost zapnutá, každá blokující událost se stane samostatným obsazeným slotem `{start, end, title, attendees}`; překrývající se události zůstávají oddělené, takže si každá zachová své podrobnosti. `attendees` obsahuje e-mailové adresy hostů bez místností a dalších prostředků a u události bez hostů je to prázdný seznam. V kalendáři jiné osoby se `title` zobrazí pouze tehdy, když její organizace sdílí předměty událostí, a u soukromých událostí má hodnotu `null`, zatímco `attendees` má vždy hodnotu `null`. `available_slots` a `count` jsou v obou případech stejné.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

U veřejného rezervačního workflow nechte možnost vypnutou, pokud nechcete podrobnosti událostí zahrnout do výstupu a historie workflow.

### Rezervace schůzky se mnou

1. Spusťte uzel `read` s přihlašovacími údaji vlastníka workflow a `ocCalendarId: "primary"`.
2. Zobrazte `available_slots` ve svém rezervačním rozhraní. Návštěvník zvolí časy začátku a konce a zadá e-mailovou adresu.
3. Předejte `email`, `startTime` a `endTime` jako vstupy workflow. Před vytvořením události znovu zkontrolujte vybraný rozsah, protože se dostupnost mohla změnit.
4. Spusťte `create` se **stejnými přihlašovacími údaji vlastníka**. Návštěvník nepotřebuje účet Microsoft; jeho e-mail je účastníkem a obdrží pozvánku Teams.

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

Outlook odešle pozvánky při vytvoření události, změny při její aktualizaci a zrušení při jejím odstranění, pokud schůzku organizoval připojený účet. Odstranění schůzky, kterou organizoval někdo jiný, ji odebere pouze z tohoto kalendáře. Kontrola volného/obsazeného času a vytvoření události jsou samostatné požadavky, takže souběžné rezervace vyžadují koordinaci v rezervační aplikaci.

### Schůzky Teams

**Add Teams meeting** je ve výchozím nastavení zapnuto. Pracovní a školní účty získají schůzku Teams s odkazem na připojení v pozvánce. Osobní účty Outlook.com nemohou vytvářet schůzky Teams prostřednictvím Microsoft Graph, takže událost vznikne bez nich a `teams_status` má hodnotu `unavailable`. Možnost vypněte u osobních schůzek.

### Exchange Server (on-premises)

Přihlašovací údaj `outlook_calendar` se může přihlásit k vlastnímu Exchange Serveru organizace místo k účtu Microsoft (**Sign in with → Exchange Server (on-premises)**: e-mailová adresa a heslo Windows; volitelné uživatelské jméno a server). Každá operace funguje stejně; volný/obsazený čas kolegy pochází z dostupnosti Exchange. Exchange Server nemá Teams, takže události se vytvářejí bez odkazu a `teams_status` má hodnotu `unavailable`.

### Aktualizace

Prázdná pole si zachovají stávající hodnoty. Chcete-li změnit termín, zadejte oba časy: začátek i konec. Zadaný seznam účastníků nahradí stávající hosty; pro odstranění všech použijte řetězec JSON `[]`. Schůzka Teams zůstane zachována. Nahrazení popisu schůzky Teams nahradí text pozvánky včetně podrobností připojení, které Teams přidaly; `teams_url` funguje dál.

## Výstup

| Operace | Výstupní pole |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` má hodnotu `ready`, když je odkaz na připojení dostupný, `pending`, když jej Teams ještě nevrátily, `unavailable`, když účet nemůže vytvářet schůzky Teams, a `off`, když událost žádnou nemá. `web_link` otevře událost v Outlooku na webu. ID událostí zůstávají stejná, když se událost přesune do jiného kalendáře.

Použijte `$Availability.available_slots` nebo `$Booking.teams_url` v navazujících uzlech. Každá operace také vrací `status: "success"` a svou hodnotu `operation`.

## Související

- [Google Meet](google-meet-node.md) pro Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Přihlašovací údaje](../reference/credentials.md)
- [Integrace](../reference/integrations.md)
- [Sdílení přihlašovacích údajů](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
