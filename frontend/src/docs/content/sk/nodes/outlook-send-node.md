# Outlook Send

Uzol **Outlook Send** odosiela e-mail zo schránky Outlook.com alebo Microsoft 365 (pracovnej či školskej) prostredníctvom Microsoft Graph. Má všetky polia uzla [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body a prílohy z Drive) a používa rovnaké prihlasovacie údaje `outlook` ako [Outlook Trigger](./outlook-trigger-node.md). Microsoft ruší prihlasovanie heslom cez SMTP, takže toto je spôsob odosielania zo schránky Microsoft. Odoslaný e-mail sa zobrazí v priečinku **Sent Items**.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Prihlasovacie údaje `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Voliteľné. Iná adresa, z ktorej sa má odosielať: alias účtu alebo zdieľaná schránka, z ktorej účet môže odosielať. Prázdne pole odošle ako prihlásený účet |
| `to` | expression | Príjemca/príjemcovia. Viacerých oddeľte čiarkou; meno v úvodzovkách, napríklad `"Doe, John" <john@example.com>`, sa počíta ako jedna adresa |
| `cc` | expression | Príjemca/príjemcovia v kópii (CC) |
| `bcc` | expression | Príjemca/príjemcovia v skrytej kópii (BCC). Skryté pred ostatnými príjemcami |
| `subject` | expression | Predmet e-mailu |
| `emailBody` | expression | Telo e-mailu. Telo s HTML značkami, ako sú `<p>`, `<div>`, `<table>` alebo `<br>`, sa odošle ako HTML, všetko ostatné ako text |
| `attachments` | expression | ID súborov z [Drive](./drive-node.md) oddelené čiarkou, ktoré sa majú priložiť. Priložiť možno len súbory vlastnené vlastníkom workflowu alebo zdieľané s jedným z jeho tímov |

Prázdne pole Subject alebo Body zostane prázdne. Každé textové pole prijíma výrazy `$` a každé z nich možno ponechať [Agentovi](./agent-node.md), keď je uzol pripojený ako nástroj.

## Sprievodca nastavením

1. Vytvorte prihlasovacie údaje `outlook` podľa opisu v časti [nastavenie Outlook Triggera](./outlook-trigger-node.md#setup-guide). Odosielanie vyžaduje delegované oprávnenie Microsoft Graph `Mail.Send` vedľa `Mail.ReadWrite`, `User.Read` a `offline_access`.
2. Presuňte **Outlook Send** na plátno a vyberte prihlasovacie údaje.
3. Ponechajte **From** prázdne, ak chcete odosielať ako účet, alebo zadajte inú adresu. Vlastné adresy účtu sa zobrazujú pod poľom.
4. Vyplňte **To**, **Subject** a **Body** a voliteľne **Cc**, **Bcc** a **Attachments**.

### Prihlasovacie údaje pripojené pred Outlook Send

Prihlasovacie údaje Outlook pripojené pred vznikom tohto uzla získali iba `Mail.ReadWrite`, čo odosielanie neumožňuje. Ich triggery ďalej fungujú. Ak s nimi chcete odosielať, pridajte `Mail.Send` do oprávnení API aplikácie, potom otvorte prihlasovacie údaje v **Credentials** a znova kliknite na **Connect**. Dovtedy uzol pod prihlasovacími údajmi zobrazuje pripomienku a beh pred odoslaním zlyhá.

### Exchange Server (on-premises)

Prihlasovacie údaje `outlook`, ktoré sa prihlasujú k vlastnému Exchange Serveru organizácie, odosielajú prostredníctvom Exchange Web Services a uchovávajú kópiu v Sent Items. Nevyžadujú oprávnenie `Mail.Send` ani opätovné pripojenie; pozri [prihlásenie k Exchange Serveru](../reference/integrations.md#exchange-server-on-premises).

## Adresa odosielateľa

O tom, kto môže odosielať z ktorej adresy, rozhoduje Exchange. Odosielanie z aliasu funguje, keď to organizácia povoľuje, a odosielanie zo zdieľanej schránky vyžaduje oprávnenie **Send As** na tejto schránke. Keď Microsoft adresu From odmietne, uzol zlyhá s uvedením dôvodu.

## Príklad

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

## Poznámky

- Veľké prílohy (3 MB a viac) sa nahrávajú po častiach, takže správa môže byť taká veľká, ako schránka povoľuje (predvolene 35 MB v Microsoft 365).
- Beh s prílohami prebieha na hlavnej inštancii clustera, kde sú uložené súbory Drive. Bez príloh môže bežať na ktorejkoľvek inštancii.
- Pre iných poskytovateľov pošty použite [Send Email](./send-email-node.md).

## Súvisiace

- [Outlook Trigger](./outlook-trigger-node.md): spustenie workflowu pri novom e-maile v Outlooku
- [Gmail Send](./gmail-send-node.md): rovnaký uzol pre Gmail
- [Send Email](./send-email-node.md): odosielanie cez ľubovoľný SMTP server
- [Integrácie tretích strán](../reference/integrations.md#outlook-mail-oauth2): nastavenie prihlasovacích údajov Outlook
- [Zdieľanie prihlasovacích údajov](../reference/credentials-sharing.md#outlook-mailbox-access): čo zdieľanie prihlasovacích údajov Outlook umožňuje
