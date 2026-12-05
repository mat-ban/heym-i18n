# Outlook Trigger

Noden **Outlook Trigger** bevakar en Outlook.com- eller Microsoft 365-brevlåda (arbete eller skola) via Microsoft Graph och startar en workflow en gång för varje nytt e-postmeddelande. Den gör allt som [IMAP-Trigger](./imap-trigger-node.md) gör, med samma `email`-utdata, och lägger till det som Outlook har: den fokuserade inkorgen och Övrigt, e-postmappar, flaggad e-post, alias och en åtgärd som Heym utför på e-postmeddelandet efter att körningen har startat, till exempel att markera det som läst.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 0 |
| Utdata | 1 |
| Utdata | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-autentiseringsuppgift (Microsoft OAuth) |
| `pollIntervalMinutes` | Heltal | Hur ofta Heym kontrollerar brevlådan. Minsta värde och standard är `1` |
| `outlookMailbox` | Sträng | Vilken e-post som startar en körning. Se [Brevlådor](#mailboxes). Standard `inbox` |
| `outlookFolderId` | Sträng | E-postmappens ID när `outlookMailbox` är `folder`. `outlookFolderName` behåller sin sökväg, till exempel `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Endast flaggad e-post**. Endast flaggad e-post i brevlådan startar en körning. Se [Flaggad e-post](#flagged-email). Avstängt som standard |
| `outlookAliases` | Sträng[] | Endast e-post som skickas eller levereras till en av dessa adresser startar en körning. Tomt innebär valfri adress |
| `outlookAfterAction` | Sträng | Vad Heym gör med e-postmeddelandet när dess körning har startat. Se [Efter att körningen har startat](#after-the-run-starts). Standard `none` |
| `outlookDownloadAttachments` | Boolean | **Ladda ned bilagor till Drive**. Sparar varje bilaga i workflowets ägares Heym Drive under körningen. Avstängt som standard |

Dessa fält innehåller vanliga värden, inte uttryck: avsökaren läser dem innan någon körning finns.

## Installationsguide

### 1. Skapa en `outlook`-autentiseringsuppgift

1. Öppna **Appregistreringar → Ny registrering** i [Microsoft Entra administrationscenter](https://entra.microsoft.com). Välj under **Kontotyper som stöds** de konton som ska kunna ansluta: valfri organisation plus personliga Microsoft-konton, eller endast den egna organisationen.
2. Lägg till en **Webb**-omdirigerings-URI: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Använd webbläsarens Heym-origin med samma sökväg för lokal utveckling.
3. Lägg till de delegerade Microsoft Graph-behörigheterna `Mail.ReadWrite`, `Mail.Send`, `User.Read` och `offline_access` under **API-behörigheter**. Om organisationen inte låter användare samtycka till appar klickar en administratör på **Bevilja administratörens medgivande**.
4. Skapa en klienthemlighet under **Certifikat och hemligheter** och kopiera dess **Värde**.
5. Öppna **Dashboard → Autentiseringsuppgifter → Ny → Outlook Mail (OAuth2)**, ange ett namn, **Applikations-ID (klient)**, klienthemligheten och **Klientorganisation**, klicka sedan på **Anslut** och logga in med brevlådan som ska bevakas.

| Klientorganisation | Vem kan ansluta |
|--------|-----------------|
| `common` (standard) | Arbets-, skol- och personliga Microsoft-konton |
| `organizations` | Alla arbets- eller skolkonton |
| `consumers` | Endast Outlook.com-, Hotmail- och Live-konton |
| Ett klientorganisations-ID eller en domän, till exempel `contoso.com` | Konton i den organisationen |

Tokens krypteras i lagringen och uppdateras automatiskt. `Mail.ReadWrite` låter Heym läsa e-post, markera den som läst och flytta den mellan mappar, och `Mail.Send` låter [Outlook-skicka](./outlook-send-node.md) skicka från brevlådan. Heym raderar aldrig e-post permanent. Autentiseringsuppgiften visar den anslutna adressen när den är ansluten.

### 2. Lägg till noden i en workflow

1. Dra **Outlook Trigger** till canvas och välj den `outlook`-autentiseringsuppgift som har konfigurerats.
2. Välj en **Brevlåda**. För **En mapp…** väljs en av kontots mappar i listan; kapslade mappar visar sin sökväg.
3. Slå på **Endast flaggad e-post** för att endast starta körningar för e-post som flaggas.
4. Lista eventuellt adresser under **Endast e-post skickad till**. Kontots egna adresser (den primära och dess alias) visas som klickbara chips.
5. Välj vad som händer **Efter att körningen har startat** och slå på **Ladda ned bilagor till Drive** när en senare nod behöver filerna.

### Exchange Server (lokal installation)

För en organisation som kör en egen Exchange Server i stället för Microsoft 365 väljs **Logga in med → Exchange Server (lokal installation)** i `outlook`-autentiseringsuppgiften och e-postadressen och Windows-lösenordet anges; användarnamnet (tomt loggar in med e-postadressen) och servern är valfria. Heym läser brevlådan via Exchange Web Services; se [Exchange Server-inloggning](../reference/integrations.md#exchange-server-on-premises). Alla brevlådor fungerar utom **Fokuserad** och **Övrigt**, som Exchange Server inte har. Om Exchange nekar lösenordet slutar triggern att polla tills autentiseringsuppgiften uppdateras.

## Brevlådor

| `outlookMailbox` | Startar en körning för |
|------------------|------------------|
| `inbox` | All e-post som tas emot i inkorgen |
| `focused` | Inkorgsmeddelanden i **Fokuserad** |
| `other` | Inkorgsmeddelanden i **Övrigt** |
| `important` | E-post med hög prioritet, i alla mappar som tar emot e-post |
| `sent` | E-post som kontot skickar (Skickade objekt) |
| `all` | All mottagen e-post, inklusive arkiverad och filhanterad. Skickade objekt, Utkast, Borttagna objekt, Skräppost och Utkorgen utelämnas |
| `folder` | E-post i den valda mappen, till exempel en mapp som en Outlook-regel placerar e-post i |

En körning startar när ett e-postmeddelande tas emot i brevlådan. E-post som en Outlook-regel placerar i en mapp räknas för den mappen. Att flytta äldre e-post till en mapp för hand startar ingen körning; använd **Endast flaggad e-post** när äldre e-post ska väljas manuellt.

## Flaggad e-post

Med **Endast flaggad e-post** (`outlookFlaggedOnly`) på startar endast flaggad e-post i den valda brevlådan en körning:

- Att flagga ett e-postmeddelande startar dess körning vid nästa pollning, oavsett hur gammalt e-postmeddelandet är.
- Ett e-postmeddelande som anländer redan flaggat (till exempel av en regel) startar också en körning.
- E-post som flaggades innan triggern slogs på startar inga körningar.
- Att avflagga ett e-postmeddelande och flagga det igen startar en ny körning. Att markera en flagga som klar räknas som att avflagga.

Det kombineras med alla brevlådor: **Inkorg** plus **Endast flaggad e-post** reagerar på flaggor i inkorgen, **All e-post** på flaggor var som helst. Triggern följer upp till 1 000 flaggade e-postmeddelanden per brevlåda.

## Alias

Med adresser i **Endast e-post skickad till** (`outlookAliases`) startar ett e-postmeddelande en körning endast när en av dem finns bland dess `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- eller `X-Forwarded-To`-adresser. Matchningen ignorerar skiftläge.

Använd det för:

- ett Microsoft 365-alias (en extra adress för brevlådan), till exempel `sales@contoso.com`,
- en plusadress som `me+invoices@contoso.com`. En plusadress matchar endast sig själv.

## Efter att körningen har startat

| `outlookAfterAction` | Effekt i Outlook |
|----------------------|-------------------|
| `none` | Ingenting. E-postmeddelandet förblir som det är (standard) |
| `markRead` | Markerar e-postmeddelandet som läst |
| `archive` | Flyttar det till mappen Arkiv |
| `markReadAndArchive` | Båda |
| `delete` | Flyttar det till Borttagna objekt, där det kan återställas |

Heym tillämpar åtgärden när e-postmeddelandets körning har startat, oavsett körningens utfall, även när körningen väntar på mänsklig granskning eller körs på en annan [instans](../reference/cluster.md). Om körningen inte kunde startas alls lämnas e-postmeddelandet orört. En åtgärd som Outlook nekar (till exempel **Arkiv** på en brevlåda utan mappen Arkiv) loggas och nästa e-postmeddelande körs ändå. Heym raderar aldrig e-post permanent.

## Trigger-semantik

- Den första pollningen registrerar var brevlådan befinner sig och spelar **inte** upp äldre e-post.
- Varje nytt e-postmeddelande startar en separat körning med `trigger_source = "outlook"`, högst en gång, även i installationer med flera workers och flera instanser.
- E-post som dyker upp i brevlådan upp till 10 minuter efter att den togs emot startar fortfarande sin körning.
- En pollning kör högst 50 e-postmeddelanden; resten körs vid nästa pollning.
- Att byta konto, brevlåda, mapp eller **Endast flaggad e-post** registrerar var brevlådan befinner sig igen utan att starta körningar.
- Att stänga av och slå på triggern igen börjar från brevlådan som den är då.

## Utdatafält

`email`-payloaden har samma fält som [IMAP-Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), utan IMAP:s `uid`, plus:

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook meddelande-ID (förblir detsamma när e-postmeddelandet flyttas mellan mappar) |
| `$nodeLabel.email.conversationId` | Outlook konversations-ID |
| `$nodeLabel.email.folderId` | ID för mappen som e-postmeddelandet ligger i |
| `$nodeLabel.email.categories` | E-postmeddelandets Outlook-kategorier, till exempel `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` eller `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` eller `other` |
| `$nodeLabel.email.flagged` | Om e-postmeddelandet är flaggat |
| `$nodeLabel.email.isRead` | Om e-postmeddelandet var läst när pollningen såg det |
| `$nodeLabel.email.webLink` | Länk som öppnar e-postmeddelandet i Outlook på webben |
| `$nodeLabel.email.snippet` | Outlooks korta förhandsvisning av brödtexten |
| `$nodeLabel.attachments` | Ett objekt per bilaga, i e-postordning |
| `$nodeLabel.file_ids` | Drive-fil-ID:n för de sparade bilagorna; `[]` när växeln är av |
| `$nodeLabel.triggered_at` | ISO-tidsstämpel för workflow-körningen |

## Bilagor i Heym Drive

**Ladda ned bilagor till Drive** fungerar som på [IMAP-Trigger](./imap-trigger-node.md#attachments-in-heym-drive): samma fält för `attachments`-objekt och samma `skipped_reason`-värden, högst 10 bilagor per e-postmeddelande, var och en inom Drive-filens storleksgräns. Heym hämtar e-postmeddelandet igen via dess Outlook-ID under körningen, så ett e-postmeddelande som flyttats till Arkiv eller Borttagna objekt av åtgärden efter körningen kan fortfarande läsas. Dessa körningar stannar på [huvudinstansen](../reference/cluster.md), där Drive-filerna finns.

## Exempel på workflows

**Fokuserad inkorg → sammanfatta → markera som läst**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etikett `supportOutlook`, Brevlåda **Fokuserad inkorg**, Efter att körningen har startat **Markera som läst**
- **LLM** användarmeddelande: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Flagga ett e-postmeddelande → skapa en uppföljningsuppgift**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etikett `flaggedOutlook`, Brevlåda **Inkorg**, **Endast flaggad e-post** på
- **Agent** användarmeddelande: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Fakturamapp → läs PDF-filerna → arkivera**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etikett `invoiceOutlook`, Brevlåda **En mapp…** `Inbox / Invoices`, **Markera som läst och flytta till Arkiv**
- **Agent** användarmeddelande: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Anteckningar

- Använd [Gmail Trigger](./gmail-trigger-node.md) för Gmail och [IMAP-Trigger](./imap-trigger-node.md) för andra e-postleverantörer. Microsoft 365 accepterar inte längre lösenord över IMAP, så föredra denna nod för Outlook-brevlådor.
- Triggern läser den inloggade användarens egen brevlåda.
- Bilagors innehåll hamnar aldrig i workflowets indata eller körningshistoriken; endast metadata gör det.
- En workflow som bevakar `sent` och även skickar e-post via samma konto startar sig själv igen. Filtrera på mottagaren eller ämnet först.

## Relaterat

- [Triggers](../reference/triggers.md): alla workflow-ingångspunkter
- [Tredjepartsintegrationer](../reference/integrations.md#outlook-mail-oauth2): konfiguration av Outlook-autentiseringsuppgift
- [Delning av autentiseringsuppgifter](../reference/credentials-sharing.md#outlook-mailbox-access): vad delning av en Outlook-autentiseringsuppgift tillåter
- [Outlook-skicka](./outlook-send-node.md): svara från samma Outlook-brevlåda
- [Skicka e-post](./send-email-node.md): svara på eller vidarebefordra inkommande e-post via SMTP
