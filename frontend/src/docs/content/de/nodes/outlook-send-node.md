# Outlook senden

Der **Outlook Send**-Knoten versendet eine E-Mail von einem Outlook.com- oder Microsoft 365-Postfach (geschäftlich oder schulisch) über Microsoft Graph. Er hat jedes Feld des Knotens [E-Mail senden](./send-email-node.md) (An, Cc, Bcc, Betreff, Textkörper und Drive-Anhänge) und verwendet dieselben `outlook`-Anmeldedaten wie der [Outlook-Trigger](./outlook-trigger-node.md). Microsoft schafft die Passwortanmeldung für SMTP ab, daher ist dies der Weg, um von einem Microsoft-Postfach aus zu senden. Die gesendete E-Mail erscheint in den **Sent Items** des Postfachs.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook`-Anmeldedaten (Microsoft OAuth) |
| `fromAddress` | expression | Optional. Eine andere Adresse, von der gesendet wird: ein Alias des Kontos oder ein freigegebenes Postfach, als das es senden darf. Bleibt das Feld leer, wird als das angemeldete Konto gesendet |
| `to` | expression | Empfänger. Für mehrere durch Kommas getrennt; ein Name in Anführungszeichen wie `"Doe, John" <john@example.com>` zählt als ein Empfänger |
| `cc` | expression | Carbon-Copy-Empfänger |
| `bcc` | expression | Blind-Carbon-Copy-Empfänger. Für andere Empfänger unsichtbar |
| `subject` | expression | E-Mail-Betreff |
| `emailBody` | expression | E-Mail-Textkörper. Ein Textkörper mit HTML-Tags wie `<p>`, `<div>`, `<table>` oder `<br>` wird als HTML gesendet, alles andere als Text |
| `attachments` | expression | Durch Kommas getrennte [Drive](./drive-node.md)-Datei-IDs zum Anhängen. Nur Dateien, die dem Workflow-Eigentümer gehören oder mit einem seiner Teams geteilt wurden, können angehängt werden |

Ein leerer Betreff oder Textkörper bleibt leer. Jedes Textfeld akzeptiert `$`-Ausdrücke, und jedes davon kann einem [Agent](./agent-node.md) überlassen werden, wenn der Knoten als Tool angehängt ist.

## Einrichtungsanleitung

1. Erstelle `outlook`-Anmeldedaten wie in der [Einrichtung des Outlook-Triggers](./outlook-trigger-node.md#setup-guide) beschrieben. Zum Senden wird neben `Mail.ReadWrite`, `User.Read` und `offline_access` die delegierte Microsoft Graph-Berechtigung `Mail.Send` benötigt.
2. Ziehe **Outlook Send** auf den Canvas und wähle die Anmeldedaten aus.
3. Lasse **From** leer, um als das Konto zu senden, oder gib eine andere Adresse ein. Die eigenen Adressen des Kontos werden unter dem Feld angezeigt.
4. Fülle **To**, **Subject** und **Body** aus und optional **Cc**, **Bcc** und **Attachments**.

### Vor Outlook Send verbundene Anmeldedaten

Outlook-Anmeldedaten, die verbunden wurden, bevor dieser Knoten existierte, haben nur `Mail.ReadWrite` erhalten, was nicht senden kann. Die zugehörigen Trigger funktionieren weiterhin. Um damit zu senden, füge `Mail.Send` zu den API-Berechtigungen der App hinzu, öffne dann die Anmeldedaten unter **Anmeldedaten** und klicke erneut auf **Verbinden**. Bis dahin zeigt der Knoten einen Hinweis unter den Anmeldedaten an, und eine Ausführung schlägt fehl, bevor gesendet wird.

### Exchange Server (On-Premises)

`outlook`-Anmeldedaten, die sich bei einem eigenen Exchange Server einer Organisation anmelden, senden über Exchange Web Services und behalten eine Kopie in den Sent Items. Es sind keine `Mail.Send`-Berechtigung und kein erneutes Verbinden erforderlich; siehe [Exchange Server-Anmeldung](../reference/integrations.md#exchange-server-on-premises).

## Absenderadresse

Exchange entscheidet, wer als welche Adresse senden darf. Das Senden von einem Alias funktioniert, wenn die Organisation es erlaubt, und das Senden von einem freigegebenen Postfach erfordert die **Send As**-Berechtigung für dieses Postfach. Wenn Microsoft die From-Adresse verweigert, schlägt der Knoten mit der Begründung von Microsoft fehl.

## Beispiel

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Hinweise

- Große Anhänge (3 MB und mehr) werden in Teilen hochgeladen, sodass eine Nachricht so groß sein kann, wie das Postfach erlaubt (standardmäßig 35 MB in Microsoft 365).
- Eine Ausführung mit Anhängen läuft auf der Hauptinstanz eines Clusters, wo die Drive-Dateien gespeichert sind. Ohne Anhänge kann sie auf jeder Instanz laufen.
- Verwende [E-Mail senden](./send-email-node.md) für andere E-Mail-Anbieter.

## Verwandte Themen

- [Outlook-Trigger](./outlook-trigger-node.md): einen Workflow bei neuer Outlook-E-Mail starten
- [Gmail senden](./gmail-send-node.md): derselbe Knoten für Gmail
- [E-Mail senden](./send-email-node.md): über einen beliebigen SMTP-Server senden
- [Drittanbieter-Integrationen](../reference/integrations.md#outlook-mail-oauth2): Einrichtung der Outlook-Anmeldedaten
- [Freigabe von Anmeldedaten](../reference/credentials-sharing.md#outlook-mailbox-access): was die Freigabe von Outlook-Anmeldedaten erlaubt
