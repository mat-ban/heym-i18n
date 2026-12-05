# IMAP Trigger

Ο κόμβος **IMAP Trigger** πραγματοποιεί δημοσκόπηση σε ένα γραμματοκιβώτιο email σε σταθερό διάστημα και εκκινεί ένα workflow μία φορά για κάθε νεοεντοπισμένο μήνυμα. Πρόκειται για έναν trigger node μηδενικής εισόδου, σχεδιασμένο για αυτοματοποίηση εισερχόμενων email, όπως διαλογή αιτημάτων υποστήριξης, παρακολούθηση κοινόχρηστων γραμματοκιβωτίων και γραμματοκιβώτια εγκρίσεων.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 0 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο `imap` που περιέχει server, login, mailbox και ρυθμίσεις SSL |
| `pollIntervalMinutes` | Integer | Πόσο συχνά το Heym ελέγχει το γραμματοκιβώτιο για νέα email |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Αποθηκεύει κάθε συνημμένο στο Heym Drive του κατόχου του workflow κατά την εκτέλεση. Ανενεργό από προεπιλογή |

## Οδηγός Ρύθμισης

### 1. Δημιουργία Διαπιστευτηρίου `imap`

1. Μεταβείτε στις **Settings → Credentials → New Credential**
2. Επιλέξτε τύπο **IMAP Email Inbox**
3. Εισαγάγετε:
   - **IMAP Host** (για παράδειγμα `imap.gmail.com`)
   - **IMAP Port** (`993` για SSL/TLS στους περισσότερους παρόχους)
   - **Username / Email**
   - **Password / App Password**
   - Προαιρετικό **Mailbox** (προεπιλογή: `INBOX`)
4. Αφήστε την επιλογή **Use SSL / TLS** ενεργοποιημένη, εκτός εάν ο mail server σας απαιτεί ρητά IMAP χωρίς SSL
5. Αποθηκεύστε το διαπιστευτήριο

### 2. Προσθήκη του Κόμβου στο Workflow σας

1. Σύρετε τον **IMAP Trigger** στον καμβά
2. Επιλέξτε τον κόμβο για να ανοίξει ο πίνακας Properties
3. Επιλέξτε το διαπιστευτήριο `imap` σας
4. Ορίστε το **Poll Interval (Minutes)** με ακέραια τιμή, όπως `1`, `5` ή `15`
5. Ενεργοποιήστε το **Download attachments to Drive** όταν ένας επόμενος κόμβος χρειάζεται τα συνημμένα αρχεία, όχι μόνο τα ονόματά τους

## Σημασιολογία Trigger

- Η πρώτη δημοσκόπηση καθορίζει μια βάση του τρέχοντος περιεχομένου του γραμματοκιβωτίου και **δεν** αναπαράγει παλαιότερα email.
- Οι επόμενες δημοσκοπήσεις ενεργοποιούν μία φορά ανά μήνυμα του οποίου το IMAP UID είναι νεότερο από τον αποθηκευμένο δείκτη.
- Εάν το `UIDVALIDITY` του γραμματοκιβωτίου αλλάξει, το Heym επαναφέρει τον δείκτη και καθορίζει εκ νέου βάση, για να αποφευχθεί η διπλή επεξεργασία.
- Η στόχευση του trigger σε διαφορετικό γραμματοκιβώτιο (credential, host, όνομα χρήστη ή φάκελος) δημιουργεί νέα βάση, ώστε τα υπάρχοντα μηνύματα σε αυτό το γραμματοκιβώτιο να μην εκτελούνται.
- Κάθε νέο email εκκινεί ξεχωριστή εκτέλεση workflow με `trigger_source = "imap"`.

## Πεδία Εξόδου

Αφού ενεργοποιηθεί ο κόμβος, οι downstream κόμβοι μπορούν να έχουν πρόσβαση σε:

