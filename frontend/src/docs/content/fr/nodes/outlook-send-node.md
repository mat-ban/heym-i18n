# Outlook Send

Le nœud **Outlook Send** envoie un email depuis une boîte aux lettres Outlook.com ou Microsoft 365 (professionnelle ou scolaire) via Microsoft Graph. Il dispose de tous les champs du nœud [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body et pièces jointes Drive) et utilise le même identifiant `outlook` que l'[Outlook Trigger](./outlook-trigger-node.md). Microsoft retire la connexion par mot de passe pour SMTP, c'est donc le moyen d'envoyer depuis une boîte aux lettres Microsoft. L'email envoyé apparaît dans les **Sent Items** de la boîte aux lettres.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 1 |
| Sorties | 1 |
| Sortie | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant `outlook` (Microsoft OAuth) |
| `fromAddress` | expression | Facultatif. Une autre adresse d'envoi : un alias du compte ou une boîte aux lettres partagée depuis laquelle il peut envoyer. Vide envoie en tant que le compte connecté |
| `to` | expression | Destinataire(s). Séparés par des virgules pour plusieurs ; un nom entre guillemets tel que `"Doe, John" <john@example.com>` compte pour un seul |
| `cc` | expression | Destinataire(s) en copie carbone |
| `bcc` | expression | Destinataire(s) en copie carbone invisible. Masqués aux autres destinataires |
| `subject` | expression | Objet de l'email |
| `emailBody` | expression | Corps de l'email. Un corps contenant des balises HTML telles que `<p>`, `<div>`, `<table>` ou `<br>` est envoyé au format HTML, tout le reste en texte brut |
| `attachments` | expression | IDs de fichiers [Drive](./drive-node.md) séparés par des virgules à joindre. Seuls les fichiers appartenant au propriétaire du workflow ou partagés avec l'une de ses équipes peuvent être joints |

Un objet ou un corps vide reste vide. Chaque champ de texte accepte les expressions `$`, et chacun peut être laissé à un [Agent](./agent-node.md) lorsque le nœud est rattaché comme outil.

## Guide de configuration

1. Créez un identifiant `outlook` comme décrit dans la [configuration de l'Outlook Trigger](./outlook-trigger-node.md#setup-guide). L'envoi nécessite l'autorisation déléguée Microsoft Graph `Mail.Send` en plus de `Mail.ReadWrite`, `User.Read` et `offline_access`.
2. Faites glisser **Outlook Send** sur le canvas et sélectionnez l'identifiant.
3. Laissez **From** vide pour envoyer en tant que le compte, ou saisissez une autre adresse. Les adresses du compte sont affichées sous le champ.
4. Renseignez **To**, **Subject** et **Body**, et éventuellement **Cc**, **Bcc** et **Attachments**.

### Identifiants connectés avant Outlook Send

Un identifiant Outlook connecté avant l'existence de ce nœud n'a reçu que `Mail.ReadWrite`, qui ne permet pas d'envoyer. Ses Triggers continuent de fonctionner. Pour envoyer avec cet identifiant, ajoutez `Mail.Send` aux autorisations API de l'application, puis ouvrez l'identifiant dans **Credentials** et cliquez à nouveau sur **Connect**. Jusque-là, le nœud affiche un rappel sous l'identifiant et une exécution échoue avant l'envoi.

### Exchange Server (sur site)

Un identifiant `outlook` qui se connecte au serveur Exchange Server propre à une organisation envoie via Exchange Web Services et conserve une copie dans Sent Items. Aucune autorisation `Mail.Send` ni reconnexion n'est nécessaire ; voir [Connexion Exchange Server](../reference/integrations.md#exchange-server-on-premises).

## Adresse d'expédition

Exchange décide qui peut envoyer en tant que quelle adresse. Envoyer depuis un alias fonctionne lorsque l'organisation l'autorise, et envoyer depuis une boîte aux lettres partagée nécessite l'autorisation **Send As** sur cette boîte. Lorsque Microsoft refuse l'adresse From, le nœud échoue avec la raison fournie par Microsoft.

## Exemple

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

## Remarques

- Les pièces jointes volumineuses (3 Mo et plus) sont téléversées par parties, de sorte qu'un message peut atteindre la taille maximale autorisée par la boîte aux lettres (35 Mo par défaut dans Microsoft 365).
- Une exécution avec pièces jointes s'exécute sur l'instance main d'un cluster, où sont stockés les fichiers Drive. Sans pièces jointes, elle peut s'exécuter sur n'importe quelle instance.
- Utilisez [Send Email](./send-email-node.md) pour les autres fournisseurs de messagerie.

## Voir aussi

- [Outlook Trigger](./outlook-trigger-node.md) : démarrer un workflow sur un nouvel email Outlook
- [Gmail Send](./gmail-send-node.md) : le même nœud pour Gmail
- [Send Email](./send-email-node.md) : envoyer via n'importe quel serveur SMTP
- [Intégrations tierces](../reference/integrations.md#outlook-mail-oauth2) : configuration de l'identifiant Outlook
- [Partage d'identifiants](../reference/credentials-sharing.md#outlook-mailbox-access) : ce que permet le partage d'un identifiant Outlook
