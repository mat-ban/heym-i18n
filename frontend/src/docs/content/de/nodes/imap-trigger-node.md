# IMAP-Trigger

Der **IMAP Trigger**-Knoten fragt in einem festen Intervall ein E-Mail-Postfach ab und startet einen Workflow einmal für jede neu erkannte Nachricht. Es ist ein Trigger-Knoten ohne Eingabe, der für die Automatisierung eingehender E-Mails konzipiert ist, wie z. B. Support-Triage, Überwachung gemeinsamer Postfächer und Genehmigungspostfächer.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `imap`-Anmeldedaten mit Server-, Login-, Postfach- und SSL-Einstellungen |
| `pollIntervalMinutes` | Integer | Wie oft Heym das Postfach auf neue E-Mails überprüft |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Speichert jeden Anhang während des Laufs im Heym Drive des Workflow-Eigentümers. Standardmäßig aus |

## Einrichtungsanleitung

### 1. `imap`-Anmeldedaten erstellen

1. Gehe zu **Einstellungen → Anmeldedaten → Neue Anmeldedaten**
2. Wähle den Typ **IMAP Email Inbox**
3. Gib ein:
   - **IMAP Host** (zum Beispiel `imap.gmail.com`)
   - **IMAP Port** (`993` für SSL/TLS bei den meisten Anbietern)
   - **Benutzername / E-Mail**
   - **Passwort / App-Passwort**
   - Optional **Mailbox** (Standard: `INBOX`)
4. Lasse **Use SSL / TLS** aktiviert, es sei denn, dein Mailserver erfordert ausdrücklich IMAP ohne SSL
5. Speichere die Anmeldedaten

### 2. Den Knoten zu deinem Workflow hinzufügen

1. Ziehe **IMAP Trigger** auf den Canvas
2. Wähle den Knoten aus, um das Eigenschaften-Panel zu öffnen
3. Wähle deine `imap`-Anmeldedaten
4. Setze **Poll Interval (Minutes)** auf einen Integer-Wert wie `1`, `5` oder `15`
5. Aktiviere **Download attachments to Drive**, wenn ein späterer Knoten die angehängten Dateien benötigt und nicht nur ihre Namen

## Trigger-Semantik

- Die erste Abfrage legt eine Baseline des aktuellen Postfachinhalts fest und spielt ältere E-Mails **nicht** erneut ab.
- Spätere Abfragen lösen einmal pro Nachricht aus, deren IMAP UID neuer als der gespeicherte Cursor ist.
- Wenn sich die `UIDVALIDITY` des Postfachs ändert, setzt Heym den Cursor zurück und legt erneut eine Baseline fest, um doppelte Verarbeitung zu vermeiden.
- Wenn du den Trigger auf ein anderes Postfach richtest (Anmeldedaten, Host, Benutzername oder Ordner), wird eine neue Baseline festgelegt, sodass vorhandene Nachrichten in diesem Postfach nicht ausgeführt werden.
- Jede neue E-Mail startet eine separate Workflow-Ausführung mit `trigger_source = "imap"`.

## Ausgabefelder

