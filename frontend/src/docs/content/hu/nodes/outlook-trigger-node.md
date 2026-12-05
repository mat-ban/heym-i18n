# Outlook Trigger

Az **Outlook Trigger** csomópont egy Outlook.com- vagy Microsoft 365- (munkahelyi vagy iskolai) postafiókot figyel a Microsoft Graphon keresztül, és minden új e-mailhez egyszer indít el egy workflow-t. Mindent megtesz, amit az [IMAP Trigger](./imap-trigger-node.md), ugyanazzal az `email` kimenettel, és hozzáadja mindazt, ami az Outlookra jellemző: a Focused és Other postafiókot, a levélmappákat, a megjelölt e-maileket, az álneveket, valamint egy műveletet, amelyet a Heym a futás elindulása után végrehajt az e-mailen, például olvasottként jelöli meg.

## Áttekintés

| Tulajdonság | Érték |
|----------|-------|
| Bemenetek | 0 |
| Kimenetek | 1 |
| Kimenet | `$nodeLabel.email`, `$nodeLabel.attachments`, `$nodeLabel.file_ids`, `$nodeLabel.triggered_at` |

## Paraméterek

| Paraméter | Típus | Leírás |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` hitelesítési adat (Microsoft OAuth) |
| `pollIntervalMinutes` | Integer | Milyen gyakran ellenőrzi a Heym a postafiókot. Minimum és alapértelmezett érték: `1` |
| `outlookMailbox` | String | Mely levelek indítanak futást. Lásd: [Postafiókok](#mailboxes). Alapértelmezett: `inbox` |
| `outlookFolderId` | String | Levélmappa-azonosító, amikor az `outlookMailbox` értéke `folder`. Az `outlookFolderName` megőrzi az elérési útját, például `Inbox / Invoices` |
| `outlookFlaggedOnly` | Boolean | **Flagged email only**. Csak a postafiókban megjelölt e-mailek indítanak futást. Lásd: [Megjelölt e-mailek](#flagged-email). Alapértelmezés szerint kikapcsolva |
| `outlookAliases` | String[] | Csak a következő címek egyikére küldött vagy kézbesített e-mail indít futást. Üres érték esetén bármely cím megfelel |
| `outlookAfterAction` | String | Mit tesz a Heym az e-maillel, miután a futása elindult. Lásd: [A futás elindulása után](#after-the-run-starts). Alapértelmezett: `none` |
| `outlookDownloadAttachments` | Boolean | **Download attachments to Drive**. A futás során minden mellékletet a workflow tulajdonosának Heym Drive-jába ment. Alapértelmezés szerint kikapcsolva |

Ezek a mezők egyszerű értékeket tartalmaznak, nem kifejezéseket: a lekérdező ezeket még bármely futás létezése előtt beolvassa.

## Beállítási útmutató

### 1. `outlook` hitelesítési adat létrehozása

1. A [Microsoft Entra admin center](https://entra.microsoft.com) felületén nyissa meg az **App registrations → New registration** menüpontot. A **Supported account types** alatt válassza ki azokat a fiókokat, amelyeknek csatlakozniuk kell: bármely szervezet és személyes Microsoft-fiók, vagy csak az Ön szervezete.
2. Adjon hozzá egy **Web** átirányítási URI-t: `https://your-heym-domain/api/credentials/outlook/oauth/callback`. Helyi fejlesztéshez használja a böngésző Heym-eredetét ugyanezzel az útvonallal.
3. Az **API permissions** alatt adja hozzá a Microsoft Graph `Mail.ReadWrite`, `Mail.Send`, `User.Read` és `offline_access` delegált engedélyeit. Ha a szervezete nem engedi, hogy a felhasználók hozzájáruljanak az alkalmazásokhoz, egy rendszergazda kattintson a **Grant admin consent** gombra.
4. A **Certificates & secrets** alatt hozzon létre egy ügyfélkulcsot, és másolja ki annak **Value** értékét.
5. Nyissa meg a **Dashboard → Credentials → New → Outlook Mail (OAuth2)** menüpontot, adjon meg egy nevet, az **Application (client) ID** értékét, az ügyfélkulcsot és a **Tenant** értékét, majd kattintson a **Connect** gombra, és jelentkezzen be a figyelni kívánt postafiókkal.

