# Gmail Trigger

**Gmail Trigger** -solmu valvoo Gmail- tai Google Workspace -postilaatikkoa Gmail API:n kautta ja käynnistää workflown kerran jokaista uutta sähköpostia kohden. Se tekee kaiken, mitä [IMAP Trigger](./imap-trigger-node.md) tekee, samalla `email`-tulosteella, ja lisää sen, mikä on vain Gmailissa: saapuneiden välilehdet (Ensisijainen, Tarjoukset ja muut), tunnisteet, aliasosoitteet ja toiminnon, jonka Heym tekee sähköpostille suorituksen alettua, kuten sen merkitsemisen luetuksi.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 0 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-tunnistetiedot (Google OAuth) |
| `pollIntervalMinutes` | Kokonaisluku | Kuinka usein Heym tarkistaa postilaatikon. Vähimmäisarvo ja oletus `1` |
| `gmailMailbox` | Merkkijono | Mikä sähköposti käynnistää suorituksen. Katso [Postilaatikot](#mailboxes). Oletus `inbox` |
| `gmailLabelId` | Merkkijono | Gmailin tunnisteen ID, kun `gmailMailbox` on `label`. `gmailLabelName` säilyttää näyttönimensä |
| `gmailAliases` | Merkkijono[] | Vain sähköpostit, jotka lähetetään tai toimitetaan johonkin näistä osoitteista, käynnistävät suorituksen. Tyhjä tarkoittaa mitä tahansa osoitetta |
| `gmailAfterAction` | Merkkijono | Mitä Heym tekee sähköpostille, kun sen suoritus on alkanut. Katso [Suorituksen alettua](#after-the-run-starts). Oletus `none` |
| `gmailDownloadAttachments` | Boolean | **Lataa liitteet Driveen**. Tallentaa jokaisen liitteen workflowin omistajan Heym Driveen suorituksen aikana. Oletuksena pois päältä |

Nämä kentät sisältävät tavallisia arvoja, eivät lausekkeita: kyselijä lukee ne ennen kuin suoritusta on olemassa.

## Asennusohje

### 1. Luo `gmail`-tunnistetiedot

1. Ota **Gmail API** käyttöön [Google Cloud Consolessa](https://console.cloud.google.com).
2. Määritä OAuth-suostumusnäyttö ja luo **Web-sovellus**-tyyppinen OAuth-asiakas. Lisää Google-tili testikäyttäjäksi, jos sovellus on testitilassa.
3. Rekisteröi `https://your-heym-domain/api/credentials/gmail/oauth/callback` valtuutetuksi uudelleenohjaus-URI:ksi. Käytä paikallisessa kehityksessä selaimen Heym-originia samalla polulla.
4. Avaa **Dashboard → Tunnistetiedot → Uusi → Gmail (OAuth2)**, anna nimi, Client ID ja Client Secret, klikkaa sitten **Yhdistä** ja kirjaudu Gmail-tilillä, jota halutaan valvoa.
5. Salli Heymin lukea, lähettää ja järjestää sähköpostia (`gmail.modify`). Tunnistetiedot näyttävät tämän jälkeen yhdistetyn osoitteen.

Tokenit salataan tallennustilassa ja uusitaan automaattisesti. `gmail.modify` sallii Heymin lukea sähköpostia, muuttaa tunnisteita ja siirtää sähköpostia roskakoriin sekä [Gmail-lähetys](./gmail-send-node.md) -solmun lähettää tililtä. Se ei voi poistaa sähköpostia pysyvästi.

### 2. Lisää solmu workflowiin

1. Vedä **Gmail Trigger** canvasille ja valitse `gmail`-tunnistetiedot.
2. Valitse **Postilaatikko**. Valitse **Tunniste…** -vaihtoehdolle yksi tilin tunnisteista luettelosta.
3. Luettele halutessasi osoitteet kohdassa **Vain sähköpostit osoitteeseen**. Tilin omat osoitteet (ensisijainen ja sen **Lähetä viestejä nimellä** -aliasosoitteet) näytetään klikattavina merkkeinä.
4. Valitse, mitä tapahtuu **Suorituksen alettua**, ja ota **Lataa liitteet Driveen** käyttöön, kun myöhempi solmu tarvitsee tiedostot.

## Postilaatikot

| `gmailMailbox` | Käynnistää suorituksen |
|----------------|------------------|
| `inbox` | Kaikille saapuneiden kansiossa oleville sähköposteille välilehdestä riippumatta |
| `primary` | Saapuneiden **Ensisijainen**-välilehden sähköposteille, eli ei Social-, Tarjoukset-, Päivitykset- tai Keskustelut-välilehdiltä |
| `social`, `promotions`, `updates`, `forums` | Saapuneiden sähköposteille kyseisellä välilehdellä |
| `important` | Sähköposteille, jotka Gmail merkitsee tärkeiksi |
| `starred` | Tähdellä merkityille sähköposteille |
| `sent` | Sähköposteille, jotka tili lähettää |
| `all` | Kaikille vastaanotetuille sähköposteille, myös arkistoiduille (esimerkiksi sähköpostit, joiden kohdalla Gmail-suodatin ohittaa saapuneet-kansion). Tilin omat lähetetyt sähköpostit jätetään pois |
| `label` | Sähköposteille, joissa on valittu tunniste |

Suoritus käynnistyy, kun sähköposti saapuu postilaatikkoon, ja myös kun se myöhemmin siirretään tai merkitään siihen: sähköpostin tähtimerkintä käynnistää `starred`-suorituksen ja tunnisteen lisäävä Gmail-suodatin `label`-suorituksen. Postilaatikosta poistuva ja takaisin palaava sähköposti käynnistää uuden suorituksen, kuten IMAP-kansioon takaisin siirretty viesti. Luonnokset, Roskaposti ja Roskakori eivät koskaan käynnistä suorituksia.

## Aliasosoitteet

Kun **Vain sähköpostit osoitteeseen** -kentässä (`gmailAliases`) on osoitteita, sähköposti käynnistää suorituksen vain, kun jokin niistä on sen `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- tai `X-Forwarded-To`-osoitteiden joukossa. Haku ei erota kirjainkokoa, ja `gmail.com`-osoitteiden kohdalla se jättää huomiotta pisteet, jotka Gmail jättää huomiotta, joten `jane.doe@gmail.com` vastaa osoitetta `janedoe@gmail.com`.

Käytä sitä:

- **Lähetä viestejä nimellä** -aliasosoitteelle tai Google Workspace -aliasosoitteelle, kuten `sales@example.com`,
- plus-osoitteelle, kuten `me+invoices@gmail.com`. Plus-osoite vastaa vain itseään: `me@gmail.com` ei vastaa osoitteeseen `me+invoices@gmail.com` lähetettyä sähköpostia, eikä päinvastoin.

## Suorituksen alettua

| `gmailAfterAction` | Vaikutus Gmailissa |
|--------------------|-----------------|
| `none` | Ei mitään. Sähköposti jää ennalleen (oletus) |
| `markRead` | Merkitsee sähköpostin luetuksi |
| `archive` | Poistaa sen saapuneet-kansiosta |
| `markReadAndArchive` | Molemmat |
| `trash` | Siirtää sen Roskakoriin, jossa Gmail säilyttää sitä 30 päivää |

Heym tekee toiminnon, kun sähköpostin suoritus on alkanut, riippumatta suorituksen tuloksesta, myös kun suoritus odottaa ihmisen tarkastusta tai ajetaan toisella [instanssilla](../reference/cluster.md). Jos suoritusta ei voitu käynnistää lainkaan, sähköposti jätetään rauhaan. Gmailin hylkäämä toiminto kirjataan lokiin, ja seuraava sähköposti ajetaan silti. Heym ei koskaan poista sähköpostia pysyvästi.

Triggeri, jonka toiminto siirtää sähköpostin pois postilaatikosta (arkistointi, Roskakori), voi saada toisen saman postilaatikon Gmail Triggerin ohittamaan sen, jos se kyselyttää myöhemmin. Anna tällaisille workflowille sama triggeri tai käytä sen sijaan toimintoa `markRead`.

## Triggerin toimintaperiaate

- Ensimmäinen kysely tallentaa postilaatikon sijainnin eikä **toista** vanhoja sähköposteja.
- Jokainen uusi sähköposti käynnistää erillisen suorituksen arvolla `trigger_source = "gmail"`, enintään kerran, myös usean workerin ja usean instanssin asennuksissa.
- Yksi kysely ajaa enintään 50 sähköpostia; loput ajetaan seuraavalla kyselyllä.
- Kun tunnistetiedot yhdistetään uudelleen toiseen Google-tiliin tai Gmail ei enää säilytä postilaatikon historiaa viimeisestä kyselystä (noin viikon poissaolon jälkeen), triggeri tallentaa postilaatikon sijainnin uudelleen käynnistämättä suorituksia.
- Triggerin poistaminen käytöstä ja ottaminen uudelleen käyttöön aloittaa senhetkisestä postilaatikon tilasta.

## Tulostekentät

`email`-payloadilla on samat kentät kuin [IMAP Triggerillä](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ilman IMAP:n `uid`-kenttää, sekä:

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.email.id` | Gmailin viestin ID |
| `$nodeLabel.email.threadId` | Gmailin ketjun ID |
| `$nodeLabel.email.labelIds` | Viestin Gmail-tunnisteet, esimerkiksi `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmailin lyhyt esikatselu sisällöstä |
| `$nodeLabel.attachments` | Yksi kohde liitettä kohti sähköpostin järjestyksessä |
| `$nodeLabel.file_ids` | Tallennettujen liitteiden Drive-tiedostojen ID:t; `[]`, kun kytkin on pois päältä |
| `$nodeLabel.triggered_at` | Workflown suorituksen ISO-aikaleima |

## Liitteet Heym Drivessä

**Lataa liitteet Driveen** toimii kuten [IMAP Triggerissä](./imap-trigger-node.md#attachments-in-heym-drive): samat `attachments`-kohteen kentät ja samat `skipped_reason`-arvot, enintään 10 liitettä sähköpostia kohti, kukin Drive-tiedoston kokorajan sisällä. Heym hakee sähköpostin uudelleen Gmail-ID:llään suorituksen aikana, joten suorituksen jälkeisen toiminnon Roskakoriin siirtämä sähköposti voidaan silti lukea. Nämä suoritukset pysyvät [pääinstanssilla](../reference/cluster.md), jossa Drive-tiedostot sijaitsevat.

## Esimerkkiworkflowt

**Ensisijainen saapuneet → tiivistä → merkitse luetuksi**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** -tunniste `supportGmail`, Postilaatikko **Ensisijainen välilehti**, Suorituksen alettua **Merkitse luetuksi**
- **LLM**-käyttäjäviesti: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Laskutunniste → lue PDF-tiedostot → arkistoi**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** -tunniste `invoiceGmail`, Postilaatikko **Tunniste…** `Invoices`, **Merkitse luetuksi ja arkistoi**
- **Agent**-käyttäjäviesti: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Huomautukset

- Käytä [IMAP Triggeriä](./imap-trigger-node.md) muihin sähköpostipalveluihin kuin Gmailiin.
- Liitteiden sisältö ei koskaan päädy workflowin syötteeseen tai suoritushistoriaan; vain metatiedot päätyvät.
- Workflow, joka valvoo `sent`-postilaatikkoa ja lähettää myös sähköpostia samalta tililtä, käynnistää itsensä uudelleen. Suodata ensin vastaanottajan tai aiheen mukaan.

## Aiheeseen liittyvät

- [Triggerit](../reference/triggers.md): kaikki workflown käynnistyskohdat
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#gmail-oauth2): Gmail-tunnistetietojen asennus
- [Tunnistetietojen jakaminen](../reference/credentials-sharing.md#gmail-mailbox-access): mitä Gmail-tunnistetietojen jakaminen sallii
- [Gmail-lähetys](./gmail-send-node.md): vastaa samasta Gmail-tilistä
- [Sähköpostin lähetys](./send-email-node.md): vastaa tai välitä saapuva sähköposti SMTP:n kautta
