# Outlooki saatmine

Sõlm **Outlooki saatmine** saadab e-kirja Outlook.com-i või Microsoft 365 postkastist (töö või kool) Microsoft Graphi kaudu. Sellel on kõik sõlme [E-kirja saatmine](./send-email-node.md) väljad (Adressaat, Koopia, Pimekoopia, Teema, Sisu ja Drive'i manused) ja see kasutab samu `outlook` mandaate kui [Outlook Trigger](./outlook-trigger-node.md). Microsoft loobub SMTP parooliga sisselogimisest, seega on see viis Microsofti postkastist saatmiseks. Saadetud e-kiri kuvatakse postkasti **Saadetud** kaustas.

## Ülevaade

| Omadus | Väärtus |
|----------|-------|
| Sisendid | 1 |
| Väljundid | 1 |
| Väljund | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parameetrid

| Parameeter | Tüüp | Kirjeldus |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` mandaat (Microsoft OAuth) |
| `fromAddress` | expression | Valikuline. Teine saatmisaadress: konto alias või jagatud postkast, mille nimel see saata tohib. Tühi väli saadab sisselogitud kontona |
| `to` | expression | Adressaat (adressaadid). Mitme puhul eraldage komadega; jutumärkides nimi, näiteks `"Doe, John" <john@example.com>`, loetakse üheks |
| `cc` | expression | Koopia adressaat (adressaadid) |
| `bcc` | expression | Pimekoopia adressaat (adressaadid). Peidetud teistele adressaatidele |
| `subject` | expression | E-kirja teema |
| `emailBody` | expression | E-kirja sisu. HTML-märgistega sisu, näiteks `<p>`, `<div>`, `<table>` või `<br>`, saadetakse HTML-ina, kõik muu tekstina |
| `attachments` | expression | Komadega eraldatud manustatavad [Drive](./drive-node.md) faili ID-d. Manustada saab ainult faile, mis kuuluvad workflow omanikule või on jagatud ühega tema tiimidest |

Tühi Teema või Sisu jääb tühjaks. Iga tekstiväli aktsepteerib `$` avaldisi ja igaühe võib jätta [Agent Node'i](./agent-node.md) täita, kui sõlm on tööriistana ühendatud.

## Seadistamise juhend

1. Looge `outlook` mandaat, nagu on kirjeldatud [Outlook Triggeri seadistamises](./outlook-trigger-node.md#setup-guide). Saatmine nõuab Microsoft Graphi delegeeritud õigust `Mail.Send` lisaks õigustele `Mail.ReadWrite`, `User.Read` ja `offline_access`.
2. Lohistage **Outlooki saatmine** lõuendile ja valige mandaat.
3. Jätke **Saatja** tühjaks, et saata kontona, või sisestage teine aadress. Konto enda aadressid kuvatakse välja all.
4. Täitke **Adressaat**, **Teema** ja **Sisu** ning valikuliselt **Koopia**, **Pimekoopia** ja **Manused**.

### Enne Outlooki saatmist ühendatud mandaadid

Enne selle sõlme olemasolu ühendatud Outlooki mandaatidele anti ainult `Mail.ReadWrite`, millega ei saa saata. Nende triggerid töötavad edasi. Nendega saatmiseks lisage rakenduse API õigustele `Mail.Send`, seejärel avage mandaat jaotises **Mandaadid** ja klõpsake uuesti **Ühenda**. Seni kuvab sõlm mandaadi all meeldetuletust ja käivitus nurjub enne saatmist.

### Exchange Server (on-premises)

Organisatsiooni oma Exchange Serverisse sisse logiv `outlook` mandaat saadab Exchange Web Servicesi kaudu ja säilitab koopia kaustas Saadetud. `Mail.Send` õigust ega uuesti ühendamist pole vaja; vt [Exchange Serveri sisselogimine](../reference/integrations.md#exchange-server-on-premises).

## Saatja aadress

Exchange otsustab, kes tohib milliselt aadressilt saata. Aliaselt saatmine toimib, kui organisatsioon seda lubab, ja jagatud postkastist saatmine nõuab sellel postkastil õigust **Saada nimel**. Kui Microsoft keeldub Saatja aadressist, nurjub sõlm Microsofti esitatud põhjusega.

## Näide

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

## Märkused

- Suured manused (3 MB ja rohkem) laaditakse üles osadena, seega võib sõnum olla nii suur, kui postkast lubab (Microsoft 365-s vaikimisi 35 MB).
- Manustega käivitus töötab klastri peainstantsil, kus Drive'i failid asuvad. Ilma manusteta saab see töötada mis tahes instantsil.
- Muude e-posti pakkujate jaoks kasutage [E-kirja saatmine](./send-email-node.md).

## Seotud

- [Outlook Trigger](./outlook-trigger-node.md): käivitage workflow uue Outlooki e-kirja puhul
- [Gmaili saatmine](./gmail-send-node.md): sama sõlm Gmaili jaoks
- [E-kirja saatmine](./send-email-node.md): saatke mis tahes SMTP serveri kaudu
- [Kolmandate osapoolte integratsioonid](../reference/integrations.md#outlook-mail-oauth2): Outlooki mandaadi seadistamine
- [Mandaatide jagamine](../reference/credentials-sharing.md#outlook-mailbox-access): mida Outlooki mandaadi jagamine lubab
