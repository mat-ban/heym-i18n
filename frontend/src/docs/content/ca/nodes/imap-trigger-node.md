# Trigger IMAP

El node **Trigger IMAP** consulta una bústia de correu electrònic a intervals fixos i inicia un workflow una vegada per cada missatge nou detectat. És un node trigger sense entrades, dissenyat per a l'automatització de correu electrònic entrant, com ara la classificació de sol·licituds de suport, la supervisió de bústies compartides i les bústies d'aprovació.

## Visió general

| Propietat | Valor |
|----------|-------|
| Entrades | 0 |
| Sortides | 1 |
| Sortida | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paràmetres

| Paràmetre | Tipus | Descripció |
|-----------|------|-------------|
| `credentialId` | UUID | Credencial `imap` que conté el servidor, l'inici de sessió, la bústia i la configuració SSL |
| `pollIntervalMinutes` | Enter | Freqüència amb què Heym comprova la bústia per detectar correu nou |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. Desa cada fitxer adjunt al Heym Drive del propietari del workflow durant l'execució. Desactivat per defecte |

## Guia de configuració

### 1. Creeu una credencial `imap`

1. Aneu a **Settings → Credentials → New Credential**
2. Seleccioneu el tipus **IMAP Email Inbox**
3. Introduïu:
   - **IMAP Host** (per exemple, `imap.gmail.com`)
   - **IMAP Port** (`993` per a SSL/TLS a la majoria de proveïdors)
   - **Username / Email**
   - **Password / App Password**
   - **Mailbox** opcional (per defecte: `INBOX`)
4. Deixeu **Use SSL / TLS** activat tret que el vostre servidor de correu requereixi explícitament IMAP sense SSL
5. Deseu la credencial

### 2. Afegiu el node al vostre workflow

1. Arrossegueu **IMAP Trigger** al canvas
2. Seleccioneu el node per obrir el tauler de propietats
3. Trieu la vostra credencial `imap`
4. Establiu **Poll Interval (Minutes)** amb un valor enter com ara `1`, `5` o `15`
5. Activeu **Download attachments to Drive** quan un node posterior necessiti els fitxers adjunts, no només els seus noms

## Semàntica del trigger

