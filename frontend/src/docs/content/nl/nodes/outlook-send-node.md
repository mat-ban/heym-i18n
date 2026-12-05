# Outlook verzenden

De node **Outlook Send** verzendt een e-mail vanaf een Outlook.com- of Microsoft 365-mailbox (werk of school) via Microsoft Graph. De node heeft elk veld van de node [E-mail verzenden](./send-email-node.md) (To, Cc, Bcc, Subject, Body en Drive-bijlagen) en gebruikt dezelfde `outlook`-referentie als de [Outlook Trigger](./outlook-trigger-node.md). Microsoft schrapt de wachtwoordaanmelding voor SMTP, dus dit is de manier om vanaf een Microsoft-mailbox te verzenden. De verzonden e-mail verschijnt in de **Sent Items** van de mailbox.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 1 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-referentie (Microsoft OAuth) |
| `fromAddress` | expression | Optioneel. Een ander adres om vanaf te verzenden: een alias van het account of een gedeelde mailbox waarvoor het account als afzender mag optreden. Leeg verzendt als het aangemelde account |
| `to` | expression | Ontvanger(s). Door komma's gescheiden voor meerdere; een naam tussen aanhalingstekens zoals `"Doe, John" <john@example.com>` telt als één ontvanger |
| `cc` | expression | Carbon-copy ontvanger(s) |
| `bcc` | expression | Blind carbon-copy ontvanger(s). Verborgen voor andere ontvangers |
| `subject` | expression | Onderwerp van de e-mail |
| `emailBody` | expression | E-mailbody. Een body met HTML-tags zoals `<p>`, `<div>`, `<table>` of `<br>` wordt als HTML verzonden, al het overige als tekst |
| `attachments` | expression | Door komma's gescheiden [Drive](./drive-node.md)-bestands-ID's om bij te voegen. Alleen bestanden die eigendom zijn van de workflow-eigenaar of gedeeld zijn met een van diens teams kunnen worden bijgevoegd |

Een leeg Subject of Body blijft leeg. Elk tekstveld accepteert `$`-expressies en elk veld kan aan een [Agent](./agent-node.md) worden overgelaten wanneer de node als tool is gekoppeld.

## Installatiehandleiding

1. Maak een `outlook`-referentie aan zoals beschreven in de [installatie van de Outlook Trigger](./outlook-trigger-node.md#setup-guide). Voor verzenden is naast `Mail.ReadWrite`, `User.Read` en `offline_access` de gedelegeerde Microsoft Graph-machtiging `Mail.Send` nodig.
2. Sleep **Outlook Send** naar het canvas en selecteer de referentie.
3. Laat **From** leeg om als het account te verzenden, of voer een ander adres in. De eigen adressen van het account worden onder het veld getoond.
4. Vul **To**, **Subject** en **Body** in, en optioneel **Cc**, **Bcc** en **Attachments**.

### Referenties die vóór Outlook Send zijn verbonden

Een Outlook-referentie die is verbonden voordat deze node bestond, kreeg alleen `Mail.ReadWrite`, waarmee niet kan worden verzonden. De triggers ervan blijven werken. Om ermee te verzenden, voegt u `Mail.Send` toe aan de API-machtigingen van de app, opent u daarna de referentie onder **Referenties** en klikt u opnieuw op **Verbinden**. Tot die tijd toont de node een herinnering onder de referentie en mislukt een uitvoering voordat er wordt verzonden.

### Exchange Server (on-premises)

Een `outlook`-referentie die aanmeldt bij een eigen Exchange Server van een organisatie verzendt via Exchange Web Services en bewaart een kopie in Sent Items. Er is geen `Mail.Send`-machtiging of opnieuw verbinden nodig; zie [Aanmelden bij Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Afzenderadres

Exchange bepaalt wie als welk adres mag verzenden. Verzenden vanaf een alias werkt wanneer de organisatie dit toestaat, en verzenden vanaf een gedeelde mailbox vereist de machtiging **Send As** op die mailbox. Wanneer Microsoft het From-adres weigert, mislukt de node met de reden van Microsoft.

## Voorbeeld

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

## Opmerkingen

- Grote bijlagen (3 MB en meer) worden in delen geüpload, zodat een bericht zo groot kan zijn als de mailbox toestaat (standaard 35 MB in Microsoft 365).
- Een uitvoering met bijlagen draait op de hoofdinstantie van een cluster, waar Drive-bestanden worden opgeslagen. Zonder bijlagen kan deze op elke instantie draaien.
- Gebruik [E-mail verzenden](./send-email-node.md) voor andere e-mailproviders.

## Gerelateerd

- [Outlook Trigger](./outlook-trigger-node.md): start een workflow bij nieuwe Outlook-e-mail
- [Gmail verzenden](./gmail-send-node.md): dezelfde node voor Gmail
- [E-mail verzenden](./send-email-node.md): verzend via elke SMTP-server
- [Third-Party Integrations](../reference/integrations.md#outlook-mail-oauth2): Outlook-referentie instellen
- [Referenties delen](../reference/credentials-sharing.md#outlook-mailbox-access): wat het delen van een Outlook-referentie toestaat
