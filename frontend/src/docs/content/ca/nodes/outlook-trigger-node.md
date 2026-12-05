# Outlook Trigger

El node **Outlook Trigger** vigila una bústia d'Outlook.com o Microsoft 365 (professional o educatiu) a través de Microsoft Graph i inicia un workflow una vegada per cada correu nou. Fa tot el que fa el [IMAP Trigger](./imap-trigger-node.md), amb la mateixa sortida `email`, i afegeix el que té Outlook: la bústia d'entrada Focused i Other, les carpetes de correu, el correu marcat, els àlies i una acció que Heym fa al correu després que la seva execució comenci, com ara marcar-lo com a llegit.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 0 |
| Sortides | 1 |
| Sortida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `outlook` (Microsoft OAuth) |
| `pollIntervalMinutes` | Enter | Amb quina freqüència Heym comprova la bústia. Mínim i valor per defecte `1` |
| `outlookMailbox` | String | Quin correu inicia una execució. Vegeu [Bústies](#mailboxes). Per defecte `inbox` |
| `outlookFolderId` | String | ID de la carpeta de correu quan `outlookMailbox` és `folder`. `outlookFolderName` en conserva el camí, com ara `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Només el correu marcat a la bústia inicia una execució. Vegeu [Correu marcat](#flagged-email). Desactivat per defecte |
| `outlookAliases` | String[] | Només el correu enviat o lliurat a una d'aquestes adreces inicia una execució. Buit significa qualsevol adreça |
| `outlookAfterAction` | String | Què fa Heym amb el correu un cop iniciada la seva execució. Vegeu [Després que comenci l'execució](#after-the-run-starts). Per defecte `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. Desa cada adjunt al Heym Drive del propietari del workflow durant l'execució. Desactivat per defecte |

Aquests camps contenen valors simples, no expressions: el poller els llegeix abans que existeixi cap execució.

## Guia de configuració

### 1. Creeu una credencial `outlook`

1. Al [centre d'administració de Microsoft Entra](https://entra.microsoft.com), obriu **App registrations → New registration**. A **Supported account types**, trieu els comptes que s'han de connectar: qualsevol organització més comptes personals de Microsoft, o només la vostra organització.
2. Afegiu un URI de redirecció **Web**: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Per a desenvolupament local, utilitzeu l'origen Heym del vostre navegador amb el mateix camí.
3. A **API permissions**, afegiu els permisos delegats de Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` i `offline_access`. Si la vostra organització no permet que els usuaris donin consentiment a aplicacions, un administrador fa clic a **Grant admin consent**.
4. A **Certificates & secrets**, creeu un secret de client i copieu-ne el **Value**.
5. Obriu **Dashboard → Credentials → New → Outlook Mail (OAuth2)**, introduïu un nom, l'**Application (client) ID**, el secret de client i el **Tenant**, feu clic a **Connect** i inicieu sessió amb la bústia que voleu vigilar.

| Tenant | Qui es pot connectar |
|--------|-----------------|
| `common` (per defecte) | Comptes de Microsoft professionals, educatius i personals |
| `organizations` | Qualsevol compte professional o educatiu |
| `consumers` | Només comptes d'Outlook.com, Hotmail i Live |
| Un ID o domini de tenant, com ara `contoso.com` | Comptes d'aquella única organització |

Els tokens s'encripten a l'emmagatzematge i es renoven automàticament. `Mail.ReadWrite` permet a Heym llegir correu, marcar-lo com a llegit i moure'l entre carpetes, i `Mail.Send` permet que [Outlook Send](./outlook-send-node.md) enviï des de la bústia. Heym no elimina mai correu de manera permanent. La credencial mostra l'adreça connectada un cop connectada.

### 2. Afegiu el node al vostre workflow

1. Arrossegueu **Outlook Trigger** al canvas i seleccioneu la vostra credencial `outlook`.
2. Trieu una **Mailbox**. Per a **A folder…**, trieu una de les carpetes del compte de la llista; les carpetes niuades mostren el seu camí.
3. Activeu **Flagged email only** per iniciar execucions només per al correu que marqueu.
4. Opcionalment, llisteu adreces a **Only email sent to**. Les adreces del mateix compte (la principal i els seus àlies) apareixen com a xips on podeu fer clic.
5. Trieu què passa **After the run starts** i activeu **Download attachments to Drive** quan un node posterior necessiti els fitxers.

### Exchange Server (local)

Per a una organització que executa el seu propi Exchange Server en lloc de Microsoft 365, trieu **Sign in with → Exchange Server (on-premises)** a la credencial `outlook` i introduïu l'adreça de correu i la contrasenya de Windows; el nom d'usuari (en blanc inicia sessió amb l'adreça de correu) i el servidor són opcionals. Heym llegeix la bústia a través d'Exchange Web Services; vegeu [Inici de sessió a Exchange Server](../reference/integrations.md#exchange-server-on-premises). Totes les bústies funcionen excepte **Focused** i **Other**, que Exchange Server no té. Si Exchange rebutja la contrasenya, el trigger deixa de consultar fins que s'actualitzi la credencial.

## Bústies

| `outlookMailbox` | Inicia una execució per a |
|------------------|------------------|
| `inbox` | Tot el correu rebut a la bústia d'entrada |
| `focused` | Correu de la bústia d'entrada a **Focused** |
| `other` | Correu de la bústia d'entrada a **Other** |
| `important` | Correu marcat amb importància alta, a qualsevol carpeta que rebi correu |
| `sent` | Correu que envia el compte (Sent Items) |
| `all` | Tot el correu rebut, inclosos l'arxivat i el classificat. Sent Items, Drafts, Deleted Items, Junk Email i Outbox queden exclosos |
| `folder` | Correu de la carpeta triada, per exemple una carpeta on una regla d'Outlook classifica correu |

Una execució comença quan un correu es rep a la bústia. El correu que una regla d'Outlook classifica en una carpeta compta per a aquesta carpeta. Moure manualment correu més antic a una carpeta no inicia una execució; utilitzeu **Flagged email only** quan vulgueu triar vosaltres mateixos correu més antic.

## Correu marcat

Amb **Flagged email only** (`outlookFlaggedOnly`) activat, només el correu marcat a la bústia triada inicia una execució:

- Marcar un correu inicia la seva execució a la consulta següent, per antic que sigui el correu.
- Un correu que arriba ja marcat (per exemple, per una regla) també inicia una execució.
- El correu que es va marcar abans d'activar el trigger no inicia execucions.
- Desmarcar un correu i tornar-lo a marcar inicia una altra execució. Marcar una marca com a completada compta com a desmarcar.

Es combina amb totes les bústies: **Inbox** més **Flagged email only** reacciona a les marques a la bústia d'entrada, **All mail** a les marques a qualsevol lloc. El trigger segueix fins a 1.000 correus marcats per bústia.

## Àlies

Amb adreces a **Only email sent to** (`outlookAliases`), un correu inicia una execució només quan una d'elles figura entre les seves adreces `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La coincidència ignora les majúscules.

Utilitzeu-lo per a:

- un àlies de Microsoft 365 (una adreça addicional de la bústia), com ara `sales@contoso.com`;
- una adreça plus com ara `me+invoices@contoso.com`. Una adreça plus només coincideix amb ella mateixa.

## Després que comenci l'execució

| `outlookAfterAction` | Efecte a Outlook |
|----------------------|-------------------|
| `none` | Res. El correu queda com està (per defecte) |
| `markRead` | Marca el correu com a llegit |
| `archive` | El mou a la carpeta Archive |
| `markReadAndArchive` | Totes dues coses |
| `delete` | El mou a Deleted Items, on continua sent recuperable |

Heym aplica l'acció un cop iniciada l'execució del correu, sigui quin sigui el resultat de l'execució, també quan l'execució espera una revisió humana o s'executa en una altra [instància](../reference/cluster.md). Si l'execució no s'ha pogut iniciar de cap manera, el correu es deixa com està. Una acció que Outlook rebutja (per exemple, **Archive** en una bústia sense carpeta Archive) es registra i el correu següent s'executa igualment. Heym no elimina mai correu de manera permanent.

## Semàntica del Trigger

- La primera consulta registra l'estat de la bústia i **no** reprodueix correu anterior.
- Cada correu nou inicia una execució separada amb `trigger_source = "outlook"`, com a màxim una vegada, també en instal·lacions multi-worker i multi-instància.
- El correu que apareix a la bústia fins a 10 minuts després de rebre's també inicia la seva execució.
- Una consulta processa com a màxim 50 correus; la resta es processa a la consulta següent.
- Canviar el compte, la bústia, la carpeta o **Flagged email only** torna a registrar l'estat de la bústia sense iniciar execucions.
- Desactivar i tornar a activar el trigger parteix de la bústia tal com està en aquell moment.

## Camps de sortida

El payload `email` té els mateixos camps que el [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sense el `uid` d'IMAP, més:

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.email.id` | ID del missatge d'Outlook (es manté igual quan el correu es mou entre carpetes) |
| `$nodeLabel.email.conversationId` | ID de la conversa d'Outlook |
| `$nodeLabel.email.folderId` | ID de la carpeta on es troba el correu |
| `$nodeLabel.email.categories` | Les categories d'Outlook del correu, per exemple `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` o `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` o `other` |
| `$nodeLabel.email.flagged` | Si el correu està marcat |
| `$nodeLabel.email.isRead` | Si el correu ja s'havia llegit quan la consulta l'ha vist |
| `$nodeLabel.email.webLink` | Enllaç que obre el correu a Outlook al web |
| `$nodeLabel.email.snippet` | Vista prèvia curta del cos proporcionada per Outlook |
| `$nodeLabel.attachments` | Un element per adjunt, en l'ordre del correu |
| `$nodeLabel.file_ids` | IDs de fitxers de Drive dels adjunts desats; `[]` quan l'opció està desactivada |
| `$nodeLabel.triggered_at` | Marca de temps ISO de l'execució del workflow |

## Adjunts a Heym Drive

**Download attachments to Drive** funciona com a l'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): els mateixos camps dels elements `attachments` i valors `skipped_reason`, com a màxim 10 adjunts per correu, cadascun dins del límit de mida de fitxer de Drive. Heym torna a obtenir el correu pel seu ID d'Outlook durant l'execució, de manera que un correu mogut a Archive o Deleted Items per l'acció posterior a l'execució encara es pot llegir. Aquestes execucions romanen a la [instància main](../reference/cluster.md), on viuen els fitxers de Drive.

## Workflows d'exemple

**Bústia d'entrada Focused → resumir → marcar com a llegit**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** etiqueta `supportOutlook`, Mailbox **Focused Inbox**, After the run starts **Mark as read**
- **LLM** missatge d'usuari: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**Marcar un correu → crear una tasca de seguiment**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** etiqueta `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** activat
- **Agent** missatge d'usuari: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Carpeta Invoice → llegir els PDF → arxivar**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** etiqueta `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** missatge d'usuari: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Notes

- Utilitzeu el [Gmail Trigger](./gmail-trigger-node.md) per a Gmail i l'[IMAP Trigger](./imap-trigger-node.md) per a altres proveïdors de correu. Microsoft 365 ja no accepta contrasenyes per IMAP, així que preferiu aquest node per a les bústies d'Outlook.
- El trigger llegeix la bústia del mateix usuari connectat.
- El contingut dels adjunts no entra mai a l'entrada del workflow ni a l'historial d'execucions; només hi entren les metadades.
- Un workflow que vigila `sent` i també envia correu a través del mateix compte es torna a iniciar a si mateix. Filtreu primer pel destinatari o l'assumpte.

## Relacionat

- [Triggers](../reference/triggers.md): cada punt d'entrada del workflow
- [Integracions de tercers](../reference/integrations.md#outlook-mail-oauth2): configuració de la credencial d'Outlook
- [Compartició de credencials](../reference/credentials-sharing.md#outlook-mailbox-access): què permet compartir una credencial d'Outlook
- [Outlook Send](./outlook-send-node.md): respondre des de la mateixa bústia d'Outlook
- [Send Email](./send-email-node.md): respondre o reenviar correu entrant per SMTP
