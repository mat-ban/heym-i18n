# Outlook Trigger

Le nœud **Outlook Trigger** surveille une boîte aux lettres Outlook.com ou Microsoft 365 (professionnelle ou scolaire) via Microsoft Graph et démarre un workflow une fois pour chaque nouvel email. Il fait tout ce que fait l'[IMAP Trigger](./imap-trigger-node.md), avec la même sortie `email`, et ajoute ce qu'Outlook possède : la boîte de réception Focused et Other, les dossiers de courrier, les emails signalés, les alias, et une action que Heym effectue sur l'email après le démarrage de son exécution, comme le marquer comme lu.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 0 |
| Sorties | 1 |
| Sortie | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Fréquence à laquelle Heym vérifie la boîte aux lettres. Minimum et valeur par défaut `1` |
| `outlookMailbox` | String | Quel courrier démarre une exécution. Voir [Boîtes aux lettres](#mailboxes). Par défaut `inbox` |
| `outlookFolderId` | String | ID de dossier de messagerie lorsque `outlookMailbox` vaut `folder`. `outlookFolderName` conserve son chemin, par exemple `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Seul un email signalé dans la boîte aux lettres démarre une exécution. Voir [Emails signalés](#flagged-email). Désactivé par défaut |
| `outlookAliases` | String[] | Seul un email envoyé ou livré à l'une de ces adresses démarre une exécution. Vide signifie n'importe quelle adresse |
| `outlookAfterAction` | String | Ce que Heym fait de l'email une fois son exécution démarrée. Voir [Après le démarrage de l'exécution](#after-the-run-starts). Par défaut `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Enregistre chaque pièce jointe dans le Heym Drive du propriétaire du workflow pendant l'exécution. Désactivé par défaut |

Ces champs contiennent des valeurs simples, pas des expressions : le poller les lit avant qu'aucune exécution n'existe.

## Guide de configuration

### 1. Créer un identifiant `outlook`

1. Dans le [centre d'administration Microsoft Entra](https://entra.microsoft.com), ouvrez **App registrations → New registration**. Sous **Supported account types**, choisissez les comptes qui doivent se connecter : toute organisation plus les comptes Microsoft personnels, ou uniquement votre organisation.
2. Ajoutez un URI de redirection **Web** : `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Pour le développement local, utilisez l'origine Heym de votre navigateur avec le même chemin.
3. Sous **API permissions**, ajoutez les autorisations déléguées Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` et `offline_access`. Si votre organisation n'autorise pas les utilisateurs à consentir aux applications, un administrateur clique sur **Grant admin consent**.
4. Sous **Certificates & secrets**, créez un secret client et copiez sa **Value**.
5. Ouvrez **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, saisissez un nom, l'**Application (client) ID**, le secret client et le **Tenant**, puis cliquez sur **Connect** et connectez-vous avec la boîte aux lettres à surveiller.

| Tenant | Qui peut se connecter |
|--------|-----------------|
| `common` (par défaut) | Comptes Microsoft professionnels, scolaires et personnels |
| `organizations` | Tout compte professionnel ou scolaire |
| `consumers` | Comptes Outlook.com, Hotmail et Live uniquement |
| Un ID de tenant ou un domaine, tel que `contoso.com` | Comptes de cette seule organisation |

Les tokens sont chiffrés dans le stockage et actualisés automatiquement. `Mail.ReadWrite` permet à Heym de lire les emails, de les marquer comme lus et de les déplacer entre dossiers, et `Mail.Send` permet à [Outlook Send](./outlook-send-node.md) d'envoyer depuis la boîte aux lettres. Heym ne supprime jamais définitivement les emails. L'identifiant affiche l'adresse connectée une fois la connexion établie.

### 2. Ajouter le nœud à votre workflow

1. Faites glisser **Outlook Trigger** sur le canvas et sélectionnez votre identifiant `outlook`.
2. Choisissez une **Mailbox**. Pour **A folder…**, sélectionnez l'un des dossiers du compte dans la liste ; les dossiers imbriqués affichent leur chemin.
3. Activez **Flagged email only** pour ne démarrer des exécutions que pour les emails que vous signalez.
4. Listez éventuellement des adresses sous **Only email sent to**. Les adresses du compte (l'adresse principale et ses alias) apparaissent sous forme de puces cliquables.
5. Choisissez ce qui se passe **After the run starts**, et activez **Download attachments to Drive** lorsqu'un nœud ultérieur a besoin des fichiers.

### Exchange Server (sur site)

Pour une organisation qui exécute son propre serveur Exchange Server au lieu de Microsoft 365, choisissez **Sign in with → Exchange Server (on-premises)** dans l'identifiant `outlook` et saisissez l'adresse email et le mot de passe Windows ; le nom d'utilisateur (vide se connecte avec l'adresse email) et le serveur sont facultatifs. Heym lit la boîte aux lettres via Exchange Web Services ; voir [Connexion Exchange Server](../reference/integrations.md#exchange-server-on-premises). Toutes les boîtes aux lettres fonctionnent sauf **Focused** et **Other**, qu'Exchange Server ne possède pas. Si Exchange refuse le mot de passe, le Trigger cesse d'interroger jusqu'à la mise à jour de l'identifiant.

## Boîtes aux lettres

| `outlookMailbox` | Démarre une exécution pour |
|------------------|------------------|
| `inbox` | Tout email reçu dans la boîte de réception |
| `focused` | Email de la boîte de réception dans **Focused** |
| `other` | Email de la boîte de réception dans **Other** |
| `important` | Email marqué avec une importance élevée, dans tout dossier qui reçoit du courrier |
| `sent` | Email que le compte envoie (Sent Items) |
| `all` | Tout email reçu, archivés et classés compris. Sent Items, Drafts, Deleted Items, Junk Email et Outbox sont exclus |
| `folder` | Email dans le dossier choisi, par exemple un dossier dans lequel une règle Outlook classe le courrier |

Une exécution démarre lorsqu'un email est reçu dans la boîte aux lettres. Le courrier qu'une règle Outlook classe dans un dossier compte pour ce dossier. Déplacer manuellement un email plus ancien dans un dossier ne démarre pas d'exécution ; utilisez **Flagged email only** lorsque vous souhaitez choisir vous-même des emails plus anciens.

## Emails signalés

Avec **Flagged email only** (`outlookFlaggedOnly`) activé, seul un email signalé dans la boîte aux lettres choisie démarre une exécution :

- Signaler un email démarre son exécution au prochain poll, quel que soit l'âge de l'email.
- Un email qui arrive déjà signalé (par exemple par une règle) démarre aussi une exécution.
- Un email signalé avant l'activation du Trigger ne démarre pas d'exécution.
- Retirer le signalement d'un email puis le signaler à nouveau démarre une autre exécution. Marquer un signalement comme terminé équivaut à retirer le signalement.

Il se combine avec toutes les boîtes aux lettres : **Inbox** plus **Flagged email only** réagit aux signalements dans la boîte de réception, **All mail** aux signalements partout. Le Trigger suit jusqu'à 1 000 emails signalés par boîte aux lettres.

## Alias

Avec des adresses dans **Only email sent to** (`outlookAliases`), un email ne démarre une exécution que lorsque l'une d'elles figure parmi ses adresses `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. La correspondance ignore la casse.

Utilisez-le pour :

- un alias Microsoft 365 (une adresse supplémentaire de la boîte aux lettres), tel que `sales@contoso.com` ;
- une adresse plus, telle que `me+invoices@contoso.com`. Une adresse plus ne correspond qu'à elle-même.

## Après le démarrage de l'exécution

| `outlookAfterAction` | Effet dans Outlook |
|----------------------|-------------------|
| `none` | Rien. L'email reste tel quel (par défaut) |
| `markRead` | Marque l'email comme lu |
| `archive` | Le déplace vers le dossier Archive |
| `markReadAndArchive` | Les deux |
| `delete` | Le déplace vers Deleted Items, où il reste récupérable |

Heym applique l'action une fois l'exécution de l'email démarrée, quel que soit le résultat de l'exécution, y compris lorsque l'exécution attend une revue humaine ou s'exécute sur une autre [instance](../reference/cluster.md). Si l'exécution n'a pas pu démarrer du tout, l'email est laissé tel quel. Une action refusée par Outlook (par exemple **Archive** sur une boîte aux lettres sans dossier Archive) est journalisée et l'email suivant s'exécute quand même. Heym ne supprime jamais définitivement les emails.

## Sémantique du Trigger

- Le premier poll enregistre l'état de la boîte aux lettres et ne rejoue **pas** les emails plus anciens.
- Chaque nouvel email démarre une exécution distincte avec `trigger_source = "outlook"`, au plus une fois, y compris sur les installations multi-worker et multi-instance.
- Un email qui apparaît dans la boîte aux lettres jusqu'à 10 minutes après sa réception démarre quand même son exécution.
- Un poll traite au plus 50 emails ; le reste est traité au poll suivant.
- Changer le compte, la boîte aux lettres, le dossier ou **Flagged email only** enregistre à nouveau l'état de la boîte aux lettres sans démarrer d'exécution.
- Désactiver puis réactiver le Trigger repart de la boîte aux lettres telle qu'elle est alors.

## Champs de sortie

Le payload `email` possède les mêmes champs que l'[IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sans l'`uid` IMAP, plus :

| Expression | Description |
|------------|-------------|
| `$nodeLabel.email.id` | ID du message Outlook (reste le même lorsque l'email se déplace entre dossiers) |
| `$nodeLabel.email.conversationId` | ID de conversation Outlook |
| `$nodeLabel.email.folderId` | ID du dossier dans lequel se trouve l'email |
| `$nodeLabel.email.categories` | Les catégories Outlook de l'email, par exemple `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` ou `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` ou `other` |
| `$nodeLabel.email.flagged` | Indique si l'email est signalé |
| `$nodeLabel.email.isRead` | Indique si l'email avait été lu lorsque le poll l'a vu |
| `$nodeLabel.email.webLink` | Lien qui ouvre l'email dans Outlook sur le web |
| `$nodeLabel.email.snippet` | Aperçu court du corps fourni par Outlook |
| `$nodeLabel.attachments` | Un élément par pièce jointe, dans l'ordre de l'email |
| `$nodeLabel.file_ids` | IDs des fichiers Drive des pièces jointes enregistrées ; `[]` lorsque l'option est désactivée |
| `$nodeLabel.triggered_at` | Horodatage ISO de l'exécution du workflow |

## Pièces jointes dans Heym Drive

**Download attachments to Drive** fonctionne comme sur l'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) : les mêmes champs d'élément `attachments` et valeurs `skipped_reason`, au plus 10 pièces jointes par email, chacune dans la limite de taille de fichier Drive. Heym récupère à nouveau l'email par son ID Outlook pendant l'exécution, afin qu'un email déplacé vers Archive ou Deleted Items par l'action d'après-exécution puisse encore être lu. Ces exécutions restent sur l'[instance main](../reference/cluster.md), où résident les fichiers Drive.

## Exemples de workflows

**Boîte de réception Focused → résumer → marquer comme lu**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** libellé `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** message utilisateur : `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Signaler un email → créer une tâche de suivi**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** libellé `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** activé
- **Agent** message utilisateur : `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Dossier Invoice → lire les PDF → archiver**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** libellé `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** message utilisateur : `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Remarques

- Utilisez le [Gmail Trigger](./gmail-trigger-node.md) pour Gmail et l'[IMAP Trigger](./imap-trigger-node.md) pour les autres fournisseurs de messagerie. Microsoft 365 n'accepte plus les mots de passe via IMAP, privilégiez donc ce nœud pour les boîtes aux lettres Outlook.
- Le Trigger lit la boîte aux lettres de l'utilisateur connecté.
- Le contenu des pièces jointes n'entre jamais dans l'entrée du workflow ni dans l'historique d'exécution ; seules les métadonnées y entrent.
- Un workflow qui surveille `sent` et envoie aussi des emails via le même compte se redémarre lui-même. Filtrez d'abord sur le destinataire ou l'objet.

## Voir aussi

- [Triggers](../reference/triggers.md) : chaque point d'entrée de workflow
- [Intégrations tierces](../reference/integrations.md#outlook-mail-oauth2) : configuration de l'identifiant Outlook
- [Partage d'identifiants](../reference/credentials-sharing.md#outlook-mailbox-access) : ce que permet le partage d'un identifiant Outlook
- [Outlook Send](./outlook-send-node.md) : répondre depuis la même boîte aux lettres Outlook
- [Send Email](./send-email-node.md) : répondre à ou transférer un email entrant via SMTP
