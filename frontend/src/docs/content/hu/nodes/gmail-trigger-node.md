# Gmail Trigger

A **Gmail Trigger** csomópont egy Gmail- vagy Google Workspace-postafiókot figyel a Gmail API-n keresztül, és minden új e-mailhez egyszer indít el egy workflow-t. Mindent megtesz, amit az [IMAP Trigger](./imap-trigger-node.md), ugyanazzal az `email` kimenettel, és hozzáadja mindazt, ami csak a Gmailre jellemző: a postafiók fülei (Primary, Promotions és a többi), a címkék, az álnevek, valamint egy művelet, amelyet a Heym a futás elindulása után végrehajt az e-mailen, például olvasottként jelöli meg.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 0 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` hitelesítési adat (Google OAuth) |
| `pollIntervalMinutes` | Integer | Milyen gyakran ellenőrzi a Heym a postafiókot. Minimum és alapértelmezett érték: `1` |
| `gmailMailbox` | String | Mely levelek indítanak futást. Lásd: [Postafiókok](#mailboxes). Alapértelmezett: `inbox` |
| `gmailLabelId` | String | Gmail címkeazonosító, amikor a `gmailMailbox` értéke `label`. A `gmailLabelName` megőrzi a megjelenített nevét |
| `gmailAliases` | String[] | Csak a következő címek egyikére küldött vagy kézbesített e-mail indít futást. Üres érték esetén bármely cím megfelel |
| `gmailAfterAction` | String | Mit tesz a Heym az e-maillel, miután a futása elindult. Lásd: [A futás elindulása után](#after-the-run-starts). Alapértelmezett: `none` |
| `gmailDownloadAttachments` | Boolean | **Download attachments to Drive**. A futás során minden mellékletet a workflow tulajdonosának Heym Drive-jába ment. Alapértelmezés szerint kikapcsolva |

Ezek a mezők egyszerű értékeket tartalmaznak, nem kifejezéseket: a lekérdező ezeket még bármely futás létezése előtt beolvassa.

## Beállítási útmutató

### 1. `gmail` hitelesítési adat létrehozása

1. A [Google Cloud Console](https://console.cloud.google.com) felületén engedélyezze a **Gmail API** szolgáltatást.
2. Állítsa be az OAuth-hozzájárulási képernyőt, és hozzon létre egy **Web application** típusú OAuth-klienst. Adja hozzá Google-fiókját tesztfelhasználóként, ha az alkalmazás tesztelési módban van.
3. Regisztrálja a `https://your-heym-domain/api/credentials/gmail/oauth/callback` címet engedélyezett átirányítási URI-ként. Helyi fejlesztéshez használja a böngésző Heym-eredetét ugyanezzel az útvonallal.
4. Nyissa meg a **Dashboard → Credentials → New → Gmail (OAuth2)** menüpontot, adjon meg egy nevet, a Client ID-t és a Client Secretet, majd kattintson a **Connect** gombra, és jelentkezzen be a figyelni kívánt Gmail-fiókkal.
5. Engedélyezze a Heym számára, hogy olvassa, küldje és rendszerezze a leveleit (`gmail.modify`). A hitelesítési adat ezután megjeleníti a csatlakoztatott címet.

A tokenek titkosítva tárolódnak a tárhelyen, és automatikusan frissülnek. A `gmail.modify` lehetővé teszi a Heym számára a levelek olvasását, a címkék módosítását és a levelek Trash mappába helyezését, valamint azt, hogy a [Gmail Send](./gmail-send-node.md) a fiók nevében küldjön. Nem tudja véglegesen törölni a leveleket.

### 2. A csomópont hozzáadása a workflow-hoz

1. Húzza a **Gmail Trigger** csomópontot a vászonra, és válassza ki a `gmail` hitelesítési adatát.
2. Válasszon egy **Mailbox** elemet. Az **A label…** esetén válasszon egy címkét a fiók címkéi közül.
3. Opcionálisan soroljon fel címeket az **Only email sent to** alatt. A fiók saját címei (az elsődleges cím és a **Send mail as** álnevek) kattintható chipekként jelennek meg.
4. Válassza ki, mi történjen **After the run starts**, és kapcsolja be a **Download attachments to Drive** beállítást, ha egy későbbi csomópontnak szüksége van a fájlokra.

