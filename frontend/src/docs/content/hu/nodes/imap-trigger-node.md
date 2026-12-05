# IMAP Trigger

Az **IMAP Trigger** csomópont egy e-mail postafiókot kérdez le rögzített időközönként, és minden újonnan észlelt üzenethez egyszer indít el egy workflow-t. Ez egy nulla bemenettel rendelkező trigger csomópont, amelyet bejövő e-mail automatizáláshoz terveztek, például támogatási triage-hez, megosztott postafiókok figyeléséhez és jóváhagyási postafiókokhoz.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 0 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | `imap` hitelesítési adat, amely tartalmazza a szervert, a bejelentkezést, a postafiókot és az SSL beállításokat |
| `pollIntervalMinutes` | Integer | Milyen gyakran ellenőrzi a Heym a postafiókot új e-mail után |
| `imapDownloadAttachments` | Boolean | **Download attachments to Drive**. A futás során minden mellékletet a workflow tulajdonosának Heym Drive-jába ment. Alapértelmezés szerint kikapcsolva |

## Beállítási útmutató

### 1. Hozzon létre egy `imap` hitelesítési adatot

1. Lépjen a **Settings → Credentials → New Credential** menüpontra
2. Válassza az **IMAP Email Inbox** típust
3. Adja meg:
   - **IMAP Host** (például `imap.gmail.com`)
   - **IMAP Port** (`993` SSL/TLS esetén a legtöbb szolgáltatónál)
   - **Username / Email**
   - **Password / App Password**
   - Opcionális **Mailbox** (alapértelmezett: `INBOX`)
4. Hagyja engedélyezve a **Use SSL / TLS** beállítást, kivéve, ha az e-mail szervere kifejezetten nem SSL-alapú IMAP-ot igényel
5. Mentse el a hitelesítési adatot

### 2. Adja hozzá a csomópontot a workflow-hoz

1. Húzza az **IMAP Trigger** csomópontot a vászonra
2. Válassza ki a csomópontot a Properties panel megnyitásához
3. Válassza ki az `imap` hitelesítési adatot
4. Állítsa be a **Poll Interval (Minutes)** értékét egy egész számmal, például `1`, `5` vagy `15`
5. Kapcsolja be a **Download attachments to Drive** beállítást, ha egy későbbi csomópontnak a csatolt fájlokra van szüksége, nem csak a nevükre

## Trigger szemantika

- Az első lekérdezés létrehozza a postafiók aktuális tartalmának alapvonalát, és **nem** játssza vissza a régebbi e-maileket.
- A későbbi lekérdezések minden olyan üzenethez egyszer triggerelnek, amelynek IMAP UID-je újabb, mint a mentett kurzor.
- Ha a postafiók `UIDVALIDITY` értéke megváltozik, a Heym visszaállítja a kurzort, és újra alapvonalat képez a duplikált feldolgozás elkerülése érdekében.
- Ha a triggert másik postafiókra állítod (hitelesítő adat, host, felhasználónév vagy mappa), új kiindulási állapot jön létre, így a postafiókban meglévő üzenetek nem futnak le.
- Minden új e-mail külön workflow futtatást indít `trigger_source = "imap"` értékkel.

## Kimeneti mezők

