# Outlook Send

Nodul **Outlook Send** trimite un email dintr-o căsuță poștală Outlook.com sau Microsoft 365 (de serviciu sau școlară) prin Microsoft Graph. Dispune de toate câmpurile nodului [Trimitere Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body și atașamente Drive) și utilizează aceeași acreditare `outlook` ca și [Outlook Trigger](./outlook-trigger-node.md). Microsoft retrage autentificarea prin parolă pentru SMTP, așa că aceasta este modalitatea de a trimite dintr-o căsuță poștală Microsoft. Emailul trimis apare în **Sent Items** al căsuței poștale.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 1 |
| Ieșiri | 1 |
| Ieșire | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `credentialId` | UUID | Acreditare `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Opțional. O altă adresă de la care să trimiteți: un alias al contului sau o căsuță poștală partajată în numele căreia poate trimite. Dacă este lăsat gol, trimiterea se face din contul autentificat |
| `to` | expression | Destinatar(i). Separați prin virgulă pentru mai mulți; un nume între ghilimele precum `"Doe, John" <john@example.com>` contează ca un singur destinatar |
| `cc` | expression | Destinatar(i) în copie (carbon-copy) |
| `bcc` | expression | Destinatar(i) în copie ascunsă (blind carbon-copy). Ascunși de ceilalți destinatari |
| `subject` | expression | Subiectul emailului |
| `emailBody` | expression | Corpul emailului. Un corp cu etichete HTML precum `<p>`, `<div>`, `<table>` sau `<br>` este trimis ca HTML, orice altceva ca text |
| `attachments` | expression | ID-uri de fișiere [Drive](./drive-node.md) separate prin virgulă pentru atașare. Pot fi atașate doar fișierele deținute de proprietarul workflow-ului sau partajate cu una dintre echipele acestuia |

Un câmp Subject sau Body gol rămâne gol. Fiecare câmp text acceptă expresii `$`, iar fiecare poate fi lăsat în sarcina unui [Agent](./agent-node.md) atunci când nodul este atașat ca instrument.

## Ghid de configurare

1. Creați o acreditare `outlook` conform [configurării Outlook Trigger](./outlook-trigger-node.md#setup-guide). Trimiterea necesită permisiunea delegată Microsoft Graph `Mail.Send` alături de `Mail.ReadWrite`, `User.Read` și `offline_access`.
2. Trageți **Outlook Send** pe canvas și selectați acreditarea.
3. Lăsați **From** gol pentru a trimite din numele contului sau introduceți o altă adresă. Adresele proprii ale contului sunt afișate sub câmp.
4. Completați **To**, **Subject** și **Body** și, opțional, **Cc**, **Bcc** și **Attachments**.

### Acreditări conectate înainte de Outlook Send

O acreditare Outlook conectată înainte de existența acestui nod a primit doar `Mail.ReadWrite`, care nu poate trimite. Trigger-ele sale continuă să funcționeze. Pentru a trimite cu ea, adăugați `Mail.Send` la permisiunile API ale aplicației, apoi deschideți acreditarea în **Credentials** și faceți clic din nou pe **Connect**. Până atunci nodul afișează un memento sub acreditare, iar o rulare eșuează înainte de trimitere.

### Exchange Server (on-premises)

O acreditare `outlook` care se autentifică la Exchange Server propriu al unei organizații trimite prin Exchange Web Services și păstrează o copie în Sent Items. Nu este implicată nicio permisiune `Mail.Send` sau reconectare; consultați [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises).

## Adresa expeditorului

Exchange decide cine poate trimite de la ce adresă. Trimiterea de la un alias funcționează când organizația o permite, iar trimiterea dintr-o căsuță poștală partajată necesită permisiunea **Send As** asupra acelei căsuțe poștale. Când Microsoft refuză adresa From, nodul eșuează cu motivul furnizat de Microsoft.

## Exemplu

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

- Atașamentele mari (3 MB și mai mult) sunt încărcate în părți, astfel încât un mesaj poate fi la fel de mare cât permite căsuța poștală (35 MB implicit în Microsoft 365).
- O rulare cu atașamente rulează pe instanța principală a unui cluster, unde sunt stocate fișierele Drive. Fără atașamente, poate rula pe orice instanță.
- Utilizați [Trimitere Email](./send-email-node.md) pentru alți furnizori de email.

## Resurse conexe

- [Outlook Trigger](./outlook-trigger-node.md): porniți un workflow la un email Outlook nou
- [Gmail Send](./gmail-send-node.md): același nod pentru Gmail
- [Trimitere Email](./send-email-node.md): trimitere prin orice server SMTP
- [Integrări terțe](../reference/integrations.md#outlook-mail-oauth2): configurarea acreditării Outlook
- [Partajarea Acreditărilor](../reference/credentials-sharing.md#outlook-mailbox-access): ce permite partajarea unei acreditări Outlook
