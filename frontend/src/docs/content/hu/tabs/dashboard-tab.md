# Irányítópult

Az **Irányítópult** fül egy Grafana-stílusú felület, ahol diagram widgetekből álló rácsokat építhet. Minden widget a saját rejtett Heym workflow-jának kimenetéből renderelődik, így bármilyen adat, amelyet workflow-ban elő tud állítani — adatbázis-lekérdezések, API-hívások, RAG-keresések, LLM-kimenet — diagrammá alakítható. Több irányítópultot is fenntarthat, és mindegyiket megoszthatja személyekkel vagy csapatokkal.

<video src="/features/showcase/dashboard.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/dashboard.webm">▶ Watch Dashboard demo</a></p>

## Irányítópultok

Mindenki egy irányítópulttal kezd, amely az első megnyitáskor jön létre. A fül tetején található irányítópult-választóval válthat az irányítópultok között, a mellette lévő **+** gombbal pedig újat hozhat létre. A választó először a saját irányítópultjait listázza, majd az Önnel megosztottakat, amelyek annak a személynek a nevével vannak jelölve, aki megosztotta őket.

A fül újra megnyitja az utoljára használt irányítópultot, és a címsáv tartalmazza a nyitott irányítópultot (`?tab=dashboard&dashboard=<id>`), így egy hivatkozás pontosan azt az irányítópultot nyitja meg mindenki számára, aki hozzáfér.

