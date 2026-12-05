# Reiter Vektorspeicher

Der Reiter **Vektorspeicher** verwaltet Vektorspeicher, die von [RAG](../nodes/rag-node.md)-Knoten verwendet werden. Erstellen Sie Speicher, laden Sie Dokumente hoch und teilen Sie diese mit Ihrem Team.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Video-Demo zu Vektorspeichern ansehen</a></p>

## Einen Vektorspeicher erstellen

1. Klicken Sie auf **New Vector Store**
2. Geben Sie einen Namen und optional eine Beschreibung ein
3. Wählen Sie eine Vektorspeicher-**Anmeldedaten**-Konfiguration (*Credential*) – *RAG: Qdrant + OpenAI* (externer Qdrant-Server), *RAG: Psql + OpenAI* (Heyms eigene Postgres-Datenbank über pgvector) oder *RAG: Custom Embeddings* (jeder OpenAI-kompatible Embedding-Endpoint für eines der beiden Backends). Die Anmeldedaten bestimmen das Backend des Speichers.
4. Legen Sie optional einen benutzerdefinierten Sammlungsnamen fest (standardmäßig automatisch generiert)
5. Speichern

> Das Backend eines Speichers wird bei der Erstellung durch seine Anmeldedaten festgelegt. In einem RAG-Knoten filtert das Dropdown **Database** die Speicher passend zum jeweiligen Backend.

## Dokumente hochladen

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Word-Dokumente** – der Textkörper wird der Reihe nach gelesen: Absätze, Tabellenzeilen, Inhaltssteuerelemente und Textfelder. Nachverfolgte Änderungen gelten als akzeptiert. Kopf- und Fußzeilen, Fußnoten und Kommentare bleiben außen vor
- **Excel-Arbeitsmappen** – jedes Arbeitsblatt wird gelesen. Seine erste nicht leere Zeile benennt die Spalten, und jede folgende Zeile wird ein Chunk, `Column: value | Column: value`, wie eine CSV-Zeile. Jeder Chunk behält sein `sheet` und seine `row`-Nummer, wie Excel sie anzeigt. Eine Spalte ohne Namen wird mit ihrem Buchstaben bezeichnet, und Formeln werden als der zuletzt von Excel gespeicherte Wert gelesen
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplikatbehandlung** – Wählen Sie, ob doppelte Dateinamen überschrieben oder übersprungen werden sollen
- **Fortschritt** – Der Upload-Fortschritt wird während der Verarbeitung angezeigt

Ein Bild ohne lesbaren Text, ein Word-Dokument oder eine Excel-Arbeitsmappe ohne Text, eine Audiodatei ohne Sprache und eine Binärdatei eines anderen Typs werden mit einer Meldung abgelehnt.

## Inhalte verwalten

- **Elemente anzeigen** – Sehen Sie Quellgruppen und Dokumentanzahlen pro Speicher. Hochgeladene Dateien werden
  unter ihrem Dateinamen gruppiert; Dokumente, die ein [RAG-Knoten](../nodes/rag-node.md) ohne eigene
  `source` gespeichert hat, werden unter **Added workflow: _name_** gruppiert und nennen den Workflow, der
  sie geschrieben hat
- **Quellen löschen** – Entfernen Sie bestimmte Dateien oder Quellgruppen aus einem Speicher, einschließlich
  aller Einträge, die ein einzelner Workflow hinzugefügt hat
- **Speicher bearbeiten** – Ändern Sie Name, Beschreibung oder Anmeldedaten
- **Suche** – `POST /api/vector-stores/{id}/search` mit einer `query` (und einem `limit` von 1 bis 20,
  Standard 5) gibt die Chunks zurück, die eine Suche eines RAG-Knotens liefern würde, beste Treffer zuerst, jeweils mit
  Score und Quelle. Die RAG-Ansicht von Heym Work nutzt dies zum Testen des Retrievals

## Teilen

Der Eigentümer teilt einen Speicher per E-Mail mit Benutzern oder mit einem Team und wählt für jede Freigabe eine Berechtigung:

| Berechtigung | Was der Benutzer tun kann |
|------------|----------------------|
| **Read** | Den Speicher und seine Dokumente sehen, ihn durchsuchen und in RAG-`search`-Operationen verwenden |
| **Write** | Alles, was Lesen erlaubt, plus Dokumente hochladen, Dokumente und Chunks löschen, fehlgeschlagene Hintergrund-Uploads verwerfen und RAG-`insert`-, `upsert`- und `delete`-Operationen ausführen |

Ändern Sie die Berechtigung einer Freigabe über das Dropdown-Menü im Dialog oder entfernen Sie die Freigabe
Umbenennen, Löschen und Teilen des Speichers bleiben beim Eigentümer
Freigaben, die vor der Einführung von Berechtigungen erstellt wurden, sind **Read**
Ein Benutzer, der einen Speicher über mehrere Freigaben erreicht, erhält die stärkste davon
Geteilte Speicher zeigen ihre Berechtigung auf der Karte (**Shared · Read** oder **Shared · Write**)
`POST /api/vector-stores/{id}/shares` und `/team-shares` akzeptieren `permission` (`read` oder `write`, Standard `read`); ein erneutes Posten eines bestehenden Benutzers oder Teams aktualisiert dessen Berechtigung

## Aus Chat und MCP

[Chat](./chat-tab.md), der Chat von Heym Work, das `heym_chat`-[MCP-Tool](./mcp-tab.md) und [A2A](../reference/a2a.md) behandeln Ihre Vektorspeicher als Wissensdatenbanken:

- **Eine Frage stellen** – Wenn Name oder Beschreibung eines Speichers zu einer Frage passen, etwa „Was sagt unsere Rückgaberichtlinie zu digitalen Waren?“, durchsucht Chat diesen Speicher, bevor er einen Workflow ausführt, und antwortet aus den passenden Chunks, wobei er die verwendeten Dokumente nennt. Er kann bis zu fünf Speicher in einem Schritt durchsuchen und sagt es, wenn keiner davon die Frage abdeckt
- **Speicher und Dokumente auflisten** – Fragen Sie, welche Wissensdatenbanken Sie haben oder welche Dokumente sich in einer befinden; Chat listet jedes Dokument mit seiner Chunk-Anzahl auf
- **Zugriff** – Chat erreicht die Speicher, die Sie besitzen, und die, die direkt oder über ein Team mit Ihnen geteilt wurden, und durchsucht sie über denselben Such-Endpoint wie Heym Work
- **Beschreibungen zählen** – Jeder Durchlauf zeigt Chat den Namen und die ersten 200 Zeichen der Beschreibung von bis zu 50 Speichern (die übrigen listet er auf Anfrage auf), daher hilft eine kurze Beschreibung des Speicherinhalts ihm, den richtigen auszuwählen

## Verwendung in Workflows

Wählen Sie in einem [RAG-Knoten](../nodes/rag-node.md) den Vektorspeicher anhand seines Namens aus. Der Knoten ruft relevante Chunks ab und reichert den LLM-Kontext damit an.

## Verwandte Themen

- [Reiter Anmeldedaten](./credentials-tab.md) – Einrichtung der Vektorspeicher-Anmeldedaten (Qdrant, Postgres oder benutzerdefinierte Embeddings)
- [RAG-Knoten](../nodes/rag-node.md) – Knoten-Referenz
- [Reiter Workflows](./workflows-tab.md) – Workflows erstellen, die RAG verwenden
- [Kontextuelle Übersicht](../reference/contextual-showcase.md) – Kompakter Seitenleitfaden für Dashboard-Oberflächen
