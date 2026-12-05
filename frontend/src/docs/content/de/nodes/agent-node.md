# Agent-Knoten

Der **AI Agent**-Knoten ist ein LLM-Knoten mit Tool-Calling. Er kann Python-Tools ausführen, verbundene Canvas-Knoten als Tools aufrufen, sich mit MCP-Servern verbinden, Skills nutzen, optional als Orchestrator fungieren, der Aufgaben an andere Agent-Knoten delegiert, andere Workflows als Tools aufrufen und für eine [menschliche Prüfung](../reference/human-in-the-loop.md) pausieren.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingänge | 1 |
| Ausgänge | 1, plus optional `review`, wenn HITL aktiviert ist |
| Ausgabe | `$nodeLabel.text`, `$nodeLabel.fieldName` (bei aktivierter JSON-Ausgabe) oder ein ausstehendes HITL-Payload, während auf die Prüfung gewartet wird |

## Kernparameter

### Anmeldedaten & Modell

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `credentialId` | UUID | LLM-Anmeldedaten (API-Key) aus den Einstellungen |
| `model` | string | Modellname (z. B. `gpt-4o`, `gemini-2.5-flash-lite`) |
| `fallbackCredentialId` | UUID (optional) | Fallback-Anmeldedaten, wenn die primären fehlschlagen |
| `fallbackModel` | string (optional) | Fallback-Modell, wenn das primäre fehlschlägt |

Fügen Sie Anmeldedaten im Reiter [Anmeldedaten](../tabs/credentials-tab.md) hinzu. Die Modellliste wird aus den ausgewählten Anmeldedaten geladen. Wenn die primären Anmeldedaten oder das primäre Modell einen Fehler zurückgeben, versucht der Knoten automatisch erneut mit den Fallback-Anmeldedaten und dem Fallback-Modell, bevor er fehlschlägt. Tritt der Fehler auf, nachdem der Agent bereits Tools aufgerufen hat, setzt das Fallback-Modell die gleiche Konversation ab diesem Punkt fort, sodass diese Tools nicht erneut ausgeführt werden. Ein Fallback, der ein anderes API-Format verwendet (zum Beispiel Chat Completions und die Responses API), beginnt stattdessen beim Prompt.

### Prompts

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `systemInstruction` | string | System-Prompt für die KI. Unterstützt [Ausdrücke](../reference/expression-dsl.md). |
| `userMessage` | string | Benutzernachricht/Prompt. Standard: `$input.text` |
| `jsonOutputEnabled` | boolean | Strukturierte JSON-Ausgabe |
| `jsonOutputSchema` | string | JSON-Schema für strukturierte Ausgabe |
| `extraBodyEnabled` | boolean | Providerspezifische Request-Parameter senden (Standard: `false`) |
| `extraBody` | string | JSON-Objekt, das in jeden API-Request des Agenten eingefügt wird |

Verwenden Sie `$input.text`, `$nodeName.field` und andere Syntax der [Ausdrucks-DSL](../reference/expression-dsl.md).

### Reasoning-Modelle (o1, o3)

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `temperature` | number | 0.0–2.0 (Standard: 0.7), für Standardmodelle |
| `reasoningEffort` | `"low"` \| `"medium"` \| `"high"` \| `"xhigh"` \| `"max"` | Reasoning-Tiefe für Reasoning-Modelle. `xhigh` und `max` funktionieren nur bei Modellen, die sie akzeptieren, etwa GPT 5.6 und GPT 6; andere Modelle antworten mit einem 400 |

Bei Verwendung eines Reasoning-Modells (z. B. o1, o3) zeigt die UI **Reasoning Effort** statt Temperature. Bei Standardmodellen steuert **Temperature** die Kreativität.

**JSON-Ausgabe-Beispiel:** Wenn Sie strukturierte Daten vom Agenten benötigen (z. B. Klassifizierung, Extraktion), aktivieren Sie die JSON-Ausgabe und stellen Sie ein Schema bereit. Der Agent gibt JSON zurück, das dem Schema entspricht; greifen Sie über den Knoten-Output nach Namen auf die Felder zu:

```json
{
  "jsonOutputEnabled": true,
  "jsonOutputSchema": "{ \"type\": \"object\", \"properties\": { \"status\": { \"type\": \"string\", \"enum\": [\"APPROPRIATE\", \"INAPPROPRIATE\"] }, \"reason\": { \"type\": \"string\" } }, \"required\": [\"status\", \"reason\"] }"
}
```

