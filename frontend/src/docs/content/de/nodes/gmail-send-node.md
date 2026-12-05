# Gmail senden

Der **Gmail Send**-Knoten versendet eine E-Mail von einem Gmail- oder Google Workspace-Konto über die Gmail API, mit denselben `gmail`-Anmeldedaten wie der [Gmail-Trigger](./gmail-trigger-node.md). Er hat jedes Feld des Knotens [E-Mail senden](./send-email-node.md) (An, Cc, Bcc, Betreff, Textkörper und Drive-Anhänge), und weder ein App Password noch ein SMTP-Server müssen eingerichtet werden. Die gesendete E-Mail erscheint im **Gesendet**-Ordner des Kontos.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail`-Anmeldedaten (Google OAuth) |
| `fromAddress` | expression | Optional. Eine der **Send mail as**-Adressen des Kontos. Bleibt das Feld leer, wird als das Konto gesendet, mit dem Namen, den Gmail dafür anzeigt |
| `to` | expression | Empfänger. Für mehrere durch Kommas getrennt; ein Name in Anführungszeichen wie `"Doe, John" <john@example.com>` zählt als ein Empfänger |
| `cc` | expression | Carbon-Copy-Empfänger |
| `bcc` | expression | Blind-Carbon-Copy-Empfänger. Für andere Empfänger unsichtbar |
| `subject` | expression | E-Mail-Betreff |
| `emailBody` | expression | E-Mail-Textkörper. Ein Textkörper mit HTML-Tags wie `<p>`, `<div>`, `<table>` oder `<br>` wird als HTML mit einer Plain-Text-Alternative gesendet |
| `attachments` | expression | Durch Kommas getrennte [Drive](./drive-node.md)-Datei-IDs zum Anhängen. Nur Dateien, die dem Workflow-Eigentümer gehören oder mit einem seiner Teams geteilt wurden, können angehängt werden |

Ein leerer Betreff oder Textkörper bleibt leer. Jedes Textfeld akzeptiert `$`-Ausdrücke, und jedes davon kann einem [Agent](./agent-node.md) überlassen werden, wenn der Knoten als Tool angehängt ist.

## Einrichtungsanleitung

1. Erstelle `gmail`-Anmeldedaten wie in der [Einrichtung des Gmail-Triggers](./gmail-trigger-node.md#setup-guide) beschrieben. Dieselben Anmeldedaten lesen und senden E-Mails: `gmail.modify` deckt beides ab, daher können Anmeldedaten, die bereits einen Gmail-Trigger ausführen, senden, ohne erneut verbunden zu werden.
2. Ziehe **Gmail Send** auf den Canvas und wähle die Anmeldedaten aus.
3. Lasse **From** leer, um als das Konto zu senden, oder klicke auf eine der Kontoadressen, die darunter angezeigt werden. Die Liste enthält die primäre Adresse und die in den Gmail-Einstellungen eingerichteten **Send mail as**-Aliase.
4. Fülle **To**, **Subject** und **Body** aus und optional **Cc**, **Bcc** und **Attachments**.

## Absenderadresse

Gmail sendet nur als eine Adresse, die dem Konto gehört: die primäre Adresse oder ein verifizierter **Send mail as**-Alias. Nennt **From** eine andere Adresse, schlägt der Knoten mit einem klaren Fehler fehl, bevor etwas gesendet wird, statt dass Gmail stillschweigend von der primären Adresse sendet.

## Beispiel

Beantworte eine E-Mail, mit der ein Gmail-Trigger mit der Bezeichnung `supportGmail` die Ausführung gestartet hat:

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

## Hinweise

- Gmail akzeptiert Nachrichten bis 35 MB, Anhänge eingeschlossen.
- `message_id` und `thread_id` sind die Gmail-IDs für die gesendete E-Mail, für einen späteren Knoten, der sie mit einem Label versieht oder nachschlägt.
- Eine Ausführung mit Anhängen läuft auf der Hauptinstanz eines Clusters, wo die Drive-Dateien gespeichert sind. Ohne Anhänge kann sie auf jeder Instanz laufen.
- Verwende [E-Mail senden](./send-email-node.md) für andere E-Mail-Anbieter.

## Verwandte Themen

- [Gmail-Trigger](./gmail-trigger-node.md): einen Workflow bei neuer Gmail-E-Mail starten
- [Outlook senden](./outlook-send-node.md): derselbe Knoten für Outlook und Microsoft 365
- [E-Mail senden](./send-email-node.md): über einen beliebigen SMTP-Server senden
- [Drittanbieter-Integrationen](../reference/integrations.md#gmail-oauth2): Einrichtung der Gmail-Anmeldedaten
- [Freigabe von Anmeldedaten](../reference/credentials-sharing.md#gmail-mailbox-access): was die Freigabe von Gmail-Anmeldedaten erlaubt
