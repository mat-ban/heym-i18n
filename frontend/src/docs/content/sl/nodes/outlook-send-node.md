# Outlook Send

Vozlišče **Outlook Send** pošlje e-pošto s poštnega predala Outlook.com ali Microsoft 365 (poslovnega ali šolskega) prek Microsoft Graph. Ima vsa polja vozlišča [Pošlji e-pošto](./send-email-node.md) (To, Cc, Bcc, Subject, Body in priponke Drive) in uporablja isto poverilnico `outlook` kot [Outlook Trigger](./outlook-trigger-node.md). Microsoft ukinja prijavo z geslom za SMTP, zato je to način pošiljanja s predala Microsoft. Poslana e-pošta se prikaže v **Sent Items** predala.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poverilnica `outlook` (Microsoft OAuth) |
| `fromAddress` | izraz | Neobvezno. Drug naslov za pošiljanje: vzdevek računa ali skupni predal, s katerega sme pošiljati. Prazno pošlje kot prijavljeni račun |
| `to` | izraz | Prejemnik(i). Za več prejemnikov ločite z vejico; ime v narekovajih, kot `"Doe, John" <john@example.com>`, šteje kot en |
| `cc` | izraz | Prejemnik(i) v kopiji |
| `bcc` | izraz | Prejemnik(i) v slepi kopiji. Skriti pred drugimi prejemniki |
| `subject` | izraz | Zadeva e-pošte |
| `emailBody` | izraz | Telo e-pošte. Telo s HTML oznakami, kot so `<p>`, `<div>`, `<table>` ali `<br>`, se pošlje kot HTML, vse drugo kot besedilo |
| `attachments` | izraz | Z vejico ločeni ID-ji datotek [Drive](./drive-node.md) za prilogo. Priložite lahko le datoteke v lasti lastnika workflowa ali deljene z eno od njegovih ekip |

Prazna Subject ali Body ostaneta prazna. Vsako besedilno polje sprejema izraze `$`, vsako pa lahko prepustite [Vozlišču Agenta](./agent-node.md), ko je vozlišče priloženo kot orodje.

## Navodila za nastavitev

1. Ustvarite poverilnico `outlook`, kot je opisano v [nastavitvi Outlook Triggerja](./outlook-trigger-node.md#setup-guide). Za pošiljanje je poleg `Mail.ReadWrite`, `User.Read` in `offline_access` potrebno delegirano dovoljenje Microsoft Graph `Mail.Send`.
2. Povlecite **Outlook Send** na platno in izberite poverilnico.
3. Pustite **From** prazno za pošiljanje kot račun ali vnesite drug naslov. Lastni naslovi računa so prikazani pod poljem.
4. Izpolnite **To**, **Subject** in **Body** ter neobvezno **Cc**, **Bcc** in **Attachments**.

### Poverilnice, povezane pred vozliščem Outlook Send

Poverilnica Outlook, povezana pred obstojem tega vozlišča, je prejela samo `Mail.ReadWrite`, kar ne more pošiljati. Njeni triggerji delujejo naprej. Za pošiljanje z njo dodajte `Mail.Send` med API dovoljenja aplikacije, nato odprite poverilnico v **Credentials** in znova kliknite **Connect**. Do takrat vozlišče prikazuje opomnik pod poverilnico in izvajanje odpove pred pošiljanjem.

### Exchange Server (on-premises)

Poverilnica `outlook`, ki se prijavi v lastni Exchange Server organizacije, pošilja prek Exchange Web Services in ohrani kopijo v Sent Items. Dovoljenje `Mail.Send` ali ponovno povezovanje ni potrebno; glejte [prijavo v Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Naslov pošiljatelja

Exchange odloči, kdo sme pošiljati kot kateri naslov. Pošiljanje z vzdevka deluje, ko to organizacija dovoli, pošiljanje iz skupnega predala pa zahteva dovoljenje **Send As** na tem predalu. Ko Microsoft zavrne naslov From, vozlišče odpove z Microsoftovim razlogom.

## Primer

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

## Opombe

- Velike priponke (3 MB in več) se naložijo v delih, zato je sporočilo lahko veliko, kolikor predal dovoli (privzeto 35 MB v Microsoft 365).
- Izvajanje s priponkami se izvede na glavni instanci clusterja, kjer so shranjene datoteke Drive. Brez priponk se lahko izvede na kateri koli instanci.
- Uporabite [Pošlji e-pošto](./send-email-node.md) za druge ponudnike pošte.

## Sorodno

- [Outlook Trigger](./outlook-trigger-node.md): zagon workflowa ob novi e-pošti Outlook
- [Gmail Send](./gmail-send-node.md): isto vozlišče za Gmail
- [Pošlji e-pošto](./send-email-node.md): pošiljanje prek katerega koli strežnika SMTP
- [Integracije Tretjih Oseb](../reference/integrations.md#outlook-mail-oauth2): nastavitev poverilnice Outlook
- [Deljenje Poverilnic](../reference/credentials-sharing.md#outlook-mailbox-access): kaj omogoča deljenje poverilnice Outlook
