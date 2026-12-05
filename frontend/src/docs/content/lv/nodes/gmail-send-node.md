# Gmail sūtīšana

**Gmail sūtīšana** mezgls nosūta e-pastu no Gmail vai Google Workspace konta, izmantojot Gmail API un tos pašus `gmail` akreditācijas datus kā [Gmail Trigger](./gmail-trigger-node.md). Tam ir visi [Sūtīt e-pastu](./send-email-node.md) mezgla lauki (Saņēmējs, Kopija, Slepenā kopija, Tēma, Saturs un Drive pielikumi), un nav jāiestata App Password vai SMTP serveris. Nosūtītais e-pasts parādās konta mapē **Nosūtītie**.

## Pārskats

| Īpašība | Vērtība |
|----------|-------|
| Ievades | 1 |
| Izvades | 1 |
| Izvade | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametri

| Parametrs | Tips | Apraksts |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` akreditācijas dati (Google OAuth) |
| `fromAddress` | expression | Neobligāts. Viena no konta adresēm sadaļā **Sūtīt pastu kā**. Tukšs lauks sūta kā konts ar Gmail norādīto nosaukumu |
| `to` | expression | Saņēmējs(-i). Vairākiem atdaliet ar komatu; vārds pēdiņās, piemēram, `"Doe, John" <john@example.com>`, tiek uzskatīts par vienu adresi |
| `cc` | expression | Kopijas saņēmējs(-i) |
| `bcc` | expression | Slepenās kopijas saņēmējs(-i). Paslēpts no citiem saņēmējiem |
| `subject` | expression | E-pasta tēma |
| `emailBody` | expression | E-pasta saturs. Saturs ar HTML marķējumu, piemēram, `<p>`, `<div>`, `<table>` vai `<br>`, tiek nosūtīts kā HTML ar vienkārša teksta alternatīvu |
| `attachments` | expression | Ar komatu atdalīti [Drive](./drive-node.md) failu ID, ko pievienot. Var pievienot tikai failus, kas pieder workflow īpašniekam vai ir kopīgoti ar kādu no viņa komandām |

Tukša Tēma vai Saturs paliek tukšs. Katrs teksta lauks pieņem `$` izteiksmes, un katru no tiem var atstāt [Agent mezglam](./agent-node.md) aizpildīšanai, kad mezgls ir pievienots kā rīks.

## Iestatīšanas pamācība

1. Izveidojiet `gmail` akreditācijas datus, kā aprakstīts [Gmail Trigger iestatīšanā](./gmail-trigger-node.md#setup-guide). Tie paši akreditācijas dati lasa un sūta e-pastus: `gmail.modify` ietver abus, tāpēc akreditācijas dati, kas jau darbina Gmail Trigger, var sūtīt bez atkārtotas savienošanas.
2. Velciet **Gmail sūtīšana** uz kanvas un atlasiet akreditācijas datus.
3. Atstājiet **Sūtītājs** tukšu, lai sūtītu kā konts, vai noklikšķiniet uz kādu no konta adresēm, kas parādās zem lauka. Saraksts ietver primāro adresi un **Sūtīt pastu kā** aizstājvārdus, kas iestatīti Gmail iestatījumos.
4. Aizpildiet **Saņēmējs**, **Tēma** un **Saturs**, un pēc izvēles **Kopija**, **Slepenā kopija** un **Pielikumi**.

## Sūtītāja adrese

Gmail sūta tikai no adreses, kas pieder kontam: savas primārās adreses vai apstiprināta **Sūtīt pastu kā** aizstājvārda. Ja **Sūtītājs** norāda jebkuru citu adresi, mezgls neizdodas ar skaidru kļūdu pirms sūtīšanas, nevis Gmail klusi sūta no primārās adreses.

## Piemērs

Atbildiet uz e-pastu, ar kuru Gmail Trigger ar apzīmējumu `supportGmail` sāka izpildi:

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

## Piezīmes

- Gmail pieņem ziņojumus līdz 35 MB, ieskaitot pielikumus.
- `message_id` un `thread_id` ir Gmail ID nosūtītajam e-pastam vēlākam mezglam, kas tam pievieno etiķeti vai to atrod.
- Izpilde ar pielikumiem darbojas klastra galvenajā instancē, kur atrodas Drive faili. Bez pielikumiem tā var darboties jebkurā instancē.
- Citiem e-pasta pakalpojumu sniedzējiem izmantojiet [Sūtīt e-pastu](./send-email-node.md).

## Saistītie

- [Gmail Trigger](./gmail-trigger-node.md): palaidiet workflow pēc jauna Gmail e-pasta
- [Outlook sūtīšana](./outlook-send-node.md): tas pats mezgls Outlook un Microsoft 365
- [Sūtīt e-pastu](./send-email-node.md): sūtiet caur jebkuru SMTP serveri
- [Trešo Pušu Integrācijas](../reference/integrations.md#gmail-oauth2): Gmail akreditācijas datu iestatīšana
- [Akreditācijas datu koplietošana](../reference/credentials-sharing.md#gmail-mailbox-access): ko pieļauj Gmail akreditācijas datu koplietošana
