# Slack-Trigger

Der **Slack Trigger**-Knoten ist ein Eingabe-freier Einstiegspunkt, der Slack Events API-Webhooks empfängt und einen Workflow automatisch startet. Er verarbeitet die URL-Verifizierungs-Challenge von Slack und verifiziert Anfragesignaturen mit einem Signing Secret.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.event`, `$nodeLabel.headers` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | `slack_trigger`-Anmeldedaten oder `slack_bot`-Anmeldedaten mit einem Signing Secret |
| `slackEventScope` | string | Was einen Lauf startet: `all` (Standard, jedes Ereignis), `messages` (die Nachricht einer Person in einem Kanal oder einer DM), `directMessages` (DMs an den Bot), `mentions` (der Bot wird erwähnt), `channel` (Nachrichten in einem Kanal) |
| `slackEventChannel` | string | Kanal-ID für den Bereich `channel`, z. B. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Nur Nachrichten mit Dateien**: Ein Lauf startet nur, wenn die Nachricht Dateien enthält. Folge dem Trigger mit **Dateien herunterladen** eines [Slack](./slack-node.md)-Knotens, um sie in Heym Drive zu speichern. |

## Eine Slack-App, viele Workflows

Eine Slack-App hat genau eine Event-Subscriptions-Request-URL. Verwende die Events-URL der Anmeldedaten, `<Heym URL>/api/slack/events/<credential id>`, die im Knotenpanel und im Slack-Bot-Anmeldedaten-Dialog angezeigt wird. Jeder Slack Trigger, der diese Anmeldedaten verwendet, hört die Ereignisse der App, und jeder startet nur für seinen eigenen Bereich: Ein Workflow kann DMs beantworten, während ein anderer `#support` überwacht. Die eigene Webhook-URL des Knotens funktioniert weiterhin, wenn nur dieser eine Workflow die App hören soll.

## Direktnachrichten

Um bei DMs zu starten, benötigt die App den `im:history`-Scope, das Bot-Ereignis `message.im` und den aktivierten **Messages Tab** mit „Allow users to send Slash commands and messages from the messages tab“. Das Manifest aus Slack-Bot-Anmeldedaten setzt alle drei. Eine DM kommt mit `$nodeLabel.event.channel_type` gleich `im` an, und eine Antwort an `$nodeLabel.event.channel` antwortet in derselben DM.

## Einrichtungsanleitung

### 1. `slack_trigger`-Anmeldedaten erstellen

1. Gehe zu **Settings → Credentials → New Credential**
2. Wähle den Typ **Slack Trigger (Signing Secret)**
3. Füge das **Signing Secret** aus deiner Slack-App ein:
   - In Slack: **App-Einstellungen → Grundlegende Informationen → App-Anmeldedaten → Signing Secret**
4. Speichere die Anmeldedaten

### 2. Den Knoten zu deinem Workflow hinzufügen

1. Öffne den Workflow-Canvas
2. Ziehe **Slack Trigger** aus dem Knoten-Panel auf den Canvas
3. Klicke auf den Knoten, um das Properties-Panel zu öffnen
4. Wähle deine `slack_trigger`-Anmeldedaten aus
5. Kopiere die **Webhook URL**, die im Panel angezeigt wird

### 3. Deine Slack-App konfigurieren

1. Gehe in deinen Slack-App-Einstellungen zu **Event Subscriptions**
2. Aktiviere **Enable Events**
3. Füge die Webhook URL in das Feld **Request URL** ein
4. Slack sendet eine URL-Verifizierungs-Challenge — Heym antwortet automatisch innerhalb von Millisekunden
5. Das Feld wird grün: ✓ Verified
6. Abonniere die **Bot Events**, die du benötigst (z. B. `message.channels`, `reaction_added`)
7. Speichere deine Änderungen und installiere die App bei Aufforderung erneut in deinem Workspace

## Ausgabefelder

Nachdem der Knoten ausgelöst wurde, können nachgelagerte Knoten auf Folgendes zugreifen:

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.event` | Vollständiges Slack-Event-Objekt |
| `$nodeLabel.event.type` | Event-Typ (z. B. `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Nachrichtentext (falls zutreffend) |
| `$nodeLabel.event.user` | Slack-Benutzer-ID, die das Event ausgelöst hat |
| `$nodeLabel.event.channel` | Kanal-ID |
| `$nodeLabel.event.ts` | Event-Zeitstempel |
| `$nodeLabel.event.files` | Mit der Nachricht geteilte Dateien, sofern vorhanden |
| `$nodeLabel.headers` | Bereinigte HTTP-Header von Slack |

## Beispiel-Workflow

**Slack-Nachricht → LLM-Antwort → Slack senden:**

```
slackTrigger → llm → slack
```

- **slackTrigger**-Label: `slackEvent`
- **LLM**-Benutzernachricht: `"Reply to this Slack message: $slackEvent.event.text"`
- **Slack**-Nachricht: `$llm.text`

## Sicherheit

- Anfragen werden mit **HMAC-SHA256** und deinem Signing Secret verifiziert
- Zeitstempel, die älter als **5 Minuten** sind, werden abgelehnt (Schutz vor Replay-Angriffen)
- Sensible Header (`x-slack-signature`, `authorization` usw.) werden entfernt, bevor sie nachgelagerte Knoten erreichen
- Wenn keine Anmeldedaten gesetzt sind, läuft der Knoten ohne Verifizierung — nur für lokale Tests empfohlen

## Hinweise

- Heym antwortet sofort mit `200 OK` und führt den Workflow im Hintergrund aus — dies erfüllt Slacks 3-Sekunden-Antwortanforderung
- Die Webhook URL wird aus der Knoten-ID abgeleitet und ändert sich nie, auch nicht nach Workflow-Umbenennungen
- Nur ein `slackTrigger`-Knoten pro Workflow ist erforderlich; verwende nachgelagerte **Switch**- oder **Condition**-Knoten, um verschiedene Event-Typen weiterzuleiten