| Έκφραση | Περιγραφή |
|------------|-------------|
| `$nodeLabel.email` | Πλήρες αναλυμένο payload email |
| `$nodeLabel.email.subject` | Αποκωδικοποιημένο θέμα |
| `$nodeLabel.email.from` | Ακατέργαστη κεφαλίδα `From` |
| `$nodeLabel.email.fromAddresses` | Αναλυμένη λίστα αποστολέων |
| `$nodeLabel.email.toAddresses` | Αναλυμένη λίστα παραληπτών |
| `$nodeLabel.email.ccAddresses` | Αναλυμένη λίστα CC |
| `$nodeLabel.email.replyToAddresses` | Αναλυμένη λίστα reply-to |
| `$nodeLabel.email.text` | Σώμα απλού κειμένου |
| `$nodeLabel.email.html` | Σώμα HTML |
| `$nodeLabel.email.attachments` | Πίνακας μεταδεδομένων συνημμένων (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Αποκωδικοποιημένο αντικείμενο κεφαλίδων |
| `$nodeLabel.email.uid` | IMAP UID για αποδιπλοποίηση ή καταγραφή |
| `$nodeLabel.attachments` | Ένα στοιχείο ανά συνημμένο, με τη σειρά του email (δείτε παρακάτω) |
| `$nodeLabel.file_ids` | IDs αρχείων Drive των αποθηκευμένων συνημμένων· `[]` όταν η επιλογή είναι ανενεργή |
| `$nodeLabel.triggered_at` | Χρονική σήμανση ISO για την εκτέλεση του workflow |

## Συνημμένα στο Heym Drive

Με ενεργό το **Download attachments to Drive**, κάθε συνημμένο αποθηκεύεται στο [Drive](../tabs/drive-tab.md) του κατόχου του workflow, με το IMAP Trigger ως πηγή. Κάθε στοιχείο στο `$nodeLabel.attachments` έχει:

| Πεδίο | Περιγραφή |
|-------|-------------|
| `id` | ID αρχείου Drive, ή `null` όταν το αρχείο δεν αποθηκεύτηκε |
| `filename` | Όνομα αρχείου του συνημμένου |
| `content_type` | Τύπος MIME, για παράδειγμα `application/pdf` |
| `size_bytes` | Μέγεθος σε bytes |
| `download_url` | Σύνδεσμος λήψης από το Drive, ή `null` όταν το αρχείο δεν αποθηκεύτηκε |
| `skipped_reason` | `null` για αποθηκευμένο αρχείο, διαφορετικά `too_large`, `too_many` ή `unavailable` |

Το `$nodeLabel.file_ids` έχει την ίδια μορφή με τα `file_ids` του κόμβου Slack. Τοποθετήστε το σε μήνυμα χρήστη ενός κόμβου [Agent](./agent-node.md) και ο agent ανοίγει τα αρχεία με ανάλυση αρχείων, ή περάστε το σε κόμβο [Converter](./converter-node.md) ή [Drive](./drive-node.md).

Με την επιλογή ανενεργή, το `$nodeLabel.attachments` περιέχει τα ίδια μεταδεδομένα με το `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), ώστε οι εκφράσεις που διαβάζουν `attachments` να λειτουργούν και στις δύο λειτουργίες. Το `email.attachments` δεν αλλάζει ποτέ.

**Όρια:**

- Ένα συνημμένο μεγαλύτερο από το όριο μεγέθους αρχείου του Drive παραλείπεται με `too_large`· τα υπόλοιπα αποθηκεύονται κανονικά.
- Αποθηκεύονται το πολύ 10 συνημμένα ανά email. Τα υπόλοιπα καταγράφονται με `too_many`.
- Το Heym ανακτά ξανά το email όταν ξεκινά η εκτέλεση. Αν διαγράφηκε ή μετακινήθηκε, ή ο γραμματοκιβώτιο ξαναχτίστηκε (`UIDVALIDITY` άλλαξε), δεν αποθηκεύεται τίποτα και κάθε στοιχείο είναι `unavailable`. Η εκτέλεση συνεχίζει με το κείμενο του email.
- Ένα σφάλμα αποθήκευσης, όπως γεμάτος δίσκος, αποτυγχάνει το βήμα και δεν αφήνει μερικά αρχεία.
- Το email παραμένει μη αναγνωσμένο: το Heym ανοίγει το γραμματοκιβώτιο μόνο για ανάγνωση.
- Αυτές οι εκτελέσεις παραμένουν στην [κύρια παρουσία](../reference/cluster.md), όπου βρίσκονται τα αρχεία Drive.

## Παράδειγμα Workflow

**Εισερχόμενο email υποστήριξης → σύνοψη → δρομολόγηση**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Ετικέτα **IMAP Trigger**: `supportInbox`
- Μήνυμα χρήστη **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Γραμματοκιβώτιο τιμολογίων → ανάγνωση του PDF → καταγραφή**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Ετικέτα **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** ενεργό
- Μήνυμα χρήστη **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** εισάγει μία γραμμή ανά τιμολόγιο

## Σημειώσεις

- Πολλοί πάροχοι απαιτούν **κωδικό εφαρμογής** για πρόσβαση IMAP αντί για τον κωδικό του κύριου λογαριασμού.
- Το περιεχόμενο των συνημμένων δεν μπαίνει ποτέ στην είσοδο του workflow ή στο ιστορικό εκτελέσεων· μόνο τα μεταδεδομένα. Ενεργοποιήστε το **Download attachments to Drive** για να εργαστείτε με τα ίδια τα αρχεία.
- Οι ενσωματωμένες εικόνες με όνομα αρχείου, όπως ένα λογότυπο υπογραφής, μετρούν ως συνημμένα.
- Χρησιμοποιήστε [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ή [DataTable](./datatable-node.md) πιο κάτω για δρομολόγηση ή καταγραφή νέων email.

## Σχετικά

- [Triggers](../reference/triggers.md) – Επισκόπηση όλων των σημείων εισόδου workflow
- [Third-Party Integrations](../reference/integrations.md) – Ρύθμιση διαπιστευτηρίου IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Προσθήκη και διαχείριση διαπιστευτηρίων `imap`
- [Send Email](./send-email-node.md) – Απάντηση ή προώθηση εισερχόμενων μηνυμάτων
