# Gmail Trigger

Ο κόμβος **Gmail Trigger** παρακολουθεί ένα γραμματοκιβώτιο Gmail ή Google Workspace μέσω του Gmail API και εκκινεί ένα workflow μία φορά για κάθε νέο email. Κάνει ό,τι κάνει το [IMAP Trigger](./imap-trigger-node.md), με την ίδια έξοδο `email`, και προσθέτει ό,τι έχει μόνο το Gmail: τις καρτέλες εισερχομένων (Primary, Promotions και τα υπόλοιπα), ετικέτες, ψευδώνυμα και μια ενέργεια που εκτελεί το Heym στο email αφού ξεκινήσει η εκτέλεσή του, όπως η σήμανσή του ως αναγνωσμένου.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 0 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Πόσο συχνά το Heym ελέγχει το γραμματοκιβώτιο. Ελάχιστο και προεπιλογή `1` |
| `gmailMailbox` | String | Ποια αλληλογραφία ξεκινά μια εκτέλεση. Δείτε [Γραμματοκιβώτια](#mailboxes). Προεπιλογή `inbox` |
| `gmailLabelId` | String | ID ετικέτας Gmail όταν το `gmailMailbox` είναι `label`. Το `gmailLabelName` διατηρεί το εμφανιζόμενο όνομά της |
| `gmailAliases` | String[] | Μόνο email που στάλθηκαν ή παραδόθηκαν σε μία από αυτές τις διευθύνσεις ξεκινά μια εκτέλεση. Κενό σημαίνει οποιαδήποτε διεύθυνση |
| `gmailAfterAction` | String | Τι κάνει το Heym στο email μόλις ξεκινήσει η εκτέλεσή του. Δείτε [Αφού ξεκινήσει η εκτέλεση](#after-the-run-starts). Προεπιλογή `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Αποθηκεύει κάθε συνημμένο στο Heym Drive του κατόχου του workflow κατά την εκτέλεση. Απενεργοποιημένο από προεπιλογή |

Αυτά τα πεδία περιέχουν απλές τιμές, όχι εκφράσεις: ο poller τα διαβάζει πριν υπάρξει οποιαδήποτε εκτέλεση.

## Οδηγός Ρύθμισης

### 1. Δημιουργία Διαπιστευτηρίου `gmail`

1. Στο [Google Cloud Console](https://console.cloud.google.com), ενεργοποιήστε το **Gmail API**.
2. Ρυθμίστε την οθόνη συγκατάθεσης OAuth και δημιουργήστε έναν OAuth client **Web application**. Προσθέστε τον λογαριασμό σας Google ως test user εάν η εφαρμογή είναι σε λειτουργία δοκιμής.
3. Καταχωρίστε το `https://your-heym-domain/api/credentials/gmail/oauth/callback` ως εξουσιοδοτημένο redirect URI. Για τοπική ανάπτυξη, χρησιμοποιήστε το origin του Heym στον περιηγητή σας με την ίδια διαδρομή.
4. Ανοίξτε **Dashboard → Credentials → New → Gmail (OAuth2)**, εισαγάγετε όνομα, Client ID και Client Secret, και στη συνέχεια κάντε κλικ στο **Connect** και συνδεθείτε με τον λογαριασμό Gmail που θέλετε να παρακολουθείτε.
5. Επιτρέψτε στο Heym να διαβάζει, να στέλνει και να οργανώνει την αλληλογραφία σας (`gmail.modify`). Στη συνέχεια, το διαπιστευτήριο εμφανίζει τη συνδεδεμένη διεύθυνση.

Τα tokens κρυπτογραφούνται στην αποθήκευση και ανανεώνονται αυτόματα. Το `gmail.modify` επιτρέπει στο Heym να διαβάζει αλληλογραφία, να αλλάζει ετικέτες και να μετακινεί αλληλογραφία στον Κάδο, και επιτρέπει στο [Gmail Send](./gmail-send-node.md) να στέλνει από τον λογαριασμό. Δεν μπορεί να διαγράψει αλληλογραφία οριστικά.

### 2. Προσθήκη του Κόμβου στο Workflow σας

1. Σύρετε το **Gmail Trigger** στον καμβά και επιλέξτε το διαπιστευτήριό σας `gmail`.
2. Επιλέξτε ένα **Mailbox**. Για **A label…**, επιλέξτε μία από τις ετικέτες του λογαριασμού από τη λίστα.
3. Προαιρετικά, καταχωρίστε διευθύνσεις στο **Only email sent to**. Οι διευθύνσεις του ίδιου του λογαριασμού (η κύρια και τα ψευδώνυμα **Send mail as**) εμφανίζονται ως chips στα οποία μπορείτε να κάνετε κλικ.
4. Επιλέξτε τι συμβαίνει **After the run starts**, και ενεργοποιήστε το **Download attachments to Drive** όταν ένας μεταγενέστερος κόμβος χρειάζεται τα αρχεία.

## Γραμματοκιβώτια

| `gmailMailbox` | Ξεκινά μια εκτέλεση για |
|----------------|------------------|
| `inbox` | Κάθε email στα εισερχόμενα, ανεξάρτητα από την καρτέλα του |
| `primary` | Email εισερχομένων στην καρτέλα **Primary**, δηλαδή όχι σε Social, Promotions, Updates ή Forums |
| `social`, `promotions`, `updates`, `forums` | Email εισερχομένων σε αυτή την καρτέλα |
| `important` | Email που το Gmail σημαίνει ως σημαντικό |
| `starred` | Email που σημειώνετε με αστέρι |
| `sent` | Email που στέλνει ο λογαριασμός |
| `all` | Όλο το εισερχόμενο email, συμπεριλαμβανομένου του αρχειοθετημένου (για παράδειγμα αλληλογραφία που ένα φίλτρο Gmail παρακάμπτει τα εισερχόμενα). Το email που στέλνει ο ίδιος ο λογαριασμός εξαιρείται |
| `label` | Email με την επιλεγμένη ετικέτα |

Μια εκτέλεση ξεκινά όταν ένα email φτάνει στο γραμματοκιβώτιο, και επίσης όταν μετακινείται ή επισημαίνεται με ετικέτα σε αυτό αργότερα: η σήμανση με αστέρι ενός email ξεκινά μια εκτέλεση `starred`, και ένα φίλτρο Gmail που εφαρμόζει μια ετικέτα ξεκινά μια εκτέλεση `label`. Ένα email που φεύγει από το γραμματοκιβώτιο και επιστρέφει ξεκινά μια νέα εκτέλεση, όπως ένα μήνυμα που μετακινείται πίσω σε φάκελο IMAP. Τα Πρόχειρα, το Spam και ο Κάδος δεν ξεκινούν ποτέ εκτελέσεις.

## Ψευδώνυμα

Με διευθύνσεις στο **Only email sent to** (`gmailAliases`), ένα email ξεκινά μια εκτέλεση μόνο όταν μία από αυτές περιλαμβάνεται στις διευθύνσεις `To`, `Cc`, `Delivered-To`, `X-Original-To` ή `X-Forwarded-To` του. Η αντιστοίχιση αγνοεί πεζά/κεφαλαία και, για διευθύνσεις `gmail.com`, αγνοεί τις τελείες που αγνοεί το Gmail, οπότε το `jane.doe@gmail.com` ταιριάζει με το `janedoe@gmail.com`.

Χρησιμοποιήστε το για:

- ένα ψευδώνυμο **Send mail as** ή ένα ψευδώνυμο Google Workspace, όπως `sales@example.com`,
- μια διεύθυνση plus όπως `me+invoices@gmail.com`. Μια διεύθυνση plus ταιριάζει μόνο με τον εαυτό της: το `me@gmail.com` δεν ταιριάζει με αλληλογραφία που στάλθηκε στο `me+invoices@gmail.com`, και αντίστροφα.

## Αφού ξεκινήσει η εκτέλεση

| `gmailAfterAction` | Επίδραση στο Gmail |
|--------------------|-----------------|
| `none` | Τίποτα. Το email παραμένει ως έχει (προεπιλογή) |
| `markRead` | Σημαίνει το email ως αναγνωσμένο |
| `archive` | Το αφαιρεί από τα εισερχόμενα |
| `markReadAndArchive` | Και τα δύο |
| `trash` | Το μετακινεί στον Κάδο, όπου το Gmail το διατηρεί για 30 ημέρες |

Το Heym εφαρμόζει την ενέργεια μόλις ξεκινήσει η εκτέλεση του email, ανεξάρτητα από το αποτέλεσμα της εκτέλεσης, επίσης όταν η εκτέλεση περιμένει ανθρώπινη αξιολόγηση ή εκτελείται σε άλλο [instance](../reference/cluster.md). Εάν η εκτέλεση δεν μπορούσε να ξεκινήσει καθόλου, το email αφήνεται ως έχει. Μια ενέργεια που το Gmail απορρίπτει καταγράφεται και το επόμενο email εξακολουθεί να εκτελείται. Το Heym δεν διαγράφει ποτέ αλληλογραφία οριστικά.

Ένα trigger του οποίου η ενέργεια μετακινεί το email έξω από το γραμματοκιβώτιο (archive, Trash) μπορεί να κάνει ένα άλλο Gmail Trigger στο ίδιο γραμματοκιβώτιο να το χάσει εάν εκείνο κάνει poll αργότερα. Δώστε σε τέτοια workflows το ίδιο trigger ή χρησιμοποιήστε το `markRead` αντί γι' αυτό.

## Σημασιολογία Trigger

- Το πρώτο poll καταγράφει πού βρίσκεται το γραμματοκιβώτιο και **δεν** αναπαράγει παλαιότερα email.
- Κάθε νέο email ξεκινά ξεχωριστή εκτέλεση με `trigger_source = "gmail"`, το πολύ μία φορά, επίσης σε εγκαταστάσεις με πολλούς workers και πολλά instances.
- Ένα poll εκτελεί το πολύ 50 email· τα υπόλοιπα εκτελούνται στο επόμενο poll.
- Όταν το διαπιστευτήριο επανασυνδεθεί σε άλλον λογαριασμό Google, ή το Gmail δεν διατηρεί πλέον το ιστορικό του γραμματοκιβωτίου από το τελευταίο poll (μετά από περίπου μία εβδομάδα απενεργοποίησης), το trigger καταγράφει ξανά πού βρίσκεται το γραμματοκιβώτιο χωρίς να ξεκινά εκτελέσεις.
- Η απενεργοποίηση και επανενεργοποίηση του trigger ξεκινά από το γραμματοκιβώτιο όπως είναι τότε.

## Πεδία Εξόδου

Το payload `email` έχει τα ίδια πεδία με το [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), χωρίς το `uid` του IMAP, συν:

| Έκφραση | Περιγραφή |
|------------|-------------|
| `$nodeLabel.email.id` | ID μηνύματος Gmail |
| `$nodeLabel.email.threadId` | ID νήματος Gmail |
| `$nodeLabel.email.labelIds` | Οι ετικέτες Gmail του μηνύματος, για παράδειγμα `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Η σύντομη προεπισκόπηση του σώματος από το Gmail |
| `$nodeLabel.attachments` | Ένα στοιχείο ανά συνημμένο, με τη σειρά του email |
| `$nodeLabel.file_ids` | Drive file ids των αποθηκευμένων συνημμένων· `[]` όταν ο διακόπτης είναι απενεργοποιημένος |
| `$nodeLabel.triggered_at` | Χρονική σήμανση ISO για την εκτέλεση του workflow |

## Συνημμένα στο Heym Drive

Το **Download attachments to Drive** λειτουργεί όπως στο [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): τα ίδια πεδία στοιχείου `attachments` και τιμές `skipped_reason`, το πολύ 10 συνημμένα ανά email, καθένα εντός του ορίου μεγέθους αρχείου του Drive. Το Heym ανακτά ξανά το email με το ID του Gmail κατά την εκτέλεση, ώστε ένα email που μετακινήθηκε στον Κάδο από την ενέργεια μετά την εκτέλεση να μπορεί ακόμη να διαβαστεί. Αυτές οι εκτελέσεις παραμένουν στο [κύριο instance](../reference/cluster.md), όπου ζουν τα αρχεία Drive.

## Παραδείγματα Workflow

**Primary inbox → σύνοψη → σήμανση ως αναγνωσμένο**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** ετικέτα `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** μήνυμα χρήστη: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Ετικέτα τιμολογίων → ανάγνωση των PDF → αρχειοθέτηση**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** ετικέτα `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** μήνυμα χρήστη: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Σημειώσεις

- Χρησιμοποιήστε το [IMAP Trigger](./imap-trigger-node.md) για παρόχους email εκτός του Gmail.
- Τα περιεχόμενα των συνημμένων δεν εισέρχονται ποτέ στην είσοδο του workflow ή στο ιστορικό εκτελέσεων· μόνο τα μεταδεδομένα εισέρχονται.
- Ένα workflow που παρακολουθεί το `sent` και στέλνει επίσης email μέσω του ίδιου λογαριασμού ξεκινά τον εαυτό του ξανά. Φιλτράρετε πρώτα τον παραλήπτη ή το θέμα.

## Σχετικά

- [Triggers](../reference/triggers.md): κάθε σημείο εισόδου workflow
- [Ενσωματώσεις Τρίτων](../reference/integrations.md#gmail-oauth2): ρύθμιση διαπιστευτηρίου Gmail
- [Κοινοποίηση Διαπιστευτηρίων](../reference/credentials-sharing.md#gmail-mailbox-access): τι επιτρέπει η κοινοποίηση ενός διαπιστευτηρίου Gmail
- [Gmail Send](./gmail-send-node.md): απάντηση από τον ίδιο λογαριασμό Gmail
- [Αποστολή Email](./send-email-node.md): απάντηση ή προώθηση εισερχόμενου email μέσω SMTP
