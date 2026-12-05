# Gmail Send

Ο κόμβος **Gmail Send** στέλνει email από λογαριασμό Gmail ή Google Workspace μέσω του Gmail API, με το ίδιο διαπιστευτήριο `gmail` όπως το [Gmail Trigger](./gmail-trigger-node.md). Διαθέτει κάθε πεδίο του κόμβου [Αποστολή Email](./send-email-node.md) (Προς, Cc, Bcc, Θέμα, Σώμα και συνημμένα Drive), και δεν χρειάζεται App Password ή διακομιστής SMTP για ρύθμιση. Το απεσταλμένο email εμφανίζεται στα **Sent** του λογαριασμού.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 1 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο `gmail` (Google OAuth) |
| `fromAddress` | expression | Προαιρετικό. Μία από τις διευθύνσεις **Send mail as** του λογαριασμού. Κενό σημαίνει αποστολή ως ο λογαριασμός, με το όνομα που εμφανίζει το Gmail γι' αυτόν |
| `to` | expression | Παραλήπτης(-ες). Διαχωρισμένοι με κόμμα για πολλούς· ένα όνομα σε εισαγωγικά όπως `"Doe, John" <john@example.com>` μετράει ως ένας |
| `cc` | expression | Παραλήπτης(-ες) με κοινοποίηση (carbon-copy) |
| `bcc` | expression | Παραλήπτης(-ες) με κρυφή κοινοποίηση (blind carbon-copy). Κρυμμένοι από τους άλλους παραλήπτες |
| `subject` | expression | Θέμα email |
| `emailBody` | expression | Σώμα email. Σώμα με HTML tags όπως `<p>`, `<div>`, `<table>` ή `<br>` αποστέλλεται ως HTML με εναλλακτικό απλό κείμενο |
| `attachments` | expression | IDs αρχείων [Drive](./drive-node.md), διαχωρισμένα με κόμμα, προς επισύναψη. Μόνο αρχεία που ανήκουν στον κάτοχο του workflow ή είναι κοινόχρηστα με μία από τις ομάδες του μπορούν να επισυναφθούν |

Ένα κενό **Subject** ή **Body** παραμένει κενό. Κάθε πεδίο κειμένου δέχεται εκφράσεις `$`, και κάθε ένα μπορεί να ανατεθεί σε έναν [Agent](./agent-node.md) όταν ο κόμβος επισυνάπτεται ως εργαλείο.

## Οδηγός Ρύθμισης

1. Δημιουργήστε ένα διαπιστευτήριο `gmail` όπως περιγράφεται στην [ενότητα ρύθμισης του Gmail Trigger](./gmail-trigger-node.md#setup-guide). Το ίδιο διαπιστευτήριο διαβάζει και στέλνει email: το `gmail.modify` καλύπτει και τα δύο, οπότε ένα διαπιστευτήριο που εκτελεί ήδη Gmail Trigger μπορεί να στείλει χωρίς επανασύνδεση.
2. Σύρετε το **Gmail Send** στον καμβά και επιλέξτε το διαπιστευτήριο.
3. Αφήστε το **From** κενό για αποστολή ως ο λογαριασμός, ή κάντε κλικ σε μία από τις διευθύνσεις του λογαριασμού που εμφανίζονται κάτω από αυτό. Η λίστα περιέχει την κύρια διεύθυνση και τα ψευδώνυμα **Send mail as** που έχουν ρυθμιστεί στις ρυθμίσεις του Gmail.
4. Συμπληρώστε τα **To**, **Subject** και **Body**, και προαιρετικά τα **Cc**, **Bcc** και **Attachments**.

## Διεύθυνση Αποστολέα

Το Gmail στέλνει μόνο ως διεύθυνση που ανήκει στον λογαριασμό: την κύρια διεύθυνσή του ή ένα επαληθευμένο ψευδώνυμο **Send mail as**. Όταν το **From** ονομάζει οποιαδήποτε άλλη διεύθυνση, ο κόμβος αποτυγχάνει με σαφές σφάλμα πριν σταλεί οτιδήποτε, αντί να στέλνει το Gmail ήσυχα από την κύρια διεύθυνση.

## Παράδειγμα

Απαντήστε σε ένα email με το οποίο ένα Gmail Trigger με ετικέτα `supportGmail` ξεκίνησε την εκτέλεση:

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

## Σημειώσεις

- Το Gmail δέχεται μηνύματα έως 35 MB, συμπεριλαμβανομένων των συνημμένων.
- Τα `message_id` και `thread_id` είναι τα ids του Gmail για το απεσταλμένο email, για έναν μεταγενέστερο κόμβο που θα το επισημάνει ή θα το αναζητήσει.
- Μια εκτέλεση με συνημμένα εκτελείται στο κύριο instance ενός cluster, όπου αποθηκεύονται τα αρχεία Drive. Χωρίς συνημμένα μπορεί να εκτελεστεί σε οποιοδήποτε instance.
- Χρησιμοποιήστε την [Αποστολή Email](./send-email-node.md) για άλλους παρόχους email.

## Σχετικά

- [Gmail Trigger](./gmail-trigger-node.md): εκκίνηση workflow σε νέο email Gmail
- [Outlook Send](./outlook-send-node.md): ο ίδιος κόμβος για Outlook και Microsoft 365
- [Αποστολή Email](./send-email-node.md): αποστολή μέσω οποιουδήποτε διακομιστή SMTP
- [Ενσωματώσεις Τρίτων](../reference/integrations.md#gmail-oauth2): ρύθμιση διαπιστευτηρίου Gmail
- [Κοινοποίηση Διαπιστευτηρίων](../reference/credentials-sharing.md#gmail-mailbox-access): τι επιτρέπει η κοινοποίηση ενός διαπιστευτηρίου Gmail
