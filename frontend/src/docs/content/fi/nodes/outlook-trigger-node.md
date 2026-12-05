# Outlook Trigger

**Outlook Trigger** -solmu valvoo Outlook.com- tai Microsoft 365 -postilaatikkoa (työ tai koulu) Microsoft Graphin kautta ja käynnistää workflown kerran jokaista uutta sähköpostia kohden. Se tekee kaiken, mitä [IMAP Trigger](./imap-trigger-node.md) tekee, samalla `email`-tulosteella, ja lisää sen, mikä Outlookissa on: Kohdennettu- ja Muu-saapuneet-kansiot, sähköpostikansiot, liputetut sähköpostit, aliasosoitteet ja toiminnon, jonka Heym tekee sähköpostille suorituksen alettua, kuten sen merkitsemisen luetuksi.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 0 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-tunnistetiedot (Microsoft OAuth) |
| `pollIntervalMinutes` | Kokonaisluku | Kuinka usein Heym tarkistaa postilaatikon. Vähimmäisarvo ja oletus `1` |
| `outlookMailbox` | Merkkijono | Mikä sähköposti käynnistää suorituksen. Katso [Postilaatikot](#mailboxes). Oletus `inbox` |
| `outlookFolderId` | Merkkijono | Sähköpostikansion ID, kun `outlookMailbox` on `folder`. `outlookFolderName` säilyttää polkunsa, kuten `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Vain liputetut sähköpostit**. Vain liputetut sähköpostit postilaatikossa käynnistävät suorituksen. Katso [Liputetut sähköpostit](#flagged-email). Oletuksena pois päältä |
| `outlookAliases` | Merkkijono[] | Vain sähköpostit, jotka lähetetään tai toimitetaan johonkin näistä osoitteista, käynnistävät suorituksen. Tyhjä tarkoittaa mitä tahansa osoitetta |
| `outlookAfterAction` | Merkkijono | Mitä Heym tekee sähköpostille, kun sen suoritus on alkanut. Katso [Suorituksen alettua](#after-the-run-starts). Oletus `none` |
| `outlookDownloadAttachments` | Boolean | **Lataa liitteet Driveen**. Tallentaa jokaisen liitteen workflowin omistajan Heym Driveen suorituksen aikana. Oletuksena pois päältä |

Nämä kentät sisältävät tavallisia arvoja, eivät lausekkeita: kyselijä lukee ne ennen kuin suoritusta on olemassa.

## Asennusohje

### 1. Luo `outlook`-tunnistetiedot

1. Avaa [Microsoft Entra -hallintakeskuksessa](https://entra.microsoft.com) **Sovellusten rekisteröinnit → Uusi rekisteröinti**. Valitse **Tuetut tilityypit** -kohdassa tilit, joiden pitäisi yhdistää: mikä tahansa organisaatio ja henkilökohtaiset Microsoft-tilit tai vain oma organisaatio.
2. Lisää **Web**-uudelleenohjaus-URI: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Käytä paikallisessa kehityksessä selaimen Heym-originia samalla polulla.
3. Lisää **API-käyttöoikeudet** -kohdassa Microsoft Graphin delegoidut käyttöoikeudet `Mail.ReadWrite`, `Mail.Send`, `User.Read` ja `offline_access`. Jos organisaatio ei salli käyttäjien antaa suostumusta sovelluksille, järjestelmänvalvoja klikkaa **Myönnä järjestelmänvalvojan suostumus**.
4. Luo **Varmenteet ja salaisuudet** -kohdassa asiakassalaisuus ja kopioi sen **Arvo**.
5. Avaa **Dashboard → Tunnistetiedot → Uusi → Outlook Mail (OAuth2)**, anna nimi, **Sovelluksen (asiakkaan) ID**, asiakassalaisuus ja **Vuokraaja**, klikkaa sitten **Yhdistä** ja kirjaudu postilaatikolla, jota halutaan valvoa.

| Vuokraaja | Kuka voi yhdistää |
|--------|-----------------|
| `common` (oletus) | Työ-, koulu- ja henkilökohtaiset Microsoft-tilit |
| `organizations` | Mikä tahansa työ- tai koulutili |
| `consumers` | Vain Outlook.com-, Hotmail- ja Live-tilit |
| Vuokraajan ID tai toimialue, kuten `contoso.com` | Kyseisen organisaation tilit |

Tokenit salataan tallennustilassa ja uusitaan automaattisesti. `Mail.ReadWrite` sallii Heymin lukea sähköpostia, merkitä sen luetuksi ja siirtää sitä kansioiden välillä, ja `Mail.Send` sallii [Outlook-lähetys](./outlook-send-node.md) -solmun lähettää postilaatikosta. Heym ei koskaan poista sähköpostia pysyvästi. Tunnistetiedot näyttävät yhdistetyn osoitteen, kun yhteys on muodostettu.

### 2. Lisää solmu workflowiin

1. Vedä **Outlook Trigger** canvasille ja valitse `outlook`-tunnistetiedot.
2. Valitse **Postilaatikko**. Valitse **Kansio…** -vaihtoehdolle yksi tilin kansioista luettelosta; sisäkkäiset kansiot näyttävät polkunsa.
3. Ota **Vain liputetut sähköpostit** käyttöön, jotta suorituksia käynnistetään vain liputetuista sähköposteista.
4. Luettele halutessasi osoitteet kohdassa **Vain sähköpostit osoitteeseen**. Tilin omat osoitteet (ensisijainen ja sen aliasosoitteet) näytetään klikattavina merkkeinä.
5. Valitse, mitä tapahtuu **Suorituksen alettua**, ja ota **Lataa liitteet Driveen** käyttöön, kun myöhempi solmu tarvitsee tiedostot.

### Exchange Server (on-premises)

Organisaatiolle, joka käyttää omaa Exchange Serveriä Microsoft 365:n sijaan, valitaan `outlook`-tunnistetiedoissa **Kirjaudu sisään → Exchange Server (on-premises)** ja annetaan sähköpostiosoite ja Windows-salasanan; käyttäjänimi (tyhjä kirjautuu sähköpostiosoitteella) ja palvelin ovat valinnaisia. Heym lukee postilaatikon Exchange Web Servicesin kautta; katso [Exchange Server -kirjautuminen](../reference/integrations.md#exchange-server-on-premises). Kaikki postilaatikot toimivat paitsi **Kohdennettu** ja **Muu**, joita Exchange Serverissä ei ole. Jos Exchange hylkää salasanan, triggeri lopettaa kyselyn, kunnes tunnistetiedot päivitetään.

## Postilaatikot

| `outlookMailbox` | Käynnistää suorituksen |
|------------------|------------------|
| `inbox` | Kaikille saapuneisiin vastaanotetuille sähköposteille |
| `focused` | Saapuneiden sähköposteille **Kohdennettu**-kansiossa |
| `other` | Saapuneiden sähköposteille **Muu**-kansiossa |
| `important` | Korkeaksi tärkeydeksi merkityille sähköposteille missä tahansa sähköpostia vastaanottavassa kansiossa |
| `sent` | Sähköposteille, jotka tili lähettää (Lähetetyt) |
| `all` | Kaikille vastaanotetuille sähköposteille, myös arkistoiduille ja kansioihin siirretyille. Lähetetyt, Luonnokset, Poistetut, Roskaposti ja Lähtevät jätetään pois |
| `folder` | Sähköposteille valitussa kansiossa, esimerkiksi kansiossa, johon Outlook-sääntö siirtää sähköpostia |

Suoritus käynnistyy, kun sähköposti vastaanotetaan postilaatikkoon. Sähköposti, jonka Outlook-sääntö siirtää kansioon, lasketaan kyseiseen kansioon. Vanhojen sähköpostien siirtäminen käsin kansioon ei käynnistä suoritusta; käytä **Vain liputetut sähköpostit** -asetusta, kun vanhoja sähköposteja halutaan valita itse.

## Liputetut sähköpostit

Kun **Vain liputetut sähköpostit** (`outlookFlaggedOnly`) on käytössä, vain valitun postilaatikon liputetut sähköpostit käynnistävät suorituksen:

- Sähköpostin liputtaminen käynnistää sen suorituksen seuraavassa kyselyssä riippumatta siitä, kuinka vanha sähköposti on.
- Jo liputettuna saapuva sähköposti (esimerkiksi säännön vuoksi) käynnistää myös suorituksen.
- Sähköpostit, jotka liputettiin ennen triggerin käyttöönottoa, eivät käynnistä suorituksia.
- Liputuksen poistaminen ja sähköpostin liputtaminen uudelleen käynnistää uuden suorituksen. Lipun merkitseminen valmiiksi lasketaan liputuksen poistamiseksi.

Se yhdistyy kaikkiin postilaatikoihin: **Saapuneet** ja **Vain liputetut sähköpostit** reagoi saapuneiden liputuksiin, **Kaikki sähköpostit** liputuksiin missä tahansa. Triggeri seuraa enintään 1 000 liputettua sähköpostia postilaatikkoa kohti.

## Aliasosoitteet

Kun **Vain sähköpostit osoitteeseen** -kentässä (`outlookAliases`) on osoitteita, sähköposti käynnistää suorituksen vain, kun jokin niistä on sen `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- tai `X-Forwarded-To`-osoitteiden joukossa. Haku ei erota kirjainkokoa.

Käytä sitä:

- Microsoft 365 -aliasosoitteelle (postilaatikon ylimääräinen osoite), kuten `sales@contoso.com`,
- plus-osoitteelle, kuten `me+invoices@contoso.com`. Plus-osoite vastaa vain itseään.

## Suorituksen alettua

| `outlookAfterAction` | Vaikutus Outlookissa |
|----------------------|-------------------|
| `none` | Ei mitään. Sähköposti jää ennalleen (oletus) |
| `markRead` | Merkitsee sähköpostin luetuksi |
| `archive` | Siirtää sen Arkisto-kansioon |
| `markReadAndArchive` | Molemmat |
| `delete` | Siirtää sen Poistetut-kansioon, josta se voidaan palauttaa |

Heym tekee toiminnon, kun sähköpostin suoritus on alkanut, riippumatta suorituksen tuloksesta, myös kun suoritus odottaa ihmisen tarkastusta tai ajetaan toisella [instanssilla](../reference/cluster.md). Jos suoritusta ei voitu käynnistää lainkaan, sähköposti jätetään rauhaan. Outlookin hylkäämä toiminto (esimerkiksi **Arkisto** postilaatikossa, jossa ei ole Arkisto-kansiota) kirjataan lokiin, ja seuraava sähköposti ajetaan silti. Heym ei koskaan poista sähköpostia pysyvästi.

## Triggerin toimintaperiaate

- Ensimmäinen kysely tallentaa postilaatikon sijainnin eikä **toista** vanhoja sähköposteja.
- Jokainen uusi sähköposti käynnistää erillisen suorituksen arvolla `trigger_source = "outlook"`, enintään kerran, myös usean workerin ja usean instanssin asennuksissa.
- Postilaatikossa jopa 10 minuuttia vastaanottamisen jälkeen ilmestyvä sähköposti käynnistää silti suorituksensa.
- Yksi kysely ajaa enintään 50 sähköpostia; loput ajetaan seuraavalla kyselyllä.
- Tilin, postilaatikon, kansion tai **Vain liputetut sähköpostit** -asetuksen muuttaminen tallentaa postilaatikon sijainnin uudelleen käynnistämättä suorituksia.
- Triggerin poistaminen käytöstä ja ottaminen uudelleen käyttöön aloittaa senhetkisestä postilaatikon tilasta.

## Tulostekentät

`email`-payloadilla on samat kentät kuin [IMAP Triggerillä](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ilman IMAP:n `uid`-kenttää, sekä:

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook-viestin ID (pysyy samana, kun sähköposti siirretään kansioiden välillä) |
| `$nodeLabel.email.conversationId` | Outlook-keskustelun ID |
| `$nodeLabel.email.folderId` | Sen kansion ID, jossa sähköposti on |
| `$nodeLabel.email.categories` | Sähköpostin Outlook-luokat, esimerkiksi `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` tai `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` tai `other` |
| `$nodeLabel.email.flagged` | Onko sähköposti liputettu |
| `$nodeLabel.email.isRead` | Oliko sähköposti luettu, kun kysely näki sen |
| `$nodeLabel.email.webLink` | Linkki, joka avaa sähköpostin Outlookissa verkossa |
| `$nodeLabel.email.snippet` | Outlookin lyhyt esikatselu sisällöstä |
| `$nodeLabel.attachments` | Yksi kohde liitettä kohti sähköpostin järjestyksessä |
| `$nodeLabel.file_ids` | Tallennettujen liitteiden Drive-tiedostojen ID:t; `[]`, kun kytkin on pois päältä |
| `$nodeLabel.triggered_at` | Workflown suorituksen ISO-aikaleima |

## Liitteet Heym Drivessä

**Lataa liitteet Driveen** toimii kuten [IMAP Triggerissä](./imap-trigger-node.md#attachments-in-heym-drive): samat `attachments`-kohteen kentät ja samat `skipped_reason`-arvot, enintään 10 liitettä sähköpostia kohti, kukin Drive-tiedoston kokorajan sisällä. Heym hakee sähköpostin uudelleen Outlook-ID:llään suorituksen aikana, joten suorituksen jälkeisen toiminnon Arkistoon tai Poistettu-kansioon siirtämä sähköposti voidaan silti lukea. Nämä suoritukset pysyvät [pääinstanssilla](../reference/cluster.md), jossa Drive-tiedostot sijaitsevat.

## Esimerkkiworkflowt

**Kohdennettu saapuneet → tiivistä → merkitse luetuksi**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** -tunniste `supportOutlook`, Postilaatikko **Kohdennettu saapuneet**, Suorituksen alettua **Merkitse luetuksi**
- **LLM**-käyttäjäviesti: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Liputa sähköposti → luo seurantatehtävä**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** -tunniste `flaggedOutlook`, Postilaatikko **Saapuneet**, **Vain liputetut sähköpostit** käytössä
- **Agent**-käyttäjäviesti: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Laskukansio → lue PDF-tiedostot → arkistoi**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** -tunniste `invoiceOutlook`, Postilaatikko **Kansio…** `Inbox / Invoices`, **Merkitse luetuksi ja siirrä Arkistoon**
- **Agent**-käyttäjäviesti: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Huomautukset

- Käytä [Gmail Triggeriä](./gmail-trigger-node.md) Gmailille ja [IMAP Triggeriä](./imap-trigger-node.md) muille sähköpostipalveluille. Microsoft 365 ei enää hyväksy salasanoja IMAP:n kautta, joten suosi tätä solmua Outlook-postilaatikoille.
- Triggeri lukee kirjautuneen käyttäjän oman postilaatikon.
- Liitteiden sisältö ei koskaan päädy workflowin syötteeseen tai suoritushistoriaan; vain metatiedot päätyvät.
- Workflow, joka valvoo `sent`-postilaatikkoa ja lähettää myös sähköpostia samalta tililtä, käynnistää itsensä uudelleen. Suodata ensin vastaanottajan tai aiheen mukaan.

## Aiheeseen liittyvät

- [Triggerit](../reference/triggers.md): kaikki workflown käynnistyskohdat
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#outlook-mail-oauth2): Outlook-tunnistetietojen asennus
- [Tunnistetietojen jakaminen](../reference/credentials-sharing.md#outlook-mailbox-access): mitä Outlook-tunnistetietojen jakaminen sallii
- [Outlook-lähetys](./outlook-send-node.md): vastaa samasta Outlook-postilaatikosta
- [Sähköpostin lähetys](./send-email-node.md): vastaa tai välitä saapuva sähköposti SMTP:n kautta
