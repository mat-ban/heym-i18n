# Outlook Trigger

Ο κόμβος **Outlook Trigger** παρακολουθεί ένα γραμματοκιβώτιο Outlook.com ή Microsoft 365 (εργασίας ή σχολείου) μέσω του Microsoft Graph και εκκινεί ένα workflow μία φορά για κάθε νέο email. Κάνει ό,τι κάνει το [IMAP Trigger](./imap-trigger-node.md), με την ίδια έξοδο `email`, και προσθέτει ό,τι έχει το Outlook: τα εισερχόμενα Focused και Other, φακέλους αλληλογραφίας, επισημασμένο email, ψευδώνυμα και μια ενέργεια που εκτελεί το Heym στο email αφού ξεκινήσει η εκτέλεσή του, όπως η σήμανσή του ως αναγνωσμένου.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 0 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Πόσο συχνά το Heym ελέγχει το γραμματοκιβώτιο. Ελάχιστο και προεπιλογή `1` |
| `outlookMailbox` | String | Ποια αλληλογραφία ξεκινά μια εκτέλεση. Δείτε [Γραμματοκιβώτια](#mailboxes). Προεπιλογή `inbox` |
| `outlookFolderId` | String | ID φακέλου αλληλογραφίας όταν το `outlookMailbox` είναι `folder`. Το `outlookFolderName` διατηρεί τη διαδρομή του, όπως `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Μόνο επισημασμένο email στο γραμματοκιβώτιο ξεκινά μια εκτέλεση. Δείτε [Επισημασμένο email](#flagged-email). Απενεργοποιημένο από προεπιλογή |
| `outlookAliases` | String[] | Μόνο email που στάλθηκαν ή παραδόθηκαν σε μία από αυτές τις διευθύνσεις ξεκινά μια εκτέλεση. Κενό σημαίνει οποιαδήποτε διεύθυνση |
| `outlookAfterAction` | String | Τι κάνει το Heym στο email μόλις ξεκινήσει η εκτέλεσή του. Δείτε [Αφού ξεκινήσει η εκτέλεση](#after-the-run-starts). Προεπιλογή `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Αποθηκεύει κάθε συνημμένο στο Heym Drive του κατόχου του workflow κατά την εκτέλεση. Απενεργοποιημένο από προεπιλογή |

Αυτά τα πεδία περιέχουν απλές τιμές, όχι εκφράσεις: ο poller τα διαβάζει πριν υπάρξει οποιαδήποτε εκτέλεση.

## Οδηγός Ρύθμισης

### 1. Δημιουργία Διαπιστευτηρίου `outlook`

1. Στο [Microsoft Entra admin center](https://entra.microsoft.com), ανοίξτε **App registrations → New registration**. Στο **Supported account types**, επιλέξτε τους λογαριασμούς που πρέπει να συνδεθούν: οποιονδήποτε οργανισμό συν προσωπικούς λογαριασμούς Microsoft, ή μόνο τον οργανισμό σας.
2. Προσθέστε ένα redirect URI **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Για τοπική ανάπτυξη, χρησιμοποιήστε το origin του Heym στον περιηγητή σας με την ίδια διαδρομή.
3. Στο **API permissions**, προσθέστε τις delegated άδειες του Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` και `offline_access`. Εάν ο οργανισμός σας δεν επιτρέπει στους χρήστες να συναινούν σε εφαρμογές, ένας διαχειριστής κάνει κλικ στο **Grant admin consent**.
4. Στο **Certificates & secrets**, δημιουργήστε ένα client secret και αντιγράψτε το **Value** του.
5. Ανοίξτε **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, εισαγάγετε όνομα, το **Application (client) ID**, το client secret και το **Tenant**, και στη συνέχεια κάντε κλικ στο **Connect** και συνδεθείτε με το γραμματοκιβώτιο που θέλετε να παρακολουθείτε.

| Tenant | Ποιος μπορεί να συνδεθεί |
|--------|-----------------|
| `common` (προεπιλογή) | Λογαριασμοί Microsoft εργασίας, σχολείου και προσωπικοί |
| `organizations` | Οποιοσδήποτε λογαριασμός εργασίας ή σχολείου |
| `consumers` | Μόνο λογαριασμοί Outlook.com, Hotmail και Live |
| Ένα tenant id ή domain, όπως `contoso.com` | Λογαριασμοί αυτού του ενός οργανισμού |

Τα tokens κρυπτογραφούνται στην αποθήκευση και ανανεώνονται αυτόματα. Το `Mail.ReadWrite` επιτρέπει στο Heym να διαβάζει αλληλογραφία, να τη σημαίνει ως αναγνωσμένη και να τη μετακινεί μεταξύ φακέλων, και το `Mail.Send` επιτρέπει στο [Outlook Send](./outlook-send-node.md) να στέλνει από το γραμματοκιβώτιο. Το Heym δεν διαγράφει ποτέ αλληλογραφία οριστικά. Το διαπιστευτήριο εμφανίζει τη συνδεδεμένη διεύθυνση μόλις συνδεθεί.

### 2. Προσθήκη του Κόμβου στο Workflow σας

1. Σύρετε το **Outlook Trigger** στον καμβά και επιλέξτε το διαπιστευτήριό σας `outlook`.
2. Επιλέξτε ένα **Mailbox**. Για **A folder…**, επιλέξτε έναν από τους φακέλους του λογαριασμού από τη λίστα· οι ένθετοι φάκελοι εμφανίζουν τη διαδρομή τους.
3. Ενεργοποιήστε το **Flagged email only** για να ξεκινούν εκτελέσεις μόνο για email που επισημαίνετε.
4. Προαιρετικά, καταχωρίστε διευθύνσεις στο **Only email sent to**. Οι διευθύνσεις του ίδιου του λογαριασμού (η κύρια και τα ψευδώνυμά της) εμφανίζονται ως chips στα οποία μπορείτε να κάνετε κλικ.
5. Επιλέξτε τι συμβαίνει **After the run starts**, και ενεργοποιήστε το **Download attachments to Drive** όταν ένας μεταγενέστερος κόμβος χρειάζεται τα αρχεία.

### Exchange Server (on-premises)

Για έναν οργανισμό που εκτελεί τον δικό του Exchange Server αντί για Microsoft 365, επιλέξτε **Sign in with → Exchange Server (on-premises)** στο διαπιστευτήριο `outlook` και εισαγάγετε τη διεύθυνση email και τον κωδικό πρόσβασης Windows· το όνομα χρήστη (κενό σημαίνει σύνδεση με τη διεύθυνση email) και ο διακομιστής είναι προαιρετικά. Το Heym διαβάζει το γραμματοκιβώτιο μέσω Exchange Web Services· δείτε [σύνδεση με Exchange Server](../reference/integrations.md#exchange-server-on-premises). Κάθε γραμματοκιβώτιο λειτουργεί εκτός από τα **Focused** και **Other**, τα οποία δεν διαθέτει ο Exchange Server. Εάν το Exchange απορρίψει τον κωδικό πρόσβασης, το trigger σταματά να κάνει poll μέχρι να ενημερωθεί το διαπιστευτήριο.

## Γραμματοκιβώτια

| `outlookMailbox` | Ξεκινά μια εκτέλεση για |
|------------------|------------------|
| `inbox` | Κάθε email που λαμβάνεται στα εισερχόμενα |
| `focused` | Email εισερχομένων στο **Focused** |
| `other` | Email εισερχομένων στο **Other** |
| `important` | Email που έχει επισημανθεί ως υψηλής σημασίας, σε οποιονδήποτε φάκελο που λαμβάνει αλληλογραφία |
| `sent` | Email που στέλνει ο λογαριασμός (Sent Items) |
| `all` | Όλο το εισερχόμενο email, συμπεριλαμβανομένου του αρχειοθετημένου και καταχωρισμένου σε φακέλους. Τα Sent Items, Drafts, Deleted Items, Junk Email και Outbox εξαιρούνται |
| `folder` | Email στον επιλεγμένο φάκελο, για παράδειγμα έναν όπου ένας κανόνας του Outlook καταχωρίζει αλληλογραφία |

Μια εκτέλεση ξεκινά όταν ένα email λαμβάνεται στο γραμματοκιβώτιο. Η αλληλογραφία που ένας κανόνας του Outlook καταχωρίζει σε έναν φάκελο μετράει για εκείνον τον φάκελο. Η χειροκίνητη μετακίνηση παλαιότερου email σε έναν φάκελο δεν ξεκινά εκτέλεση· χρησιμοποιήστε το **Flagged email only** όταν θέλετε να επιλέγετε μόνοι σας παλαιότερο email.

## Επισημασμένο email

Με το **Flagged email only** (`outlookFlaggedOnly`) ενεργό, μόνο επισημασμένο email στο επιλεγμένο γραμματοκιβώτιο ξεκινά μια εκτέλεση:

- Η επισήμανση ενός email ξεκινά την εκτέλεσή του στο επόμενο poll, ανεξάρτητα από το πόσο παλιό είναι το email.
- Ένα email που φτάνει ήδη επισημασμένο (για παράδειγμα από έναν κανόνα) ξεκινά επίσης μια εκτέλεση.
- Email που είχε επισημανθεί πριν ενεργοποιηθεί το trigger δεν ξεκινά εκτελέσεις.
- Η αφαίρεση της επισήμανσης από ένα email και η εκ νέου επισήμανσή του ξεκινά άλλη εκτέλεση. Η σήμανση μιας επισήμανσης ως ολοκληρωμένης μετράει ως αφαίρεση της επισήμανσης.

Συνδυάζεται με κάθε γραμματοκιβώτιο: **Inbox** συν **Flagged email only** αντιδρά σε επισημάνσεις στα εισερχόμενα, **All mail** σε επισημάνσεις οπουδήποτε. Το trigger παρακολουθεί έως 1.000 επισημασμένα email ανά γραμματοκιβώτιο.

## Ψευδώνυμα

Με διευθύνσεις στο **Only email sent to** (`outlookAliases`), ένα email ξεκινά μια εκτέλεση μόνο όταν μία από αυτές περιλαμβάνεται στις διευθύνσεις `To`, `Cc`, `Delivered-To`, `X-Original-To` ή `X-Forwarded-To` του. Η αντιστοίχιση αγνοεί πεζά/κεφαλαία.

Χρησιμοποιήστε το για:

- ένα ψευδώνυμο Microsoft 365 (μια επιπλέον διεύθυνση του γραμματοκιβωτίου), όπως `sales@contoso.com`,
- μια διεύθυνση plus όπως `me+invoices@contoso.com`. Μια διεύθυνση plus ταιριάζει μόνο με τον εαυτό της.

## Αφού ξεκινήσει η εκτέλεση

| `outlookAfterAction` | Επίδραση στο Outlook |
|----------------------|-------------------|
| `none` | Τίποτα. Το email παραμένει ως έχει (προεπιλογή) |
| `markRead` | Σημαίνει το email ως αναγνωσμένο |
| `archive` | Το μετακινεί στον φάκελο **Archive** |
| `markReadAndArchive` | Και τα δύο |
| `delete` | Το μετακινεί στα **Deleted Items**, όπου παραμένει ανακτήσιμο |

Το Heym εφαρμόζει την ενέργεια μόλις ξεκινήσει η εκτέλεση του email, ανεξάρτητα από το αποτέλεσμα της εκτέλεσης, επίσης όταν η εκτέλεση περιμένει ανθρώπινη αξιολόγηση ή εκτελείται σε άλλο [instance](../reference/cluster.md). Εάν η εκτέλεση δεν μπορούσε να ξεκινήσει καθόλου, το email αφήνεται ως έχει. Μια ενέργεια που το Outlook απορρίπτει (για παράδειγμα **Archive** σε γραμματοκιβώτιο χωρίς φάκελο Archive) καταγράφεται και το επόμενο email εξακολουθεί να εκτελείται. Το Heym δεν διαγράφει ποτέ αλληλογραφία οριστικά.

## Σημασιολογία Trigger

- Το πρώτο poll καταγράφει πού βρίσκεται το γραμματοκιβώτιο και **δεν** αναπαράγει παλαιότερα email.
- Κάθε νέο email ξεκινά ξεχωριστή εκτέλεση με `trigger_source = "outlook"`, το πολύ μία φορά, επίσης σε εγκαταστάσεις με πολλούς workers και πολλά instances.
- Email που εμφανίζεται στο γραμματοκιβώτιο έως 10 λεπτά μετά τη λήψη του ξεκινά ακόμη την εκτέλεσή του.
- Ένα poll εκτελεί το πολύ 50 email· τα υπόλοιπα εκτελούνται στο επόμενο poll.
- Η αλλαγή λογαριασμού, γραμματοκιβωτίου, φακέλου ή του **Flagged email only** καταγράφει ξανά πού βρίσκεται το γραμματοκιβώτιο χωρίς να ξεκινά εκτελέσεις.
- Η απενεργοποίηση και επανενεργοποίηση του trigger ξεκινά από το γραμματοκιβώτιο όπως είναι τότε.

## Πεδία Εξόδου

Το payload `email` έχει τα ίδια πεδία με το [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), χωρίς το `uid` του IMAP, συν:

| Έκφραση | Περιγραφή |
|------------|-------------|
| `$nodeLabel.email.id` | ID μηνύματος Outlook (παραμένει το ίδιο όταν το email μετακινείται μεταξύ φακέλων) |
| `$nodeLabel.email.conversationId` | ID συνομιλίας Outlook |
| `$nodeLabel.email.folderId` | ID του φακέλου στον οποίο βρίσκεται το email |
| `$nodeLabel.email.categories` | Οι κατηγορίες Outlook του email, για παράδειγμα `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ή `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ή `other` |
| `$nodeLabel.email.flagged` | Εάν το email είναι επισημασμένο |
| `$nodeLabel.email.isRead` | Εάν το email είχε διαβαστεί όταν το poll το είδε |
| `$nodeLabel.email.webLink` | Σύνδεσμος που ανοίγει το email στο Outlook στο web |
| `$nodeLabel.email.snippet` | Η σύντομη προεπισκόπηση του σώματος από το Outlook |
| `$nodeLabel.attachments` | Ένα στοιχείο ανά συνημμένο, με τη σειρά του email |
| `$nodeLabel.file_ids` | Drive file ids των αποθηκευμένων συνημμένων· `[]` όταν ο διακόπτης είναι απενεργοποιημένος |
| `$nodeLabel.triggered_at` | Χρονική σήμανση ISO για την εκτέλεση του workflow |

## Συνημμένα στο Heym Drive

Το **Download attachments to Drive** λειτουργεί όπως στο [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): τα ίδια πεδία στοιχείου `attachments` και τιμές `skipped_reason`, το πολύ 10 συνημμένα ανά email, καθένα εντός του ορίου μεγέθους αρχείου του Drive. Το Heym ανακτά ξανά το email με το ID του Outlook κατά την εκτέλεση, ώστε ένα email που μετακινήθηκε στο Archive ή στα Deleted Items από την ενέργεια μετά την εκτέλεση να μπορεί ακόμη να διαβαστεί. Αυτές οι εκτελέσεις παραμένουν στο [κύριο instance](../reference/cluster.md), όπου ζουν τα αρχεία Drive.

## Παραδείγματα Workflow

**Focused inbox → σύνοψη → σήμανση ως αναγνωσμένο**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** ετικέτα `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** μήνυμα χρήστη: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Επισήμανση email → δημιουργία εργασίας παρακολούθησης**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** ετικέτα `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** ενεργό
- **Agent** μήνυμα χρήστη: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Φάκελος τιμολογίων → ανάγνωση των PDF → αρχειοθέτηση**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** ετικέτα `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** μήνυμα χρήστη: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Σημειώσεις

- Χρησιμοποιήστε το [Gmail Trigger](./gmail-trigger-node.md) για το Gmail και το [IMAP Trigger](./imap-trigger-node.md) για άλλους παρόχους email. Το Microsoft 365 δεν δέχεται πλέον κωδικούς πρόσβασης μέσω IMAP, επομένως προτιμήστε αυτόν τον κόμβο για γραμματοκιβώτια Outlook.
- Το trigger διαβάζει το γραμματοκιβώτιο του ίδιου του συνδεδεμένου χρήστη.
- Τα περιεχόμενα των συνημμένων δεν εισέρχονται ποτέ στην είσοδο του workflow ή στο ιστορικό εκτελέσεων· μόνο τα μεταδεδομένα εισέρχονται.
- Ένα workflow που παρακολουθεί το `sent` και στέλνει επίσης email μέσω του ίδιου λογαριασμού ξεκινά τον εαυτό του ξανά. Φιλτράρετε πρώτα τον παραλήπτη ή το θέμα.

## Σχετικά

- [Triggers](../reference/triggers.md): κάθε σημείο εισόδου workflow
- [Ενσωματώσεις Τρίτων](../reference/integrations.md#outlook-mail-oauth2): ρύθμιση διαπιστευτηρίου Outlook
- [Κοινοποίηση Διαπιστευτηρίων](../reference/credentials-sharing.md#outlook-mailbox-access): τι επιτρέπει η κοινοποίηση ενός διαπιστευτηρίου Outlook
- [Outlook Send](./outlook-send-node.md): απάντηση από το ίδιο γραμματοκιβώτιο Outlook
- [Αποστολή Email](./send-email-node.md): απάντηση ή προώθηση εισερχόμενου email μέσω SMTP
