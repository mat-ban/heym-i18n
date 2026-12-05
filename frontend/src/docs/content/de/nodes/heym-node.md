# Heym

Der **Heym**-Knoten liest Workflows, den Ausführungsverlauf und [Kanban-Boards](../tabs/board-tab.md) und sendet Nachrichten an den [Heym Chat](../tabs/chat-tab.md). Verwenden Sie ihn, um Instanz-Inventare, Ausführungsübersichten oder Berichte über Karten auf einem Board zu erstellen oder um eine Aufgabe aus einem Workflow an den Heym-Assistenten zu übergeben.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 oder 2 (OUT und QUESTION) mit Send Chat Message, während auf die Antwort gewartet und der Chat-Verlauf gespeichert wird |
| Operationen | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Anmeldedaten | Keine erforderlich |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `heymOperation` | Select | Welche Leseoperation ausgeführt werden soll |
| `heymWorkflowId` | UUID | Ziel-Workflow. Erforderlich für `getWorkflow` und `getExecutionHistory`. Setzen Sie ihn bei `getExecutionHistory` auf `all`, um jeden Workflow zu lesen, auf den Sie zugreifen können. Ausdrucksfähig. |
| `heymLimit` | String | Maximale Anzahl zurückzugebender Zeilen. **Leer lassen oder `0` eingeben, um alles zurückzugeben** — das ist der Standard. Ausdrucksfähig. |
| `heymStatus` | String | Optionaler Statusfilter für `getExecutionHistory`. Ausdrucksfähig. |
| `heymSinceDays` | String | Optionaler Rückblick in Tagen für `getExecutionHistory`. Ausdrucksfähig. |
| `heymBoardId` | UUID | **Board ID** für `getBoard`. Verwenden Sie die Board-UUID aus der URL des Board-Reiters. |
| `heymBoardColumnId` | UUID | **Column ID** für `getBoardColumn`. Verwenden Sie eine Spalten-UUID aus `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** für `getBoardCardId`. Verwenden Sie eine Karten-UUID aus `getBoardColumn` oder das letzte Segment der Karten-URL. |
| `heymChatMessage` | String | **Message** für `sendChatMessage`. Erforderlich, bis zu 20.000 Zeichen. Ausdrucksfähig. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Standardmäßig aus. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Standardmäßig aus. Kann nicht zusammen mit **Don't save chat history** aktiviert werden. |
| `heymChatConversationId` | UUID | **Conversation ID**, die fortgesetzt werden soll. Wird angezeigt, wenn **Continue a conversation** aktiviert ist. Ausdrucksfähig. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Standardmäßig aus. |

Die Workflow-Auswahl ist ein durchsuchbares Dropdown, das jeden Workflow auflistet, auf den Sie zugreifen können. Bei Get Execution History ist der erste Eintrag **All workflows**.

Verwenden Sie die durchsuchbare Auswahl, um ein zugängliches Board nach Namen auszuwählen. Wählen Sie für eine Spalte oder Karte zuerst deren Board und dann die Spalte nach Namen oder die Karte nach Titel aus. Die Auswahl füllt das entsprechende ID-Feld aus. Sie können auch eine UUID oder einen Ausdruck direkt in das Feld eingeben. Wenn Heym als Agent-Tool verbunden ist, verwenden Sie das Agent-Symbol neben der ID, damit der Agent sie zur Laufzeit bereitstellen kann.

## Zugriffsbereich

Die Ergebnisse sind auf **den Benutzer beschränkt, dem der Lauf gehört** — denselben Benutzer, für den seine Anmeldedaten und globalen Variablen aufgelöst werden:

- **Jemand führt den Workflow aus.** Ein Lauf, der vom Canvas, über die API, über ein Ausführungs-Token, aus dem Chat oder über MCP gestartet wurde, liest mit dem Zugriff der Person, die ihn gestartet hat. Ein Mitarbeiter, der einen geteilten Workflow ausführt, sieht die Workflows, die er selbst öffnen kann, nicht die des Eigentümers.
- **Niemand führt ihn aus.** Cron-, Portal-, Plattform-Ereignis-, anonyme Webhook- und andere ausgelöste Läufe gehören dem **Workflow-Eigentümer**, sodass der Knoten mit dem Zugriff des Eigentümers liest.

Für diesen Benutzer umfasst die sichtbare Menge:

- Workflows, die er besitzt,
- Workflows, die direkt mit ihm geteilt wurden,
- Workflows, die mit einem Team geteilt wurden, dem er angehört,
- jeden Workflow der Instanz, wenn er [Instanz-Administrator](../tabs/workflows-tab.md#instance-administration) ist.

Derselbe Workflow kann daher je nach ausführender Person unterschiedliche Ergebnisse liefern. Ein geplanter Bericht, der auf diesem Knoten basiert, liefert bei jedem Cron-Lauf die Sicht des Eigentümers, während ein Teammitglied, das ihn im Editor testet, seine eigene Sicht sieht.

> **Schreibzugriff reicht bis in ausgelöste Läufe.** Jeder mit **Write** auf einem Workflow kann einen Cron oder einen anderen Trigger vor einen Heym-Knoten setzen. Dieser Lauf gehört dem Eigentümer, liest also mit dessen Zugriff, und seine Ausgabe landet im Ausführungsverlauf des Workflows, den Mitarbeiter öffnen können. Geben Sie **Read** an Personen, die nicht auf das zugreifen sollen, worauf Sie zugreifen können, siehe [Workflows teilen](../reference/workflow-organization.md#sharing-workflows). Um die Laufdaten eines Workflows aus jedem Heym-Knoten herauszuhalten, aktivieren Sie [Verschlüsselung des Ausführungsverlaufs](../reference/run-history-encryption.md): verschlüsselte Läufe werden gezählt, aber nie aufgelistet. Bewahren Sie Geheimnisse in Anmeldedaten auf, statt sie in Knotenfelder einzufügen, denn **Get Workflow** gibt die Knotenkonfiguration so zurück, wie sie gespeichert wurde.

Ein Workflow, auf den Sie nicht zugreifen können, und ein Workflow, der nicht existiert, erzeugen dieselbe Fehlermeldung, sodass der Knoten nicht zum Ausspähen von Workflow-IDs verwendet werden kann.

Board-Operationen verwenden Board-Berechtigungen. Der Benutzer des Laufs kann Boards lesen, die er besitzt oder die direkt oder über ein Team mit ihm geteilt wurden. Spalten und Karten erben den Zugriff von ihrem übergeordneten Board.

**Send Chat Message** folgt derselben Regel: Die Nachricht geht an den Chat der Person, die den Workflow ausgeführt hat, und bei einem Cron-, Portal-, Ereignis- oder anderen ausgelösten Lauf an den Chat des Workflow-Eigentümers. Ein Mitarbeiter, der einen geteilten Workflow ausführt, schreibt in seinen eigenen Chat mit seinem eigenen Standardmodell, nie in den des Eigentümers. Da ein **Write**-Mitarbeiter einen Trigger vor den Knoten setzen kann, kann er den Chat des Eigentümers handeln lassen, einschließlich des Erstellens von Workflows, so wie ausgelöste Läufe die Anmeldedaten des Eigentümers verwenden. Geben Sie **Read** an Personen, die das nicht tun sollen.

## Operationen

### Workflows auflisten

Gibt jeden Workflow zurück, auf den der Benutzer des Laufs zugreifen kann, zuletzt aktualisierte zuerst.

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.workflows` | Array von Workflow-Zusammenfassungen |
| `$nodeLabel.workflows[0].id` | Workflow-UUID |
| `$nodeLabel.workflows[0].name` | Workflow-Name |
| `$nodeLabel.workflows[0].description` | Beschreibung oder `null` |
| `$nodeLabel.workflows[0].active` | Ob der Workflow aktiv ist |
| `$nodeLabel.workflows[0].folder_id` | Ordner-UUID oder `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO-Zeitstempel der letzten Speicherung |
| `$nodeLabel.workflows[0].node_count` | Wie viele Knoten der Workflow enthält |
| `$nodeLabel.total` | Vollständige zugängliche Anzahl **bevor** das Limit angewendet wird |

`total` ist bewusst die unbegrenzte Anzahl, sodass `$inventory.total` auch dann die tatsächliche Größe meldet, wenn Sie die zurückgegebenen Zeilen begrenzen. Wenn Sie **Limit** leeren oder auf `0` setzen, werden alle Workflows zurückgegeben — das ist der Standard.

### Workflow abrufen

Gibt die Identität und Struktur eines Workflows zurück.

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Workflow-Identität |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Workflow-Metadaten |
| `$nodeLabel.node_count` | Anzahl der Knoten |
| `$nodeLabel.nodes` | Array von `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array von `{ id, source, target, sourceHandle, targetHandle }` |

