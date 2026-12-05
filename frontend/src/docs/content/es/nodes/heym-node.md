# Heym

El nodo **Heym** lee workflows, historial de ejecución y [tableros kanban](../tabs/board-tab.md), y envía mensajes a [Heym Chat](../tabs/chat-tab.md). Úselo para crear inventarios de instancias, resúmenes de ejecución o informes sobre las tarjetas de un board, o para entregar una tarea al asistente de Heym desde un workflow.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 1 |
| Salidas | 1, o 2 (OUT y QUESTION) con Send Chat Message mientras espera la respuesta y guarda el historial de chat |
| Operaciones | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Credencial | Ninguna requerida |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `heymOperation` | Select | Qué lectura realizar |
| `heymWorkflowId` | UUID | Workflow de destino. Obligatorio para `getWorkflow` y `getExecutionHistory`. Establézcalo en `all` en `getExecutionHistory` para leer todos los workflows a los que puede acceder. Admite expresiones. |
| `heymLimit` | String | Número máximo de filas a devolver. **Déjelo vacío o introduzca `0` para devolver todo** — ese es el valor predeterminado. Admite expresiones. |
| `heymStatus` | String | Filtro de estado opcional para `getExecutionHistory`. Admite expresiones. |
| `heymSinceDays` | String | Retrospectiva opcional en días para `getExecutionHistory`. Admite expresiones. |
| `heymBoardId` | UUID | **Board ID** para `getBoard`. Use el UUID del board desde la URL de la pestaña Board. |
| `heymBoardColumnId` | UUID | **Column ID** para `getBoardColumn`. Use un UUID de columna de `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** para `getBoardCardId`. Use un UUID de tarjeta de `getBoardColumn` o el último segmento de la URL de la tarjeta. |
| `heymChatMessage` | String | **Message** para `sendChatMessage`. Obligatorio, hasta 20.000 caracteres. Admite expresiones. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Desactivado de forma predeterminada. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Desactivado de forma predeterminada. No se puede activar junto con **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** que se va a continuar. Se muestra cuando **Continue a conversation** está activado. Admite expresiones. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Desactivado de forma predeterminada. |

El selector de workflows es un menú desplegable con búsqueda que lista todos los workflows a los que puede acceder. En Get Execution History, su primer elemento es **All workflows**.

Utilice el selector con búsqueda para elegir un board accesible por nombre. Para una columna o una tarjeta, seleccione primero su board y, después, elija la columna por su nombre o la tarjeta por su título. La selección rellena el campo de ID correspondiente. También puede escribir un UUID o una expresión directamente en ese campo. Cuando Heym está conectado como herramienta Agent, use el icono Agent junto al ID para permitir que el agente lo proporcione en tiempo de ejecución.

## Ámbito de acceso

Los resultados están limitados a **el usuario al que pertenece la ejecución**, el mismo usuario para el que se resuelven sus credenciales y variables globales:

- **Alguien ejecuta el workflow.** Una ejecución iniciada desde el lienzo, la API, un token de ejecución, Chat o MCP lee con el alcance de la persona que la inició. Un colaborador que ejecuta un workflow compartido ve los workflows que él mismo puede abrir, no los del propietario.
- **Nadie lo ejecuta.** Las ejecuciones por Cron, portal, evento de plataforma, webhook anónimo y otras ejecuciones activadas pertenecen al **propietario del workflow**, por lo que el nodo lee con el alcance del propietario.

Para ese usuario, el conjunto visible es:

- los workflows que posee,
- los workflows compartidos directamente con él,
- los workflows compartidos con un equipo al que pertenece,
- cada workflow de la instancia cuando es [administrador de la instancia](../tabs/workflows-tab.md#instance-administration).

Por tanto, el mismo workflow puede devolver resultados distintos según quién lo ejecute. Un informe programado basado en este nodo devuelve la vista del propietario en cada ejecución Cron, mientras que un compañero que lo prueba desde el editor ve la suya.

> **El acceso de escritura alcanza a las ejecuciones activadas.** Cualquiera con **Write** sobre un workflow puede poner un Cron u otro trigger delante de un nodo Heym. Esa ejecución pertenece al propietario, por lo que lee con el alcance del propietario, y su salida queda en el historial de ejecución del workflow, que los colaboradores pueden abrir. Conceda **Read** a las personas que no deberían llegar a lo que usted puede ver; consulte [Compartir workflows](../reference/workflow-organization.md#sharing-workflows). Para mantener los datos de ejecución de un workflow fuera de todos los nodos Heym, active [Cifrar el historial de ejecución](../reference/run-history-encryption.md): las ejecuciones cifradas se cuentan pero nunca se listan. Guarde los secretos en credenciales en lugar de pegarlos en campos del nodo, porque **Get Workflow** devuelve la configuración del nodo tal como se guardó.

Un workflow al que no puede acceder y un workflow que no existe producen el mismo mensaje de error, por lo que el nodo no puede utilizarse para sondear ids de workflows.

Las operaciones de board usan los permisos del board. El usuario de la ejecución puede leer los boards que posee o que se comparten con él directamente o mediante un equipo. Las columnas y las tarjetas heredan el acceso de su board principal.

**Send Chat Message** sigue la misma regla: el mensaje va al Chat de la persona que ejecutó el workflow y al Chat del propietario del workflow en una ejecución Cron, de portal, de evento u otra ejecución activada. Un colaborador que ejecuta un workflow compartido escribe en su propio Chat con su propio modelo predeterminado, nunca en el del propietario. Dado que un colaborador con **Write** puede poner un trigger delante del nodo, puede hacer actuar al Chat del propietario, incluida la creación de workflows, de la misma manera que las ejecuciones activadas usan las credenciales del propietario. Comparta en **Read** con quienes no corresponda.

## Operaciones

### List Workflows

Devuelve todos los workflows a los que puede acceder el usuario de la ejecución, ordenados por fecha de actualización más reciente primero.

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.workflows` | Array de resúmenes de workflows |
| `$nodeLabel.workflows[0].id` | UUID del workflow |
| `$nodeLabel.workflows[0].name` | Nombre del workflow |
| `$nodeLabel.workflows[0].description` | Descripción, o `null` |
| `$nodeLabel.workflows[0].active` | Si el workflow está activo |
| `$nodeLabel.workflows[0].folder_id` | UUID de la carpeta, o `null` |
| `$nodeLabel.workflows[0].updated_at` | Marca de tiempo ISO del último guardado |
| `$nodeLabel.workflows[0].node_count` | Cuántos nodos contiene el workflow |
| `$nodeLabel.total` | Recuento total accesible **antes** de aplicar el límite |

