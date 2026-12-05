# Outlook Send

Ο κόμβος **Outlook Send** στέλνει email από γραμματοκιβώτιο Outlook.com ή Microsoft 365 (εργασίας ή σχολείου) μέσω του Microsoft Graph. Διαθέτει κάθε πεδίο του κόμβου [Αποστολή Email](./send-email-node.md) (Προς, Cc, Bcc, Θέμα, Σώμα και συνημμένα Drive) και χρησιμοποιεί το ίδιο διαπιστευτήριο `outlook` όπως το [Outlook Trigger](./outlook-trigger-node.md). Η Microsoft καταργεί τη σύνδεση με κωδικό πρόσβασης για SMTP, επομένως αυτός είναι ο τρόπος αποστολής από γραμματοκιβώτιο Microsoft. Το απεσταλμένο email εμφανίζεται στα **Sent Items** του γραμματοκιβωτίου.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 1 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Προαιρετικό. Άλλη διεύθυνση για αποστολή: ένα ψευδώνυμο του λογαριασμού ή ένα κοινόχρηστο γραμματοκιβώτιο από το οποίο επιτρέπεται η αποστολή. Κενό σημαίνει αποστολή ως ο συνδεδεμένος λογαριασμός |
| `to` | expression | Παραλήπτης(-ες). Διαχωρισμένοι με κόμμα για πολλούς· ένα όνομα σε εισαγωγικά όπως `"Doe, John" <john@example.com>` μετράει ως ένας |
| `cc` | expression | Παραλήπτης(-ες) με κοινοποίηση (carbon-copy) |
| `bcc` | expression | Παραλήπτης(-ες) με κρυφή κοινοποίηση (blind carbon-copy). Κρυμμένοι από τους άλλους παραλήπτες |
| `subject` | expression | Θέμα email |
| `emailBody` | expression | Σώμα email. Σώμα με HTML tags όπως `<p>`, `<div>`, `<table>` ή `<br>` αποστέλλεται ως HTML, οτιδήποτε άλλο ως κείμενο |
| `attachments` | expression | IDs αρχείων [Drive](./drive-node.md), διαχωρισμένα με κόμμα, προς επισύναψη. Μόνο αρχεία που ανήκουν στον κάτοχο του workflow ή είναι κοινόχρηστα με μία από τις ομάδες του μπορούν να επισυναφθούν |

Ένα κενό **Subject** ή **Body** παραμένει κενό. Κάθε πεδίο κειμένου δέχεται εκφράσεις `$`, και κάθε ένα μπορεί να ανατεθεί σε έναν [Agent](./agent-node.md) όταν ο κόμβος επισυνάπτεται ως εργαλείο.

## Οδηγός Ρύθμισης

1. Δημιουργήστε ένα διαπιστευτήριο `outlook` όπως περιγράφεται στην [ενότητα ρύθμισης του Outlook Trigger](./outlook-trigger-node.md#setup-guide). Η αποστολή απαιτεί τη delegated άδεια `Mail.Send` του Microsoft Graph μαζί με τα `Mail.ReadWrite`, `User.Read` και `offline_access`.
2. Σύρετε το **Outlook Send** στον καμβά και επιλέξτε το διαπιστευτήριο.
3. Αφήστε το **From** κενό για αποστολή ως ο λογαριασμός, ή εισαγάγετε άλλη διεύθυνση. Οι διευθύνσεις του ίδιου του λογαριασμού εμφανίζονται κάτω από το πεδίο.
4. Συμπληρώστε τα **To**, **Subject** και **Body**, και προαιρετικά τα **Cc**, **Bcc** και **Attachments**.

### Διαπιστευτήρια που συνδέθηκαν πριν από το Outlook Send

Ένα διαπιστευτήριο Outlook που συνδέθηκε πριν υπάρξει αυτός ο κόμβος είχε λάβει μόνο `Mail.ReadWrite`, το οποίο δεν μπορεί να στείλει. Τα triggers του συνεχίζουν να λειτουργούν. Για αποστολή με αυτό, προσθέστε το `Mail.Send` στις άδειες API της εφαρμογής, στη συνέχεια ανοίξτε το διαπιστευτήριο στα **Credentials** και κάντε ξανά κλικ στο **Connect**. Μέχρι τότε, ο κόμβος εμφανίζει μια υπενθύμιση κάτω από το διαπιστευτήριο και μια εκτέλεση αποτυγχάνει πριν από την αποστολή.

### Exchange Server (on-premises)

Ένα διαπιστευτήριο `outlook` που συνδέεται με τον δικό του Exchange Server ενός οργανισμού στέλνει μέσω Exchange Web Services και διατηρεί αντίγραφο στα Sent Items. Δεν απαιτείται άδεια `Mail.Send` ή επανασύνδεση· δείτε [σύνδεση με Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Διεύθυνση Αποστολέα

Το Exchange αποφασίζει ποιος μπορεί να στείλει ως ποια διεύθυνση. Η αποστολή από ψευδώνυμο λειτουργεί όταν το επιτρέπει ο οργανισμός, και η αποστολή από κοινόχρηστο γραμματοκιβώτιο απαιτεί άδεια **Send As** σε αυτό το γραμματοκιβώτιο. Όταν η Microsoft απορρίπτει τη διεύθυνση From, ο κόμβος αποτυγχάνει με τον λόγο της Microsoft.

## Παράδειγμα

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

## Σημειώσεις

- Τα μεγάλα συνημμένα (3 MB και άνω) ανεβαίνουν σε μέρη, οπότε ένα μήνυμα μπορεί να είναι τόσο μεγάλο όσο επιτρέπει το γραμματοκιβώτιο (35 MB από προεπιλογή στο Microsoft 365).
- Μια εκτέλεση με συνημμένα εκτελείται στο κύριο instance ενός cluster, όπου αποθηκεύονται τα αρχεία Drive. Χωρίς συνημμένα μπορεί να εκτελεστεί σε οποιοδήποτε instance.
- Χρησιμοποιήστε την [Αποστολή Email](./send-email-node.md) για άλλους παρόχους email.

## Σχετικά

- [Outlook Trigger](./outlook-trigger-node.md): εκκίνηση workflow σε νέο email Outlook
- [Gmail Send](./gmail-send-node.md): ο ίδιος κόμβος για Gmail
- [Αποστολή Email](./send-email-node.md): αποστολή μέσω οποιουδήποτε διακομιστή SMTP
- [Ενσωματώσεις Τρίτων](../reference/integrations.md#outlook-mail-oauth2): ρύθμιση διαπιστευτηρίου Outlook
- [Κοινοποίηση Διαπιστευτηρίων](../reference/credentials-sharing.md#outlook-mailbox-access): τι επιτρέπει η κοινοποίηση ενός διαπιστευτηρίου Outlook