`data` ist die **vollständige Knotenkonfiguration** — jedes Feld so, wie es gespeichert wurde. Das macht Auditing möglich: Sie können einen Workflow nicht nach einem API-Schlüssel durchsuchen, den jemand in ein Feld eingefügt hat, wenn der Knoten sich weigert, das Feld anzuzeigen.

Dies gewährt keinen Zugriff, den der Benutzer des Laufs nicht ohnehin schon hatte. Der Knoten ist auf Workflows beschränkt, die dieser Benutzer sowieso im Editor öffnen kann (bei einem ausgelösten Lauf der Eigentümer), und gespeicherte Anmeldedaten-Geheimnisse sind weiterhin nicht enthalten: Knotendaten enthalten nur Anmeldedaten-**IDs**, während die Geheimnisse selbst verschlüsselt in der Anmeldedaten-Tabelle liegen.

### Suche nach fest codierten Geheimnissen

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Geben Sie dem Agenten `$detail.nodes` und bitten Sie ihn, jeden `data`-Wert zu markieren, der wie ein aktiver Schlüssel oder Token aussieht. Beachtenswerte Felder sind die Freitext-Felder — `curl` bei HTTP-Knoten, `userMessage` und `systemInstruction` bei LLM- und Agent-Knoten sowie Python-Tool-Bodies —, denn eine Anmeldedaten-ID ist eine harmlose UUID, ein eingefügtes `sk-…` hingegen nicht.

