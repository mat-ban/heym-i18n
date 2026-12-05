# Outlook Trigger

Il nodo **Outlook Trigger** monitora una casella di posta Outlook.com o Microsoft 365 (aziendale o scolastica) tramite Microsoft Graph e avvia un workflow una volta per ogni nuova email. Fa tutto ciò che fa l'[IMAP Trigger](./imap-trigger-node.md), con lo stesso output `email`, e aggiunge ciò che ha Outlook: la casella di posta Focused e Other, le cartelle di posta, l'email contrassegnata, gli alias e un'azione che Heym esegue sull'email dopo l'avvio della sua esecuzione, come contrassegnarla come letta.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Con quale frequenza Heym controlla la casella di posta. Minimo e valore predefinito `1` |
| `outlookMailbox` | String | Quale posta avvia un'esecuzione. Consultare [Caselle di posta](#mailboxes). Predefinito `inbox` |
| `outlookFolderId` | String | ID della cartella di posta quando `outlookMailbox` è `folder`. `outlookFolderName` ne conserva il percorso, ad esempio `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Solo l'email contrassegnata nella casella di posta avvia un'esecuzione. Consultare [Email contrassegnate](#flagged-email). Disattivato per impostazione predefinita |
| `outlookAliases` | String[] | Solo l'email inviata o consegnata a uno di questi indirizzi avvia un'esecuzione. Vuoto significa qualsiasi indirizzo |
| `outlookAfterAction` | String | Cosa fa Heym con l'email una volta avviata la sua esecuzione. Consultare [Dopo l'avvio dell'esecuzione](#after-the-run-starts). Predefinito `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva ogni allegato nel Heym Drive del proprietario del workflow durante l'esecuzione. Disattivato per impostazione predefinita |

Questi campi contengono valori semplici, non espressioni: il poller li legge prima che esista qualsiasi esecuzione.

## Guida alla configurazione

### 1. Creare una credenziale `outlook`

