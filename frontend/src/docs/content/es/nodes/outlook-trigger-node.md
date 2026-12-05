# Outlook Trigger

El nodo **Outlook Trigger** vigila un buzón de Outlook.com o Microsoft 365 (profesional o educativo) a través de Microsoft Graph e inicia un workflow una vez por cada correo nuevo. Hace todo lo que hace el [IMAP Trigger](./imap-trigger-node.md), con la misma salida `email`, y añade lo que tiene Outlook: la bandeja de entrada Focused y Other, carpetas de correo, correo marcado, alias y una acción que Heym realiza sobre el correo después de que se inicie su ejecución, como marcarlo como leído.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 0 |
| Salidas | 1 |
| Salida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Con qué frecuencia Heym comprueba el buzón. Mínimo y valor predeterminado `1` |
| `outlookMailbox` | String | Qué correo inicia una ejecución. Consulte [Buzones](#mailboxes). Predeterminado `inbox` |
| `outlookFolderId` | String | Id de la carpeta de correo cuando `outlookMailbox` es `folder`. `outlookFolderName` conserva su ruta, por ejemplo `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Solo el correo marcado en el buzón inicia una ejecución. Consulte [Correo marcado](#flagged-email). Desactivado por defecto |
| `outlookAliases` | String[] | Solo el correo enviado o entregado a una de estas direcciones inicia una ejecución. Vacío significa cualquier dirección |
| `outlookAfterAction` | String | Qué hace Heym con el correo una vez iniciada su ejecución. Consulte [Después de iniciar la ejecución](#after-the-run-starts). Predeterminado `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Guarda cada archivo adjunto en el Heym Drive del propietario del workflow durante la ejecución. Desactivado por defecto |

Estos campos contienen valores simples, no expresiones: el poller los lee antes de que exista ninguna ejecución.

## Guía de configuración

### 1. Cree una credencial `outlook`

1. En el [centro de administración de Microsoft Entra](https://entra.microsoft.com), abra **App registrations → New registration**. En **Supported account types**, elija las cuentas que deben conectarse: cualquier organización más cuentas personales de Microsoft, o solo su organización.
2. Añada un URI de redirección **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Para desarrollo local, use el origen de Heym de su navegador con la misma ruta.
3. En **API permissions**, añada los permisos delegados de Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` y `offline_access`. Si su organización no permite que los usuarios den su consentimiento a aplicaciones, un administrador hace clic en **Grant admin consent**.
4. En **Certificates & secrets**, cree un secreto de cliente y copie su **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, introduzca un nombre, el **Application (client) ID**, el secreto de cliente y el **Tenant**, luego haga clic en **Connect** e inicie sesión con el buzón que desea vigilar.

| Tenant | Quién puede conectarse |
|--------|-----------------|
| `common` (predeterminado) | Cuentas de Microsoft profesionales, educativas y personales |
| `organizations` | Cualquier cuenta profesional o educativa |
| `consumers` | Solo cuentas de Outlook.com, Hotmail y Live |
| Un id o dominio de tenant, como `contoso.com` | Cuentas de esa única organización |

Los tokens se cifran en el almacenamiento y se renuevan automáticamente. `Mail.ReadWrite` permite a Heym leer correo, marcarlo como leído y moverlo entre carpetas, y `Mail.Send` permite que [Outlook Send](./outlook-send-node.md) envíe desde el buzón. Heym nunca elimina correo de forma permanente. La credencial muestra la dirección conectada una vez conectada.

### 2. Añada el nodo a su workflow

1. Arrastre **Outlook Trigger** al canvas y seleccione su credencial `outlook`.
2. Elija un **Mailbox**. Para **A folder…**, elija una de las carpetas de la cuenta de la lista; las carpetas anidadas muestran su ruta.
3. Active **Flagged email only** para iniciar ejecuciones solo con el correo que usted marca.
4. De forma opcional, enumere direcciones en **Only email sent to**. Las direcciones de la propia cuenta (la principal y sus alias) aparecen como chips en los que puede hacer clic.
5. Elija qué ocurre **After the run starts** y active **Download attachments to Drive** cuando un nodo posterior necesite los archivos.

### Exchange Server (local)

Para una organización que ejecuta su propio Exchange Server en lugar de Microsoft 365, elija **Sign in with → Exchange Server (on-premises)** en la credencial `outlook` e introduzca la dirección de correo y la contraseña de Windows; el nombre de usuario (en blanco inicia sesión con la dirección de correo) y el servidor son opcionales. Heym lee el buzón a través de Exchange Web Services; consulte [Inicio de sesión en Exchange Server](../reference/integrations.md#exchange-server-on-premises). Todos los buzones funcionan excepto **Focused** y **Other**, que Exchange Server no tiene. Si Exchange rechaza la contraseña, el Trigger deja de consultar hasta que se actualice la credencial.

## Buzones

| `outlookMailbox` | Inicia una ejecución para |
|------------------|------------------|
| `inbox` | Todo correo recibido en la bandeja de entrada |
| `focused` | Correo de la bandeja de entrada en **Focused** |
| `other` | Correo de la bandeja de entrada en **Other** |
| `important` | Correo marcado con importancia alta, en cualquier carpeta que reciba correo |
| `sent` | Correo que envía la cuenta (Sent Items) |
| `all` | Todo el correo recibido, incluidos los archivados y clasificados. Sent Items, Drafts, Deleted Items, Junk Email y Outbox quedan excluidos |
| `folder` | Correo de la carpeta elegida, por ejemplo una carpeta en la que una regla de Outlook clasifica el correo |

Una ejecución se inicia cuando un correo se recibe en el buzón. El correo que una regla de Outlook clasifica en una carpeta cuenta para esa carpeta. Mover a mano correo más antiguo a una carpeta no inicia una ejecución; use **Flagged email only** cuando quiera elegir usted mismo correo más antiguo.

## Correo marcado

Con **Flagged email only** (`outlookFlaggedOnly`) activado, solo el correo marcado en el buzón elegido inicia una ejecución:

- Marcar un correo inicia su ejecución en la siguiente consulta, por antiguo que sea el correo.
- Un correo que llega ya marcado (por ejemplo, por una regla) también inicia una ejecución.
- El correo que se marcó antes de activar el Trigger no inicia ejecuciones.
- Desmarcar un correo y volver a marcarlo inicia otra ejecución. Marcar una marca como completada cuenta como desmarcar.

Se combina con todos los buzones: **Inbox** más **Flagged email only** reacciona a las marcas en la bandeja de entrada, **All mail** a las marcas en cualquier lugar. El Trigger sigue hasta 1.000 correos marcados por buzón.

## Alias

Con direcciones en **Only email sent to** (`outlookAliases`), un correo inicia una ejecución solo cuando una de ellas figura entre sus direcciones `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La coincidencia ignora las mayúsculas.

Úselo para:

- un alias de Microsoft 365 (una dirección adicional del buzón), como `sales@contoso.com`;
- una dirección plus como `me+invoices@contoso.com`. Una dirección plus solo coincide consigo misma.

## Después de iniciar la ejecución

| `outlookAfterAction` | Efecto en Outlook |
|----------------------|-------------------|
| `none` | Nada. El correo queda como está (predeterminado) |
| `markRead` | Marca el correo como leído |
| `archive` | Lo mueve a la carpeta Archive |
| `markReadAndArchive` | Ambas cosas |
| `delete` | Lo mueve a Deleted Items, donde sigue siendo recuperable |

Heym aplica la acción una vez iniciada la ejecución del correo, sea cual sea el resultado de la ejecución, también cuando la ejecución espera una revisión humana o se ejecuta en otra [instancia](../reference/cluster.md). Si la ejecución no pudo iniciarse en absoluto, el correo se deja como está. Una acción que Outlook rechaza (por ejemplo, **Archive** en un buzón sin carpeta Archive) se registra y el siguiente correo se ejecuta igualmente. Heym nunca elimina correo de forma permanente.

## Semántica del Trigger

- La primera consulta registra el estado del buzón y **no** reproduce correo anterior.
- Cada correo nuevo inicia una ejecución separada con `trigger_source = "outlook"`, como máximo una vez, también en instalaciones multi-worker y multi-instancia.
- El correo que aparece en el buzón hasta 10 minutos después de recibirse también inicia su ejecución.
- Una consulta procesa como máximo 50 correos; el resto se procesa en la consulta siguiente.
- Cambiar la cuenta, el buzón, la carpeta o **Flagged email only** vuelve a registrar el estado del buzón sin iniciar ejecuciones.
- Desactivar y volver a activar el Trigger parte del buzón tal como está en ese momento.

## Campos de salida

El payload `email` tiene los mismos campos que el [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sin el `uid` de IMAP, más:

| Expresión | Descripción |
|------------|-------------|
| `$nodeLabel.email.id` | Id del mensaje de Outlook (sigue siendo el mismo cuando el correo se mueve entre carpetas) |
| `$nodeLabel.email.conversationId` | Id de la conversación de Outlook |
| `$nodeLabel.email.folderId` | Id de la carpeta en la que está el correo |
| `$nodeLabel.email.categories` | Las categorías de Outlook del correo, por ejemplo `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` o `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` u `other` |
| `$nodeLabel.email.flagged` | Si el correo está marcado |
| `$nodeLabel.email.isRead` | Si el correo se había leído cuando la consulta lo vio |
| `$nodeLabel.email.webLink` | Enlace que abre el correo en Outlook en la web |
| `$nodeLabel.email.snippet` | Vista previa corta del cuerpo proporcionada por Outlook |
| `$nodeLabel.attachments` | Un elemento por archivo adjunto, en el orden del correo |
| `$nodeLabel.file_ids` | IDs de archivos de Drive de los archivos adjuntos guardados; `[]` cuando la opción está desactivada |
| `$nodeLabel.triggered_at` | Marca de tiempo ISO de la ejecución del workflow |

## Archivos adjuntos en Heym Drive

**Download attachments to Drive** funciona como en el [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): los mismos campos de elemento `attachments` y valores `skipped_reason`, como máximo 10 archivos adjuntos por correo, cada uno dentro del límite de tamaño de archivo de Drive. Heym vuelve a obtener el correo por su id de Outlook durante la ejecución, de modo que un correo movido a Archive o Deleted Items por la acción posterior a la ejecución todavía se puede leer. Estas ejecuciones permanecen en la [instancia main](../reference/cluster.md), donde viven los archivos de Drive.

## Workflows de ejemplo

**Bandeja de entrada Focused → resumir → marcar como leído**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etiqueta `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** mensaje de usuario: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Marcar un correo → crear una tarea de seguimiento**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etiqueta `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** activado
- **Agent** mensaje de usuario: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Carpeta Invoice → leer los PDF → archivar**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etiqueta `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** mensaje de usuario: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Notas

- Utilice el [Gmail Trigger](./gmail-trigger-node.md) para Gmail y el [IMAP Trigger](./imap-trigger-node.md) para otros proveedores de correo. Microsoft 365 ya no acepta contraseñas por IMAP, así que prefiera este nodo para los buzones de Outlook.
- El Trigger lee el buzón del propio usuario conectado.
- El contenido de los archivos adjuntos nunca entra en la entrada del workflow ni en el historial de ejecución; solo lo hacen los metadatos.
- Un workflow que vigila `sent` y además envía correo a través de la misma cuenta se inicia a sí mismo de nuevo. Filtre primero por el destinatario o el asunto.

## Relacionado

- [Triggers](../reference/triggers.md): cada punto de entrada de workflow
- [Integraciones de terceros](../reference/integrations.md#outlook-mail-oauth2): configuración de la credencial de Outlook
- [Uso compartido de credenciales](../reference/credentials-sharing.md#outlook-mailbox-access): qué permite compartir una credencial de Outlook
- [Outlook Send](./outlook-send-node.md): responder desde el mismo buzón de Outlook
- [Send Email](./send-email-node.md): responder o reenviar correo entrante por SMTP