Nachgelagerte Knoten können `$agentLabel.status`, `$agentLabel.reason` usw. verwenden. Gleiches Verhalten wie die JSON-Ausgabe des [LLM-Knotens](../nodes/llm-node.md), einschließlich der Reparaturrunden für eine Antwort, die nicht dem vom Schema geforderten JSON entspricht. Der Agent repariert nur seine endgültige Antwort, sodass seine Tool-Aufrufe nicht erneut ausgeführt werden. Bei benutzerdefinierten oder OpenAI-kompatiblen Anmeldedaten wird das JSON-Antwortformat nicht mit den Tool-Runden gesendet, weil mehrere Open-Weight-Modelle aufhören, Tools aufzurufen, wenn es gesendet wird; das Schema im Prompt leitet die Antwort, und die Reparaturrunde fordert dann das Format mit deaktivierten Tools an.

## Menschliche Prüfung (HITL)

Verwenden Sie HITL, wenn ein Agent zu bestimmten Zeitpunkten vor wichtigen Aktionen eine Freigabe benötigen kann.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `hitlEnabled` | boolean | Fügt dem Agenten Checkpoints für die menschliche Prüfung hinzu |
| `hitlSummary` | string | Freigaberichtlinien, die dem Agenten mitteilen, wann eine menschliche Prüfung erforderlich ist |

Wenn HITL aktiviert ist, erhält der Agent ein `request_human_review`-Tool. Verwenden Sie den System-Prompt und
dieses Richtlinienfeld, um zu erklären, welche Tool-Aufrufe, Sub-Agenten, Sub-Workflows, MCP-Aktionen, Skills
oder Nebenwirkungen eine Freigabe erfordern. Der Agent kann dieses Tool nur bei Bedarf aufrufen, auch mehrmals
in einem Lauf.

Die für Prüfer sichtbare Zusammenfassung auf der öffentlichen Seite wird zur Laufzeit aus der Review-Anfrage
des Agenten generiert. Wenn der Agent keine Zusammenfassung explizit bereitstellt, leitet Heym eine aus dem
Markdown-Review-Text ab.

Bei MCP-Tools bittet Heym das Modell, Ihre schriftlichen HITL-Anweisungen als einen von drei
Bereichen zu interpretieren: `always`, `once` oder `never`. Das bedeutet, dass Freitextformulierungen wie „für jeden Aufruf“, „nur
einmal“ oder „nie fragen“ normalisiert werden, bevor die Laufzeitsteuerung angewendet wird.

Jeder HITL-Checkpoint erstellt einen einmaligen öffentlichen Review-Link unter `/review/{token}`. Ein Prüfer kann:

- **Accept** den ursprünglichen Markdown-Review-Text
- **Edit & Continue** mit geändertem Markdown
- **Refuse** und mit `text: ""` fortfahren

Wenn HITL aktiviert ist, stellt der Knoten außerdem einen `review`-Ausgabe-Handle auf dem Canvas bereit. Verbinden Sie diesen Zweig mit Slack, E-Mail oder anderen Benachrichtigungsknoten, wenn Sie die Review-URL und die Zusammenfassung veröffentlichen möchten, sobald der Lauf pausiert.

Die Ausführung wechselt in den Status `pending`, bis ein Prüfer antwortet. Der Review-Text ist ein einzelner Markdown-Body, und das ausstehende Payload enthält außerdem teilbaren Linktext für die externe Übergabe. Knoten im `review`-Zweig werden sofort ausgeführt, wenn die Pause erstellt wird; der normale Ausgabepfad wird erst nach der Freigabe fortgesetzt. Nach der Freigabe setzt Heym aus dem gespeicherten Ausführungs-Snapshot fort und der Agent fährt mit dem freigegebenen Kontext fort. Wenn ein späterer Schritt ebenfalls eine Freigabe benötigt, kann der Agent einen weiteren HITL-Checkpoint erstellen. Siehe [Human-in-the-Loop](../reference/human-in-the-loop.md) zu Payload-Form, Verhalten der Review-URL und Semantik der Fortsetzung.

HITL ist nur für die Agent-Ausgabe im Textmodus verfügbar. In v1 kann es nicht mit `jsonOutputEnabled` kombiniert werden.


