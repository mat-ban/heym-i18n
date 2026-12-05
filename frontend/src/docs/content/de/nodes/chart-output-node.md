# Diagramm-Ausgabe

Der **Diagramm-Ausgabe**-Knoten ist der Endknoten eines [Dashboard-Widget](../tabs/dashboard-tab.md)-Workflows. Er nimmt die von den vorgelagerten Knoten erzeugten Zeilen entgegen und wandelt sie in eine standardisierte Chart-Payload um, die das Dashboard rendert.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 0 (Endknoten) |
| Ausgabe | Standardisierte Chart-Payload |

Platziere diesen Knoten **zuletzt** in einem Dashboard-Widget-Workflow. Bei Entity Relationships erzeugt der Knoten davor ein Graph-Objekt (siehe [Entity Relationships](#entity-relationships-db)). Andere datengesteuerte Diagramme verwenden ein Array von Zeilenobjekten, zum Beispiel:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Wenn du nur über Beispiel-/Musterdaten verfügst (keine echte Quelle), erzeuge diese Zeilen mit einem **Set**-Knoten unter Verwendung von `$array(dict(...), dict(...))` — zum Beispiel `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. Verwende **nicht** `${...}` oder bloße `{...}`-Objektliterale; Heym erstellt Objekte nur mit `dict(key=value)`.

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `label` | string | Knotenbezeichner (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` oder `hitl` |
| `orientation` | string | `vertical` oder `horizontal` (nur bei Balkendiagrammen) |
| `dataPath` | string | Punktpfad zum Zeilen-Array (oder Graph-Objekt für `erDiagram`) innerhalb der vorgelagerten Ausgabe (z. B. `data` oder `result.items`). Leer lassen für automatische Erkennung. |
| `labelField` | string | Zeilenschlüssel, der als Kategorie-Label verwendet wird (pie/bar/line) |
| `valueField` | string | Zeilenschlüssel, der als numerischer Wert verwendet wird (pie/bar/line/numeric/gauge) |
| `series` | array | Optionale Multi-Serien-Definition `[{ "name": "Sent", "field": "sent" }]` für bar/line (überschreibt `valueField`) |
| `columns` | array | Optionale Spaltenliste für `table` (standardmäßig die Schlüssel der ersten Zeile) |
| `statusColumn` | string | Optionale `table`-Spalte, die als farbige [Status-Chips](#status-chips) dargestellt wird. Muss eine der angezeigten Spalten sein. |
| `statusTones` | object | Optionale Zuordnung eines Statuswerts zu einem Farbton (`success`, `attention`, `failure`, `waiting`, `neutral`) für Werte, die nicht durch die Standardwerte abgedeckt sind |
| `linkColumn` | string | Optionale `table`-Spalte, deren Zellen eine URL enthalten und als [Link-Button](#link-buttons) angezeigt werden, der sie in einem neuen Tab öffnet. Muss eine der angezeigten Spalten sein. |
| `linkLabel` | string | Optionaler Text des Link-Buttons. Bleibt er leer, zeigt der Button nur ein Link-Symbol. |
| `xField` / `yField` | string | Zeilenschlüssel für die numerischen X- und Y-Achsen (scatter) |
| `min` / `max` | number | Numerischer Bereich für `gauge` (Standard `0` / `100`) |
| `unit` | string | Optionale Einheit, die neben einem `numeric`- oder `gauge`-Wert angezeigt wird |
| `text` | string | Statische Markdown-Nachricht für den `text`-Chart-Typ (keine Ausdrücke). Leer lassen und `valueField` setzen, um eine dynamische Nachricht aus vorgelagerten Daten zu rendern. |
| `html` | string | HTML-Vorlage für den `html`-Chart-Typ. `$nodeLabel.field`-Ausdrücke werden wie im [HTML-Ausgabe-Mapper](./html-output-mapper-node.md) ausgefüllt. Leer lassen und `valueField` setzen, um vorgelagert erzeugtes HTML anzuzeigen. |
| `title` | string | Optionaler Chart-Titel |
| `hitlWorkflowId` | string | Nur `hitl`. Zeigt nur die Reviews dieses Workflows. Bleibt das Feld leer, zeigt das Widget alle Reviews. |
| `hitlNodeId` | string | Nur `hitl`. Grenzt `hitlWorkflowId` auf einen Schritt ein: einen Agent mit menschlichem Review oder einen Slack-Freigabe-, Button- oder Formularschritt. |

### Ausdrücke in den Einstellungen

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` und `linkLabel` akzeptieren `$`-Referenzen, die beim Ausführen des Widgets ausgefüllt werden, so wie es bei `html` der Fall ist. Zum Beispiel `"title": "Orders for $page.record"` auf einer Detailseite oder ein `max`-Wert eines Gauge von `$stats.target` aus einem vorgelagerten Set-Knoten namens `stats`, der weiterhin als Zahl gelesen wird. Text, der keine Referenz ist, etwa `$5` oder `$PATH`, bleibt unverändert.

`text` ist die Ausnahme: Es ist eine statische Markdown-Nachricht und akzeptiert keine Ausdrücke, weil die Kontrollkästchen eines Text-Widgets sie bearbeiten. Um eine vorgelagert erzeugte Nachricht anzuzeigen, lassen Sie `text` leer und setzen `valueField`.

## Chart-Typen

- **bar / line / area / pie** — kategorische Charts, gesteuert durch `labelField` + `valueField` (oder `series` für Multi-Serien-bar/line/area). `area` ist ein gefülltes Trend-Chart.
- **table** — Rohzeilen, die unter Verwendung von `columns` als scrollbare Tabelle gerendert werden. Eine Spalte kann als [Status-Chips](#status-chips) gerendert werden, und Zeilen können eine [Detailseite](../tabs/dashboard-tab.md#detail-pages) öffnen.
- **numeric** — ein einzelner KPI-Wert aus der ersten Zeile, mit optionaler `unit`.
- **gauge** — ein einzelner Wert, der gegen einen `min`–`max`-Bereich dargestellt wird (z. B. ein Prozentsatz). Verwendet `valueField`.
- **scatter** — X/Y-Punkte aus `xField` und `yField` für Korrelationsdiagramme.
- **proportion** — ein einzelner horizontaler Balken, der in Anteile mit einer prozentualen Legende aufgeteilt ist (z. B. eine Sprachaufschlüsselung). Verwendet `labelField` + `valueField`.
- **barGauge** — ein horizontaler Gauge pro Zeile mit einem Rot→Grün-Verlauf und einem Wert (z. B. freier Speicherplatz). Verwendet `labelField` + `valueField`, optional `unit` und `max` (standardmäßig der größte Zeilenwert).
- **gantt** — Aufgabenzeitpläne mit Datumsangaben, Fortschritt und Abhängigkeiten; siehe [Gantt-Zeitpläne](#gantt-schedules).
- **erDiagram** — Datenbank-Entitäten, Felder, Schlüssel und Beziehungen; siehe [Entity Relationships](#entity-relationships-db).
- **text** — eine Markdown-Nachricht (z. B. eine Statusnotiz wie „Letzte Ausführung um 19:47"). Setze das Markdown in `text` für eine statische Nachricht, oder lasse `text` leer und setze `valueField`, um einen vorgelagert erzeugten String zu rendern. Unterstützt Überschriften, Fett/Kursiv, [Listen](../nodes/chart-output-node.md#interactive-task-lists), Links und Inline-Code.
- **html** — Ihr eigenes HTML, CSS und JavaScript, gerendert in einem Sandbox-Frame; siehe [HTML-Widgets](#html-widgets).
- **hitl** — ein Karussell deiner ausstehenden menschlichen Reviews. Die Kopfzeile zeigt `1/n pending`; der linke Pfeil ist auf der ersten Karte deaktiviert und der rechte Pfeil auf der letzten. Der Workflow-Name öffnet diesen Lauf auf dem Canvas. **Approve**, **Request changes** und **Reject** lösen ihn auf, und das Verlaufssymbol neben dem Widget-Titel öffnet diesen Lauf im Verlaufsdialog auf derselben Seite. Dieser Chart-Typ ignoriert vorgelagerte Zeilen, sodass der Widget-Workflow nur aus dem Chart Output-Knoten besteht. Jede angemeldete Person sieht die Reviews zu Workflows, die sie besitzt. Wählen Sie in den Eigenschaften des Knotens oder in den Einstellungen des Widgets einen **Workflow** (und **Select agent**, wenn er mehrere Review-Schritte hat), um stattdessen die Reviews dieses Workflows anzuzeigen, und zwar für alle, die ihn öffnen können; siehe [HITL-Widgets](../tabs/dashboard-tab.md#hitl-widgets).

### Gantt-Zeitpläne

Wählen Sie **Gantt** (`gantt`) für Projektzeitpläne und Aufgaben-Timelines. Setzen Sie `dataPath` auf das Aufgaben-Array, etwa `tasks`. Zeilen verwenden feste Feldnamen:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` und `end` akzeptieren ISO-Datumsangaben oder Datetime-Werte. Werte ohne Zeitzone verwenden UTC; Zeitzonen-Offsets werden nach UTC konvertiert. `end` muss am oder nach `start` liegen. `progress` ist optional (0–100, Standard 0); `dependencies` enthält bestehende Aufgaben-IDs. IDs müssen eindeutig sein. Fahren Sie mit der Maus über eine Aufgabe, um vollständige Datumsangaben, Fortschritt und Abhängigkeiten abzulesen. Große Diagramme scrollen innerhalb des Widgets. Maximal 500 Aufgaben werden akzeptiert.

Für Beispieldaten kann ein Set-Mapping namens `tasks` `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))` verwenden. Verbinden Sie es mit Chart Output mit `chartType: "gantt"` und `dataPath: "tasks"`. Mappen Sie Quellspalten mit einem Set-Knoten in diese festen Namen; `labelField` und `valueField` werden nicht verwendet.

### Entity Relationships (DB)

Wählen Sie **Entity relationships (DB)** (`erDiagram`) für Datenbankschemata und Entitätsverbindungen. Setzen Sie `dataPath` auf ein Graph-**Objekt**, etwa `graph`, das beide Arrays enthält:

```json
{
  "graph": {
    "entities": [
      { "id": "customers", "label": "Customers", "fields": [{ "name": "id", "type": "uuid", "key": "PK" }] },
      { "id": "orders", "label": "Orders", "fields": [{ "name": "customer_id", "type": "uuid", "key": "FK" }] }
    ],
    "relations": [
      { "source": "customers", "target": "orders", "sourceField": "id", "targetField": "customer_id", "cardinality": "one-to-many", "label": "places" }
    ]
  }
}
```

Felder besitzen einen `name`, optionalen `type` und optionalen `key` (`PK`, `FK`, `PK/FK` oder leer). Relationen verweisen auf bestehende Entitäts-IDs; optionale Felder `sourceField` und `targetField` verankern die Verbindung an benannten Feldern. `cardinality` akzeptiert `one-to-one`, `one-to-many` (Standard), `many-to-one` oder `many-to-many`. Entitäts-IDs und Feldnamen innerhalb jeder Entität müssen eindeutig sein. Maximal 100 Entitäten, 100 Felder pro Entität und 500 Relationen werden akzeptiert.

Konstruieren Sie `graph` mit einem Set-Knoten über `$dict(entities=array(dict(...)), relations=array(dict(...)))`; verwenden Sie `chartType: "erDiagram"` und `dataPath: "graph"`. Dies ist eine Visualisierung des von Ihnen bereitgestellten Schemas; eine Live-Datenbank wird nicht automatisch abgefragt.

Beide Typen erscheinen in **Ein Widget hinzufügen** mit einer Vorschau sowie in der Diagrammtyp-Auswahl des Knotens auf dem Canvas. Heym Work kann diese Typen vorschlagen, wenn Sie einen Zeitplan oder ein Datenbankschema beschreiben, und zeichnet Vorschauen der vorgeschlagenen Aufgaben oder Entitäten, bevor Sie die Seite erstellen.

### Interaktive Aufgabenlisten

Verwende die GitHub-flavored Markdown-Aufgabenlisten-Syntax im statischen `text`-Feld:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

Im [Dashboard](../tabs/dashboard-tab.md) werden Kontrollkästchen als anklickbare Steuerelemente gerendert (kompatibel mit Dark- und Light-Modus). Das Umschalten eines Kontrollkästchens aktualisiert das `text`-Feld des Widget-Workflows (auf einer Detailseite die Checkliste dieses Datensatzes) und bleibt über Aktualisierungen hinweg erhalten.

**Inline-Bearbeitung:** Doppelklicke auf das Label eines Aufgabenelements, um es direkt zu bearbeiten. Drücke Enter oder klicke daneben, um zu speichern; drücke Escape, um abzubrechen. Leere das Label vollständig, um dieses Element aus der Liste zu entfernen.

**Links in Aufgabenelementen:** Wenn ein Label einen Markdown-Link enthält (`[title](url)`), öffnet ein Klick auf den Link die URL, ohne das Kontrollkästchen umzuschalten. Klicke an eine andere Stelle der Zeile, um umzuschalten.

**Nur statischer Text:** Interaktivität erfordert GFM-Aufgabenlisten-Syntax (`- [ ]` / `- [x]`). Einfache dynamische Statusnachrichten ohne Aufgabenelemente bleiben schreibgeschützt. Auf dem ohne Datensatz geöffneten Dashboard wird, wenn Markdown aus `valueField` stammt, beim ersten Umschalten in das statische `text`-Feld kopiert, damit Änderungen erhalten bleiben.

**Auf einer Detailseite:** Auf einem mit einem Datensatz geöffneten Dashboard (siehe [Detailseiten](#detail-pages-pagerecord)) werden Häkchen und Bearbeitungen nur für diesen Datensatz gespeichert. Das erste Häkchen bei einem Datensatz beginnt mit dem, was seine Seite zeigt, einschließlich bereits in `text` gespeicherter Häkchen; danach zeigt der Datensatz seine eigene Checkliste statt des berechneten Markdowns, egal ob dieses aus `text` oder `valueField` kam. `text` und `valueField` des Workflows ändern sich nicht, sodass das Dashboard ohne Datensatz und jeder andere Datensatz weiterhin das anzeigen, was sie zuvor zeigten. Ein Datensatz, bei dem noch niemand ein Häkchen gesetzt hat, zeigt dasselbe wie zuvor.

Heym speichert diese Checklisten am Diagramm-Ausgabe-Knoten als `recordData`, einen Eintrag pro Datensatz (`{"ACME-1": {"text": "- [x] Call"}}`). Nur Häkchen in Kontrollkästchen und Bearbeitungen schreiben es: Ein Speichern vom Canvas, ein KI-Feintuning, ein Zurücksetzen oder der Bearbeitungsverlauf behält den gespeicherten Wert, und der Workflow, den die KI liest, lässt es aus.

### Nummerierte Listen

Text-Widgets rendern Markdown mit **explizit beibehaltenen Zeilennummern**. Stelle jeder Zeile die Nummer voran, die angezeigt werden soll (z. B. `9.`, `8.`, `7.`). Heym nummeriert die Zeilen nicht für dich neu.

**Warum explizite Nummern?** Standard-Markdown-Listen (`1.`, `2.`, `3.`) werden zu HTML-`<ol>`-Listen, die nur **aufwärts** ab der ersten Nummer zählen. Eine Liste, die als `9.` / `8.` / `7.` geschrieben ist, würde in einem normalen Markdown-Renderer als `9`, `10`, `11` angezeigt. Wenn du jeder Zeile die beabsichtigte Nummer voranstellst, vermeidest du das.

**Absteigende Listen (z. B. neueste zuerst):** Erstelle das Markdown in einer Workflow-Schleife und berechne die Anzeigenummer pro Element:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Typisches Muster:

1. Rufe ein Array von Elementen ab oder erstelle es (z. B. HTTP → `body.videos`).
2. [Loop](./loop-node.md) über das Array; verwende innerhalb des Bodys eine [Variable](./variable-node.md) mit `.add()`, um pro Iteration eine nummerierte Zeile anzuhängen.
3. Nach dem **done**-Zweig der Schleife [Set](./set-node.md) `join("\n")` auf das angesammelte Array (oder ein Äquivalent) in einen einzelnen Markdown-String.
4. Richte **Diagramm-Ausgabe** `valueField` auf diesen String (oder setze statischen `text`).

Beispiel-Zeilenausdruck innerhalb der Schleife (Label `processVideos`, Elemente mit `title` und `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Resultierendes Markdown:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Für eine einfache aufsteigende Liste, die bei 1 beginnt, stelle entweder jeder Zeile eine Nummer voran (`1.`, `2.`, `3.`) oder verwende eine Schleife mit `$loop.index + 1`. Verwende [Aufzählungslisten](#interactive-task-lists) (`- item`), wenn du keine Nummern benötigst.

## HTML-Widgets

Wählen Sie **HTML** (`html`) für eine Karte, die kein anderer Chart-Typ zeichnet. Legen Sie das Markup in `html` ab. Seine `$nodeLabel.field`-Ausdrücke werden genau wie in einem [HTML-Ausgabe-Mapper](./html-output-mapper-node.md)-Knoten aufgelöst, sodass eine Vorlage unverändert zwischen einer Seite und einem Widget wechseln kann. Um vorgelagert erzeugtes HTML anzuzeigen, etwa die Antwort eines [LLM](./llm-node.md)-Knotens, lassen Sie `html` leer und setzen `valueField` (mit `dataPath`, wenn die Zeilen verschachtelt sind).

```json
{
  "type": "chartOutput",
  "data": {
    "label": "summaryCard",
    "chartType": "html",
    "html": "<style>.n{font-size:32px;font-weight:600}</style><div class=\"n\">$stats.open</div><div>open tickets</div>",
    "title": "Summary"
  }
}
```

### Action-Ausgabe

Die anfängliche HTML-Diagramm-Ausgabe hat rechts eine **Action**-Verbindung. Verbinden Sie sie mit dem ersten Schritt, der ausgeführt werden soll, wenn jemand mit der Karte interagiert. Chart Output-Knoten, die über diesen Zweig erreicht werden, müssen den HTML-Typ verwenden und ihre Pfade beenden.

Für eine Karte mit der Bezeichnung `colorChanger` verbinden Sie **Action → Switch**. Verbinden Sie den Fall `color_change` mit **HTTP → Chart Output (HTML)** und den Fall `redraw` direkt mit seiner eigenen HTML-Diagramm-Ausgabe. Senden Sie im HTML-Template das Ereignis aus dem Klick-Handler Ihres Buttons.

```html
<button id="change">Change color</button>
<script>
  const button = document.getElementById("change");
  button.addEventListener("click", async () => {
    button.disabled = true;
    try {
      await window.heym.action("color_change", { color: "blue", request: 1 });
    } finally {
      button.disabled = false;
    }
  });
</script>
```

- `message` ist ein von Ihnen gewählter Text mit bis zu 1.024 Zeichen. Setzen Sie einen **Switch** direkt hinter die Action-Verbindung und verwenden Sie `$colorChanger.message`, um Nachrichten wie `color_change` und `redraw` auf ihre eigenen Pfade zu leiten.
- `data` kann ein Objekt, Array, String, eine Zahl, ein Boolean oder `null` sein. Lesen Sie es als `$colorChanger.data` oder verwenden Sie `$colorChanger.data.color` für eine Eigenschaft. Rufen Sie `window.heym.action(null, data)` auf, um nur Daten zu senden. Der Server akzeptiert bis zu 64 KiB JSON-Daten.
- Der [HTTP-Knoten](./http-node.md) führt die Anfrage auf dem Server mit den Anmeldedaten des Workflows aus. Eine HTML-Diagramm-Ausgabe kann die Antwort mit `$request.body` anzeigen, wenn der HTTP-Knoten `request` heißt. Buttons im zurückgegebenen HTML senden Ereignisse zurück an die Action-Verbindung des anfänglichen Charts. Ein Zweig, der kein HTML zurückgibt, lässt die Karte unverändert.

Setzen Sie im Workflow-JSON `sourceHandle` auf der Kante, die vom anfänglichen HTML-Knoten ausgeht.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

Der Action-Zweig startet nur bei einer Action. Das Öffnen oder Aktualisieren des Dashboards führt das anfängliche Rendern aus. Jede Action startet einen neuen Lauf mit dem Workflow-Zugriff des Dashboard-Eigentümers. Die Action-Antwort wird dem Betrachter angezeigt, der sie gesendet hat. Auf einer Detailseite erhält der Zweig außerdem `$page.record`. Behandeln Sie Nachricht und Daten als Eingaben des Betrachters.

### Sandbox

Das Dashboard zeigt das HTML in einem `<iframe sandbox="allow-scripts">` mit einer eigenen Content Security Policy. Widget-Inhalte können aus Daten stammen, die jemand anderes kontrolliert, etwa eine Tabellenzeile, eine HTTP-Antwort oder eine LLM-Antwort, daher hält der Frame sie von der Person fern, die das Dashboard ansieht:

| Funktioniert | Blockiert |
|-------|---------|
| Inline-`<style>`, `<script>` und SVG | Heyms Cookies, localStorage und Sitzung: Der Frame hat einen undurchsichtigen Origin |
| Styles, Skripte, Bilder und Schriftarten über `https:`- und `data:`-URLs | `fetch`, XHR, WebSocket, EventSource und Beacons |
| Links, die in einem neuen Tab geöffnet werden (nur http(s)-URLs und Pfade innerhalb von Heym) | Formulare, Popups, Dialoge, Downloads und Navigation im Heym-Tab |
| Animationen und Timer | Verschachtelte Frames, Worker, Plugins und `<base>` |

Der Frame erhält seine Anfangswerte über Ausdrücke wie `$stats.open`. Ein [Action-Zweig](#action-output) kann nach einer Interaktion auf dem Heym-Dashboard aktualisiertes HTML liefern. Der Frame folgt dem hellen oder dunklen Theme des Dashboards über `color-scheme`, hat einen transparenten Hintergrund und scrollt, wenn der Inhalt höher als das Widget ist. Dieselben Sandbox-Regeln gelten auf [Heym Work](../reference/heym-work.md)-Seiten.

## Status-Chips

Eine `table` kann eine Spalte als farbige Chips darstellen. Setze **Status column** in den Knoteneigenschaften (oder `statusColumn` in der DSL) auf einen Spaltennamen. Jeder Wert erhält einen von fünf Farbtönen, und gängige Begriffe erhalten automatisch einen ohne weitere Konfiguration:

| Farbton | Standardwörter |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | alles andere |

Der Abgleich ignoriert Groß-/Kleinschreibung, `_` und `-`, sodass `IN_PROGRESS` und `in-progress` beide als `waiting` eingestuft werden. Füge **Status tones** für weitere Werte hinzu; ein Eintrag überschreibt den Standard für diesen Wert:

```json
{
  "type": "chartOutput",
  "data": {
    "label": "invoices",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["invoice", "customer", "state"],
    "statusColumn": "state",
    "statusTones": { "Disputed": "failure" }
  }
}
```

Der Server löst jeden Wert in seinen Farbton auf, sodass Heym und Heym Work dieselben Farben anzeigen.

## Link-Buttons

Eine `table` kann eine Spalte in Buttons umwandeln, die einen Link öffnen. Setzen Sie **Link column** in den Eigenschaften des Knotens (oder `linkColumn` in der DSL) auf eine Spalte, deren Zellen eine URL enthalten, und optional **Link button text** (`linkLabel`). Jede Zelle wird zu einem Button, der ihre URL in einem neuen Tab öffnet. Ohne Button-Text zeigt der Button nur ein Link-Symbol:

| Zellwert | Öffnet |
| -------- | ------ |
| `https://jira.example.com/browse/T-1` | Eine andere Website in einem neuen Tab |
| `/dashboards` | Eine Seite innerhalb von Heym in einem neuen Tab |

Nur `http://`- und `https://`-Adressen sowie Pfade, die mit einem einzelnen `/` beginnen, werden zu Buttons. Jeder andere Wert, etwa `javascript:` oder `//host`, bleibt einfacher Text, und eine leere Zelle zeigt nichts an.

```json
{
  "type": "chartOutput",
  "data": {
    "label": "tickets",
    "chartType": "table",
    "dataPath": "rows",
    "columns": ["ticket", "owner", "url"],
    "linkColumn": "url",
    "linkLabel": "Open ticket"
  }
}
```

Der Button funktioniert neben einem [Zeilenlink](../tabs/dashboard-tab.md#detail-pages): Ein Klick auf den Button öffnet seinen Link in einem neuen Tab, und ein Klick an einer beliebigen anderen Stelle der Zeile öffnet weiterhin die Detailseite.

## Detailseiten: `$page.record`

Ein mit `?record=<value>` geöffnetes Dashboard führt jeden Widget-Workflow mit diesem Wert als `$page.record` aus. Ein Link in einer Tabellenzeile öffnet eine solche Seite; siehe [Detailseiten](../tabs/dashboard-tab.md#detail-pages). Wird das Dashboard ohne Datensatz geöffnet sowie im Ausdrucksdialog, ist `$page.record` gleich null. Ein Knoten mit dem Label `page` hat Vorrang davor.

Verwende diesen Wert, um genau den Datensatz abzurufen, um den es auf der Seite geht, zum Beispiel in einem [HTTP](./http-node.md)-Knoten:

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` ist direkt der Wert der angeklickten Zeile, wie etwa `V-1002`, und kein Objekt mit Feldern. Um diesen Datensatz in einer [DataTable](./datatable-node.md) zu finden, filtere deren Datensatzspalte nach dem Wert: Operation `find` mit dem Filter `{"vendor_id": "$page.record"}`. Ein Pfad wie `$page.record.id` wird ins Leere aufgelöst, sodass ein von der KI erstelltes oder verfeinertes Widget solche Felder verwirft und stattdessen `$page.record` liest.

Der Wert stammt aus einer URL, die jeder bearbeiten kann. Das Dashboard akzeptiert zwar nur Werte im jeweiligen Datensatzformat (standardmäßig Buchstaben, Ziffern, `-`, `_` und `.`), behandle ihn jedoch trotzdem als nicht vertrauenswürdige Eingabe: Übergib ihn dort, wo der Knoten Werte maskiert, etwa als HTTP-Query-Parameter oder als Filterwert in [DataTable](./datatable-node.md) oder ClickHouse, und baue niemals Abfragetext durch String-Verkettung damit zusammen. Widgets werden unabhängig davon, wer die Seite öffnet, weiterhin im Kontext des Dashboard-Eigentümers ausgeführt.


## Wie Daten aufgelöst werden

1. Wenn `dataPath` gesetzt ist, folgt der Knoten diesem Punktpfad in die Ausgabe des vorgelagerten Knotens.
2. Andernfalls sucht er nach einem Array: eine Liste auf oberster Ebene, ein `data`-Array oder das erste listenwertige Feld.
3. Zeilen, die direkt aus einem [Data Table](./datatable-node.md)-Knoten stammen (`{id, data, created_at}`), werden mit ihren Spalten auf oberster Ebene neben `id` gelesen, sodass `labelField`, `valueField` und `columns` direkt die eigenen Spalten der Tabelle benennen.
4. Für `table` wird jede Zeile zu einer Tabellenzeile unter Verwendung von `columns` (oder den Schlüsseln der ersten Zeile). Mit `statusColumn` enthält die Payload außerdem den Farbton jedes Werts in dieser Spalte, und mit `linkColumn` enthält sie die Link-Spalte und den Button-Text.
5. Für `numeric` und `gauge` stammt der Wert aus `valueField` in der ersten Zeile (oder dem ersten numerischen Feld).
6. Für `scatter` wird jede Zeile zu einem `[xField, yField]`-Punkt.
7. Für `text` wird die Nachricht aus `valueField` in der ersten Zeile entnommen, wenn gesetzt, andernfalls aus der statischen `text`-Konfiguration (andernfalls das erste String-Feld der ersten Zeile).
8. Für `html` ist das Markup die `html`-Vorlage, wenn sie gesetzt ist, andernfalls `valueField` in der ersten Zeile. Anders als bei `text` fällt es nie auf ein anderes String-Feld zurück.

## Beispiel

```json
{
  "type": "chartOutput",
  "data": {
    "label": "revenueChart",
    "chartType": "bar",
    "orientation": "vertical",
    "dataPath": "data",
    "labelField": "month",
    "valueField": "revenue",
    "title": "Monthly revenue"
  }
}
```

Gauge (einzelner Wert vs. ein Bereich):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "cpuGauge",
    "chartType": "gauge",
    "dataPath": "rows",
    "valueField": "value",
    "min": 0,
    "max": 100,
    "unit": "%"
  }
}
```

Scatter (X/Y-Punkte):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "correlation",
    "chartType": "scatter",
    "dataPath": "rows",
    "xField": "x",
    "yField": "y"
  }
}
```

Proportion (ein Balken aufgeteilt nach Anteil + prozentuale Legende):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "languages",
    "chartType": "proportion",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "title": "Most Used Languages"
  }
}
```

Area (gefüllter Multi-Serien-Trend):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "memCpu",
    "chartType": "area",
    "dataPath": "rows",
    "labelField": "time",
    "series": [
      { "name": "Memory", "field": "memory" },
      { "name": "CPU", "field": "cpu" }
    ],
    "title": "Memory / CPU"
  }
}
```

Bar gauge (zeilenweises Gradient-Gauge mit Werten):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "freeDisk",
    "chartType": "barGauge",
    "dataPath": "rows",
    "labelField": "name",
    "valueField": "value",
    "unit": "GB",
    "title": "Free disk space"
  }
}
```

Text (eine statische Markdown-Nachricht — keine vorgelagerten Zeilen erforderlich):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "statusNote",
    "chartType": "text",
    "text": "**Last execution** at `19:47` — all checks passed ✅",
    "title": "Status"
  }
}
```

Text (dynamisch — der Nachrichten-String wird vorgelagert erzeugt und über `valueField` abgerufen):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "lastRun",
    "chartType": "text",
    "dataPath": "rows",
    "valueField": "message"
  }
}
```

HTML (eine benutzerdefinierte Karte; die Werte stammen aus vorgelagerten Ausdrücken):

```json
{
  "type": "chartOutput",
  "data": {
    "label": "releaseCard",
    "chartType": "html",
    "html": "<div style=\"padding:12px\"><h3 style=\"margin:0\">$release.name</h3><p>$release.passed of $release.total checks passed</p></div>"
  }
}
```

## Beispielhafte AI-Prompts

Beim Generieren eines Widgets mit **AI** lassen sich Prompts wie diese eindeutig jedem Typ zuordnen:

- **Balken** — „Zeige den monatlichen Umsatz der letzten 6 Monate als vertikales Balkendiagramm mit Beispieldaten."
- **Linie** — „Stelle die täglich aktiven Nutzer der letzten 14 Tage als Liniendiagramm dar."
- **Fläche** — „Zeige die Speicher- und CPU-Auslastung der letzten 24 Stunden als Flächendiagramm mit zwei Reihen. Verwende Beispieldaten."
- **Kreis** — „Schlüssele den Ausführungsstatus (Erfolg, Fehler, abgebrochen) als Kreisdiagramm auf."
- **Tabelle** — „Zeige die Top 10 Workflows nach Ausführungsanzahl als scrollbare Tabelle mit den Spalten Name und Ausführungen. Verwende Beispieldaten."
- **Numerisch** — „Zeige die heutigen gesamten Workflow-Ausführungen als einzelnen KPI mit der Einheit 'runs'. Verwende Beispieldaten."
- **Gauge** — „Zeige die aktuelle CPU-Auslastung als Gauge von 0 bis 100 Prozent."
- **Streuung** — „Stelle die Anfragelatenz gegenüber der Payload-Größe als Streudiagramm mit Beispieldaten dar."
- **Proportion** — „Zeige meine meistgenutzten Sprachen als Proportion-Balken: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Verwende Beispieldaten."
- **Balken-Gauge** — „Zeige den freien Speicherplatz pro Volume (sda1 bis sda7) als Balken-Gauge in GB. Verwende Beispieldaten."
- **HTML**: „Füge eine HTML-Karte mit einem Verlaufs-Hintergrund hinzu, die die Release-Bereitschaft als 86 % mit einem Fortschrittsbalken und 12 von 14 bestandenen Prüfungen anzeigt. Verwende Beispieldaten."
- **Text** — „Füge ein Text-Widget mit einer Markdown-Checkliste hinzu (ein aktiviertes Element, zwei nicht aktivierte), oder liste die 5 neuesten Tutorial-Videos in absteigender Reihenfolge auf (5. bis 1.) mit YouTube-Links — stelle jeder Zeile eine explizite Nummer voran (`5. Title`, `4. Title`, …)."

## Verwandte Themen

- [Dashboard-Reiter](../tabs/dashboard-tab.md) — Widgets erstellen und anordnen
- [Ausgabe-Knoten](output-node.md) — terminaler Knoten für reguläre Workflows
