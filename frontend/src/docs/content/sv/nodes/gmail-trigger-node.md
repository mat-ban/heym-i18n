# Gmail Trigger

Noden **Gmail Trigger** bevakar en Gmail- eller Google Workspace-brevlåda via Gmail API och startar en workflow en gång för varje nytt e-postmeddelande. Den gör allt som [IMAP-Trigger](./imap-trigger-node.md) gör, med samma `email`-utdata, och lägger till det som bara Gmail har: inkorgsflikarna (Primär, Kampanjer och övriga), etiketter, alias och en åtgärd som Heym utför på e-postmeddelandet efter att körningen har startat, till exempel att markera det som läst.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 0 |
| Utdata | 1 |
| Utdata | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-autentiseringsuppgift (Google OAuth) |
| `pollIntervalMinutes` | Heltal | Hur ofta Heym kontrollerar brevlådan. Minsta värde och standard är `1` |
| `gmailMailbox` | Sträng | Vilken e-post som startar en körning. Se [Brevlådor](#mailboxes). Standard `inbox` |
| `gmailLabelId` | Sträng | Gmails etikett-ID när `gmailMailbox` är `label`. `gmailLabelName` behåller sitt visningsnamn |
| `gmailAliases` | Sträng[] | Endast e-post som skickas eller levereras till en av dessa adresser startar en körning. Tomt innebär valfri adress |
| `gmailAfterAction` | Sträng | Vad Heym gör med e-postmeddelandet när dess körning har startat. Se [Efter att körningen har startat](#after-the-run-starts). Standard `none` |
| `gmailDownloadAttachments` | Boolean | **Ladda ned bilagor till Drive**. Sparar varje bilaga i workflowets ägares Heym Drive under körningen. Avstängt som standard |

Dessa fält innehåller vanliga värden, inte uttryck: avsökaren läser dem innan någon körning finns.

## Installationsguide

### 1. Skapa en `gmail`-autentiseringsuppgift

1. Aktivera **Gmail API** i [Google Cloud Console](https://console.cloud.google.com).
2. Konfigurera OAuth-medgivandeskärmen och skapa en OAuth-klient av typen **Webbprogram**. Lägg till Google-kontot som testanvändare om appen är i testläge.
3. Registrera `https://your-heym-domain/api/credentials/gmail/oauth/callback` som en auktoriserad omdirigerings-URI. Använd webbläsarens Heym-origin med samma sökväg för lokal utveckling.
4. Öppna **Dashboard → Autentiseringsuppgifter → Ny → Gmail (OAuth2)**, ange ett namn, Client ID och Client Secret, klicka sedan på **Anslut** och logga in med det Gmail-konto som ska bevakas.
5. Tillåt Heym att läsa, skicka och organisera e-post (`gmail.modify`). Autentiseringsuppgiften visar sedan den anslutna adressen.

Tokens krypteras i lagringen och uppdateras automatiskt. `gmail.modify` låter Heym läsa e-post, ändra etiketter och flytta e-post till papperskorgen, och låter [Gmail-skicka](./gmail-send-node.md) skicka från kontot. Det kan inte radera e-post permanent.

### 2. Lägg till noden i en workflow

1. Dra **Gmail Trigger** till canvas och välj `gmail`-autentiseringsuppgiften.
2. Välj en **Brevlåda**. För **En etikett…** väljs en av kontots etiketter i listan.
3. Lista eventuellt adresser under **Endast e-post skickad till**. Kontots egna adresser (den primära och dess **Skicka e-post som**-alias) visas som klickbara chips.
4. Välj vad som händer **Efter att körningen har startat** och slå på **Ladda ned bilagor till Drive** när en senare nod behöver filerna.

## Brevlådor

| `gmailMailbox` | Startar en körning för |
|----------------|------------------|
| `inbox` | All e-post i inkorgen, oavsett flik |
| `primary` | Inkorgsmeddelanden i fliken **Primär**, det vill säga inte i Social, Kampanjer, Uppdateringar eller Forum |
| `social`, `promotions`, `updates`, `forums` | Inkorgsmeddelanden i den fliken |
| `important` | E-post som Gmail markerar som viktig |
| `starred` | E-post som stjärnmärks |
| `sent` | E-post som kontot skickar |
| `all` | All mottagen e-post, inklusive arkiverad (till exempel e-post som ett Gmail-filter hoppar över inkorgen för). Kontots egen skickade e-post utelämnas |
| `label` | E-post med den valda etiketten |

En körning startar när ett e-postmeddelande anländer till brevlådan, och även när det flyttas eller märks in i den senare: stjärnmärkning av ett e-postmeddelande startar en `starred`-körning, och ett Gmail-filter som tillämpar en etikett startar en `label`-körning. Ett e-postmeddelande som lämnar brevlådan och kommer tillbaka startar en ny körning, som ett meddelande som flyttas tillbaka till en IMAP-mapp. Utkast, Skräppost och Papperskorg startar aldrig körningar.

## Alias

Med adresser i **Endast e-post skickad till** (`gmailAliases`) startar ett e-postmeddelande en körning endast när en av dem finns bland dess `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- eller `X-Forwarded-To`-adresser. Matchningen ignorerar skiftläge och, för `gmail.com`-adresser, de punkter som Gmail ignorerar, så `jane.doe@gmail.com` matchar `janedoe@gmail.com`.

Använd det för:

- ett **Skicka e-post som**-alias eller ett Google Workspace-alias, till exempel `sales@example.com`,
- en plusadress som `me+invoices@gmail.com`. En plusadress matchar endast sig själv: `me@gmail.com` matchar inte e-post skickad till `me+invoices@gmail.com`, och tvärtom.

## Efter att körningen har startat

| `gmailAfterAction` | Effekt i Gmail |
|--------------------|-----------------|
| `none` | Ingenting. E-postmeddelandet förblir som det är (standard) |
| `markRead` | Markerar e-postmeddelandet som läst |
| `archive` | Tar bort det från inkorgen |
| `markReadAndArchive` | Båda |
| `trash` | Flyttar det till Papperskorgen, där Gmail behåller det i 30 dagar |

Heym tillämpar åtgärden när e-postmeddelandets körning har startat, oavsett körningens utfall, även när körningen väntar på mänsklig granskning eller körs på en annan [instans](../reference/cluster.md). Om körningen inte kunde startas alls lämnas e-postmeddelandet orört. En åtgärd som Gmail nekar loggas och nästa e-postmeddelande körs ändå. Heym raderar aldrig e-post permanent.

En trigger vars åtgärd flyttar e-postmeddelandet ut ur brevlådan (arkivering, Papperskorgen) kan göra att en annan Gmail Trigger på samma brevlåda missar det om den pollar senare. Ge sådana workflows samma trigger, eller använd `markRead` i stället.

## Trigger-semantik

- Den första pollningen registrerar var brevlådan befinner sig och spelar **inte** upp äldre e-post.
- Varje nytt e-postmeddelande startar en separat körning med `trigger_source = "gmail"`, högst en gång, även i installationer med flera workers och flera instanser.
- En pollning kör högst 50 e-postmeddelanden; resten körs vid nästa pollning.
- När autentiseringsuppgiften återansluts till ett annat Google-konto, eller Gmail inte längre behåller brevlådans historik från den senaste pollningen (efter ungefär en vecka avstängd), registrerar triggern var brevlådan befinner sig igen utan att starta körningar.
- Att stänga av och slå på triggern igen börjar från brevlådan som den är då.

## Utdatafält

`email`-payloaden har samma fält som [IMAP-Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), utan IMAP:s `uid`, plus:

| Uttryck | Beskrivning |
|------------|-------------|
| `$nodeLabel.email.id` | Gmails meddelande-ID |
| `$nodeLabel.email.threadId` | Gmails tråd-ID |
| `$nodeLabel.email.labelIds` | Meddelandets Gmail-etiketter, till exempel `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Gmails korta förhandsvisning av brödtexten |
| `$nodeLabel.attachments` | Ett objekt per bilaga, i e-postordning |
| `$nodeLabel.file_ids` | Drive-fil-ID:n för de sparade bilagorna; `[]` när växeln är av |
| `$nodeLabel.triggered_at` | ISO-tidsstämpel för workflow-körningen |

## Bilagor i Heym Drive

**Ladda ned bilagor till Drive** fungerar som på [IMAP-Trigger](./imap-trigger-node.md#attachments-in-heym-drive): samma fält för `attachments`-objekt och samma `skipped_reason`-värden, högst 10 bilagor per e-postmeddelande, var och en inom Drive-filens storleksgräns. Heym hämtar e-postmeddelandet igen via dess Gmail-ID under körningen, så ett e-postmeddelande som flyttats till Papperskorgen av åtgärden efter körningen kan fortfarande läsas. Dessa körningar stannar på [huvudinstansen](../reference/cluster.md), där Drive-filerna finns.

## Exempel på workflows

**Primär inkorg → sammanfatta → markera som läst**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etikett `supportGmail`, Brevlåda **fliken Primär**, Efter att körningen har startat **Markera som läst**
- **LLM** användarmeddelande: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Fakturaetikett → läs PDF-filerna → arkivera**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etikett `invoiceGmail`, Brevlåda **En etikett…** `Invoices`, **Markera som läst och arkivera**
- **Agent** användarmeddelande: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Anteckningar

- Använd [IMAP-Trigger](./imap-trigger-node.md) för andra e-postleverantörer än Gmail.
- Bilagors innehåll hamnar aldrig i workflowets indata eller körningshistoriken; endast metadata gör det.
- En workflow som bevakar `sent` och även skickar e-post via samma konto startar sig själv igen. Filtrera på mottagaren eller ämnet först.

## Relaterat

- [Triggers](../reference/triggers.md): alla workflow-ingångspunkter
- [Tredjepartsintegrationer](../reference/integrations.md#gmail-oauth2): konfiguration av Gmail-autentiseringsuppgift
- [Delning av autentiseringsuppgifter](../reference/credentials-sharing.md#gmail-mailbox-access): vad delning av en Gmail-autentiseringsuppgift tillåter
- [Gmail-skicka](./gmail-send-node.md): svara från samma Gmail-konto
- [Skicka e-post](./send-email-node.md): svara på eller vidarebefordra inkommande e-post via SMTP
