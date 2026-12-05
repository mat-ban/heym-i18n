# Gmail Trigger

Il nodo **Gmail Trigger** monitora una casella di posta Gmail o Google Workspace tramite l'API di Gmail e avvia un workflow una volta per ogni nuova email. Fa tutto ciò che fa l'[IMAP Trigger](./imap-trigger-node.md), con lo stesso output `email`, e aggiunge ciò che ha solo Gmail: le schede della casella di posta (Primary, Promotions e le altre), le etichette, gli alias e un'azione che Heym esegue sull'email dopo l'avvio della sua esecuzione, come contrassegnarla come letta.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Con quale frequenza Heym controlla la casella di posta. Minimo e valore predefinito `1` |
| `gmailMailbox` | String | Quale posta avvia un'esecuzione. Consultare [Caselle di posta](#mailboxes). Predefinito `inbox` |
| `gmailLabelId` | String | ID dell'etichetta Gmail quando `gmailMailbox` è `label`. `gmailLabelName` ne conserva il nome visualizzato |
| `gmailAliases` | String[] | Solo l'email inviata o consegnata a uno di questi indirizzi avvia un'esecuzione. Vuoto significa qualsiasi indirizzo |
| `gmailAfterAction` | String | Cosa fa Heym con l'email una volta avviata la sua esecuzione. Consultare [Dopo l'avvio dell'esecuzione](#after-the-run-starts). Predefinito `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva ogni allegato nel Heym Drive del proprietario del workflow durante l'esecuzione. Disattivato per impostazione predefinita |

Questi campi contengono valori semplici, non espressioni: il poller li legge prima che esista qualsiasi esecuzione.

## Guida alla configurazione

### 1. Creare una credenziale `gmail`