## Orchestrator-Modus

Wenn aktiviert, kann der Agent Aufgaben an andere Agent-Knoten im Workflow delegieren. Wenn der **Orchestrator-Modus deaktiviert** ist, kann der Agent **keine Agent→Agent-Verbindungen** auf dem Canvas erstellen.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `isOrchestrator` | boolean | Bei `true` erhält der Agent ein `call_sub_agent`-Tool |
| `subAgentLabels` | string[] | Bezeichnungen der Agent-Knoten, die dieser Orchestrator aufrufen kann |

**Sub-Agenten** müssen `$input.text` in ihrer User Message verwenden, damit sie den Prompt des Orchestrators erhalten.

Wenn der Orchestrator mehrere Sub-Agenten in einer einzigen Runde aufruft, werden sie parallel ausgeführt. Siehe [Agent-Architektur](../reference/agent-architecture.md) für Details.

## Sub-Workflows

Wenn konfiguriert, erhält der Agent ein `call_sub_workflow`-Tool, um andere Workflows auszuführen.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `subWorkflowIds` | string[] | IDs von Workflows, die dieser Agent als Tools aufrufen kann |

Wählen Sie Workflows im Abschnitt Sub-Workflows der Agent-Konfiguration aus. Der Agent ruft sie mit `workflow_id` und `inputs` auf (Objekt, das den Eingabefeldern des Ziel-Workflows entspricht). Maximale Tiefe: 5 verschachtelte Sub-Workflow-Aufrufe.

## Canvas-Knoten als Tools

Sie können einen unterstützten Workflow-Knoten mit dem **tools**-Handle eines Agenten verbinden, damit der Agent diesen Knoten zur Laufzeit aufrufen kann. Dadurch werden vorhandene Canvas-Aktionen und -Transformationen zu aufrufbaren Tools, ohne Python schreiben zu müssen.

Verwenden Sie Canvas-Knoten-Tools, wenn der Agent entscheiden soll, wann ein konfigurierter Knoten ausgeführt wird, während Anmeldedaten, statische Felder und workflowspezifische Einstellungen in der Knoten-UI bleiben.

### Vom Agenten bereitgestellte Felder

Felder an einem verbundenen Tool-Knoten können mit dem Bot-Symbol markiert werden. Markierte Felder werden zu erforderlichen Tool-Parametern, die der Agent beim Aufruf des Knotens bereitstellen muss. Nicht markierte Felder bleiben fest und werden aus der Knotenkonfiguration gelesen.

Zum Beispiel:

- Verbinden Sie einen Slack-Knoten als Tool mit einem Agenten
- Behalten Sie die Anmeldedaten im Slack-Knoten fest
- Markieren Sie `message` als vom Agenten bereitgestellt
- Der Agent erhält ein Slack-Tool, bei dem er zur Laufzeit nur die Nachricht bereitstellt

Wenn der Knoten nicht als Tool mit einem Agenten verbunden ist, ist das Bot-Symbol ausgeblendet und der Knoten verhält sich wie ein normaler Workflow-Schritt.

### Laufzeitverhalten

Wenn der Agent ein Canvas-Knoten-Tool aufruft, führt Heym die vom Agenten bereitgestellten Argumente vorübergehend mit den Daten dieses Knotens zusammen, führt den Knoten aus, gibt die Knotenausgabe an den Agenten zurück und stellt dann die ursprüngliche Knotenkonfiguration wieder her. Tool-Knoten laufen nicht als reguläre Workflow-Schritte durch die normale Planung; sie werden nur ausgeführt, wenn der Agent sie aufruft.

Canvas-Knoten-Tools sind nützlich mit Integrationsknoten wie Slack, Telegram, HTTP, Send Email und Datenformungsknoten wie [Set](./set-node.md). Trigger-Knoten, Control-Flow-Knoten und terminale Ausgabe-Mapper ([JSON output mapper](./json-output-mapper-node.md), [HTML output mapper](./html-output-mapper-node.md)) können nicht als Agent-Tools verwendet werden.

## Python-Tools

Definieren Sie benutzerdefinierte Tools, die der Agent aufrufen kann. Jedes Tool hat:

| Feld | Typ | Beschreibung |
|-------|------|-------------|
| `name` | string | Tool-Name (z. B. `count_characters`) |
| `description` | string | Beschreibung für das LLM |
| `parameters` | JSON Schema | OpenAI-Function-Calling-Schema (Objektformat) |
| `code` | string | Python-Funktionscode |

