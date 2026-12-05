# Outlook Calendar

Poiščite prosti čas v koledarju Outlook.com ali Microsoft 365 in ustvarite, posodobite ali izbrišite vabila na sestanke s povezavami Microsoft Teams, e-poštnimi naslovi udeležencev in izbranimi termini. Dogodek je v lasti povezanega Microsoft računa; udeleženci prejmejo Outlook vabila po e-pošti. Deluje za osebne račune Outlook.com, Hotmail in Live ter za poslovne ali šolske koledarje v Microsoft 365 (Exchange Online).

## Povezovanje računa

1. V [Microsoft Entra admin center](https://entra.microsoft.com) odprite **App registrations** in izberite aplikacijo, ki jo uporabljate za [Outlook Trigger](outlook-trigger-node.md), ali ustvarite novo registracijo. Izberite vrste podprtih računov, ki ustrezajo temu, kdo se bo povezal.
2. Dodajte redirect URI **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Za lokalni razvoj uporabite izvor Heyma v svojem brskalniku z isto potjo.
3. Pod **API permissions** dodajte delegirana dovoljenja Microsoft Graph `Calendars.ReadWrite`, `User.Read` in `offline_access`. Odobrite skrbniško soglasje, ko ga vaša organizacija zahteva.
4. Pod **Certificates & secrets** ustvarite client secret in kopirajte njegovo **Value**.
5. Odprite **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, vnesite ime, Application (client) ID, client secret in najemnika, nato kliknite **Connect** in se prijavite z računom koledarja. To poverilnico izberite na vozlišču.

**Tenant** je privzeto `common`, ki sprejema poslovne, šolske in osebne račune. Vnesite `organizations`, `consumers` ali ID najemnika oziroma domeno svoje organizacije (na primer `contoso.com`), da zožite, kdo se lahko poveže. Tokeni so šifrirani v shrambi in se samodejno osvežijo. To je ločena poverilnica od Outlook Mail, zato koledarski workflow nikoli ne dobi dostopa do poštnega predala.

## Operacije

| Operacija | Vedenje | Zahtevana polja |
| --- | --- | --- |
| `read` | Vrne proste in zasedene intervale koledarja | Poverilnica |
| `create` | Ustvari časovno omejen dogodek, doda sestanek Teams in pošlje vabila po e-pošti | Naslov, začetek, konec |
| `update` | Posodobi posredovana polja dogodka in obvesti goste | ID dogodka in vsaj eno spremenjeno polje |
| `delete` | Izbriše dogodek in goste obvesti o odpovedi | ID dogodka |

## Konfiguracija

Spodnja besedilna polja sprejemajo izraze. Vsa polja, vključno z dvema potrditvenima poljema, lahko zagotovi Agent, ko je to vozlišče priloženo kot orodje.

| Polje | Privzeto | Namen |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, povezan naslov, ime enega od vaših koledarjev (na primer `Work`) ali ID koledarja. Za `read` tudi e-poštni naslov druge osebe |
| `ocTimeZone` | `UTC` | Območje IANA, na primer `Europe/Berlin`, ki se uporablja za lokalne datume in čase odgovorov |
| `ocStartDate` | Trenutni čas | Začetek obsega branja, kot datum ISO ali datum in čas |
| `ocEndDate` | Prvi dan naslednjega meseca ob polnoči | Izključni konec obsega branja; največji obseg je 60 koledarskih dni |
| `ocIncludeBusyDetails` | `false` | Samo branje: vključi naslove dogodkov in udeležence v `busy_slots`; logična vrednost, ne polje izraza |
| `ocEventId` | Prazno | ID dogodka za update/delete; uporabite vrnjeni `event_id`, ne povezave Teams |
| `ocTitle` | Prazno | Naslov vabila; obvezen pri create |
| `ocDescription` | Prazno | Besedilo vabila |
| `ocStartTime` | Prazno | Začetek sestanka, na primer `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Prazno | Konec sestanka; mora biti za začetkom |
| `ocAttendees` | Prazno | E-poštni naslovi, ločeni z vejico/podpičjem/prelomom vrstice, ali JSON polje e-poštnih nizov |
| `ocLocation` | Prazno | Neobvezna soba ali naslov poleg sestanka Teams |
| `ocTeamsMeeting` | `true` | Samo create: doda sestanek Teams, ko koledar to dovoljuje; logična vrednost, ne polje izraza |

### Kateri koledar

- `primary` (ali vaš lastni naslov) je privzeti koledar računa.
- Ime koledarja, kot `Work` ali `Family`, izbere enega od vaših drugih koledarjev; imena se ujemajo brez razlikovanja velikih in malih črk. Ko imata dva koledarja isto ime, uporabite ID koledarja.
- E-poštni naslov druge osebe deluje samo za `read`. Heym bere njihovo prosto/zasedeno prek Microsoftovega API-ja za razporejanje, v enakem pogledu kot Outlookov Scheduling Assistant. V Microsoft 365 to pokriva sodelavce v vaši organizaciji; zunaj nje mora oseba deliti svoj koledar z vami. Dogodki se ustvarijo samo v koledarjih povezanega računa.
- `update` in `delete` najdeta dogodek po njegovem ID-ju v katerem koli od vaših koledarjev, zato ne uporabljata tega polja.

### Razpoložljivi termini

6. novembra privzeto branje pokriva trenutni čas 6. novembra do **1. decembra, 00:00** v izbranem časovnem območju. Posredujte `ocEndDate`, da zahtevate sedem dni, razširite v naslednji mesec ali skrajšate okno. Obseg nad 60 dni, obrnjen obseg ali neveljaven datum se zavrne pred klicem Microsofta.

Dogodki, prikazani kot **Busy**, **Tentative**, **Away** (zunaj pisarne) ali z neznanim stanjem, blokirajo čas. **Free** in **Working elsewhere** ne, odpovedani sestanki pa nikoli. Ponavljajoči se sestanki se razširijo v svoje pojavitve, celodnevni dogodek pa blokira svoje cele dni v izbranem časovnem območju. Zasedeni intervali se združijo in odštejejo od zahtevanega okna. `available_slots` vsebuje neprekinjene vrzeli s časovnimi žigi `start` in `end`; ne razdeli jih na termine velikosti sestanka niti ne uporablja delovnega časa.

Koledar ali sodelavec, katerega razpoložljivosti ni mogoče prebrati, vrne napako, nikoli praznega seznama zasedenosti. Branje razpoložljivosti ne rezervira termina.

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

### Vključitev podrobnosti zasedenih dogodkov

Pod **Read Available Time Slots** vklopite **Include Busy Event Details** (`ocIncludeBusyDetails: true`), da zasedenim terminom dodate `title` in `attendees` vsakega dogodka. Privzeto je **izklopljeno**: naslovi dogodkov se takrat sploh ne zahtevajo, zasedeni termini pa ohranijo obliko `{start, end}`.

Ko je vklopljeno, vsak blokirajoči dogodek postane svoj zasedeni termin z `{start, end, title, attendees}`; prekrivajoči se dogodki ostanejo ločeni, da vsak ohrani svoje podrobnosti. `attendees` navaja e-poštne naslove gostov brez sob in drugih virov in je prazen seznam za dogodek brez gostov. Pri koledarju druge osebe se `title` prikaže le, ko njihova organizacija deli zadeve dogodkov, in je `null` za zasebne dogodke, `attendees` pa je vedno `null`. `available_slots` in `count` sta v obeh primerih enaka.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Za javni workflow rezervacij pustite možnost izklopljeno, razen če nameravate podrobnosti dogodkov vključiti v izhod in zgodovino workflowa.

### Rezervacija časa z mano

1. Zaženite vozlišče `read` s poverilnico lastnika workflowa in `ocCalendarId: "primary"`.
2. Prikažite `available_slots` v svojem vmesniku za rezervacije. Obiskovalec izbere začetek in konec ter vnese e-poštni naslov.
3. Posredujte `email`, `startTime` in `endTime` kot vhode workflowa. Preden ustvarite dogodek, znova preverite izbrani obseg, ker se je razpoložljivost morda spremenila.
4. Zaženite `create` z **isto poverilnico lastnika**. Obiskovalec ne potrebuje Microsoft računa; njegov e-poštni naslov je udeleženec in prejme vabilo Teams.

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

Outlook pošlje vabila, ko je dogodek ustvarjen, spremembe, ko je posodobljen, in odpovedi, ko je izbrisan, dokler je sestanek organiziral povezani račun. Brisanje sestanka, ki ga je organiziral nekdo drug, ga samo odstrani s tega koledarja. Preverjanje prosto/zasedeno in ustvarjanje dogodka sta ločeni zahtevi, zato sočasne rezervacije zahtevajo usklajevanje v aplikaciji za rezervacije.

### Teams sestanki

**Add Teams meeting** je privzeto vklopljen. Poslovni in šolski računi dobijo sestanek Teams s povezavo za pridružitev v vabilu. Osebni računi Outlook.com ne morejo ustvariti sestankov Teams prek Microsoft Graph, zato se dogodek ustvari brez njega in `teams_status` je `unavailable`. Izklopite možnost za sestanke v živo.

### Exchange Server (on-premises)

Poverilnica `outlook_calendar` se lahko prijavi v lastni Exchange Server organizacije namesto v Microsoft račun (**Sign in with → Exchange Server (on-premises)**: e-poštni naslov in geslo Windows; neobvezno uporabniško ime in strežnik). Vse operacije delujejo enako; prosto/zasedeno sodelavca prihaja iz razpoložljivosti Exchange. Exchange Server nima Teams, zato se dogodki ustvarijo brez povezave in `teams_status` je `unavailable`.

### Posodobitve

Prazna polja ohranijo svoje obstoječe vrednosti. Za prestavitev posredujte oba časa, začetek in konec. Posredovani seznam udeležencev zamenja trenutne goste; za odstranitev vseh uporabite JSON niz `[]`. Sestanek Teams se ohrani. Zamenjava opisa sestanka Teams zamenja besedilo vabila, vključno s podrobnostmi za pridružitev, ki jih je dodal Teams; `teams_url` deluje naprej.

## Izhod

| Operacija | Izhodna polja |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` je `ready`, ko je povezava za pridružitev na voljo, `pending`, ko je Teams še ni vrnil, `unavailable`, ko račun ne more ustvariti sestankov Teams, in `off`, ko dogodek nima nobenega. `web_link` odpre dogodek v Outlooku v spletu. ID-ji dogodkov ostanejo enaki, ko se dogodek premakne v drug koledar.

Uporabite `$Availability.available_slots` ali `$Booking.teams_url` v naslednjih vozliščih. Vsaka operacija vrne tudi `status: "success"` in svojo `operation`.

## Sorodno

- [Google Meet](google-meet-node.md) za Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Poverilnice](../reference/credentials.md)
- [Integracije Tretjih Oseb](../reference/integrations.md)
- [Deljenje Poverilnic](../reference/credentials-sharing.md)
- [Vozlišče Agenta](agent-node.md)
