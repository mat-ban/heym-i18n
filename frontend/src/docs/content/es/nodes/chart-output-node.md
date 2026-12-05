# Salida de Gráfico

El nodo **Salida de Gráfico** es el nodo terminal de un workflow de [widget de panel](../tabs/dashboard-tab.md). Toma las filas producidas por los nodos anteriores y las convierte en un payload de gráfico estandarizado que el panel muestra.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 1 |
| Salidas | 0 (terminal) |
| Salida | Payload de gráfico estandarizado |

Coloque este nodo **al final** de un workflow de widget de panel. Para las relaciones de entidades, el nodo anterior produce un objeto de grafo (consulte [Entity relationships](#entity-relationships-db)). Los demás gráficos basados en datos usan una matriz de objetos de fila, por ejemplo:

```json
[
  { "month": "Jan", "revenue": 120 },
  { "month": "Feb", "revenue": 150 }
]
```

Cuando solo tenga datos de ejemplo (sin una fuente real), produzca esas filas con un nodo **Set** usando `$array(dict(...), dict(...))` — por ejemplo `$array(dict(month="Jan", revenue=120), dict(month="Feb", revenue=150))`. **No** use `${...}` ni literales de objeto `{...}` sin procesar; Heym solo construye objetos con `dict(key=value)`.

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `label` | string | Identificador del nodo (camelCase) |
| `chartType` | string | `pie`, `bar`, `line`, `area`, `table`, `numeric`, `gauge`, `scatter`, `proportion`, `barGauge`, `gantt`, `erDiagram`, `text`, `html` o `hitl` |
| `orientation` | string | `vertical` u `horizontal` (solo gráficos de barras) |
| `dataPath` | string | Ruta con puntos hacia la matriz de filas (u objeto de grafo para `erDiagram`) en la salida anterior (por ejemplo `data` o `result.items`). Déjelo vacío para la detección automática. |
| `labelField` | string | Clave de fila usada como etiqueta de categoría (pie/bar/line) |
| `valueField` | string | Clave de fila usada como valor numérico (pie/bar/line/numeric/gauge) |
| `series` | array | Definición opcional de varias series `[{ "name": "Sent", "field": "sent" }]` para bar/line (sustituye a `valueField`) |
| `columns` | array | Lista opcional de columnas para `table` (de forma predeterminada, las claves de la primera fila) |
| `statusColumn` | string | Columna opcional de `table` que se muestra como [chips de estado](#status-chips) de colores. Debe formar parte de las columnas mostradas. |
| `statusTones` | object | Asignación opcional de valor de estado a tono (`success`, `attention`, `failure`, `waiting`, `neutral`) para valores no cubiertos por los predeterminados |
| `linkColumn` | string | Columna `table` opcional cuyas celdas contienen una URL, mostrada como un [botón de enlace](#link-buttons) que la abre en una pestaña nueva. Debe formar parte de las columnas mostradas. |
| `linkLabel` | string | Texto opcional del botón de enlace. Si está vacío, el botón solo muestra un icono de enlace. |
| `xField` / `yField` | string | Claves de fila para los ejes numéricos X e Y (scatter) |
| `min` / `max` | number | Rango numérico para `gauge` (de forma predeterminada `0` / `100`) |
| `unit` | string | Unidad opcional mostrada junto a un valor `numeric` o `gauge` |
| `text` | string | Mensaje markdown estático para el tipo de gráfico `text` (sin expresiones). Déjelo vacío y defina `valueField` para mostrar un mensaje dinámico de los datos anteriores. |
| `html` | string | Plantilla HTML para el tipo de gráfico `html`. Las expresiones `$nodeLabel.field` se rellenan como en el [mapeador de salida HTML](./html-output-mapper-node.md). Déjelo vacío y defina `valueField` para mostrar HTML producido anteriormente. |
| `title` | string | Título de gráfico opcional |
| `hitlWorkflowId` | string | Solo para `hitl`. Muestra únicamente las revisiones de este workflow. Si está vacío, el widget muestra todas las revisiones. |
| `hitlNodeId` | string | Solo para `hitl`. Restringe `hitlWorkflowId` a un paso: un Agent con revisión humana, o un paso de Slack de aprobación, botones o formulario. |

### Expresiones en la configuración

`title`, `url`, `dataPath`, `labelField`, `valueField`, `xField`, `yField`, `min`, `max`, `unit`, `statusColumn`, `linkColumn` y `linkLabel` aceptan referencias `$`, rellenadas cuando se ejecuta el widget, al igual que `html`. Por ejemplo `"title": "Orders for $page.record"` en una página de detalle, o un `max` de gauge establecido en `$stats.target` desde un nodo Set anterior llamado `stats`, que siempre se lee como número. Un texto que no es una referencia, como `$5` o `$PATH`, se deja tal cual.

`text` es la excepción: es un mensaje markdown estático que no acepta expresiones, porque las casillas de un widget de texto lo modifican. Para mostrar un mensaje construido anteriormente, deje `text` vacío y defina `valueField`.

## Tipos de gráfico

- **bar / line / area / pie** — gráficos categóricos impulsados por `labelField` + `valueField` (o `series` para bar/line/area de varias series). `area` es un gráfico de tendencia relleno.
- **table** — filas sin procesar mostradas como una tabla desplazable usando `columns`. Una columna puede mostrarse como [chips de estado](#status-chips) y las filas pueden abrir una [página de detalle](../tabs/dashboard-tab.md#detail-pages).
- **numeric** — un único valor KPI de la primera fila, con una `unit` opcional.
- **gauge** — un único valor mostrado en un rango `min`–`max` (por ejemplo, un porcentaje). Usa `valueField`.
- **scatter** — puntos X/Y de `xField` y `yField` para gráficos de correlación.
- **proportion** — una única barra horizontal dividida en partes con leyenda de porcentaje (por ejemplo, un desglose de idiomas). Usa `labelField` + `valueField`.
- **barGauge** — un gauge horizontal por fila con un degradado de rojo→verde y un valor (por ejemplo, espacio libre en disco). Usa `labelField` + `valueField`, con `unit` y `max` opcionales (de forma predeterminada, el valor de fila más alto).
- **gantt** — cronogramas de tareas con fechas, progreso y dependencias; consulte [Planificaciones Gantt](#gantt-schedules).
- **erDiagram** — entidades de base de datos, campos, claves y relaciones; consulte [Entity relationships](#entity-relationships-db).
- **text** — un mensaje markdown (por ejemplo, una nota de estado como «Última ejecución a las 19:47»). Coloque el markdown en `text` para un mensaje estático, o deje `text` vacío y defina `valueField` para mostrar una cadena producida anteriormente. Admite encabezados, negrita/cursiva, [listas](../nodes/chart-output-node.md#interactive-task-lists), enlaces y código en línea.
- **html**: su propio HTML, CSS y JavaScript, renderizados en un marco aislado; consulte [widgets HTML](#html-widgets).
- **hitl** — un carrusel de sus revisiones humanas pendientes. El encabezado muestra `1/n pending`; la flecha izquierda está deshabilitada en la primera tarjeta y la derecha en la última. El nombre del workflow abre esa ejecución en el lienzo. **Approve**, **Request changes** y **Reject** la resuelven, y el icono de historial junto al título del widget abre esa ejecución en el diálogo de historial de la misma página. Este tipo de gráfico ignora las filas anteriores, por lo que el workflow del widget consta únicamente del nodo Salida de Gráfico. Cada persona que inicia sesión ve las revisiones de los workflows que posee. Elija un **Workflow** (y **Select agent** cuando tenga varios pasos de revisión) en las propiedades del nodo o en la configuración del widget para mostrar en su lugar las revisiones de ese workflow, para todos los que puedan abrirlo; consulte [widgets HITL](../tabs/dashboard-tab.md#hitl-widgets).

### Planificaciones Gantt

Elija **Gantt** (`gantt`) para cronogramas de proyectos y líneas de tiempo de tareas. Establezca `dataPath` en la matriz de tareas, por ejemplo `tasks`. Las filas usan nombres de campo fijos:

```json
{
  "tasks": [
    { "id": "design", "label": "Design", "start": "2026-10-01", "end": "2026-10-05", "progress": 100 },
    { "id": "build", "label": "Build", "start": "2026-10-05", "end": "2026-10-14", "progress": 40, "dependencies": ["design"] }
  ]
}
```

`start` y `end` aceptan fechas u horas ISO. Los valores sin zona horaria usan UTC; las horas con desplazamiento se convierten a UTC. `end` debe ser mayor o igual que `start`. `progress` es opcional (0–100, de forma predeterminada 0); `dependencies` contiene ids de tareas existentes. Los ids deben ser únicos. Pase el cursor sobre una tarea para leer sus fechas completas, su progreso y sus dependencias. Los gráficos grandes se desplazan dentro del widget. Se aceptan como máximo 500 tareas.

Para datos de ejemplo, un mapeo Set llamado `tasks` puede usar `$array(dict(id="design", label="Design", start="2026-10-01", end="2026-10-05", progress=60))`. Conéctelo a Chart Output con `chartType: "gantt"` y `dataPath: "tasks"`. Asigne las columnas de origen a estos nombres fijos mediante un nodo Set; `labelField` y `valueField` no se usan.

### Entity relationships (DB)

Elija **Entity relationships (DB)** (`erDiagram`) para esquemas de base de datos y vínculos de entidades. Establezca `dataPath` en un **objeto** de grafo, como `graph`, que contenga ambas matrices:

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

Los campos tienen un `name`, un `type` opcional y una `key` opcional (`PK`, `FK`, `PK/FK` o vacía). Las relaciones hacen referencia a ids de entidades existentes; los campos opcionales `sourceField` y `targetField` anclan el vínculo a campos con nombre. `cardinality` acepta `one-to-one`, `one-to-many` (predeterminado), `many-to-one` o `many-to-many`. Los ids de entidad y los nombres de campo dentro de cada entidad deben ser únicos. Se aceptan como máximo 100 entidades, 100 campos por entidad y 500 relaciones.

Con un nodo Set, construya `graph` usando `$dict(entities=array(dict(...)), relations=array(dict(...)))`; use `chartType: "erDiagram"` y `dataPath: "graph"`. Es una visualización del esquema que proporcione; no inspecciona automáticamente una base de datos activa.

Ambos tipos aparecen en **Add widget** con una vista previa y en el selector de tipo de gráfico del nodo en el lienzo. Heym Work puede proponer estos tipos cuando describa un cronograma o un esquema de base de datos, dibujando las tareas o entidades propuestas antes de que construya la página.

### Listas de tareas interactivas

Use la sintaxis de lista de tareas Markdown de estilo GitHub en el campo estático `text`:

```markdown
- [x] Option 1
- [ ] Option 2
- [ ] Option 3
```

En el [Dashboard](../tabs/dashboard-tab.md), las casillas se renderizan como controles en los que se puede hacer clic (compatibles con modo oscuro y claro). Al marcar una casilla se actualiza el campo `text` del workflow del widget (en una página de detalle, la lista de verificación de ese registro) y persiste tras la recarga.

**Edición en línea:** haga doble clic en la etiqueta de una tarea para editarla en el mismo lugar. Pulse Entrar o haga clic fuera para guardar; pulse Escape para cancelar. Borre la etiqueta por completo para eliminar ese elemento de la lista.

**Enlaces en elementos de tarea:** cuando una etiqueta contiene un enlace Markdown (`[title](url)`), hacer clic en el enlace abre la URL sin marcar la casilla. Haga clic en cualquier otra parte de la fila para alternar el estado.

**Solo texto estático:** la interactividad requiere la sintaxis de lista de tareas GFM (`- [ ]` / `- [x]`). Los mensajes de estado dinámicos simples, sin elementos de tarea, siguen siendo de solo lectura. En el panel abierto sin un registro, cuando el markdown proviene de `valueField`, la primera alternancia lo copia al campo estático `text` para que los cambios persistan.

**En una página de detalle:** en un panel abierto con un registro (consulte [Páginas de detalle](#detail-pages-pagerecord)), las casillas marcadas y las ediciones se guardan solo para ese registro. La primera marca de un registro parte de lo que muestra su página, incluidas las casillas ya guardadas en `text`; después, el registro muestra su propia lista de verificación en lugar del markdown calculado, tanto si viene de `text` como de `valueField`. Los campos `text` y `valueField` del workflow no cambian, por lo que el panel sin registro y todos los demás registros conservan su visualización. Un registro que nadie ha marcado todavía se muestra como antes.

Heym conserva estas listas de verificación en el nodo Salida de Gráfico como `recordData`, una entrada por registro (`{"ACME-1": {"text": "- [x] Call"}}`). Solo las marcas y ediciones de casillas lo escriben: un guardado desde el lienzo, un refinamiento con IA, una restauración o el historial de cambios conserva el valor almacenado, y el workflow que lee la IA lo excluye.

### Listas numeradas

Los widgets de texto renderizan Markdown **conservando los números de línea explícitos**. Anteponga a cada línea el número que desee mostrar (por ejemplo `9.`, `8.`, `7.`). Heym no renumera las líneas por usted.

**Por qué números explícitos:** las listas ordenadas Markdown estándar (`1.`, `2.`, `3.`) se convierten en listas HTML `<ol>`, que solo cuentan **hacia arriba** desde el primer número. Una lista escrita como `9.` / `8.` / `7.` se mostraría como `9`, `10`, `11` en un renderizador Markdown típico. Anteponer a cada línea el número deseado evita ese problema.

**Listas descendentes (por ejemplo, de más reciente a más antigua):** construya el Markdown en un bucle de workflow y calcule el número mostrado de cada elemento:

```
${loop.total - loop.index}. [${item.title}](https://example.com/watch?v=${item.id})
```

Patrón típico:

1. Obtenga o construya una matriz de elementos (por ejemplo, HTTP → `body.videos`).
2. Ejecute un [Loop](./loop-node.md) sobre la matriz; dentro del cuerpo, use una [Variable](./variable-node.md) con `.add()` para añadir una línea numerada por iteración.
3. Tras la rama **done** del bucle, use [Set](./set-node.md) con `join("\n")` sobre la matriz acumulada (o equivalente) para producir una única cadena Markdown.
4. Apunte el `valueField` de **Chart Output** a esa cadena (o defina el `text` estático).

Ejemplo de expresión de línea dentro del bucle (etiqueta `processVideos`, elementos con `title` e `id`):

```
$processVideos.total - $processVideos.index + ". [" + $processVideos.item.title + "](https://www.youtube.com/watch?v=" + $processVideos.item.id + ")"
```

Markdown resultante:

```markdown
9. [Latest video](https://www.youtube.com/watch?v=abc)
8. [Previous video](https://www.youtube.com/watch?v=def)
1. [Oldest video](https://www.youtube.com/watch?v=xyz)
```

Para una lista ascendente simple que empiece en 1, anteponga cada línea (`1.`, `2.`, `3.`) o use un bucle con `$loop.index + 1`. Use [listas con viñetas](#interactive-task-lists) (`- item`) cuando no necesite números.

## Widgets HTML

Elija **HTML** (`html`) para una tarjeta que ningún otro tipo de gráfico dibuje. Coloque el marcado en `html`. Sus expresiones `$nodeLabel.field` se resuelven exactamente como en un nodo [mapeador de salida HTML](./html-output-mapper-node.md), de modo que una plantilla pasa de una página a un widget sin cambios. Para mostrar HTML producido anteriormente, como la respuesta de un nodo [LLM](./llm-node.md), deje `html` vacío y defina `valueField` (con `dataPath` cuando las filas estén anidadas).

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

### Salida de acción

La Salida de Gráfico HTML inicial tiene una conexión **Action** a su derecha. Conéctela al primer paso que deba ejecutarse cuando una persona interactúe con la tarjeta. Los nodos Salida de Gráfico alcanzados a través de esa rama deben usar el tipo HTML y terminar sus rutas.

Para una tarjeta etiquetada `colorChanger`, conecte **Action → Switch**. Conecte el caso `color_change` a **HTTP → Chart Output (HTML)** y el caso `redraw` directamente a su propia Salida de Gráfico HTML. En la plantilla HTML, envíe el evento desde el manejador de clic de su botón.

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

- `message` es un texto que usted elige, de hasta 1.024 caracteres. Coloque un **Switch** justo después de la conexión Action y use `$colorChanger.message` para dirigir mensajes como `color_change` y `redraw` a sus propias rutas.
- `data` puede ser un objeto, una matriz, una cadena, un número, un booleano o `null`. Léalo como `$colorChanger.data`, o use `$colorChanger.data.color` para una propiedad. Llame a `window.heym.action(null, data)` para enviar solo datos. El servidor acepta hasta 64 KiB de datos JSON.
- El [nodo HTTP](./http-node.md) ejecuta la solicitud en el servidor con las credenciales del workflow. Una Salida de Gráfico HTML puede mostrar la respuesta usando `$request.body` si el nodo HTTP se llama `request`. Los botones del HTML devuelto envían eventos a la conexión Action del gráfico inicial. Una rama que no devuelve HTML deja la tarjeta tal cual.

En el JSON del workflow, establezca `sourceHandle` en la arista que sale del nodo HTML inicial.

```json
{
  "id": "color-action",
  "source": "colorChanger",
  "sourceHandle": "action",
  "target": "typeSwitch"
}
```

La rama Action solo se inicia con una acción. Abrir o recargar el panel ejecuta el renderizado inicial. Cada acción inicia una nueva ejecución usando el acceso al workflow del propietario del panel. La respuesta de la acción se muestra al espectador que la envió. En una página de detalle, la rama también recibe `$page.record`. Trate el mensaje y los datos como entrada del espectador.

### Sandbox

El panel renderiza el HTML en un `<iframe sandbox="allow-scripts">` con su propia Content Security Policy. El contenido del widget puede venir de datos controlados por otra persona, como una fila de tabla, una respuesta HTTP o una respuesta LLM, por lo que el marco lo mantiene separado de la persona que ve el panel:

| Funciona | Bloqueado |
|-------|---------|
| `<style>`, `<script>` y SVG en línea | Cookies, localStorage y la sesión de Heym: el marco tiene un origen opaco |
| Estilos, scripts, imágenes y fuentes a través de URL `https:` y `data:` | `fetch`, XHR, WebSocket, EventSource y balizas |
| Enlaces, que se abren en una pestaña nueva (solo URL http(s) y rutas internas de Heym) | Formularios, ventanas emergentes, diálogos, descargas y navegación en la pestaña de Heym |
| Animaciones y temporizadores | Marcos anidados, workers, plugins y `<base>` |

El marco obtiene sus valores iniciales mediante expresiones como `$stats.open`. Una [rama Action](#action-output) puede entregar HTML actualizado tras una interacción en el panel de Heym. El marco sigue el tema claro u oscuro del panel mediante `color-scheme`, tiene fondo transparente y se desplaza cuando el contenido es más alto que el widget. Las mismas reglas de sandbox se aplican en las páginas de [Heym Work](../reference/heym-work.md).

## Chips de estado

Una `table` puede mostrar una columna como chips de colores. Establezca **Status column** en las propiedades del nodo (o `statusColumn` en el DSL) con el nombre de una columna. Cada valor recibe uno de cinco tonos, y los términos comunes lo reciben sin configuración:

| Tono | Palabras predeterminadas |
|------|---------------|
| `success` | success, successful, succeeded, done, complete, completed, approved, active, ok, paid, passed, healthy, resolved, won, delivered, published |
| `attention` | warning, attention, review, needs review, at risk, partial, degraded, overdue, unpaid, expiring |
| `failure` | failed, failure, error, errored, rejected, declined, blocked, lost, expired |
| `waiting` | pending, waiting, queued, running, in progress, processing, scheduled, draft, new, open |
| `neutral` | todo lo demás |

La coincidencia ignora mayúsculas, `_` y `-`, por lo que `IN_PROGRESS` e `in-progress` producen ambos `waiting`. Añada **Status tones** para otros valores; una entrada anula el valor predeterminado de ese estado:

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

El servidor resuelve cada valor a su tono, de modo que Heym y Heym Work muestran los mismos colores.

## Botones de enlace

Una `table` puede convertir una columna en botones que abren un enlace. Establezca **Link column** en las propiedades del nodo (o `linkColumn` en el DSL) con una columna cuyas celdas contengan una URL, y opcionalmente **Link button text** (`linkLabel`). Cada celda se convierte en un botón que abre su URL en una pestaña nueva. Sin texto de botón, el botón solo muestra un icono de enlace:

| Valor de celda | Abre |
|------------|-------|
| `https://jira.example.com/browse/T-1` | Otro sitio, en una pestaña nueva |
| `/dashboards` | Una página de Heym, en una pestaña nueva |

Solo las direcciones `http://` y `https://` y las rutas que empiezan por una sola `/` se convierten en botones. Cualquier otro valor, como `javascript:` o `//host`, permanece como texto sin formato, y una celda vacía no muestra nada.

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

El botón funciona junto a un [enlace de fila](../tabs/dashboard-tab.md#detail-pages): hacer clic en el botón abre su enlace en una pestaña nueva, y hacer clic en cualquier otra parte de la fila sigue abriendo la página de detalle.

## Páginas de detalle: `$page.record`

Un panel abierto con `?record=<value>` ejecuta cada workflow de widget con ese valor en `$page.record`. Un enlace de fila de tabla abre una página así; consulte [Páginas de detalle](../tabs/dashboard-tab.md#detail-pages). En un panel abierto sin registro, y en el diálogo de expresión, `$page.record` es null. Un nodo llamado `page` tiene prioridad sobre ese valor.

Úselo para obtener el registro exacto de la página, por ejemplo en un nodo [HTTP](./http-node.md):

```
https://crm.example.com/api/customers?id=$page.record
```

`$page.record` es el valor de la propia fila en la que se hizo clic, como `V-1002`, no un objeto con campos. Para encontrar ese registro en un [DataTable](./datatable-node.md), filtre su columna de registro por ese valor: operación `find` con el filtro `{"vendor_id": "$page.record"}`. Una ruta como `$page.record.id` no resuelve nada, así que un widget generado o refinado por IA elimina esos subcampos y lee `$page.record` directamente.

El valor proviene de una URL que cualquiera puede editar. El panel solo acepta valores que coincidan con el formato de registro (letras, dígitos, `-`, `_` y `.` de forma predeterminada), pero trátelo igualmente como entrada no fiable: páselo donde el nodo escape los valores, como un parámetro de consulta HTTP o un valor de filtro de [DataTable](./datatable-node.md) o ClickHouse, y nunca construya texto de consulta concatenando cadenas. Los widgets siempre se ejecutan como el propietario del panel, sea quien sea la persona que abre la página.

## Cómo se resuelven los datos

1. Si `dataPath` está definido, el nodo sigue esa ruta con puntos en la salida anterior.
2. En caso contrario, busca una matriz: una lista de nivel superior, una matriz `data`, o el primer campo de tipo lista.
3. Las filas que provienen directamente de un nodo [Data Table](./datatable-node.md) (`{id, data, created_at}`) se leen con sus columnas en el nivel superior junto a `id`, de modo que `labelField`, `valueField` y `columns` apuntan directamente a las columnas de la tabla.
4. Para `table`, cada fila se convierte en una fila de tabla usando `columns` (o las claves de la primera fila). Con `statusColumn`, el payload también transporta el tono de cada valor de esa columna, y con `linkColumn` transporta la columna de enlace y el texto del botón.
5. Para `numeric` y `gauge`, el valor viene de `valueField` en la primera fila (o del primer campo numérico).
6. Para `scatter`, cada fila se convierte en un punto `[xField, yField]`.
7. Para `text`, el mensaje se extrae de `valueField` en la primera fila cuando está definido; de lo contrario, de la configuración estática `text` (o, en su defecto, del primer campo de tipo cadena de la primera fila).
8. Para `html`, el marcado es la plantilla `html` cuando está definida; de lo contrario, `valueField` en la primera fila. A diferencia de `text`, nunca recurre a otro campo de tipo cadena.

## Ejemplo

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

Gauge (valor único frente a un rango):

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

Scatter (puntos X/Y):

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

Proportion (una barra segmentada por parte + leyenda de porcentaje):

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

Area (tendencia de varias series rellena):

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

Bar gauge (gauge de degradado por fila con valores):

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

Text (un mensaje markdown estático — no requiere filas anteriores):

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

Text (dinámico — la cadena del mensaje se produce anteriormente y se obtiene mediante `valueField`):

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

HTML (una tarjeta personalizada; los valores provienen de expresiones anteriores):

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

## Prompts de IA de ejemplo

Al generar un widget con la **IA**, prompts como estos se corresponden directamente con cada tipo:

- **Bar** — «Muestre los ingresos mensuales de los últimos 6 meses como un gráfico de barras verticales con datos de ejemplo.»
- **Line** — «Trace los usuarios activos diarios de los últimos 14 días como un gráfico de líneas.»
- **Area** — «Muestre el uso de memoria y CPU de las últimas 24 horas como un gráfico de áreas con dos series. Use datos de ejemplo.»
- **Pie** — «Desglose el estado de ejecución (éxito, error, cancelado) como un gráfico circular.»
- **Table** — «Muestre los 10 workflows principales por número de ejecuciones como una tabla desplazable con las columnas nombre y ejecuciones. Use datos de ejemplo.»
- **Numeric** — «Muestre el total de ejecuciones de workflows de hoy como un único KPI con la unidad 'runs'. Use datos de ejemplo.»
- **Gauge** — «Muestre el uso actual de CPU como un gauge de 0 a 100 por ciento.»
- **Scatter** — «Trace la latencia de solicitudes frente al tamaño del payload como un gráfico de dispersión con datos de ejemplo.»
- **Proportion** — «Muestre mis lenguajes más usados como una barra de proporción: Kotlin 49,64 %, JavaScript 23,73 %, TypeScript 11,64 %, Java 8,92 %, Python 6,06 %. Use datos de ejemplo.»
- **Bar gauge** — «Muestre el espacio libre en disco por volumen (sda1 a sda7) como un bar gauge en GB. Use datos de ejemplo.»
- **HTML**: «Añada una tarjeta HTML con un fondo degradado que muestre la preparación del lanzamiento al 86 % con una barra de progreso y 12 de 14 comprobaciones superadas. Use datos de ejemplo.»
- **Text** — «Añada un widget de texto con una lista de verificación markdown (un elemento marcado, dos sin marcar), o enumere los 5 últimos vídeos de tutorial en orden descendente (de 5. a 1.) con enlaces de YouTube — anteponga a cada línea un número explícito (`5. Title`, `4. Title`, …).»

## Relacionado

- [Pestaña Dashboard](../tabs/dashboard-tab.md) — construir y organizar widgets
- [Nodo Output](output-node.md) — nodo terminal para workflows clásicos