## Postafiókok

| `gmailMailbox` | Futást indít a következőhöz |
|----------------|------------------|
| `inbox` | A postafiók minden e-mailje, függetlenül a fülétől |
| `primary` | A postafiók e-mailjei a **Primary** fülön, azaz amelyek nincsenek a Social, Promotions, Updates vagy Forums fülek valamelyikén |
| `social`, `promotions`, `updates`, `forums` | A postafiók e-mailjei az adott fülön |
| `important` | A Gmail által fontosként megjelölt e-mailek |
| `starred` | Az Ön által csillaggal megjelölt e-mailek |
| `sent` | A fiók által küldött e-mailek |
| `all` | Minden fogadott e-mail, az archiváltakat is beleértve (például azok a levelek, amelyeket egy Gmail-szűrő kihagy a postafiókból). A fiók saját elküldött levelei kimaradnak |
| `label` | A kiválasztott címkével rendelkező e-mailek |

Egy futás akkor indul el, amikor egy e-mail megérkezik a postafiókba, és akkor is, amikor később áthelyezik vagy címkézik oda: egy e-mail csillaggal való megjelölése `starred` futást indít, egy címkét alkalmazó Gmail-szűrő pedig `label` futást. Egy e-mail, amely elhagyja a postafiókot, majd visszatér, új futást indít, ahogyan egy IMAP-mappába visszahelyezett üzenet is. A piszkozatok, a Spam és a Trash soha nem indítanak futást.

## Aliasok

Ha címek vannak az **Only email sent to** mezőben (`gmailAliases`), egy e-mail csak akkor indít futást, ha ezek egyike szerepel a `To`, `Cc`, `Delivered-To`, `X-Original-To` vagy `X-Forwarded-To` címek között. Az egyeztetés figyelmen kívül hagyja a kis- és nagybetűket, a `gmail.com` címek esetében pedig azokat a pontokat is, amelyeket a Gmail figyelmen kívül hagy, így a `jane.doe@gmail.com` megfelel a `janedoe@gmail.com` címnek.

Használja a következőkhöz:

- egy **Send mail as** álnév vagy egy Google Workspace-álnév, például `sales@example.com`,
- egy plusz-cím, például `me+invoices@gmail.com`. Egy plusz-cím csak önmagának felel meg: a `me@gmail.com` nem felel meg a `me+invoices@gmail.com` címre küldött levélnek, és fordítva.

## A futás elindulása után

| `gmailAfterAction` | Hatás a Gmailben |
|--------------------|-----------------|
| `none` | Semmi. Az e-mail úgy marad, ahogy van (alapértelmezett) |
| `markRead` | Olvasottként jelöli meg az e-mailt |
| `archive` | Eltávolítja a postafiókból |
| `markReadAndArchive` | Mindkettőt |
| `trash` | A Trash mappába helyezi, ahol a Gmail 30 napig megőrzi |

A Heym akkor hajtja végre a műveletet, miután az e-mail futása elindult, függetlenül a futás eredményétől, akkor is, ha a futás emberi felülvizsgálatra vár, vagy egy másik [példányon](../reference/cluster.md) fut. Ha a futást egyáltalán nem sikerült elindítani, az e-mail érintetlen marad. A Gmail által elutasított művelet naplózásra kerül, és a következő e-mail továbbra is fut. A Heym soha nem töröl levelet véglegesen.

Egy olyan trigger, amelynek művelete kiviszi az e-mailt a postafiókból (archive, Trash), okozhatja, hogy egy másik, ugyanazt a postafiókot figyelő Gmail Trigger kihagyja azt, ha az később kérdez le. Az ilyen workflow-knak ugyanazt a triggert adja, vagy használjon helyette `markRead` műveletet.

## Trigger szemantika

