# Gmaili saatmine

Sõlm **Gmaili saatmine** saadab e-kirja Gmaili või Google Workspace'i kontolt Gmail API kaudu, kasutades samu `gmail` mandaate kui [Gmail Trigger](./gmail-trigger-node.md). Sellel on kõik sõlme [E-kirja saatmine](./send-email-node.md) väljad (Adressaat, Koopia, Pimekoopia, Teema, Sisu ja Drive'i manused) ning App Password'i ega SMTP serverit ei ole vaja seadistada. Saadetud e-kiri kuvatakse konto **Saadetud** kaustas.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 1 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` mandaat (Google OAuth) |
| `fromAddress` | expression | Valikuline. Üks konto **Saada kiri nimega** aadressidest. Tühi väli saadab kontona Gmaili näidatud nimega |
| `to` | expression | Adressaat (adressaadid). Mitme puhul eraldage komadega; jutumärkides nimi, näiteks `"Doe, John" <john@example.com>`, loetakse üheks |
| `cc` | expression | Koopia adressaat (adressaadid) |
| `bcc` | expression | Pimekoopia adressaat (adressaadid). Peidetud teistele adressaatidele |
| `subject` | expression | E-kirja teema |
| `emailBody` | expression | E-kirja sisu. HTML-märgistega sisu, näiteks `<p>`, `<div>`, `<table>` või `<br>`, saadetakse HTML-ina koos lihtteksti alternatiiviga |
| `attachments` | expression | Komadega eraldatud manustatavad [Drive](./drive-node.md) faili ID-d. Manustada saab ainult faile, mis kuuluvad workflow omanikule või on jagatud ühega tema tiimidest |

Tühi Teema või Sisu jääb tühjaks. Iga tekstiväli aktsepteerib `$` avaldisi ja igaühe võib jätta [Agent Node'i](./agent-node.md) täita, kui sõlm on tööriistana ühendatud.

## Seadistamise juhend

1. Looge `gmail` mandaat, nagu on kirjeldatud [Gmail Triggeri seadistamises](./gmail-trigger-node.md#setup-guide). Sama mandaat loeb ja saadab e-kirju: `gmail.modify` katab mõlemad, seega Gmail Triggerit juba käitav mandaat saab saata ilma uuesti ühendamata.
2. Lohistage **Gmaili saatmine** lõuendile ja valige mandaat.
3. Jätke **Saatja** tühjaks, et saata kontona, või klõpsake ühel välja all kuvataval konto aadressil. Loend sisaldab peamist aadressi ja Gmaili seadetes määratud **Saada kiri nimega** aliaseid.
4. Täitke **Adressaat**, **Teema** ja **Sisu** ning valikuliselt **Koopia**, **Pimekoopia** ja **Manused**.

## Saatja aadress

Gmail saadab ainult aadressilt, mille konto omab: oma peamiselt aadressilt või kinnitatud **Saada kiri nimega** aliaselt. Kui **Saatja** määrab mis tahes muu aadressi, nurjub sõlm selge veaga enne saatmist, selle asemel et Gmail saadaks vaikselt peamiselt aadressilt.

## Näide

Vastake e-kirjale, millega Gmail Trigger sildiga `supportGmail` käivituse algatas:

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

## Märkused

- Gmail võtab vastu kuni 35 MB suuruseid sõnumeid, manused kaasa arvatud.
- `message_id` ja `thread_id` on Gmaili ID-d saadetud e-kirjale hilisemale sõlmele, mis sellele sildi lisab või selle üles otsib.
- Manustega käivitus töötab klastri peainstantsil, kus Drive'i failid asuvad. Ilma manusteta saab see töötada mis tahes instantsil.
- Muude e-posti pakkujate jaoks kasutage [E-kirja saatmine](./send-email-node.md).

## Seotud

- [Gmail Trigger](./gmail-trigger-node.md): käivitage workflow uue Gmaili e-kirja puhul
- [Outlooki saatmine](./outlook-send-node.md): sama sõlm Outlooki ja Microsoft 365 jaoks
- [E-kirja saatmine](./send-email-node.md): saatke mis tahes SMTP serveri kaudu
- [Kolmandate osapoolte integratsioonid](../reference/integrations.md#gmail-oauth2): Gmaili mandaadi seadistamine
- [Mandaatide jagamine](../reference/credentials-sharing.md#gmail-mailbox-access): mida Gmaili mandaadi jagamine lubab
