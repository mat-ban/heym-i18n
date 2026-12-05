# Verschlüsselung des Ausführungsverlaufs

Die Verschlüsselung des Ausführungsverlaufs hält die Eingaben, Ausgaben und Knotenergebnisse der Ausführungen eines Workflows im Ruhezustand verschlüsselt. Standardmäßig kann sie niemand sehen, einschließlich des Workflow-Eigentümers und der Instanzadministratoren. Wenn jemand eine Ausführung benötigt, wird sie im [Ausführungsverlauf](./execution-history.md) entsperrt, wobei der Server sie für diese eine Anfrage entschlüsselt, und das Entsperren wird in der [Audit-Protokollierung](./audit.md) festgehalten.

## Wann du sie verwenden solltest

Verwende sie für Produktions-Workflows, deren Ausführungen Daten tragen, die niemand durchsuchen sollte: personenbezogene Daten aus Formularen, Chats und Postfächern, HR- und Lohnbuchhaltungsschritte, Patienten- oder Kundendatensätze, Zahlungsdetails. Der Workflow läuft weiter und behält seinen Verlauf; nur der Inhalt wird versiegelt, und ihn zu öffnen ist eine protokollierte Entscheidung statt eines Klicks, den jeder ausführen kann.

Der Bericht der [Workflow-Analyse](./workflow-analysis.md) empfiehlt, sie einzuschalten, wenn ein Workflow personenbezogene Daten zu verarbeiten scheint oder mit anderen Personen geteilt wird.

## Einschalten

Öffne den Workflow, hebe die Auswahl aller Knoten auf und aktiviere **Encrypt run history** im **Properties**-Panel auf Workflow-Ebene. Nur der Workflow-Eigentümer kann sie ändern; Mitwirkende sehen ihren Status. Jede Änderung wird als `workflow.run_history_encryption` mit `enabled=true` oder `enabled=false` protokolliert.

Die Einstellung gilt ab diesem Moment:

- Ausführungen, die geschrieben werden, während sie eingeschaltet ist, werden verschlüsselt, egal was sie gestartet hat: Webhooks, Trigger, Cron, MCP, das Portal, Boards, Dashboard-Widgets und Testläufe des Editors auf dem Canvas.
- Sub-Workflow-Ausführungen, die von einer verschlüsselten Ausführung gestartet werden, sind ebenfalls verschlüsselt.
- Das Ausschalten entschlüsselt nichts. Ausführungen, die aufgezeichnet wurden, während sie eingeschaltet war, bleiben verschlüsselt.

## Was gespeichert wird

| Bestandteil der Ausführung | Gespeichert als |
|-----------------|-----------|
| Eingaben, Ausgaben | Verschlüsselt |
| Knotenausgaben, Fehler, Tool-Aufrufe, Überprüfungsdetails | Verschlüsselt |
| Welche Knoten liefen, ihr Status und ihre Dauer | Im Klartext, damit Zeitleisten, Analysen und Warnungen weiter funktionieren |
| Status, Startzeit, Dauer, Trigger, Instanz | Im Klartext, wie bei jeder Ausführung |

Während eine Ausführung noch läuft, enthält die Registry-Zeile, aus der andere Instanzen sie lesen, ihre Eingaben und Knotenergebnisse auf dieselbe Weise versiegelt.