1. Nel [centro di amministrazione di Microsoft Entra](https://entra.microsoft.com), aprire **App registrations → New registration**. In **Supported account types**, scegliere gli account che devono connettersi: qualsiasi organizzazione più account Microsoft personali, oppure solo la propria organizzazione.
2. Aggiungere un URI di reindirizzamento **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Per lo sviluppo locale, utilizzare l'origine Heym del browser con lo stesso percorso.
3. In **API permissions**, aggiungere le autorizzazioni delegate di Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` e `offline_access`. Se l'organizzazione non consente agli utenti di fornire il consenso alle app, un amministratore fa clic su **Grant admin consent**.
4. In **Certificates & secrets**, creare un segreto client e copiarne il **Value**.
5. Aprire **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, inserire un nome, l'**Application (client) ID**, il segreto client e il **Tenant**, quindi fare clic su **Connect** e accedere con la casella di posta da monitorare.

| Tenant | Chi può connettersi |
|--------|-----------------|
| `common` (predefinito) | Account Microsoft aziendali, scolastici e personali |
| `organizations` | Qualsiasi account aziendale o scolastico |
| `consumers` | Solo account Outlook.com, Hotmail e Live |
| Un ID o dominio tenant, come `contoso.com` | Account di quella singola organizzazione |

I token sono crittografati nella memoria e aggiornati automaticamente. `Mail.ReadWrite` consente a Heym di leggere la posta, contrassegnarla come letta e spostarla tra le cartelle, e `Mail.Send` consente a [Outlook Send](./outlook-send-node.md) di inviare dalla casella di posta. Heym non elimina mai la posta in modo permanente. La credenziale mostra l'indirizzo connesso una volta connessa.

### 2. Aggiungere il nodo al workflow

1. Trascinare **Outlook Trigger** sul canvas e selezionare la credenziale `outlook`.
2. Scegliere un **Mailbox**. Per **A folder…**, scegliere una delle cartelle dell'account dall'elenco; le cartelle annidate mostrano il loro percorso.
3. Attivare **Flagged email only** per avviare esecuzioni solo per l'email contrassegnata.
4. Facoltativamente, elencare indirizzi sotto **Only email sent to**. Gli indirizzi dell'account stesso (quello principale e i suoi alias) appaiono come chip su cui è possibile fare clic.
5. Scegliere cosa accade **After the run starts** e attivare **Download attachments to Drive** quando un nodo successivo richiede i file.

### Exchange Server (locale)

Per un'organizzazione che esegue il proprio Exchange Server invece di Microsoft 365, scegliere **Sign in with → Exchange Server (on-premises)** nella credenziale `outlook` e inserire l'indirizzo email e la password di Windows; il nome utente (vuoto accede con l'indirizzo email) e il server sono facoltativi. Heym legge la casella di posta tramite Exchange Web Services; consultare [Accesso a Exchange Server](../reference/integrations.md#exchange-server-on-premises). Ogni casella di posta funziona tranne **Focused** e **Other**, che Exchange Server non ha. Se Exchange rifiuta la password, il trigger interrompe il polling finché la credenziale non viene aggiornata.

## Caselle di posta

| `outlookMailbox` | Avvia un'esecuzione per |
|------------------|------------------|
| `inbox` | Ogni email ricevuta nella casella di posta |
| `focused` | Email nella casella di posta in **Focused** |
| `other` | Email nella casella di posta in **Other** |
| `important` | Email contrassegnata con importanza alta, in qualsiasi cartella che riceve posta |
| `sent` | Email inviata dall'account (Sent Items) |
| `all` | Tutta l'email ricevuta, archiviata e classificata inclusa. Sent Items, Drafts, Deleted Items, Junk Email e Outbox sono esclusi |
| `folder` | Email nella cartella scelta, ad esempio una in cui una regola di Outlook classifica la posta |

Un'esecuzione si avvia quando un'email viene ricevuta nella casella di posta. La posta che una regola di Outlook classifica in una cartella conta per quella cartella. Spostare manualmente posta più vecchia in una cartella non avvia un'esecuzione; utilizzare **Flagged email only** quando si desidera scegliere personalmente posta più vecchia.

## Email contrassegnate

Con **Flagged email only** (`outlookFlaggedOnly`) attivo, solo l'email contrassegnata nella casella di posta scelta avvia un'esecuzione:

- Contrassegnare un'email avvia la sua esecuzione al polling successivo, indipendentemente da quanto sia vecchia.
- Un'email che arriva già contrassegnata (ad esempio da una regola) avvia anch'essa un'esecuzione.
- L'email contrassegnata prima dell'attivazione del trigger non avvia esecuzioni.
- Togliere il contrassegno a un'email e contrassegnarla di nuovo avvia un'altra esecuzione. Contrassegnare un flag come completato equivale a togliere il contrassegno.

Si combina con ogni casella di posta: **Inbox** più **Flagged email only** reagisce ai contrassegni nella casella di posta, **All mail** ai contrassegni ovunque. Il trigger segue fino a 1.000 email contrassegnate per casella di posta.

## Alias

Con indirizzi in **Only email sent to** (`outlookAliases`), un'email avvia un'esecuzione solo quando uno di essi figura tra i suoi indirizzi `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La corrispondenza ignora le maiuscole.

Utilizzarlo per:

- un alias Microsoft 365 (un indirizzo aggiuntivo della casella di posta), come `sales@contoso.com`;
- un indirizzo plus come `me+invoices@contoso.com`. Un indirizzo plus corrisponde solo a se stesso.

## Dopo l'avvio dell'esecuzione

| `outlookAfterAction` | Effetto in Outlook |
|----------------------|-------------------|
| `none` | Nulla. L'email resta com'è (predefinito) |
| `markRead` | Contrassegna l'email come letta |
| `archive` | La sposta nella cartella Archive |
| `markReadAndArchive` | Entrambe le operazioni |
| `delete` | La sposta in Deleted Items, dove resta recuperabile |

Heym applica l'azione una volta avviata l'esecuzione dell'email, qualunque sia l'esito dell'esecuzione, anche quando l'esecuzione attende una revisione umana o viene eseguita su un'altra [istanza](../reference/cluster.md). Se l'esecuzione non è potuta partire affatto, l'email viene lasciata com'è. Un'azione rifiutata da Outlook (ad esempio **Archive** su una casella di posta senza cartella Archive) viene registrata e l'email successiva viene comunque eseguita. Heym non elimina mai la posta in modo permanente.

## Semantica del Trigger

- Il primo polling registra lo stato della casella di posta e **non** riproduce la posta precedente.
- Ogni nuova email avvia un'esecuzione separata con `trigger_source = "outlook"`, al massimo una volta, anche su installazioni multi-worker e multi-istanza.
- L'email che appare nella casella di posta fino a 10 minuti dopo la ricezione avvia comunque la sua esecuzione.
- Un polling elabora al massimo 50 email; le altre vengono elaborate nel polling successivo.
- Cambiare l'account, la casella di posta, la cartella o **Flagged email only** registra nuovamente lo stato della casella senza avviare esecuzioni.
- Disattivare e riattivare il trigger riparte dalla casella di posta così com'è in quel momento.

## Campi di output

Il payload `email` ha gli stessi campi dell'[IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), senza l'`uid` di IMAP, più:

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.email.id` | ID del messaggio Outlook (resta lo stesso quando l'email si sposta tra le cartelle) |
| `$nodeLabel.email.conversationId` | ID della conversazione Outlook |
| `$nodeLabel.email.folderId` | ID della cartella in cui si trova l'email |
| `$nodeLabel.email.categories` | Le categorie Outlook dell'email, ad esempio `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` o `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` o `other` |
| `$nodeLabel.email.flagged` | Indica se l'email è contrassegnata |
| `$nodeLabel.email.isRead` | Indica se l'email era già letta quando il polling l'ha rilevata |
| `$nodeLabel.email.webLink` | Link che apre l'email in Outlook sul web |
| `$nodeLabel.email.snippet` | Anteprima breve del corpo fornita da Outlook |
| `$nodeLabel.attachments` | Un elemento per allegato, nell'ordine dell'email |
| `$nodeLabel.file_ids` | ID file di Drive degli allegati salvati; `[]` quando l'opzione è disattivata |
| `$nodeLabel.triggered_at` | Timestamp ISO dell'esecuzione del workflow |

## Allegati in Heym Drive

**Download attachments to Drive** funziona come nell'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): gli stessi campi degli elementi `attachments` e gli stessi valori `skipped_reason`, al massimo 10 allegati per email, ciascuno entro il limite di dimensione dei file di Drive. Heym recupera nuovamente l'email tramite il suo ID Outlook durante l'esecuzione, quindi un'email spostata in Archive o Deleted Items dall'azione successiva all'esecuzione può ancora essere letta. Queste esecuzioni restano sull'[istanza main](../reference/cluster.md), dove risiedono i file di Drive.

## Workflow di esempio

**Casella di posta Focused → riepilogo → contrassegna come letta**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etichetta `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** messaggio utente: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Contrassegnare un'email → creare un'attività di follow-up**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etichetta `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** attivo
- **Agent** messaggio utente: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Cartella Invoice → leggere i PDF → archiviare**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etichetta `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** messaggio utente: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Note

- Utilizzare il [Gmail Trigger](./gmail-trigger-node.md) per Gmail e l'[IMAP Trigger](./imap-trigger-node.md) per altri provider di posta. Microsoft 365 non accetta più password tramite IMAP, quindi preferire questo nodo per le caselle di posta Outlook.
- Il trigger legge la casella di posta dell'utente connesso.
- Il contenuto degli allegati non entra mai nell'input del workflow né nella cronologia delle esecuzioni; solo i metadati vengono inclusi.
- Un workflow che monitora `sent` e invia anche email tramite lo stesso account avvia di nuovo se stesso. Filtrare prima per destinatario o oggetto.

## Correlati

- [Triggers](../reference/triggers.md): ogni punto di ingresso del workflow
- [Integrazioni di terze parti](../reference/integrations.md#outlook-mail-oauth2): configurazione della credenziale Outlook
- [Condivisione delle credenziali](../reference/credentials-sharing.md#outlook-mailbox-access): cosa consente la condivisione di una credenziale Outlook
- [Outlook Send](./outlook-send-node.md): rispondere dalla stessa casella di posta Outlook
- [Send Email](./send-email-node.md): rispondere o inoltrare la posta in arrivo tramite SMTP