**Parameters** müssen ein JSON-Objekt sein, kein String:

```json
{
  "type": "object",
  "properties": {
    "text": { "type": "string", "description": "Text to count" }
  },
  "required": ["text"]
}
```

**Beispiel-Tool:**

```python
def count_characters(text: str) -> int:
    return len(text)
```

> **Sandbox.** Python-Tools laufen standardmäßig als nicht vertrauenswürdiger Code in einer gehärteten, isolierten Sandbox (einem Docker-Container oder einem eingeschränkten Pod auf Kubernetes) (kein Netzwerk, kein Docker-Socket, schreibgeschütztes Dateisystem, nicht als Root). Importe sind auf eine Allowlist sicherer Standardbibliotheksmodule beschränkt. Siehe [Sicherheit → Python-Tool-Sandbox](../reference/security.md#python-tool-sandbox) für die Konfiguration (`HEYM_PYTHON_TOOL_SANDBOX`).

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `toolTimeoutSeconds` | number | Maximale Sekunden pro Tool-Ausführung (Standard: 30) |
| `requestTimeoutSeconds` | number | Maximale Sekunden, die auf jede Modellantwort gewartet wird, bevor ein Timeout eintritt (Standard: 60). Erhöhen Sie den Wert für langsame oder selbst gehostete Provider (LiteLLM, vLLM, lokale Modelle) und lange mehrstufige Läufe. |

## MCP-Verbindungen

Stellen Sie eine Verbindung zu [Model Context Protocol](https://modelcontextprotocol.io/)-Servern her, um deren Tools dem Agenten bereitzustellen.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `transport` | `"stdio"` \| `"sse"` \| `"streamable_http"` | Verbindungstyp |
| `timeoutSeconds` | number | Timeout für diese Verbindung (Standard: 30) |
| `label` | string | Optionaler Anzeigename |

**stdio** (lokaler Prozess):

| Feld | Beschreibung |
|-------|-------------|
| `command` | Befehl zum Ausführen (z. B. `npx`) |
| `args` | JSON-Array (z. B. `["-y", "@modelcontextprotocol/server-filesystem", "--path", "/tmp"]`) |
| `env` | JSON-Objekt mit Umgebungsvariablen, die in den Prozess injiziert werden (z. B. `{"GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_..."}`) |

Die meisten stdio-Server mit API-Key authentifizieren sich über Umgebungsvariablen statt über Befehlsargumente. Legen Sie `env` pro Verbindung fest, damit jeder Agent-Knoten andere Anmeldedaten verwenden kann, ohne die Host-Umgebung zu ändern.

`env`-Werte unterstützen [Ausdrucks-DSL](../reference/expression-dsl.md), sodass Sie Workflow-Eingaben als Anmeldedaten übergeben können, anstatt Secrets fest zu codieren:

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "$userInput.pat" }
}
```

Der Ausdruck `$userInput.pat` wird zur Laufzeit gegen die Eingabedaten des Workflows aufgelöst, bevor der MCP-Prozess startet. So können Sie Tokens von einem Trigger oder Eingabeknoten akzeptieren, anstatt sie in die Workflow-Definition einzubetten.

Beispiel — GitHub MCP mit fest codiertem Token:

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "ghp_xxxxxxxxxxxx" }
}
```

Beispiel — GitHub MCP mit dynamischem Token aus der Workflow-Eingabe:

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "$userInput.pat" }
}
```

Beispiel — GitHub MCP mit Heym-GitHub-Anmeldedaten:

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-github"],
  "env": { "GITHUB_PERSONAL_ACCESS_TOKEN": "$credentials.MyGitHubToken" }
}
```

Die integrierten GitHub-Anmeldedaten zielen derzeit auf PAT-basierte Authentifizierung ab. Wenn Sie Organisationszugriff benötigen, verwenden Sie ein PAT mit den erforderlichen Organisations-/Repository-Berechtigungen.

Beispiel — Slack MCP:

```json
{
  "command": "npx",
  "args": ["-y", "@modelcontextprotocol/server-slack"],
  "env": { "SLACK_BOT_TOKEN": "xoxb-...", "SLACK_TEAM_ID": "T0123456" }
}
```

**SSE** (Remote-Server):