| Tenant | Ki csatlakozhat |
|--------|-----------------|
| `common` (alapértelmezett) | Munkahelyi, iskolai és személyes Microsoft-fiókok |
| `organizations` | Bármely munkahelyi vagy iskolai fiók |
| `consumers` | Csak Outlook.com-, Hotmail- és Live-fiókok |
| Egy bérlőazonosító vagy tartomány, például `contoso.com` | Az adott szervezet fiókjai |

A tokenek titkosítva tárolódnak a tárhelyen, és automatikusan frissülnek. A `Mail.ReadWrite` lehetővé teszi a Heym számára a levelek olvasását, olvasottként való megjelölését és mappák közötti áthelyezését, a `Mail.Send` pedig azt, hogy az [Outlook Send](./outlook-send-node.md) a postafiók nevében küldjön. A Heym soha nem töröl levelet véglegesen. A hitelesítési adat a csatlakozás után megjeleníti a csatlakoztatott címet.

### 2. A csomópont hozzáadása a workflow-hoz

1. Húzza az **Outlook Trigger** csomópontot a vászonra, és válassza ki az `outlook` hitelesítési adatát.
2. Válasszon egy **Mailbox** elemet. Az **A folder…** esetén válasszon egy mappát a fiók mappái közül; a beágyazott mappák megjelenítik az elérési útjukat.
3. Kapcsolja be a **Flagged email only** beállítást, hogy csak az Ön által megjelölt e-mailek indítsanak futást.
4. Opcionálisan soroljon fel címeket az **Only email sent to** alatt. A fiók saját címei (az elsődleges cím és az álnevek) kattintható chipekként jelennek meg.
5. Válassza ki, mi történjen **After the run starts**, és kapcsolja be a **Download attachments to Drive** beállítást, ha egy későbbi csomópontnak szüksége van a fájlokra.

### Exchange Server (on-premises)

