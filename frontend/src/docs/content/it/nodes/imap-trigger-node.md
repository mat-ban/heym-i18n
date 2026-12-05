# IMAP Trigger

Il nodo **IMAP Trigger** esegue il polling di una casella di posta elettronica a intervalli fissi e avvia un workflow una volta per ogni nuovo messaggio rilevato. Si tratta di un nodo trigger a input zero, progettato per l'automazione della posta in entrata, come la gestione delle richieste di supporto, il monitoraggio delle caselle condivise e le caselle di approvazione.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 0 |
| Output | 1 |
| Output | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale `imap` contenente server, login, casella di posta e impostazioni SSL |
| `pollIntervalMinutes` | Integer | Frequenza con cui Heym controlla la casella di posta per nuove email |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Salva ogni allegato nel Heym Drive del proprietario del workflow durante l'esecuzione. Disattivato per impostazione predefinita |

## Guida alla configurazione

### 1. Creare una credenziale `imap`

1. Accedere a **Settings → Credentials → New Credential**
2. Selezionare il tipo **IMAP Email Inbox**
3. Inserire:
   - **IMAP Host** (ad esempio `imap.gmail.com`)
   - **IMAP Port** (`993` per SSL/TLS sulla maggior parte dei provider)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** opzionale (predefinito: `INBOX`)
4. Lasciare abilitata l'opzione **Use SSL / TLS**, a meno che il server di posta richieda esplicitamente IMAP senza SSL
5. Salvare la credenziale

### 2. Aggiungere il nodo al workflow

1. Trascinare **IMAP Trigger** sul canvas
2. Selezionare il nodo per aprire il pannello Properties
3. Scegliere la credenziale `imap`
4. Impostare **Poll Interval (Minutes)** con un valore intero come `1`, `5` o `15`
5. Attivare **Download attachments to Drive** quando un nodo successivo ha bisogno dei file allegati, non solo dei loro nomi

## Semantica del trigger

- Il primo polling stabilisce una baseline del contenuto attuale della casella di posta e **non** riproduce le email precedenti.
- I polling successivi attivano il workflow una volta per ogni messaggio il cui IMAP UID è più recente del cursore salvato.
- Se il `UIDVALIDITY` della casella di posta cambia, Heym reimposta il cursore ed esegue nuovamente la baseline per evitare elaborazioni duplicate.
- Puntare il trigger a una casella di posta diversa (credenziale, host, nome utente o cartella) stabilisce una nuova baseline, così i messaggi esistenti in quella casella non vengono eseguiti.
- Ogni nuova email avvia una esecuzione separata del workflow con `trigger_source = "imap"`.

## Campi di output

Dopo l'attivazione del nodo, i nodi a valle possono accedere a:

| Espressione | Descrizione |
|------------|-------------|
| `$nodeLabel.email` | Payload completo dell'email analizzata |
| `$nodeLabel.email.subject` | Oggetto decodificato |
| `$nodeLabel.email.from` | Header `From` grezzo |
| `$nodeLabel.email.fromAddresses` | Elenco dei mittenti analizzato |
| `$nodeLabel.email.toAddresses` | Elenco dei destinatari analizzato |
| `$nodeLabel.email.ccAddresses` | Elenco CC analizzato |
| `$nodeLabel.email.replyToAddresses` | Elenco reply-to analizzato |
| `$nodeLabel.email.text` | Corpo in testo semplice |
| `$nodeLabel.email.html` | Corpo HTML |
| `$nodeLabel.email.attachments` | Array di metadati degli allegati (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Oggetto degli header decodificato |
| `$nodeLabel.email.uid` | IMAP UID per deduplicazione o logging |
| `$nodeLabel.attachments` | Un elemento per allegato, nell'ordine dell'email (vedi sotto) |
| `$nodeLabel.file_ids` | ID file Drive degli allegati salvati; `[]` quando l'opzione è disattivata |
| `$nodeLabel.triggered_at` | Timestamp ISO per l'esecuzione del workflow |

## Allegati in Heym Drive

Con **Download attachments to Drive** attivo, ogni allegato viene salvato nel [Drive](../tabs/drive-tab.md) del proprietario del workflow, con l'IMAP Trigger come origine. Ogni elemento di `$nodeLabel.attachments` contiene:

| Campo | Descrizione |
|-------|-------------|
| `id` | ID file Drive, oppure `null` quando il file non è stato salvato |
| `filename` | Nome del file allegato |
| `content_type` | Tipo MIME, ad esempio `application/pdf` |
| `size_bytes` | Dimensione in byte |
| `download_url` | Link di download Drive, oppure `null` quando il file non è stato salvato |
| `skipped_reason` | `null` per un file salvato, altrimenti `too_large`, `too_many` o `unavailable` |

`$nodeLabel.file_ids` ha la stessa forma dei `file_ids` del nodo Slack. Inserirlo in un messaggio utente di un nodo [Agent](./agent-node.md) e l'agente apre i file con l'analisi dei file, oppure passarlo a un nodo [Converter](./converter-node.md) o [Drive](./drive-node.md).

Con l'opzione disattivata, `$nodeLabel.attachments` contiene gli stessi metadati di `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), così le espressioni che leggono `attachments` funzionano in entrambi i modi. `email.attachments` non cambia mai.

**Limiti:**

- Un allegato più grande del limite di dimensione dei file di Drive viene saltato con `too_large`; gli altri vengono comunque salvati.
- Vengono salvati al massimo 10 allegati per email. Gli altri sono elencati con `too_many`.
- Heym recupera di nuovo l'email all'avvio dell'esecuzione. Se è stata eliminata o spostata, o la casella è stata ricostruita (`UIDVALIDITY` cambiato), non viene salvato nulla e ogni elemento è `unavailable`. L'esecuzione continua con il testo dell'email.
- Un errore di archiviazione, come un disco pieno, fa fallire il passo e non lascia file parziali.
- L'email resta non letta: Heym apre la casella in sola lettura.
- Queste esecuzioni restano sull'[istanza principale](../reference/cluster.md), dove si trovano i file Drive.

## Workflow di esempio

**Email di supporto in entrata → riepilogo → instradamento**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** etichetta: `supportInbox`
- **LLM** messaggio utente: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Casella fatture → leggere il PDF → registrarlo**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Etichetta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** attivo
- Messaggio utente **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** inserisce una riga per fattura

## Note

- Molti provider richiedono una **password per app** per l'accesso IMAP invece della password dell'account principale.
- Il contenuto degli allegati non viene mai inserito nell'input del workflow né nella cronologia di esecuzione; solo i metadati. Attivare **Download attachments to Drive** per lavorare con i file stessi.
- Le immagini incorporate con un nome file, come un logo di firma, contano come allegati.
- Usare [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [DataTable](./datatable-node.md) a valle per instradare o registrare le nuove email.

## Correlati

- [Triggers](../reference/triggers.md) – Panoramica di tutti i punti di ingresso del workflow
- [Third-Party Integrations](../reference/integrations.md) – Configurazione della credenziale IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Aggiungere e gestire le credenziali `imap`
- [Send Email](./send-email-node.md) – Rispondere o inoltrare i messaggi in entrata
