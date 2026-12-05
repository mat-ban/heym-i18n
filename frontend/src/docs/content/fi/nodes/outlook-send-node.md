# Outlook-lähetys

**Outlook-lähetys**-solmu lähettää sähköpostin Outlook.com- tai Microsoft 365 -postilaatikosta (työ tai koulu) Microsoft Graphin kautta. Siinä on kaikki [Sähköpostin lähetys](./send-email-node.md) -solmun kentät (Vastaanottaja, Kopio, Piilokopio, Aihe, Sisältö ja Drive-liitteet), ja se käyttää samoja `outlook`-tunnistetietoja kuin [Outlook Trigger](./outlook-trigger-node.md). Microsoft poistaa salasanakirjautumisen SMTP:stä, joten tämä on tapa lähettää Microsoft-postilaatikosta. Lähetetty sähköposti näkyy postilaatikon **Lähetetyt**-kansiossa.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 1 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-tunnistetiedot (Microsoft OAuth) |
| `fromAddress` | lauseke | Valinnainen. Toinen lähettäjäosoite: tilin aliasosoite tai jaettu postilaatikko, jonka nimissä tili saa lähettää. Tyhjä kenttä lähettää kirjautuneena olevana tilinä |
| `to` | lauseke | Vastaanottaja(t). Useammalle erotettu pilkulla; lainausmerkeissä oleva nimi, kuten `"Doe, John" <john@example.com>`, lasketaan yhdeksi |
| `cc` | lauseke | Kopiovastaanottaja(t) |
| `bcc` | lauseke | Piilokopiovastaanottaja(t). Piilotettu muilta vastaanottajilta |
| `subject` | lauseke | Sähköpostin aihe |
| `emailBody` | lauseke | Sähköpostin sisältö. Sisältö, jossa on HTML-tageja kuten `<p>`, `<div>`, `<table>` tai `<br>`, lähetetään HTML:nä, kaikki muu tekstinä |
| `attachments` | lauseke | Pilkulla erotetut liitettävät [Drive](./drive-node.md) -tiedostojen ID:t. Vain workflowin omistajan omistamia tai hänen tiiminsä kanssa jaettuja tiedostoja voi liittää |

Tyhjä Aihe tai Sisältö jää tyhjäksi. Jokainen tekstikenttä hyväksyy `$`-lausekkeet, ja jokainen niistä voidaan jättää [Agent-solmun](./agent-node.md) täytettäväksi, kun solmu liitetään työkaluksi.

## Asennusohje

1. Luo `outlook`-tunnistetiedot [Outlook Triggerin asennusohjeen](./outlook-trigger-node.md#setup-guide) mukaisesti. Lähettäminen vaatii Microsoft Graphin delegoidun käyttöoikeuden `Mail.Send` sekä käyttöoikeudet `Mail.ReadWrite`, `User.Read` ja `offline_access`.
2. Vedä **Outlook-lähetys** canvasille ja valitse tunnistetiedot.
3. Jätä **Lähettäjä** tyhjäksi lähettääksesi tilinä tai anna toinen osoite. Tilin omat osoitteet näytetään kentän alla.
4. Täytä **Vastaanottaja**, **Aihe** ja **Sisältö** sekä valinnaisesti **Kopio**, **Piilokopio** ja **Liitteet**.

### Ennen Outlook-lähetystä yhdistetyt tunnistetiedot

Ennen tämän solmun olemassaoloa yhdistetyille Outlook-tunnistetiedoille myönnettiin vain `Mail.ReadWrite`, jolla ei voi lähettää. Niiden triggerit toimivat edelleen. Lähettäminen niillä edellyttää `Mail.Send`-käyttöoikeuden lisäämistä sovelluksen API-käyttöoikeuksiin, minkä jälkeen tunnistetiedot avataan kohdassa **Tunnistetiedot** ja **Yhdistä**-painiketta klikataan uudelleen. Siihen asti solmu näyttää muistutuksen tunnistetietojen alla ja suoritus epäonnistuu ennen lähettämistä.

### Exchange Server (on-premises)

Organisaation omaan Exchange Serveriin kirjautuvat `outlook`-tunnistetiedot lähettävät Exchange Web Servicesin kautta ja säilyttävät kopion kansiossa Lähetetyt. `Mail.Send`-käyttöoikeutta tai uudelleenyhdistämistä ei tarvita; katso [Exchange Server -kirjautuminen](../reference/integrations.md#exchange-server-on-premises).

## Lähettäjäosoite

Exchange päättää, kuka saa lähettää milläkin osoitteella. Aliasosoitteesta lähettäminen toimii, kun organisaatio sallii sen, ja jaetusta postilaatikosta lähettäminen edellyttää **Lähetä nimellä** -käyttöoikeutta kyseisessä postilaatikossa. Kun Microsoft hylkää Lähettäjä-osoitteen, solmu epäonnistuu Microsoftin ilmoittamasta syystä.

## Esimerkki

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Huomautukset

- Suuret liitteet (3 Mt ja enemmän) ladataan osissa, joten viesti voi olla niin suuri kuin postilaatikko sallii (Microsoft 365:ssä oletuksena 35 Mt).
- Liitteitä sisältävä suoritus ajetaan klusterin pääinstanssissa, jossa Drive-tiedostot sijaitsevat. Ilman liitteitä se voi ajaa millä tahansa instanssilla.
- Käytä [Sähköpostin lähetys](./send-email-node.md) -solmua muihin sähköpostipalveluihin.

## Aiheeseen liittyvät

- [Outlook Trigger](./outlook-trigger-node.md): käynnistä workflow uudesta Outlook-sähköpostista
- [Gmail-lähetys](./gmail-send-node.md): sama solmu Gmailille
- [Sähköpostin lähetys](./send-email-node.md): lähetä minkä tahansa SMTP-palvelimen kautta
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#outlook-mail-oauth2): Outlook-tunnistetietojen asennus
- [Tunnistetietojen jakaminen](../reference/credentials-sharing.md#outlook-mailbox-access): mitä Outlook-tunnistetietojen jakaminen sallii