A beállítások gomb (csak tulajdonosoknak) átnevezi az irányítópultot, beállítja, hogy milyen rekordokat fogad el [részletező oldalként](#detail-pages), kezeli a megosztást és törli azt. Az irányítópult törlése eltávolítja annak widgetjeit és azok workflow-jait. Mindig megmarad legalább egy saját irányítópultja, így az utolsó nem törölhető.

## Widgetek

A widget egyetlen diagram a rácson. Támogatott diagramtípusok:

- **Bar** (függőleges vagy vízszintes)
- **Line**
- **Area** (kitöltött trend, több sorozatot támogat)
- **Pie**
- **Table** (görgethető; kattintson egy oszlopfejlécre a növekvő sorrendhez, és kattintson újra a csökkenőhöz. Egy oszlop megjelenhet [állapotchipekként](../nodes/chart-output-node.md#status-chips), egy oszlop tartalmazhat [hivatkozásgombokat](../nodes/chart-output-node.md#link-buttons), amelyek új lapon nyitnak meg egy URL-t, a sorok pedig megnyithatnak egy [részletező oldalt](#reszletezo-oldalak))
- **Numeric** (egyetlen KPI-érték opcionális mértékegységgel)
- **Gauge** (egyetlen érték egy min–max tartományhoz viszonyítva, pl. egy százalék)
- **Scatter** (X/Y pontok korrelációs ábrázoláshoz)
- **Proportion** (egy sáv részekre osztva százalékos jelmagyarázattal, pl. nyelvi megoszlás)
- **Gantt** (feladatdátumok, befejezés és függőségek)
- **Entity relationships (DB)** (táblák, mezők, PK/FK kulcsok és kapcsolatok)
- **Bar gauge** (egy vízszintes gauge soronként piros→zöld színátmenettel és egy értékkel, pl. szabad lemezterület)
- **Text** (markdown üzenet, pl. egy állapotjelző megjegyzés, mint „Utolsó futtatás 19:47-kor"; támogatja az [interaktív jelölőnégyzeteket](../nodes/chart-output-node.md#interactive-task-lists), ha a markdown statikus, valamint a [kifejezett számozott listákat](../nodes/chart-output-node.md#numbered-lists) egyéni vagy csökkenő számozáshoz)
- **HTML** (saját HTML, CSS és JavaScript sandboxolt keretben. Az [Action kimenet](../nodes/chart-output-node.md#action-output) segítségével gombkattintást és JSON-adatokat küldhet a workflow-nak, és frissítheti a kártyát az eredménnyel.)
- **HITL** (az Ön függőben lévő emberi felülvizsgálatai. A fejléc `1/n pending` értéket mutat. A workflow neve megnyitja azt a futtatást a vásznon. Az **Approve**, a **Request changes** és a **Reject** gombok lezárják. A widget címe melletti előzmények ikon megnyitja azt a futtatást az előzmények párbeszédablakban ezen az oldalon. A widget nem használ upstream sorokat, és mindenki a saját sorát látja. Ehelyett megjelenítheti egyetlen Workflow ellenőrzéseit is mindazok számára, akik megnyithatják azt a Workflow-t; lásd: [HITL widgetek](#hitl-widgetek))

A diagramok mellett a **Run a workflow** widget közvetlenül az irányítópultról futtatja az egyik workflow-ját: egy ráhúzott fájlon, a bemeneti mezőivel vagy egy Run gombbal; lásd: [Futtató widgetek](#run-widgets).

Minden widget aszinkron módon tölti be az adatait a fül megnyitásakor, így az oldal reszponzív marad, amíg a diagramok feltöltődnek.

## Widget hozzáadása

1. Kattintson az **Add widget** gombra, adjon neki címet, és válasszon diagramtípust. A választó alatt a párbeszédablak egy példát rajzol az adott diagramtípusra mintaadatokkal, és megnevezi az elvárt sorokat, így összehasonlíthatja a típusokat, mielőtt bármit építene.
2. A widget megnyílik a workflow-szerkesztőben egy kezdő gráffal: egy [Set](../nodes/set-node.md) csomópont, amely előállítja a sorokat, összekapcsolva egy [Chart Output](../nodes/chart-output-node.md) csomóponttal. Cserélje le a Set csomópontot bármilyen adatforrásra. A **HITL** widget csak a Chart Output csomópont; a függőben lévő felülvizsgálatait olvassa, és nem igényel adatforrást.
3. Építse fel a workflow-t úgy, hogy a **Chart Output** csomópontot tápláló csomópont sorok tömbjét állítsa elő, majd konfigurálja a Chart Output csomópont mezőleképezését (címke mező, érték mező stb.).
4. Mentse el, térjen vissza az Irányítópult fülre, és a widget renderelődik.

Egy **Run a workflow** widget esetében válassza ki inkább a futtatandó workflow-t; a választó megmutatja, hogyan fogja a widget futtatni az egyes workflow-kat. A widget közvetlenül aul a rácsra kerül; nincs szükség új workflow építésére.

Kattintson duplán egy widgetre (vagy használja a szerkesztés gombját) a workflow újbóli megnyitásához bármikor. Használja a **Clone widget** lehetőséget a widget fejlécében a widget és a teljes workflow-jának duplikálásához. A másolat az eredeti alá kerül, és a **(Copy)** címkével van ellátva, így önállóan szerkesztheti.

## HITL widgetek

Egy új HITL widget minden olyan ellenőrzést megjelenít, amely a saját várólistájában várakozik. Ha csak egyetlen Workflow ellenőrzéseit szeretné megjeleníteni, nyissa meg a widget **Beállítások** paneljét:

1. A **Workflow** mezőben válassza ki a kívánt Workflow-t. A lista azokat a Workflow-kat tartalmazza, amelyeket Ön megnyithat – a sajátjait vagy az Önnel vagy csapatával megosztottakat –, és amelyek rendelkeznek egy személyre váró lépéssel: egy emberi ellenőrzést igénylő Agenttel, vagy egy Slack jóváhagyási, gomb- vagy űrlaplépéssel. A mellette lévő ikon megnyitja a Workflow-t egy új lapon.
2. Ha a Workflow pontosan egy ilyen lépéssel rendelkezik, az automatikusan kiválasztásra kerül. Ha több lépése is van, a **Select agent** listázza őket csomópontnév szerint, az **All agents** lehetőséggel az élen; a Slack-lépések **(Slack)** jelöléssel jelennek meg.
3. Mentse el. A fejlécben lévő `1/n pending` számláló csak ezeket az ellenőrzéseket számolja. Válassza a **Minden Workflow** lehetőséget, ha ismét a saját várólistáját szeretné látni.

Ugyanez a választási lehetőség elérhető a vásznon a Chart Output csomópont tulajdonságainál. A **Finomhangolás AI-val** is elvégezheti ezt („csak a számlajóváhagyásokat mutasd”), ahogyan egy új widget leírása is, amely megnevezi a Workflow-t. Minden módosítás egy Workflow-szerkesztés, így megjelenik az Edit History listában.

- **Ki látja az ellenőrzéseket.** Egy Workflow-ra szűrt widget megjeleníti annak ellenőrzéseit mindenkinek, aki megnyithatja a Workflow-t, és ők a widgetből jóváhagyhatják, módosítást kérhetnek vagy elutasíthatják, ahogyan a Workflow-t is futtathatnák. Egy szűretlen widget mindenkinek a saját várólistáját mutatja.
- **Ki látja a widgetet.** Aki nem nyithatja meg a kiválasztott Workflow-t, az egyáltalán nem látja a widgetet, még a vele megosztott dashboardon sem. Ha a dashboard tulajdonosa elveszíti a hozzáférést a Workflow-hoz, vagy azt törlik, a tulajdonos a „You no longer have access to the workflow this widget shows” üzenetet látja, és a **Beállítások** panelen választhat másikat.
- **Csak elérhető választások.** Az olyan Workflow-t, amelyet nem nyithat meg, a rendszer elutasítja a widget mentésekor, akár a beállításokból, a vászonról vagy az AI által kísérli meg a mentést.

## Részletező oldalak

Egy táblázat widget összekapcsolhatja sorait egy másik irányítópulttal, amely így részletező oldalként működik: egyetlen irányítópult, amely minden ügyfelet, számlát vagy jegyet kiszolgál.

1. Nyissa meg a táblázat widget **Settings** menüjét, és válassza ki az irányítópultot a **Row link** alatt.
2. Adja meg a **Record column** mezőt — azt az oszlopot, amelynek értéke azonosítja a sort (például `id`) —, és opcionálisan egy **Label column** mezőt, amely megnevezi azt (például `name`).
3. Mentse el. Egy sorra kattintva (vagy ráállva a fókusszal és megnyomva az Entert) megnyílik a hivatkozott irányítópult a `?record=<value>&label=<name>` paraméterekkel.

A részletező irányítópulton minden widget workflow-ja `$page.record` néven olvassa ki az értéket (lásd: [Chart Output](../nodes/chart-output-node.md#detail-pages-pagerecord)), az oldal pedig a rács felett megjeleníti a `Dashboard / <label>` feliratot egy gombbal a rekord törléséhez. A Vissza gomb visszavisz ahhoz a táblázathoz, ahonnan érkezett.

- **Ki nyithatja meg.** A sorok csak azon megtekintők számára kattinthatók, akik meg tudják nyitni a hivatkozott irányítópultot. Mások ugyanazt a táblázatot látják hivatkozások nélkül.
- **Rekordformátum.** A rekord az URL-ből származik, így a részletező irányítópult dönti el, mit fogad el. A beállításaiban a **Detail page records** az alábbiak egyike lehet: azonosítók (betűk, számjegyek, `-`, `_` és `.`, legfeljebb 128 karakter; ez az alapértelmezett), számok, UUID-k vagy e-mail-címek. Bármely más értéket a rendszer még a widget futtatása előtt elutasít, és a widgetek a „This page does not accept that record" üzenetet jelenítik meg.
- **Továbbra is a tulajdonos futtatása.** A részletező oldalon is az irányítópult tulajdonosaként futnak a widgetek. A készítőknek csak ott szabad átadniuk a `$page.record` értéket, ahol a csomópont escape-eli azt, lekérdezésszövegbe közvetlenül soha.
- **Gyorsítótárazás.** Minden widget rekordonként gyorsítótárazza a diagramját, a widgettel azonos élettartamig (TTL), és megtartja a legutóbb használt 50 rekordot.
- **Ellenőrzőlisták.** Egy szöveg-widget jelölőnégyzetének bejelölése egy részletes oldalon csak ahhoz a rekordhoz mentődik; a többi rekord és a rekord nélküli dashboard megtartja a sajátját (lásd [Interaktív feladatlisták](../nodes/chart-output-node.md#interactive-task-lists)).

## Futtató widgetek

A **Run a workflow** widget lefuttatja az egyik workflow-ját, és megjeleníti az eredményt: az állapotot, a futási időt és a kimeneteket. A megjelenített tartalom attól függ, mit vár a workflow:

- **Egy fájl.** Ha a workflow egy [File Upload Trigger](../nodes/file-upload-trigger-node.md) csomóponttal indul, húzzon rá egy fájlt (vagy kattintson a kiválasztáshoz), és a widget feltölti azt a trigger egyszer használatos feltöltési hivatkozásán keresztül. A widget megjeleníti a trigger által elfogadott fájltípusokat és méretet, a többit pedig még feltöltés előtt elutasítja. Ha a workflow egy Text Input csomóponttal is indul, a widget a mezőket a célterület mellett jeleníti meg: válasszon fájlt, töltse ki a mezőket, és a **Run** mindkettőt elküldi. Az értékek a widget által létrehozott feltöltési hivatkozással együtt utaznak, így egy megosztott feltöltési hivatkozás nem tudja beállítani őket.
- **Bemeneti mezők.** Ha a workflow egy Text Input csomóponttal indul, a widget megjeleníti annak mezőit az alapértelmezett értékekkel; a **Run** az Ön értékeivel futtatja a workflow-t. A workflow-ban nem szereplő mezők értékeit a rendszer eldobja.
- **Semmi.** A bemenet nélküli workflow egy **Run** gombot kap.

Az eredmény **Wrap** gombja a dobozon belül tördeli a hosszú kimeneti sorokat; kapcsolja ki a kimenet JSON-elrendezésének olvasásához.

- Bárki, aki meg tudja nyitni az irányítópultot, futtathatja a widgetet, ahogyan bárki frissíthet egy diagramot is. A workflow-hoz való hozzáférés az irányítópult tulajdonosáé: a widget hozzáadásához olyan workflow szükséges, amelyet Ön és a tulajdonos is futtathat, maga a futtatás pedig a workflow tulajdonosának hitelesítési adatait használja, mint bármely feltöltési hivatkozás.
- Az eredmény addig marad a képernyőjén, amíg el nem hagyja az oldalt; más megtekintők nem látják az Ön fájljait, értékeit vagy eredményeit. A futtatás a végrehajtási előzményekben `dashboard` triggerrel jelenik meg.
- Az irányítópult megosztása soha nem ad hozzáférést magához a workflow-hoz. Az **Edit workflow** megnyitja azt azoknak, akiknek már van hozzáférésük, a **Fine-tune with AI** pedig nem érhető el.
- A fájlos futtatások a fő példányon hajtódnak végre, ahol a feltöltött fájlok tárolódnak, ahogyan minden File Upload Trigger futtatás is.

## Widget létrehozása AI-val

Kattintson az **AI** gombra, írja le a kívánt metrikát (például „workflow sikerességi arány az elmúlt 30 napban sávdiagramként"), és válasszon egy LLM hitelesítési adatot és modellt. A Heym létrehoz egy teljes widget-workflow-t, amely egy Chart Output csomópontban végződik, és hozzáadja a rácshoz. A diagramtípusonkénti példa promptokért lásd a [Chart Output](../nodes/chart-output-node.md#example-ai-prompts) részt.

A widget rövid, egy vagy két szóból álló címet kap az Ön kérésének nyelvén, például „Nyitott ügyek”. A cím soha nem tartalmazza egy adattábla azonosítóját; ha a modell egy egész mondattal nevezi el a widgetet, a Heym annak első szavait tartja meg.

A widget-API AI nélkül is képes létrehozni egy **számlálókártyát**: egy `text` widget egy adattáblán (`data_table_id`), a `count_column` és `count_value` paraméterekkel megjeleníti, hány sor rendelkezik az adott értékkel; a widget címe az értéket nevezi meg. A Heym Work az adattáblából létrehozott oldalakat állapotonként egy-egy számlálókártyával vezeti be.

Használja egy widget **Fine-tune with AI** gombját egy meglévő widget új utasítással történő módosításához. Minden AI finomhangolás pillanatképet készít az előző workflow-ról a widget **Edit History** részébe, így a workflow-szerkesztőből áttekintheti vagy visszaállíthatja a változtatásokat.

## Chatből és MCP-ből

A [Chat](./chat-tab.md), valamint az MCP-kliensek a [`heym_chat` eszközön](./mcp-tab.md) keresztül képesek olvasni a dashboardjait, widgeteket hozzáadni, átnevezni vagy törölni, és elrendezni a dashboard elrendezését. A Heym Work minden dashboardot oldalként jelenít meg, így ugyanazok a válaszok lefedik az oldalait is.

- **Milyen dashboardok léteznek és mi található rajtuk.** Kérdezze meg: "milyen dashboardjaim vannak?", "mi található az Értékesítés dashboardon?" vagy "melyik dashboardon van a bevételi workflow?". A Chat felsorolja a saját és a megosztott dashboardokat a hozzáférési jogosultságokkal és hivatkozásokkal, valamint a rajtuk lévő összes widgettel: cím, diagramtípus és a mögöttes workflow. Egy [HITL widget](#hitl-widgets), amely olyan workflow-ra van szűrve, amelyet nem tud megnyitni, rejtve marad, ahogy a dashboardon is.
- **Új widget.** Kérje ezt: "adj hozzá egy nyitott esetek diagramot állapot szerint az Értékesítés dashboardhoz". A Chat először elhelyez egy üres widgetet a dashboardon, majd megírja a widget saját workflow-ját, tesztfuttatásokat végez és kijavítja a hibákat, amíg egy futtatás sikeres nem lesz, ugyanúgy, ahogyan a [workflow-kat készíti](./chat-tab.md#workflow-k-letrehozasa). Nem marad különálló workflow, és minden mentés megjelenik a widget Edit Historyjában. A widget címe és diagramtípusa követi azt, amit a Chat elment.
- **Meglévő workflow.** Kérje ezt: "helyezd el a bevételi workflow-t az Értékesítés dashboardon". Egy olyan workflow, amely egy Chart Output csomópontban végződik, diagramwidgetté válik a workflow saját másolatával, így a widget későbbi módosításai soha nem érintik az eredetit. Egy trigger vagy input csomópontot tartalmazó workflow nem válhat diagramwidgetté. Minden más workflow [futtatási widgetté](#run-widgets) válik, amelyhez szintén olyan workflow szükséges, amelyet a dashboard tulajdonosa futtathat.
- **Widget átnevezése vagy törlése.** Kérje ezt: "nevezd át a Bevétel widgetet Értékesítésre" vagy "töröld a Nyitott esetek widgetet". A diagramwidget workflow-ja is felveszi az új nevet; a futtatási widget workflow-ja megtartja a sajátját. Egy diagramwidget törlése a workflow-ját is törli vele együtt, ahogy a widget törlés gombja teszi; a futtatási widget workflow-ja megmarad. A Chat csak azt a widgetet törli, amelyet kifejezetten kért, és először pontosítást kér, ha szavai több widgetre is illeszkednek.
- **Rendezés.** Kérje ezt: "rendezd el az Értékesítés dashboardot" vagy "add hozzá ezt a három widgetet és rendezd el". A Chat sorrendjükben rendezi el a látható widgeteket, ahogyan a **Rendezés** gomb teszi: véletlenszerű két vagy három elemű sorok, így az újbóli kérés más elrendezést eredményez. Kérjen megadott számot soronként ("hármat soronként"), hogy ekkora sorokat kapjon. Ez elrendezi a dashboardot a Heymben; a Heym Work megtartja az oldal saját elrendezését, amelyet az oldal saját **Rendezés** gombja módosít.

Az új widgetek a dashboard meglévő widgetjei alá kerülnek, és mint minden widget, a dashboard tulajdonosának jogkörében futnak. A hozzáadás, átnevezés, törlés és rendezés írási hozzáférést igényel a dashboardhoz. Egy új widget létrehozásához olyan csevegésre van szükség, amely képes workflow-kat építeni: a Chat fülre, a Heym Work Chat szerkesztőknek felületre és a `heym_chat` eszközre.

## Az elrendezés szerkesztése

Kapcsolja be az **Edit** módot a szerkesztési módba lépéshez, ahol widgeteket húzhat és méretezhet egy 12 oszlopos rácson. Az elrendezés módosításai automatikusan mentődnek. A widget címek soron belül szerkeszthetők a widget fejlécéből.

## Gyorsítótárazás és frissítés

Minden widget a szerveren gyorsítótárazza az utoljára kiszámított adatait egy konfigurálható élettartamra (TTL). Amíg a gyorsítótár friss, az irányítópult újbóli megnyitása a tárolt eredményt szolgálja ki a workflow újbóli futtatása helyett. A gyorsítótár minden alkalommal helyben cserélődik, amikor az adatok újraszámításra kerülnek (egy gyorsítótár widgetenként, plusz egy rekordonként a [részletező oldalon](#detail-pages)), és automatikusan érvénytelenítődik, amikor szerkeszti a widget workflow-ját.

Használja egy widget **Refresh** gombját (vagy az eszköztár **Refresh** gombját) a gyorsítótár megkerüléséhez és az azonnali újraszámításhoz.
## Megosztás

A tulajdonosok a beállításokból osztják meg az irányítópultot, egyes felhasználókkal (e-mail cím alapján) vagy bármely [csapattal](teams-tab.md), amelyhez tartoznak. Minden megosztás **Olvasás** vagy **Írás**; ha valakinek egyszerre van személyes és csapatmegosztása is, a erősebb érvényesül.

| Művelet | Tulajdonos | Írás | Olvasás |
|--------|:-----:|:-----:|:----:|
| Widgetek megtekintése, frissítése, automatikus frissítés használata | ✓ | ✓ | ✓ |
| Részletező oldalak megnyitása, futtató widgetek indítása | ✓ | ✓ | ✓ |
| Widgetek hozzáadása, klónozása, törlése, átnevezése és átméretezése; AI-generálás és finomhangolás; ellenőrzőlista-elemek bejelölése | ✓ | ✓ | |
| Egy widget workflow-jának megnyitása a szerkesztőben | ✓ | ✓ | |
| Az irányítópult átnevezése vagy törlése, rekordformátumának beállítása, a megosztás kezelése | ✓ | | |

**A widgetek mindig az irányítópult tulajdonosaként futnak.** Függetlenül attól, hogy ki nézi, a widget a tulajdonos hitelesítési adatait és globális változóit használja, és a futtatásai a tulajdonos futtatási előzményeiben és nyomaiban jelennek meg. A csapattársak így ugyanazokat az adatokat látják anélkül, hogy hozzáférnének a mögöttük lévő fiókokhoz, és minden néző ugyanazt az egy gyorsítótárazott eredményt kapja widgetenként. Azok a widgetek, amelyeket egy írás jogosultságú közreműködő ad hozzá vagy klónoz, szintén a tulajdonoshoz tartoznak.

Emiatt az **Írás** ugyanolyan bizalmat igényel, mint egy workflow szerkesztésre való megosztása: az írás jogosultsággal rendelkező közreműködő megváltoztathatja, mi fut az Ön hitelesítési adataival. Csak olyan személyeknek adjon írás jogosultságot, akiknek megengedné, hogy szerkesszék a workflow-jait. Az a tesztfuttatás, amelyet egy közreműködő a workflow-szerkesztőből indít, a saját hitelesítési adatait használja, mint bármely megosztott workflow esetében; csak maga az irányítópult fut a tulajdonosként. Az **Olvasás** nem biztosít hozzáférést a widgetek workflow-jaihoz, és a csak olvasási jogosultságú nézők magát a diagramot kapják meg, de a mögötte lévő csomópontonkénti futtatási részleteket nem.

Egy megosztás eltávolítása vagy írásról olvasásra való csökkentése azonnal életbe lép.

## Kapcsolódó

- [Chart Output csomópont](../nodes/chart-output-node.md)
- [Analytics lap](analytics-tab.md) — beépített futtatási metrikák (a felhasználók által épített irányítópultoktól eltérően)

## Ütemezések és adatbázis-diagramok

Válassza a **Gantt** lehetőséget a Widget hozzáadása menüben a feladatok időbeli megjelenítéséhez befejezési és függőségi kapcsolatokkal, vagy az **Entity relationships (DB)** lehetőséget a táblák, mezők és kapcsolataik feltérképezéséhez. Mindkét típus a [Chart Output csomópontot](../nodes/chart-output-node.md#gantt-schedules) használja, és a Heym Work oldalakon is elérhető. Amikor a Work widgeteket javasol egy ütemezéshez vagy adatbázissémához, előnézeteket rajzol a javasolt feladatokból vagy entitásokból.

After a fine-tune, or a change Chat made, the widget shows **Revert previous** (an undo arrow). It puts the widget back as it was before that change. The button stays until you reload the page, revert, or the widget changes again. When the widget's workflow was saved after the change, Heym refuses the revert and says so, so a later edit is never overwritten; restore an older version from the workflow's Edit History instead.
