# IMAP Trigger

Le nœud **IMAP Trigger** interroge une boîte de réception email à intervalle fixe et démarre un workflow une fois pour chaque nouveau message détecté. Il s'agit d'un nœud Trigger sans entrée, conçu pour l'automatisation des emails entrants tels que le triage du support, la surveillance des boîtes partagées et les boîtes d'approbation.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 0 |
| Sorties | 1 |
| Sortie | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant `imap` contenant le serveur, le login, la boîte aux lettres et les paramètres SSL |
| `pollIntervalMinutes` | Integer | Fréquence à laquelle Heym vérifie la boîte aux lettres pour les nouveaux emails |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Enregistre chaque pièce jointe dans le Heym Drive du propriétaire du workflow pendant l'exécution. Désactivé par défaut |

## Guide de configuration

### 1. Créer un identifiant `imap`

1. Accédez à **Settings → Credentials → New Credential**
2. Sélectionnez le type **IMAP Email Inbox**
3. Saisissez :
   - **IMAP Host** (par exemple `imap.gmail.com`)
   - **IMAP Port** (`993` pour SSL/TLS chez la plupart des fournisseurs)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** facultatif (par défaut : `INBOX`)
4. Laissez **Use SSL / TLS** activé, sauf si votre serveur de messagerie exige explicitement un IMAP sans SSL
5. Enregistrez l'identifiant

### 2. Ajouter le nœud à votre workflow

1. Faites glisser **IMAP Trigger** sur le canvas
2. Sélectionnez le nœud pour ouvrir le panneau Properties
3. Choisissez votre identifiant `imap`
4. Définissez **Poll Interval (Minutes)** avec une valeur entière telle que `1`, `5` ou `15`
5. Activez **Download attachments to Drive** lorsqu'un nœud ultérieur a besoin des fichiers joints, pas seulement de leurs noms

## Sémantique du Trigger

- Le premier poll établit une référence du contenu actuel de la boîte aux lettres et ne rejoue **pas** les emails plus anciens.
- Les polls suivants déclenchent une fois par message dont l'UID IMAP est plus récent que le curseur enregistré.
- Si le `UIDVALIDITY` de la boîte aux lettres change, Heym réinitialise le curseur et établit une nouvelle référence afin d'éviter tout traitement en double.
- Pointer le trigger vers une autre boîte aux lettres (identifiant, hôte, nom d'utilisateur ou dossier) établit une nouvelle référence, afin que les messages existants de cette boîte ne soient pas exécutés.
- Chaque nouvel email démarre une exécution de workflow distincte avec `trigger_source = "imap"`.

## Champs de sortie

Une fois le nœud déclenché, les nœuds en aval peuvent accéder à :

| Expression | Description |
|------------|-------------|
| `$nodeLabel.email` | Payload email complet analysé |
| `$nodeLabel.email.subject` | Objet décodé |
| `$nodeLabel.email.from` | En-tête `From` brut |
| `$nodeLabel.email.fromAddresses` | Liste des expéditeurs analysée |
| `$nodeLabel.email.toAddresses` | Liste des destinataires analysée |
| `$nodeLabel.email.ccAddresses` | Liste CC analysée |
| `$nodeLabel.email.replyToAddresses` | Liste reply-to analysée |
| `$nodeLabel.email.text` | Corps en texte brut |
| `$nodeLabel.email.html` | Corps HTML |
| `$nodeLabel.email.attachments` | Tableau des métadonnées de pièces jointes (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objet d'en-têtes décodé |
| `$nodeLabel.email.uid` | UID IMAP pour la déduplication ou la journalisation |
| `$nodeLabel.attachments` | Un élément par pièce jointe, dans l'ordre de l'e-mail (voir ci-dessous) |
| `$nodeLabel.file_ids` | ID des fichiers Drive des pièces jointes enregistrées ; `[]` lorsque l'option est désactivée |
| `$nodeLabel.triggered_at` | Horodatage ISO de l'exécution du workflow |

## Pièces jointes dans Heym Drive

Avec **Download attachments to Drive** activé, chaque pièce jointe est enregistrée dans le [Drive](../tabs/drive-tab.md) du propriétaire du workflow, avec l'IMAP Trigger comme source. Chaque élément de `$nodeLabel.attachments` contient :

| Champ | Description |
|-------|-------------|
| `id` | ID du fichier Drive, ou `null` lorsque le fichier n'a pas été enregistré |
| `filename` | Nom du fichier joint |
| `content_type` | Type MIME, par exemple `application/pdf` |
| `size_bytes` | Taille en octets |
| `download_url` | Lien de téléchargement Drive, ou `null` lorsque le fichier n'a pas été enregistré |
| `skipped_reason` | `null` pour un fichier enregistré, sinon `too_large`, `too_many` ou `unavailable` |

`$nodeLabel.file_ids` a la même forme que les `file_ids` du nœud Slack. Placez-le dans un message utilisateur d'un nœud [Agent](./agent-node.md) et l'agent ouvre les fichiers avec l'analyse de fichiers, ou transmettez-le à un nœud [Converter](./converter-node.md) ou [Drive](./drive-node.md).

Lorsque l'option est désactivée, `$nodeLabel.attachments` contient les mêmes métadonnées que `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), afin que les expressions qui lisent `attachments` fonctionnent dans les deux modes. `email.attachments` ne change jamais.

**Limites :**

- Une pièce jointe plus volumineuse que la limite de taille de fichier de Drive est ignorée avec `too_large` ; les autres sont tout de même enregistrées.
- Au plus 10 pièces jointes par e-mail sont enregistrées. Les autres sont listées avec `too_many`.
- Heym récupère à nouveau l'e-mail au démarrage de l'exécution. S'il a été supprimé ou déplacé, ou si la boîte a été reconstruite (`UIDVALIDITY` modifié), rien n'est enregistré et chaque élément est `unavailable`. L'exécution continue avec le texte de l'e-mail.
- Une erreur de stockage, comme un disque plein, fait échouer l'étape et ne laisse aucun fichier partiel.
- L'e-mail reste non lu : Heym ouvre la boîte en lecture seule.
- Ces exécutions restent sur l'[instance principale](../reference/cluster.md), où se trouvent les fichiers Drive.

## Exemple de workflow

**Email de support entrant → résumé → routage**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Libellé **IMAP Trigger** : `supportInbox`
- Message utilisateur **LLM** : `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition** : `$supportInbox.email.subject.lower().contains("urgent")`

**Boîte de réception de factures → lire le PDF → journaliser**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Libellé **IMAP Trigger** : `invoiceInbox`, **Download attachments to Drive** activé
- Message utilisateur **Agent** : `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** insère une ligne par facture

## Remarques

- De nombreux fournisseurs exigent un **mot de passe d'application** pour l'accès IMAP plutôt que le mot de passe de votre compte principal.
- Le contenu des pièces jointes n'est jamais placé dans l'entrée du workflow ni dans l'historique d'exécution ; seules les métadonnées le sont. Activez **Download attachments to Drive** pour travailler avec les fichiers eux-mêmes.
- Les images intégrées portant un nom de fichier, comme un logo de signature, comptent comme des pièces jointes.
- Utilisez [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) ou [DataTable](./datatable-node.md) en aval pour router ou journaliser les nouveaux e-mails.

## Voir aussi

- [Triggers](../reference/triggers.md) – Aperçu de tous les points d'entrée de workflow
- [Third-Party Integrations](../reference/integrations.md) – Configuration des identifiants IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Ajouter et gérer les identifiants `imap`
- [Send Email](./send-email-node.md) – Répondre ou transférer les messages entrants
