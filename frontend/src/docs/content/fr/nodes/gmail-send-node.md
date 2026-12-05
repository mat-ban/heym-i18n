# Gmail Send

Le nœud **Gmail Send** envoie un email depuis un compte Gmail ou Google Workspace via l'API Gmail, avec le même identifiant `gmail` que le [Gmail Trigger](./gmail-trigger-node.md). Il dispose de tous les champs du nœud [Send Email](./send-email-node.md) (To, Cc, Bcc, Subject, Body et pièces jointes Drive), et aucun App Password ni serveur SMTP n'est à configurer. L'email envoyé apparaît dans les messages **Sent** du compte.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 1 |
| Sorties | 1 |
| Sortie | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant `gmail` (Google OAuth) |
| `fromAddress` | expression | Facultatif. L'une des adresses **Send mail as** du compte. Laisser vide envoie en tant que le compte, avec le nom que Gmail affiche pour celui-ci |
| `to` | expression | Destinataire(s). Séparés par des virgules pour plusieurs ; un nom entre guillemets tel que `"Doe, John" <john@example.com>` compte pour un seul |
| `cc` | expression | Destinataire(s) en copie carbone |
| `bcc` | expression | Destinataire(s) en copie carbone invisible. Masqués aux autres destinataires |
| `subject` | expression | Objet de l'email |
| `emailBody` | expression | Corps de l'email. Un corps contenant des balises HTML telles que `<p>`, `<div>`, `<table>` ou `<br>` est envoyé au format HTML avec une alternative en texte brut |
| `attachments` | expression | IDs de fichiers [Drive](./drive-node.md) séparés par des virgules à joindre. Seuls les fichiers appartenant au propriétaire du workflow ou partagés avec l'une de ses équipes peuvent être joints |

Un objet ou un corps vide reste vide. Chaque champ de texte accepte les expressions `$`, et chacun peut être laissé à un [Agent](./agent-node.md) lorsque le nœud est rattaché comme outil.

## Guide de configuration

1. Créez un identifiant `gmail` comme décrit dans la [configuration du Gmail Trigger](./gmail-trigger-node.md#setup-guide). Le même identifiant lit et envoie les emails : `gmail.modify` couvre les deux, si bien qu'un identifiant qui exécute déjà un Gmail Trigger peut envoyer sans reconnexion.
2. Faites glisser **Gmail Send** sur le canvas et sélectionnez l'identifiant.
3. Laissez **From** vide pour envoyer en tant que le compte, ou cliquez sur l'une des adresses du compte affichées en dessous. La liste contient l'adresse principale et les alias **Send mail as** configurés dans les paramètres Gmail.
4. Renseignez **To**, **Subject** et **Body**, et éventuellement **Cc**, **Bcc** et **Attachments**.

## Adresse d'expédition

Gmail n'envoie qu'en tant qu'adresse que le compte possède : son adresse principale ou un alias **Send mail as** vérifié. Lorsque **From** désigne une autre adresse, le nœud échoue avec une erreur claire avant tout envoi, au lieu que Gmail envoie discrètement depuis l'adresse principale.

## Exemple

Répondez à un email avec lequel un Gmail Trigger étiqueté `supportGmail` a démarré l'exécution :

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

## Remarques

- Gmail accepte les messages jusqu'à 35 Mo, pièces jointes comprises.
- `message_id` et `thread_id` sont les IDs Gmail de l'email envoyé, pour un nœud ultérieur qui l'étiquette ou le recherche.
- Une exécution avec pièces jointes s'exécute sur l'instance main d'un cluster, où sont stockés les fichiers Drive. Sans pièces jointes, elle peut s'exécuter sur n'importe quelle instance.
- Utilisez [Send Email](./send-email-node.md) pour les autres fournisseurs de messagerie.

## Voir aussi

- [Gmail Trigger](./gmail-trigger-node.md) : démarrer un workflow sur un nouvel email Gmail
- [Outlook Send](./outlook-send-node.md) : le même nœud pour Outlook et Microsoft 365
- [Send Email](./send-email-node.md) : envoyer via n'importe quel serveur SMTP
- [Intégrations tierces](../reference/integrations.md#gmail-oauth2) : configuration de l'identifiant Gmail
- [Partage d'identifiants](../reference/credentials-sharing.md#gmail-mailbox-access) : ce que permet le partage d'un identifiant Gmail
