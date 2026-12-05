# Pestaña Vectorstores

La pestaña **Vectorstores** gestiona los almacenes vectoriales utilizados por los nodos [RAG](../nodes/rag-node.md). Cree almacenes, cargue documentos y compártalos con su equipo.

<video src="/features/showcase/vectorstores.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/vectorstores.webm">▶ Ver la demostración de Vectorstores</a></p>

## Crear un almacén vectorial

1. Haga clic en **New Vector Store**
2. Introduzca un nombre y una descripción opcional
3. Seleccione una **credencial** de almacén vectorial: *RAG: Qdrant + OpenAI* (servidor Qdrant externo), *RAG: Psql + OpenAI* (base de datos Postgres propia de Heym mediante pgvector) o *RAG: Custom Embeddings* (cualquier endpoint de embeddings compatible con OpenAI, dirigido a cualquiera de los backends). La credencial determina el backend del almacén.
4. De forma opcional, establezca un nombre de colección personalizado (por defecto se genera automáticamente)
5. Guarde

> El backend de un almacén queda fijado por su credencial en el momento de la creación. En un nodo RAG, el desplegable **Database** filtra los almacenes según el backend correspondiente.

## Cargar documentos

- **Upload files** – Drag and drop or pick several files. A store takes:
  - **Documents** – PDF, Word (DOCX), Excel (XLSX), Markdown, text, CSV and JSON
  - **Images** – PNG, JPEG, TIFF, WebP and BMP, read with the same Tesseract OCR as the
    [Converter](../nodes/converter-node.md) node, language detected automatically
  - **Audio** – mp3, wav, ogg, opus (WhatsApp voice notes) and flac, transcribed with the Converter's Whisper model on your
    own instance; each chunk keeps where it starts and ends in the recording
    (`start_seconds`, `end_seconds`)
  - **Any other plain-text file** – a file such as `notes` or `README` is read as text when
    it is valid UTF-8
- **Documentos de Word** – el cuerpo se lee en orden: párrafos, filas de tabla, controles de contenido y cuadros de texto. Los cambios registrados cuentan como aceptados. Se omiten encabezados, pies de página, notas al pie y comentarios
- **Libros de Excel** – se lee cada hoja de cálculo. Su primera fila no vacía nombra las columnas, y cada fila posterior se convierte en un chunk, `Column: value | Column: value`, como una fila CSV. Cada chunk conserva su `sheet` y su número de `row` tal como Excel los muestra. Una columna sin nombre se denomina por su letra, y las fórmulas se leen como el último valor guardado por Excel
- **Scanned PDFs** – pages without a text layer are read with OCR, up to 200 such pages per file
- **Background uploads** – audio and PDFs with scanned pages take minutes, so Heym reads them in
  the background. They show at the top of the store's items as *Transcribing* or *Reading scanned
  pages* and turn into a normal source when their chunks are in. A failed one shows why and can
  be dismissed. With **Override existing files**, the old version stays searchable until the new
  one is ready
- **Duplicate handling** – Elija sobrescribir u omitir los nombres de archivo duplicados
- **Progress** – El progreso de la carga se muestra durante la ingesta

Una imagen sin texto legible, un documento de Word o un libro de Excel sin texto, un archivo de audio sin voz y un archivo binario de otro tipo se rechazan con un mensaje.

## Gestionar el contenido

- **View items** – Consulte los grupos de origen y el recuento de documentos por almacén. Los archivos cargados se agrupan
  bajo su nombre de archivo; los documentos que un [nodo RAG](../nodes/rag-node.md) almacenó sin un
  `source` propio se agrupan bajo **Added workflow: _name_**, indicando el nombre del workflow que
  los escribió
- **Delete sources** – Elimine archivos concretos o grupos de origen de un almacén, incluido
  todo lo que haya añadido un workflow
- **Edit store** – Modifique el nombre, la descripción o la credencial
- **Buscar** – `POST /api/vector-stores/{id}/search` con una `query` (y un `limit` de 1 a 20,
  por defecto 5) devuelve los fragmentos que devolvería la búsqueda de un nodo RAG, empezando por la mejor coincidencia, cada uno con su
  puntuación y origen. La pantalla RAG de Heym Work lo utiliza para probar la recuperación

## Compartir

El propietario comparte un almacén con usuarios por correo electrónico o con un equipo, y elige un permiso para cada uso compartido:

| Permiso | Qué puede hacer el usuario |
|------------|----------------------|
| **Read** | Ver el almacén y sus documentos, buscarlo y usarlo en operaciones RAG `search` |
| **Write** | Todo lo que permite Read, más subir documentos, eliminar documentos y chunks, descartar cargas en segundo plano fallidas y ejecutar operaciones RAG `insert`, `upsert` y `delete` |

Cambia el permiso de un uso compartido desde el desplegable del diálogo, o elimina el uso compartido
Renombrar, eliminar y compartir el almacén siguen siendo del propietario
Los usos compartidos creados antes de que existieran los permisos son **Read**
Un usuario que llega a un almacén a través de varios usos compartidos obtiene el más fuerte
Los almacenes compartidos muestran su permiso en la tarjeta (**Shared · Read** o **Shared · Write**)
`POST /api/vector-stores/{id}/shares` y `/team-shares` aceptan `permission` (`read` o `write`, por defecto `read`); volver a publicar un usuario o equipo existente actualiza su permiso

## Desde Chat y MCP

[Chat](./chat-tab.md), el Chat de Heym Work, la [herramienta MCP](./mcp-tab.md) `heym_chat` y [A2A](../reference/a2a.md) tratan tus vector stores como bases de conocimiento:

- **Hacer una pregunta** – Cuando el nombre o la descripción de un store encaja con una pregunta, como «¿qué dice nuestra política de reembolsos sobre los bienes digitales?», Chat busca en ese store antes de ejecutar un workflow y responde a partir de los chunks coincidentes, nombrando los documentos que usó. Puede buscar en hasta cinco stores en un solo paso y lo indica cuando ninguno cubre la pregunta
- **Listar stores y documentos** – Pregunta qué bases de conocimiento tienes o qué documentos hay en una; Chat lista cada documento con su recuento de chunks
- **Acceso** – Chat llega a los stores que posees y a los compartidos contigo directamente o a través de un equipo, y los busca mediante el mismo endpoint de búsqueda que Heym Work
- **Las descripciones importan** – Cada turno muestra a Chat el nombre y los primeros 200 caracteres de la descripción de hasta 50 stores (lista el resto a petición), así que una breve descripción de lo que contiene un store le ayuda a elegir el correcto

## Uso en workflows

En un [nodo RAG](../nodes/rag-node.md), seleccione el almacén vectorial por su nombre. El nodo recupera los fragmentos relevantes y aumenta el contexto del LLM con ellos.

## Relacionado

- [Pestaña Credentials](./credentials-tab.md) – Configuración de credenciales de almacenes vectoriales (Qdrant, Postgres o embeddings personalizados)
- [Nodo RAG](../nodes/rag-node.md) – Referencia del nodo
- [Pestaña Workflows](./workflows-tab.md) – Cree workflows que utilicen RAG
- [Contextual Showcase](../reference/contextual-showcase.md) – Guía compacta de páginas para las superficies del panel
