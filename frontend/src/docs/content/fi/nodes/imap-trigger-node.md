# IMAP Trigger

**IMAP Trigger** -solmu kyselyttää sähköpostilaatikkoa säännöllisin väliajoin ja käynnistää workflown jokaisesta uudesta viestistä. Tämä nollasyötteinen trigger-solmu on suunniteltu saapuvan sähköpostin automatisointiin, kuten tukipyyntöjen käsittelyyn, jaettujen postilaatikoiden seurantaan sekä hyväksyntäviestien hallintaan.

## Yleiskatsaus

| Ominaisuus | Arvo |
|-----------|------|
| Syötteet | 0 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|--------|--------|
| `credentialId` | UUID | `imap`-tunnistetiedot, jotka sisältävät palvelimen, kirjautumistiedot, postilaatikon ja SSL-asetukset |
| `pollIntervalMinutes` | Kokonaisluku | Kuinka usein Heym tarkistaa postilaatikon uusien viestien varalta |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Tallentaa jokaisen liitteen workflow'n omistajan Heym Driveen ajon aikana. Oletuksena pois päältä |

## Asennusopas

### 1. Luo `imap`-tunnistetiedot

1. Siirry kohtaan **Asetukset → Tunnistetiedot → Uudet tunnistetiedot**
2. Valitse tyyppi **IMAP Email Inbox**
3. Syötä:
   - **IMAP Host** (esim. `imap.gmail.com`)
   - **IMAP Port** (`993` SSL/TLS:lle useimmilla palveluntarjoajilla)
   - **Käyttäjätunnus / Sähköposti**
   - **Salasana / Sovellussalasana**
   - Valinnainen **Postilaatikko** (oletus: `INBOX`)
4. Jätä **Use SSL / TLS** käyttöön, ellei sähköpostipalvelin vaadi eksplisiittisesti ei-SSL IMAP:ia
5. Tallenna tunnistetiedot

### 2. Lisää solmu workflowsiin

1. Vedä **IMAP Trigger** canvakselle
2. Valitse solmu avataksesi ominaisuuspaneelin
3. Valitse `imap`-tunnistetiedot
4. Aseta **Poll Interval (Minutes)** kokonaislukuarvoilla, kuten `1`, `5` tai `15`
5. Kytke **Download attachments to Drive** päälle, kun myöhempi solmu tarvitsee liitetiedostot, ei vain niiden nimiä

## Trigger-semantiikka

- Ensimmäinen kysely luo perustason nykyisestä postilaatikon sisällöstä eikä **toista** vanhempia viestejä.
- Myöhemmät kyselyt käynnistävät workflown jokaisesta viestistä, jonka IMAP UID on uudempi kuin tallennettu kursori.
- Jos postilaatikon `UIDVALIDITY` muuttuu, Heym nollaa kursorin ja luo uuden perustason välttääkseen kaksoiskäsittelyn.
- Kun trigger osoittaa toiseen postilaatikkoon (kirjautumistieto, isäntä, käyttäjänimi tai kansio), muodostetaan uusi perustaso, jotta kyseisen postilaatikon olemassa olevia viestejä ei suoriteta.
- Jokainen uusi sähköposti käynnistää erillisen workflow-suorituksen, jossa `trigger_source = "imap"`.

## Tulostekentät

Kun solmu on käynnistynyt, alaspäin suuntautuvat solmut voivat käyttää seuraavia:

| Lauseke | Kuvaus |
|------------|-------------|
| `$nodeLabel.email` | Koko jäsennelty sähköpostin payload |
| `$nodeLabel.email.subject` | Dekoodattu aihe |
| `$nodeLabel.email.from` | Raaka `From`-otsake |
| `$nodeLabel.email.fromAddresses` | Jäsennelty lähettäjälista |
| `$nodeLabel.email.toAddresses` | Jäsennelty vastaanottajalista |
| `$nodeLabel.email.ccAddresses` | Jäsennelty CC-lista |
| `$nodeLabel.email.replyToAddresses` | Jäsennelty vastausosoitelista |
| `$nodeLabel.email.text` | Pelkkä tekstiviesti |
| `$nodeLabel.email.html` | HTML-viesti |
| `$nodeLabel.email.attachments` | Liitemetatiedon taulukko (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekoodattu otsakeobjekti |
| `$nodeLabel.email.uid` | IMAP UID dedupointia tai lokitusta varten |
| `$nodeLabel.attachments` | Yksi kohde liitettä kohden sähköpostin järjestyksessä (katso alla) |
| `$nodeLabel.file_ids` | Tallennettujen liitteiden Drive-tiedostotunnukset; `[]`, kun asetus on pois päältä |
| `$nodeLabel.triggered_at` | ISO-aikaleima workflow-suoritukselle |

## Liitteet Heym Drivessa

Kun **Download attachments to Drive** on päällä, jokainen liite tallennetaan workflow'n omistajan [Driveen](../tabs/drive-tab.md), lähteenä IMAP Trigger. Jokaisella `$nodeLabel.attachments`-kohteella on:

| Kenttä | Kuvaus |
|-------|-------------|
| `id` | Drive-tiedostotunnus tai `null`, kun tiedostoa ei tallennettu |
| `filename` | Liitteen tiedostonimi |
| `content_type` | MIME-tyyppi, esimerkiksi `application/pdf` |
| `size_bytes` | Koko tavuina |
| `download_url` | Driven latauslinkki tai `null`, kun tiedostoa ei tallennettu |
| `skipped_reason` | `null` tallennetulle tiedostolle, muuten `too_large`, `too_many` tai `unavailable` |

`$nodeLabel.file_ids` on samanmuotoinen kuin Slack-solmun `file_ids`. Laita se [Agent](./agent-node.md)-solmun käyttäjäviestiin, jolloin agentti avaa tiedostot tiedostoanalyysillä, tai välitä se [Converter](./converter-node.md)- tai [Drive](./drive-node.md)-solmulle.

Kun asetus on pois päältä, `$nodeLabel.attachments` sisältää samat metatiedot kuin `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), joten `attachments`-arvoa lukevat lausekkeet toimivat molemmissa tiloissa. `email.attachments` ei koskaan muutu.

**Rajat:**

- Driven tiedostokokorajaa suurempi liite ohitetaan `too_large`-merkinnällä; muut tallennetaan silti.
- Sähköpostia kohden tallennetaan enintään 10 liitettä. Loput luetellaan merkinnällä `too_many`.
- Heym hakee sähköpostin uudelleen ajon alkaessa. Jos se on poistettu tai siirretty, tai postilaatikko on rakennettu uudelleen (`UIDVALIDITY` muuttui), mitään ei tallenneta ja jokainen kohde on `unavailable`. Ajo jatkuu sähköpostin tekstillä.
- Tallennusvirhe, kuten täysi levy, epäonnistuttaa vaiheen eikä jätä osittaisia tiedostoja.
- Sähköposti pysyy lukemattomana: Heym avaa postilaatikon vain luku -tilassa.
- Nämä ajot pysyvät [pääinstanssissa](../reference/cluster.md), jossa Drive-tiedostot sijaitsevat.

## Esimerkkiworkflow

**Saapuva tukipyyntö → tiivistä → reititä**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** -solmun nimi: `supportInbox`
- **LLM** -käyttäjäviesti: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Ehto**: `$supportInbox.email.subject.lower().contains("urgent")`

**Laskujen postilaatikko → lue PDF → kirjaa se**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** -tunniste: `invoiceInbox`, **Download attachments to Drive** päällä
- **Agent**-käyttäjäviesti: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** lisää yhden rivin laskua kohden

## Huomioita

- Monet palveluntarjoajat vaativat IMAP-käyttöön **sovellussalasanan** päätilin salasanan sijaan.
- Liitteiden sisältö ei koskaan päädy workflow'n syötteeseen tai suoritushistoriaan; vain metatiedot. Kytke **Download attachments to Drive** päälle, jotta voit työskennellä itse tiedostojen kanssa.
- Tiedostonimen sisältävät upotetut kuvat, kuten allekirjoituslogo, lasketaan liitteiksi.
- Käytä [Send Email](./send-email-node.md)-, [Telegram](./telegram-node.md)-, [Slack](./slack-node.md)- tai [DataTable](./datatable-node.md) -solmua alavirrassa uusien sähköpostien reitittämiseen tai kirjaamiseen.

## Aiheeseen liittyvät

- [Triggerit](../reference/triggers.md) – Yleiskatsaus kaikista workflown käynnistyspisteistä
- [Kolmannen osapuolen integraatiot](../reference/integrations.md) – IMAP-tunnistetietojen asennus
- [Tunnistetiedot-välilehti](../tabs/credentials-tab.md) – Lisää ja hallinnoi `imap`-tunnistetietoja
- [Send Email](./send-email-node.md) – Vastaa tai välitä saapuvia viestejä