Miután a csomópont triggerelt, a downstream csomópontok hozzáférhetnek a következőkhöz:

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.email` | Teljes feldolgozott e-mail payload |
| `$nodeLabel.email.subject` | Dekódolt tárgy |
| `$nodeLabel.email.from` | Nyers `From` fejléc |
| `$nodeLabel.email.fromAddresses` | Feldolgozott feladói lista |
| `$nodeLabel.email.toAddresses` | Feldolgozott címzettlista |
| `$nodeLabel.email.ccAddresses` | Feldolgozott CC lista |
| `$nodeLabel.email.replyToAddresses` | Feldolgozott válaszcím lista |
| `$nodeLabel.email.text` | Egyszerű szöveges törzs |
| `$nodeLabel.email.html` | HTML törzs |
| `$nodeLabel.email.attachments` | Melléklet metaadatok tömbje (`filename`, `content_type`, `size_bytes`) |
| `$nodeLabel.email.headers` | Dekódolt fejléc objektum |
| `$nodeLabel.email.uid` | IMAP UID deduplikációhoz vagy naplózáshoz |
| `$nodeLabel.attachments` | Egy elem mellékletenként, az e-mail sorrendjében (lásd lentebb) |
| `$nodeLabel.file_ids` | A mentett mellékletek Drive-fájlazonosítói; `[]`, ha a kapcsoló ki van kapcsolva |
| `$nodeLabel.triggered_at` | ISO időbélyeg a workflow futtatáshoz |

## Mellékletek a Heym Drive-ban

Bekapcsolt **Download attachments to Drive** esetén minden melléklet a workflow tulajdonosának [Drive](../tabs/drive-tab.md)-jába kerül, forrásként az IMAP Trigger. A `$nodeLabel.attachments` minden eleme a következőket tartalmazza:

| Mező | Leírás |
|-------|-------------|
| `id` | Drive-fájlazonosító, vagy `null`, ha a fájl nem lett mentve |
| `filename` | A melléklet fájlneve |
| `content_type` | MIME-típus, például `application/pdf` |
| `size_bytes` | Méret bájtban |
| `download_url` | Drive letöltési link, vagy `null`, ha a fájl nem lett mentve |
| `skipped_reason` | `null` mentett fájl esetén, egyébként `too_large`, `too_many` vagy `unavailable` |

A `$nodeLabel.file_ids` ugyanolyan alakú, mint a Slack csomópont `file_ids` értéke. Tegye egy [Agent](./agent-node.md) csomópont felhasználói üzenetébe, és az agent fájlelemzéssel nyitja meg a fájlokat, vagy adja át egy [Converter](./converter-node.md) vagy [Drive](./drive-node.md) csomópontnak.

Kikapcsolt kapcsoló esetén a `$nodeLabel.attachments` ugyanazokat a metaadatokat tartalmazza, mint a `$nodeLabel.email.attachments` (`filename`, `content_type`, `size_bytes`), így az `attachments`-et olvasó kifejezések mindkét módban működnek. Az `email.attachments` soha nem változik.

**Korlátok:**

- A Drive fájlméret-korlátjánál nagyobb melléklet `too_large` jelzéssel kimarad; a többi továbbra is mentésre kerül.
- E-mailenként legfeljebb 10 melléklet kerül mentésre. A többit `too_many` jelzéssel listázza.
- Heym a futás indításakor újra letölti az e-mailt. Ha törölték vagy áthelyezték, vagy a postafiók újraépült (`UIDVALIDITY` megváltozott), semmi sem kerül mentésre, és minden elem `unavailable`. A futás az e-mail szövegével folytatódik.
- Tárolási hiba, például megtelt lemez, a lépés meghiúsulását okozza, és nem hagy részleges fájlokat.
- Az e-mail olvasatlan marad: Heym csak olvasási módban nyitja meg a postafiókot.
- Ezek a futások a [fő példányon](../reference/cluster.md) maradnak, ahol a Drive-fájlok találhatók.

## Példa workflow

**Bejövő támogatási e-mail → összegzés → útvonalválasztás**

```
imapTrigger → llm → condition → slack / sendEmail
```

- **IMAP Trigger** címke: `supportInbox`
- **LLM** felhasználói üzenet: `"Summarize this email from $supportInbox.email.from: $supportInbox.email.text"`
- **Condition**: `$supportInbox.email.subject.lower().contains("urgent")`

**Számlapostafiók → PDF olvasása → naplózás**

```
imapTrigger (Download attachments to Drive) → agent → dataTable
```

- **IMAP Trigger** címke: `invoiceInbox`, **Download attachments to Drive** bekapcsolva
- **Agent** felhasználói üzenet: `"Extract vendor, total and due date from these invoices: $invoiceInbox.file_ids"`
- **DataTable** számlánként egy sort szúr be

## Megjegyzések

- Sok szolgáltató az IMAP-hozzáféréshez **alkalmazásjelszót** kér a fő fiók jelszava helyett.
- A mellékletek tartalma soha nem kerül a workflow bemenetébe vagy a végrehajtási előzményekbe; csak a metaadatok. Kapcsolja be a **Download attachments to Drive** beállítást, hogy magukkal a fájlokkal dolgozhasson.
- A fájlnévvel rendelkező beágyazott képek, például egy aláíráslogó, mellékletnek számítanak.
- Használja a [Send Email](./send-email-node.md), [Telegram](./telegram-node.md), [Slack](./slack-node.md) vagy [DataTable](./datatable-node.md) csomópontot folyásirányban az új e-mailek továbbítására vagy naplózására.

## Kapcsolódó

- [Triggers](../reference/triggers.md) – Az összes workflow belépési pont áttekintése
- [Third-Party Integrations](../reference/integrations.md) – IMAP hitelesítési adat beállítása
- [Credentials Tab](../tabs/credentials-tab.md) – `imap` hitelesítési adatok hozzáadása és kezelése
- [Send Email](./send-email-node.md) – Bejövő üzenetek megválaszolása vagy továbbítása
