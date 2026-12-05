# Gmail verzenden

De node **Gmail Send** verzendt een e-mail vanaf een Gmail- of Google Workspace-account via de Gmail API, met dezelfde `gmail`-referentie als de [Gmail Trigger](./gmail-trigger-node.md). De node heeft elk veld van de node [E-mail verzenden](./send-email-node.md) (To, Cc, Bcc, Subject, Body en Drive-bijlagen), en er is geen App Password of SMTP-server om in te stellen. De verzonden e-mail verschijnt in de map **Verzonden** van het account.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-referentie (Google OAuth) |
| `fromAddress` | expression | Optioneel. Een van de **Send mail as**-adressen van het account. Leeg verzendt als het account, met de naam die Gmail ervoor toont |
| `to` | expression | Ontvanger(s). Door komma's gescheiden voor meerdere; een naam tussen aanhalingstekens zoals `"Doe, John" <john@example.com>` telt als één ontvanger |
| `cc` | expression | Carbon-copy ontvanger(s) |
| `bcc` | expression | Blind carbon-copy ontvanger(s). Verborgen voor andere ontvangers |
| `subject` | expression | Onderwerp van de e-mail |
| `emailBody` | expression | E-mailbody. Een body met HTML-tags zoals `<p>`, `<div>`, `<table>` of `<br>` wordt verzonden als HTML met een platte-tekstalternatief |
| `attachments` | expression | Door komma's gescheiden [Drive](./drive-node.md)-bestands-ID's om bij te voegen. Alleen bestanden die eigendom zijn van de workflow-eigenaar of gedeeld zijn met een van diens teams kunnen worden bijgevoegd |

Een leeg Subject of Body blijft leeg. Elk tekstveld accepteert `$`-expressies en elk veld kan aan een [Agent](./agent-node.md) worden overgelaten wanneer de node als tool is gekoppeld.

## Installatiehandleiding

1. Maak een `gmail`-referentie aan zoals beschreven in de [installatie van de Gmail Trigger](./gmail-trigger-node.md#setup-guide). Dezelfde referentie leest en verzendt e-mail: `gmail.modify` dekt beide, dus een referentie die al een Gmail Trigger uitvoert, kan verzenden zonder opnieuw te verbinden.
2. Sleep **Gmail Send** naar het canvas en selecteer de referentie.
3. Laat **From** leeg om als het account te verzenden, of klik op een van de adressen van het account die eronder worden getoond. De lijst bevat het primaire adres en de **Send mail as**-aliassen die in de Gmail-instellingen zijn ingesteld.
4. Vul **To**, **Subject** en **Body** in, en optioneel **Cc**, **Bcc** en **Attachments**.

## Afzenderadres

Gmail verzendt alleen als een adres dat eigendom is van het account: het primaire adres of een geverifieerd **Send mail as**-alias. Wanneer **From** een ander adres noemt, mislukt de node met een duidelijke fout voordat er iets wordt verzonden, in plaats van dat Gmail stilzwijgend vanaf het primaire adres verzendt.

## Voorbeeld

Beantwoord een e-mail waarmee een Gmail Trigger met label `supportGmail` de uitvoering is gestart:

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

## Opmerkingen

- Gmail accepteert berichten tot 35 MB, inclusief bijlagen.
- `message_id` en `thread_id` zijn de Gmail-ID's van de verzonden e-mail, voor een latere node die er een label aan geeft of deze opzoekt.
- Een uitvoering met bijlagen draait op de hoofdinstantie van een cluster, waar Drive-bestanden worden opgeslagen. Zonder bijlagen kan deze op elke instantie draaien.
- Gebruik [E-mail verzenden](./send-email-node.md) voor andere e-mailproviders.

## Gerelateerd

- [Gmail Trigger](./gmail-trigger-node.md): start een workflow bij nieuwe Gmail-e-mail
- [Outlook verzenden](./outlook-send-node.md): dezelfde node voor Outlook en Microsoft 365
- [E-mail verzenden](./send-email-node.md): verzend via elke SMTP-server
- [Third-Party Integrations](../reference/integrations.md#gmail-oauth2): Gmail-referentie instellen
- [Referenties delen](../reference/credentials-sharing.md#gmail-mailbox-access): wat het delen van een Gmail-referentie toestaat
