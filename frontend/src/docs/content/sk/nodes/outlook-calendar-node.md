# Outlook Calendar

Vyhľadajte dostupný čas v kalendári Outlook.com alebo Microsoft 365 a vytvárajte, aktualizujte alebo mažte pozvánky na stretnutia s odkazmi Microsoft Teams, e-mailmi účastníkov a vybranými časmi. Udalosť vlastní pripojený účet Microsoft; účastníci dostanú pozvánky Outlooku e-mailom. Funguje pre osobné účty Outlook.com, Hotmail a Live aj pre pracovné alebo školské kalendáre v Microsoft 365 (Exchange Online).

## Pripojenie účtu

1. V [Microsoft Entra admin center](https://entra.microsoft.com) otvorte **App registrations** a vyberte aplikáciu, ktorú používate pre [Outlook Mail](outlook-trigger-node.md), alebo vytvorte novú registráciu. Zvoľte podporované typy účtov, ktoré zodpovedajú tomu, kto sa bude pripájať.
2. Pridajte identifikátor URI na presmerovanie typu **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Pre lokálny vývoj použite origin Heym vo svojom prehliadači s rovnakou cestou.
3. V časti **API permissions** pridajte delegované oprávnenia Microsoft Graph `Calendars.ReadWrite`, `User.Read` a `offline_access`. Udeľte súhlas administrátora, ak to vaša organizácia vyžaduje.
4. V časti **Certificates & secrets** vytvorte tajný kľúč klienta a skopírujte jeho **Value**.
5. Otvorte **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, zadajte názov, Application (client) ID, tajný kľúč klienta a tenanta, potom kliknite na **Connect** a prihláste sa účtom kalendára. Vyberte tieto prihlasovacie údaje v uzle.

**Tenant** má predvolene hodnotu `common`, ktorá prijíma pracovné, školské a osobné účty. Zadajte `organizations`, `consumers` alebo ID či doménu tenanta vašej organizácie (napríklad `contoso.com`), aby ste obmedzili, kto sa môže pripojiť. Tokeny sú v úložišti šifrované a automaticky obnovované. Ide o samostatné prihlasovacie údaje oddelené od Outlook Mail, takže workflow kalendára nikdy nezíska prístup k schránke.

## Operácie

| Operácia | Správanie | Požadované polia |
| --- | --- | --- |
| `read` | Vráti voľné a obsadené intervaly pre kalendár | Prihlasovacie údaje |
| `create` | Vytvorí časovanú udalosť, pridá stretnutie Teams a odošle e-mailové pozvánky | Názov, čas začiatku, čas konca |
| `update` | Upraví zadané polia udalosti a upozorní hostí | ID udalosti a aspoň jedno zmenené pole |
| `delete` | Odstráni udalosť a upozorní hostí na zrušenie | ID udalosti |

## Konfigurácia

Textové polia nižšie prijímajú výrazy. Všetky polia vrátane dvoch zaškrtávacích polí môže poskytnúť Agent, ak je tento uzol pripojený ako nástroj.

| Pole | Predvolené | Účel |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, pripojená adresa, jeden z názvov vašich kalendárov (napríklad `Work`) alebo ID kalendára. Pri `read` aj e-mailová adresa inej osoby |
| `ocTimeZone` | `UTC` | Pásmo IANA, napríklad `Europe/Berlin`, používané pre miestne dátumy a časy odpovedí |
| `ocStartDate` | Aktuálny čas | Začiatok rozsahu čítania ako dátum ISO alebo dátum a čas |
| `ocEndDate` | Prvý deň nasledujúceho mesiaca o polnoci | Exkluzívny koniec rozsahu čítania; maximálny rozsah je 60 kalendárnych dní |
| `ocIncludeBusyDetails` | `false` | Iba pre čítanie: zapnúť názvy udalostí a účastníkov v `busy_slots`; logická hodnota, nie pole výrazu |
| `ocEventId` | Prázdne | ID udalosti pre update/delete; použite vrátené `event_id`, nie odkaz Teams |
| `ocTitle` | Prázdne | Názov pozvánky; vyžadované pri create |
| `ocDescription` | Prázdne | Text pozvánky |
| `ocStartTime` | Prázdne | Začiatok stretnutia, napríklad `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Prázdne | Koniec stretnutia; musí nasledovať po začiatku |
| `ocAttendees` | Prázdne | E-maily oddelené čiarkami/bodkočiarkami/novými riadkami alebo pole JSON reťazcov e-mailov |
| `ocLocation` | Prázdne | Voliteľná miestnosť alebo adresa vedľa stretnutia Teams |
| `ocTeamsMeeting` | `true` | Iba create: pridať stretnutie Teams, ak to kalendár povoľuje; logická hodnota, nie pole výrazu |

### Ktorý kalendár

- `primary` (alebo vlastná adresa) je predvolený kalendár účtu.
- Názov kalendára, napríklad `Work` alebo `Family`, vyberá jeden z vašich ďalších kalendárov; názvy sa porovnávajú bez ohľadu na veľkosť písmen. Keď majú dva kalendáre rovnaký názov, použite namiesto toho ID kalendára.
- E-mailová adresa inej osoby funguje iba pre `read`. Heym číta jej voľný/obsadený čas prostredníctvom rozhrania API plánovania Microsoftu, teda rovnakého pohľadu ako Asistent plánovania v Outlooku. V Microsoft 365 to zahŕňa kolegov vo vašej organizácii; mimo nej musí daná osoba svoj kalendár zdieľať s vami. Udalosti sa vytvárajú iba v kalendároch pripojeného účtu.
- `update` a `delete` nájdu udalosť podľa jej ID v ktoromkoľvek z vašich kalendárov, takže toto pole nepoužívajú.

### Dostupné časové sloty

Šiesteho novembra predvolené čítanie pokrýva čas od aktuálneho okamihu 6. novembra do **1. decembra, 00:00** vo zvolenom časovom pásme. Zadajte `ocEndDate`, ak chcete požiadať o sedem dní, predĺžiť rozsah do nasledujúceho mesiaca alebo skrátiť okno. Rozsah dlhší ako 60 dní, obrátený rozsah alebo neplatný dátum sú pred volaním Microsoftu odmietnuté.

Udalosti zobrazené ako **Busy**, **Tentative**, **Away** (mimo kancelárie) alebo s neznámym stavom blokujú čas. Udalosti **Free** a **Working elsewhere** nie a zrušené stretnutia nikdy. Opakujúce sa stretnutia sa rozbalia na jednotlivé výskyty a celodenná udalosť blokuje celé dni vo zvolenom časovom pásme. Obsadené intervaly sa zlúčia a odpočítajú od požadovaného okna. `available_slots` obsahuje súvislé medzery s časovými značkami `start` a `end`; nedelí ich na sloty veľkosti stretnutia ani neuplatňuje pracovný čas.

Kalendár alebo kolega, ktorých dostupnosť nemožno prečítať, vráti chybu, nikdy prázdny zoznam obsadenosti. Čítanie dostupnosti slot nerezervuje.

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

### Zahrnutie podrobností obsadených udalostí

V časti **Read Available Time Slots** zapnite **Include Busy Event Details** (`ocIncludeBusyDetails: true`), čím ku každému obsadenému slotu pridáte `title` a `attendees` danej udalosti. Predvolene je **vypnuté**: názvy udalostí sa potom vôbec nenačítavajú a obsadené sloty si zachovávajú tvar `{start, end}`.

Keď je možnosť zapnutá, každá blokujúca udalosť sa stane samostatným obsadeným slotom `{start, end, title, attendees}`; prekrývajúce sa udalosti zostávajú oddelené, takže si každá zachová svoje podrobnosti. `attendees` obsahuje e-mailové adresy hostí bez miestností a ďalších prostriedkov a pri udalosti bez hostí je to prázdny zoznam. V kalendári inej osoby sa `title` zobrazí iba vtedy, keď jej organizácia zdieľa predmety udalostí, a pri súkromných udalostiach má hodnotu `null`, zatiaľ čo `attendees` má vždy hodnotu `null`. `available_slots` a `count` sú v oboch prípadoch rovnaké.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Pri verejnom rezervačnom workflow nechajte možnosť vypnutú, ak nechcete podrobnosti udalostí zahrnúť do výstupu a histórie workflowu.

### Rezervácia stretnutia so mnou

1. Spustite uzol `read` s prihlasovacími údajmi vlastníka workflowu a `ocCalendarId: "primary"`.
2. Zobrazte `available_slots` vo svojom rezervačnom rozhraní. Návštevník zvolí časy začiatku a konca a zadá e-mailovú adresu.
3. Odovzdajte `email`, `startTime` a `endTime` ako vstupy workflowu. Pred vytvorením udalosti znova skontrolujte vybraný rozsah, pretože dostupnosť sa mohla zmeniť.
4. Spustite `create` s **rovnakými prihlasovacími údajmi vlastníka**. Návštevník nepotrebuje účet Microsoft; jeho e-mail je účastníkom a dostane pozvánku Teams.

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

Outlook odošle pozvánky pri vytvorení udalosti, zmeny pri jej aktualizácii a zrušenia pri jej odstránení, pokiaľ stretnutie organizoval pripojený účet. Odstránenie stretnutia, ktoré organizoval niekto iný, ho odstráni iba z tohto kalendára. Kontrola voľného/obsadeného času a vytvorenie udalosti sú samostatné požiadavky, takže súbežné rezervácie vyžadujú koordináciu v rezervačnej aplikácii.

### Stretnutia Teams

**Add Teams meeting** je predvolene zapnuté. Pracovné a školské účty získajú stretnutie Teams s odkazom na pripojenie v pozvánke. Osobné účty Outlook.com nemôžu vytvárať stretnutia Teams prostredníctvom Microsoft Graph, takže udalosť vznikne bez nich a `teams_status` má hodnotu `unavailable`. Možnosť vypnite pri osobných stretnutiach.

### Exchange Server (on-premises)

Prihlasovacie údaje `outlook_calendar` sa môžu prihlásiť k vlastnému Exchange Serveru organizácie namiesto účtu Microsoft (**Sign in with → Exchange Server (on-premises)**: e-mailová adresa a heslo Windows; voliteľné používateľské meno a server). Každá operácia funguje rovnako; voľný/obsadený čas kolegu pochádza z dostupnosti Exchange. Exchange Server nemá Teams, takže udalosti sa vytvárajú bez odkazu a `teams_status` má hodnotu `unavailable`.

### Aktualizácie

Prázdne polia si zachovajú existujúce hodnoty. Ak chcete zmeniť termín, zadajte oba časy: začiatok aj koniec. Zadaný zoznam účastníkov nahradí existujúcich hostí; na odstránenie všetkých použite reťazec JSON `[]`. Stretnutie Teams zostane zachované. Nahradenie popisu stretnutia Teams nahradí text pozvánky vrátane podrobností pripojenia, ktoré Teams pridali; `teams_url` funguje ďalej.

## Výstup

| Operácia | Výstupné polia |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` má hodnotu `ready`, keď je odkaz na pripojenie dostupný, `pending`, keď ho Teams ešte nevrátili, `unavailable`, keď účet nemôže vytvárať stretnutia Teams, a `off`, keď udalosť žiadne nemá. `web_link` otvorí udalosť v Outlooku na webe. ID udalostí zostávajú rovnaké, keď sa udalosť presunie do iného kalendára.

Použite `$Availability.available_slots` alebo `$Booking.teams_url` v nadväzujúcich uzloch. Každá operácia tiež vracia `status: "success"` a svoju hodnotu `operation`.

## Súvisiace

- [Google Meet](google-meet-node.md) pre Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Prihlasovacie údaje](../reference/credentials.md)
- [Integrácie](../reference/integrations.md)
- [Zdieľanie prihlasovacích údajov](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
