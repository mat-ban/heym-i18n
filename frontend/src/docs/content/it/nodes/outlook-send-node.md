# Outlook Send

Il nodo **Outlook Send** invia un'email da una casella di posta Outlook.com o Microsoft 365 (aziendale o scolastica) tramite Microsoft Graph. Dispone di tutti i campi del nodo [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body e allegati di Drive) e utilizza la stessa credenziale `outlook` dell'[Outlook Trigger](./outlook-trigger-node.md). Microsoft sta ritirando l'accesso con password per SMTP, quindi questo è il modo per inviare da una casella di posta Microsoft. L'email inviata appare nei **Sent Items** della casella di posta.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Facoltativo. Un altro indirizzo da cui inviare: un alias dell'account o una casella condivisa dalla quale può inviare. Se vuoto, l'invio avviene come l'account connesso |
| `to` | expression | Destinatario/i. Separati da virgole per più destinatari; un nome tra virgolette come `"Doe, John" <john@example.com>` conta come uno solo |
| `cc` | expression | Destinatario/i in copia conoscenza |
| `bcc` | expression | Destinatario/i in copia conoscenza nascosta. Nascosti agli altri destinatari |
| `subject` | expression | Oggetto dell'email |
| `emailBody` | expression | Corpo dell'email. Un corpo con tag HTML come `<p>`, `<div>`, `<table>` o `<br>` viene inviato come HTML, qualsiasi altro contenuto come testo |
| `attachments` | expression | ID file di [Drive](./drive-node.md) separati da virgole da allegare. È possibile allegare solo i file di proprietà del proprietario del workflow o condivisi con uno dei suoi team |

Un Subject o un Body vuoto resta vuoto. Ogni campo di testo accetta espressioni `$` e ciascuno può essere affidato a un [Agent](./agent-node.md) quando il nodo è collegato come strumento.

## Guida alla configurazione

1. Creare una credenziale `outlook` come descritto nella [configurazione dell'Outlook Trigger](./outlook-trigger-node.md#setup-guide). L'invio richiede l'autorizzazione delegata di Microsoft Graph `Mail.Send` accanto a `Mail.ReadWrite`, `User.Read` e `offline_access`.
2. Trascinare **Outlook Send** sul canvas e selezionare la credenziale.
3. Lasciare **From** vuoto per inviare come l'account, oppure inserire un altro indirizzo. Gli indirizzi dell'account stesso sono mostrati sotto il campo.
4. Compilare **To**, **Subject** e **Body** e, facoltativamente, **Cc**, **Bcc** e **Attachments**.

### Credenziali connesse prima di Outlook Send

Una credenziale Outlook connessa prima dell'esistenza di questo nodo ha ricevuto solo `Mail.ReadWrite`, che non consente l'invio. I suoi trigger continuano a funzionare. Per inviare con essa, aggiungere `Mail.Send` alle autorizzazioni API dell'app, quindi aprire la credenziale in **Credentials** e fare nuovamente clic su **Connect**. Fino ad allora il nodo mostra un promemoria sotto la credenziale e un'esecuzione fallisce prima dell'invio.

### Exchange Server (locale)

Una credenziale `outlook` che accede all'Exchange Server di un'organizzazione invia tramite Exchange Web Services e conserva una copia in Sent Items. Non sono coinvolti autorizzazioni `Mail.Send` né riconnessioni; consultare [Accesso a Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Indirizzo mittente

Exchange decide chi può inviare come quale indirizzo. L'invio da un alias funziona quando l'organizzazione lo consente, mentre l'invio da una casella condivisa richiede l'autorizzazione **Send As** su quella casella. Quando Microsoft rifiuta l'indirizzo From, il nodo fallisce con il motivo indicato da Microsoft.

## Esempio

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

## Note

- Gli allegati di grandi dimensioni (3 MB e oltre) vengono caricati in parti, quindi un messaggio può essere grande quanto la casella di posta consente (35 MB per impostazione predefinita in Microsoft 365).
- Un'esecuzione con allegati viene eseguita sull'istanza main di un cluster, dove sono memorizzati i file di Drive. Senza allegati può essere eseguita su qualsiasi istanza.
- Utilizzare [Send Email](./send-email-node.md) per altri provider di posta.

## Correlati

- [Outlook Trigger](./outlook-trigger-node.md): avviare un workflow su una nuova email di Outlook
- [Gmail Send](./gmail-send-node.md): lo stesso nodo per Gmail
- [Send Email](./send-email-node.md): inviare tramite qualsiasi server SMTP
- [Integrazioni di terze parti](../reference/integrations.md#outlook-mail-oauth2): configurazione della credenziale Outlook
- [Condivisione delle credenziali](../reference/credentials-sharing.md#outlook-mailbox-access): cosa consente la condivisione di una credenziale Outlook