Eine Ausführung, die in einer [Warteschlange](./webhooks.md#concurrency-limit-and-queued-runs) wartet oder durch [Lastverteilung](./cluster.md) geht, hinterlässt ebenfalls eine Warteschlangenzeile. Die Eingaben und der Ausgabenteil des Ergebnisses sind mit demselben Schlüssel versiegelt, und die Instanz, die sie ausführt, entschlüsselt sie im Arbeitsspeicher.

Die Einstellung betrifft den Ausführungsverlauf. LLM- und Agent-Aufrufe werden außerdem als [Traces](../tabs/traces-tab.md) aufgezeichnet, die getrennt vom Ausführungsverlauf aufbewahrt werden.

Die Verschlüsselung ist AES-256-GCM. Jede Ausführung wird mit einem Schlüssel versiegelt, der dem Workflow-Eigentümer gehört und aus einem zufälligen Geheimnis abgeleitet wird, das für diesen Benutzer aufbewahrt wird. Das Geheimnis ist mit dem `ENCRYPTION_KEY` des Servers verpackt, wird von keiner API zurückgegeben und wird bei der [Schlüsselrotation](./security.md#rotating-the-key) wie Anmeldedaten erneut verschlüsselt. Jeder Chiffretext ist an seine eigene Ausführung gebunden und kann daher nicht auf eine andere kopiert werden.

## Eine Ausführung entsperren

Verschlüsselte Ausführungen zeigen ein Schloss-Symbol in beiden Verlaufsdialogen. Wenn du eine auswählst, erscheint **Encrypted run** anstelle ihrer Daten.

1. Klicke auf **Unlock**.
2. Bestätige im Dialog. Er informiert dich, dass dein Konto, der Workflow, die Ausführung und der Zeitpunkt in der Audit-Protokollierung festgehalten werden.
3. Die Ausführung öffnet sich mit ihren Eingaben, Ausgaben und Knotenergebnissen für den Rest der Sitzung.

Die Verlaufsdialoge erhalten die Daten einer verschlüsselten Ausführung nie, bevor sie entsperrt wird, sodass sie nicht vorher über das Netzwerk übertragen werden. Das Entsperren erfordert mindestens Lesezugriff auf den Workflow und wird für Eigentümer, Mitwirkende und Administratoren gleichermaßen als `workflow.history_unlock` mit den Feldern `permission` und `owned` protokolliert. Ein abgelehntes Entsperren wird mit `outcome=denied` protokolliert.

Eine gesperrte Ausführung kann nicht auf den Canvas gebracht werden, weder über **Bring to Canvas** noch durch Doppelklicken, bis sie entsperrt ist. Ein Ausführungslink zu einer gesperrten Ausführung fragt zuerst **Open this encrypted run?**, und das Bestätigen ist dasselbe protokollierte Entsperren.

Die Verlaufssuche läuft auf dem Server, der eine verschlüsselte Ausführung nur anhand ihres Workflows, Status und Triggers abgleicht. Ausführungen, die du in dieser Sitzung entsperrt hast, werden außerdem anhand ihres Inhalts abgeglichen, in deinem Browser, in beiden Verlaufsdialogen.

## Eine laufende Ausführung beobachten

Wenn der Canvas sich mit einer noch laufenden oder auf eine [Überprüfung](./human-in-the-loop.md) wartenden Ausführung eines solchen Workflows verbindet, über **Open live**, einen Ausführungslink oder das Folgen einer Person, fragt er zuerst **Watch this encrypted run?** (oder **Open this encrypted run?** bei einer pausierten Ausführung). Eine Ausführung, die du im Editor gestartet hast und die für eine Überprüfung pausiert, fragt ebenfalls, bevor der Canvas ihr weiter folgt. Nichts wird gestreamt, bis du bestätigst. Die Bestätigung wird als `workflow.live_run_unlock` protokolliert, und die Ausführung streamt dann mit ihren Eingaben und Knotenergebnissen, einschließlich ihres Endergebnisses. Die Person, die eine Ausführung im Editor gestartet hat, beobachtet sie direkt.

[Heym Work](./heym-work.md) zeigt verschlüsselte Ausführungen in der Aktivität und im Quick Drawer auf dieselbe Weise und entsperrt sie über denselben protokollierten Schritt.

## Was verschlüsselte Ausführungen überspringt

Alles andere, was Ausführungsinhalte liest, lässt verschlüsselte Ausführungen aus und gibt an, wie viele es ausgelassen hat:

| Leser | Verhalten |
|--------|----------|
| Chat `get_workflow_run_history` (auch `heym_chat` über MCP) | Listet Ausführungen ohne verschlüsselte auf, fügt `encrypted_runs_skipped` hinzu; verweigert die Details einer verschlüsselten Ausführung |
| Chat `get_recent_executions` | Lässt verschlüsselte Ausführungen aus, fügt `encrypted_runs_skipped` hinzu |
| [Heym-Knoten](../nodes/heym-node.md) **Get Execution History** | Lässt verschlüsselte Ausführungen aus `executions` weg, fügt `encrypted_skipped` hinzu |
| Status-URL einer Ausführung und MCP `heym_execution_status` | Geben Ausgaben nur an den Aufrufer zurück, der die Ausführung gestartet hat, mit dem `status_token` (MCP: `run_token`), das in seiner Antwort aus der Warteschlange zurückgegeben wurde; alle anderen erhalten den Status mit `encrypted: true` und ohne Ausgaben |
| Beispieleingaben der [Evaluierung](../tabs/evals-tab.md) | Verwendet die neueste Ausführung, die nicht verschlüsselt ist |
| Verlaufssuche | Gleicht Workflow-Name, Status und Trigger verschlüsselter Ausführungen ab, nie ihren Inhalt |

Zählungen und Dauern schließen verschlüsselte Ausführungen weiterhin ein, daher bleiben [Analysen](../tabs/analytics-tab.md), [Warnungen](../tabs/alerts-tab.md) und Statusaufschlüsselungen unverändert. Arbeiten, die eine pausierte Ausführung fortsetzen, wie eine Human-in-the-Loop-Fortsetzung oder eine [Board](../tabs/board-tab.md)-Kette, entschlüsseln auf dem Server, um fortzufahren, und zeigen die Daten nie an.

## Verwandte Themen

- [Ausführungsverlauf](./execution-history.md)
- [Audit-Protokollierung](./audit.md)
- [Sicherheit](./security.md)
- [Workflow-Analyse](./workflow-analysis.md)