1. In [Google Cloud Console](https://console.cloud.google.com), abilitare la **Gmail API**.
2. Configurare la schermata di consenso OAuth e creare un client OAuth di tipo **Web application**. Aggiungere il proprio account Google come utente di test se l'app è in modalità di test.
3. Registrare `https://your-heym-domain/api/credentials/gmail/oauth/callback` come URI di reindirizzamento autorizzato. Per lo sviluppo locale, utilizzare l'origine Heym del browser con lo stesso percorso.
4. Aprire **Dashboard → Credentials → New → Gmail (OAuth2)**, inserire un nome, Client ID e Client Secret, quindi fare clic su **Connect** e accedere con l'account Gmail da monitorare.
5. Consentire a Heym di leggere, inviare e organizzare la posta (`gmail.modify`). La credenziale mostra quindi l'indirizzo connesso.

I token sono crittografati nella memoria e aggiornati automaticamente. `gmail.modify` consente a Heym di leggere la posta, modificare le etichette e spostare la posta nel Cestino, e consente a [Gmail Send](./gmail-send-node.md) di inviare dall'account. Non può eliminare la posta in modo permanente.

### 2. Aggiungere il nodo al workflow

1. Trascinare **Gmail Trigger** sul canvas e selezionare la credenziale `gmail`.
2. Scegliere un **Mailbox**. Per **A label…**, scegliere una delle etichette dell'account dall'elenco.
3. Facoltativamente, elencare indirizzi sotto **Only email sent to**. Gli indirizzi dell'account stesso (quello principale e i suoi alias **Send mail as**) appaiono come chip su cui è possibile fare clic.
4. Scegliere cosa accade **After the run starts** e attivare **Download attachments to Drive** quando un nodo successivo richiede i file.

## Caselle di posta

| `gmailMailbox` | Avvia un'esecuzione per |
|----------------|------------------|
| `inbox` | Ogni email nella casella di posta, indipendentemente dalla scheda |
| `primary` | Email nella casella di posta nella scheda **Primary**, cioè non in Social, Promotions, Updates o Forums |
| `social`, `promotions`, `updates`, `forums` | Email nella casella di posta in quella scheda |
| `important` | Email che Gmail contrassegna come importanti |
| `starred` | Email contrassegnata con una stella dall'utente |
| `sent` | Email inviata dall'account |
| `all` | Tutta l'email ricevuta, archiviata inclusa (ad esempio la posta che un filtro Gmail salta dalla casella di posta). L'email inviata dall'account stesso è esclusa |
| `label` | Email con l'etichetta scelta |

Un'esecuzione si avvia quando un'email arriva nella casella di posta e anche quando vi viene spostata o etichettata in seguito: contrassegnare un'email con una stella avvia un'esecuzione `starred`, e un filtro Gmail che applica un'etichetta avvia un'esecuzione `label`. Un'email che esce dalla casella di posta e vi ritorna avvia una nuova esecuzione, come un messaggio ricollocato in una cartella IMAP. Le bozze, lo spam e il Cestino non avviano mai esecuzioni.

## Alias

Con indirizzi in **Only email sent to** (`gmailAliases`), un'email avvia un'esecuzione solo quando uno di essi figura tra i suoi indirizzi `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La corrispondenza ignora le maiuscole e, per gli indirizzi `gmail.com`, ignora i punti che Gmail ignora, quindi `jane.doe@gmail.com` corrisponde a `janedoe@gmail.com`.

Utilizzarlo per:

- un alias **Send mail as** o un alias Google Workspace, come `sales@example.com`;
- un indirizzo plus come `me+invoices@gmail.com`. Un indirizzo plus corrisponde solo a se stesso: `me@gmail.com` non corrisponde alla posta inviata a `me+invoices@gmail.com`, e viceversa.

## Dopo l'avvio dell'esecuzione

| `gmailAfterAction` | Effetto in Gmail |
|--------------------|-----------------|
| `none` | Nulla. L'email resta com'è (predefinito) |
| `markRead` | Contrassegna l'email come letta |
| `archive` | La rimuove dalla casella di posta |
| `markReadAndArchive` | Entrambe le operazioni |
| `trash` | La sposta nel Cestino, dove Gmail la conserva per 30 giorni |

Heym applica l'azione una volta avviata l'esecuzione dell'email, qualunque sia l'esito dell'esecuzione, anche quando l'esecuzione attende una revisione umana o viene eseguita su un'altra [istanza](../reference/cluster.md). Se l'esecuzione non è potuta partire affatto, l'email viene lasciata com'è. Un'azione rifiutata da Gmail viene registrata e l'email successiva viene comunque eseguita. Heym non elimina mai la posta in modo permanente.

Un trigger la cui azione sposta l'email fuori dalla casella di posta (archivio, Cestino) può far sì che un altro Gmail Trigger sulla stessa casella non la veda, se esegue il polling più tardi. Assegnare a tali workflow lo stesso trigger oppure usare `markRead`.

## Semantica del Trigger

- Il primo polling registra lo stato della casella di posta e **non** riproduce la posta precedente.
- Ogni nuova email avvia un'esecuzione separata con `trigger_source = "gmail"`, al massimo una volta, anche su installazioni multi-worker e multi-istanza.
- Un polling elabora al massimo 50 email; le altre vengono elaborate nel polling successivo.
- Quando la credenziale viene riconnessa a un altro account Google, o Gmail non conserva più la cronologia della casella di posta dall'ultimo polling (dopo circa una settimana di inattività), il trigger registra nuovamente lo stato della casella senza avviare esecuzioni.
- Disattivare e riattivare il trigger riparte dalla casella di posta così com'è in quel momento.

## Campi di output

Il payload `email` ha gli stessi campi dell'[IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), senza l'`uid` di IMAP, più:

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.email.id` | ID del messaggio Gmail |
| `$nodeLabel.email.threadId` | ID della conversazione Gmail |
| `$nodeLabel.email.labelIds` | Le etichette Gmail del messaggio, ad esempio `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Anteprima breve del corpo fornita da Gmail |
| `$nodeLabel.attachments` | Un elemento per allegato, nell'ordine dell'email |
| `$nodeLabel.file_ids` | ID file di Drive degli allegati salvati; `[]` quando l'opzione è disattivata |
| `$nodeLabel.triggered_at` | Timestamp ISO dell'esecuzione del workflow |

## Allegati in Heym Drive

**Download attachments to Drive** funziona come nell'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): gli stessi campi degli elementi `attachments` e gli stessi valori `skipped_reason`, al massimo 10 allegati per email, ciascuno entro il limite di dimensione dei file di Drive. Heym recupera nuovamente l'email tramite il suo ID Gmail durante l'esecuzione, quindi un'email spostata nel Cestino dall'azione successiva all'esecuzione può ancora essere letta. Queste esecuzioni restano sull'[istanza main](../reference/cluster.md), dove risiedono i file di Drive.

## Workflow di esempio

**Casella di posta Primary → riepilogo → contrassegna come letta**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etichetta `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** messaggio utente: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etichetta Invoice → leggere i PDF → archiviare**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etichetta `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** messaggio utente: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Note

- Utilizzare l'[IMAP Trigger](./imap-trigger-node.md) per provider di posta diversi da Gmail.
- Il contenuto degli allegati non entra mai nell'input del workflow né nella cronologia delle esecuzioni; solo i metadati vengono inclusi.
- Un workflow che monitora `sent` e invia anche email tramite lo stesso account avvia di nuovo se stesso. Filtrare prima per destinatario o oggetto.

## Correlati

- [Triggers](../reference/triggers.md): ogni punto di ingresso del workflow
- [Integrazioni di terze parti](../reference/integrations.md#gmail-oauth2): configurazione della credenziale Gmail
- [Condivisione delle credenziali](../reference/credentials-sharing.md#gmail-mailbox-access): cosa consente la condivisione di una credenziale Gmail
- [Gmail Send](./gmail-send-node.md): rispondere dallo stesso account Gmail
- [Send Email](./send-email-node.md): rispondere o inoltrare la posta in arrivo tramite SMTP