- La primera consulta estableix una línia de base del contingut actual de la bústia i **no** reprodueix correu anterior.
- Les consultes posteriors s'activen una vegada per cada missatge el UID IMAP del qual sigui més recent que el cursor desat.
- Si el `UIDVALIDITY` de la bústia canvia, Heym restableix el cursor i torna a establir la línia de base per evitar el processament duplicat.
- Apuntar el trigger a una bústia diferent (credencial, host, nom d'usuari o carpeta) estableix una línia base nova, de manera que els missatges existents en aquesta bústia no s'executen.
- Cada correu nou inicia una execució de workflow independent amb `trigger_source = "imap"`.

## Camps de sortida

Un cop el node s'activa, els nodes posteriors poden accedir a:

| Expressió | Descripció |
|------------|-------------|
| `$nodeLabel.email` | Payload complet del correu analitzat |
| `$nodeLabel.email.subject` | Assumpte descodificat |
| `$nodeLabel.email.from` | Capçalera `From` en brut |
| `$nodeLabel.email.fromAddresses` | Llista de remitents analitzada |
| `$nodeLabel.email.toAddresses` | Llista de destinataris analitzada |
| `$nodeLabel.email.ccAddresses` | Llista de CC analitzada |
| `$nodeLabel.email.replyToAddresses` | Llista de reply-to analitzada |
| `$nodeLabel.email.text` | Cos en text pla |
| `$nodeLabel.email.html` | Cos HTML |
| `$nodeLabel.email.attachments` | Matriu de metadades dels adjunts (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Objecte de capçaleres descodificat |
| `$nodeLabel.email.uid` | UID IMAP per a la deduplicació o el registre |
| `$nodeLabel.attachments` | Un element per fitxer adjunt, en l'ordre del correu (vegeu a continuació) |
| `$nodeLabel.file_ids` | IDs de fitxer de Drive dels fitxers adjunts desats; `[]` quan l'opció està desactivada |
| `$nodeLabel.triggered_at` | Marca de temps ISO per a l'execució del workflow |

## Fitxers adjunts a Heym Drive

Amb **Download attachments to Drive** activat, cada fitxer adjunt es desa al [Drive](../tabs/drive-tab.md) del propietari del workflow, amb l'IMAP Trigger com a origen. Cada element de `$nodeLabel.attachments` té:

| Camp | Descripció |
|-------|-------------|
| `id` | ID de fitxer de Drive, o `null` quan el fitxer no s'ha desat |
| `filename` | Nom del fitxer adjunt |
| `content_type` | Tipus MIME, per exemple `application/pdf` |
| `size_bytes` | Mida en bytes |
| `download_url` | Enllaç de descàrrega de Drive, o `null` quan el fitxer no s'ha desat |
| `skipped_reason` | `null` per a un fitxer desat; en cas contrari, `too_large`, `too_many` o `unavailable` |

`$nodeLabel.file_ids` té la mateixa forma que els `file_ids` del node Slack. Col·loqueu-lo en un missatge d'usuari d'un node [Agent](./agent-node.md) i l'agent obre els fitxers amb anàlisi de fitxers, o passeu-lo a un node [Converter](./converter-node.md) o [Drive](./drive-node.md).

Amb l'opció desactivada, `$nodeLabel.attachments` conté les mateixes metadades que `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), de manera que les expressions que llegeixen `attachments` funcionen en tots dos modes. `email.attachments` no canvia mai.

**Límits:**

- Un fitxer adjunt més gran que el límit de mida de Drive se salta amb `too_large`; els altres es desen igualment.
- Se salven com a màxim 10 fitxers adjunts per correu. La resta es llisten amb `too_many`.
- Heym torna a obtenir el correu quan comença l'execució. Si s'ha eliminat o mogut, o la bústia s'ha reconstruït (`UIDVALIDITY` canviat), no es desa res i cada element és `unavailable`. L'execució continua amb el text del correu.
- Un error d'emmagatzematge, com un disc ple, fa fallar el pas i no deixa fitxers parcials.
- El correu es queda sense llegir: Heym obre la bústia en mode només lectura.
- Aquestes execucions es queden a la [instància principal](../reference/cluster.md), on hi ha els fitxers de Drive.

## Workflow d'exemple

**Correu de suport entrant → resum → encaminament**

```
imapTrigger → llm → condition → slack / sendEmail
```

- Etiqueta del **IMAP Trigger**: `supportInbox`
- Missatge d'usuari del **LLM**: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Bústia de factures → llegir el PDF → registrar-ho**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- Etiqueta **IMAP Trigger**: `invoiceInbox`, **Download attachments to Drive** activat
- Missatge d'usuari **Agent**: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** insereix una fila per factura

## Notes

- Molts proveïdors requereixen una **contrasenya d'aplicació** per a l'accés IMAP en lloc de la contrasenya del compte principal.
- El contingut dels fitxers adjunts mai s'inclou a l'entrada del workflow ni a l'historial d'execució; només les metadades. Activeu **Download attachments to Drive** per treballar amb els fitxers mateixos.
- Les imatges incrustades amb un nom de fitxer, com un logotip de signatura, compten com a fitxers adjunts.
- Utilitzeu [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) o [DataTable](./datatable-node.md) aigües avall per encaminar o registrar correus nous.

## Relacionat

- [Triggers](../reference/triggers.md) – Visió general de tots els punts d'entrada del workflow
- [Third-Party Integrations](../reference/integrations.md) – Configuració de la credencial IMAP
- [Credentials Tab](../tabs/credentials-tab.md) – Afegiu i gestioneu credencials `imap`
- [Send Email](./send-email-node.md) – Responeu o reenvieu missatges entrants
