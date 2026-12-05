# Gmail Send

Nodul **Gmail Send** trimite un email dintr-un cont Gmail sau Google Workspace prin Gmail API, cu aceeași acreditare `gmail` ca și [Gmail Trigger](./gmail-trigger-node.md). Dispune de toate câmpurile nodului [Trimitere Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body și atașamente Drive) și nu necesită configurarea unui App Password sau a unui server SMTP. Emailul trimis apare în căsuța **Sent** a contului.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 1 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare `gmail` (Google OAuth) |
| `fromAddress` | expression | Opțional. Una dintre adresele **Send mail as** ale contului. Dacă este lăsat gol, trimiterea se face din numele contului, cu numele pe care Gmail îl afișează pentru acesta |
| `to` | expression | Destinatar(i). Separați prin virgulă pentru mai mulți; un nume între ghilimele precum `"Doe, John" <john@example.com>` contează ca un singur destinatar |
| `cc` | expression | Destinatar(i) în copie (carbon-copy) |
| `bcc` | expression | Destinatar(i) în copie ascunsă (blind carbon-copy). Ascunși de ceilalți destinatari |
| `subject` | expression | Subiectul emailului |
| `emailBody` | expression | Corpul emailului. Un corp cu etichete HTML precum `<p>`, `<div>`, `<table>` sau `<br>` este trimis ca HTML, cu o alternativă în text simplu |
| `attachments` | expression | ID-uri de fișiere [Drive](./drive-node.md) separate prin virgulă pentru atașare. Pot fi atașate doar fișierele deținute de proprietarul workflow-ului sau partajate cu una dintre echipele acestuia |

Un câmp Subject sau Body gol rămâne gol. Fiecare câmp text acceptă expresii `$`, iar fiecare poate fi lăsat în sarcina unui [Agent](./agent-node.md) atunci când nodul este atașat ca instrument.

## Ghid de configurare

1. Creați o acreditare `gmail` conform [configurării Gmail Trigger](./gmail-trigger-node.md#setup-guide). Aceeași acreditare citește și trimite emailuri: `gmail.modify` le acoperă pe ambele, astfel încât o acreditare care rulează deja un Gmail Trigger poate trimite fără reconectare.
2. Trageți **Gmail Send** pe canvas și selectați acreditarea.
3. Lăsați **From** gol pentru a trimite din numele contului sau faceți clic pe una dintre adresele contului afișate sub el. Lista conține adresa principală și aliasurile **Send mail as** configurate în setările Gmail.
4. Completați **To**, **Subject** și **Body** și, opțional, **Cc**, **Bcc** și **Attachments**.

## Adresa expeditorului

Gmail trimite doar de la o adresă pe care o deține contul: adresa sa principală sau un alias **Send mail as** verificat. Dacă **From** indică orice altă adresă, nodul eșuează cu o eroare clară înainte de a trimite ceva, în loc ca Gmail să trimită în mod silențios de la adresa principală.

## Exemplu

Răspundeți unui email cu care un Gmail Trigger etichetat `supportGmail` a pornit rularea:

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

- Gmail acceptă mesaje de până la 35 MB, inclusiv atașamentele.
- `message_id` și `thread_id` sunt ID-urile Gmail pentru emailul trimis, pentru un nod ulterior care îl etichetează sau îl caută.
- O rulare cu atașamente rulează pe instanța principală a unui cluster, unde sunt stocate fișierele Drive. Fără atașamente, poate rula pe orice instanță.
- Utilizați [Trimitere Email](./send-email-node.md) pentru alți furnizori de email.

## Resurse conexe

- [Gmail Trigger](./gmail-trigger-node.md): porniți un workflow la un email Gmail nou
- [Outlook Send](./outlook-send-node.md): același nod pentru Outlook și Microsoft 365
- [Trimitere Email](./send-email-node.md): trimitere prin orice server SMTP
- [Integrări terțe](../reference/integrations.md#gmail-oauth2): configurarea acreditării Gmail
- [Partajarea Acreditărilor](../reference/credentials-sharing.md#gmail-mailbox-access): ce permite partajarea unei acreditări Gmail
