# Cifrado del historial de ejecuciones

El cifrado del historial de ejecuciones mantiene cifradas en reposo las entradas, las salidas y los resultados de los nodos de las ejecuciones de un workflow. Nadie las ve por defecto, incluidos el propietario del workflow y los administradores de la instancia. Cuando alguien necesita una ejecución, la desbloquea en el [Historial de ejecuciones](./execution-history.md), el servidor la descifra para esa única solicitud y el desbloqueo se escribe en el [registro de auditoría](./audit.md).

## Cuándo usarlo

Úselo para workflows de producción cuyas ejecuciones llevan datos que las personas no deberían revisar: datos personales de formularios, chats y bandejas de entrada, pasos de RR. HH. y nóminas, registros de pacientes o clientes, datos de pago. El workflow sigue ejecutándose y conserva su historial; solo el contenido está sellado, y abrirlo es una decisión registrada en lugar de un clic que cualquiera puede hacer.

El informe de [Análisis de Workflow](./workflow-analysis.md) sugiere activarlo cuando un workflow parece procesar datos personales o se comparte con otras personas.

## Activarlo

Abra el workflow, deseleccione todos los nodos y active **Encrypt run history** en el panel **Properties** del nivel del workflow. Solo el propietario del workflow puede cambiarlo; los colaboradores ven su estado. Cada cambio se audita como `workflow.run_history_encryption` con `enabled=true` o `enabled=false`.

La opción se aplica desde ese momento:

- Las ejecuciones escritas mientras está activado se cifran, sea cual sea su origen: webhooks, triggers, cron, MCP, el Portal, los boards, los widgets del dashboard y las ejecuciones de prueba del editor en el canvas.
- Las ejecuciones de sub-workflows iniciadas por una ejecución cifrada también se cifran.
- Desactivarlo no descifra nada. Las ejecuciones registradas mientras estaba activado siguen cifradas.

## Qué se almacena

| Parte de la ejecución | Se almacena como |
|-----------------|-----------|
| Entradas, salidas | Cifradas |
| Salidas de nodos, errores, llamadas a herramientas, detalles de revisión | Cifrados |
| Qué nodos se ejecutaron, su estado y su duración | En claro, para que las líneas de tiempo, el análisis y las alertas sigan funcionando |
| Estado, hora de inicio, duración, trigger, instancia | En claro, como en toda ejecución |

Mientras una ejecución sigue en curso, la fila del registro desde la que la leen otras instancias mantiene sus entradas y resultados de nodos sellados de la misma forma.

Una ejecución que espera en una [cola de concurrencia](./webhooks.md#concurrency-limit-and-queued-runs) o pasa por el [reparto de carga](./cluster.md) también deja una fila en la cola. Sus entradas y la parte de salida de su resultado se sellan con la misma clave, y la instancia que la ejecuta las descifra en memoria.

La opción cubre el historial de ejecuciones. Las llamadas a LLM y a Agent también se registran como [Traces](../tabs/traces-tab.md), que se conservan por separado del historial de ejecuciones.

El cifrado es AES-256-GCM. Cada ejecución se sella con una clave que pertenece al propietario del workflow y se deriva de un secreto aleatorio guardado para ese usuario. El secreto se envuelve con la `ENCRYPTION_KEY` del servidor, ninguna API lo devuelve y se vuelve a cifrar con la [rotación de claves](./security.md#rotating-the-key) como las credenciales. Cada texto cifrado está vinculado a su propia ejecución, por lo que no puede copiarse a otra.

## Desbloquear una ejecución

Las ejecuciones cifradas muestran un icono de candado en ambos diálogos del historial. Al seleccionar una se muestra **Encrypted run** en lugar de sus datos.

1. Haga clic en **Unlock**.
2. Confirme en el diálogo. Le indica que su cuenta, el workflow, la ejecución y la hora se escribirán en el registro de auditoría.
3. La ejecución se abre con sus entradas, salidas y resultados de nodos durante el resto de la sesión.

Los diálogos del historial nunca reciben los datos de una ejecución cifrada hasta que se desbloquea, por lo que no viajan por la red de antemano. Desbloquear requiere al menos acceso de lectura al workflow y se audita como `workflow.history_unlock` para propietarios, colaboradores y administradores por igual, con los campos `permission` y `owned`. Un desbloqueo rechazado se audita con `outcome=denied`.

Una ejecución bloqueada no puede llevarse al canvas, ni con **Bring to Canvas** ni haciendo doble clic en ella, hasta que se desbloquee. Un enlace de ejecución a una ejecución bloqueada pregunta primero **Open this encrypted run?**, y confirmarlo es el mismo desbloqueo auditado.

La búsqueda del historial se ejecuta en el servidor, que solo relaciona una ejecución cifrada por su workflow, su estado y su trigger. Las ejecuciones que ha desbloqueado en esta sesión también se relacionan por su contenido, en su navegador, en ambos diálogos del historial.

## Observar una ejecución en curso

Cuando el canvas se conecta a una ejecución de ese tipo de workflow que sigue en curso o espera una [revisión](./human-in-the-loop.md), mediante **Open live**, un enlace de ejecución o al seguir a alguien, primero pregunta **Watch this encrypted run?** (u **Open this encrypted run?** si está en pausa). Una ejecución que usted inició en el editor y se pausa para revisión también lo pregunta antes de que el canvas siga siguiéndola. No se transmite nada hasta que confirma. La confirmación se audita como `workflow.live_run_unlock`, y la ejecución se transmite entonces con sus entradas y resultados de nodos, incluido su resultado final. Quien inició una ejecución en el editor la observa directamente.

[Heym Work](./heym-work.md) muestra las ejecuciones cifradas de la misma forma en Activity y en el Quick Drawer, y las desbloquea mediante el mismo paso auditado.

## Qué omite las ejecuciones cifradas

Todo lo demás que lee el contenido de las ejecuciones deja fuera las ejecuciones cifradas e indica cuántas ha omitido:

| Lector | Comportamiento |
|--------|----------|
| Chat `get_workflow_run_history` (también `heym_chat` sobre MCP) | Lista las ejecuciones sin las cifradas, añade `encrypted_runs_skipped`; rechaza el detalle de una ejecución cifrada |
| Chat `get_recent_executions` | Deja fuera las ejecuciones cifradas, añade `encrypted_runs_skipped` |
| [Nodo Heym](../nodes/heym-node.md) **Get Execution History** | Deja fuera las ejecuciones cifradas de `executions`, añade `encrypted_skipped` |
| URL del estado de la ejecución y MCP `heym_execution_status` | Devuelven las salidas solo al llamador que inició la ejecución, con el `status_token` (MCP: `run_token`) que devolvió su respuesta en cola; todos los demás reciben el estado con `encrypted: true` y sin salidas |
| Entradas de muestra de [Evals](../tabs/evals-tab.md) | Usa la ejecución más reciente que no esté cifrada |
| Búsqueda del historial | Relaciona el nombre del workflow, el estado y el trigger de las ejecuciones cifradas, nunca su contenido |

Los recuentos y las duraciones siguen incluyendo las ejecuciones cifradas, por lo que [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) y los desgloses de estado no cambian. El trabajo que continúa una ejecución en pausa, como reanudar un [Human-in-the-Loop](./human-in-the-loop.md) o una cadena de [Board](../tabs/board-tab.md), descifra en el servidor para continuar y nunca muestra los datos.

## Relacionado

- [Historial de ejecuciones](./execution-history.md)
- [Registro de auditoría](./audit.md)
- [Seguridad](./security.md)
- [Análisis de Workflow](./workflow-analysis.md)