### Ausführungsverlauf abrufen

Gibt Verlaufs-Einträge für einen Workflow zurück, oder für jeden Workflow, auf den Sie zugreifen können, wenn Sie **All workflows** wählen, neueste zuerst.

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.executions` | Array von Verlaufs-Einträgen |
| `$nodeLabel.executions[0].id` | Ausführungs-UUID |
| `$nodeLabel.executions[0].status` | `success`, `error` und so weiter |
| `$nodeLabel.executions[0].started_at` | ISO-Zeitstempel |
| `$nodeLabel.executions[0].execution_time_ms` | Tatsächliche Laufzeit |
| `$nodeLabel.executions[0].trigger_source` | Was den Lauf gestartet hat, zum Beispiel `cron` oder `heym_event` |
| `$nodeLabel.executions[0].recovered` | Ob der Lauf nach einem Absturz wiederhergestellt wurde |
| `$nodeLabel.executions[0].inputs` | Was der Lauf empfangen hat – die Trigger-Payload oder die Eingabe des Aufrufers |
| `$nodeLabel.executions[0].outputs` | Die Ausgabe des Workflows für diesen Lauf |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Der Workflow, zu dem der Verlauf gehört, oder `null` bei **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Bei **All workflows** der Workflow, zu dem jeder Lauf gehört |
| `$nodeLabel.total` | Gesamtzahl der passenden Ausführungen **vor** dem Limit |
| `$nodeLabel.by_status` | Zählungen nach Status, zum Beispiel `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Beginn des Zeitfensters oder `null` für den vollständigen Verlauf |
| `$nodeLabel.encrypted_skipped` | Läufe, die aus `executions` ausgelassen wurden, weil ihr Workflow [seinen Ausführungsverlauf verschlüsselt](../reference/run-history-encryption.md) |

Einträge enthalten sowohl `inputs` als auch `outputs` – was der Lauf empfangen und was er geantwortet hat –, aber niemals `node_results`: Der Trace pro Knoten ist die größte Spalte in der Tabelle und würde alles Nachgelagerte in den Schatten stellen. Rufen Sie eine einzelne Ausführung über die API ab, wenn Sie den vollständigen Trace benötigen.

`total` und `by_status` beschreiben immer den **gesamten** passenden Verlauf, selbst wenn **Limit** die zurückgegebenen Einträge begrenzt – so können Sie die fünf neuesten Läufe abrufen und dennoch eine korrekte Fehleranzahl melden.

Lassen Sie **Since (days)** leer, um alles abzudecken, **Status filter** leer, um jeden Status einzuschließen, und **Limit** leer oder `0`, um jeden Eintrag zurückzugeben.