`total` es deliberadamente el recuento sin límite, de modo que `$inventory.total` sigue informando del tamaño real aunque limite las filas devueltas. Si deja **Limit** vacío, o lo establece en `0`, se devuelven todos los workflows — que es el valor predeterminado.

### Get Workflow

Devuelve la identidad y la forma de un workflow.

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identidad del workflow |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadatos del workflow |
| `$nodeLabel.node_count` | Número de nodos |
| `$nodeLabel.nodes` | Array de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array de `{ id, source, target, sourceHandle, targetHandle }` |

`data` es la **configuración completa del nodo** — cada campo tal como se guardó. Eso es lo que hace posible la auditoría: no se puede escanear un workflow en busca de una clave de API que alguien haya pegado en un campo si el nodo se niega a mostrar el campo.

Esto no otorga ningún alcance que el usuario de la ejecución no tuviera ya. El nodo está limitado a los workflows que ese usuario puede abrir de todos modos en el editor (el propietario, en una ejecución activada), y los secretos de credenciales almacenados siguen sin estar aquí: los datos del nodo contienen únicamente **ids** de credenciales, mientras que los secretos en sí residen cifrados en la tabla de credenciales.

### Escaneo de secretos codificados de forma fija

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Proporcione al agent `$detail.nodes` y pídale que señale cualquier valor de `data` que parezca una clave o un token activo. Los campos que conviene vigilar son los de texto libre — `curl` en los nodos HTTP, `userMessage` y `systemInstruction` en los nodos LLM y Agent, y los cuerpos de las herramientas Python — porque un id de credencial es un UUID inofensivo, pero un `sk-…` pegado no lo es.

### Get Execution History

Devuelve las entradas del historial de ejecuciones de un workflow, o de todos los workflows a los que puede acceder cuando elige **All workflows**, las más recientes primero.

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.executions` | Array de entradas del historial |
| `$nodeLabel.executions[0].id` | UUID de la ejecución |
| `$nodeLabel.executions[0].status` | `success`, `error`, etc. |
| `$nodeLabel.executions[0].started_at` | Marca de tiempo ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Duración en tiempo real |
| `$nodeLabel.executions[0].trigger_source` | Qué inició la ejecución, por ejemplo `cron` o `heym_event` |
| `$nodeLabel.executions[0].recovered` | Indica si la ejecución se recuperó tras un fallo |
| `$nodeLabel.executions[0].inputs` | Lo que recibió la ejecución: el payload del trigger o la entrada del invocador |
| `$nodeLabel.executions[0].outputs` | La salida del workflow para esa ejecución |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | El workflow al que pertenece el historial, o `null` con **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Con **All workflows**, el workflow al que pertenece cada ejecución |
| `$nodeLabel.total` | Total de ejecuciones coincidentes **antes** del límite |
| `$nodeLabel.by_status` | Recuentos indexados por estado, por ejemplo `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Inicio de la ventana, o `null` para el historial completo |
| `$nodeLabel.encrypted_skipped` | Ejecuciones excluidas de `executions` porque su workflow [cifra su historial de ejecución](../reference/run-history-encryption.md) |

