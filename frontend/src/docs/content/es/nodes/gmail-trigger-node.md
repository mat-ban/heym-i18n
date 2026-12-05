# Gmail Trigger

El nodo **Gmail Trigger** vigila un buzón de Gmail o Google Workspace a través de la API de Gmail e inicia un workflow una vez por cada correo nuevo. Hace todo lo que hace el [IMAP Trigger](./imap-trigger-node.md), con la misma salida `email`, y añade lo que solo tiene Gmail: las pestañas de la bandeja de entrada (Primary, Promotions y las demás), etiquetas, alias y una acción que Heym realiza sobre el correo después de que se inicie su ejecución, como marcarlo como leído.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 0 |
| Salidas | 1 |
| Salida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Con qué frecuencia Heym comprueba el buzón. Mínimo y valor predeterminado `1` |
| `gmailMailbox` | String | Qué correo inicia una ejecución. Consulte [Buzones](#mailboxes). Predeterminado `inbox` |
| `gmailLabelId` | String | Id de la etiqueta de Gmail cuando `gmailMailbox` es `label`. `gmailLabelName` conserva su nombre visible |
| `gmailAliases` | String[] | Solo el correo enviado o entregado a una de estas direcciones inicia una ejecución. Vacío significa cualquier dirección |
| `gmailAfterAction` | String | Qué hace Heym con el correo una vez iniciada su ejecución. Consulte [Después de iniciar la ejecución](#after-the-run-starts). Predeterminado `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada archivo adjunto en el Heym Drive del propietario del workflow durante la ejecución. Desactivado por defecto |

Estos campos contienen valores simples, no expresiones: el poller los lee antes de que exista ninguna ejecución.

## Guía de configuración

### 1. Cree una credencial `gmail`

1. En [Google Cloud Console](https://console.cloud.google.com), habilite la **API de Gmail**.
2. Configure la pantalla de consentimiento de OAuth y cree un cliente OAuth de tipo **Aplicación web**. Añada su cuenta de Google como usuario de prueba si la aplicación está en modo de prueba.
3. Registre `https://your-heym-domain/api/credentials/gmail/oauth/callback` como URI de redirección autorizada. Para desarrollo local, use el origen de Heym de su navegador con la misma ruta.
4. Abra **Dashboard → Credentials → New → Gmail (OAuth2)**, introduzca un nombre, Client ID y Client Secret, haga clic en **Connect** e inicie sesión con la cuenta de Gmail que desea vigilar.
5. Permita que Heym lea, envíe y organice su correo (`gmail.modify`). La credencial muestra entonces la dirección conectada.

Los tokens se cifran en el almacenamiento y se renuevan automáticamente. `gmail.modify` permite a Heym leer correo, cambiar etiquetas y mover correo a la papelera, y permite que [Gmail Send](./gmail-send-node.md) envíe desde la cuenta. No puede eliminar correo de forma permanente.

### 2. Añada el nodo a su workflow

1. Arrastre **Gmail Trigger** al canvas y seleccione su credencial `gmail`.
2. Elija un **Mailbox**. Para **A label…**, elija una de las etiquetas de la cuenta de la lista.
3. De forma opcional, enumere direcciones en **Only email sent to**. Las direcciones de la propia cuenta (la principal y sus alias **Send mail as**) aparecen como chips en los que puede hacer clic.
4. Elija qué ocurre **After the run starts** y active **Download attachments to Drive** cuando un nodo posterior necesite los archivos.

## Buzones

| `gmailMailbox` | Inicia una ejecución para |
|----------------|------------------|
| `inbox` | Todo correo de la bandeja de entrada, sea cual sea su pestaña |
| `primary` | Correo de la bandeja de entrada en la pestaña **Primary**, es decir, que no está en Social, Promotions, Updates ni Forums |
| `social`, `promotions`, `updates`, `forums` | Correo de la bandeja de entrada en esa pestaña |
| `important` | Correo que Gmail marca como importante |
| `starred` | Correo que usted marca con una estrella |
| `sent` | Correo que envía la cuenta |
| `all` | Todo el correo recibido, incluido el archivado (por ejemplo, correo que un filtro de Gmail omite de la bandeja de entrada). El correo enviado por la propia cuenta queda excluido |
| `label` | Correo con la etiqueta elegida |

Una ejecución se inicia cuando un correo llega al buzón, y también cuando se mueve o se etiqueta en él más tarde: marcar un correo con una estrella inicia una ejecución `starred`, y un filtro de Gmail que aplica una etiqueta inicia una ejecución `label`. Un correo que sale del buzón y vuelve inicia una nueva ejecución, como un mensaje que se devuelve a una carpeta IMAP. Los borradores, el Spam y la papelera nunca inician ejecuciones.

## Alias

Con direcciones en **Only email sent to** (`gmailAliases`), un correo inicia una ejecución solo cuando una de ellas figura entre sus direcciones `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La coincidencia ignora las mayúsculas y, para las direcciones de `gmail.com`, ignora los puntos que Gmail ignora, de modo que `jane.doe@gmail.com` coincide con `janedoe@gmail.com`.

Úselo para:

- un alias **Send mail as** o un alias de Google Workspace, como `sales@example.com`;
- una dirección plus como `me+invoices@gmail.com`. Una dirección plus solo coincide consigo misma: `me@gmail.com` no coincide con el correo enviado a `me+invoices@gmail.com`, y viceversa.

## Después de iniciar la ejecución

| `gmailAfterAction` | Efecto en Gmail |
|--------------------|-----------------|
| `none` | Nada. El correo queda como está (predeterminado) |
| `markRead` | Marca el correo como leído |
| `archive` | Lo quita de la bandeja de entrada |
| `markReadAndArchive` | Ambas cosas |
| `trash` | Lo mueve a la papelera, donde Gmail lo conserva 30 días |

Heym aplica la acción una vez iniciada la ejecución del correo, sea cual sea el resultado de la ejecución, también cuando la ejecución espera una revisión humana o se ejecuta en otra [instancia](../reference/cluster.md). Si la ejecución no pudo iniciarse en absoluto, el correo se deja como está. Una acción que Gmail rechaza se registra y el siguiente correo se ejecuta igualmente. Heym nunca elimina correo de forma permanente.

Un Trigger cuya acción saca el correo del buzón (archivar, papelera) puede hacer que otro Gmail Trigger sobre el mismo buzón no lo vea si este consulta más tarde. Dé a esos workflows el mismo Trigger, o use `markRead` en su lugar.

## Semántica del Trigger

- La primera consulta registra el estado del buzón y **no** reproduce correo anterior.
- Cada correo nuevo inicia una ejecución separada con `trigger_source = "gmail"`, como máximo una vez, también en instalaciones multi-worker y multi-instancia.
- Una consulta procesa como máximo 50 correos; el resto se procesa en la consulta siguiente.
- Cuando la credencial se vuelve a conectar a otra cuenta de Google, o Gmail ya no conserva el historial del buzón desde la última consulta (tras aproximadamente una semana desactivado), el Trigger vuelve a registrar el estado del buzón sin iniciar ejecuciones.
- Desactivar y volver a activar el Trigger parte del buzón tal como está en ese momento.

## Campos de salida

El payload `email` tiene los mismos campos que el [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sin el `uid` de IMAP, más:

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.email.id` | Id del mensaje de Gmail |
| `$nodeLabel.email.threadId` | Id de la conversación de Gmail |
| `$nodeLabel.email.labelIds` | Las etiquetas de Gmail del mensaje, por ejemplo `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Vista previa corta del cuerpo proporcionada por Gmail |
| `$nodeLabel.attachments` | Un elemento por archivo adjunto, en el orden del correo |
| `$nodeLabel.file_ids` | IDs de archivos de Drive de los archivos adjuntos guardados; `[]` cuando la opción está desactivada |
| `$nodeLabel.triggered_at` | Marca de tiempo ISO de la ejecución del workflow |

## Archivos adjuntos en Heym Drive

**Download attachments to Drive** funciona como en el [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): los mismos campos de elemento `attachments` y valores `skipped_reason`, como máximo 10 archivos adjuntos por correo, cada uno dentro del límite de tamaño de archivo de Drive. Heym vuelve a obtener el correo por su id de Gmail durante la ejecución, de modo que un correo movido a la papelera por la acción posterior a la ejecución todavía se puede leer. Estas ejecuciones permanecen en la [instancia main](../reference/cluster.md), donde viven los archivos de Drive.

## Workflows de ejemplo

**Bandeja de entrada Primary → resumir → marcar como leído**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etiqueta `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** mensaje de usuario: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etiqueta Invoice → leer los PDF → archivar**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etiqueta `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** mensaje de usuario: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Notas

- Utilice el [IMAP Trigger](./imap-trigger-node.md) para proveedores de correo distintos de Gmail.
- El contenido de los archivos adjuntos nunca entra en la entrada del workflow ni en el historial de ejecución; solo lo hacen los metadatos.
- Un workflow que vigila `sent` y además envía correo a través de la misma cuenta se inicia a sí mismo de nuevo. Filtre primero por el destinatario o el asunto.

## Relacionado

- [Triggers](../reference/triggers.md): cada punto de entrada de workflow
- [Integraciones de terceros](../reference/integrations.md#gmail-oauth2): configuración de la credencial de Gmail
- [Uso compartido de credenciales](../reference/credentials-sharing.md#gmail-mailbox-access): qué permite compartir una credencial de Gmail
- [Gmail Send](./gmail-send-node.md): responder desde la misma cuenta de Gmail
- [Send Email](./send-email-node.md): responder o reenviar correo entrante por SMTP
