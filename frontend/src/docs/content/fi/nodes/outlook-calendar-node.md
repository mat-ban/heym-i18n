# Outlook-kalenteri

Etsi vapaata aikaa Outlook.com- tai Microsoft 365 -kalenterista ja luo, päivitä tai poista kokouskutsuja Microsoft Teams -linkeillä, osallistujien sähköpostiosoitteilla ja valituilla ajoilla. Yhdistetty Microsoft-tili omistaa tapahtuman; osallistujat saavat Outlook-kutsut sähköpostitse. Se toimii henkilökohtaisille Outlook.com-, Hotmail- ja Live-tileille sekä työ- tai koulukalentereille Microsoft 365:ssä (Exchange Online).

## Yhdistä tili

1. Avaa [Microsoft Entra -hallintakeskuksessa](https://entra.microsoft.com) **Sovellusten rekisteröinnit** ja valitse sovellus, jota käytetään [Outlook Mailissa](outlook-trigger-node.md), tai luo uusi rekisteröinti. Valitse tuetut tilityypit, jotka vastaavat niitä, jotka yhdistävät.
2. Lisää **Web**-uudelleenohjaus-URI `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Käytä paikallisessa kehityksessä selaimen Heym-originia samalla polulla.
3. Lisää **API-käyttöoikeudet** -kohtaan Microsoft Graphin delegoidut käyttöoikeudet `Calendars.ReadWrite`, `User.Read` ja `offline_access`. Myönnä järjestelmänvalvojan suostumus, kun organisaatio vaatii sitä.
4. Luo **Varmenteet ja salaisuudet** -kohdassa asiakassalaisuus ja kopioi sen **Arvo**.
5. Avaa **Dashboard → Tunnistetiedot → Uusi → Outlook-kalenteri (OAuth2)**, syötä nimi, Sovelluksen (asiakkaan) ID, asiakassalaisuus ja vuokraaja, klikkaa sitten **Yhdistä** ja kirjaudu kalenterin tilillä. Valitse nämä tunnistetiedot solmussa.

**Vuokraaja** on oletuksena `common`, joka hyväksyy työ-, koulu- ja henkilökohtaiset tilit. Anna `organizations`, `consumers` tai organisaation vuokraajan ID tai toimialue (esimerkiksi `contoso.com`) rajataksesi, ketkä voivat yhdistää. Tokenit salataan tallennustilassa ja uusitaan automaattisesti. Nämä ovat erilliset tunnistetiedot Outlook Mailista, joten kalenteriworkflow ei koskaan saa pääsyä postilaatikkoon.

## Toiminnot

| Toiminto | Toiminta | Pakolliset kentät |
| --- | --- | --- |
| `read` | Palauttaa kalenterin vapaat ja varatut aikavälit | Tunnistetiedot |
| `create` | Luo ajastetun tapahtuman, lisää Teams-kokouksen ja lähettää kutsut sähköpostitse | Otsikko, alkuaika, loppuaika |
| `update` | Päivittää annetut tapahtumakentät ja ilmoittaa vieraille | Tapahtuman ID ja vähintään yksi muutettu kenttä |
| `delete` | Poistaa tapahtuman ja ilmoittaa vieraille peruutuksesta | Tapahtuman ID |

## Määritys

Alla olevat tekstikentät hyväksyvät lausekkeita. Agent voi antaa kaikki kentät, myös kaksi valintaruutua, kun solmu liitetään työkaluksi.

| Kenttä | Oletus | Tarkoitus |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, yhdistetty osoite, yksi kalenterin nimistä (kuten `Work`) tai kalenterin ID. `read`-toiminnossa myös toisen henkilön sähköpostiosoite |
| `ocTimeZone` | `UTC` | IANA-vyöhyke, kuten `Europe/Berlin`, jota käytetään paikallisiin päivämääriin ja vastausaikoihin |
| `ocStartDate` | Nykyinen aika | Lukuintervallin alku ISO-päivämääränä tai päivämääränä ja kellonaikana |
| `ocEndDate` | Seuraavan kuukauden ensimmäinen päivä keskiyöllä | Lukuintervallin poissulkeva loppu; enimmäisväli on 60 kalenteripäivää |
| `ocIncludeBusyDetails` | `false` | Vain read: sisällytä tapahtumien otsikot ja osallistujat `busy_slots`-kohtaan; boolean, ei lausekekenttä |
| `ocEventId` | Tyhjä | Tapahtuman ID update/delete-toimintoon; käytä palautettua `event_id`-arvoa, ei Teams-linkkiä |
| `ocTitle` | Tyhjä | Kutsun otsikko; pakollinen create-toiminnossa |
| `ocDescription` | Tyhjä | Kutsun teksti |
| `ocStartTime` | Tyhjä | Kokouksen alku, esimerkiksi `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Tyhjä | Kokouksen loppu; täytyy olla alun jälkeen |
| `ocAttendees` | Tyhjä | Pilkuilla, puolipisteillä tai rivinvaihdoilla erotetut sähköpostit tai JSON-taulukko sähköpostimerkkijonoista |
| `ocLocation` | Tyhjä | Valinnainen huone tai osoite Teams-kokouksen lisäksi |
| `ocTeamsMeeting` | `true` | Vain create: lisää Teams-kokous, kun kalenteri sallii sen; boolean, ei lausekekenttä |

### Mikä kalenteri

- `primary` (tai oma osoite) on tilin oletuskalenteri.
- Kalenterin nimi, kuten `Work` tai `Family`, valitsee yhden tilin muista kalentereista; nimet täsmäytetään kirjainkoosta riippumatta. Kun kahdella kalenterilla on sama nimi, käytä sen sijaan kalenterin ID:tä.
- Toisen henkilön sähköpostiosoite toimii vain `read`-toiminnossa. Heym lukee hänen vapaat/varatut aikansa Microsoftin aikataulu-API:n kautta, samasta näkymästä kuin Outlookin ajastusavustaja. Microsoft 365:ssä se kattaa organisaation kollegat; sen ulkopuolella henkilön on jaettava kalenterinsa. Tapahtumia luodaan vain yhdistetyn tilin omiin kalentereihin.
- `update` ja `delete` löytävät tapahtuman sen ID:n perusteella mistä tahansa tilin kalenterista, joten ne eivät käytä tätä kenttää.

### Vapaat aikavälit

Marraskuun 6. päivänä oletusluku kattaa marraskuun 6. päivän nykyisestä ajasta **joulukuun 1. päivän klo 00:00** asti valitulla aikavyöhykkeellä. Anna `ocEndDate` pyytääksesi seitsemää päivää, jatkaaksesi seuraavaan kuukauteen tai lyhentääksesi ikkunaa. Yli 60 päivän väli, käänteinen väli tai virheellinen päivämäärä hylätään ennen Microsoftin kutsumista.

Tapahtumat, jotka näytetään tilassa **Varattu**, **Alustava**, **Poissa** (poissa toimistolta) tai tuntemattomassa tilassa, varaavat aikaa. **Vapaa** ja **Työskentelee muualla** eivät varaa, eivätkä peruutetut kokoukset koskaan. Toistuvat kokoukset laajennetaan esiintymikseen, ja koko päivän tapahtuma varaa kaikki päivänsä valitulla aikavyöhykkeellä. Varatut aikavälit yhdistetään ja vähennetään pyydetystä ikkunasta. `available_slots` sisältää yhtenäiset aukot `start`- ja `end`-aikaleimoilla; se ei jaa niitä kokouskokoisiksi aikaväleiksi tai sovella työaikoja.

Kalenteri tai kollega, jonka saatavuutta ei voi lukea, palauttaa virheen, ei koskaan tyhjää varattujen luetteloa. Saatavuuden lukeminen ei varaa aikaväliä.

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

### Sisällytä varattujen tapahtumien tiedot

Ota **Lue vapaat aikavälit** -kohdassa käyttöön **Sisällytä varattujen tapahtumien tiedot** (`ocIncludeBusyDetails: true`), jotta jokaisen tapahtuman `title` ja `attendees` lisätään varattuihin aikaväleihin. Se on **oletuksena pois päältä**: silloin tapahtumien otsikoita ei pyydetä lainkaan ja varatut aikavälit säilyttävät muodon `{start, end}`.

Kun se on käytössä, jokaisesta estävästä tapahtumasta tulee oma varattu aikaväli muodossa `{start, end, title, attendees}`; päällekkäiset tapahtumat pysyvät erillisinä, jotta kukin säilyttää tietonsa. `attendees` luettelee vieraiden sähköpostiosoitteet ilman huoneita ja muita resursseja, ja on tyhjä luettelo tapahtumalle, jolla ei ole vieraita. Toisen henkilön kalenterissa `title` näytetään vain, kun hänen organisaationsa jakaa tapahtumien aiheet, ja on `null` yksityisille tapahtumille, ja `attendees` on aina `null`. `available_slots` ja `count` ovat samat kummassakin tapauksessa.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Julkisessa varausworkflowssa asetus kannattaa pitää pois päältä, ellei tapahtumien tietoja ole tarkoitus sisällyttää workflown tulosteeseen ja historiaan.

### Varaa aika kanssani

1. Aja `read`-solmu workflowin omistajan tunnistetiedoilla ja arvolla `ocCalendarId: "primary"`.
2. Näytä `available_slots` varauskäyttöliittymässä. Vierailija valitsee alku- ja loppuajat ja antaa sähköpostiosoitteen.
3. Välitä `email`, `startTime` ja `endTime` workflowin syötteinä. Tarkista valittu väli uudelleen ennen tapahtuman luomista, koska saatavuus on voinut muuttua.
4. Aja `create` **saman omistajan tunnistetiedoilla**. Vierailija ei tarvitse Microsoft-tiliä; hänen sähköpostinsa on osallistuja ja saa Teams-kutsun.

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

Outlook lähettää kutsut sähköpostitse, kun tapahtuma luodaan, muutokset, kun sitä päivitetään, ja peruutukset, kun se poistetaan, kunhan yhdistetty tili järjesti kokouksen. Toisen järjestämän kokouksen poistaminen poistaa sen vain tästä kalenterista. Vapaa/varattu-tarkistus ja tapahtuman luominen ovat erillisiä pyyntöjä, joten samanaikaiset varaukset edellyttävät koordinointia varaussovelluksessa.

### Teams-kokoukset

**Lisää Teams-kokous** on oletuksena käytössä. Työ- ja koulutilit saavat Teams-kokouksen, jonka liittymislinkki on kutsussa. Henkilökohtaiset Outlook.com-tilit eivät voi luoda Teams-kokouksia Microsoft Graphin kautta, joten tapahtuma luodaan ilman sitä ja `teams_status` on `unavailable`. Poista asetus käytöstä fyysisiä kokouksia varten.

### Exchange Server (on-premises)

`outlook_calendar`-tunnistetiedot voivat kirjautua organisaation omaan Exchange Serveriin Microsoft-tilin sijaan (**Kirjaudu sisään → Exchange Server (on-premises)**: sähköpostiosoite ja Windows-salasanan; valinnainen käyttäjänimi ja palvelin). Jokainen toiminto toimii samalla tavalla; kollegan vapaat/varatut ajat tulevat Exchangen saatavuudesta. Exchange Serverissä ei ole Teamsia, joten tapahtumat luodaan ilman linkkiä ja `teams_status` on `unavailable`.

### Päivitykset

Tyhjät kentät säilyttävät nykyiset arvonsa. Anna sekä alku- että loppuaika, jos kokous halutaan siirtää. Annettu osallistujaluettelo korvaa nykyiset vieraat; käytä JSON-merkkijonoa `[]` poistaaksesi heidät kaikki. Teams-kokous säilytetään. Teams-kokouksen kuvauksen korvaaminen korvaa kutsutekstin, mukaan lukien Teamsin lisäämät liittymistiedot; `teams_url` toimii edelleen.

## Tuloste

| Toiminto | Tulostekentät |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` on `ready`, kun liittymislinkki on käytettävissä, `pending`, kun Teams ei ole vielä palauttanut sitä, `unavailable`, kun tili ei voi luoda Teams-kokouksia, ja `off`, kun tapahtumalla ei ole sellaista. `web_link` avaa tapahtuman Outlookissa verkossa. Tapahtuman ID:t pysyvät samoina, kun tapahtuma siirretään toiseen kalenteriin.

Käytä arvoja `$Availability.available_slots` tai `$Booking.teams_url` alavirran solmuissa. Jokainen toiminto palauttaa myös arvon `status: "success"` ja oman `operation`-arvonsa.

## Aiheeseen liittyvät

- [Google Meet](google-meet-node.md) Google-kalenterille
- [Outlook Trigger](outlook-trigger-node.md)
- [Tunnistetiedot](../reference/credentials.md)
- [Integraatiot](../reference/integrations.md)
- [Tunnistetietojen jakaminen](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