Las entradas incluyen tanto `inputs` como `outputs` —lo que recibió la ejecución y lo que respondió—, pero nunca `node_results`: la traza por nodo es la columna más grande de la tabla y eclipsaría todo lo demás. Obtenga una única ejecución a través de la API cuando necesite la traza completa.

`total` y `by_status` siempre describen el historial coincidente **completo**, incluso cuando **Limit** limita las entradas devueltas, de modo que puede obtener las cinco ejecuciones más recientes y aun así informar un recuento de fallos preciso.

Deje **Since (days)** vacío para abarcar todo, **Status filter** vacío para incluir todos los estados, y **Limit** vacío o `0` para devolver todas las entradas.

**All workflows** cubre el mismo conjunto que [List Workflows](#list-workflows), y `total` y `by_status` cuentan entonces las ejecuciones de todo ese conjunto. Responde preguntas de toda la instancia en un solo nodo, como cuántas ejecuciones fallaron en el último día, sin recorrer primero la lista de workflows.

### Lectura de board

| Operación | Resultado |
|-----------|--------|
| **Get Board** (`getBoard`) | El `id`, `name`, `description`, `auto_advance` y `columns` del board en el orden del board. Cada columna tiene `id`, `board_id`, `name`, `position` y `color`. |
| **Get Board Column** (`getBoardColumn`) | Los campos de la columna, `ai_instructions` y `cards` en el orden de la columna. Cada tarjeta tiene `id`, `board_id`, `column_id`, `title`, `position`, `run_status` y `path`. Una columna vacía devuelve `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Los campos de la tarjeta más `content`, `card_metadata`, `created_at` y `updated_at`. El objeto `fields` contiene `assignee_user_id`, `priority`, `due_date` y `labels`. |

Por ejemplo, establezca **Board ID** en `$input.board_id` en un nodo con la etiqueta `board`. En el siguiente nodo Heym, con la etiqueta `column`, establezca **Column ID** en `$board.columns[0].id`. Si la columna tiene tarjetas, pase `$column.cards[0].id` a **Get Board Card by ID**. Utilice el `path` devuelto con su dirección de Heym para enlazar directamente a la tarjeta.

Utilice `$board.columns[0].name` para el nombre de la columna y `$column.cards[0].title` para el nombre para mostrar de la tarjeta.

### Send Chat Message

Envía un mensaje a [Heym Chat](../tabs/chat-tab.md), el mismo asistente que la pestaña Chat, MCP `heym_chat` y A2A. Puede responder, usar sus herramientas, ejecutar workflows y construir: guardar, probar y finalizar workflows, y crear skills. El turno utiliza el **Chat default model** del usuario al que pertenece la ejecución, por lo que el nodo no tiene campo de modelo ni de credencial. Seleccione ese modelo en la pestaña Chat; sin él, el nodo falla y lo indica.

| Interruptor | Desactivado (predeterminado) | Activado |
|--------|---------------|----|
| **Don't save chat history** | El turno se guarda como una conversación en la pestaña Chat, mostrada con un icono de workflow | El turno se ejecuta en una conversación temporal que nunca se lista y se elimina cuando termina el turno |
| **Continue a conversation** | Se inicia una nueva conversación | El mensaje se escribe en la conversación indicada en **Conversation ID** |
| **Don't wait for the reply** | El nodo espera la respuesta | El nodo vuelve en cuanto se acepta el mensaje; el turno termina en segundo plano |

**Don't save chat history** y **Continue a conversation** no pueden estar activados a la vez: una conversación que se continúa se guarda.

Con **Continue a conversation**, una conversación eliminada, inexistente o que pertenece a otra persona hace que el nodo falle con `Conversation not found or not accessible`. El nodo nunca inicia una nueva conversación en su lugar. Una conversación que aún se está ejecutando también hace fallar al nodo. Con **Don't wait for the reply**, estas comprobaciones siguen ocurriendo antes de que el nodo vuelva.

**Salidas.** Mientras el nodo espera la respuesta y guarda el historial de chat, tiene dos salidas:

| El turno termina con | Salida | `status` |
|--------------------|--------|----------|
| Una respuesta | OUT | `completed` |
| Detención en la pestaña Chat mientras el nodo espera | OUT | `canceled` |
| Una pregunta de aclaración | QUESTION | `input_required` |
| Un formulario de credenciales que rellenar | QUESTION | `auth_required` |

La salida QUESTION no pausa la ejecución. Conéctela a un nodo que pregunte a una persona, por ejemplo Slack o correo electrónico, y responda en una ejecución posterior con **Continue a conversation** y el mismo `conversation_id`.

Con **Don't wait for the reply**, la respuesta nunca llega al nodo, y con **Don't save chat history**, la conversación se elimina, de modo que una pregunta no podría responderse más adelante. En ambos casos el nodo solo tiene OUT: se activa con `status: "started"` sin esperar, y con todos los valores de `status`, `input_required` incluido, sin historial. Activar cualquiera de los dos interruptores elimina las aristas que salían de QUESTION.

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.conversation_id` | La conversación a la que fue el mensaje, o `null` sin historial |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` o `started` |
| `$nodeLabel.reply` | La respuesta del asistente |
| `$nodeLabel.questions` | En QUESTION, las preguntas de aclaración formuladas, cada una con `id`, `text` (la pregunta en sí) y `type`, más `options` cuando ofrece opciones; `[]` en caso contrario |
| `$nodeLabel.tool_names` | Las herramientas que utilizó el turno |
| `$nodeLabel.verified` | `true` cuando el turno guardó un workflow cuya última ejecución de prueba se superó |
| `$nodeLabel.workflow_links` | `{ name, url }` para cada workflow que guardó el turno |
| `$nodeLabel.eval_suite_links` | `{ name, url }` para cada suite de evaluación que guardó el turno |
| `$nodeLabel.credential_form_urls` | Formularios de credenciales que abrir en Heym, en `auth_required` |

Sin espera, la salida es solo `conversation_id` y `status: "started"`.

**Detención y tiempos de espera.** Detener la ejecución, o alcanzar el tiempo de espera del workflow, mientras el nodo espera también detiene el turno de chat. Un turno iniciado con **Don't wait for the reply** sigue ejecutándose después de que termine el workflow. Con el historial de chat guardado, deténgalo desde la pestaña Chat, donde aparece su conversación. Con **Don't save chat history** también activado, la conversación nunca se lista, por lo que el turno se ejecuta hasta el final.

**Bucles.** Un turno de chat puede ejecutar un workflow que vuelva a enviar un mensaje de chat. Cada salto de este tipo, y cada llamada a un sub-workflow, cuenta para un límite de 5; el siguiente mensaje falla con `Max Heym Chat call depth exceeded`.

**Clústeres.** Un workflow con esta operación se ejecuta en la instancia principal.

## Workflow de ejemplo

**Resumen diario de instancias**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` etiquetado como `inventory`
- **Loop** sobre `$inventory.workflows`
- **Heym** `getExecutionHistory` con `heymWorkflowId` establecido en el `id` del elemento del loop, `heymSinceDays` de `1` y `heymLimit` de `5`
- **LLM** convierte las ejecuciones recopiladas y los recuentos de estado en un resumen legible

## Notas

- No se necesita ninguna credencial; el nodo lee la misma base de datos sobre la que se ejecuta Heym. Send Chat Message utiliza el **Chat default model** del usuario de la ejecución.
- **Limit** es el mismo campo para ambas operaciones de listado, y significa lo mismo en ambas: vacío o `0` devuelve todo.
- El nodo acepta una entrada normal y puede adjuntarse a un Nodo Agent como herramienta, de modo que un agente puede responder preguntas sobre su instancia de Heym, o auditarla.
- Los payloads de `getWorkflow` crecen con el workflow: los prompts largos y los cuerpos de las herramientas de Python viajan dentro de `data`.
- Combínelo con [Heym Trigger](./heym-trigger-node.md) para reaccionar a los cambios del workflow a medida que ocurren, en lugar de sondear según una programación.

## Relacionado

- [Heym Trigger](./heym-trigger-node.md) – Iniciar un workflow a partir de eventos de la plataforma
- [Execute](./execute-node.md) – Ejecutar otro workflow en lugar de describirlo
- [Loop](./loop-node.md) – Iterar sobre la lista de workflows devuelta