| Feld | Beschreibung |
|-------|-------------|
| `url` | SSE-Endpoint-URL. Unterstützt Ausdrücke (z. B. `$userInput.serverUrl`). |
| `headers` | JSON-Objekt für Authentifizierung/benutzerdefinierte Header. Werte unterstützen Ausdrücke. |
| OAuth Login | Für eine konkrete `http`- oder `https`-URL meldet **OAuth Login** neben **Fetch tools** Sie an. Heym speichert das Token als Anmeldedaten mit dem Namen `{agent name} - {MCP name}`. Der Workflow behält nur die id der Anmeldedaten. |

**Streamable HTTP** (Remote-Server):

| Feld | Beschreibung |
|-------|-------------|
| `url` | MCP-Endpoint-URL (z. B. `https://example.com/mcp`). Unterstützt Ausdrücke. |
| `headers` | JSON-Objekt für Authentifizierung/benutzerdefinierte Header. Werte unterstützen Ausdrücke. |
| OAuth Login | Derselbe **OAuth Login**-Button wie bei SSE. Die gespeicherten Anmeldedaten können mit einem anderen Benutzer oder einem Team geteilt werden. |

## Skills

Skills sind SKILL.md-Anweisungen plus optionale Python-Dateien und gebündelte Assets. Sie erweitern den Systemkontext des Agenten und können Python-Tools hinzufügen.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `name` | string | Name des Skills |
| `content` | string | SKILL.md-Inhalt (Anweisungen) |
| `timeoutSeconds` | number | Timeout für die Python-Ausführung des Skills (Standard: 30) |
| `driveFilesEnabled` | boolean | Aktiviert den `heym_drive`-Helper zur Laufzeit für diesen Skill (Standard: false) |
| `files` | array | Optionale `{ path, content, encoding, mimeType }`-Einträge (z. B. `.py`-Skripte oder binäre Assets, die als Base64 gespeichert sind) |

Skills können hinzugefügt werden, indem Sie eine `.zip`- oder `.md`-Datei auf den Skills-Bereich ziehen.
Nach dem Erweitern einer Skill-Karte können Sie eine beliebige Datei auf diesen Skill ziehen, um eine gebündelte Datei anzuhängen oder zu ersetzen, einschließlich binärer Assets wie PDFs und Bilder.
Verwenden Sie den Download-Button auf einer Skill-Karte, um diesen Skill als `.zip`-Archiv zur Sicherung oder Wiederverwendung in einem anderen Workflow zu exportieren.

Ein Skill mit Python-Dateien gibt dem Agenten ein Tool, `skill_<name>`. Der Agent ruft es mit `script` (jede `.py`-Datei des Skills, nach ihrem Pfad), `args` (Kommandozeilenargumente, als separate Strings) und `input` (die Standardeingabe des Skripts) auf. Ohne `script` führt das Tool `main.py` oder `run.py` aus, andernfalls die erste Python-Datei. Die Sandbox hat keine Shell, kein Node.js, kein npm und kein LibreOffice, daher läuft ein für eine Shell geschriebener Skill (`python scripts/fill.py form.pdf out/`) stattdessen über das Tool: Der Agent übergibt dieses Skript und diese Argumente. Dateien, die das Skript in den Ordner schreibt, der durch die Umgebungsvariable `_OUTPUT_DIR` benannt ist, oder in `{output_dir}`, das in `args` verwendet wird, werden in Drive gespeichert, wie in [Dateigenerierung](../reference/file-generation.md). Aufrufe eines Skills in einem Agentenlauf teilen sich einen Workspace: Eine Datei, die ein früherer Aufruf geschrieben hat, bleibt für spätere Aufrufe in `{output_dir}`, sodass ein Skill ein Dokument erstellen und dann prüfen oder konvertieren kann und nur neue oder geänderte Dateien erneut gespeichert werden. Der Workspace wird entfernt, wenn der Agent-Knoten endet. Ein Skript, das mit einem Nicht-Null-Code beendet wird, wird dem Agenten als Fehler gemeldet, zusammen mit dem Ende seines stderr.

