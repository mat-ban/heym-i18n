# Gmail Send

El nodo **Gmail Send** envía un correo electrónico desde una cuenta de Gmail o Google Workspace a través de la API de Gmail, con la misma credencial `gmail` que el [Gmail Trigger](./gmail-trigger-node.md). Tiene todos los campos del nodo [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body y archivos adjuntos de Drive), y no hay que configurar ningún App Password ni servidor SMTP. El correo enviado aparece en los mensajes **Sent** de la cuenta.

## Descripción general

| Propiedad | Valor |
|----------|-------|
| Entradas | 1 |
| Salidas | 1 |
| Salida | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parámetros

| Parámetro | Tipo | Descripción |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `fromAddress` | expression | Opcional. Una de las direcciones **Send mail as** de la cuenta. En blanco envía como la cuenta, con el nombre que Gmail muestra para ella |
| `to` | expression | Destinatario(s). Separados por comas para varios; un nombre entre comillas como `"Doe, John" <john@example.com>` cuenta como uno solo |
| `cc` | expression | Destinatario(s) en copia de carbón |
| `bcc` | expression | Destinatario(s) en copia de carbón oculta. Ocultos para los demás destinatarios |
| `subject` | expression | Asunto del correo electrónico |
| `emailBody` | expression | Cuerpo del correo electrónico. Un cuerpo con etiquetas HTML como `<p>`, `<div>`, `<table>` o `<br>` se envía como HTML con una alternativa en texto plano |
| `attachments` | expression | IDs de archivos de [Drive](./drive-node.md) separados por comas que se van a adjuntar. Solo se pueden adjuntar archivos propiedad del propietario del workflow o compartidos con uno de sus equipos |

Un asunto o cuerpo en blanco permanece en blanco. Cada campo de texto acepta expresiones `$`, y cada uno puede dejarse a un [Agent](./agent-node.md) cuando el nodo se adjunta como herramienta.

## Guía de configuración

1. Cree una credencial `gmail` como se describe en la [configuración del Gmail Trigger](./gmail-trigger-node.md#setup-guide). La misma credencial lee y envía correo: `gmail.modify` cubre ambas cosas, por lo que una credencial que ya ejecuta un Gmail Trigger puede enviar sin volver a conectarse.
2. Arrastre **Gmail Send** al canvas y seleccione la credencial.
3. Deje **From** en blanco para enviar como la cuenta, o haga clic en una de las direcciones de la cuenta que se muestran debajo. La lista contiene la dirección principal y los alias **Send mail as** configurados en los ajustes de Gmail.
4. Complete **To**, **Subject** y **Body**, y opcionalmente **Cc**, **Bcc** y **Attachments**.

## Dirección de envío

Gmail solo envía como una dirección que la cuenta posee: su dirección principal o un alias **Send mail as** verificado. Cuando **From** indica cualquier otra dirección, el nodo falla con un error claro antes de enviar nada, en lugar de que Gmail envíe silenciosamente desde la dirección principal.

## Ejemplo

Responda a un correo con el que un Gmail Trigger etiquetado como `supportGmail` inició la ejecución:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Notas

- Gmail acepta mensajes de hasta 35 MB, archivos adjuntos incluidos.
- `message_id` y `thread_id` son los ids de Gmail del correo enviado, para un nodo posterior que lo etiquete o lo busque.
- Una ejecución con archivos adjuntos se ejecuta en la instancia main de un clúster, donde se almacenan los archivos de Drive. Sin archivos adjuntos, puede ejecutarse en cualquier instancia.
- Utilice [Send Email](./send-email-node.md) para otros proveedores de correo.

## Relacionado

- [Gmail Trigger](./gmail-trigger-node.md): iniciar un workflow con un nuevo correo de Gmail
- [Outlook Send](./outlook-send-node.md): el mismo nodo para Outlook y Microsoft 365
- [Send Email](./send-email-node.md): enviar a través de cualquier servidor SMTP
- [Integraciones de terceros](../reference/integrations.md#gmail-oauth2): configuración de la credencial de Gmail
- [Uso compartido de credenciales](../reference/credentials-sharing.md#gmail-mailbox-access): qué permite compartir una credencial de Gmail