**All workflows** deckt dieselbe Menge ab wie [Workflows auflisten](#list-workflows), und `total` und `by_status` zählen dann Läufe über die gesamte Menge. Damit lassen sich instanzweite Fragen in einem einzigen Knoten beantworten, etwa wie viele Läufe am letzten Tag fehlgeschlagen sind, ohne zuerst die Workflow-Liste zu durchlaufen.

### Board-Lesezugriffe

| Operation | Ergebnis |
|-----------|--------|
| **Get Board** (`getBoard`) | Die `id`, `name`, `description`, `auto_advance` und `columns` des Boards in Board-Reihenfolge. Jede Spalte hat `id`, `board_id`, `name`, `position` und `color`. |
| **Get Board Column** (`getBoardColumn`) | Die Felder der Spalte, `ai_instructions` und `cards` in Spaltenreihenfolge. Jede Karte hat `id`, `board_id`, `column_id`, `title`, `position`, `run_status` und `path`. Eine leere Spalte gibt `cards: []` zurück. |
| **Get Board Card by ID** (`getBoardCardId`) | Die Felder der Karte plus `content`, `card_metadata`, `created_at` und `updated_at`. Das `fields`-Objekt enthält `assignee_user_id`, `priority`, `due_date` und `labels`. |

Setzen Sie zum Beispiel **Board ID** auf `$input.board_id` an einem Knoten mit der Bezeichnung `board`. Setzen Sie am nächsten Heym-Knoten mit der Bezeichnung `column` **Column ID** auf `$board.columns[0].id`. Wenn die Spalte Karten hat, übergeben Sie `$column.cards[0].id` an **Get Board Card by ID**. Verwenden Sie den zurückgegebenen `path` zusammen mit Ihrer Heym-Adresse, um direkt auf die Karte zu verlinken.

Verwenden Sie `$board.columns[0].name` für den Spaltennamen und `$column.cards[0].title` für den Anzeigenamen der Karte.

### Nachricht im Chat senden

Sendet eine Nachricht an den [Heym Chat](../tabs/chat-tab.md), denselben Assistenten wie der Chat-Reiter, MCP `heym_chat` und A2A. Er kann antworten, seine Tools verwenden, Workflows ausführen und erstellen: Workflows speichern, testen und abschließen sowie Skills erstellen. Der Turn verwendet das **Chat-Standardmodell** des Benutzers, dem der Lauf gehört, sodass der Knoten kein Modell- oder Anmeldedatenfeld hat. Wählen Sie dieses Modell im Chat-Reiter; ohne eines schlägt der Knoten fehl und sagt das auch.

| Schalter | Aus (Standard) | An |
|--------|---------------|----|
| **Don't save chat history** | Der Turn wird als Unterhaltung im Chat-Reiter gespeichert und mit einem Workflow-Symbol angezeigt | Der Turn läuft in einer temporären Unterhaltung, die nie aufgelistet und beim Ende des Turns gelöscht wird |
| **Continue a conversation** | Eine neue Unterhaltung beginnt | Die Nachricht wird in die Unterhaltung mit der **Conversation ID** geschrieben |
| **Don't wait for the reply** | Der Knoten wartet auf die Antwort | Der Knoten kehrt zurück, sobald die Nachricht angenommen wurde; der Turn wird im Hintergrund abgeschlossen |

**Don't save chat history** und **Continue a conversation** können nicht gleichzeitig aktiviert sein: Eine Unterhaltung, die fortgesetzt wird, wird gespeichert.

Mit **Continue a conversation** schlägt der Knoten mit `Conversation not found or not accessible` fehl, wenn eine Unterhaltung gelöscht wurde, nicht existiert oder jemand anderem gehört. Der Knoten beginnt nie stattdessen eine neue Unterhaltung. Eine Unterhaltung, die noch läuft, lässt den Knoten ebenfalls fehlschlagen. Mit **Don't wait for the reply** finden diese Prüfungen weiterhin statt, bevor der Knoten zurückkehrt.

**Ausgaben.** Während der Knoten auf die Antwort wartet und den Chat-Verlauf speichert, hat er zwei Ausgaben:

| Der Turn endet mit | Ausgabe | `status` |
|--------------------|--------|----------|
| Einer Antwort | OUT | `completed` |
| Stopp im Chat-Reiter, während der Knoten wartet | OUT | `canceled` |
| Einer Rückfrage | QUESTION | `input_required` |
| Einem auszufüllenden Anmeldedaten-Formular | QUESTION | `auth_required` |

Die QUESTION-Ausgabe pausiert den Lauf nicht. Verbinden Sie sie mit einem Knoten, der eine Person fragt, zum Beispiel Slack oder E-Mail, und antworten Sie in einem späteren Lauf mit **Continue a conversation** und derselben `conversation_id`.

Mit **Don't wait for the reply** erreicht die Antwort den Knoten nie, und mit **Don't save chat history** wird die Unterhaltung gelöscht, sodass eine Frage später nicht beantwortet werden könnte. In beiden Fällen hat der Knoten nur OUT: Er wird mit `status: "started"` ausgelöst, ohne zu warten, und ohne Verlauf mit jedem `status`, `input_required` eingeschlossen. Das Aktivieren eines der beiden Schalter entfernt die Kanten, die von QUESTION ausgingen.

| Ausdruck | Beschreibung |
|------------|-------------|
| `$nodeLabel.conversation_id` | Die Unterhaltung, an die die Nachricht ging, oder `null` ohne Verlauf |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` oder `started` |
| `$nodeLabel.reply` | Die Antwort des Assistenten |
| `$nodeLabel.questions` | Bei QUESTION die gestellten Rückfragen, jeweils mit `id`, `text` (die Frage selbst) und `type`, plus `options`, wenn Auswahlmöglichkeiten angeboten werden; sonst `[]` |
| `$nodeLabel.tool_names` | Die Tools, die der Turn verwendet hat |
| `$nodeLabel.verified` | `true`, wenn der Turn einen Workflow gespeichert hat, dessen letzter Testlauf bestanden wurde |
| `$nodeLabel.workflow_links` | `{ name, url }` für jeden Workflow, den der Turn gespeichert hat |
| `$nodeLabel.eval_suite_links` | `{ name, url }` für jede Eval-Suite, die der Turn gespeichert hat |
| `$nodeLabel.credential_form_urls` | Anmeldedaten-Formulare, die in Heym geöffnet werden sollen, bei `auth_required` |

Ohne Warten enthält die Ausgabe nur `conversation_id` und `status: "started"`.

**Stoppen und Timeouts.** Das Stoppen des Laufs oder das Erreichen des Workflow-Timeouts, während der Knoten wartet, stoppt auch den Chat-Turn. Ein mit **Don't wait for the reply** gestarteter Turn läuft nach dem Ende des Workflows weiter. Wenn der Chat-Verlauf gespeichert wird, stoppen Sie ihn im Chat-Reiter, wo seine Unterhaltung erscheint. Wenn zusätzlich **Don't save chat history** aktiviert ist, wird die Unterhaltung nie aufgelistet, sodass der Turn bis zu seinem Ende läuft.

**Schleifen.** Ein Chat-Turn kann einen Workflow ausführen, der erneut eine Chat-Nachricht sendet. Jeder solche Sprung und jeder Unter-Workflow-Aufruf zählt zu einem Limit von 5; die nächste Nachricht schlägt mit `Max Heym Chat call depth exceeded` fehl.

**Cluster.** Ein Workflow mit dieser Operation läuft auf der Hauptinstanz.

## Beispiel-Workflow

**Tägliche Instanz-Zusammenfassung**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` mit der Bezeichnung `inventory`
- **Loop** über `$inventory.workflows`
- **Heym** `getExecutionHistory` mit `heymWorkflowId` auf die `id` des Loop-Elements gesetzt, `heymSinceDays` auf `1` und `heymLimit` auf `5`
- **LLM** verwandelt die gesammelten Läufe und Status-Zählungen in eine lesbare Zusammenfassung

## Hinweise

- Es sind keine Anmeldedaten erforderlich; der Knoten liest dieselbe Datenbank, auf der Heym läuft. **Send Chat Message** verwendet das Chat-Standardmodell des Lauf-Benutzers.
- **Limit** ist dasselbe Feld für beide Listen-Operationen und bedeutet in beiden dasselbe: leer oder `0` gibt alles zurück.
- Der Knoten nimmt eine normale Eingabe entgegen und kann als Tool an einen Agent-Knoten angehängt werden, sodass ein Agent Fragen zu Ihrer Heym-Instanz beantworten – oder sie prüfen – kann.
- `getWorkflow`-Payloads wachsen mit dem Workflow: lange Prompts und Python-Tool-Bodies werden alle innerhalb von `data` übertragen.
- Kombinieren Sie ihn mit [Heym Trigger](./heym-trigger-node.md), um auf Workflow-Änderungen zu reagieren, sobald sie auftreten, statt nach einem Zeitplan zu pollen.

## Verwandte Themen

- [Heym Trigger](./heym-trigger-node.md) – Starten Sie einen Workflow aus Plattform-Ereignissen
- [Execute](./execute-node.md) – Führen Sie einen anderen Workflow aus, statt ihn zu beschreiben
- [Loop](./loop-node.md) – Iterieren Sie über die zurückgegebene Workflow-Liste
