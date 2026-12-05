# Outlook-Trigger

Der **Outlook Trigger**-Knoten überwacht ein Outlook.com- oder Microsoft 365-Postfach (geschäftlich oder schulisch) über Microsoft Graph und startet einen Workflow einmal für jede neue E-Mail. Er kann alles, was der [IMAP-Trigger](./imap-trigger-node.md) kann, mit derselben `email`-Ausgabe, und fügt hinzu, was Outlook hat: die Posteingänge **Focused** und **Other**, E-Mail-Ordner, markierte E-Mails, Aliase und eine Aktion, die Heym nach dem Start der Ausführung an der E-Mail vornimmt, etwa um sie als gelesen zu markieren.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-Anmeldedaten (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Wie oft Heym das Postfach prüft. Minimum und Standard `1` |
| `outlookMailbox` | String | Welche E-Mail eine Ausführung startet. Siehe [Postfächer](#mailboxes). Standard `inbox` |
| `outlookFolderId` | String | E-Mail-Ordner-ID, wenn `outlookMailbox` gleich `folder` ist. `outlookFolderName` behält ihren Pfad, zum Beispiel `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Nur markierte E-Mails im Postfach starten eine Ausführung. Siehe [Markierte E-Mails](#flagged-email). Standardmäßig aus |
| `outlookAliases` | String[] | Nur E-Mails, die an eine dieser Adressen gesendet oder zugestellt wurden, starten eine Ausführung. Leer bedeutet jede Adresse |
| `outlookAfterAction` | String | Was Heym mit der E-Mail macht, sobald ihre Ausführung gestartet ist. Siehe [Nach dem Start der Ausführung](#after-the-run-starts). Standard `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Speichert jeden Anhang während der Ausführung im Heym Drive des Workflow-Eigentümers. Standardmäßig aus |

Diese Felder enthalten einfache Werte, keine Ausdrücke: Der Poller liest sie, bevor eine Ausführung existiert.

<a id="setup-guide"></a>

## Einrichtungsanleitung

### 1. `outlook`-Anmeldedaten erstellen

1. Öffne im [Microsoft Entra Admin Center](https://entra.microsoft.com) **App registrations → New registration**. Wähle unter **Supported account types** die Konten aus, die sich verbinden sollen: alle Organisationen plus persönliche Microsoft-Konten oder nur deine Organisation.
2. Füge eine **Web**-Weiterleitungs-URI hinzu: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Verwende für die lokale Entwicklung die Heym-Origin deines Browsers mit demselben Pfad.
3. Füge unter **API permissions** die delegierten Microsoft Graph-Berechtigungen `Mail.ReadWrite`, `Mail.Send`, `User.Read` und `offline_access` hinzu. Wenn deine Organisation Benutzern nicht erlaubt, Apps zuzustimmen, klickt ein Administrator auf **Grant admin consent**.
4. Erstelle unter **Certificates & secrets** ein Client Secret und kopiere dessen **Value**.
5. Öffne **Dashboard → Anmeldedaten → Neu → Outlook Mail (OAuth2)**, gib einen Namen, die **Application (client) ID**, das Client Secret und den **Tenant** ein, klicke dann auf **Verbinden** und melde dich mit dem zu überwachenden Postfach an.

| Tenant | Wer sich verbinden kann |
|--------|-----------------|
| `common` (Standard) | Geschäftliche, schulische und persönliche Microsoft-Konten |
| `organizations` | Jedes geschäftliche oder schulische Konto |
| `consumers` | Nur Outlook.com-, Hotmail- und Live-Konten |
| Eine Tenant-ID oder -Domain, zum Beispiel `contoso.com` | Konten dieser einen Organisation |

Tokens werden verschlüsselt gespeichert und automatisch aktualisiert. `Mail.ReadWrite` erlaubt Heym, E-Mails zu lesen, sie als gelesen zu markieren und zwischen Ordnern zu verschieben, und `Mail.Send` erlaubt [Outlook senden](./outlook-send-node.md), vom Postfach aus zu senden. Heym löscht E-Mails nie dauerhaft. Die Anmeldedaten zeigen nach dem Verbinden die verbundene Adresse an.

### 2. Den Knoten zu deinem Workflow hinzufügen

1. Ziehe **Outlook Trigger** auf den Canvas und wähle deine `outlook`-Anmeldedaten.
2. Wähle eine **Mailbox**. Wähle für **A folder…** einen der Ordner des Kontos aus der Liste; verschachtelte Ordner zeigen ihren Pfad.
3. Aktiviere **Flagged email only**, um nur für E-Mails Ausführungen zu starten, die du markierst.
4. Optional kannst du unter **Only email sent to** Adressen auflisten. Die eigenen Adressen des Kontos (die primäre Adresse und die Aliase) erscheinen als Chips, auf die du klicken kannst.
5. Wähle, was **After the run starts** passiert, und aktiviere **Download attachments to Drive**, wenn ein späterer Knoten die Dateien benötigt.

### Exchange Server (On-Premises)

Für eine Organisation, die einen eigenen Exchange Server anstelle von Microsoft 365 betreibt, wähle in den `outlook`-Anmeldedaten **Sign in with → Exchange Server (on-premises)** und gib die E-Mail-Adresse und das Windows-Passwort ein; der Benutzername (bei leerem Feld wird die E-Mail-Adresse verwendet) und der Server sind optional. Heym liest das Postfach über Exchange Web Services; siehe [Exchange Server-Anmeldung](../reference/integrations.md#exchange-server-on-premises). Jedes Postfach funktioniert außer **Focused** und **Other**, die Exchange Server nicht hat. Wenn Exchange das Passwort verweigert, stellt der Trigger das Abfragen ein, bis die Anmeldedaten aktualisiert werden.

<a id="mailboxes"></a>

## Postfächer

| `outlookMailbox` | Startet eine Ausführung für |
|------------------|------------------|
| `inbox` | Jede im Posteingang empfangene E-Mail |
| `focused` | Posteingangs-E-Mail in **Focused** |
| `other` | Posteingangs-E-Mail in **Other** |
| `important` | E-Mail mit hoher Wichtigkeit, in jedem Ordner, der E-Mails empfängt |
| `sent` | E-Mail, die das Konto sendet (Sent Items) |
| `all` | Alle empfangenen E-Mails, archivierte und abgelegte eingeschlossen. Sent Items, Drafts, Deleted Items, Junk Email und Outbox bleiben ausgenommen |
| `folder` | E-Mail im gewählten Ordner, zum Beispiel einem, in den eine Outlook-Regel E-Mails ablegt |

Eine Ausführung startet, wenn eine E-Mail im Postfach empfangen wird. E-Mails, die eine Outlook-Regel in einen Ordner ablegt, zählen für diesen Ordner. Das manuelle Verschieben älterer E-Mails in einen Ordner startet keine Ausführung; verwende **Flagged email only**, wenn du ältere E-Mails selbst auswählen möchtest.

<a id="flagged-email"></a>

## Markierte E-Mails

Mit aktiviertem **Flagged email only** (`outlookFlaggedOnly`) starten nur markierte E-Mails im gewählten Postfach eine Ausführung:

- Das Markieren einer E-Mail startet ihre Ausführung bei der nächsten Abfrage, unabhängig davon, wie alt die E-Mail ist.
- Eine E-Mail, die bereits markiert eintrifft (zum Beispiel durch eine Regel), startet ebenfalls eine Ausführung.
- E-Mails, die markiert waren, bevor der Trigger eingeschaltet wurde, starten keine Ausführungen.
- Das Aufheben der Markierung und erneute Markieren einer E-Mail startet eine weitere Ausführung. Das Abschließen einer Markierung zählt als Aufheben der Markierung.

Die Option lässt sich mit jedem Postfach kombinieren: **Inbox** plus **Flagged email only** reagiert auf Markierungen im Posteingang, **All mail** auf Markierungen überall. Der Trigger verfolgt bis zu 1.000 markierte E-Mails pro Postfach.

## Aliase

Mit Adressen unter **Only email sent to** (`outlookAliases`) startet eine E-Mail nur dann eine Ausführung, wenn eine davon unter ihren `To`-, `Cc`-, `Delivered-To`-, `X-Original-To`- oder `X-Forwarded-To`-Adressen ist. Der Abgleich ignoriert Groß-/Kleinschreibung.

Verwende es für:

- einen Microsoft 365-Alias (eine zusätzliche Adresse des Postfachs) wie `sales@contoso.com`,
- eine Plus-Adresse wie `me+invoices@contoso.com`. Eine Plus-Adresse passt nur auf sich selbst.

<a id="after-the-run-starts"></a>

## Nach dem Start der Ausführung

| `outlookAfterAction` | Wirkung in Outlook |
|----------------------|-------------------|
| `none` | Nichts. Die E-Mail bleibt, wie sie ist (Standard) |
| `markRead` | Markiert die E-Mail als gelesen |
| `archive` | Verschiebt sie in den Ordner „Archiv“ |
| `markReadAndArchive` | Beides |
| `delete` | Verschiebt sie in Deleted Items, wo sie wiederherstellbar bleibt |

Heym führt die Aktion aus, sobald die Ausführung der E-Mail gestartet ist, unabhängig vom Ergebnis der Ausführung, auch wenn die Ausführung auf eine menschliche Überprüfung wartet oder auf einer anderen [Instanz](../reference/cluster.md) läuft. Konnte die Ausführung überhaupt nicht gestartet werden, bleibt die E-Mail unberührt. Eine Aktion, die Outlook verweigert (zum Beispiel **Archive** in einem Postfach ohne Archivordner), wird protokolliert, und die nächste E-Mail läuft weiterhin. Heym löscht E-Mails nie dauerhaft.

## Trigger-Semantik

- Die erste Abfrage zeichnet auf, wo das Postfach sich befindet, und spielt ältere E-Mails **nicht** erneut ab.
- Jede neue E-Mail startet eine separate Ausführung mit `trigger_source = "outlook"`, höchstens einmal, auch bei Installationen mit mehreren Workern und mehreren Instanzen.
- E-Mails, die bis zu 10 Minuten nach ihrem Empfang im Postfach auftauchen, starten weiterhin ihre Ausführung.
- Eine Abfrage verarbeitet höchstens 50 E-Mails; der Rest läuft bei der nächsten Abfrage.
- Das Ändern des Kontos, des Postfachs, des Ordners oder von **Flagged email only** zeichnet erneut auf, wo das Postfach sich befindet, ohne Ausführungen zu starten.
- Das Ausschalten und erneute Einschalten des Triggers beginnt beim Postfach in seinem dann aktuellen Zustand.

<a id="output-fields"></a>

## Ausgabefelder

Die `email`-Payload hat dieselben Felder wie der [IMAP-Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), ohne die IMAP-`uid`, plus:

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook-Nachrichten-ID (bleibt gleich, wenn die E-Mail zwischen Ordnern verschoben wird) |
| `$nodeLabel.email.conversationId` | Outlook-Konversations-ID |
| `$nodeLabel.email.folderId` | ID des Ordners, in dem die E-Mail liegt |
| `$nodeLabel.email.categories` | Die Outlook-Kategorien der E-Mail, zum Beispiel `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` oder `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` oder `other` |
| `$nodeLabel.email.flagged` | Ob die E-Mail markiert ist |
| `$nodeLabel.email.isRead` | Ob die E-Mail gelesen war, als die Abfrage sie sah |
| `$nodeLabel.email.webLink` | Link, der die E-Mail in Outlook im Web öffnet |
| `$nodeLabel.email.snippet` | Die kurze Vorschau von Outlook für den Textkörper |
| `$nodeLabel.attachments` | Ein Eintrag pro Anhang, in E-Mail-Reihenfolge |
| `$nodeLabel.file_ids` | Drive-Datei-IDs der gespeicherten Anhänge; `[]`, wenn die Option aus ist |
| `$nodeLabel.triggered_at` | ISO-Zeitstempel für die Workflow-Ausführung |

<a id="attachments-in-heym-drive"></a>

## Anhänge in Heym Drive

**Download attachments to Drive** funktioniert wie beim [IMAP-Trigger](./imap-trigger-node.md#attachments-in-heym-drive): dieselben `attachments`-Elementfelder und `skipped_reason`-Werte, höchstens 10 Anhänge pro E-Mail, jeder innerhalb des Dateigrößenlimits von Drive. Heym ruft die E-Mail während der Ausführung erneut über ihre Outlook-ID ab, sodass eine E-Mail, die durch die Aktion nach der Ausführung in „Archiv“ oder Deleted Items verschoben wurde, weiterhin gelesen werden kann. Diese Ausführungen bleiben auf der [Hauptinstanz](../reference/cluster.md), wo die Drive-Dateien liegen.

## Beispiel-Workflows

**Fokussierter Posteingang → zusammenfassen → als gelesen markieren**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger**-Label `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM**-Benutzernachricht: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**E-Mail markieren → eine Folgeaufgabe erstellen**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger**-Label `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** on
- **Agent**-Benutzernachricht: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Rechnungsordner → die PDFs lesen → archivieren**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger**-Label `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent**-Benutzernachricht: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Hinweise

- Verwende den [Gmail-Trigger](./gmail-trigger-node.md) für Gmail und den [IMAP-Trigger](./imap-trigger-node.md) für andere E-Mail-Anbieter. Microsoft 365 akzeptiert keine Passwörter mehr über IMAP, daher ist dieser Knoten für Outlook-Postfächer vorzuziehen.
- Der Trigger liest das eigene Postfach des angemeldeten Benutzers.
- Anhang-Inhalte gelangen nie in die Workflow-Eingabe oder den Ausführungsverlauf; nur Metadaten tun das.
- Ein Workflow, der `sent` überwacht und außerdem E-Mails über dasselbe Konto sendet, startet sich selbst erneut. Filtere zuerst nach Empfänger oder Betreff.

## Verwandte Themen

- [Trigger](../reference/triggers.md): jeder Einstiegspunkt eines Workflows
- [Drittanbieter-Integrationen](../reference/integrations.md#outlook-mail-oauth2): Einrichtung der Outlook-Anmeldedaten
- [Freigabe von Anmeldedaten](../reference/credentials-sharing.md#outlook-mailbox-access): was die Freigabe von Outlook-Anmeldedaten erlaubt
- [Outlook senden](./outlook-send-node.md): vom selben Outlook-Postfach antworten
- [E-Mail senden](./send-email-node.md): eingehende E-Mails per SMTP beantworten oder weiterleiten
