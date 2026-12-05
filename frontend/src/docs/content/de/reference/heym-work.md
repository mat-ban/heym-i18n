# Heym Work

**Heym Work** ist eine zweite Benutzeroberfläche für Unternehmensteams, die auf Heym aufbaut. Benutzer beschreiben eine Aufgabe in eigenen Worten, beantworten einige Fragen und erhalten einen Workflow, den Heym erstellt und getestet hat. Sie arbeiten auf für sie erstellten Seiten, beantworten Überprüfungen und sehen jeden Durchlauf mit dem zugehörigen Namen. Heym führt jede Aufgabe im Hintergrund aus.

Heym Work läuft als eigener Container neben Heym, mit einer separaten Lizenz des Heym-Teams. Erfahren Sie mehr und fordern Sie eine Testversion unter [heym.run/enterprise](https://heym.run/enterprise) an. Sehen Sie sich den [Heym Work-Film](https://youtu.be/5Z2gGo6bcpU) für eine zweiminütige Tour an.

## Was Unternehmensteams erhalten

| Bereich | Funktion |
|---------|----------|
| **Chat** | Beschreiben Sie eine Aufgabe per Texteingabe oder Sprache. Heym fragt nach benötigten Informationen, erstellt den Workflow, testet ihn und markiert ihn als Verifiziert. |
| **Flows** | Editoren erstellen einen Flow aus Optionen statt auf einer Arbeitsfläche: was ihn startet, ein optionaler KI-Entwurf und Aktionen in Slack, Google Sheets und E-Mail. Antworten aus Slack setzen den Lauf fort, und Freigaben warten auch in der Aktivität. Siehe [Flows](#flows). |
| **Seiten** | Angeheftete Seiten mit Widgets: Zahlen, Diagramme, Tabellen mit Status-Chips, HTML cards, Datei-Uploads und Genehmigungen. Eine Tabellenzeile kann eine eigene Detailseite öffnen. |
| **Genehmigungen** | Überprüfungen aus [Human-in-the-Loop](./human-in-the-loop.md)-Schritten warten in Aktivitäten und auf Seiten mit den Optionen Genehmigen, Änderungen anfordern und Ablehnen. |
| **Aktivität** | Jeder Durchlauf mit der Person, die ihn gestartet hat, und der ausführenden Instanz. |
| **Rollen** | Eigentümer, Editor und Betrachter. Die Anmeldung erfolgt über das von Heym bereits genutzte [Single Sign-On](./sso.md). |
| **Brancheneditionen** | Editionen für Recht, Bildung, Finanzen, Logistik, Energie und E-Commerce enthalten vorgefertigte Seiten, Beispieldaten und Workflows für die jeweilige Branche. |

## Flows

**Flows** befindet sich im Menü von Heym Work für Editoren und Eigentümer. Ein Flow wird aus Optionen statt aus Knoten erstellt, und Heym Work speichert ihn als normalen Heym-Workflow über die Heym-API im Namen der Person, die ihn erstellt hat. Die Zugriffsregeln, der Bearbeitungsverlauf und die Trigger-Synchronisation von Heym gelten wie im Editor, und jeder Lauf wird wie jeder andere in der Aktivität angezeigt.

| Teil | Optionen |
|---|---|
| **Was ihn startet** | Auf Anforderung, nach Zeitplan, bei einer Slack-Nachricht, wenn sich ein Google Sheets-Tab ändert (Zeilen hinzugefügt, geändert oder gelöscht) oder wenn eine E-Mail in einem Gmail-Konto, einem Outlook- oder Microsoft 365-Postfach oder einem IMAP-Posteingang eingeht. Ein Gmail-Trigger kann den Posteingang oder einen Tab wie Primary, Important, Starred, Sent, all mail oder ein Label überwachen, nur auf ausgewählte Adressen reagieren und die E-Mail nach dem Start des Laufs als gelesen markieren, archivieren oder in den Papierkorb verschieben. Ein Outlook-Trigger kann den Posteingang, Focused oder Other, high importance, Sent Items, all mail oder einen Ordner überwachen, nur auf markierte E-Mails oder ausgewählte Adressen reagieren und die E-Mail nach dem Start des Laufs als gelesen markieren, nach Archive verschieben oder nach Deleted Items verschieben. Die Verbindung **Email inbox** listet Gmail-Konten, Outlook-Postfächer und IMAP-Posteingänge zusammen auf, und die gewählte entscheidet, welchen Trigger der Flow verwendet. Vor Gmail gespeicherte Flows behalten ihren IMAP-Posteingang. Sheet- und E-Mail-Trigger prüfen alle 1, 5, 15 oder 60 Minuten. |
| **KI-Entwurf** (optional) | Ein Modell und Anweisungen wandeln den Auslöser des Flows in Text für die nachfolgenden Schritte um. Ein Flow, der nicht über ein Sheet oder eine E-Mail gestartet wird, kann zunächst aktuelle Slack-Nachrichten aus einem Kanal oder Thread lesen. |
| **Was als Nächstes passiert** | Aktionen der Reihe nach, in jedem der drei Werkzeuge, unabhängig davon, was den Flow gestartet hat. **Slack:** Kanalnachricht, Direktnachricht, Formular, Nachricht mit Schaltflächen, Freigabe, Thread-Antwort, Nachrichtenaktualisierung und Endergebnis. **Google Sheets:** Zeile hinzufügen oder die geänderte Zeile aktualisieren. **E-Mail:** E-Mail aus einem Gmail-Konto, einem Outlook- oder Microsoft 365-Postfach oder einem SMTP-Server senden. Die Verbindung **Email sending** listet alle drei zusammen auf, und die gewählte entscheidet, welcher Knoten sendet. |

- **Antworten setzen den Lauf fort.** Eine Freigabe, Schaltflächen oder ein Formular unterbrechen den Lauf, bis jemand in Slack antwortet. Eine Freigabe wartet auch in der Aktivität, und eine Entscheidung an beiden Orten entfernt die Schaltflächen aus der Slack-Nachricht. Spätere Slack-Schritte verbleiben im Thread der ersten Nachricht.
- **Eine Verbindungskarte.** Jeder Flow zeigt den Slack-Arbeitsbereich, das Google Sheets-Konto und die Posteingänge an, aus denen er liest und mit denen er sendet. Dies sind Heym-Anmeldedaten: **Slack Bot** (ein Bot-Token, `xoxb-…`), **Google Sheets**, **Gmail**, **Outlook**, **IMAP** und **SMTP**; fehlende Anmeldedaten können direkt aus dem Flow heraus hinzugefügt werden.
- **Eine Slack-App für jeden Flow.** Setzen Sie in der Slack-App die Interaktivitäts-Request-URL auf `https://<Ihr Heym>/api/slack/interactions/<Anmeldedaten-ID>` und die Event-Subscriptions-Request-URL auf `https://<Ihr Heym>/api/slack/events/<Anmeldedaten-ID>`. Heym Work zeigt beide für die gewählte Verbindung an. Jeder Flow mit diesen Anmeldedaten teilt sie.
- **Slack-Trigger wählen aus, worauf sie hören:** Nachrichten in Kanälen und DMs, Direktnachrichten an den Bot, Erwähnungen des Bots oder Nachrichten in einem einzelnen Kanal. Eigene Beiträge des Bots starten niemals einen Flow.
- **Voraussetzungen.** Flows erfordern Heym 0.0.131 oder neuer.

Die von einem Flow erstellten Schritte sind dieselben Knoten, die Sie auch auf der Arbeitsfläche verwenden können: [Slack](../nodes/slack-node.md), [Slack-Trigger](../nodes/slack-trigger-node.md), [Google Sheets](../nodes/google-sheets-node.md), [Google Sheets-Trigger](../nodes/google-sheets-trigger-node.md), [Gmail-Trigger](../nodes/gmail-trigger-node.md), [Outlook-Trigger](../nodes/outlook-trigger-node.md), [IMAP-Trigger](../nodes/imap-trigger-node.md), [Gmail Send](../nodes/gmail-send-node.md), [Outlook Send](../nodes/outlook-send-node.md), [Send Email](../nodes/send-email-node.md) und [Cron](../nodes/cron-node.md).

## Heym Work verbinden

Sehen Sie sich das [Installationsvideo](https://youtu.be/zXGfg1HPSLk) für die gesamte Einrichtung an, vom ersten Befehl bis zur Startseite.

Die Verbindung wird unter **Einstellungen → Heym Work** eingerichtet. Dieser Reiter wird nur für Instanz-Administratoren angezeigt, die in `HEYM_ADMIN_EMAILS` aufgeführt sind.

| Feld | Funktion |
|------|----------|
| **Heym Work-Adresse** | Die Adresse, unter der Heym Work ausgeführt wird, z. B. `https://work.example.com`. Die Anmeldung leitet dorthin zurück. Drücken Sie **Speichern**. |
| **Integrationsschlüssel** | **Schlüssel generieren** erstellt den Schlüssel, den Heym Work für jede Anfrage an Heym verwendet. Er wird einmalig mit einer Kopierschaltfläche angezeigt. Heym speichert nur seinen Hashwert. |
| **Heym Work aktivieren** | Aktiviert die Verbindung. Hierfür sind zunächst die Adresse und ein Schlüssel erforderlich. |
| **Branchen- und Team-Editionen** | Rechts-, Bildungs-, Finanz-, Logistik-, Energie- und E-Commerce-Editionen sowie IT-, Vertriebs-, Marketing- und HR-Editionen für Unternehmensteams bieten Seiten, Beispieldaten und Workflows für diese Arbeit. |

Öffnen Sie anschließend die Heym Work-Adresse und schließen Sie die Einrichtung ab:

1. **Lizenz**: Geben Sie den Lizenzschlüssel des Heym-Teams ein.
2. **Heym**: Geben Sie die Heym-Adresse und den Integrationsschlüssel ein.
3. **Eigentümer**: Melden Sie sich mit einem Konto an, das als Heym Work-Eigentümer eingetragen ist.

Die Startseite öffnet sich, bereit für das Team.

### Schlüssel rotieren

**Schlüssel rotieren** ersetzt den Integrationsschlüssel. Heym Work stellt den Betrieb ein, bis der neue Schlüssel dort eingetragen wird, und alle in Heym Work angemeldeten Benutzer werden abgemeldet. Verwenden Sie diese Funktion, wenn der Schlüssel möglicherweise kompromittiert wurde oder eine Person das Team verlässt, die ihn eingesehen hat.

### Verbindung deaktivieren

Schalten Sie **Heym Work aktivieren** aus, um die Verbindung zu trennen. Heym Work fordert daraufhin erneut den Heym-Schlüssel an. Heym führt in jedem Fall weiterhin alle Workflows, Zeitpläne und Webhooks aus.

## Chat und MCP

Der [Chat-Reiter](../tabs/chat-tab.md#asking-about-heym-work) von Heym, [`heym_chat` über MCP](../tabs/mcp-tab.md#heym-agent) und der [A2A-Agent](./a2a.md) können Fragen zu Heym Work beantworten: die Welt, Flows, Skills, Discover und die Dokumentation von Heym Work. Der eigene Chat von Heym Work führt seine Turns in Heym aus und erhält dieselben Antworten.

- **Heym fragt Heym Work.** Für jeden Chat-Turn fragt Heym bei Heym Work ab, welche Tools die angemeldete Person verwenden darf, und leitet jeden Aufruf weiter. Heym Work entscheidet, was jede Rolle sehen darf, wie auf seinen Bildschirmen.
- **Heym muss die Adresse von Heym Work erreichen.** Heym ruft die **Heym Work-Adresse** unter Einstellungen → Heym Work auf. Wenn Heym sie nicht erreichen kann, meldet der Chat, dass Heym Work nicht antwortet, und fährt ohne Heym Work fort.
- **Jeder Aufruf trägt ein kurzlebiges Token.** Heym signiert ein Token für die Person, gebunden an den Integrationsschlüssel, fünf Minuten gültig (35 Minuten für das Starten einer Discover-Suche), und sendet es in einem Header. Heym speichert es nicht, und ohne den Integrationsschlüssel funktioniert es nicht. Heym folgt damit keinen Weiterleitungen.
- **Die Skills von Heym Work können Drive lesen.** Ein Skill, das Heym Work mit einer Chat-Nachricht sendet oder mit **Use in Workflow** auf einen Agenten setzt, erhält **Drive files** aktiviert, sodass sein Python die Drive-Dateien der Person lesen kann, etwa die in Heym Works Chat angehängten. Es liest nur, was diese Person öffnen kann.
- **Jeder Aufruf wird auditiert.** Heym schreibt für jeden Aufruf eine Zeile `work.assistant_call` in sein [Audit-Protokoll](./audit.md), und Heym Work zeichnet den Aufruf in seinem eigenen Protokoll auf.

## Sicherheitsmodell

- **Jede Änderung läuft über Heym.** Heym Work liest die angezeigten Daten aus der Heym-Datenbank und sendet jede Aktion über den schlüsselgeschützten Kanal an Heym, wo Heym die eigenen Zugriffsregeln anwendet. Heym Work speichert eigene Daten in einem separaten `heym_work`-Schema.
- **Der Schlüssel ist im Ruhezustand gehasht.** Heym vergleicht den Hashwert des übergebenen Schlüssels und speichert den Schlüssel selbst niemals.
- **Die Anmeldung verbleibt bei Heym.** Die Authentifizierung erfolgt über Heym mit dem jeweiligen Identity Provider, wenn [SSO](./sso.md) aktiviert ist.
- **Änderungen werden auditiert.** Das Speichern der Verbindung und das Rotieren des Schlüssels schreiben `work_integration.update`- und `work_integration.key_rotate`-Einträge in das [Audit-Protokoll](./audit.md).

## Lizenzierung

Heym Work benötigt einen eigenen Lizenzschlüssel, der vom Heym-Team ausgestellt wird. Heym Work sendet täglich die Lizenz-ID, eine Installations-ID, die Anzahl aktiver Benutzer in den letzten 30 Tagen, die Gesamtzahl der Mitglieder, die Anzahl der Durchläufe in den letzten 24 Stunden sowie die Versionen von Heym und Heym Work an heym.run. Workflow-Inhalte, Eingaben, Ausgaben und Anmeldedaten verbleiben vollständig auf Ihren Servern.

Falls die tägliche Synchronisierung für 30 Tage fehlschlägt, beginnt eine 14-tägige Nachfrist, nach deren Ablauf die Heym Work-Oberfläche einen Eigentümer zur Eingabe eines Schlüssels auffordert. Eine Testversion läuft bis zu ihrem letzten Tag und wird wieder aktiviert, sobald das Heym-Team sie verlängert, mit maximal einer Testversion pro Installation. Heym selbst läuft durchgehend weiter. Netzwerke ohne Internetzugang nutzen eine Offline-Lizenz über enterprise@heym.run.

## Videos

Alle Heym Work-Videos befinden sich in der [Heym Work-Playlist](https://www.youtube.com/playlist?list=PLBLCDjFQgoPQ).

## Verwandte Themen

- [Enterprise](./enterprise.md): Kommerzielle Lizenzierung und Support
- [Single Sign-On](./sso.md): Die von Heym Work verwendete Anmeldung
- [Human-in-the-Loop](./human-in-the-loop.md): Die in Heym Work angezeigten Prüfungen
- [Audit-Protokollierung](./audit.md): Die durch Verbindungsänderungen erzeugten Protokolleinträge
- [Einstellungen](./user-settings.md): Der Ort des Heym Work-Reiters
