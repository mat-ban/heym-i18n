# Gmail Trigger

Le nœud **Gmail Trigger** surveille une boîte aux lettres Gmail ou Google Workspace via l'API Gmail et démarre un workflow une fois pour chaque nouvel email. Il fait tout ce que fait l'[IMAP Trigger](./imap-trigger-node.md), avec la même sortie `email`, et ajoute ce que seul Gmail possède : les onglets de la boîte de réception (Primary, Promotions et les autres), les étiquettes, les alias, et une action que Heym effectue sur l'email après le démarrage de son exécution, comme le marquer comme lu.

## Aperçu

| Propriété | Valeur |
|----------|-------|
| Entrées | 0 |
| Sorties | 1 |
| Sortie | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paramètres

| Paramètre | Type | Description |
|-----------|------|-------------|
| `credentialId` | UUID | Identifiant `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Integer | Fréquence à laquelle Heym vérifie la boîte aux lettres. Minimum et valeur par défaut `1` |
| `gmailMailbox` | String | Quel courrier démarre une exécution. Voir [Boîtes aux lettres](#mailboxes). Par défaut `inbox` |
| `gmailLabelId` | String | ID d'étiquette Gmail lorsque `gmailMailbox` vaut `label`. `gmailLabelName` conserve son nom d'affichage |
| `gmailAliases` | String[] | Seul un email envoyé ou livré à l'une de ces adresses démarre une exécution. Vide signifie n'importe quelle adresse |
| `gmailAfterAction` | String | Ce que Heym fait de l'email une fois son exécution démarrée. Voir [Après le démarrage de l'exécution](#after-the-run-starts). Par défaut `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Enregistre chaque pièce jointe dans le Heym Drive du propriétaire du workflow pendant l'exécution. Désactivé par défaut |

Ces champs contiennent des valeurs simples, pas des expressions : le poller les lit avant qu'aucune exécution n'existe.

## Guide de configuration

### 1. Créer un identifiant `gmail`

