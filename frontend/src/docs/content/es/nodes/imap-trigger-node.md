# IMAP Trigger

El nodo **IMAP Trigger** consulta periódicamente un buzón de correo electrónico a un intervalo fijo e inicia un workflow una vez por cada mensaje nuevo detectado. Es un nodo trigger de entrada cero diseñado para la automatización de correo electrónico entrante, como la clasificación de soporte, la supervisión de buzones compartidos y los buzones de aprobación.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 0 |
| Salidas | 1 |
| Salida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `imap` que contiene el servidor, el inicio de sesión, el buzón y la configuración de SSL |
| `pollIntervalMinutes` | Integer | Frecuencia con la que Heym comprueba el buzón en busca de correo nuevo |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada archivo adjunto en el Heym Drive del propietario del workflow durante la ejecución. Desactivado de forma predeterminada |

## Guía de configuración

### 1. Cree una credencial `imap`

1. Vaya a **Settings → Credentials → New Credential**
2. Seleccione el tipo **IMAP Email Inbox**
3. Introduzca:
   - **IMAP Host** (por ejemplo, `imap.gmail.com`)
   - **IMAP Port** (`993` para SSL/TLS en la mayoría de los proveedores)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** opcional (predeterminado: `INBOX`)
4. Deje **Use SSL / TLS** habilitado a menos que su servidor de correo requiera explícitamente IMAP sin SSL
5. Guarde la credencial

### 2. Añada el nodo a su workflow

1. Arrastre **IMAP Trigger** al canvas
2. Seleccione el nodo para abrir el panel de Propiedades
3. Elija su credencial `imap`
4. Establezca **Poll Interval (Minutes)** con un valor entero como `1`, `5` o `15`
5. Active **Download attachments to Drive** cuando un nodo posterior necesite los archivos adjuntos, no solo sus nombres

## Semántica del trigger

- La primera consulta establece una línea base del contenido actual del buzón y **no** reproduce correo anterior.
- Las consultas posteriores se activan una vez por cada mensaje cuyo UID de IMAP sea más reciente que el cursor guardado.
- Si el `UIDVALIDITY` del buzón cambia, Heym restablece el cursor y vuelve a establecer la línea base para evitar el procesamiento duplicado.
- Apuntar el trigger a un buzón diferente (credencial, host, nombre de usuario o carpeta) establece una nueva línea base, de modo que los mensajes existentes en ese buzón no se ejecuten.
- Cada correo nuevo inicia una ejecución de workflow independiente con `trigger_source = "imap"`.

## Campos de salida

Una vez que el nodo se activa, los nodos posteriores pueden acceder a:

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.email` | Payload completo del correo electrónico analizado |
| `$nodeLabel.email.subject` | Asunto decodificado |
| `$nodeLabel.email.from` | Encabezado `From` sin procesar |
| `$nodeLabel.email.fromAddresses` | Lista de remitentes analizada |
| `$nodeLabel.email.toAddresses` | Lista de destinatarios analizada |
| `$nodeLabel.email.ccAddresses` | Lista de CC analizada |
| `$nodeLabel.email.replyToAddresses` | Lista de reply-to analizada |
| `$nodeLabel.email.text` | Cuerpo en texto plano |
| `$nodeLabel.email.html` | Cuerpo en HTML |
| `$nodeLabel.email.attachments` | Array de metadatos de archivos adjuntos (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objeto de encabezados decodificado |
| `$nodeLabel.email.uid` | UID de IMAP para deduplicación o registro |
| `$nodeLabel.attachments` | Un elemento por archivo adjunto, en el orden del correo (ver abajo) |
| `$nodeLabel.file_ids` | IDs de archivo de Drive de los adjuntos guardados; `[]` cuando la opción está desactivada |
| `$nodeLabel.triggered_at` | Marca de tiempo ISO de la ejecución del workflow |

## Archivos adjuntos en Heym Drive

Con **Download attachments to Drive** activado, cada archivo adjunto se guarda en el [Drive](../tabs/drive-tab.md) del propietario del workflow, con el IMAP Trigger como origen. Cada elemento de `$nodeLabel.attachments` tiene:

| Campo | Descripción |
|-------|-------------|
| `id` | ID de archivo de Drive, o `null` cuando el archivo no se guardó |
| `filename` | Nombre del archivo adjunto |
| `content_type` | Tipo MIME, por ejemplo `application/pdf` |
| `size_bytes` | Tamaño en bytes |
| `download_url` | Enlace de descarga de Drive, o `null` cuando el archivo no se guardó |
| `skipped_reason` | `null` para un archivo guardado; de lo contrario, `too_large`, `too_many` o `unavailable` |

`$nodeLabel.file_ids` tiene la misma forma que los `file_ids` del nodo Slack. Colóquelo en un mensaje de usuario de un nodo [Agent](./agent-node.md) y el agente abrirá los archivos con análisis de archivos, o pásolo a un nodo [Converter](./converter-node.md) o [Drive](./drive-node.md).

Con la opción desactivada, `$nodeLabel.attachments` contiene los mismos metadatos que `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), de modo que las expresiones que leen `attachments` funcionan en ambos modos. `email.attachments` nunca cambia.

**Límites:**

- Un archivo adjunto mayor que el límite de tamaño de Drive se omite con `too_large`; los demás se guardan igualmente.
- Se guardan como máximo 10 archivos adjuntos por correo. El resto se lista con `too_many`.
- Heym recupera el correo de nuevo cuando empieza la ejecución. Si se eliminó o se movió, o la bandeja se reconstruyó (`UIDVALIDITY` cambió), no se guarda nada y cada elemento es `unavailable`. La ejecución continúa con el texto del correo.
- Un error de almacenamiento, como un disco lleno, hace fallar el paso y no deja archivos parciales.
- El correo permanece sin leer: Heym abre la bandeja en modo de solo lectura.
- Estas ejecuciones permanecen en la [instancia principal](../reference/cluster.md), donde viven los archivos de Drive.

## Workflow de ejemplo

**Correo de soporte entrante → resumir → enrutar**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Etiqueta de **IMAP Trigger**: `supportInbox`
- Mensaje de usuario de **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Bandeja de facturas → leer el PDF → registrarlo**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Etiqueta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** activado
- Mensaje de usuario **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** inserta una fila por factura

## Notas

- Muchos proveedores exigen una **contraseña de aplicación** para el acceso IMAP en lugar de la contraseña de su cuenta principal.
- El contenido de los archivos adjuntos nunca se incluye en la entrada del workflow ni en el historial de ejecución; solo los metadatos. Active **Download attachments to Drive** para trabajar con los archivos en sí.
- Las imágenes insertadas con un nombre de archivo, como un logotipo de firma, cuentan como archivos adjuntos.
- Use [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [DataTable](./datatable-node.md) en sentido descendente para enrutar o registrar correos nuevos.

## Relacionado

- [Triggers](../reference/triggers.md) – Descripción general de todos los puntos de entrada del workflow
- [Third-Party Integrations](../reference/integrations.md) – Configuración de la credencial IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Añadir y gestionar credenciales `imap`
- [Send Email](./send-email-node.md) – Responder o reenviar mensajes entrantes
