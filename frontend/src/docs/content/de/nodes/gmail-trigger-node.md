# Gmail-Trigger

Der **Gmail Trigger**-Knoten überwacht ein Gmail- oder Google Workspace-Postfach über die Gmail API und startet einen Workflow einmal für jede neue E-Mail. Er kann alles, was der [IMAP-Trigger](./imap-trigger-node.md) kann, mit derselben `email`-Ausgabe, und fügt hinzu, was nur Gmail hat: die Posteingangs-Tabs (Primary, Promotions und die übrigen), Labels, Aliase und eine Aktion, die Heym nach dem Start der Ausführung an der E-Mail vornimmt, etwa um sie als gelesen zu markieren.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-Anmeldedaten (Google OAuth) |
| `pollIntervalMinutes` | Integer | Wie oft Heym das Postfach prüft. Minimum und Standard `1` |
| `gmailMailbox` | String | Welche E-Mail eine Ausführung startet. Siehe [Postfächer](#mailboxes). Standard `inbox` |
| `gmailLabelId` | String | Gmail-Label-ID, wenn `gmailMailbox` gleich `label` ist. `gmailLabelName` behält ihren Anzeigenamen |
| `gmailAliases` | String[] | Nur E-Mails, die an eine dieser Adressen gesendet oder zugestellt wurden, starten eine Ausführung. Leer bedeutet jede Adresse |
| `gmailAfterAction` | String | Was Heym mit der E-Mail macht, sobald ihre Ausführung gestartet ist. Siehe [Nach dem Start der Ausführung](#after-the-run-starts). Standard `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Speichert jeden Anhang während der Ausführung im Heym Drive des Workflow-Eigentümers. Standardmäßig aus |

Diese Felder enthalten einfache Werte, keine Ausdrücke: Der Poller liest sie, bevor eine Ausführung existiert.

<a id="setup-guide"></a>

## Einrichtungsanleitung

### 1. `gmail`-Anmeldedaten erstellen

1. Aktiviere in der [Google Cloud Console](https://console.cloud.google.com) die **Gmail API**.
2. Konfiguriere den OAuth-Zustimmungsbildschirm und erstelle einen OAuth-Client vom Typ **Webanwendung**. Füge dein Google-Konto als Testbenutzer hinzu, wenn sich die App im Testmodus befindet.
3. Registriere `https://your-heym-domain/api/credentials/gmail/oauth/callback` als autorisierte Weiterleitungs-URI. Verwende für die lokale Entwicklung die Heym-Origin deines Browsers mit demselben Pfad.
4. Öffne **Dashboard → Anmeldedaten → Neu → Gmail (OAuth2)**, gib einen Namen, Client ID und Client Secret ein, klicke dann auf **Verbinden** und melde dich mit dem zu überwachenden Gmail-Konto an.
5. Erlaube Heym, deine E-Mails zu lesen, zu senden und zu organisieren (`gmail.modify`). Die Anmeldedaten zeigen danach die verbundene Adresse an.

Tokens werden verschlüsselt gespeichert und automatisch aktualisiert. `gmail.modify` erlaubt Heym, E-Mails zu lesen, Labels zu ändern und E-Mails in den Papierkorb zu verschieben, und erlaubt [Gmail senden](./gmail-send-node.md), vom Konto aus zu senden. E-Mails dauerhaft löschen ist nicht möglich.

### 2. Den Knoten zu deinem Workflow hinzufügen

1. Ziehe **Gmail Trigger** auf den Canvas und wähle deine `gmail`-Anmeldedaten.
2. Wähle eine **Mailbox**. Wähle für **A label…** eines der Labels des Kontos aus der Liste.
3. Optional kannst du unter **Only email sent to** Adressen auflisten. Die eigenen Adressen des Kontos (die primäre Adresse und die **Send mail as**-Aliase) erscheinen als Chips, auf die du klicken kannst.
4. Wähle, was **After the run starts** passiert, und aktiviere **Download attachments to Drive**, wenn ein späterer Knoten die Dateien benötigt.

<a id="mailboxes"></a>

## Postfächer

| `gmailMailbox` | Startet eine Ausführung für |
|----------------|------------------|
| `inbox` | Jede E-Mail im Posteingang, unabhängig vom Tab |
| `primary` | Posteingangs-E-Mails im Tab **Primary**, also nicht in Social, Promotions, Updates oder Forums |
| `social`, `promotions`, `updates`, `forums` | Posteingangs-E-Mails in diesem Tab |
| `important` | E-Mails, die Gmail als wichtig markiert |
| `starred` | E-Mails, die du mit einem Stern markierst |
| `sent` | E-Mails, die das Konto sendet |
| `all` | Alle empfangenen E-Mails, archivierte eingeschlossen (zum Beispiel E-Mails, die ein Gmail-Filter am Posteingang vorbeiführt). Die eigenen gesendeten E-Mails des Kontos bleiben ausgenommen |
| `label` | E-Mails mit dem gewählten Label |

Eine Ausführung startet, wenn eine E-Mail im Postfach eingeht, und auch, wenn sie später hineinverschoben oder mit einem Label versehen wird: Das Markieren einer E-Mail mit einem Stern startet eine `starred`-Ausführung, und ein Gmail-Filter, der ein Label anwendet, startet eine `label`-Ausführung. Eine E-Mail, die das Postfach verlässt und zurückkehrt, startet eine neue Ausführung, wie eine Nachricht, die zurück in einen IMAP-Ordner verschoben wird. Entwürfe, Spam und Papierkorb starten nie Ausführungen.

## Aliase

Mit Adressen unter **Only email sent to** (`gmailAliases`) startet eine E-Mail nur dann eine Ausführung, wenn eine davon unter ihren `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- oder `X-Forwarded-To`-Adressen ist. Der Abgleich ignoriert Groß-/Kleinschreibung und bei `gmail.com`-Adressen die Punkte, die Gmail ignoriert, sodass `jane.doe@gmail.com` auf `janedoe@gmail.com` passt.

Verwende es für:

- einen **Send mail as**-Alias oder einen Google Workspace-Alias wie `sales@example.com`,
- eine Plus-Adresse wie `me+invoices@gmail.com`. Eine Plus-Adresse passt nur auf sich selbst: `me@gmail.com` passt nicht auf E-Mails an `me+invoices@gmail.com`, und umgekehrt.

<a id="after-the-run-starts"></a>

## Nach dem Start der Ausführung

| `gmailAfterAction` | Wirkung in Gmail |
|--------------------|-----------------|
| `none` | Nichts. Die E-Mail bleibt, wie sie ist (Standard) |
| `markRead` | Markiert die E-Mail als gelesen |
| `archive` | Entfernt sie aus dem Posteingang |
| `markReadAndArchive` | Beides |
| `trash` | Verschiebt sie in den Papierkorb, wo Gmail sie 30 Tage lang aufbewahrt |

Heym führt die Aktion aus, sobald die Ausführung der E-Mail gestartet ist, unabhängig vom Ergebnis der Ausführung, auch wenn die Ausführung auf eine menschliche Überprüfung wartet oder auf einer anderen [Instanz](../reference/cluster.md) läuft. Konnte die Ausführung überhaupt nicht gestartet werden, bleibt die E-Mail unberührt. Eine Aktion, die Gmail verweigert, wird protokolliert, und die nächste E-Mail läuft weiterhin. Heym löscht E-Mails nie dauerhaft.

Ein Trigger, dessen Aktion die E-Mail aus dem Postfach entfernt (Archivieren, Papierkorb), kann dazu führen, dass ein anderer Gmail-Trigger auf demselben Postfach sie verpasst, wenn dieser später abfragt. Gib solchen Workflows denselben Trigger, oder verwende stattdessen `markRead`.

## Trigger-Semantik

- Die erste Abfrage zeichnet auf, wo das Postfach sich befindet, und spielt ältere E-Mails **nicht** erneut ab.
- Jede neue E-Mail startet eine separate Ausführung mit `trigger_source = "gmail"`, höchstens einmal, auch bei Installationen mit mehreren Workern und mehreren Instanzen.
- Eine Abfrage verarbeitet höchstens 50 E-Mails; der Rest läuft bei der nächsten Abfrage.
- Wenn die Anmeldedaten mit einem anderen Google-Konto neu verbunden werden oder Gmail den Postfachverlauf seit der letzten Abfrage nicht mehr aufbewahrt (nach etwa einer Woche deaktiviert), zeichnet der Trigger erneut auf, wo das Postfach sich befindet, ohne Ausführungen zu starten.
- Das Ausschalten und erneute Einschalten des Triggers beginnt beim Postfach in seinem dann aktuellen Zustand.

<a id="output-fields"></a>

## Ausgabefelder

Die `email`-Payload hat dieselben Felder wie der [IMAP-Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ohne die IMAP-`uid`, plus:

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail-Nachrichten-ID |
| `$nodeLabel.email.threadId` | Gmail-Thread-ID |
| `$nodeLabel.email.labelIds` | Die Gmail-Labels der Nachricht, zum Beispiel `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Die kurze Vorschau von Gmail für den Textkörper |
| `$nodeLabel.attachments` | Ein Eintrag pro Anhang, in E-Mail-Reihenfolge |
| `$nodeLabel.file_ids` | Drive-Datei-IDs der gespeicherten Anhänge; `[]`, wenn die Option aus ist |
| `$nodeLabel.triggered_at` | ISO-Zeitstempel für die Workflow-Ausführung |

<a id="attachments-in-heym-drive"></a>

## Anhänge in Heym Drive

**Download attachments to Drive** funktioniert wie beim [IMAP-Trigger](./imap-trigger-node.md#attachments-in-heym-drive): dieselben `attachments`-Elementfelder und `skipped_reason`-Werte, höchstens 10 Anhänge pro E-Mail, jeder innerhalb des Dateigrößenlimits von Drive. Heym ruft die E-Mail während der Ausführung erneut über ihre Gmail-ID ab, sodass eine E-Mail, die durch die Aktion nach der Ausführung in den Papierkorb verschoben wurde, weiterhin gelesen werden kann. Diese Ausführungen bleiben auf der [Hauptinstanz](../reference/cluster.md), wo die Drive-Dateien liegen.

## Beispiel-Workflows

**Primary-Posteingang → zusammenfassen → als gelesen markieren**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger**-Label `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM**-Benutzernachricht: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Rechnungs-Label → die PDFs lesen → archivieren**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger**-Label `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent**-Benutzernachricht: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Hinweise

- Verwende den [IMAP-Trigger](./imap-trigger-node.md) für E-Mail-Anbieter außer Gmail.
- Anhang-Inhalte gelangen nie in die Workflow-Eingabe oder den Ausführungsverlauf; nur Metadaten tun das.
- Ein Workflow, der `sent` überwacht und außerdem E-Mails über dasselbe Konto sendet, startet sich selbst erneut. Filtere zuerst nach Empfänger oder Betreff.

## Verwandte Themen

- [Trigger](../reference/triggers.md): jeder Einstiegspunkt eines Workflows
- [Drittanbieter-Integrationen](../reference/integrations.md#gmail-oauth2): Einrichtung der Gmail-Anmeldedaten
- [Freigabe von Anmeldedaten](../reference/credentials-sharing.md#gmail-mailbox-access): was die Freigabe von Gmail-Anmeldedaten erlaubt
- [Gmail senden](./gmail-send-node.md): vom selben Gmail-Konto antworten
- [E-Mail senden](./send-email-node.md): eingehende E-Mails per SMTP beantworten oder weiterleiten
