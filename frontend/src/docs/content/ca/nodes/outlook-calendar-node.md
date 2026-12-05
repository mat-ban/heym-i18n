# Outlook Calendar

Trobeu franges disponibles en un calendari d'Outlook.com o Microsoft 365 i creeu, actualitzeu o elimineu invitacions de reunió amb enllaços de Microsoft Teams, correus dels assistents i hores seleccionades. El compte de Microsoft connectat és el propietari de l'esdeveniment; els assistents reben invitacions d'Outlook per correu electrònic. Funciona per a comptes personals d'Outlook.com, Hotmail i Live i per a calendaris professionals o educatius a Microsoft 365 (Exchange Online).

## Connecteu el vostre compte

1. Al [centre d'administració de Microsoft Entra](https://entra.microsoft.com), obriu **App registrations** i seleccioneu l'aplicació que feu servir per a [Outlook Mail](outlook-trigger-node.md), o creeu un registre nou. Trieu els tipus de compte compatibles que corresponguin a qui es connectarà.
2. Afegiu un URI de redirecció **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Per a desenvolupament local, utilitzeu l'origen Heym del vostre navegador amb el mateix camí.
3. A **API permissions**, afegiu els permisos delegats de Microsoft Graph `Calendars.ReadWrite`, `User.Read` i `offline_access`. Concediu el consentiment d'administrador quan la vostra organització ho requereixi.
4. A **Certificates & secrets**, creeu un secret de client i copieu-ne el **Value**.
5. Obriu **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, introduïu un nom, l'Application (client) ID, el secret de client i el tenant, feu clic a **Connect** i inicieu sessió amb el compte del calendari. Seleccioneu aquesta credencial al node.

**Tenant** és `common` per defecte, que accepta comptes professionals, educatius i personals. Introduïu `organizations`, `consumers`, o l'ID o domini de tenant de la vostra organització (per exemple `contoso.com`) per restringir qui es pot connectar. Els tokens s'encripten a l'emmagatzematge i es renoven automàticament. És una credencial independent de l'Outlook Mail, així que un workflow de calendari mai no obté accés a la bústia.

## Operacions

| Operació | Comportament | Camps obligatoris |
| --- | --- | --- |
| `read` | Retornar les franges disponibles i ocupades d'un calendari | Credencial |
| `create` | Crear un esdeveniment programat, afegir una reunió de Teams i enviar invitacions per correu | Títol, hora d'inici, hora de fi |
| `update` | Aplicar els camps de l'esdeveniment proporcionats i notificar els convidats | ID de l'esdeveniment i almenys un camp modificat |
| `delete` | Eliminar l'esdeveniment i notificar els convidats de la cancel·lació | ID de l'esdeveniment |

## Configuració

Els camps de text següents accepten expressions. Tots els camps, incloses les dues caselles de selecció, poden ser proporcionats per un Agent quan aquest node s'adjunta com a eina.

| Camp | Per defecte | Propòsit |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, l'adreça connectada, un dels noms dels vostres calendaris (com ara `Work`) o un ID de calendari. Per a `read`, també l'adreça de correu d'una altra persona |
| `ocTimeZone` | `UTC` | Zona IANA, com ara `Europe/Berlin`, utilitzada per a dates locals i hores de resposta |
| `ocStartDate` | Hora actual | Inici de l'interval de lectura, com a data ISO o datetime |
| `ocEndDate` | Primer dia del mes següent a mitjanit | Fi exclusiu de l'interval de lectura; l'interval màxim és de 60 dies naturals |
| `ocIncludeBusyDetails` | `false` | Només lectura: incloure títols d'esdeveniments i assistents a `busy_slots`; booleà, no un camp d'expressió |
| `ocEventId` | Buit | ID de l'esdeveniment per a update/delete; utilitzeu el `event_id` retornat, no l'enllaç de Teams |
| `ocTitle` | Buit | Títol de la invitació; obligatori en crear |
| `ocDescription` | Buit | Text de la invitació |
| `ocStartTime` | Buit | Inici de la reunió, per exemple `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Buit | Fi de la reunió; ha de ser posterior a l'inici |
| `ocAttendees` | Buit | Correus separats per comes/punts i comes/salts de línia o un array JSON de cadenes de correu |
| `ocLocation` | Buit | Sala o adreça opcional al costat de la reunió de Teams |
| `ocTeamsMeeting` | `true` | Només creació: afegir una reunió de Teams quan el calendari ho permeti; booleà, no un camp d'expressió |

### Quin calendari

- `primary` (o la vostra pròpia adreça) és el calendari per defecte del compte.
- Un nom de calendari com ara `Work` o `Family` selecciona un dels vostres altres calendaris; els noms es comparen sense distingir majúscules. Quan dos calendaris comparteixen un nom, utilitzeu l'ID del calendari.
- L'adreça de correu d'una altra persona només funciona per a `read`. Heym llegeix la seva disponibilitat a través de l'API de programació de Microsoft, la mateixa vista que l'Assistent de programació d'Outlook. A Microsoft 365, això abasta els companys de la vostra organització; fora d'ella, la persona ha de compartir el seu calendari amb vosaltres. Els esdeveniments només es creen als calendaris propis del compte connectat.
- `update` i `delete` troben l'esdeveniment pel seu ID a qualsevol dels vostres calendaris, així que no utilitzen aquest camp.

### Franges horàries disponibles

El 6 de novembre, la lectura per defecte abasta des de l'hora actual del 6 de novembre fins a l'**1 de desembre, 00:00**, a la zona horària seleccionada. Passeu `ocEndDate` per sol·licitar set dies, estendre-us al mes següent o escurçar la finestra. Un interval superior a 60 dies, un interval invertit o una data no vàlida es rebutja abans de trucar a Microsoft.

Els esdeveniments mostrats com a **Busy**, **Tentative**, **Away** (fora de l'oficina) o amb un estat desconegut bloquegen temps. Els esdeveniments **Free** i **Working elsewhere** no ho fan, i les reunions cancel·lades mai. Les reunions recurrents s'expandeixen en les seves ocurrències, i un esdeveniment de tot el dia bloqueja els seus dies sencers a la zona horària seleccionada. Els intervals ocupats es fusionen i es resten de la finestra sol·licitada. `available_slots` conté buits continus amb marques de temps `start` i `end`; no els divideix en franges de la mida d'una reunió ni aplica horaris de treball.

Un calendari o company la disponibilitat del qual no es pot llegir retorna un error, mai una llista d'ocupació buida. Llegir la disponibilitat no reserva cap franja.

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

### Incloure detalls d'esdeveniments ocupats

A **Read Available Time Slots**, activeu **Include Busy Event Details** (`ocIncludeBusyDetails: true`) per afegir el `title` i els `attendees` de cada esdeveniment a les franges ocupades. Està **desactivat per defecte**: els títols dels esdeveniments no es demanen de cap manera i les franges ocupades mantenen la forma `{start, end}`.

Quan s'activa, cada esdeveniment bloquejant es converteix en la seva pròpia franja ocupada amb `{start, end, title, attendees}`; els esdeveniments superposats romanen separats perquè cadascun conservi els seus detalls. `attendees` llista les adreces de correu dels convidats sense sales ni altres recursos, i és una llista buida per a un esdeveniment sense convidats. Per al calendari d'una altra persona, `title` apareix només quan la seva organització comparteix els assumptes dels esdeveniments i és `null` per als esdeveniments privats, i `attendees` sempre és `null`. `available_slots` i `count` són iguals en tots dos casos.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Per a un workflow de reserves públic, manteniu l'opció desactivada tret que vulgueu incloure els detalls dels esdeveniments a la sortida i l'historial del workflow.

### Reservar temps amb mi

1. Executeu un node `read` amb la credencial del propietari del workflow i `ocCalendarId: "primary"`.
2. Mostreu `available_slots` a la vostra interfície de reserves. El visitant tria les hores d'inici i fi i introdueix una adreça de correu.
3. Passeu `email`, `startTime` i `endTime` com a entrades del workflow. Torneu a comprovar l'interval seleccionat abans de crear l'esdeveniment, perquè la disponibilitat pot haver canviat.
4. Executeu `create` amb **la credencial del mateix propietari**. El visitant no necessita cap compte de Microsoft; el seu correu és el d'un assistent i rep una invitació de Teams.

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

Outlook envia les invitacions per correu quan es crea l'esdeveniment, els canvis quan s'actualitza i les cancel·lacions quan s'elimina, sempre que el compte connectat hagi organitzat la reunió. Eliminar una reunió organitzada per una altra persona només la treu d'aquest calendari. Una comprovació de disponibilitat i la creació de l'esdeveniment són sol·licituds diferents, així que les reserves simultànies requereixen coordinació a l'aplicació de reserves.

### Reunions de Teams

**Add Teams meeting** està activat per defecte. Els comptes professionals i educatius obtenen una reunió de Teams amb l'enllaç d'unió a la invitació. Els comptes personals d'Outlook.com no poden crear reunions de Teams a través de Microsoft Graph, així que l'esdeveniment es crea sense una i `teams_status` és `unavailable`. Desactiveu l'opció per a reunions presencials.

### Exchange Server (local)

Una credencial `outlook_calendar` pot iniciar sessió a l'Exchange Server propi d'una organització en lloc d'un compte de Microsoft (**Sign in with → Exchange Server (on-premises)**: adreça de correu i contrasenya de Windows; nom d'usuari i servidor opcionals). Totes les operacions funcionen igual; la disponibilitat d'un company prové de la disponibilitat d'Exchange. Exchange Server no té Teams, així que els esdeveniments es creen sense enllaç i `teams_status` és `unavailable`.

### Actualitzacions

Els camps buits conserven els seus valors existents. Proporcioneu les hores d'inici i fi per reprogramar. Una llista d'assistents proporcionada substitueix els convidats actuals; utilitzeu la cadena JSON `[]` per eliminar-los tots. La reunió de Teams es conserva. Substituir la descripció d'una reunió de Teams substitueix el text de la invitació, inclosos els detalls d'unió que Teams hi va afegir; `teams_url` continua funcionant.

## Sortida

| Operació | Camps de sortida |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` és `ready` quan l'enllaç d'unió està disponible, `pending` quan Teams encara no l'ha retornat, `unavailable` quan el compte no pot crear reunions de Teams i `off` quan l'esdeveniment no en té cap. `web_link` obre l'esdeveniment a Outlook al web. Els IDs dels esdeveniments es mantenen iguals quan l'esdeveniment es mou a un altre calendari.

Utilitzeu `$Availability.available_slots` o `$Booking.teams_url` als nodes posteriors. Cada operació també retorna `status: "success"` i la seva `operation`.

## Relacionat

- [Google Meet](google-meet-node.md) per a Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credencials](../reference/credentials.md)
- [Integracions](../reference/integrations.md)
- [Compartició de credencials](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
