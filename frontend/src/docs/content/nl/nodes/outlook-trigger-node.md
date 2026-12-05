# Outlook Trigger

De node **Outlook Trigger** bewaakt een Outlook.com- of Microsoft 365-mailbox (werk of school) via Microsoft Graph en start een workflow één keer voor elke nieuwe e-mail. De node doet alles wat de [IMAP Trigger](./imap-trigger-node.md) doet, met dezelfde `email`-uitvoer, en voegt toe wat Outlook heeft: de inbox **Focused** en **Other**, e-mailmappen, gemarkeerde e-mail, aliassen en een actie die Heym na de start van de uitvoering op de e-mail uitvoert, zoals deze als gelezen markeren.

## Overzicht

| Eigenschap | Waarde |
|----------|-------|
| Invoer | 0 |
| Uitvoer | 1 |
| Uitvoer | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameters

| Parameter | Type | Beschrijving |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-referentie (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Hoe vaak Heym de mailbox controleert. Minimum en standaard `1` |
| `outlookMailbox` | String | Welke e-mail een uitvoering start. Zie [Mailboxen](#mailboxes). Standaard `inbox` |
| `outlookFolderId` | String | E-mailmap-ID wanneer `outlookMailbox` gelijk is aan `folder`. `outlookFolderName` behoudt het pad, zoals `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Alleen gemarkeerde e-mail in de mailbox start een uitvoering. Zie [Gemarkeerde e-mail](#flagged-email). Standaard uit |
| `outlookAliases` | String[] | Alleen e-mail die naar een van deze adressen is verzonden of afgeleverd, start een uitvoering. Leeg betekent elk adres |
| `outlookAfterAction` | String | Wat Heym met de e-mail doet zodra de uitvoering is gestart. Zie [Nadat de uitvoering start](#after-the-run-starts). Standaard `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Slaat elke bijlage tijdens de uitvoering op in de Heym Drive van de workflow-eigenaar. Standaard uit |

Deze velden bevatten gewone waarden, geen expressies: de poller leest ze voordat er een uitvoering bestaat.

<a id="setup-guide"></a>

## Installatiehandleiding

### 1. Een `outlook`-referentie aanmaken

1. Open in het [Microsoft Entra-beheercentrum](https://entra.microsoft.com) **App registrations → New registration**. Kies onder **Supported account types** de accounts die mogen verbinden: elke organisatie plus persoonlijke Microsoft-accounts, of alleen uw organisatie.
2. Voeg een **Web**-omleidings-URI toe: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Gebruik voor lokale ontwikkeling de Heym-origin van uw browser met hetzelfde pad.
3. Voeg onder **API permissions** de gedelegeerde Microsoft Graph-machtigingen `Mail.ReadWrite`, `Mail.Send`, `User.Read` en `offline_access` toe. Als uw organisatie gebruikers niet laat instemmen met apps, klikt een beheerder op **Grant admin consent**.
4. Maak onder **Certificates & secrets** een client secret aan en kopieer de **Value** ervan.
5. Open **Dashboard → Referenties → Nieuw → Outlook Mail (OAuth2)**, voer een naam, de **Application (client) ID**, het client secret en de **Tenant** in, klik op **Verbinden** en meld u aan met de mailbox die u wilt bewaken.

| Tenant | Wie kan verbinden |
|--------|-----------------|
| `common` (standaard) | Werk-, school- en persoonlijke Microsoft-accounts |
| `organizations` | Elk werk- of schoolaccount |
| `consumers` | Alleen Outlook.com-, Hotmail- en Live-accounts |
| Een tenant-ID of -domein, zoals `contoso.com` | Accounts van die ene organisatie |

Tokens worden versleuteld opgeslagen en automatisch vernieuwd. Met `Mail.ReadWrite` kan Heym e-mail lezen, als gelezen markeren en tussen mappen verplaatsen, en met `Mail.Send` kan [Outlook verzenden](./outlook-send-node.md) vanaf de mailbox verzenden. Heym verwijdert e-mail nooit permanent. De referentie toont na het verbinden het verbonden adres.

### 2. De node toevoegen aan uw workflow

1. Sleep **Outlook Trigger** naar het canvas en selecteer uw `outlook`-referentie.
2. Kies een **Mailbox**. Kies voor **A folder…** een van de mappen van het account uit de lijst; geneste mappen tonen hun pad.
3. Schakel **Flagged email only** in om alleen voor e-mail die u markeert uitvoeringen te starten.
4. U kunt optioneel adressen opgeven onder **Only email sent to**. De eigen adressen van het account (het primaire adres en de aliassen) verschijnen als chips waarop u kunt klikken.
5. Kies wat er **After the run starts** gebeurt, en schakel **Download attachments to Drive** in wanneer een latere node de bestanden nodig heeft.

### Exchange Server (on-premises)

Voor een organisatie die een eigen Exchange Server draait in plaats van Microsoft 365, kiest u in de `outlook`-referentie **Sign in with → Exchange Server (on-premises)** en voert u het e-mailadres en het Windows-wachtwoord in; de gebruikersnaam (leeg meldt aan met het e-mailadres) en de server zijn optioneel. Heym leest de mailbox via Exchange Web Services; zie [Aanmelden bij Exchange Server](../reference/integrations.md#exchange-server-on-premises). Elke mailbox werkt behalve **Focused** en **Other**, die Exchange Server niet heeft. Als Exchange het wachtwoord weigert, stopt de trigger met pollen tot de referentie is bijgewerkt.

<a id="mailboxes"></a>

## Mailboxen

| `outlookMailbox` | Start een uitvoering voor |
|------------------|------------------|
| `inbox` | Elke e-mail die in de inbox wordt ontvangen |
| `focused` | Inbox-e-mail in **Focused** |
| `other` | Inbox-e-mail in **Other** |
| `important` | E-mail met hoge prioriteit, in elke map die e-mail ontvangt |
| `sent` | E-mail die het account verzendt (Sent Items) |
| `all` | Alle ontvangen e-mail, inclusief gearchiveerde en opgeborgen e-mail. Sent Items, Drafts, Deleted Items, Junk Email en Outbox blijven buiten beschouwing |
| `folder` | E-mail in de gekozen map, bijvoorbeeld een map waarin een Outlook-regel e-mail plaatst |

Een uitvoering start wanneer een e-mail in de mailbox wordt ontvangen. E-mail die een Outlook-regel in een map plaatst, telt voor die map. Oudere e-mail handmatig naar een map verplaatsen start geen uitvoering; gebruik **Flagged email only** wanneer u zelf oudere e-mail wilt uitkiezen.

<a id="flagged-email"></a>

## Gemarkeerde e-mail

Met **Flagged email only** (`outlookFlaggedOnly`) ingeschakeld starten alleen gemarkeerde e-mails in de gekozen mailbox een uitvoering:

- Een e-mail markeren start de uitvoering bij de volgende poll, hoe oud de e-mail ook is.
- Een e-mail die al gemarkeerd aankomt (bijvoorbeeld door een regel) start ook een uitvoering.
- E-mail die al gemarkeerd was voordat de trigger werd ingeschakeld, start geen uitvoeringen.
- De markering van een e-mail opheffen en opnieuw markeren start een nieuwe uitvoering. Een markering als voltooid markeren geldt als het opheffen van de markering.

Het combineert met elke mailbox: **Inbox** plus **Flagged email only** reageert op markeringen in de inbox, **All mail** op markeringen overal. De trigger volgt tot 1.000 gemarkeerde e-mails per mailbox.

## Aliassen

Met adressen onder **Only email sent to** (`outlookAliases`) start een e-mail alleen een uitvoering wanneer een van deze adressen voorkomt in de `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- of `X-Forwarded-To`-adressen. Bij het vergelijken wordt geen onderscheid gemaakt tussen hoofdletters en kleine letters.

Gebruik dit voor:

- een Microsoft 365-alias (een extra adres van de mailbox), zoals `sales@contoso.com`,
- een plusadres zoals `me+invoices@contoso.com`. Een plusadres komt alleen overeen met zichzelf.

<a id="after-the-run-starts"></a>

## Nadat de uitvoering start

| `outlookAfterAction` | Effect in Outlook |
|----------------------|-------------------|
| `none` | Niets. De e-mail blijft zoals deze is (standaard) |
| `markRead` | Markeert de e-mail als gelezen |
| `archive` | Verplaatst de e-mail naar de map Archief |
| `markReadAndArchive` | Beide |
| `delete` | Verplaatst de e-mail naar Deleted Items, waar deze herstelbaar blijft |

Heym voert de actie uit zodra de uitvoering van de e-mail is gestart, ongeacht de uitkomst van de uitvoering, ook wanneer de uitvoering wacht op menselijke beoordeling of op een andere [instantie](../reference/cluster.md) draait. Als de uitvoering helemaal niet kon worden gestart, blijft de e-mail ongemoeid. Een actie die Outlook weigert (bijvoorbeeld **Archive** in een mailbox zonder archiefmap) wordt gelogd en de volgende e-mail wordt nog steeds uitgevoerd. Heym verwijdert e-mail nooit permanent.

## Trigger-semantiek

- De eerste poll legt vast waar de mailbox zich bevindt en speelt oudere e-mail **niet** opnieuw af.
- Elke nieuwe e-mail start een afzonderlijke uitvoering met `trigger_source = "outlook"`, hoogstens één keer, ook op installaties met meerdere workers en meerdere instanties.
- E-mail die tot 10 minuten na ontvangst in de mailbox verschijnt, start nog steeds de uitvoering.
- Een poll verwerkt hoogstens 50 e-mails; de rest wordt bij de volgende poll verwerkt.
- Het wijzigen van het account, de mailbox, de map of **Flagged email only** legt opnieuw vast waar de mailbox zich bevindt zonder uitvoeringen te starten.
- De trigger uitschakelen en weer inschakelen begint bij de mailbox zoals deze er dan is.

<a id="output-fields"></a>

## Uitvoervelden

De `email`-payload heeft dezelfde velden als de [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), zonder de IMAP-`uid`, plus:

| Expressie | Beschrijving |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook-bericht-ID (blijft gelijk wanneer de e-mail tussen mappen wordt verplaatst) |
| `$nodeLabel.email.conversationId` | Outlook-gespreks-ID |
| `$nodeLabel.email.folderId` | ID van de map waarin de e-mail zich bevindt |
| `$nodeLabel.email.categories` | De Outlook-categorieën van de e-mail, bijvoorbeeld `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` of `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` of `other` |
| `$nodeLabel.email.flagged` | Of de e-mail gemarkeerd is |
| `$nodeLabel.email.isRead` | Of de e-mail gelezen was toen de poll deze zag |
| `$nodeLabel.email.webLink` | Link die de e-mail opent in Outlook op het web |
| `$nodeLabel.email.snippet` | Het korte voorbeeld van de body van Outlook |
| `$nodeLabel.attachments` | Eén item per bijlage, in e-mailvolgorde |
| `$nodeLabel.file_ids` | Drive-bestands-ID's van de opgeslagen bijlagen; `[]` wanneer de optie uit staat |
| `$nodeLabel.triggered_at` | ISO-tijdstempel voor de workflow-uitvoering |

<a id="attachments-in-heym-drive"></a>

## Bijlagen in Heym Drive

**Download attachments to Drive** werkt zoals bij de [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): dezelfde velden van `attachments`-items en dezelfde `skipped_reason`-waarden, hoogstens 10 bijlagen per e-mail, elk binnen de bestandsgroottelimiet van Drive. Heym haalt de e-mail tijdens de uitvoering opnieuw op via de Outlook-ID, zodat een e-mail die door de actie na de uitvoering naar Archief of Deleted Items is verplaatst, nog steeds kan worden gelezen. Deze uitvoeringen blijven op de [hoofdinstantie](../reference/cluster.md), waar de Drive-bestanden staan.

## Voorbeeldworkflows

**Focused-inbox → samenvatten → als gelezen markeren**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger**-label `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM**-gebruikersbericht: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Een e-mail markeren → een vervolgtask aanmaken**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger**-label `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** on
- **Agent**-gebruikersbericht: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Facturenmap → de PDF's lezen → archiveren**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger**-label `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent**-gebruikersbericht: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Opmerkingen

- Gebruik de [Gmail Trigger](./gmail-trigger-node.md) voor Gmail en de [IMAP Trigger](./imap-trigger-node.md) voor andere e-mailproviders. Microsoft 365 accepteert geen wachtwoorden meer via IMAP, dus gebruik bij voorkeur deze node voor Outlook-mailboxen.
- De trigger leest de eigen mailbox van de aangemelde gebruiker.
- De inhoud van bijlagen komt nooit in de workflow-invoer of uitvoeringsgeschiedenis terecht; alleen metadata wel.
- Een workflow die `sent` bewaakt en ook e-mail via hetzelfde account verzendt, start zichzelf opnieuw. Filter eerst op ontvanger of onderwerp.

## Gerelateerd

- [Triggers](../reference/triggers.md): elk workflow-entrypoint
- [Third-Party Integrations](../reference/integrations.md#outlook-mail-oauth2): Outlook-referentie instellen
- [Referenties delen](../reference/credentials-sharing.md#outlook-mailbox-access): wat het delen van een Outlook-referentie toestaat
- [Outlook verzenden](./outlook-send-node.md): antwoorden vanaf dezelfde Outlook-mailbox
- [E-mail verzenden](./send-email-node.md): inkomende e-mail beantwoorden of doorsturen via SMTP