Aktivieren Sie **Drive files** bei einem Skill nur, wenn dessen Python-Code Dateien aus Heym Drive lesen muss. Aktivierte Skills erhalten zur Laufzeit einen generierten `heym_drive.py`-Helper und können `list_drive_files`, `get_drive_file`, `get_drive_file_path`, `read_drive_file`, `read_drive_text` oder `read_drive_base64` mit einer Drive-Datei-id oder einem exakten Dateinamen aufrufen. Die Dateinamenssuche verwendet die neueste zugängliche Übereinstimmung. Deaktivierte Skills erhalten den Helper nicht.

Jede Skill-Karte hat vier Aktionen in der Zeile unter dem Titel:

| Button | Beschreibung |
|--------|-------------|
| **Edit with AI** | Öffnet den Skill Builder, um den Skill anhand eines Chat-Prompts zu überarbeiten |
| **Download** | Exportiert den Skill als `.zip`-Archiv |
| **Remove** | Löscht den Skill aus diesem Agent-Knoten |
| **History** | Öffnet den Skill-Verlauf, der aus dem [Bearbeitungsverlauf](../reference/edit-history.md) abgeleitet wird |

### Skill-Verlauf

Der Skill-Verlauf wird **nicht** separat gespeichert. Er wird aus Snapshots des Workflow-Bearbeitungsverlaufs abgeleitet: Jede gespeicherte Workflow-Version enthält das vollständige `skills`-Array des Agent-Knotens.

Im History-Dialog können Sie:

- **Preview** einen früheren Snapshot (SKILL.md und Dateiliste)
- **Edit** — einen Snapshot in den Skill-Editor laden, ohne den gesamten Workflow zurückzusetzen
- **AI Fine-tune** — den Skill Builder mit diesem Snapshot als Ausgangspunkt öffnen
- **Revert** — nur diesen Skill aus einer früheren Version wiederherstellen (andere Knoten bleiben unverändert)

Der Verlauf folgt derselben 7-tägigen Aufbewahrung wie der Workflow-Bearbeitungsverlauf. Das Speichern des Workflows nach Skill-Änderungen erstellt neue Verlaufseinträge.

Der Skills-Bereich enthält außerdem **AI Build**:

- Klicken Sie auf **AI Build**, um einen neuen Skill aus einem Chat-Prompt zu erstellen
- Klicken Sie auf den Sparkle-Button bei einem vorhandenen Skill, um ihn mit KI zu überarbeiten
- Ziehen Sie Dateien in den Prompt-Composer, um sie an den Fine-Tune-Kommentar anzuhängen; diese Dateien werden auch als gebündelte Skill-Assets gespeichert
- Das Modal streamt den Assistententext und zeigt dabei Live-Vorschauen von `SKILL.md` und `.py`-Dateien
- **Download ZIP** exportiert die aktuelle Vorschau, ohne sie zum Knoten hinzuzufügen
- **Save & Add** speichert die generierten Dateien über denselben ZIP-Parsing-Ablauf, der auch bei manuellen Uploads verwendet wird

Beim Bearbeiten mit KI sendet Heym nur textuelle `.md`- und `.py`-Skill-Dateien an den Builder. Binäre und andere nicht bearbeitbare Anhänge werden beibehalten und mit dem Builder als Pfad-Metadaten geteilt, damit generierter Python-Code relative Dateiverweise korrekt beibehalten kann.
Wählen Sie im rechten Panel eine angehängte Datei aus und aktivieren Sie **Include this file in AI context**, wenn die KI eine gebündelte Vorlage prüfen muss. Text-, PDF- und DOCX-Dateien werden, wenn möglich, in den Prompt-Kontext extrahiert; Heym wendet keine separate Obergrenze für die Anhangsgröße des Skill Builders über das Request-Body-Limit der Plattform hinaus an.

## Extra Body

Einige Provider akzeptieren Request-Parameter, die die standardmäßigen OpenAI-kompatiblen Felder nicht
abdecken, wie das Deaktivieren des Denkmodus eines Modells. Aktivieren Sie **Send extra request body** in den Knoten
eigenschaften und geben Sie ein JSON-Objekt ein.

```json
{
  "extraBodyEnabled": true,
  "extraBody": "{ \"thinking\": { \"type\": \"disabled\" } }"
}
```

- **Standardmäßig deaktiviert.** Wenn das Kontrollkästchen ausgeschaltet ist, wird nichts Zusätzliches gesendet.
- Wird auf **jeden** Request in der Tool-Calling-Schleife angewendet, nicht nur auf die erste Runde, sowie auf den
  Fallback-Modellversuch. Wird nicht auf Guardrail-Prüfungen angewendet, die ein separates Modell verwenden.
