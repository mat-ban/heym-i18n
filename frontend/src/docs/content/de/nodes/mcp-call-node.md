# MCP-Aufruf-Knoten

Der Knoten **MCP-Aufruf** ruft ein bestimmtes Tool des [Model Context Protocol (MCP)](https://modelcontextprotocol.io) direkt auf, ohne dass ein LLM entscheidet, welches Tool aufgerufen wird. Verwenden Sie ihn, wenn Sie genau wissen, welches Tool Sie aufrufen möchten, und eine deterministische Ausführung in einem einzigen Schritt wünschen.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.result` |

## Wann verwenden

Verwenden Sie den MCP-Aufruf-Knoten, wenn:
- Sie zur Entwurfszeit genau wissen, welches MCP-Tool aufgerufen werden soll
- Sie kein LLM benötigen, das zwischen Tools wählt
- Sie eine schlanke, deterministische Alternative zu einem Agent-Knoten für einen einzelnen Tool-Aufruf wünschen

Verwenden Sie stattdessen den [Agent-Knoten](./agent-node.md), wenn ein LLM entscheiden soll, welche Tools aufgerufen werden, oder wenn Sie mehrstufiges Reasoning benötigen.

> Der MCP-Aufruf-Knoten **kann nicht** als Tool mit einem Agent-Knoten verbunden werden.

## Verbindungskonfiguration

Der Knoten verbindet sich mit einem einzelnen MCP-Server. Wählen Sie einen Transport und füllen Sie die entsprechenden Felder aus.

### SSE / Streamable HTTP

| Feld | Beschreibung |
|-------|-------------|
| `transport` | `sse` oder `streamable_http` |
| `url` | Vollständige URL des MCP-Servers (z. B. `https://mcp.example.com/sse`). Unterstützt DSL-Ausdrücke. |
| `headers` | JSON-Objekt mit HTTP-Headern (z. B. `{"Authorization": "Bearer ..."}`) |
| OAuth Login | **OAuth Login** neben **Fetch tools** meldet Sie an, wenn die URL eine konkrete `http`- oder `https`-Adresse ist. Die Anmeldedaten heißen `{MCP name} - login`. Eine Ausdrucks-URL muss vor der Anmeldung in eine echte Adresse aufgelöst werden. |
| `timeoutSeconds` | Timeout pro Verbindung in Sekunden (Standard: 30) |

### stdio

| Feld | Beschreibung |
|-------|-------------|
| `transport` | `stdio` |
| `command` | Ausführbare Datei (z. B. `npx`) |
| `args` | JSON-Array von Argumenten (z. B. `["-y", "@modelcontextprotocol/server-filesystem"]`) |
| `env` | JSON-Objekt von Umgebungsvariablen (z. B. `{"API_KEY": "..."}`) |
| `timeoutSeconds` | Timeout pro Verbindung in Sekunden (Standard: 30) |

## Tool-Auswahl

1. Füllen Sie die Verbindungsfelder aus.
2. Klicken Sie auf **Fetch Tools** – der Knoten verbindet sich mit dem MCP-Server und listet die verfügbaren Tools auf.
3. Wählen Sie ein Tool aus dem Dropdown aus.

**Die Tool-Auswahl ist erforderlich.** Der Knoten wird ohne ausgewähltes Tool nicht ausgeführt.

## Argumente

Nach der Auswahl eines Tools zeigt der Knoten für jedes im Eingabeschema des Tools definierte Argument ein Eingabefeld an. Jedes Feld akzeptiert:
- Einen statischen Wert: `10`
- Einen DSL-Ausdruck: `$userInput.body.text`

Erforderliche Argumente sind mit `*` gekennzeichnet.

## Ausgabe

| Feld | Beschreibung |
|-------|-------------|
| `$nodeLabel.result` | Tool-Ergebnis. Wenn die Antwort gültiges JSON ist, ist dies ein geparstes Objekt. Andernfalls ist es ein String. |

## Beispiel

Rufen Sie ein `search`-Tool auf einem SSE-MCP-Server auf und übergeben Sie die Abfrage des Benutzers:

```json
{
  "type": "mcpCall",
  "data": {
    "label": "searchCall",
    "connection": {
      "transport": "sse",
      "url": "https://mcp.example.com/sse",
      "timeoutSeconds": 30
    },
    "selectedTool": "search",
    "toolArguments": {
      "query": "$userInput.body.text",
      "limit": "10"
    },
    "timeoutSeconds": 30
  }
}
```

Greifen Sie in nachgelagerten Knoten auf das Ergebnis zu:

```
$searchCall.result.items   ← if result is a JSON object
$searchCall.result         ← if result is a plain string
```

## Hinweise

- Der Knoten löst DSL-Ausdrücke in `url`, `headers`, `env` und allen Werten von `toolArguments` auf, bevor er das Tool aufruft.
- Das `timeoutSeconds` auf Knotenebene gilt für die gesamte Ausführung; das `connection.timeoutSeconds` gilt für die MCP-Sitzung selbst.
- Wenn der MCP-Server nicht verfügbar ist oder einen Fehler zurückgibt, schlägt der Knoten fehl, und die Fehlermeldung ist im Workflow-Trace verfügbar.
