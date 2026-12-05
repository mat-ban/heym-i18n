# Outlook Calendar

Trouvez des créneaux disponibles dans un calendrier Outlook.com ou Microsoft 365 et créez, mettez à jour ou supprimez des invitations à des réunions avec des liens Microsoft Teams, les adresses email des participants et les heures sélectionnées. Le compte Microsoft connecté est propriétaire de l'événement ; les participants reçoivent des invitations Outlook par email. Il fonctionne pour les comptes personnels Outlook.com, Hotmail et Live ainsi que pour les calendriers professionnels ou scolaires de Microsoft 365 (Exchange Online).

## Connecter votre compte

1. Dans le [centre d'administration Microsoft Entra](https://entra.microsoft.com), ouvrez **App registrations** et sélectionnez l'application que vous utilisez pour [Outlook Mail](outlook-trigger-node.md), ou créez une nouvelle inscription. Choisissez les types de comptes pris en charge qui correspondent aux personnes qui se connecteront.
2. Ajoutez un URI de redirection **Web** `https://your-heym-domain/api/credentials/outlook-calendar/oauth/callback`. Pour le développement local, utilisez l'origine Heym de votre navigateur avec le même chemin.
3. Sous **API permissions**, ajoutez les autorisations déléguées Microsoft Graph `Calendars.ReadWrite`, `User.Read` et `offline_access`. Accordez le consentement administrateur lorsque votre organisation l'exige.
4. Sous **Certificates & secrets**, créez un secret client et copiez sa **Value**.
5. Ouvrez **Dashboard → Credentials → New → Outlook Calendar (OAuth2)**, saisissez un nom, l'Application (client) ID, le secret client et le tenant, puis cliquez sur **Connect** et connectez-vous avec le compte du calendrier. Sélectionnez cet identifiant sur le nœud.

**Tenant** vaut `common` par défaut, ce qui accepte les comptes professionnels, scolaires et personnels. Saisissez `organizations`, `consumers`, ou l'ID de tenant ou le domaine de votre organisation (par exemple `contoso.com`) pour restreindre qui peut se connecter. Les tokens sont chiffrés dans le stockage et actualisés automatiquement. Il s'agit d'un identifiant distinct d'Outlook Mail, de sorte qu'un workflow de calendrier n'accède jamais à la boîte aux lettres.

## Opérations

| Opération | Comportement | Champs requis |
| --- | --- | --- |
| `read` | Renvoyer les intervalles disponibles et occupés d'un calendrier | Identifiant |
| `create` | Créer un événement planifié, ajouter une réunion Teams et envoyer les invitations par email | Titre, heure de début, heure de fin |
| `update` | Appliquer les champs d'événement fournis et notifier les invités | ID de l'événement et au moins un champ modifié |
| `delete` | Supprimer l'événement et notifier les invités de l'annulation | ID de l'événement |

## Configuration

Les champs de texte ci-dessous acceptent des expressions. Tous les champs, y compris les deux cases à cocher, peuvent être fournis par un Agent lorsque ce nœud est rattaché comme outil.

| Champ | Valeur par défaut | Objectif |
| --- | --- | --- |
| `ocCalendarId` | `primary` | `primary`, l'adresse connectée, l'un des noms de vos calendriers (tel que `Work`) ou un ID de calendrier. Pour `read`, également l'adresse email d'une autre personne |
| `ocTimeZone` | `UTC` | Zone IANA, telle que `Europe/Berlin`, utilisée pour les dates locales et les heures de réponse |
| `ocStartDate` | Heure actuelle | Début de la plage de lecture, sous forme de date ou de datetime ISO |
| `ocEndDate` | Premier jour du mois suivant à minuit | Fin exclusive de la plage de lecture ; la plage maximale est de 60 jours civils |
| `ocIncludeBusyDetails` | `false` | Lecture seule : inclure les titres d'événements et les participants dans `busy_slots` ; booléen, pas un champ d'expression |
| `ocEventId` | Vide | ID de l'événement pour update/delete ; utilisez l'`event_id` retourné, pas le lien Teams |
| `ocTitle` | Vide | Titre de l'invitation ; requis lors de la création |
| `ocDescription` | Vide | Texte de l'invitation |
| `ocStartTime` | Vide | Début de la réunion, par exemple `2026-11-10T14:00:00+01:00` |
| `ocEndTime` | Vide | Fin de la réunion ; doit suivre le début |
| `ocAttendees` | Vide | Emails séparés par des virgules/points-virgules/sauts de ligne ou tableau JSON de chaînes d'emails |
| `ocLocation` | Vide | Salle ou adresse facultative en plus de la réunion Teams |
| `ocTeamsMeeting` | `true` | Création uniquement : ajouter une réunion Teams lorsque le calendrier l'autorise ; booléen, pas un champ d'expression |

### Quel calendrier

- `primary` (ou votre propre adresse) est le calendrier par défaut du compte.
- Un nom de calendrier tel que `Work` ou `Family` sélectionne l'un de vos autres calendriers ; les noms sont comparés sans tenir compte de la casse. Lorsque deux calendriers partagent un nom, utilisez plutôt l'ID du calendrier.
- L'adresse email d'une autre personne ne fonctionne que pour `read`. Heym lit ses disponibilités via l'API de planification de Microsoft, la même vue que l'Assistant Planification d'Outlook. Dans Microsoft 365, cela couvre les collègues de votre organisation ; en dehors, la personne doit partager son calendrier avec vous. Les événements ne sont créés que dans les calendriers propres au compte connecté.
- `update` et `delete` trouvent l'événement par son ID dans n'importe lequel de vos calendriers ; ils n'utilisent donc pas ce champ.

### Créneaux horaires disponibles

Le 6 novembre, la lecture par défaut couvre l'heure actuelle du 6 novembre jusqu'au **1er décembre, 00:00**, dans le fuseau horaire sélectionné. Transmettez `ocEndDate` pour demander sept jours, étendre au mois suivant ou réduire la fenêtre. Une plage supérieure à 60 jours, une plage inversée ou une date non valide est rejetée avant l'appel à Microsoft.

Les événements affichés comme **Busy**, **Tentative**, **Away** (absent du bureau) ou avec un statut inconnu bloquent le temps. Les événements **Free** et **Working elsewhere** ne le font pas, et les réunions annulées jamais. Les réunions récurrentes sont développées en leurs occurrences, et un événement toute la journée bloque toutes ses journées dans le fuseau horaire sélectionné. Les intervalles occupés sont fusionnés et soustraits de la fenêtre demandée. `available_slots` contient des écarts continus avec des horodatages `start` et `end` ; il ne les découpe pas en créneaux de la taille d'une réunion et n'applique pas les heures de travail.

Un calendrier ou un collègue dont la disponibilité ne peut pas être lue renvoie une erreur, jamais une liste d'occupations vide. La lecture des disponibilités ne réserve aucun créneau.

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

### Inclure les détails des événements occupés

Sous **Lire les créneaux horaires disponibles**, activez **Inclure les détails des événements occupés** (`ocIncludeBusyDetails: true`) pour ajouter le `title` et les `attendees` de chaque événement aux créneaux occupés. L'option est **désactivée par défaut** : les titres d'événements ne sont alors pas demandés du tout et les créneaux occupés conservent la forme `{start, end}`.

Lorsqu'elle est activée, chaque événement bloquant devient son propre créneau occupé avec `{start, end, title, attendees}` ; les événements qui se chevauchent restent séparés afin que chacun conserve ses détails. `attendees` liste les adresses email des invités sans les salles ni les autres ressources, et est une liste vide pour un événement sans invités. Pour le calendrier d'une autre personne, `title` n'apparaît que si son organisation partage les objets des événements et vaut `null` pour les événements privés, et `attendees` vaut toujours `null`. `available_slots` et `count` sont identiques dans les deux cas.

```json
{
  "start": "2026-11-06T09:00:00+01:00",
  "end": "2026-11-06T09:30:00+01:00",
  "title": "Daily check-in",
  "attendees": ["colleague@contoso.com"]
}
```

Pour un workflow de réservation public, laissez l'option désactivée sauf si vous avez l'intention d'inclure les détails des événements dans la sortie et l'historique du workflow.

### Réserver un créneau avec moi

1. Exécutez un nœud `read` avec l'identifiant du propriétaire du workflow et `ocCalendarId: "primary"`.
2. Affichez `available_slots` dans votre interface de réservation. Le visiteur choisit les heures de début et de fin et saisit une adresse email.
3. Transmettez `email`, `startTime` et `endTime` comme entrées du workflow. Vérifiez à nouveau la plage sélectionnée avant de créer l'événement, car la disponibilité peut avoir changé.
4. Exécutez `create` avec **le même identifiant que le propriétaire**. Le visiteur n'a pas besoin de compte Microsoft ; son adresse email est celle d'un participant et il reçoit une invitation Teams.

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

Outlook envoie les invitations par email lors de la création de l'événement, les modifications lors de sa mise à jour, et les annulations lors de sa suppression, tant que le compte connecté a organisé la réunion. Supprimer une réunion organisée par quelqu'un d'autre la retire uniquement de ce calendrier. Une vérification des disponibilités et la création d'un événement sont des requêtes distinctes ; des réservations simultanées nécessitent donc une coordination dans l'application de réservation.

### Réunions Teams

**Add Teams meeting** est activé par défaut. Les comptes professionnels et scolaires obtiennent une réunion Teams avec le lien de participation dans l'invitation. Les comptes personnels Outlook.com ne peuvent pas créer de réunions Teams via Microsoft Graph ; l'événement est donc créé sans réunion et `teams_status` vaut `unavailable`. Désactivez l'option pour les réunions en personne.

### Exchange Server (sur site)

Un identifiant `outlook_calendar` peut se connecter au serveur Exchange Server propre à une organisation au lieu d'un compte Microsoft (**Sign in with → Exchange Server (on-premises)** : adresse email et mot de passe Windows ; nom d'utilisateur et serveur facultatifs). Toutes les opérations fonctionnent de la même manière ; les disponibilités d'un collègue proviennent de la disponibilité Exchange. Exchange Server ne dispose pas de Teams, les événements sont donc créés sans lien et `teams_status` vaut `unavailable`.