1. Dans la [Google Cloud Console](https://console.cloud.google.com), activez l'**API Gmail**.
2. Configurez l'écran de consentement OAuth et créez un client OAuth de type **Application Web**. Ajoutez votre compte Google comme utilisateur de test si l'application est en mode test.
3. Enregistrez `https://your-heym-domain/api/credentials/gmail/oauth/callback` comme URI de redirection autorisée. Pour le développement local, utilisez l'origine Heym de votre navigateur avec le même chemin.
4. Ouvrez **Dashboard → Credentials → New → Gmail (OAuth2)**, saisissez un nom, un Client ID et un Client Secret, puis cliquez sur **Connect** et connectez-vous avec le compte Gmail à surveiller.
5. Autorisez Heym à lire, envoyer et organiser vos emails (`gmail.modify`). L'identifiant affiche alors l'adresse connectée.

Les tokens sont chiffrés dans le stockage et actualisés automatiquement. `gmail.modify` permet à Heym de lire les emails, modifier les étiquettes et déplacer les emails vers la corbeille, et permet à [Gmail Send](./gmail-send-node.md) d'envoyer depuis le compte. Il ne permet pas de supprimer définitivement les emails.

### 2. Ajouter le nœud à votre workflow

1. Faites glisser **Gmail Trigger** sur le canvas et sélectionnez votre identifiant `gmail`.
2. Choisissez une **Mailbox**. Pour **A label…**, sélectionnez l'une des étiquettes du compte dans la liste.
3. Listez éventuellement des adresses sous **Only email sent to**. Les adresses du compte (l'adresse principale et ses alias **Send mail as**) apparaissent sous forme de puces cliquables.
4. Choisissez ce qui se passe **After the run starts**, et activez **Download attachments to Drive** lorsqu'un nœud ultérieur a besoin des fichiers.

## Boîtes aux lettres

| `gmailMailbox` | Démarre une exécution pour |
|----------------|------------------|
| `inbox` | Tout email dans la boîte de réception, quel que soit son onglet |
| `primary` | Email de la boîte de réception dans l'onglet **Primary**, c'est-à-dire hors Social, Promotions, Updates et Forums |
| `social`, `promotions`, `updates`, `forums` | Email de la boîte de réception dans cet onglet |
| `important` | Email que Gmail marque comme important |
| `starred` | Email que vous marquez d'une étoile |
| `sent` | Email que le compte envoie |
| `all` | Tout email reçu, archivés compris (par exemple un email qu'un filtre Gmail fait sortir de la boîte de réception). Les emails envoyés par le compte sont exclus |
| `label` | Email portant l'étiquette choisie |

Une exécution démarre lorsqu'un email arrive dans la boîte aux lettres, et aussi lorsqu'il y est déplacé ou étiqueté plus tard : marquer un email d'une étoile démarre une exécution `starred`, et un filtre Gmail qui applique une étiquette démarre une exécution `label`. Un email qui quitte la boîte aux lettres et revient démarre une nouvelle exécution, comme un message redéplacé dans un dossier IMAP. Les brouillons, le Spam et la corbeille ne démarrent jamais d'exécution.

## Alias

Avec des adresses dans **Only email sent to** (`gmailAliases`), un email ne démarre une exécution que lorsque l'une d'elles figure parmi ses adresses `To`, `Cc`, `Delivered-To`, `X-Original-To` ou `X-Forwarded-To`. La correspondance ignore la casse et, pour les adresses `gmail.com`, ignore les points que Gmail ignore, de sorte que `jane.doe@gmail.com` correspond à `janedoe@gmail.com`.

Utilisez-le pour :

- un alias **Send mail as** ou un alias Google Workspace, tel que `sales@example.com` ;
- une adresse plus, telle que `me+invoices@gmail.com`. Une adresse plus ne correspond qu'à elle-même : `me@gmail.com` ne correspond pas au courrier envoyé à `me+invoices@gmail.com`, et inversement.

## Après le démarrage de l'exécution

| `gmailAfterAction` | Effet dans Gmail |
|--------------------|-----------------|
| `none` | Rien. L'email reste tel quel (par défaut) |
| `markRead` | Marque l'email comme lu |
| `archive` | Le retire de la boîte de réception |
| `markReadAndArchive` | Les deux |
| `trash` | Le déplace vers la corbeille, où Gmail le conserve 30 jours |

Heym applique l'action une fois l'exécution de l'email démarrée, quel que soit le résultat de l'exécution, y compris lorsque l'exécution attend une revue humaine ou s'exécute sur une autre [instance](../reference/cluster.md). Si l'exécution n'a pas pu démarrer du tout, l'email est laissé tel quel. Une action refusée par Gmail est journalisée et l'email suivant s'exécute quand même. Heym ne supprime jamais définitivement les emails.

Un Trigger dont l'action sort l'email de la boîte aux lettres (archive, corbeille) peut faire manquer cet email à un autre Gmail Trigger sur la même boîte aux lettres si celui-ci interroge plus tard. Donnez à ces workflows le même Trigger, ou utilisez plutôt `markRead`.

## Sémantique du Trigger

- Le premier poll enregistre l'état de la boîte aux lettres et ne rejoue **pas** les emails plus anciens.
- Chaque nouvel email démarre une exécution distincte avec `trigger_source = "gmail"`, au plus une fois, y compris sur les installations multi-worker et multi-instance.
- Un poll traite au plus 50 emails ; le reste est traité au poll suivant.
- Lorsque l'identifiant est reconnecté à un autre compte Google, ou que Gmail ne conserve plus l'historique de la boîte aux lettres depuis le dernier poll (après environ une semaine désactivé), le Trigger enregistre à nouveau l'état de la boîte aux lettres sans démarrer d'exécution.
- Désactiver puis réactiver le Trigger repart de la boîte aux lettres telle qu'elle est alors.

## Champs de sortie

Le payload `email` possède les mêmes champs que l'[IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sans l'`uid` IMAP, plus :

| Expression | Description |
|------------|-------------|
| `$nodeLabel.email.id` | ID Gmail du message |
| `$nodeLabel.email.threadId` | ID Gmail de la conversation |
| `$nodeLabel.email.labelIds` | Les étiquettes Gmail du message, par exemple `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Aperçu court du corps fourni par Gmail |
| `$nodeLabel.attachments` | Un élément par pièce jointe, dans l'ordre de l'email |
| `$nodeLabel.file_ids` | IDs des fichiers Drive des pièces jointes enregistrées ; `[]` lorsque l'option est désactivée |
| `$nodeLabel.triggered_at` | Horodatage ISO de l'exécution du workflow |

## Pièces jointes dans Heym Drive

**Download attachments to Drive** fonctionne comme sur l'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) : les mêmes champs d'élément `attachments` et valeurs `skipped_reason`, au plus 10 pièces jointes par email, chacune dans la limite de taille de fichier Drive. Heym récupère à nouveau l'email par son ID Gmail pendant l'exécution, afin qu'un email déplacé vers la corbeille par l'action d'après-exécution puisse encore être lu. Ces exécutions restent sur l'[instance main](../reference/cluster.md), où résident les fichiers Drive.

## Exemples de workflows

**Boîte de réception Primary → résumer → marquer comme lu**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** libellé `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** message utilisateur : `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Étiquette Invoice → lire les PDF → archiver**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** libellé `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** message utilisateur : `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Remarques

- Utilisez l'[IMAP Trigger](./imap-trigger-node.md) pour les fournisseurs de messagerie autres que Gmail.
- Le contenu des pièces jointes n'entre jamais dans l'entrée du workflow ni dans l'historique d'exécution ; seules les métadonnées y entrent.
- Un workflow qui surveille `sent` et envoie aussi des emails via le même compte se redémarre lui-même. Filtrez d'abord sur le destinataire ou l'objet.

## Voir aussi

- [Triggers](../reference/triggers.md) : chaque point d'entrée de workflow
- [Intégrations tierces](../reference/integrations.md#gmail-oauth2) : configuration de l'identifiant Gmail
- [Partage d'identifiants](../reference/credentials-sharing.md#gmail-mailbox-access) : ce que permet le partage d'un identifiant Gmail
- [Gmail Send](./gmail-send-node.md) : répondre depuis le même compte Gmail
- [Send Email](./send-email-node.md) : répondre à ou transférer un email entrant via SMTP
