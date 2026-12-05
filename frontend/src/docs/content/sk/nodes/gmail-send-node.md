# Gmail Send

Uzol **Gmail Send** odosiela e-mail z účtu Gmail alebo Google Workspace prostredníctvom Gmail API s rovnakými prihlasovacími údajmi `gmail` ako [Gmail Trigger](./gmail-trigger-node.md). Má všetky polia uzla [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body a prílohy z Drive) a nie je potrebné nastavovať App Password ani SMTP server. Odoslaný e-mail sa zobrazí v priečinku **Sent** daného účtu.

## Prehľad

| Vlastnosť | Hodnota |
|----------|-------|
| Vstupy | 1 |
| Výstupy | 1 |
| Výstup | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametre

| Parameter | Typ | Popis |
|-----------|------|-------------|
| `credentialId` | UUID | Prihlasovacie údaje `gmail` (Google OAuth) |
| `fromAddress` | expression | Voliteľné. Jedna z adries **Send mail as** účtu. Prázdne pole odošle ako účet s názvom, ktorý preň Gmail zobrazuje |
| `to` | expression | Príjemca/príjemcovia. Viacerých oddeľte čiarkou; meno v úvodzovkách, napríklad `"Doe, John" <john@example.com>`, sa počíta ako jedna adresa |
| `cc` | expression | Príjemca/príjemcovia v kópii (CC) |
| `bcc` | expression | Príjemca/príjemcovia v skrytej kópii (BCC). Skryté pred ostatnými príjemcami |
| `subject` | expression | Predmet e-mailu |
| `emailBody` | expression | Telo e-mailu. Telo s HTML značkami, ako sú `<p>`, `<div>`, `<table>` alebo `<br>`, sa odošle ako HTML s alternatívou v čistom texte |
| `attachments` | expression | ID súborov z [Drive](./drive-node.md) oddelené čiarkou, ktoré sa majú priložiť. Priložiť možno len súbory vlastnené vlastníkom workflowu alebo zdieľané s jedným z jeho tímov |

Prázdne pole Subject alebo Body zostane prázdne. Každé textové pole prijíma výrazy `$` a každé z nich možno ponechať [Agentovi](./agent-node.md), keď je uzol pripojený ako nástroj.

## Sprievodca nastavením

1. Vytvorte prihlasovacie údaje `gmail` podľa opisu v časti [nastavenie Gmail Triggera](./gmail-trigger-node.md#setup-guide). Rovnaké prihlasovacie údaje čítajú aj odosielajú poštu: `gmail.modify` pokrýva oboje, takže prihlasovacie údaje, ktoré už obsluhujú Gmail Trigger, môžu odosielať bez opätovného pripojenia.
2. Presuňte **Gmail Send** na plátno a vyberte prihlasovacie údaje.
3. Ponechajte **From** prázdne, ak chcete odosielať ako účet, alebo kliknite na jednu z adries účtu zobrazených pod poľom. Zoznam obsahuje primárnu adresu a aliasy **Send mail as** nastavené v nastaveniach Gmailu.
4. Vyplňte **To**, **Subject** a **Body** a voliteľne **Cc**, **Bcc** a **Attachments**.

## Adresa odosielateľa

Gmail odosiela iba z adresy, ktorú účet vlastní: z primárnej adresy alebo overeného aliasu **Send mail as**. Ak **From** uvádza inú adresu, uzol pred odoslaním zlyhá s jasnou chybou, namiesto toho, aby Gmail potichu odoslal správu z primárnej adresy.

## Príklad

Odpoveď na e-mail, ktorým Gmail Trigger s označením `supportGmail` spustil beh:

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

## Poznámky

- Gmail prijíma správy do 35 MB vrátane príloh.
- `message_id` a `thread_id` sú ID odoslaného e-mailu v Gmaile pre neskorší uzol, ktorý ho označí alebo vyhľadá.
- Beh s prílohami prebieha na hlavnej inštancii clustera, kde sú uložené súbory Drive. Bez príloh môže bežať na ktorejkoľvek inštancii.
- Pre iných poskytovateľov pošty použite [Send Email](./send-email-node.md).

## Súvisiace

- [Gmail Trigger](./gmail-trigger-node.md): spustenie workflowu pri novom e-maile v Gmaile
- [Outlook Send](./outlook-send-node.md): rovnaký uzol pre Outlook a Microsoft 365
- [Send Email](./send-email-node.md): odosielanie cez ľubovoľný SMTP server
- [Integrácie tretích strán](../reference/integrations.md#gmail-oauth2): nastavenie prihlasovacích údajov Gmail
- [Zdieľanie prihlasovacích údajov](../reference/credentials-sharing.md#gmail-mailbox-access): čo zdieľanie prihlasovacích údajov Gmail umožňuje
