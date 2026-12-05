# Outlook Calendar

Trovare intervalli disponibili in un calendario Outlook.com o Microsoft 365 e creare, aggiornare o eliminare inviti a riunioni con link a Microsoft Teams, email dei partecipanti e orari selezionati. L'account Microsoft connesso è il proprietario dell'evento; i partecipanti ricevono gli inviti di Outlook via email. Funziona per account personali Outlook.com, Hotmail e Live e per calendari aziendali o scolastici in Microsoft 365 (Exchange Online).

## Connettere l'account

1. Nel [centro di amministrazione di Microsoft Entra](https://entra.microsoft.com), aprire **App registrations** e selezionare l'app usata per [Outlook Mail](outlook-trigger-node.md), oppure creare una nuova registrazione. Scegliere i tipi di account supportati corrispondenti a chi si connetterà.
2. Aggiungere un URI di reindirizzamento **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Per lo sviluppo locale, utilizzare l'origine Heym del browser con lo stesso percorso.
3. In **API permissions**, aggiungere le autorizzazioni delegate di Microsoft Graph `Calendars.ReadWrite`, `User.Read` e `offline_access`. Concedere il consenso dell'amministratore quando l'organizzazione lo richiede.
4. In **Certificates & secrets**, creare un segreto client e copiarne il **Value**.
5. Aprire **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, inserire un nome, l'Application (client) ID, il segreto client e il tenant, quindi fare clic su **Connect** e accedere con l'account del calendario. Selezionare questa credenziale sul nodo.

**Tenant** è `common` per impostazione predefinita, che accetta account aziendali, scolastici e personali. Inserire `organizations`, `consumers`, oppure l'ID o il dominio tenant dell'organizzazione (ad esempio `contoso.com`) per limitare chi può connettersi. I token sono crittografati nella memoria e aggiornati automaticamente. È una credenziale separata da Outlook Mail, quindi un workflow di calendario non ottiene mai accesso alla casella di posta.

## Operazioni

| Operazione | Comportamento | Campi obbligatori |
| --- | --- | --- |
| `read` | Restituire gli intervalli disponibili e occupati di un calendario | Credenziale |
| `create` | Creare un evento pianificato, aggiungere una riunione di Teams e inviare gli inviti via email | Titolo, ora di inizio, ora di fine |
| `update` | Applicare i campi dell'evento forniti e notificare gli invitati | ID evento e almeno un campo modificato |
| `delete` | Eliminare l'evento e notificare gli invitati della cancellazione | ID evento |

## Configurazione

I campi di testo seguenti accettano espressioni. Tutti i campi, incluse le due caselle di controllo, possono essere forniti da un Agent quando questo nodo è collegato come strumento.

| Campo | Predefinito | Scopo |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, l'indirizzo connesso, uno dei nomi dei propri calendari (come `Work`) o un ID calendario. Per `read`, anche l'indirizzo email di un'altra persona |
| `ocTimeZone` | `UTC` | Fuso orario IANA, come `Europe/Berlin`, usato per le date locali e gli orari delle risposte |
| `ocStartDate` | Ora corrente | Inizio dell'intervallo di lettura, come data ISO o datetime |
| `ocEndDate` | Primo giorno del mese successivo a mezzanotte | Fine esclusiva dell'intervallo di lettura; l'intervallo massimo è di 60 giorni di calendario |
| `ocIncludeBusyDetails` | `false` | Solo lettura: includere titoli degli eventi e partecipanti in `busy_slots`; booleano, non un campo di espressione |
| `ocEventId` | Vuoto | ID evento per update/delete; usare l'`event_id` restituito, non il link di Teams |
| `ocTitle` | Vuoto | Titolo dell'invito; obbligatorio alla creazione |
| `ocDescription` | Vuoto | Testo dell'invito |
| `ocStartTime` | Vuoto | Inizio della riunione, ad esempio `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Vuoto | Fine della riunione; deve essere successiva all'inizio |
| `ocAttendees` | Vuoto | Email separate da virgole/punti e virgole/a capo oppure un array JSON di stringhe email |
| `ocLocation` | Vuoto | Sala o indirizzo facoltativo accanto alla riunione di Teams |
| `ocTeamsMeeting` | `true` | Solo creazione: aggiungere una riunione di Teams quando il calendario lo consente; booleano, non un campo di espressione |

### Quale calendario

- `primary` (o il proprio indirizzo) è il calendario predefinito dell'account.
- Un nome di calendario come `Work` o `Family` seleziona uno degli altri calendari; i nomi vengono confrontati senza distinguere maiuscole e minuscole. Quando due calendari condividono un nome, usare l'ID del calendario.
- L'indirizzo email di un'altra persona funziona solo per `read`. Heym legge la sua disponibilità tramite l'API di pianificazione di Microsoft, la stessa vista dell'Assistente di pianificazione di Outlook. In Microsoft 365 ciò comprende i colleghi dell'organizzazione; al di fuori, la persona deve condividere il proprio calendario. Gli eventi vengono creati solo nei calendari propri dell'account connesso.
- `update` e `delete` trovano l'evento tramite il suo ID in qualsiasi calendario dell'utente, quindi non usano questo campo.

### Fasce orarie disponibili

Il 6 novembre, la lettura predefinita copre dall'ora corrente del 6 novembre fino al **1º dicembre, 00:00**, nel fuso orario selezionato. Passare `ocEndDate` per richiedere sette giorni, estendersi al mese successivo o ridurre la finestra. Un intervallo superiore a 60 giorni, un intervallo invertito o una data non valida vengono rifiutati prima di chiamare Microsoft.

Gli eventi mostrati come **Busy**, **Tentative**, **Away** (fuori sede) o con uno stato sconosciuto bloccano il tempo. Gli eventi **Free** e **Working elsewhere** no, e le riunioni annullate mai. Le riunioni ricorrenti vengono espanse nelle loro occorrenze, e un evento di tutto il giorno blocca i suoi giorni interi nel fuso orario selezionato. Gli intervalli occupati vengono uniti e sottratti dalla finestra richiesta. `available_slots` contiene intervalli continui con timestamp `start` e `end`; non li suddivide in fasce della durata di una riunione né applica orari di lavoro.

Un calendario o un collega la cui disponibilità non può essere letta restituisce un errore, mai un elenco di occupazione vuoto. Leggere la disponibilità non prenota alcuna fascia.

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

### Includere i dettagli degli eventi occupati

In **Read Available Time Slots**, attivare **Include Busy Event Details** (`ocIncludeBusyDetails: true`) per aggiungere `title` e `attendees` di ogni evento alle fasce occupate. È **disattivato per impostazione predefinita**: i titoli degli eventi non vengono richiesti affatto e le fasce occupate mantengono la forma `{start, end}`.

Quando è attivo, ogni evento bloccante diventa la propria fascia occupata con `{start, end, title, attendees}`; gli eventi sovrapposti restano separati in modo che ciascuno conservi i propri dettagli. `attendees` elenca gli indirizzi email degli invitati senza sale e altre risorse, ed è un elenco vuoto per un evento senza invitati. Per il calendario di un'altra persona, `title` appare solo quando la sua organizzazione condivide gli oggetti degli eventi ed è `null` per gli eventi privati, mentre `attendees` è sempre `null`. `available_slots` e `count` sono identici in entrambi i casi.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Per un workflow di prenotazione pubblico, mantenere l'opzione disattivata a meno che si intenda includere i dettagli degli eventi nell'output e nella cronologia del workflow.

### Prenotare un orario con me

1. Eseguire un nodo `read` con la credenziale del proprietario del workflow e `ocCalendarId: "primary"`.
2. Mostrare `available_slots` nell'interfaccia di prenotazione. Il visitatore sceglie gli orari di inizio e fine e inserisce un indirizzo email.
3. Passare `email`, `startTime` e `endTime` come input del workflow. Ricontrollare l'intervallo selezionato prima di creare l'evento, perché la disponibilità può essere cambiata.
4. Eseguire `create` con **la credenziale dello stesso proprietario**. Il visitatore non ha bisogno di un account Microsoft; la sua email è quella di un partecipante e riceve un invito di Teams.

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

Outlook invia gli inviti via email quando l'evento viene creato, le modifiche quando viene aggiornato e le cancellazioni quando viene eliminato, purché l'account connesso abbia organizzato la riunione. Eliminare una riunione organizzata da un'altra persona la rimuove solo da questo calendario. Un controllo di disponibilità e la creazione dell'evento sono richieste separate, quindi le prenotazioni simultanee richiedono un coordinamento nell'applicazione di prenotazione.

### Riunioni di Teams

**Add Teams meeting** è attivo per impostazione predefinita. Gli account aziendali e scolastici ottengono una riunione di Teams con il link di partecipazione nell'invito. Gli account personali Outlook.com non possono creare riunioni di Teams tramite Microsoft Graph, quindi l'evento viene creato senza e `teams_status` è `unavailable`. Disattivare l'opzione per le riunioni in presenza.

### Exchange Server (locale)

Una credenziale `outlook_calendar` può accedere all'Exchange Server proprio di un'organizzazione invece che a un account Microsoft (**Sign in with → Exchange Server (on-premises)**: indirizzo email e password di Windows; nome utente e server facoltativi). Ogni operazione funziona allo stesso modo; la disponibilità di un collega proviene dalla disponibilità di Exchange. Exchange Server non dispone di Teams, quindi gli eventi vengono creati senza link e `teams_status` è `unavailable`.

### Aggiornamenti

I campi vuoti conservano i valori esistenti. Fornire gli orari di inizio e fine per riprogrammare. Un elenco di partecipanti fornito sostituisce gli invitati attuali; usare la stringa JSON `[]` per rimuoverli tutti. La riunione di Teams viene conservata. Sostituire la descrizione di una riunione di Teams sostituisce il testo dell'invito, inclusi i dettagli di partecipazione aggiunti da Teams; `teams_url` continua a funzionare.

## Output

| Operazione | Campi di output |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` è `ready` quando il link di partecipazione è disponibile, `pending` quando Teams non l'ha ancora restituito, `unavailable` quando l'account non può creare riunioni di Teams e `off` quando l'evento non ne ha. `web_link` apre l'evento in Outlook sul web. Gli ID evento restano gli stessi quando l'evento si sposta in un altro calendario.

Usare `$Availability.available_slots` o `$Booking.teams_url` nei nodi successivi. Ogni operazione restituisce anche `status: "success"` e la sua `operation`.

## Correlati

- [Google Meet](google-meet-node.md) per Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Credenziali](../reference/credentials.md)
- [Integrazioni](../reference/integrations.md)
- [Condivisione delle credenziali](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
