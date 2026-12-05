# DataTable

Der **DataTable**-Knoten liest, schreibt und verwaltet Daten in Heym DataTables. Verwende ihn für CRUD-Operationen auf der hauseigenen strukturierten Speicherung ohne externe Anmeldedaten.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.rows`, `$nodeLabel.row`, `$nodeLabel.success`, `$nodeLabel.id` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `dataTableId` | UUID | DataTable aus dem [Reiter DataTable](../tabs/datatable-tab.md) |
| `dataTableOperation` | string | Operation: `find`, `getAll`, `count`, `getById`, `insert`, `update`, `remove`, `upsert` |
| `dataTableRowId` | expression | Zeilen-UUID (für getById, update, remove) |
| `dataTableData` | JSON string | Spaltenwerte: `{"column_name": "value"}` |
| `dataTableFilter` | JSON string | Filter (find/upsert/count). Boolesche Spalten verwenden unquotierte JSON-Werte `true` und `false`. `find` und `count` unterstützen Operatoren `{"age": {"$gt": 18}}`; `upsert` verwendet typsichere exakte Übereinstimmung `{"column_name": "value"}` (Vergleichsoperatoren werden für upsert nicht unterstützt) |
| `dataTableSort` | string | Sortierspalte, Präfix `-` für absteigend |
| `dataTableLimit` | number | Maximale Anzahl zurückgegebener Zeilen. Ein aus dem Canvas hinzugefügter Knoten startet bei `100`; leer oder `0` gibt jede passende Zeile zurück |

## Operationen

| Operation | Erforderliche Felder | Beschreibung |
|-----------|----------------|-------------|
| `find` | dataTableId | Zeilen finden, die einem optionalen Operator-Filter mit optionaler Sortierung/Limit entsprechen |
| `getAll` | dataTableId | Alle Zeilen mit optionaler Sortierung/Limit abrufen |
| `count` | dataTableId | Zeilen zählen, die einem optionalen Operator-Filter entsprechen (in der Datenbank gezählt; gibt nur eine Zahl zurück) |
| `getById` | dataTableId, dataTableRowId | Eine einzelne Zeile anhand ihrer UUID abrufen |
| `insert` | dataTableId, dataTableData | Eine neue Zeile einfügen |
| `update` | dataTableId, dataTableRowId, dataTableData | Zeile aktualisieren (Daten zusammenführen) |
| `remove` | dataTableId, dataTableRowId | Eine Zeile löschen |
| `upsert` | dataTableId, dataTableFilter, dataTableData | Aktualisieren, wenn eine Übereinstimmung gefunden wird, sonst einfügen |

`insert` und `upsert`, wenn es einfügt, füllen die Spaltenstandardwerte der Tabelle für Spalten, die die Daten auslassen, wie es der Reiter DataTable tut. Der Knoten lehnt eine Zeile nicht wegen einer fehlenden erforderlichen Spalte, eines Werts eines anderen Typs oder einer unbekannten Spalte ab, sodass ein Workflow, der beispielsweise Modellausgaben in eine Zahlenspalte schreibt, weiterläuft. Eindeutige Spalten werden erzwungen, und `update` und `upsert` prüfen nur die Werte, die sie ändern.

## Beispiel - Zeilen finden

```json
{
  "type": "dataTable",
  "data": {
    "label": "findActive",
    "dataTableId": "table-uuid",
    "dataTableOperation": "find",
    "dataTableFilter": "{\"status\": \"active\", \"age\": {\"$gte\": 18}, \"created_at\": {\"$contains\": \"2026-06\"}}",
    "dataTableSort": "-created_at",
    "dataTableLimit": 50
  }
}
```

## Beispiel - Zeile einfügen

```json
{
  "type": "dataTable",
  "data": {
    "label": "addUser",
    "dataTableId": "table-uuid",
    "dataTableOperation": "insert",
    "dataTableData": "{\"name\": \"$start.text\", \"status\": \"pending\"}"
  }
}
```

## Beispiel - Zeilen zählen

Zähle Zeilen, die eine Bedingung erfüllen, in einem einzigen Knoten, statt `getAll` → If/Else → Map.

```json
{
  "type": "dataTable",
  "data": {
    "label": "activeAdults",
    "dataTableId": "table-uuid",
    "dataTableOperation": "count",
    "dataTableFilter": "{\"status\": \"active\", \"age\": {\"$gt\": 18}}"
  }
}
```

Das Ergebnis ist als `$activeAdults.count` verfügbar. Ein leerer oder weggelassener Filter zählt jede Zeile.

### Filteroperatoren für find und count

In einem `find`- oder `count`-Filter bedeutet ein einfacher Wert Gleichheit; ein Objektwert wendet einen Operator an:

| Operator | Bedeutung |
|----------|---------|
| `$eq` (oder ein einfacher Wert) | Gleich |
| `$ne` | Ungleich |
| `$gt`, `$gte`, `$lt`, `$lte` | Größer-/Kleiner-Vergleiche (numerisch für Spalten vom Typ `number`, sonst Text) |
| `$contains` | Teilstring-Übereinstimmung ohne Beachtung der Groß-/Kleinschreibung |
| `$in` | Wert ist im angegebenen Array enthalten |

Beispiel, das mehrere kombiniert: `{"status": "active", "is_active": true, "age": {"$gte": 18}, "plan": {"$in": ["pro", "team"]}, "name": {"$contains": "jo"}}`. Boolesche Spalten verwenden unquotierte JSON-Werte `true` und `false`. Ein `null`-Wert passt auf Zellen, die null oder fehlend sind, und `{"$ne": null}` passt auf die Zellen, die einen Wert enthalten. Eine im Data Tables-Raster geleerte Zelle enthält einen leeren String, auf den `null` nicht passt: Verwende dafür `""`. In einem `upsert`-Filter findet `{"email": null}` eine Zeile, deren E-Mail null oder fehlend ist, und aktualisiert sie, statt eine neue Zeile einzufügen. Unbekannte Operatoren werden ignoriert. `upsert` verwendet dieselben typsicheren exakten Übereinstimmungswerte, um eine vorhandene Zeile zu finden (Vergleichsoperatoren werden für upsert nicht unterstützt).

Du kannst auch nach Zeilen-Metadaten filtern – `id`, `table_id`, `created_at`, `updated_at`, `created_by`, `updated_by` –, die als echte Spalten und nicht in deinen Daten gespeichert sind. Übergib für Daten einen vollständigen Wert für Bereichsvergleiche (z. B. `{"created_at": {"$gt": "2026-06-04"}}`) oder verwende `$contains` für eine partielle Textübereinstimmung (z. B. `{"created_at": {"$contains": "2026-06-04"}}`). Wenn eine deiner eigenen Spalten denselben Namen wie ein Metadatenfeld hat, hat die Datenspalte Vorrang.

## Ausgabezugriff

- `$nodeLabel.success` - Boolescher Erfolgsstatus
- `$nodeLabel.rows` - Array von Zeilen (find, getAll)
- `$nodeLabel.row` - Einzelnes Zeilenobjekt (getById, insert, update, upsert)
- `$nodeLabel.row.data.column_name` - Auf bestimmten Spaltenwert zugreifen
- `$nodeLabel.count` - Anzahl der Zeilen (zurückgegebene Zeilen für find/getAll; Gesamtzahl der passenden Zeilen für count)
- `$nodeLabel.id` - Zeilen-UUID (insert, update, remove)
- `$nodeLabel.found` - Boolescher Wert (getById)
- `$nodeLabel.operation` - Operationsname (z. B. `count`; `insert`/`update` für upsert)

## Keine Anmeldedaten erforderlich

Im Gegensatz zu externen Integrationen arbeitet DataTable auf Heyms interner Datenbank. Die Zugriffsberechtigungen des Workflow-Eigentümers werden automatisch geprüft.

## Vom AI Assistant erstellt

Wenn der [AI Assistant](../reference/ai-assistant.md#data-tables) oder der [Chat](../tabs/chat-tab.md) diesen Knoten erstellt, wählt oder erstellt er die Tabelle mit dir und schreibt die exakten Spaltennamen der Tabelle in `dataTableData` und `dataTableFilter`.

## Verwandtes

- [Reiter DataTable](../tabs/datatable-tab.md) - Tabellen erstellen und verwalten
- [Grist-Knoten](./grist-node.md) - Externe Tabellenkalkulations-Integration
- [Expression DSL](../reference/expression-dsl.md) - Ausdruckssyntax für dynamische Werte
