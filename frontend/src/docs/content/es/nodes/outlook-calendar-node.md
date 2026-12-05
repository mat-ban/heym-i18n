# Outlook Calendar

Encuentre intervalos disponibles en un calendario de Outlook.com o Microsoft 365 y cree, actualice o elimine invitaciones a reuniones con enlaces de Microsoft Teams, correos de asistentes y horas seleccionadas. La cuenta de Microsoft conectada es la propietaria del evento; los asistentes reciben invitaciones de Outlook por correo electrónico. Funciona para cuentas personales de Outlook.com, Hotmail y Live y para calendarios profesionales o educativos de Microsoft 365 (Exchange Online).

## Conectar su cuenta

1. En el [centro de administración de Microsoft Entra](https://entra.microsoft.com), abra **App registrations** y seleccione la aplicación que usa para [Outlook Mail](outlook-trigger-node.md), o cree un nuevo registro. Elija los tipos de cuenta compatibles que correspondan a quién se conectará.
2. Añada un URI de redirección **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Para desarrollo local, use el origen de Heym de su navegador con la misma ruta.
3. En **API permissions**, añada los permisos delegados de Microsoft Graph `Calendars.ReadWrite`, `User.Read` y `offline_access`. Conceda el consentimiento de administrador cuando su organización lo requiera.
4. En **Certificates & secrets**, cree un secreto de cliente y copie su **Value**.
5. Abra **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, introduzca un nombre, el Application (client) ID, el secreto de cliente y el tenant, luego haga clic en **Connect** e inicie sesión con la cuenta del calendario. Seleccione esta credencial en el nodo.

**Tenant** es `common` por defecto, lo que acepta cuentas profesionales, educativas y personales. Introduzca `organizations`, `consumers`, o el id o dominio de tenant de su organización (por ejemplo `contoso.com`) para restringir quién puede conectarse. Los tokens se cifran en el almacenamiento y se renuevan automáticamente. Es una credencial independiente de Outlook Mail, por lo que un workflow de calendario nunca obtiene acceso al buzón.

## Operaciones

| Operación | Comportamiento | Campos requeridos |
| --- | --- | --- |
| `read` | Devolver los intervalos disponibles y ocupados de un calendario | Credencial |
| `create` | Crear un evento programado, añadir una reunión de Teams y enviar invitaciones por correo | Título, hora de inicio, hora de fin |
| `update` | Aplicar los campos del evento proporcionados y notificar a los invitados | ID del evento y al menos un campo modificado |
| `delete` | Eliminar el evento y notificar a los invitados de la cancelación | ID del evento |

## Configuración

Los campos de texto siguientes aceptan expresiones. Todos los campos, incluidas las dos casillas de verificación, pueden ser suministrados por un Agent cuando este nodo se adjunta como herramienta.

| Campo | Por defecto | Propósito |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, la dirección conectada, uno de los nombres de sus calendarios (como `Work`) o un ID de calendario. Para `read`, también la dirección de correo de otra persona |
| `ocTimeZone` | `UTC` | Zona IANA, como `Europe/Berlin`, utilizada para fechas locales y tiempos de respuesta |
| `ocStartDate` | Hora actual | Inicio del rango de lectura, como fecha ISO o datetime |
| `ocEndDate` | Primer día del mes siguiente a medianoche | Fin exclusivo del rango de lectura; el rango máximo es de 60 días naturales |
| `ocIncludeBusyDetails` | `false` | Solo lectura: incluir títulos de eventos y asistentes en `busy_slots`; booleano, no un campo de expresión |
| `ocEventId` | Vacío | ID del evento para update/delete; use el `event_id` devuelto, no el enlace de Teams |
| `ocTitle` | Vacío | Título de la invitación; obligatorio al crear |
| `ocDescription` | Vacío | Texto de la invitación |
| `ocStartTime` | Vacío | Inicio de la reunión, por ejemplo `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Vacío | Fin de la reunión; debe ser posterior al inicio |
| `ocAttendees` | Vacío | Correos separados por comas/puntos y coma/saltos de línea o un array JSON de cadenas de correo |
| `ocLocation` | Vacío | Sala o dirección opcional junto a la reunión de Teams |
| `ocTeamsMeeting` | `true` | Solo creación: añadir una reunión de Teams cuando el calendario lo permita; booleano, no un campo de expresión |

### Qué calendario

- `primary` (o su propia dirección) es el calendario predeterminado de la cuenta.
- Un nombre de calendario como `Work` o `Family` selecciona uno de sus otros calendarios; los nombres se comparan sin distinguir mayúsculas. Cuando dos calendarios comparten un nombre, use el ID del calendario en su lugar.
- La dirección de correo de otra persona solo funciona para `read`. Heym lee su disponibilidad a través de la API de programación de Microsoft, la misma vista que el Asistente de programación de Outlook. En Microsoft 365, eso abarca a los compañeros de su organización; fuera de ella, la persona debe compartir su calendario con usted. Los eventos solo se crean en los calendarios propios de la cuenta conectada.
- `update` y `delete` encuentran el evento por su ID en cualquiera de sus calendarios, por lo que no usan este campo.

### Franjas horarias disponibles

El 6 de noviembre, la lectura predeterminada abarca desde la hora actual del 6 de noviembre hasta el **1 de diciembre, 00:00**, en la zona horaria seleccionada. Pase `ocEndDate` para solicitar siete días, extenderse al mes siguiente o acortar la ventana. Un rango superior a 60 días, un rango invertido o una fecha no válida se rechaza antes de llamar a Microsoft.

Los eventos mostrados como **Busy**, **Tentative**, **Away** (fuera de la oficina) o con un estado desconocido bloquean tiempo. Los eventos **Free** y **Working elsewhere** no lo hacen, y las reuniones canceladas nunca. Las reuniones recurrentes se expanden en sus ocurrencias, y un evento de todo el día bloquea sus días completos en la zona horaria seleccionada. Los intervalos ocupados se combinan y se restan de la ventana solicitada. `available_slots` contiene huecos continuos con marcas de tiempo `start` y `end`; no los divide en franjas del tamaño de una reunión ni aplica horarios de trabajo.

Un calendario o compañero cuya disponibilidad no se puede leer devuelve un error, nunca una lista de ocupación vacía. Leer la disponibilidad no reserva ninguna franja.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Availability",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "read",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocStartDate": "2026-11-06",
    "ocEndDate": "2026-11-13"
  }
}
```

### Incluir detalles de eventos ocupados

En **Leer franjas horarias disponibles**, active **Incluir detalles de eventos ocupados** (`ocIncludeBusyDetails: true`) para añadir el `title` y los `attendees` de cada evento a las franjas ocupadas. Está **desactivado por defecto**: los títulos de los eventos no se solicitan en absoluto y las franjas ocupadas conservan la forma `{start, end}`.

Cuando se activa, cada evento bloqueante pasa a ser su propia franja ocupada con `{start, end, title, attendees}`; los eventos superpuestos permanecen separados para que cada uno conserve sus detalles. `attendees` enumera las direcciones de correo de los invitados sin salas ni otros recursos, y es una lista vacía para un evento sin invitados. Para el calendario de otra persona, `title` aparece solo cuando su organización comparte los asuntos de los eventos y es `null` para los eventos privados, y `attendees` siempre es `null`. `available_slots` y `count` son iguales en ambos casos.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Para un workflow de reservas público, mantenga la opción desactivada a menos que tenga la intención de incluir los detalles de los eventos en la salida y el historial del workflow.

### Reservar tiempo conmigo

1. Ejecute un nodo `read` con la credencial del propietario del workflow y `ocCalendarId: "primary"`.
2. Muestre `available_slots` en su interfaz de reservas. El visitante elige las horas de inicio y fin e introduce una dirección de correo.
3. Pase `email`, `startTime` y `endTime` como entradas del workflow. Vuelva a comprobar ese rango seleccionado antes de crear el evento, porque la disponibilidad puede haber cambiado.
4. Ejecute `create` con **la credencial del mismo propietario**. El visitante no necesita una cuenta de Microsoft; su correo es el de un asistente y recibe una invitación de Teams.

```json
{
  "type": "outlookCalendar",
  "data": {
    "label": "Booking",
    "credentialId": "YOUR_OUTLOOK_CALENDAR_CREDENTIAL_ID",
    "ocOperation": "create",
    "ocCalendarId": "primary",
    "ocTimeZone": "Europe/Berlin",
    "ocTitle": "Intro call",
    "ocDescription": "A meeting booked through Heym",
    "ocAttendees": "$input.email",
    "ocStartTime": "$input.startTime",
    "ocEndTime": "$input.endTime",
    "ocTeamsMeeting": true
  }
}
```

Outlook envía las invitaciones por correo cuando se crea el evento, los cambios cuando se actualiza y las cancelaciones cuando se elimina, siempre que la cuenta conectada haya organizado la reunión. Eliminar una reunión organizada por otra persona solo la quita de este calendario. Una comprobación de disponibilidad y la creación del evento son solicitudes distintas, por lo que las reservas simultáneas requieren coordinación en la aplicación de reservas.

### Reuniones de Teams

**Add Teams meeting** está activado por defecto. Las cuentas profesionales y educativas obtienen una reunión de Teams con el enlace de unión en la invitación. Las cuentas personales de Outlook.com no pueden crear reuniones de Teams a través de Microsoft Graph, así que el evento se crea sin una y `teams_status` es `unavailable`. Desactive la opción para reuniones presenciales.

### Exchange Server (local)

Una credencial `outlook_calendar` puede iniciar sesión en el Exchange Server propio de una organización en lugar de una cuenta de Microsoft (**Sign in with → Exchange Server (on-premises)**: dirección de correo y contraseña de Windows; nombre de usuario y servidor opcionales). Todas las operaciones funcionan igual; la disponibilidad de un compañero proviene de la disponibilidad de Exchange. Exchange Server no tiene Teams, así que los eventos se crean sin enlace y `teams_status` es `unavailable`.

### Actualizaciones

Los campos vacíos conservan sus valores existentes. Proporcione las horas de inicio y fin para reprogramar. Una lista de asistentes proporcionada sustituye a los invitados actuales; use la cadena JSON `[]` para eliminarlos todos. La reunión de Teams se conserva. Sustituir la descripción de una reunión de Teams sustituye el texto de la invitación, incluidos los detalles de unión que Teams añadió; `teams_url` sigue funcionando.

## Salida

| Operación | Campos de salida |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` es `ready` cuando el enlace de unión está disponible, `pending` cuando Teams aún no lo ha devuelto, `unavailable` cuando la cuenta no puede crear reuniones de Teams y `off` cuando el evento no tiene ninguna. `web_link` abre el evento en Outlook en la web. Los IDs de evento siguen siendo los mismos cuando el evento se mueve a otro calendario.

Use `$Availability.available_slots` o `$Booking.teams_url` en los nodos posteriores. Cada operación también devuelve `status: "success"` y su `operation`.

## Relacionado

- [Google Meet](google-meet-node.md) para Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credenciales](../reference/credentials.md)
- [Integraciones](../reference/integrations.md)
- [Uso compartido de credenciales](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