### Mises à jour

Les champs vides conservent leurs valeurs existantes. Fournissez à la fois les heures de début et de fin pour replanifier. Une liste de participants fournie remplace les invités actuels ; utilisez la chaîne JSON `[]` pour les supprimer tous. La réunion Teams est conservée. Remplacer la description d'une réunion Teams remplace le texte de l'invitation, y compris les détails de participation ajoutés par Teams ; `teams_url` continue de fonctionner.

## Sortie

| Opération | Champs de sortie |
| --- | --- |
| `read` | `available_slots`, `busy_slots`, `count`, `calendar_id`, `time_zone`, `start`, `end` |
| `create` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event`, `calendar_id` |
| `update` | `event_id`, `teams_url`, `teams_status`, `web_link`, `event` |
| `delete` | `event_id`, `deleted: true` |

`teams_status` vaut `ready` lorsque le lien de participation est disponible, `pending` lorsque Teams ne l'a pas encore renvoyé, `unavailable` lorsque le compte ne peut pas créer de réunions Teams, et `off` lorsque l'événement n'en a pas. `web_link` ouvre l'événement dans Outlook sur le web. Les IDs d'événement restent les mêmes lorsque l'événement se déplace vers un autre calendrier.

Utilisez `$Availability.available_slots` ou `$Booking.teams_url` dans les nœuds en aval. Chaque opération renvoie également `status: "success"` et son `operation`.

## Voir aussi

- [Google Meet](google-meet-node.md) pour Google Calendar
- [Outlook Trigger](outlook-trigger-node.md)
- [Identifiants](../reference/credentials.md)
- [Intégrations](../reference/integrations.md)
- [Partage des identifiants](../reference/credentials-sharing.md)
- [Agent](agent-node.md)