- Muss ein JSON-**Objekt** sein. Ein Array, ein Skalar oder fehlerhafter Text lässt den Knoten mit
  `Invalid extra body JSON` fehlschlagen, anstatt stillschweigend verworfen zu werden.
- `$`-Ausdrücke werden vor dem Parsen aufgelöst. Da es sich um eine textuelle Ersetzung handelt, erzeugt ein aufgelöster
  Wert mit einem doppelten Anführungszeichen oder einem Zeilenumbruch ungültiges JSON und lässt den Knoten fehlschlagen.

Gleiches Feld und gleiches Verhalten wie der Extra Body des [LLM-Knotens](./llm-node.md).

## Guardrails

Aktivieren Sie **Guardrails** in den Knoteneigenschaften, um unsichere Benutzernachrichten zu blockieren, bevor der Agent läuft. Siehe [Guardrails](../reference/guardrails.md) für die vollständige Referenz.

## Persistentes Gedächtnis (Graph)

Optionaler **pro Agent-Knoten** gespeicherter Wissensgraph in der Datenbank. Wenn aktiviert, hängt Heym vor jedem Lauf eine Markdown-Zusammenfassung erinnerter Entitäten und Beziehungen an die **Systemanweisung** an (nur wenn der Graph nicht leer ist). Nach einem **erfolgreichen** Abschluss des Agenten extrahiert ein Hintergrundjob neue dauerhafte Fakten aus der Konversation und führt sie in den Graphen zusammen.

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `persistentMemoryEnabled` | boolean | Aktiviert Laden + Hintergrundextraktion für diesen Canvas-Knoten |

**Sub-Agenten** behalten ihren **eigenen** Graphen (nach ihrer Knoten-id), getrennt vom Orchestrator.

Verwenden Sie das rosa **Gehirn**-Steuerelement am Knoten (wenn Memory aktiviert ist oder die Modellzeile angezeigt wird), um den Graph-Editor und die optionale **Memory-Freigabe** (andere Workflows/Agenten) zu öffnen. Vollständiges Verhalten, REST-Pfade und JSON-Exportdetails: [Persistentes Agent-Gedächtnis](../reference/agent-persistent-memory.md).

## Dateianalyse

Die Dateianalyse aktiviert sich von selbst. Wenn die Eingabe des Agenten oder seine aufgelöste Nachricht eine Datei des Laufs enthält (eine PDF-, Tabellen-, CSV-, DOCX-, JSON- oder Textdatei, die über den File-Upload-Trigger des Workflows hochgeladen oder von einem seiner Knoten geschrieben wurde), öffnet der Agent sie in einer isolierten Python-Sandbox ohne Netzwerk. Er erhält `list_files`, `inspect_file` und `run_python` für diese Dateien in diesem Lauf: Er prüft die Datei zuerst und liest dann nur, was die Aufgabe benötigt, anstatt die ganze Datei zu erhalten. Dateien, die er in `heym_files.out_dir()` schreibt, werden in Drive gespeichert und in den `_generated_files` des Agenten aufgeführt.

Übergeben Sie die Datei in der Nachricht, zum Beispiel `Summarize the risks in $Upload.file.id`. Der Agent öffnet nur die Dateien, die seine Eingabe mitgebracht hat; andere Drive-Dateien bleiben ihm verschlossen, welche id eine Nachricht auch enthält. Siehe [Dateianalyse](../reference/file-analysis.md) für die Tools, Limits und das Sicherheitsmodell.

## Responses API und Reasoning-Kontinuität