Nachdem der Knoten ausgelöst wurde, können nachgelagerte Knoten auf Folgendes zugreifen:

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.email` | Vollständige geparste E-Mail-Payload |
| `$nodeLabel.email.subject` | Dekodierter Betreff |
| `$nodeLabel.email.from` | Roher `From`-Header |
| `$nodeLabel.email.fromAddresses` | Geparste Absenderliste |
| `$nodeLabel.email.toAddresses` | Geparste Empfängerliste |
| `$nodeLabel.email.ccAddresses` | Geparste CC-Liste |
| `$nodeLabel.email.replyToAddresses` | Geparste Reply-to-Liste |
| `$nodeLabel.email.text` | Plain-Text-Body |
| `$nodeLabel.email.html` | HTML-Body |
| `$nodeLabel.email.attachments` | Array von Anhang-Metadaten (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekodiertes Header-Objekt |
| `$nodeLabel.email.uid` | IMAP UID zur Deduplizierung oder Protokollierung |
| `$nodeLabel.attachments` | Ein Eintrag pro Anhang, in E-Mail-Reihenfolge (siehe unten) |
| `$nodeLabel.file_ids` | Drive-Datei-IDs der gespeicherten Anhänge; `[]`, wenn die Option aus ist |
| `$nodeLabel.triggered_at` | ISO-Zeitstempel für die Workflow-Ausführung |

## Anhänge in Heym Drive

Mit aktiviertem **Download attachments to Drive** wird jeder Anhang im [Drive](../tabs/drive-tab.md) des Workflow-Eigentümers gespeichert, mit dem IMAP Trigger als Quelle. Jeder Eintrag in `$nodeLabel.attachments` hat:

| Feld | Beschreibung |
|-------|-------------|
| `id` | Drive-Datei-ID oder `null`, wenn die Datei nicht gespeichert wurde |
| `filename` | Dateiname des Anhangs |
| `content_type` | MIME-Typ, zum Beispiel `application/pdf` |
| `size_bytes` | Größe in Bytes |
| `download_url` | Drive-Download-Link oder `null`, wenn die Datei nicht gespeichert wurde |
| `skipped_reason` | `null` für eine gespeicherte Datei, sonst `too_large`, `too_many` oder `unavailable` |

`$nodeLabel.file_ids` hat dieselbe Form wie die `file_ids` des Slack-Knotens. Setze sie in eine [Agent](./agent-node.md)-Benutzernachricht, und der Agent öffnet die Dateien mit der Dateianalyse, oder übergib sie an einen [Converter](./converter-node.md)- oder [Drive](./drive-node.md)-Knoten.

Ist die Option aus, enthält `$nodeLabel.attachments` dieselben Metadaten wie `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), sodass Ausdrücke, die `attachments` lesen, in beiden Modi funktionieren. `email.attachments` ändert sich nie.

**Grenzen:**

- Ein Anhang, der größer als das Dateigrößenlimit von Drive ist, wird mit `too_large` übersprungen; die anderen werden trotzdem gespeichert.
- Pro E-Mail werden höchstens 10 Anhänge gespeichert. Der Rest wird mit `too_many` aufgeführt.
- Heym ruft die E-Mail beim Start des Laufs erneut ab. Wurde sie gelöscht oder verschoben oder wurde das Postfach neu aufgebaut (`UIDVALIDITY` geändert), wird nichts gespeichert und jeder Eintrag ist `unavailable`. Der Lauf fährt mit dem E-Mail-Text fort.
- Ein Speicherfehler, etwa eine volle Festplatte, lässt den Schritt fehlschlagen und hinterlässt keine Teil-Dateien.
- Die E-Mail bleibt ungelesen: Heym öffnet das Postfach schreibgeschützt.
- Diese Läufe bleiben auf der [Hauptinstanz](../reference/cluster.md), wo die Drive-Dateien liegen.

## Beispiel-Workflow

**Eingehende Support-E-Mail → zusammenfassen → weiterleiten**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger**-Label: `supportInbox`
- **LLM**-Benutzernachricht: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Rechnungspostfach → PDF lesen → protokollieren**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger**-Label: `invoiceInbox`, **Download attachments to Drive** aktiviert
- **Agent**-Benutzernachricht: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** fügt eine Zeile pro Rechnung ein

## Hinweise

- Viele Anbieter verlangen für den IMAP-Zugriff ein **App-Passwort** statt des Hauptkonto-Passworts.
- Anhangsinhalte gelangen nie in die Workflow-Eingabe oder die Ausführungshistorie, nur Metadaten. Aktiviere **Download attachments to Drive**, um mit den Dateien selbst zu arbeiten.
- Inline-Bilder mit Dateinamen, etwa ein Signaturlogo, zählen als Anhänge.
- Verwende [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) oder [DataTable](./datatable-node.md) nachgelagert, um neue E-Mails weiterzuleiten oder zu protokollieren.

## Verwandte Themen

- [Triggers](../reference/triggers.md) – Übersicht aller Workflow-Einstiegspunkte
- [Drittanbieter-Integrationen](../reference/integrations.md) – Einrichtung der IMAP-Anmeldedaten
- [Reiter Anmeldedaten](../tabs/credentials-tab.md) – `imap`-Anmeldedaten hinzufügen und verwalten
- [Send Email](./send-email-node.md) – Auf eingehende Nachrichten antworten oder sie weiterleiten
