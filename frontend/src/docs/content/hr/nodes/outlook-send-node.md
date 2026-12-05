# Outlook Send

Čvor **Outlook Send** šalje e-poštu s poštanskog sandučića Outlook.com ili Microsoft 365 (poslovnog ili školskog) putem Microsoft Grapha. Ima svako polje čvora [Slanje e-pošte](./send-email-node.md) (To, Cc, Bcc, Subject, Body i Drive privitke) i koristi istu vjerodajnicu `outlook` kao [Outlook Trigger](./outlook-trigger-node.md). Microsoft ukida prijavu lozinkom za SMTP, pa je ovo način slanja s Microsoftova poštanskog sandučića. Poslana e-pošta pojavljuje se u **Sent Items** poštanskog sandučića.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 1 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Vjerodajnica `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Neobavezno. Druga adresa za slanje: alias računa ili zajednički poštanski sandučić s kojeg smije slati. Prazno šalje kao prijavljeni račun |
| `to` | expression | Primatelj(i). Za više primatelja odvojite zarezom; ime pod navodnicima kao `"Doe, John" <john@example.com>` računa se kao jedan |
| `cc` | expression | Primatelj(i) u kopiji |
| `bcc` | expression | Primatelj(i) u skrivenoj kopiji. Skriveni od ostalih primatelja |
| `subject` | expression | Naslov e-pošte |
| `emailBody` | expression | Tijelo e-pošte. Tijelo s HTML oznakama kao što su `<p>`, `<div>`, `<table>` ili `<br>` šalje se kao HTML, sve ostalo kao tekst |
| `attachments` | expression | ID-ovi [Drive](./drive-node.md) datoteka odvojeni zarezom za privitak. Mogu se priložiti samo datoteke u vlasništvu vlasnika workflowa ili one podijeljene s jednim od njegovih timova |

Prazan Subject ili Body ostaje prazan. Svako tekstualno polje prihvaća `$` izraze, a svako se može prepustiti [Agent čvoru](./agent-node.md) kada je čvor priložen kao alat.

## Vodič za postavljanje

1. Izradite vjerodajnicu `outlook` kako je opisano u [postavljanju Outlook Triggera](./outlook-trigger-node.md#setup-guide). Za slanje je uz `Mail.ReadWrite`, `User.Read` i `offline_access` potrebna delegirana dozvola Microsoft Grapha `Mail.Send`.
2. Povucite **Outlook Send** na platno i odaberite vjerodajnicu.
3. Ostavite **From** prazno za slanje kao račun ili unesite drugu adresu. Vlastite adrese računa prikazuju se ispod polja.
4. Ispunite **To**, **Subject** i **Body**, te neobavezno **Cc**, **Bcc** i **Attachments**.

### Vjerodajnice povezane prije čvora Outlook Send

Outlook vjerodajnica povezana prije nego što je ovaj čvor postojao dobila je samo `Mail.ReadWrite`, što ne može slati. Njezini triggeri nastavljaju raditi. Za slanje s njom dodajte `Mail.Send` u API dozvole aplikacije, zatim otvorite vjerodajnicu u **Credentials** i ponovno kliknite **Connect**. Do tada čvor prikazuje podsjetnik ispod vjerodajnice i izvršavanje pada prije slanja.

### Exchange Server (on-premises)

Vjerodajnica `outlook` koja se prijavljuje na vlastiti Exchange Server organizacije šalje putem Exchange Web Services i čuva kopiju u Sent Items. Nije potrebna dozvola `Mail.Send` ni ponovno povezivanje; pogledajte [prijavu na Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Adresa pošiljatelja

Exchange odlučuje tko smije slati kao koja adresa. Slanje s aliasa radi kada to organizacija dopušta, a slanje sa zajedničkog poštanskog sandučića zahtijeva dozvolu **Send As** na tom poštanskom sandučiću. Kada Microsoft odbije adresu From, čvor pada s Microsoftovim razlogom.

## Primjer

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

## Napomene

- Veliki privitci (3 MB i više) učitavaju se u dijelovima, pa poruka može biti velika koliko poštanski sandučić dopušta (35 MB prema zadanim postavkama u Microsoft 365).
- Izvršavanje s privitcima izvodi se na glavnoj instanci clustera, gdje se pohranjuju Drive datoteke. Bez privitaka može se izvesti na bilo kojoj instanci.
- Koristite [Slanje e-pošte](./send-email-node.md) za druge pružatelje pošte.

## Povezano

- [Outlook Trigger](./outlook-trigger-node.md): pokretanje workflowa na novu Outlook e-poštu
- [Gmail Send](./gmail-send-node.md): isti čvor za Gmail
- [Slanje e-pošte](./send-email-node.md): slanje putem bilo kojeg SMTP poslužitelja
- [Integracije s Trećim Stranama](../reference/integrations.md#outlook-mail-oauth2): postavljanje Outlook vjerodajnice
- [Dijeljenje Vjerodajnica](../reference/credentials-sharing.md#outlook-mailbox-access): što omogućuje dijeljenje Outlook vjerodajnice