Ein Kontrollkästchen **Use Responses API** leitet die Modellaufrufe des Agenten über die
[Responses API](https://platform.openai.com/docs/api-reference/responses) statt über Chat
Completions. Es ist standardmäßig deaktiviert.

Es ist am wichtigsten bei einem Reasoning-Modell wie `gpt-5` oder der `o`-Serie. Die Responses API gibt
das Reasoning des Modells zusammen mit jedem Tool-Aufruf zurück, und der Agent speist diese Reasoning-Elemente in
der nächsten Runde wieder ein, sodass das Modell seine Gedankenkette über eine mehrstufige Tool-Schleife hinweg beibehält, anstatt sie nach
jedem Tool-Ergebnis neu herzuleiten. Die gesamte Schleife läuft auf demselben Pfad, einschließlich
der Pause und Fortsetzung der [menschlichen Prüfung](#human-review-hitl), der [Kontextkomprimierung](#context-compression)
und der endgültigen Antwort.

Die Konversation selbst bleibt in Heym. Heym sendet bei jeder Runde die vollständige Eingabe und überträgt
das Reasoning als verschlüsselten Blob, sodass zwischen den Aufrufen nichts auf der Seite des Providers gespeichert bleibt.
Reasoning-Elemente innerhalb eines Spans, den die Kontextkomprimierung zusammenfasst, werden zusammen mit ihm verworfen, da
ein verschlüsselter Blob nicht zusammengefasst werden kann.

Es funktioniert mit OpenAI-Anmeldedaten und mit benutzerdefinierten Anmeldedaten, deren Gateway den
Endpoint unterstützt. Mit Google-Anmeldedaten bleibt es deaktiviert.

## Kontextkomprimierung

Wenn ein Agent viele Tool-Iterationen mit großen Ergebnissen ausführt (Web-Scraping, Dokumentlesevorgänge, Sub-Workflow-Ausgaben), kann die angesammelte Nachrichtenhistorie das Kontextfensterlimit des Modells erreichen. Heym komprimiert die Konversationshistorie automatisch mitten im Lauf, um einen Kontextüberlauf zu verhindern.

**Funktionsweise:**

1. Vor jeder Tool-Iteration schätzt Heym die aktuelle Token-Anzahl (~4 Zeichen pro Token).
2. Wenn die Schätzung **80 %** des Kontextfensters des Modells überschreitet, wird die Komprimierung ausgelöst.
3. Die Nachrichtenhistorie wird in beibehaltene und komprimierte Abschnitte aufgeteilt:
   - **Beibehalten**: System-Prompt, erste Benutzernachricht, neueste Benutzernachricht
   - **Komprimiert**: alles dazwischen (Reasoning-Runden des Assistenten, Tool-Aufrufe, Tool-Ergebnisse)
4. Der mittlere Abschnitt wird mit dem **selben Modell und denselben Anmeldedaten** zusammengefasst — keine zusätzliche Konfiguration erforderlich.
5. Die komprimierte Zusammenfassung ersetzt den mittleren Abschnitt als einzelne Assistentennachricht.

**Beobachtbarkeit:**

Komprimierungsereignisse erscheinen als `Context compressed (N messages → summary)`-Einträge in:
- der Tool-Aufrufliste des **Debug-Panels** während der Live-Ausführung
- der Detailansicht des Laufs im **Ausführungsverlauf**
- dem **Traces-Reiter** als `context.compression`-Trace-Eintrag

Die Komprimierung ist automatisch und für Agent-Knoten immer aktiv. Sie gilt **nicht** für LLM-Knoten, den Chat-Reiter oder Sitzungen des KI-Assistenten.

## Verwandte Themen

- [Warum Heym](../getting-started/why-heym.md) – Wie Agenten in der Produktion laufen und kontrolliert bleiben
- [Persistentes Agent-Gedächtnis](../reference/agent-persistent-memory.md) – Wissensgraph pro Agent-Knoten, optionale Freigabe, API, Editor
- [Agent-Architektur](../reference/agent-architecture.md) – Sub-Agenten, Orchestrator, Skills, MCP, Tool-Calling
- [Human-in-the-Loop](../reference/human-in-the-loop.md) – Öffentliche Review-Seiten, ausstehende Ausführungen, Approve/Edit/Refuse-Ablauf
- [Guardrails](../reference/guardrails.md) – Unsichere Inhaltskategorien blockieren
- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [KI-Assistent](../reference/ai-assistant.md) – Chat-UI zum Erstellen von Workflows mit natürlicher Sprache (getrennt vom Agent-Knoten)
- [Ausdrucks-DSL](../reference/expression-dsl.md) – Referenzieren von Daten in Prompts
- [Workflow-Struktur](../reference/workflow-structure.md) – Knoten, Kanten und DSL-Format
- [Schnellstart](../getting-started/quick-start.md) – Einfacher Workflow mit LLM und Ausdrücken
- [Reiter Anmeldedaten](../tabs/credentials-tab.md) – API-Keys für den Agenten hinzufügen
- [Reiter MCP](../tabs/mcp-tab.md) – MCP für Workflow-Tools konfigurieren
