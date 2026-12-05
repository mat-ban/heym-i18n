# Gmail Trigger

El node **Gmail Trigger** vigila una bústia de Gmail o Google Workspace a través de l'API de Gmail i inicia un workflow una vegada per cada correu nou. Fa tot el que fa el [IMAP Trigger](./imap-trigger-node.md), amb la mateixa sortida `email`, i afegeix el que només té Gmail: les pestanyes de la bústia d'entrada (Primary, Promotions i la resta), les etiquetes, els àlies i una acció que Heym fa al correu després que la seva execució comenci, com ara marcar-lo com a llegit.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 0 |
| Sortides | 1 |
| Sortida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `gmail` (Google OAuth) |
| `pollIntervalMinutes` | Enter | Amb quina freqüència Heym comprova la bústia. Mínim i valor per defecte `1` |
| `gmailMailbox` | String | Quin correu inicia una execució. Vegeu [Bústies](#mailboxes). Per defecte `inbox` |
| `gmailLabelId` | String | ID de l'etiqueta de Gmail quan `gmailMailbox` és `label`. `gmailLabelName` en conserva el nom visible |
| `gmailAliases` | String[] | Només el correu enviat o lliurat a una d'aquestes adreces inicia una execució. Buit significa qualsevol adreça |
| `gmailAfterAction` | String | Què fa Heym amb el correu un cop iniciada la seva execució. Vegeu [Després que comenci l'execució](#after-the-run-starts). Per defecte `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. Desa cada adjunt al Heym Drive del propietari del workflow durant l'execució. Desactivat per defecte |

Aquests camps contenen valors simples, no expressions: el poller els llegeix abans que existeixi cap execució.

## Guia de configuració

### 1. Creeu una credencial `gmail`

1. A [Google Cloud Console](https://console.cloud.google.com), habiliteu la **Gmail API**.
2. Configureu la pantalla de consentiment OAuth i creeu un client OAuth de tipus **Web application**. Afegiu el vostre compte de Google com a usuari de prova si l'aplicació està en mode de prova.
3. Registreu `https://your-heym-domain/api/credentials/gmail/oauth/callback` com a URI de redirecció autoritzat. Per a desenvolupament local, utilitzeu l'origen Heym del vostre navegador amb el mateix camí.
4. Obriu **Dashboard → Credentials → New → Gmail (OAuth2)**, introduïu un nom, Client ID i Client Secret, feu clic a **Connect** i inicieu sessió amb el compte de Gmail que voleu vigilar.
5. Permeteu que Heym llegeixi, enviï i organitzi el vostre correu (`gmail.modify`). La credencial mostra llavors l'adreça connectada.

Els tokens s'encripten a l'emmagatzematge i es renoven automàticament. `gmail.modify` permet a Heym llegir correu, canviar etiquetes i moure correu a la Paperera, i permet que [Gmail Send](./gmail-send-node.md) enviï des del compte. No pot eliminar correu de manera permanent.

### 2. Afegiu el node al vostre workflow

1. Arrossegueu **Gmail Trigger** al canvas i seleccioneu la vostra credencial `gmail`.
2. Trieu una **Mailbox**. Per a **A label…**, trieu una de les etiquetes del compte de la llista.
3. Opcionalment, llisteu adreces a **Only email sent to**. Les adreces del mateix compte (la principal i els seus àlies **Send mail as**) apareixen com a xips on podeu fer clic.
4. Trieu què passa **After the run starts** i activeu **Download attachments to Drive** quan un node posterior necessiti els fitxers.

## Bústies

| `gmailMailbox` | Inicia una execució per a |
|----------------|------------------|
| `inbox` | Tot el correu de la bústia d'entrada, sigui quina sigui la seva pestanya |
| `primary` | Correu de la bústia d'entrada a la pestanya **Primary**, és a dir, que no és a Social, Promotions, Updates ni Forums |
| `social`, `promotions`, `updates`, `forums` | Correu de la bústia d'entrada en aquesta pestanya |
| `important` | Correu que Gmail marca com a important |
| `starred` | Correu que marqueu amb una estrella |
| `sent` | Correu que envia el compte |
| `all` | Tot el correu rebut, inclòs l'arxivat (per exemple, correu que un filtre de Gmail omet de la bústia d'entrada). El correu enviat pel mateix compte queda exclòs |
| `label` | Correu amb l'etiqueta triada |

Una execució comença quan un correu arriba a la bústia, i també quan s'hi mou o s'hi etiqueta més tard: marcar un correu amb una estrella inicia una execució `starred`, i un filtre de Gmail que aplica una etiqueta inicia una execució `label`. Un correu que surt de la bústia i hi torna inicia una nova execució, com un missatge retornat a una carpeta IMAP. Els esborranys, l'Spam i la Paperera no inicien mai execucions.

## Àlies

Amb adreces a **Only email sent to** (`gmailAliases`), un correu inicia una execució només quan una d'elles figura entre les seves adreces `To`, `Cc`, `Delivered-To`, `X-Original-To` o `X-Forwarded-To`. La coincidència ignora les majúscules i, per a les adreces `gmail.com`, ignora els punts que Gmail ignora, de manera que `jane.doe@gmail.com` coincideix amb `janedoe@gmail.com`.

Utilitzeu-lo per a:

- un àlies **Send mail as** o un àlies de Google Workspace, com ara `sales@example.com`;
- una adreça plus com ara `me+invoices@gmail.com`. Una adreça plus només coincideix amb ella mateixa: `me@gmail.com` no coincideix amb el correu enviat a `me+invoices@gmail.com`, i viceversa.

## Després que comenci l'execució

| `gmailAfterAction` | Efecte a Gmail |
|--------------------|-----------------|
| `none` | Res. El correu queda com està (per defecte) |
| `markRead` | Marca el correu com a llegit |
| `archive` | El treu de la bústia d'entrada |
| `markReadAndArchive` | Totes dues coses |
| `trash` | El mou a la Paperera, on Gmail el conserva durant 30 dies |

Heym aplica l'acció un cop iniciada l'execució del correu, sigui quin sigui el resultat de l'execució, també quan l'execució espera una revisió humana o s'executa en una altra [instància](../reference/cluster.md). Si l'execució no s'ha pogut iniciar de cap manera, el correu es deixa com està. Una acció que Gmail rebutja es registra i el correu següent s'executa igualment. Heym no elimina mai correu de manera permanent.

Un trigger l'acció del qual treu el correu de la bústia (arxivar, Paperera) pot fer que un altre Gmail Trigger sobre la mateixa bústia no el vegi si aquest consulta més tard. Doneu a aquests workflows el mateix trigger, o utilitzeu `markRead`.

## Semàntica del Trigger

- La primera consulta registra l'estat de la bústia i **no** reprodueix correu anterior.
- Cada correu nou inicia una execució separada amb `trigger_source = "gmail"`, com a màxim una vegada, també en instal·lacions multi-worker i multi-instància.
- Una consulta processa com a màxim 50 correus; la resta es processa a la consulta següent.
- Quan la credencial es torna a connectar a un altre compte de Google, o Gmail ja no conserva l'historial de la bústia des de l'última consulta (després d'aproximadament una setmana desactivat), el trigger torna a registrar l'estat de la bústia sense iniciar execucions.
- Desactivar i tornar a activar el trigger parteix de la bústia tal com està en aquell moment.

## Camps de sortida

El payload `email` té els mateixos camps que el [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), sense el `uid` d'IMAP, més:

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.email.id` | ID del missatge de Gmail |
| `$nodeLabel.email.threadId` | ID de la conversa de Gmail |
| `$nodeLabel.email.labelIds` | Les etiquetes de Gmail del missatge, per exemple `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | Vista prèvia curta del cos proporcionada per Gmail |
| `$nodeLabel.attachments` | Un element per adjunt, en l'ordre del correu |
| `$nodeLabel.file_ids` | IDs de fitxers de Drive dels adjunts desats; `[]` quan l'opció està desactivada |
| `$nodeLabel.triggered_at` | Marca de temps ISO de l'execució del workflow |

## Adjunts a Heym Drive

**Download attachments to Drive** funciona com a l'[IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive): els mateixos camps dels elements `attachments` i valors `skipped_reason`, com a màxim 10 adjunts per correu, cadascun dins del límit de mida de fitxer de Drive. Heym torna a obtenir el correu pel seu ID de Gmail durant l'execució, de manera que un correu mogut a la Paperera per l'acció posterior a l'execució encara es pot llegir. Aquestes execucions romanen a la [instància main](../reference/cluster.md), on viuen els fitxers de Drive.

## Workflows d'exemple

**Bústia d'entrada Primary → resumir → marcar com a llegit**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** etiqueta `supportGmail`, Mailbox **Primary tab**, After the run starts **Mark as read**
- **LLM** missatge d'usuari: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Etiqueta Invoice → llegir els PDF → arxivar**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** etiqueta `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** missatge d'usuari: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Notes

- Utilitzeu l'[IMAP Trigger](./imap-trigger-node.md) per a proveïdors de correu diferents de Gmail.
- El contingut dels adjunts no entra mai a l'entrada del workflow ni a l'historial d'execucions; només hi entren les metadades.
- Un workflow que vigila `sent` i també envia correu a través del mateix compte es torna a iniciar a si mateix. Filtreu primer pel destinatari o l'assumpte.

## Relacionat

- [Triggers](../reference/triggers.md): cada punt d'entrada del workflow
- [Integracions de tercers](../reference/integrations.md#gmail-oauth2): configuració de la credencial de Gmail
- [Compartició de credencials](../reference/credentials-sharing.md#gmail-mailbox-access): què permet compartir una credencial de Gmail
- [Gmail Send](./gmail-send-node.md): respondre des del mateix compte de Gmail
- [Send Email](./send-email-node.md): respondre o reenviar correu entrant per SMTP
