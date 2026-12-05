# Gmail Send

Čvor **Gmail Send** šalje e-poštu s računa Gmail ili Google Workspace putem Gmail API-ja, s istom vjerodajnicom `gmail` kao [Gmail Trigger](./gmail-trigger-node.md). Ima svako polje čvora [Slanje e-pošte](./send-email-node.md) (To, Cc, Bcc, Subject, Body i Drive privitke), a nije potrebno postavljati App Password ni SMTP poslužitelj. Poslana e-pošta pojavljuje se u **Sent** pošti računa.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 1 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Vjerodajnica `gmail` (Google OAuth) |
| `fromAddress` | expression | Neobavezno. Jedna od adresa **Send mail as** računa. Prazno šalje kao račun, s imenom koje Gmail prikazuje za njega |
| `to` | expression | Primatelj(i). Za više primatelja odvojite zarezom; ime pod navodnicima kao `"Doe, John" <john@example.com>` računa se kao jedan |
| `cc` | expression | Primatelj(i) u kopiji |
| `bcc` | expression | Primatelj(i) u skrivenoj kopiji. Skriveni od ostalih primatelja |
| `subject` | expression | Naslov e-pošte |
| `emailBody` | expression | Tijelo e-pošte. Tijelo s HTML oznakama kao što su `<p>`, `<div>`, `<table>` ili `<br>` šalje se kao HTML s plain-text alternativom |
| `attachments` | expression | ID-ovi [Drive](./drive-node.md) datoteka odvojeni zarezom za privitak. Mogu se priložiti samo datoteke u vlasništvu vlasnika workflowa ili one podijeljene s jednim od njegovih timova |

Prazan Subject ili Body ostaje prazan. Svako tekstualno polje prihvaća `$` izraze, a svako se može prepustiti [Agent čvoru](./agent-node.md) kada je čvor priložen kao alat.

## Vodič za postavljanje

1. Izradite vjerodajnicu `gmail` kako je opisano u [postavljanju Gmail Triggera](./gmail-trigger-node.md#setup-guide). Ista vjerodajnica čita i šalje poštu: `gmail.modify` pokriva oboje, pa vjerodajnica koja već pokreće Gmail Trigger može slati bez ponovnog povezivanja.
2. Povucite **Gmail Send** na platno i odaberite vjerodajnicu.
3. Ostavite **From** prazno za slanje kao račun ili kliknite jednu od adresa računa prikazanih ispod njega. Popis sadrži primarnu adresu i **Send mail as** aliase postavljene u Gmail postavkama.
4. Ispunite **To**, **Subject** i **Body**, te neobavezno **Cc**, **Bcc** i **Attachments**.

## Adresa pošiljatelja

Gmail šalje samo kao adresa koju račun posjeduje: njegova primarna adresa ili potvrđeni **Send mail as** alias. Kada **From** navodi bilo koju drugu adresu, čvor pada s jasnom greškom prije nego što se išta pošalje, umjesto da Gmail tiho pošalje s primarne adrese.

## Primjer

Odgovorite na e-poštu s kojom je Gmail Trigger s oznakom `supportGmail` pokrenuo izvršavanje:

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

## Napomene

- Gmail prihvaća poruke do 35 MB, uključujući privitke.
- `message_id` i `thread_id` su Gmailovi ID-ovi poslane e-pošte, za kasniji čvor koji je označava ili pretražuje.
- Izvršavanje s privitcima izvodi se na glavnoj instanci clustera, gdje se pohranjuju Drive datoteke. Bez privitaka može se izvesti na bilo kojoj instanci.
- Koristite [Slanje e-pošte](./send-email-node.md) za druge pružatelje pošte.

## Povezano

- [Gmail Trigger](./gmail-trigger-node.md): pokretanje workflowa na novu Gmail e-poštu
- [Outlook Send](./outlook-send-node.md): isti čvor za Outlook i Microsoft 365
- [Slanje e-pošte](./send-email-node.md): slanje putem bilo kojeg SMTP poslužitelja
- [Integracije s Trećim Stranama](../reference/integrations.md#gmail-oauth2): postavljanje Gmail vjerodajnice
- [Dijeljenje Vjerodajnica](../reference/credentials-sharing.md#gmail-mailbox-access): što omogućuje dijeljenje Gmail vjerodajnice
