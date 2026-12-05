# Gmail Send

Vozlišče **Gmail Send** pošlje e-pošto z računa Gmail ali Google Workspace prek Gmail API in z isto poverilnico `gmail` kot [Gmail Trigger](./gmail-trigger-node.md). Ima vsa polja vozlišča [Pošlji e-pošto](./send-email-node.md) (To, Cc, Bcc, Subject, Body in priponke Drive), pri čemer ni treba nastaviti App Password ali strežnika SMTP. Poslana e-pošta se prikaže v pošti **Sent** računa.

## Pregled

| Lastnost | Vrednost |
|----------|-------|
| Vhodi | 1 |
| Izhodi | 1 |
| Izhod | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametri

| Parameter | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Poverilnica `gmail` (Google OAuth) |
| `fromAddress` | izraz | Neobvezno. Eden od naslovov **Send mail as** računa. Prazno pošlje kot račun, z imenom, ki ga Gmail prikaže zanj |
| `to` | izraz | Prejemnik(i). Za več prejemnikov ločite z vejico; ime v narekovajih, kot `"Doe, John" <john@example.com>`, šteje kot en |
| `cc` | izraz | Prejemnik(i) v kopiji |
| `bcc` | izraz | Prejemnik(i) v slepi kopiji. Skriti pred drugimi prejemniki |
| `subject` | izraz | Zadeva e-pošte |
| `emailBody` | izraz | Telo e-pošte. Telo s HTML oznakami, kot so `<p>`, `<div>`, `<table>` ali `<br>`, se pošlje kot HTML z navadno besedilno različico |
| `attachments` | izraz | Z vejico ločeni ID-ji datotek [Drive](./drive-node.md) za prilogo. Priložite lahko le datoteke v lasti lastnika workflowa ali deljene z eno od njegovih ekip |

Prazna Subject ali Body ostaneta prazna. Vsako besedilno polje sprejema izraze `$`, vsako pa lahko prepustite [Vozlišču Agenta](./agent-node.md), ko je vozlišče priloženo kot orodje.

## Navodila za nastavitev

1. Ustvarite poverilnico `gmail`, kot je opisano v [nastavitvi Gmail Triggerja](./gmail-trigger-node.md#setup-guide). Ista poverilnica bere in pošilja pošto: `gmail.modify` pokriva oboje, zato lahko poverilnica, ki že izvaja Gmail Trigger, pošilja brez ponovnega povezovanja.
2. Povlecite **Gmail Send** na platno in izberite poverilnico.
3. Pustite **From** prazno za pošiljanje kot račun ali kliknite enega od naslovov računa, prikazanih pod njim. Seznam vsebuje primarni naslov in vzdevke **Send mail as**, nastavljene v nastavitvah Gmaila.
4. Izpolnite **To**, **Subject** in **Body** ter neobvezno **Cc**, **Bcc** in **Attachments**.

## Naslov pošiljatelja

Gmail pošilja le kot naslov, ki ga račun ima: svoj primarni naslov ali potrjen vzdevek **Send mail as**. Ko **From** navaja kateri koli drug naslov, vozlišče odpove z jasno napako, preden se kar koli pošlje, namesto da bi Gmail tiho poslal s primarnega naslova.

## Primer

Odgovorite na e-pošto, s katero je Gmail Trigger z oznako `supportGmail` zagnal izvajanje:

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

## Opombe

- Gmail sprejema sporočila do 35 MB, vključno s priponkami.
- `message_id` in `thread_id` sta Gmailova ID-ja poslane e-pošte, za poznejše vozlišče, ki jo označi ali poišče.
- Izvajanje s priponkami se izvede na glavni instanci clusterja, kjer so shranjene datoteke Drive. Brez priponk se lahko izvede na kateri koli instanci.
- Uporabite [Pošlji e-pošto](./send-email-node.md) za druge ponudnike pošte.

## Sorodno

- [Gmail Trigger](./gmail-trigger-node.md): zagon workflowa ob novi e-pošti Gmail
- [Outlook Send](./outlook-send-node.md): isto vozlišče za Outlook in Microsoft 365
- [Pošlji e-pošto](./send-email-node.md): pošiljanje prek katerega koli strežnika SMTP
- [Integracije Tretjih Oseb](../reference/integrations.md#gmail-oauth2): nastavitev poverilnice Gmail
- [Deljenje Poverilnic](../reference/credentials-sharing.md#gmail-mailbox-access): kaj omogoča deljenje poverilnice Gmail
