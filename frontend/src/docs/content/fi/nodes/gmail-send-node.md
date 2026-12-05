# Gmail-lähetys

**Gmail-lähetys**-solmu lähettää sähköpostin Gmail- tai Google Workspace -tililtä Gmail API:n kautta samoilla `gmail`-tunnistetiedoilla kuin [Gmail Trigger](./gmail-trigger-node.md). Siinä on kaikki [Sähköpostin lähetys](./send-email-node.md) -solmun kentät (Vastaanottaja, Kopio, Piilokopio, Aihe, Sisältö ja Drive-liitteet), eikä App Password -salasanaa tai SMTP-palvelinta tarvitse määrittää. Lähetetty sähköposti näkyy tilin **Lähetetyt**-kansiossa.

## Yleiskatsaus

| Ominaisuus | Arvo |
|----------|-------|
| Syötteet | 1 |
| Tulosteet | 1 |
| Tuloste | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametrit

| Parametri | Tyyppi | Kuvaus |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-tunnistetiedot (Google OAuth) |
| `fromAddress` | lauseke | Valinnainen. Yksi tilin **Lähetä viestejä nimellä** -osoitteista. Tyhjä kenttä lähettää tilinä Gmailin sille näyttämällä nimellä |
| `to` | lauseke | Vastaanottaja(t). Useammalle erotettu pilkulla; lainausmerkeissä oleva nimi, kuten `"Doe, John" <john@example.com>`, lasketaan yhdeksi |
| `cc` | lauseke | Kopiovastaanottaja(t) |
| `bcc` | lauseke | Piilokopiovastaanottaja(t). Piilotettu muilta vastaanottajilta |
| `subject` | lauseke | Sähköpostin aihe |
| `emailBody` | lauseke | Sähköpostin sisältö. Sisältö, jossa on HTML-tageja kuten `<p>`, `<div>`, `<table>` tai `<br>`, lähetetään HTML:nä ja tekstimuotoisena vaihtoehtona |
| `attachments` | lauseke | Pilkulla erotetut liitettävät [Drive](./drive-node.md) -tiedostojen ID:t. Vain workflowin omistajan omistamia tai hänen tiiminsä kanssa jaettuja tiedostoja voi liittää |

Tyhjä Aihe tai Sisältö jää tyhjäksi. Jokainen tekstikenttä hyväksyy `$`-lausekkeet, ja jokainen niistä voidaan jättää [Agent-solmun](./agent-node.md) täytettäväksi, kun solmu liitetään työkaluksi.

## Asennusohje

1. Luo `gmail`-tunnistetiedot [Gmail Triggerin asennusohjeen](./gmail-trigger-node.md#setup-guide) mukaisesti. Samat tunnistetiedot lukevat ja lähettävät sähköpostia: `gmail.modify` kattaa molemmat, joten Gmail Triggeriä jo käyttävät tunnistetiedot voivat lähettää yhdistämättä uudelleen.
2. Vedä **Gmail-lähetys** canvasille ja valitse tunnistetiedot.
3. Jätä **Lähettäjä** tyhjäksi lähettääksesi tilinä tai klikkaa yhtä kentän alla näytettävistä tilin osoitteista. Luettelo sisältää ensisijaisen osoitteen ja Gmailin asetuksissa määritetyt **Lähetä viestejä nimellä** -aliasosoitteet.
4. Täytä **Vastaanottaja**, **Aihe** ja **Sisältö** sekä valinnaisesti **Kopio**, **Piilokopio** ja **Liitteet**.

## Lähettäjäosoite

Gmail lähettää vain osoitteesta, jonka tili omistaa: ensisijaisesta osoitteestaan tai vahvistetusta **Lähetä viestejä nimellä** -aliasosoitteesta. Kun **Lähettäjä**-kentässä on jokin muu osoite, solmu epäonnistuu selkeällä virheellä ennen lähettämistä sen sijaan, että Gmail lähettäisi hiljaisesti ensisijaisesta osoitteesta.

## Esimerkki

Vastaa sähköpostiin, jolla Gmail Trigger tunnisteella `supportGmail` käynnisti suorituksen:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Huomautukset

- Gmail hyväksyy viestit, jotka ovat enintään 35 Mt liitteineen.
- `message_id` ja `thread_id` ovat Gmailin tunnisteita lähetetylle sähköpostille myöhemmälle solmulle, joka merkitsee tai hakee sen.
- Liitteitä sisältävä suoritus ajetaan klusterin pääinstanssissa, jossa Drive-tiedostot sijaitsevat. Ilman liitteitä se voi ajaa millä tahansa instanssilla.
- Käytä [Sähköpostin lähetys](./send-email-node.md) -solmua muihin sähköpostipalveluihin.

## Aiheeseen liittyvät

- [Gmail Trigger](./gmail-trigger-node.md): käynnistä workflow uudesta Gmail-sähköpostista
- [Outlook-lähetys](./outlook-send-node.md): sama solmu Outlookille ja Microsoft 365:lle
- [Sähköpostin lähetys](./send-email-node.md): lähetä minkä tahansa SMTP-palvelimen kautta
- [Kolmannen osapuolen integraatiot](../reference/integrations.md#gmail-oauth2): Gmail-tunnistetietojen asennus
- [Tunnistetietojen jakaminen](../reference/credentials-sharing.md#gmail-mailbox-access): mitä Gmail-tunnistetietojen jakaminen sallii