- Az első lekérdezés rögzíti a postafiók állapotát, és **nem** játssza vissza a régebbi e-maileket.
- Minden új e-mail külön futást indít `trigger_source = "gmail"` értékkel, legfeljebb egyszer, több workerrel és több példánnyal rendelkező telepítéseken is.
- Egy lekérdezés legfeljebb 50 e-mailt dolgoz fel; a többi a következő lekérdezésben fut.
- Ha a hitelesítési adatot egy másik Google-fiókhoz csatlakoztatják újra, vagy a Gmail már nem őrzi meg a postafiók előzményeit az utolsó lekérdezés óta (körülbelül egy hét kikapcsolás után), a trigger ismét rögzíti a postafiók állapotát futások indítása nélkül.
- A trigger kikapcsolása és újra bekapcsolása a postafiók akkori állapotából indul.

## Kimeneti mezők

Az `email` payload ugyanazokkal a mezőkkel rendelkezik, mint az [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), az IMAP `uid` nélkül, valamint a következőkkel:

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.email.id` | Gmail üzenetazonosító |
| `$nodeLabel.email.threadId` | Gmail szálazonosító |
| `$nodeLabel.email.labelIds` | Az üzenet Gmail-címkéi, például `["INBOX", "UNREAD", "CATEGORY_PERSONAL"]` |
| `$nodeLabel.email.snippet` | A Gmail rövid előnézete a törzsről |
| `$nodeLabel.attachments` | Mellékletenként egy elem, az e-mail sorrendjében |
| `$nodeLabel.file_ids` | A mentett mellékletek Drive fájl-azonosítói; `[]`, ha a kapcsoló ki van kapcsolva |
| `$nodeLabel.triggered_at` | ISO időbélyeg a workflow végrehajtásához |

## Mellékletek a Heym Drive-ban

A **Download attachments to Drive** ugyanúgy működik, mint az [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) esetében: ugyanazok az `attachments` elemezők és `skipped_reason` értékek, e-mailenként legfeljebb 10 melléklet, mindegyik a Drive fájlméret-korlátján belül. A Heym a futás során a Gmail-azonosítója alapján ismét lekéri az e-mailt, így egy, a futás utáni művelet által a Trash mappába helyezett e-mail is olvasható marad. Ezek a futások a [main példányon](../reference/cluster.md) maradnak, ahol a Drive-fájlok találhatók.

## Példa workflow-k

**Elsődleges postafiók → összegzés → olvasottként jelölés**

```
gmailTrigger → llm → slack
```

- **Gmail Trigger** címke `supportGmail`, Mailbox **Primary tab**, After the run starts: **Mark as read**
- **LLM** felhasználói üzenet: `"Summarize this email from $supportGmail.email.from: $supportGmail.email.text"`

**Számla címke → a PDF-ek beolvasása → archiválás**

```
gmailTrigger (Download attachments to Drive) → agent → dataTable
```

- **Gmail Trigger** címke `invoiceGmail`, Mailbox **A label…** `Invoices`, **Mark as read and archive**
- **Agent** felhasználói üzenet: `"Extract vendor, total and due date from these invoices: $invoiceGmail.file_ids"`

## Megjegyzések

- A Gmailen kívüli e-mail-szolgáltatókhoz használja az [IMAP Trigger](./imap-trigger-node.md) csomópontot.
- A mellékletek tartalma soha nem kerül be a workflow bemenetébe vagy végrehajtási előzményeibe; csak a metaadatok.
- Egy olyan workflow, amely a `sent` postafiókot figyeli, és ugyanazon a fiókon keresztül küld e-mailt, önmagát indítja újra. Először szűrjön a címzettre vagy a tárgyra.

## Kapcsolódó

- [Triggerek](../reference/triggers.md): minden workflow belépési pont
- [Harmadik féltől származó integrációk](../reference/integrations.md#gmail-oauth2): Gmail hitelesítési adat beállítása
- [Hitelesítési adatok megosztása](../reference/credentials-sharing.md#gmail-mailbox-access): mit tesz lehetővé egy Gmail hitelesítési adat megosztása
- [Gmail Send](./gmail-send-node.md): válaszolás ugyanarról a Gmail-fiókról
- [E-mail küldése](./send-email-node.md): bejövő e-mailek megválaszolása vagy továbbítása SMTP-n keresztül
