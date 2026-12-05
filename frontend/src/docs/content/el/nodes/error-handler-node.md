# Error Handler

Ο κόμβος **Error Handler** συλλαμβάνει σφάλματα από οποιονδήποτε κόμβο στο workflow. Όταν υπάρχει, εκτελείται αυτόματα όταν αποτύχει οποιοσδήποτε κόμβος. Δεν απαιτούνται εισερχόμενες συνδέσεις—ενεργοποιείται από τη μηχανή του workflow.

## Επισκόπηση

| Ιδιότητα | Τιμή |
|----------|-------|
| Είσοδοι | 0 (ενεργοποιείται σε σφάλμα) |
| Έξοδοι | 1 |
| Έξοδος | `$nodeLabel.error.message`, `$nodeLabel.error.node_label`, `$nodeLabel.error.node_type`, `$nodeLabel.error.node_id`, και `$nodeLabel.message` όταν έχει οριστεί το `message` |

## Παράμετροι

| Παράμετρος | Τύπος | Περιγραφή |
|-----------|------|-------------|
| `label` | string | Αναγνωριστικό κόμβου (camelCase) |
| `message` | expression | Προαιρετικό. Προεπιλογή (προσυμπληρωμένο στον καμβά): `$error.message`. Το κείμενό του προστίθεται στην έξοδο ως `message`. Μέσα του, τα `$error.message`, `$error.node_label`, `$error.node_type` και `$error.node_id` περιγράφουν την αποτυχία |

## Πλαίσιο Σφάλματος

Όταν εκτελείται ο error handler, τα παρακάτω πεδία είναι διαθέσιμα:

| Πεδίο | Περιγραφή |
|-------|-------------|
| `$errorHandler.error.message` | Συμβολοσειρά μηνύματος σφάλματος |
| `$errorHandler.error.node_label` | Ετικέτα του κόμβου που απέτυχε |
| `$errorHandler.error.node_type` | Τύπος του κόμβου που απέτυχε |
| `$errorHandler.error.node_id` | ID του κόμβου που απέτυχε |

## Περιπτώσεις Χρήσης

- Αποστολή ειδοποιήσεων [Telegram](./telegram-node.md), [Slack](./slack-node.md) ή [Send Email](./send-email-node.md) σε αποτυχία
- Καταγραφή σφαλμάτων σε εξωτερικά συστήματα
- Επιστροφή προσαρμοσμένης απόκρισης σφάλματος μέσω [Output](./output-node.md)

Μόνο ένας Error Handler ανά workflow.

## Παράδειγμα

```json
{
  "type": "errorHandler",
  "data": {
    "label": "catchErrors"
  }
}
```

Σύνδεση με Output για προσαρμοσμένη απόκριση σφάλματος:
```json
{"message": "Error: $errorHandler.error.message at $errorHandler.error.node_label"}
```

Ή σύνδεση με Slack για ειδοποιήσεις:
```json
{"message": "Workflow failed: $errorHandler.error.message in $errorHandler.error.node_label"}
```

## Σχετικά

- [Τύποι κόμβων](../reference/node-types.md) – Επισκόπηση όλων των τύπων κόμβων
- [Κόμβος Telegram](./telegram-node.md) – Ειδοποίηση σε σφάλμα
- [Κόμβος Slack](./slack-node.md) – Ειδοποίηση σε σφάλμα
- [Κόμβος Send Email](./send-email-node.md) – Ειδοποιήσεις email
- [Κόμβος Throw Error](./throw-error-node.md) – Σκόπιμα σφάλματα
