# Gmail Send

Il nodo **Gmail Send** invia un'email da un account Gmail o Google Workspace tramite l'API di Gmail, con la stessa credenziale `gmail` del [Gmail Trigger](./gmail-trigger-node.md). Dispone di tutti i campi del nodo [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body e allegati di Drive) e non richiede la configurazione di alcun App Password né di un server SMTP. L'email inviata appare nei messaggi **Sent** dell'account.

## Panoramica

| Proprietà | Valore |
|----------|-------|
| Input | 1 |
| Output | 1 |
| Output | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametri

| Parametro | Tipo | Descrizione |
|-----------|------|-------------|
| `credentialId` | UUID | Credenziale `gmail` (Google OAuth) |
| `fromAddress` | expression | Facoltativo. Uno degli indirizzi **Send mail as** dell'account. Se vuoto, l'invio avviene come l'account, con il nome che Gmail mostra per esso |
| `to` | expression | Destinatario/i. Separati da virgole per più destinatari; un nome tra virgolette come `"Doe, John" <john@example.com>` conta come uno solo |
| `cc` | expression | Destinatario/i in copia conoscenza |
| `bcc` | expression | Destinatario/i in copia conoscenza nascosta. Nascosti agli altri destinatari |
| `subject` | expression | Oggetto dell'email |
| `emailBody` | expression | Corpo dell'email. Un corpo con tag HTML come `<p>`, `<div>`, `<table>` o `<br>` viene inviato come HTML con un'alternativa in testo semplice |
| `attachments` | expression | ID file di [Drive](./drive-node.md) separati da virgole da allegare. È possibile allegare solo i file di proprietà del proprietario del workflow o condivisi con uno dei suoi team |

Un Subject o un Body vuoto resta vuoto. Ogni campo di testo accetta espressioni `$` e ciascuno può essere affidato a un [Agent](./agent-node.md) quando il nodo è collegato come strumento.

## Guida alla configurazione

1. Creare una credenziale `gmail` come descritto nella [configurazione del Gmail Trigger](./gmail-trigger-node.md#setup-guide). La stessa credenziale legge e invia la posta: `gmail.modify` copre entrambe le operazioni, quindi una credenziale che esegue già un Gmail Trigger può inviare senza riconnettersi.
2. Trascinare **Gmail Send** sul canvas e selezionare la credenziale.
3. Lasciare **From** vuoto per inviare come l'account, oppure fare clic su uno degli indirizzi dell'account mostrati sotto il campo. L'elenco contiene l'indirizzo principale e gli alias **Send mail as** configurati nelle impostazioni di Gmail.
4. Compilare **To**, **Subject** e **Body** e, facoltativamente, **Cc**, **Bcc** e **Attachments**.

## Indirizzo mittente

Gmail invia solo come un indirizzo posseduto dall'account: il suo indirizzo principale o un alias **Send mail as** verificato. Quando **From** indica qualsiasi altro indirizzo, il nodo fallisce con un errore chiaro prima di inviare qualsiasi cosa, invece che Gmail invii silenziosamente dall'indirizzo principale.

## Esempio

Rispondere a un'email con cui un Gmail Trigger etichettato `supportGmail` ha avviato l'esecuzione:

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

## Note

- Gmail accetta messaggi fino a 35 MB, allegati inclusi.
- `message_id` e `thread_id` sono gli ID Gmail dell'email inviata, per un nodo successivo che la etichetti o la cerchi.
- Un'esecuzione con allegati viene eseguita sull'istanza main di un cluster, dove sono memorizzati i file di Drive. Senza allegati può essere eseguita su qualsiasi istanza.
- Utilizzare [Send Email](./send-email-node.md) per altri provider di posta.

## Correlati

- [Gmail Trigger](./gmail-trigger-node.md): avviare un workflow su una nuova email di Gmail
- [Outlook Send](./outlook-send-node.md): lo stesso nodo per Outlook e Microsoft 365
- [Send Email](./send-email-node.md): inviare tramite qualsiasi server SMTP
- [Integrazioni di terze parti](../reference/integrations.md#gmail-oauth2): configurazione della credenziale Gmail
- [Condivisione delle credenziali](../reference/credentials-sharing.md#gmail-mailbox-access): cosa consente la condivisione di una credenziale Gmail