Olyan szervezet esetében, amely a Microsoft 365 helyett saját Exchange Servert üzemeltet, válassza a **Sign in with → Exchange Server (on-premises)** lehetőséget az `outlook` hitelesítési adatban, és adja meg az e-mail-címet és a Windows-jelszót; a felhasználónév (üresen az e-mail-címmel jelentkezik be) és a kiszolgáló opcionális. A Heym az Exchange Web Servicesen keresztül olvassa a postafiókot; lásd: [Exchange Server sign-in](../reference/integrations.md#exchange-server-on-premises). Minden postafiók működik, kivéve a **Focused** és **Other** mappát, amelyekkel az Exchange Server nem rendelkezik. Ha az Exchange elutasítja a jelszót, a trigger leállítja a lekérdezést, amíg a hitelesítési adatot frissítik.

## Postafiókok

| `outlookMailbox` | Futást indít a következőhöz |
|------------------|------------------|
| `inbox` | A postafiókba fogadott minden e-mail |
| `focused` | A postafiók e-mailjei a **Focused** mappában |
| `other` | A postafiók e-mailjei az **Other** mappában |
| `important` | Magas fontosságúként megjelölt e-mailek, bármely levelet fogadó mappában |
| `sent` | A fiók által küldött e-mailek (Sent Items) |
| `all` | Minden fogadott e-mail, az archiváltakat és mappába rendezetteket is beleértve. A Sent Items, Drafts, Deleted Items, Junk Email és Outbox kimarad |
| `folder` | A kiválasztott mappában lévő e-mailek, például amelyekbe egy Outlook-szabály helyezi őket |

Egy futás akkor indul el, amikor egy e-mail megérkezik a postafiókba. Az a levél, amelyet egy Outlook-szabály mappába rendez, az adott mappához számít. A régebbi e-mailek kézi mappába helyezése nem indít futást; használja a **Flagged email only** beállítást, ha saját maga szeretne régebbi e-maileket kiválasztani.

## Megjelölt e-mailek

A **Flagged email only** (`outlookFlaggedOnly`) bekapcsolásával csak a kiválasztott postafiókban megjelölt e-mailek indítanak futást:

- Egy e-mail megjelölése a következő lekérdezéskor indítja el a futását, függetlenül az e-mail korától.
- A már megjelöltként érkező e-mail (például egy szabály miatt) szintén indít futást.
- A trigger bekapcsolása előtt megjelölt e-mailek nem indítanak futást.
- Egy e-mail megjelölésének megszüntetése és újbóli megjelölése új futást indít. A jelölés befejezettként való megjelölése a megjelölés megszüntetésének számít.

Minden postafiókkal kombinálható: az **Inbox** és a **Flagged email only** együtt a postafiókban lévő jelölésekre reagál, az **All mail** pedig bárhol lévő jelölésekre. A trigger postafiókonként legfeljebb 1 000 megjelölt e-mailt követ.

## Aliasok

Ha címek vannak az **Only email sent to** mezőben (`outlookAliases`), egy e-mail csak akkor indít futást, ha ezek egyike szerepel a `To`, `Cc`, `Delivered-To`, `X-Original-To` vagy `X-Forwarded-To` címek között. Az egyeztetés figyelmen kívül hagyja a kis- és nagybetűket.

Használja a következőkhöz:

- egy Microsoft 365-álnév (a postafiók további címe), például `sales@contoso.com`,
- egy plusz-cím, például `me+invoices@contoso.com`. Egy plusz-cím csak önmagának felel meg.

## A futás elindulása után

| `outlookAfterAction` | Hatás az Outlookban |
|----------------------|-------------------|
| `none` | Semmi. Az e-mail úgy marad, ahogy van (alapértelmezett) |
| `markRead` | Olvasottként jelöli meg az e-mailt |
| `archive` | Az Archive mappába helyezi |
| `markReadAndArchive` | Mindkettőt |
| `delete` | A Deleted Items mappába helyezi, ahol visszaállítható marad |

A Heym akkor hajtja végre a műveletet, miután az e-mail futása elindult, függetlenül a futás eredményétől, akkor is, ha a futás emberi felülvizsgálatra vár, vagy egy másik [példányon](../reference/cluster.md) fut. Ha a futást egyáltalán nem sikerült elindítani, az e-mail érintetlen marad. Az Outlook által elutasított művelet (például **Archive** egy Archive mappával nem rendelkező postafiókon) naplózásra kerül, és a következő e-mail továbbra is fut. A Heym soha nem töröl levelet véglegesen.

## Trigger szemantika

- Az első lekérdezés rögzíti a postafiók állapotát, és **nem** játssza vissza a régebbi e-maileket.
- Minden új e-mail külön futást indít `trigger_source = "outlook"` értékkel, legfeljebb egyszer, több workerrel és több példánnyal rendelkező telepítéseken is.
- Az a levél, amely a fogadását követő 10 percen belül jelenik meg a postafiókban, továbbra is elindítja a futását.
- Egy lekérdezés legfeljebb 50 e-mailt dolgoz fel; a többi a következő lekérdezésben fut.
- A fiók, a postafiók, a mappa vagy a **Flagged email only** módosítása ismét rögzíti a postafiók állapotát futások indítása nélkül.
- A trigger kikapcsolása és újra bekapcsolása a postafiók akkori állapotából indul.

## Kimeneti mezők

Az `email` payload ugyanazokkal a mezőkkel rendelkezik, mint az [IMAP Trigger](./imap-trigger-node.md#output-fields) (`subject`, `from`, `fromAddresses`, `toAddresses`, `ccAddresses`, `replyToAddresses`, `text`, `html`, `attachments`, `headers`, `messageId`, `date`), az IMAP `uid` nélkül, valamint a következőkkel:

| Kifejezés | Leírás |
|------------|-------------|
| `$nodeLabel.email.id` | Outlook üzenetazonosító (ugyanaz marad, amikor az e-mail mappák között mozog) |
| `$nodeLabel.email.conversationId` | Outlook beszélgetésazonosító |
| `$nodeLabel.email.folderId` | Az e-mailt tartalmazó mappa azonosítója |
| `$nodeLabel.email.categories` | Az e-mail Outlook-kategóriái, például `["Red category"]` |
| `$nodeLabel.email.importance` | `low`, `normal` vagy `high` |
| `$nodeLabel.email.inferenceClassification` | `focused` vagy `other` |
| `$nodeLabel.email.flagged` | Meg van-e jelölve az e-mail |
| `$nodeLabel.email.isRead` | Olvasott volt-e az e-mail, amikor a lekérdezés látta |
| `$nodeLabel.email.webLink` | Hivatkozás, amely megnyitja az e-mailt az Outlook webes felületén |
| `$nodeLabel.email.snippet` | Az Outlook rövid előnézete a törzsről |
| `$nodeLabel.attachments` | Mellékletenként egy elem, az e-mail sorrendjében |
| `$nodeLabel.file_ids` | A mentett mellékletek Drive fájl-azonosítói; `[]`, ha a kapcsoló ki van kapcsolva |
| `$nodeLabel.triggered_at` | ISO időbélyeg a workflow végrehajtásához |

## Mellékletek a Heym Drive-ban

A **Download attachments to Drive** ugyanúgy működik, mint az [IMAP Trigger](./imap-trigger-node.md#attachments-in-heym-drive) esetében: ugyanazok az `attachments` elemezők és `skipped_reason` értékek, e-mailenként legfeljebb 10 melléklet, mindegyik a Drive fájlméret-korlátján belül. A Heym a futás során az Outlook-azonosítója alapján ismét lekéri az e-mailt, így egy, a futás utáni művelet által az Archive vagy a Deleted Items mappába helyezett e-mail is olvasható marad. Ezek a futások a [main példányon](../reference/cluster.md) maradnak, ahol a Drive-fájlok találhatók.

## Példa workflow-k

**Focused postafiók → összegzés → olvasottként jelölés**

```
outlookTrigger → llm → slack
```

- **Outlook Trigger** címke `supportOutlook`, Mailbox **Focused Inbox**, After the run starts: **Mark as read**
- **LLM** felhasználói üzenet: `"Summarize this email from $supportOutlook.email.from: $supportOutlook.email.text"`

**E-mail megjelölése → utókövetési feladat létrehozása**

```
outlookTrigger (Flagged email only) → agent → linear
```

- **Outlook Trigger** címke `flaggedOutlook`, Mailbox **Inbox**, **Flagged email only** bekapcsolva
- **Agent** felhasználói üzenet: `"Write a follow-up task for this email: $flaggedOutlook.email.subject $flaggedOutlook.email.text. Link: $flaggedOutlook.email.webLink"`

**Számla mappa → a PDF-ek beolvasása → archiválás**

```
outlookTrigger (Download attachments to Drive) → agent → dataTable
```

- **Outlook Trigger** címke `invoiceOutlook`, Mailbox **A folder…** `Inbox / Invoices`, **Mark as read and move to Archive**
- **Agent** felhasználói üzenet: `"Extract vendor, total and due date from these invoices: $invoiceOutlook.file_ids"`

## Megjegyzések

- A Gmailhez használja a [Gmail Trigger](./gmail-trigger-node.md), más e-mail-szolgáltatókhoz pedig az [IMAP Trigger](./imap-trigger-node.md) csomópontot. A Microsoft 365 már nem fogad el jelszavakat IMAP-on keresztül, ezért az Outlook-postafiókokhoz ezt a csomópontot részesítse előnyben.
- A trigger a bejelentkezett felhasználó saját postafiókját olvassa.
- A mellékletek tartalma soha nem kerül be a workflow bemenetébe vagy végrehajtási előzményeibe; csak a metaadatok.
- Egy olyan workflow, amely a `sent` postafiókot figyeli, és ugyanazon a fiókon keresztül küld e-mailt, önmagát indítja újra. Először szűrjön a címzettre vagy a tárgyra.

## Kapcsolódó

- [Triggerek](../reference/triggers.md): minden workflow belépési pont
- [Harmadik féltől származó integrációk](../reference/integrations.md#outlook-mail-oauth2): Outlook hitelesítési adat beállítása
- [Hitelesítési adatok megosztása](../reference/credentials-sharing.md#outlook-mailbox-access): mit tesz lehetővé egy Outlook hitelesítési adat megosztása
- [Outlook Send](./outlook-send-node.md): válaszolás ugyanarról az Outlook-postafiókból
- [E-mail küldése](./send-email-node.md): bejövő e-mailek megválaszolása vagy továbbítása SMTP-n keresztül
