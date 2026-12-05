# Outlook Send

El nodo **Outlook Send** envía un correo electrónico desde un buzón de Outlook.com o Microsoft 365 (profesional o educativo) a través de Microsoft Graph. Tiene todos los campos del nodo [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body y archivos adjuntos de Drive) y usa la misma credencial `outlook` que el [Outlook Trigger](./outlook-trigger-node.md). Microsoft está retirando el inicio de sesión con contraseña para SMTP, por lo que esta es la forma de enviar desde un buzón de Microsoft. El correo enviado aparece en los **Sent Items** del buzón.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 1 |
| Salidas | 1 |
| Salida | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Opcional. Otra dirección desde la que enviar: un alias de la cuenta o un buzón compartido desde el que pueda enviar. En blanco envía como la cuenta conectada |
| `to` | expression | Destinatario(s). Separados por comas para varios; un nombre entre comillas como `"Doe, John" <john@example.com>` cuenta como uno solo |
| `cc` | expression | Destinatario(s) en copia de carbón |
| `bcc` | expression | Destinatario(s) en copia de carbón oculta. Ocultos para los demás destinatarios |
| `subject` | expression | Asunto del correo electrónico |
| `emailBody` | expression | Cuerpo del correo electrónico. Un cuerpo con etiquetas HTML como `<p>`, `<div>`, `<table>` o `<br>` se envía como HTML, y cualquier otra cosa como texto |
| `attachments` | expression | IDs de archivos de [Drive](./drive-node.md) separados por comas que se van a adjuntar. Solo se pueden adjuntar archivos propiedad del propietario del workflow o compartidos con uno de sus equipos |

Un asunto o cuerpo en blanco permanece en blanco. Cada campo de texto acepta expresiones `$`, y cada uno puede dejarse a un [Agent](./agent-node.md) cuando el nodo se adjunta como herramienta.

## Guía de configuración

1. Cree una credencial `outlook` como se describe en la [configuración del Outlook Trigger](./outlook-trigger-node.md#setup-guide). El envío necesita el permiso delegado de Microsoft Graph `Mail.Send` junto con `Mail.ReadWrite`, `User.Read` y `offline_access`.
2. Arrastre **Outlook Send** al canvas y seleccione la credencial.
3. Deje **From** en blanco para enviar como la cuenta, o introduzca otra dirección. Las direcciones de la propia cuenta se muestran debajo del campo.
4. Complete **To**, **Subject** y **Body**, y opcionalmente **Cc**, **Bcc** y **Attachments**.

### Credenciales conectadas antes de Outlook Send

Una credencial de Outlook conectada antes de que existiera este nodo solo recibió `Mail.ReadWrite`, que no permite enviar. Sus Triggers siguen funcionando. Para enviar con ella, añada `Mail.Send` a los permisos de API de la aplicación y luego abra la credencial en **Credentials** y haga clic de nuevo en **Connect**. Hasta entonces, el nodo muestra un recordatorio bajo la credencial y una ejecución falla antes de enviar.

### Exchange Server (local)

Una credencial `outlook` que inicia sesión en el Exchange Server propio de una organización envía a través de Exchange Web Services y conserva una copia en Sent Items. No interviene ningún permiso `Mail.Send` ni reconexión; consulte [Inicio de sesión en Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Dirección de envío

Exchange decide quién puede enviar como qué dirección. Enviar desde un alias funciona cuando la organización lo permite, y enviar desde un buzón compartido requiere el permiso **Send As** en ese buzón. Cuando Microsoft rechaza la dirección From, el nodo falla con el motivo indicado por Microsoft.

## Ejemplo

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Notas

- Los archivos adjuntos grandes (3 MB o más) se suben por partes, de modo que un mensaje puede ser tan grande como lo permita el buzón (35 MB por defecto en Microsoft 365).
- Una ejecución con archivos adjuntos se ejecuta en la instancia main de un clúster, donde se almacenan los archivos de Drive. Sin archivos adjuntos, puede ejecutarse en cualquier instancia.
- Utilice [Send Email](./send-email-node.md) para otros proveedores de correo.

## Relacionado

- [Outlook Trigger](./outlook-trigger-node.md): iniciar un workflow con un nuevo correo de Outlook
- [Gmail Send](./gmail-send-node.md): el mismo nodo para Gmail
- [Send Email](./send-email-node.md): enviar a través de cualquier servidor SMTP
- [Integraciones de terceros](../reference/integrations.md#outlook-mail-oauth2): configuración de la credencial de Outlook
- [Uso compartido de credenciales](../reference/credentials-sharing.md#outlook-mailbox-access): qué permite compartir una credencial de Outlook
