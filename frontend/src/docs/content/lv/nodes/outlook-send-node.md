# Outlook sūtīšana

**Outlook sūtīšana** mezgls nosūta e-pastu no Outlook.com vai Microsoft 365 pastkastes (darba vai skolas) caur Microsoft Graph. Tam ir visi [Sūtīt e-pastu](./send-email-node.md) mezgla lauki (Saņēmējs, Kopija, Slepenā kopija, Tēma, Saturs un Drive pielikumi), un tas izmanto tos pašus `outlook` akreditācijas datus kā [Outlook Trigger](./outlook-trigger-node.md). Microsoft atsakās no SMTP pieteikšanās ar paroli, tāpēc šis ir veids, kā sūtīt no Microsoft pastkastes. Nosūtītais e-pasts parādās pastkastes mapē **Nosūtītie**.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 1 |
| Izvade | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` akreditācijas dati (Microsoft OAuth) |
| `fromAddress` | expression | Neobligāts. Cita sūtīšanas adrese: konta aizstājvārds vai koplietota pastkaste, kuras vārdā drīkst sūtīt. Tukšs lauks sūta kā pieteikušos kontu |
| `to` | expression | Saņēmējs(-i). Vairākiem atdaliet ar komatu; vārds pēdiņās, piemēram, `"Doe, John" <john@example.com>`, tiek uzskatīts par vienu adresi |
| `cc` | expression | Kopijas saņēmējs(-i) |
| `bcc` | expression | Slepenās kopijas saņēmējs(-i). Paslēpts no citiem saņēmējiem |
| `subject` | expression | E-pasta tēma |
| `emailBody` | expression | E-pasta saturs. Saturs ar HTML marķējumu, piemēram, `<p>`, `<div>`, `<table>` vai `<br>`, tiek nosūtīts kā HTML, viss pārējais kā teksts |
| `attachments` | expression | Ar komatu atdalīti [Drive](./drive-node.md) failu ID, ko pievienot. Var pievienot tikai failus, kas pieder workflow īpašniekam vai ir kopīgoti ar kādu no viņa komandām |

Tukša Tēma vai Saturs paliek tukšs. Katrs teksta lauks pieņem `$` izteiksmes, un katru no tiem var atstāt [Agent mezglam](./agent-node.md) aizpildīšanai, kad mezgls ir pievienots kā rīks.

## Iestatīšanas pamācība

1. Izveidojiet `outlook` akreditācijas datus, kā aprakstīts [Outlook Trigger iestatīšanā](./outlook-trigger-node.md#setup-guide). Sūtīšanai nepieciešama Microsoft Graph deleģētā atļauja `Mail.Send` papildus `Mail.ReadWrite`, `User.Read` un `offline_access`.
2. Velciet **Outlook sūtīšana** uz kanvas un atlasiet akreditācijas datus.
3. Atstājiet **Sūtītājs** tukšu, lai sūtītu kā konts, vai ievadiet citu adresi. Konta paša adreses tiek parādītas zem lauka.
4. Aizpildiet **Saņēmējs**, **Tēma** un **Saturs**, un pēc izvēles **Kopija**, **Slepenā kopija** un **Pielikumi**.

### Akreditācijas dati, kas savienoti pirms Outlook sūtīšanas

Outlook akreditācijas datiem, kas savienoti pirms šī mezgla pastāvēšanas, tika piešķirta tikai `Mail.ReadWrite`, ar ko nevar sūtīt. To triggeri joprojām darbojas. Lai ar tiem sūtītu, pievienojiet `Mail.Send` lietojumprogrammas API atļaujām, pēc tam atveriet akreditācijas datus sadaļā **Akreditācijas dati** un vēlreiz noklikšķiniet uz **Savienot**. Tikmēr mezgls rāda atgādinājumu zem akreditācijas datiem un izpilde neizdodas pirms sūtīšanas.

### Exchange Server (on-premises)

`outlook` akreditācijas dati, kas piesakās organizācijas pašas Exchange Server, sūta caur Exchange Web Services un saglabā kopiju mapē Nosūtītie. `Mail.Send` atļauja un atkārtota savienošana nav nepieciešama; skatiet [Exchange Server pieteikšanos](../reference/integrations.md#exchange-server-on-premises).

## Sūtītāja adrese

Exchange izlemj, kas drīkst sūtīt no kuras adreses. Sūtīšana no aizstājvārda darbojas, ja organizācija to atļauj, un sūtīšana no koplietotas pastkastes prasa atļauju **Sūtīt kā** šai pastkastei. Ja Microsoft atsakās no Sūtītāja adreses, mezgls neizdodas ar Microsoft norādīto iemeslu.

## Piemērs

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

## Piezīmes

- Lieli pielikumi (3 MB un lielāki) tiek augšupielādēti pa daļām, tāpēc ziņojums var būt tik liels, cik atļauj pastkaste (Microsoft 365 pēc noklusējuma 35 MB).
- Izpilde ar pielikumiem darbojas klastra galvenajā instancē, kur atrodas Drive faili. Bez pielikumiem tā var darboties jebkurā instancē.
- Citiem e-pasta pakalpojumu sniedzējiem izmantojiet [Sūtīt e-pastu](./send-email-node.md).

## Saistītie

- [Outlook Trigger](./outlook-trigger-node.md): palaidiet workflow pēc jauna Outlook e-pasta
- [Gmail sūtīšana](./gmail-send-node.md): tas pats mezgls Gmail
- [Sūtīt e-pastu](./send-email-node.md): sūtiet caur jebkuru SMTP serveri
- [Trešo Pušu Integrācijas](../reference/integrations.md#outlook-mail-oauth2): Outlook akreditācijas datu iestatīšana
- [Akreditācijas datu koplietošana](../reference/credentials-sharing.md#outlook-mailbox-access): ko pieļauj Outlook akreditācijas datu koplietošana
