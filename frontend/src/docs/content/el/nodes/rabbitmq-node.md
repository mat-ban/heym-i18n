# RabbitMQ

Ο κόμβος **RabbitMQ** στέλνει ή λαμβάνει μηνύματα από ουρές και exchanges του RabbitMQ. Χρησιμοποιήστε τον για workflows που καθοδηγούνται από μηνύματα και για επεξεργασία συμβάντων.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 1 |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.status`, `$nodeLabel.message_id` (αποστολή); `$nodeLabel.body`, `$nodeLabel.headers`, `$nodeLabel.message_id`, `$nodeLabel.routing_key`, `$nodeLabel.exchange`, `$nodeLabel.timestamp` (λήψη) |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `credentialId` | UUID | Διαπιστευτήριο RabbitMQ από την καρτέλα [Διαπιστευτήρια](../tabs/credentials-tab.md) |
| `rabbitmqOperation` | `"send"` \| `"receive"` | Τύπος λειτουργίας |
| `rabbitmqExchange` | string | Όνομα exchange (προαιρετικό για αποστολή) |
| `rabbitmqRoutingKey` | string | Routing key (για αποστολή) |
| `rabbitmqQueueName` | string | Όνομα ουράς (απαιτείται για λήψη, προαιρετικό για αποστολή) |
| `rabbitmqMessageBody` | expression | Σώμα μηνύματος για αποστολή (υποστηρίζει εκφράσεις) |
| `rabbitmqDelayMs` | number | Επικεφαλίδα x-delay σε ms (πρόσθετο καθυστερημένων μηνυμάτων) |

## Λειτουργίες

### Αποστολή

Δημοσιεύει ένα μήνυμα σε ουρά ή exchange.

| Πεδίο | Απαιτείται | Περιγραφή |
|-------|----------|-------------|
| `rabbitmqMessageBody` | ναι | Σώμα JSON ή string |
| `rabbitmqQueueName` | προαιρετικό | Άμεσος στόχος ουράς |
| `rabbitmqExchange` | προαιρετικό | Όνομα exchange |
| `rabbitmqRoutingKey` | προαιρετικό | Routing key |
| `rabbitmqDelayMs` | προαιρετικό | Καθυστέρηση σε χιλιοστά του δευτερολέπτου |

**Έξοδος:** `$nodeLabel.status` ("published"), `$nodeLabel.message_id`, `$nodeLabel.exchange`, `$nodeLabel.routing_key`

### Λήψη

Λειτουργία trigger: το workflow ξεκινά όταν φτάνει ένα μήνυμα από την διαμορφωμένη ουρά. Δεν απαιτείται εισερχόμενη ακμή όταν χρησιμοποιείται ως trigger.

**Πεδία εξόδου:**
- `$nodeLabel.body`: Payload του μηνύματος (αναλυμένη τιμή JSON ή αρχικό κείμενο αν το JSON δεν είναι έγκυρο)
- `$nodeLabel.headers`: Λεξικό headers του μηνύματος (τιμές κανονικοποιημένες για συμβατότητα JSON)
- `$nodeLabel.message_id`: ID μηνύματος ως συμβολοσειρά ή `null`
- `$nodeLabel.routing_key`: Routing key ως συμβολοσειρά
- `$nodeLabel.exchange`: Όνομα exchange ως συμβολοσειρά
- `$nodeLabel.timestamp`: Χρονική σήμανση του μηνύματος ως συμβολοσειρά ISO 8601 ή `null`

#### Κανονικοποίηση headers

Τα headers του RabbitMQ κανονικοποιούνται κατά την παράδοση των μηνυμάτων για να διασφαλιστεί πλήρης συμβατότητα JSON:
- **datetime / date**: Μετατρέπονται σε συμβολοσειρές ISO 8601
- **bytes / bytearray**: Αποκωδικοποιούνται ως κείμενο UTF-8 με αντικατάσταση των μη έγκυρων ακολουθιών bytes
- **Decimal**: Μετατρέπονται σε συμβολοσειρές για διατήρηση της ακριβούς αριθμητικής ακρίβειας χωρίς στρογγυλοποίηση κινητής υποδιαστολής
- **Ένθετα containers**: Τα λεξικά, τα arrays και οι λίστες μετατρέπονται αναδρομικά

#### Διαχείριση επαναλήψεων και dead-letter

Όταν τα μηνύματα δρομολογούνται από ένα RabbitMQ dead-letter exchange (DLX), το RabbitMQ προσαρτά ένα array `x-death` στα headers. Οι επόμενοι κόμβοι (όπως ένας κόμβος Condition) μπορούν να επιθεωρούν τους μετρητές επαναλήψεων ή τα μεταδεδομένα δρομολόγησης μέσω εκφράσεων (όπου `trigger` είναι η ετικέτα του κόμβου λήψης):

```javascript
$trigger.headers["x-death"][0].count > 3
```

## Παράδειγμα – Αποστολή

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "publishMessage",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "send",
    "rabbitmqQueueName": "tasks",
    "rabbitmqMessageBody": "$userInput.body"
  }
}
```

## Παράδειγμα – Λήψη

```json
{
  "type": "rabbitmq",
  "data": {
    "label": "incomingTask",
    "credentialId": "rabbitmq-credential-uuid",
    "rabbitmqOperation": "receive",
    "rabbitmqQueueName": "tasks"
  }
}
```

## Σχετικά

- [Τύποι κόμβων](../reference/node-types.md) – Επισκόπηση όλων των τύπων κόμβων
- [Triggers](../reference/triggers.md) – Το RabbitMQ ως trigger workflow
- [Καρτέλα Διαπιστευτηρίων](../tabs/credentials-tab.md) – Προσθήκη διαπιστευτηρίων RabbitMQ
- [Ενσωματώσεις τρίτων](../reference/integrations.md#rabbitmq) – Ρύθμιση διαπιστευτηρίων RabbitMQ και λεπτομέρειες πρόσθετου καθυστέρησης
