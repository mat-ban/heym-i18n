# Gmail Trigger

De node **Gmail Trigger** bewaakt een Gmail- of Google Workspace-mailbox via de Gmail API en start een workflow één keer voor elke nieuwe e-mail. De node doet alles wat de [IMAP Trigger](./imap-trigger-node.md) doet, met dezelfde `email`-uitvoer, en voegt toe wat alleen Gmail heeft: de inbox-tabs (Primary, Promotions en de rest), labels, aliassen en een actie die Heym na de start van de uitvoering op de e-mail uitvoert, zoals deze als gelezen markeren.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 0 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-referentie (Google OAuth) |
| `pollIntervalMinutes` | Integer | Hoe vaak Heym de mailbox controleert. Minimum en standaard `1` |
| `gmailMailbox` | String | Welke e-mail een uitvoering start. Zie [Mailboxen](#mailboxes). Standaard `inbox` |
| `gmailLabelId` | String | Gmail-label-ID wanneer `gmailMailbox` gelijk is aan `label`. `gmailLabelName` behoudt de weergavenaam |
| `gmailAliases` | String[] | Alleen e-mail die naar een van deze adressen is verzonden of afgeleverd, start een uitvoering. Leeg betekent elk adres |
| `gmailAfterAction` | String | Wat Heym met de e-mail doet zodra de uitvoering is gestart. Zie [Nadat de uitvoering start](#after-the-run-starts). Standaard `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Slaat elke bijlage tijdens de uitvoering op in de Heym Drive van de workflow-eigenaar. Standaard uit |

Deze velden bevatten gewone waarden, geen expressies: de poller leest ze voordat er een uitvoering bestaat.

<a id="setup-guide"></a>

## Installatiehandleiding

### 1. Een `gmail`-referentie aanmaken

1. Schakel in de [Google Cloud Console](https://console.cloud.google.com) de **Gmail API** in.
2. Configureer het OAuth-toestemmingsscherm en maak een OAuth-client van het type **Webapplicatie**. Voeg uw Google-account toe als testgebruiker als de app zich in de testmodus bevindt.
3. Registreer `https://your-heym-domain/api/credentials/gmail/oauth/callback` als geautoriseerde omleidings-URI. Gebruik voor lokale ontwikkeling de Heym-origin van uw browser met hetzelfde pad.
4. Open **Dashboard → Referenties → Nieuw → Gmail (OAuth2)**, voer een naam, Client ID en Client Secret in, klik op **Verbinden** en meld u aan met het Gmail-account dat u wilt bewaken.
5. Geef Heym toestemming om uw e-mail te lezen, te verzenden en te organiseren (`gmail.modify`). De referentie toont daarna het verbonden adres.

Tokens worden versleuteld opgeslagen en automatisch vernieuwd. Met `gmail.modify` kan Heym e-mail lezen, labels wijzigen en e-mail naar de prullenbak verplaatsen, en kan [Gmail verzenden](./gmail-send-node.md) vanaf het account verzenden. E-mail permanent verwijderen is niet mogelijk.

### 2. De node toevoegen aan uw workflow

1. Sleep **Gmail Trigger** naar het canvas en selecteer uw `gmail`-referentie.
2. Kies een **Mailbox**. Kies voor **A label…** een van de labels van het account uit de lijst.
3. U kunt optioneel adressen opgeven onder **Only email sent to**. De eigen adressen van het account (het primaire adres en de **Send mail as**-aliassen) verschijnen als chips waarop u kunt klikken.
4. Kies wat er **After the run starts** gebeurt, en schakel **Download attachments to Drive** in wanneer een latere node de bestanden nodig heeft.

<a id="mailboxes"></a>

## Mailboxen

| `gmailMailbox` | Start een uitvoering voor |
|----------------|------------------|
| `inbox` | Elke e-mail in de inbox, ongeacht de tab |
| `primary` | Inbox-e-mail op de tab **Primary**, dus niet in Social, Promotions, Updates of Forums |
| `social`, `promotions`, `updates`, `forums` | Inbox-e-mail op die tab |
| `important` | E-mail die Gmail als belangrijk markeert |
| `starred` | E-mail die u met een ster markeert |
| `sent` | E-mail die het account verzendt |
| `all` | Alle ontvangen e-mail, inclusief gearchiveerde (bijvoorbeeld e-mail die een Gmail-filter buiten de inbox houdt). De eigen verzonden e-mail van het account blijft buiten beschouwing |
| `label` | E-mail met het gekozen label |

Een uitvoering start wanneer een e-mail in de mailbox aankomt, en ook wanneer deze er later naartoe wordt verplaatst of van een label wordt voorzien: een e-mail met een ster markeren start een `starred`-uitvoering, en een Gmail-filter dat een label toepast start een `label`-uitvoering. Een e-mail die de mailbox verlaat en terugkomt, start een nieuwe uitvoering, zoals een bericht dat terug in een IMAP-map wordt geplaatst. Concepten, Spam en Prullenbak starten nooit uitvoeringen.

## Aliassen

Met adressen onder **Only email sent to** (`gmailAliases`) start een e-mail alleen een uitvoering wanneer een van deze adressen voorkomt in de `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- of `X-Forwarded-To`-adressen. Bij het vergelijken wordt geen onderscheid gemaakt tussen hoofdletters en kleine letters, en bij `gmail.com`-adressen worden de punten genegeerd die Gmail negeert, zodat `jane.doe@gmail.com` overeenkomt met `janedoe@gmail.com`.

Gebruik dit voor:

- een **Send mail as**-alias of een Google Workspace-alias, zoals `sales@example.com`,
- een plusadres zoals `me+invoices@gmail.com`. Een plusadres komt alleen overeen met zichzelf: `me@gmail.com` komt niet overeen met e-mail aan `me+invoices@gmail.com`, en andersom.

<a id="after-the-run-starts"></a>

## Nadat de uitvoering start

| `gmailAfterAction` | Effect in Gmail |
|--------------------|-----------------|
| `none` | Niets. De e-mail blijft zoals deze is (standaard) |
| `markRead` | Markeert de e-mail als gelezen |
| `archive` | Verwijdert de e-mail uit de inbox |
| `markReadAndArchive` | Beide |
| `trash` | Verplaatst de e-mail naar de prullenbak, waar Gmail deze 30 dagen bewaart |

Heym voert de actie uit zodra de uitvoering van de e-mail is gestart, ongeacht de uitkomst van de uitvoering, ook wanneer de uitvoering wacht op menselijke beoordeling of op een andere [instantie](../reference/cluster.md) draait. Als de uitvoering helemaal niet kon worden gestart, blijft de e-mail ongemoeid. Een actie die Gmail weigert, wordt gelogd en de volgende e-mail wordt nog steeds uitgevoerd. Heym verwijdert e-mail nooit permanent.

Een trigger waarvan de actie de e-mail uit de mailbox verwijdert (archiveren, prullenbak), kan ervoor zorgen dat een andere Gmail Trigger op dezelfde mailbox deze mist als die later pollt. Geef zulke workflows dezelfde trigger, of gebruik in plaats daarvan `markRead`.

## Trigger-semantiek

- De eerste poll legt vast waar de mailbox zich bevindt en speelt oudere e-mail **niet** opnieuw af.
- Elke nieuwe e-mail start een afzonderlijke uitvoering met `trigger_source = "gmail"`, hoogstens één keer, ook op installaties met meerdere workers en meerdere instanties.
- Een poll verwerkt hoogstens 50 e-mails; de rest wordt bij de volgende poll verwerkt.
- Wanneer de referentie opnieuw wordt verbonden met een ander Google-account, of Gmail de mailboxgeschiedenis sinds de laatste poll niet meer bewaart (na ongeveer een week uitgeschakeld), legt de trigger opnieuw vast waar de mailbox zich bevindt zonder uitvoeringen te starten.
- De trigger uitschakelen en weer inschakelen begint bij de mailbox zoals deze er dan is.

<a id="output-fields"></a>

## Uitvoervelden

De `email`-payload heeft dezelfde velden als de [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), zonder de IMAP-`uid`, plus:

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail-bericht-ID |
| `$nodeLabel.email.threadId` | Gmail-thread-ID |
| `$nodeLabel.email.labelIds` | De Gmail-labels van het bericht, bijvoorbeeld `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Het korte voorbeeld van de body van Gmail |
| `$nodeLabel.attachments` | Eén item per bijlage, in e-mailvolgorde |
| `$nodeLabel.file_ids` | Drive-bestands-ID's van de opgeslagen bijlagen; `[]` wanneer de optie uit staat |
| `$nodeLabel.triggered_at` | ISO-tijdstempel voor de workflow-uitvoering |

<a id="attachments-in-heym-drive"></a>

## Bijlagen in Heym Drive

**Download attachments to Drive** werkt zoals bij de [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): dezelfde velden van `attachments`-items en dezelfde `skipped_reason`-waarden, hoogstens 10 bijlagen per e-mail, elk binnen de bestandsgroottelimiet van Drive. Heym haalt de e-mail tijdens de uitvoering opnieuw op via de Gmail-ID, zodat een e-mail die door de actie na de uitvoering naar de prullenbak is verplaatst, nog steeds kan worden gelezen. Deze uitvoeringen blijven op de [hoofdinstantie](../reference/cluster.md), waar de Drive-bestanden staan.

## Voorbeeldworkflows

**Primaire inbox → samenvatten → als gelezen markeren**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger**-label `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM**-gebruikersbericht: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Facturenlabel → de PDF's lezen → archiveren**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger**-label `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent**-gebruikersbericht: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Opmerkingen

- Gebruik de [IMAP Trigger](./imap-trigger-node.md) voor e-mailproviders anders dan Gmail.
- De inhoud van bijlagen komt nooit in de workflow-invoer of uitvoeringsgeschiedenis terecht; alleen metadata wel.
- Een workflow die `sent` bewaakt en ook e-mail via hetzelfde account verzendt, start zichzelf opnieuw. Filter eerst op ontvanger of onderwerp.

## Gerelateerd

- [Triggers](../reference/triggers.md): elk workflow-entrypoint
- [Third-Party Integrations](../reference/integrations.md#gmail-oauth2): Gmail-referentie instellen
- [Referenties delen](../reference/credentials-sharing.md#gmail-mailbox-access): wat het delen van een Gmail-referentie toestaat
- [Gmail verzenden](./gmail-send-node.md): antwoorden vanaf hetzelfde Gmail-account
- [E-mail verzenden](./send-email-node.md): inkomende e-mail beantwoorden of doorsturen via SMTP
