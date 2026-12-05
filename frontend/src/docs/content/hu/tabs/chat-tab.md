# Chat fül

A **Chat** fül közvetlen LLM chat felületet biztosít. Használja modellek tesztelésére, kérdések feltevésére, meglévő workflow-k futtatására vagy új workflow létrehozására természetes nyelvű kérés alapján.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Chat demó megtekintése</a></p>

## Beállítás

1. Válasszon egy [hitelesítési adatot](./credentials-tab.md) (API kulcs az OpenAI-hoz, Google-höz stb.)
2. Válasszon egy modellt a legördülő menüből (a modellek a kiválasztott hitelesítési adatból töltődnek be)
3. Kezdjen el gépelni üzenetek küldéséhez

Beszélgetést a [Workflow-k fül](./workflows-tab.md) chat mezőjéből is indíthat. Ez elküldi az első üzenetét, és itt megnyitja az új beszélgetést, ahol a válasz már streamel.

## Funkciók

- **Globális változók kontextus** – A [Globális változók](../reference/global-variables.md) elérhetők az LLM számára, így kérdezhet vagy hivatkozhat a tárolt értékekre
- **Workspace sablon kontextus** – A workspace-ben megosztott workflow- és csomópont-sablonok kontextusként szerepelnek, így a Chat válaszolni tud az elérhető sablonokkal kapcsolatos kérdésekre
- **Hosszan futó ügynök** – A Chat a háttérben akkor is dolgozik, ha a böngésző bezárul, így egy másik eszközről visszatérve ugyanazt a beszélgetést folytathatja
- **Workflow létrehozás** – Kérje meg a Chatet workflow létrehozására vagy beállítására; ugyanazt a Workflow AI Builder motort használja, mint a szerkesztő asszisztense, hogy létrehozza és mentse a workflow-t
- **Kanban feladat létrehozás** – Kérje természetes módon egy feladat hozzáadását vagy kártya létrehozását. A Chat a kért tábla első oszlopához adja hozzá; ha több táblája van, és nem nevez meg egyet, a Chat táblaválasztót jelenít meg a kártya létrehozása előtt
- **Sorba állított utánkövetések** – Küldjön további üzeneteket, miközben egy válasz streamel. A sorba állított üzenetek megmaradnak, szerkeszthetők vagy törölhetők az indulás előtt, és az aktív válasz után sorrendben futnak le
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Tervezési szünetek** – Amikor a Chatnek tervezési részletekre van szüksége, tisztázó kérdéseket tesz fel, és szünetelteti a sorba állított utánkövetéseket, amíg Ön nem válaszol. A tervezési válasz befejezése után a sorba állított üzenetek folytatódnak
- **Hitelesítési adatok** – Amikor a Chat által létrehozott vagy szerkesztett workflow-hoz hitelesítési adat szükséges, a Chat megkérdezi, melyiket használja, felajánlja egy új létrehozását a beszélgetésben, vagy hagyja, hogy nélküle folytassa. Azt is kérheti a Chattől, hogy hozzon létre hitelesítési adatot, vagy frissítsen egy Ön által birtokoltat; ez megnyitja a hitelesítési adat űrlapját a beszélgetésben. A modell a hitelesítési adat nevét és típusát látja, az értékeit soha, mind a saját, mind a megosztott hitelesítési adatok esetén. A Chat által hozzáadott LLM- és Agent-csomópontok a chathoz kiválasztott hitelesítési adattal és modellel futnak, beleértve a megosztott hitelesítési adatokat is; amikor a Chat workflow-t szerkeszt, a meglévő LLM- és Agent-csomópontok megtartják hitelesítési adatukat és modelljüket. Lásd: [AI asszisztens › Hitelesítési adatok](../reference/ai-assistant.md#credentials)
- **Dashboards** – Kérdezze meg, milyen [dashboards](./dashboard-tab.md) felületei vannak, mi található az egyiken, vagy melyik dashboardon van egy workflow. Kérje meg a Chatet, hogy adjon hozzá egy új widgetet egy dashboardhoz (elhelyez ott egy üres widgetet, majd felépíti és teszteli annak workflow-ját), helyezzen el egy meglévő workflow-t egy dashboardon widgetként, nevezzen át vagy töröljön egy widgetet, vagy rendezze el egy dashboard elrendezését. A Heym Work ezeket a dashboardokat jeleníti meg oldalaiként. Lásd [Dashboard › Chatből és MCP-ből](./dashboard-tab.md#chatböl-és-mcp-böl)
- **Adattáblák** – Amikor a Chat által létrehozott vagy szerkesztett workflow rekordokat tárol, a Chat megkérdezi, melyik [adattáblát](./datatable-tab.md) használja, vagy felajánlja egy új létrehozását a szükséges oszlopokkal. Képes megvizsgálni a sorokat, oszlopokat hozzáadni vagy eltávolítani, valamint közvetlenül sorokat beszúrni, frissíteni vagy törölni az Ön tulajdonában lévő vagy írható táblákban. Adjon meg egy táblanevet vagy DataTable-linket. Az oszlopok eltávolítása és az összes sor törlése megerősítést kér; az oszlopok hozzáadása megőrzi a meglévő adatokat. Lásd [AI-asszisztens › Adattáblák](../reference/ai-assistant.md#data-tables)
- **Agentmemória** – Kérje meg a Chatet, hogy adjon jegyzeteket, tényeket vagy egy dokumentumot egy agent memóriájához, például „add hozzá ezeket a terméktényeket a támogató agent memóriájához”. Az agent saját modellje entitásokat és kapcsolatokat nyer ki a [perzisztens memóriagráfjába](../reference/agent-persistent-memory.md#chatek-és-mcp), beszúrásonként legfeljebb 24 000 karaktert. Ha a szöveg megadása nélkül kérdezi, a Chat szabadszöveges kérdésben kéri azt. Ha az agent perzisztens memóriája ki van kapcsolva, a beszúrás normál mentésként bekapcsolja
- **Tudásbázisok** – Tegyen fel egy kérdést, amelyre a dokumentumai válaszolnak, például „mit mond a visszatérítési szabályzatunk a digitális termékekről?”, és a Chat a workflow futtatása előtt megkeresi azokat a [vector store-okat](./vectorstores-tab.md#chatból-és-mcp-ből), amelyek neve vagy leírása illik, majd a megfelelő részekből válaszol, megnevezve a felhasznált dokumentumokat. A saját és a közvetlenül vagy csapaton keresztül megosztott store-okban ugyanúgy keres, mint a Vector Stores lap keresése. Azt is megkérdezheti, milyen tudásbázisai vannak, vagy milyen dokumentumok vannak egyben. A jó leírás minden store-nál segít a Chatnek a megfelelőt választani. Lásd [Vector Stores › Chatból és MCP-ből](./vectorstores-tab.md#chatból-és-mcp-ből)
- **Streamelő válaszok** – A modell kimenetének megtekintése streamelés közben
- **Válasz leállítása** – Az aktuális streamelő válasz bármikor megszakítható; a leállítás az adott beszélgetés sorba állított üzeneteit is törli
- **Markdown megjelenítés** – A válaszok támogatják a markdown formázást, beleértve a beágyazott képeket is
- **Kép megjelenítés** – A válaszokba ágyazott képek (pl. LLM képgenerálásból) beágyazottan jelennek meg; kattintson bármely képre a teljes képernyős megtekintéshez. A teljes képernyős nézet bezárásához nyomja meg az **Esc** billentyűt vagy a vissza gombot (mobilon)
- **Üzenetidők** – Minden üzenet alatt látható az elküldés vagy a válasz megérkezésének ideje a böngésző időzónája és nyelve szerint, például `14:32`, `Tegnap 14:32` vagy `nov. 27. 14:32`. A válasz azt is mutatja, mennyi ideig tartott az üzenete után, például `14:33 · 48s`. Vigye az egeret egy idő fölé a teljes dátum másodpercekkel és időzónával való megtekintéséhez. A Heym Work Chatje ugyanezeket az időket mutatja
- **Üzenetek másolása** – Bármely üzenet vágólapra másolása
- **Chat törlése** – Új beszélgetés indítása
- **Hangbevitel** – Használja a mikrofon gombot beszédfelismeréshez (böngésző által támogatott). Amikor a felvétel leáll, a Heym könnyedén megtisztíthatja az átiratot, mielőtt elküldi
- **Ütemezett workflow-k** – Kérdezze meg, mikor futnak a cron workflow-k (ma, ezen a héten, ebben a hónapban vagy egyéni dátumtartományban). Az asszisztens ugyanazokat az ütemezési adatokat használja, mint az [Ütemezések](./scheduled-tab.md) fül, és az eredményeket korlátozhatja az Ön által birtokolt workflow-kra, vagy az Önnel megosztottakat is belefoglalhatja
- **Workflow futtatási előzmények** – Kérdezzen egy workflow-ról ("hányszor futott le a napi jelentés?", "sikertelen volt?", "mikor futott utoljára?"). A Chat az azonosítója alapján keresi ki a workflow-t, és a futtatási számából, állapot szerinti bontásából, első és utolsó futtatási idejéből, valamint átlagos időtartamából válaszol. Kérdezze meg, miért hibázott egy futtatás, vagy mit adott vissza, és a Chat megnyitja azt az egyetlen futtatást, hogy elolvassa annak bemeneteit, kimeneteit és csomópontonkénti hibáit
- **Hol hiúsulnak meg a futtatások és miért lassúak** – Kérdezze meg, hol hiúsulnak meg a workflow-k vagy miért lassúak, és a Chat megnevezi a legtöbbet futott, a legtöbbet hibázott és a leglassabb workflow-kat, valamint azokat a csomóponttípusokat, amelyek a legtöbb időt veszik igénybe (hívásonkénti átlag és összesen), a legtöbbet hibáznak és a legtöbbször futnak – ugyanazokat a számokat, mint az [Analytics](./analytics-tab.md) fülön. A csomóponttípusokat a csomópont-analitikát bevezető kiadástól kezdődően számoljuk. Érdeklődhet az elmúlt 1 óra, 3 vagy 6 óra, 24 óra, 7 vagy 30 nap vagy a teljes időszak felől; az órás ablakok egész órakor kezdődnek, így „az elmúlt óra” 15:20-kor a 14:00-tól mostanáig tartó időszakot fedi le.
- **Élő futtatási állapot** – Kérdezze meg, mi fut éppen most, és a Chat a számmal, a workflow-nevekkel, az egyes futtatások időtartamával, az aktuális csomóponttal és egy közvetlen hivatkozással válaszol az élő futtatásra
## Chat használata MCP-kliensből

A Chat-motor a böngészőn kívülről is elérhető. Kapcsolja be a **Heym Agent** eszközt az [MCP / A2A fülön](./mcp-tab.md), és az MCP-kliensek (Claude, Cursor és bármilyen más MCP-kompatibilis eszköz) egyetlen `heym_chat` eszközt kapnak, amely ugyanezt a motort futtatja annak minden képességével. Jelölje be az **A2A engedélyezése** opciót is, így más ügynökök feladatokat küldhetnek neki az [A2A](../reference/a2a.md) protokollon keresztül; ezek a beszélgetések hálózati ikont jelenítenek meg a listában. Egy workflow is küldhet üzenetet ennek a motornak a [Heym node](../nodes/heym-node.md) **Send Chat Message** műveletével; ezek a beszélgetések workflow-ikont mutatnak.

Ezek a beszélgetések e lap előzményeibe kerülnek, és a beszélgetéslistában egy dugasz ikon jelöli őket. Nyisson meg egyet, hogy elolvassa, mit kért a kliens, lássa az általa kiváltott eszközkártyákat, és Ön is folytathassa a beszélgetést. A tisztázó kérdés megválaszolása ugyanúgy működik, akár innen, akár egy MCP-kliensből indult a kör.

MCP-n keresztül a Chat nem listázza, nem választja ki és nem hozza létre a hitelesítési adatokat. Az általa épített workflow-k üresen hagyják a hitelesítési adatok mezőit, és a válasz megnevezi azokat a csomópontokat, amelyekhez hitelesítési adat szükséges, így Ön beállíthatja azokat a szerkesztőben.

Az adattáblák MCP-n keresztül is működnek: a Chat közvetlenül szerkesztheti az oszlopokat és sorokat, táblákat hozhat létre és köthet be a workflow-kba. A táblákkal kapcsolatos kérdések és a törlési megerősítések szövegként érkeznek meg az eredményben; válaszoljon ugyanazzal a `conversation_id` azonosítóval.

A tudásbázisok MCP-n keresztül is működnek: tegyen fel a `heym_chat`-nek egy kérdést, amelyre a dokumentumai válaszolnak, és az megkeresi a megfelelő tudásbázisokat, majd válaszol a válasszal és a forrásdokumentumokkal.

Az agentmemória MCP-n keresztül is működik. Ha hiányzik a beszúrandó szöveg, az MCP űrlap-elicitációt támogató kliens szabadszöveges mezőben kéri; más kliensek az eredményben kapják meg a kérdést. Lásd [MCP lap › Agentmemória](./mcp-tab.md#agentmemória).

## Kontextuslimit

A chat legfeljebb 25 legutóbbi üzenetet tart a kontextusban. A régebbi üzenetek levágásra kerülnek, hogy a modell korlátain belül maradjon.

## Workflow-k létrehozása

Amikor arra kéri a Chatet, hogy hozzon létre, építsen, generáljon vagy állítson be egy workflow-t, az létrehoz egy új, mentett workflow-t egy generált névvel és leírással. A válasz tartalmazza a generált csomópontok és élek írásvédett vászon-előnézetét, valamint egy **Open workflow** hivatkozást, amely új böngészőlapon nyitja meg a workflow-szerkesztőt. Az előnézeti kártya **Run** gombját akkor használja, amikor végre szeretné hajtani a workflow-t.

Az ugyanabban a chatben adott utólagos visszajelzés azt a workflow-t szerkeszti, ahelyett hogy újat hozna létre. Ha például a Chat létrehozott egy workflow-t, mondhatja, hogy „add an approval step", „change the output format" vagy „şöyle yap", és a Chat frissíti a mentett workflow-t, valamint újratölti az előnézetet.

Ez azokra a kérésekre a legalkalmasabb, amelyeknél a munkát újrafelhasználható automatizálásként szeretné elvégezni, nem csupán egyszeri válaszként.

## Kanban-feladatok létrehozása

Kérje a Chatet közönséges nyelven, például: „Add a task called Fix login bug" vagy
„Create a new card Update documentation on the Launch board." Ugyanabban a kérésben
leírást is megadhat. A Chat mindig a kiválasztott tábla első oszlopában hozza létre a kártyát.

Ha a munkaterületén több tábla van, és nem jelöl meg egyet, a Chat szünetel egy
egyszerű választásos táblaválasztóval. Válasszon ki egy táblát a kártya létrehozásának befejezéséhez. Nem szükséges
slash-parancs vagy különleges üzenetformátum.

## Kérdések a Heym Workről

Ha a [Heym Work](../reference/heym-work.md) csatlakoztatva van, a Chat az Ön nevében válaszolhat belőle. Kérdezzen közönséges nyelven, például „hány flow-m van, és hogyan futottak legutóbb?”, „mi van a világom Orders sarkában?”, „hány skillem van, és melyek vannak megosztva velem?”, „mit talált a legutóbbi Discover-keresésem?” vagy „indíts Discover-keresést egy számlákat olvasó skillre”.

| Arról kérdez | A Chat ezzel válaszol |
|---------------|-------------------|
| **World** | Ipari világa sarkai, mindegyik mögött a megfelelő adattáblával vagy workflow-kkal. Egy sarok táblázatának soraihoz a Chat ezt az [adattáblát](./datatable-tab.md) olvassa a Heymben, így a Heym újra ellenőrzi a hozzáférését. |
| **Flows** | Hány flow-m van (mind aktívnak számít, mert mindegyik trigger aktív), az egyes flow-k triggere, lépései és utolsó futása. Egy éppen futó flownál a Chat [azt kérdezi, mi fut](#annak-megkérdezése-mi-fut). |
| **Skills** | Hány skillem van, mennyi a sajátom és mennyi van megosztva velem, a mappánkénti szám, és egy skill részletei: a `SKILL.md`-je, a fájljai és amit a Discover mondott róla. |
| **Discover** | Legutóbbi keresései és hogy mit talált mindegyik, valamint egy új keresés linkből vagy leírásból. A keresés a háttérben fut a Heym Workben; kérdezzen rá újra az eredmények elolvasásához, és importáljon egy eredményt a Heym Work Discover képernyőjén. |
| **Documentation** | A Heym Work saját cikkei, a Heym Workre mutató hivatkozásokkal. |

A Heym Work az Ön Heym Work-szerepét alkalmazza, ugyanúgy, mint a képernyőin: a Viewer kérdezhet a világról és a dokumentációról, a Flows, Skills és Discover pedig Editor vagy Owner szerepet igényel. Aki nem tagja a Heym Worknek, vagy amelynek telepítésében a licenc nem aktív, csak a Heym Work dokumentációjában kereshet. Egy deaktivált Heym-fiók semmit nem kap. Ha a Heym Work nem válaszol, a Chat ezt mondja ki találgatás helyett.

## Annak megkérdezése, mi fut

Kérdezzen közönséges nyelven — „what is running?", „how many workflows are active right now?",
„which node is the nightly report on?" —, és a Chat beszámol az élő képről:

- **Hány** végrehajtás van folyamatban, futóra és emberi felülvizsgálatra váróra bontva
- **Mely workflow-khoz** tartoznak, név szerint
- **Mennyi ideje** tart már az egyes futtatások (például `1m 35s`, `3h 25m`)
- **Melyik csomópont** hajtódik végre éppen, a vászon-címkéje szerint, valamint az utolsó befejezett csomópont
- **Egy hivatkozás** minden élő futtatáshoz, amely megnyitja a vásznat az adott végrehajtás visszajátszásával

A [Human-in-the-Loop](../reference/human-in-the-loop.md) vagy Codex-felülvizsgálat miatt szüneteltetett futtatások
Önre váróként jelennek meg, nem futóként. Ez ugyanaz az adat, mint a fejlécben lévő aktív futtatások jelvénye,
így a Chat és a jelvény soha nem mond ellent egymásnak. A már befejezett futtatásokhoz kérdezzen rá a legutóbbi végrehajtásokra
— az az [Execution History](../reference/execution-history.md) adatait olvassa.

## Kérdések egy futásról

Válasszon ki egy Workflow-futást az [Execution History](../reference/execution-history.md#ask-ai) párbeszédpanelen, a szerkesztőben vagy az All History felületén, és kattintson a **Kérdezze az AI-t** gombra a párbeszédpanel címe mellett. A Chat egy új beszélgetést nyit meg, két chippel az üzenetmező felett:

- **Workflow:** a Workflow neve
- **Execution:** a kiválasztott futás azonosítójának első karakterei

Távolítson el egy chipet a **×** gombbal a kihagyásához. Ezután tegye fel a kérdését, például „miért tartott ilyen sokáig ez a futás?”, „mi hibásodott meg itt?” vagy „tudja javítani?”. A megmaradt chipek a teljes azonosítókkal lesznek csatolva az üzenethez, így a Chat közvetlenül a futás bemeneteit, kimeneteit és csomópontonkénti nyomkövetését olvassa a Workflow keresése helyett. A Workflow javításához a Chat elmenti, teszteli és ellenőrzi a módosítást a [Workflows létrehozása](#workflows-letrehozasa) részben leírtak szerint.

Az elküldött üzenet a chipeket a kérdése alatt jeleníti meg. Ezek csak az adott üzenethez tartoznak; az ugyanabban a beszélgetésben feltett további kérdések megőrzik az előzményekből származó környezetet.

## Riasztásokra vonatkozó kérdések

A Chat válaszolni tud az Ön által meghatározott [riasztásokkal](./alerts-tab.md) kapcsolatos kérdésekre:

- **Mi létezik** — „what alerts do I have?", „is there an alert on the invoice workflow?",
  „which alerts are firing right now?"
- **Hogyan van beállítva egy** — „what is the threshold on the cost alert?", „how is that configured?"
- **Miért és mikor aktiválódott** — „why did the cost alert fire?", „when did this last trigger?"

Egy „miért aktiválódott" kérdésnél a Chat elolvassa az aktiválási rekordot, és idézi a ténylegesen megfigyelt
értéket, a küszöbértéket és a kiértékelt pontos időablakot, valamint a hozzájáruló részleteket:
a hibás végrehajtás-azonosítókat és hibaüzeneteket a hiba-riasztásokhoz, a modellenkénti költést a költség-riasztásokhoz, vagy
a trigger-forrás szerinti bontást a végrehajtásszám-riasztásokhoz. Azt jelenti, ami az aktiválódás pillanatában igaz volt, ahelyett hogy újraszámolná az időablakot, mert az időablak eltelt, és egy friss számítás más eredményt adhat.

## Felhasználói szabályok

A [User Rules](../reference/user-settings.md) (a Settingsben beállítva) automatikusan bekerülnek minden Chat-beszélgetésbe rendszerszintű utasításként. Állítsa be egyszer, hogy állandó preferenciákat alkalmazzon minden chat-kérésre.

## Munka az Értékelésekkel

A Chat képes létrehozni, módosítani és futtatni az [Evals](./evals-tab.md) felületén található csomagokat, mind a prompt-csomagokat, mind az ügynökcsomagokat:

- **Prompt-csomag**: „hozz létre egy prompt-csomagot az ügyfélszolgálati válaszpromptomhoz 8 tesztesettel, és hasonlítsd össze a gpt-4o modellt a gpt-4.1-mini modellel”. A Chat megírja a teszteseteket a várt válaszokkal, kiválasztja a pontozási módszert, és elmenti a csomagot.
  - A csomag létrehozása előtt tisztázza, melyik LLM hitelesítési adatot és modelleket kell használni. Pontosan egy LLM hitelesítési adat esetén azt használja, és ezt jelzi is; ellenkező esetben megkérdezi.
  - LLM-as-Judge pontozás esetén azt is megkérdezi, hogy egy külön bíráló értékelje-e a válaszokat.
- **Ügynökcsomag**: „ellenőrizd, hogy a támogatási ügynököm mindig keres-e a dokumentációban, és soha nem küld-e e-mailt”. A Chat megkeresi az ügynököt, és elmenti az eszközellenőrzéseket és a küszöbértékeket. Kérésre futtatja a workflow-t, minden futtatáshoz eltérő bemenetet generálva.
  - Az ügynökcsomagok futtatásai valódi workflow-futtatások, így azok mellékhatásai ténylegesen bekövetkeznek. A Chat közli, hány futtatást indít el.
- **Baseline**: A Chat háromféleképpen tud dolgozni egy ügynök bázisvonalával:
  - Jelenti azt az ügynök legutóbbi futtatásaiból.
  - Felépíti az általa indított futtatásokból („futtasd le 5-ször, és használd azt bázisvonalként”).
  - Eltárolja az Ön által megadott számokat („állítsd a bázisvonalat 3 másodperc p95-re és futtatásonként 0,01 $-ra”).
- **Futtatások**: A Chat legfeljebb egy percet vár a futtatásra, majd közli az eredményt:
  - Prompt-csomag esetén: az egyes modellek sikeres futtatásainak számát és a sikertelen eseteket.
  - Ügynökcsomag esetén: a sikerességi arányt, a sikertelen ellenőrzéseket és a bázisvonaltól való eltérést.
  - A hosszabb futtatás folytatódik az Evals-ban; kérje meg a Chatet, hogy ellenőrizze újra.

Miután a Chat létrehoz vagy módosít egy csomagot, a válaszban megjelenik egy kártya a csomag nevével, típusával és egy **Megnyitás az Evals-ban** gombbal, hasonlóan a mentett workflow kártyájához. MCP-n keresztül a `heym_chat` eredmény felsorolja az adott hívásban mentett összes csomag hivatkozását.

Ugyanez működik MCP-kliensből is a `heym_chat` segítségével (lásd [A Chat használata MCP-kliensből](#a-chat-használata-mcp-kliensből)). Az értékelési eszközök a `heym_chat` belsejében maradnak; az MCP-kliensek nem látják őket különálló eszközökként.

A szerkesztő AI-asszisztense nem hoz létre csomagokat.

## Munka az Értékelésekkel

A Chat képes létrehozni, módosítani és futtatni az [Evals](./evals-tab.md) felületén található csomagokat, mind a prompt-csomagokat, mind az ügynökcsomagokat:

- **Prompt-csomag**: „hozz létre egy prompt-csomagot az ügyfélszolgálati válaszpromptomhoz 8 tesztesettel, és hasonlítsd össze a gpt-4o modellt a gpt-4.1-mini modellel”. A Chat megírja a teszteseteket a várt válaszokkal, kiválasztja a pontozási módszert, és elmenti a csomagot.
  - A csomag létrehozása előtt tisztázza, melyik LLM hitelesítési adatot és modelleket kell használni. Pontosan egy LLM hitelesítési adat esetén azt használja, és ezt jelzi is; ellenkező esetben megkérdezi.
  - LLM-as-Judge pontozás esetén azt is megkérdezi, hogy egy külön bíráló értékelje-e a válaszokat.
- **Ügynökcsomag**: „ellenőrizd, hogy a támogatási ügynököm mindig keres-e a dokumentációban, és soha nem küld-e e-mailt”. A Chat megkeresi az ügynököt, és elmenti az eszközellenőrzéseket és a küszöbértékeket. Kérésre futtatja a workflow-t, minden futtatáshoz eltérő bemenetet generálva.
  - Az ügynökcsomagok futtatásai valódi workflow-futtatások, így azok mellékhatásai ténylegesen bekövetkeznek. A Chat közli, hány futtatást indít el.
- **Baseline**: A Chat háromféleképpen tud dolgozni egy ügynök bázisvonalával:
  - Jelenti azt az ügynök legutóbbi futtatásaiból.
  - Felépíti az általa indított futtatásokból („futtasd le 5-ször, és használd azt bázisvonalként”).
  - Eltárolja az Ön által megadott számokat („állítsd a bázisvonalat 3 másodperc p95-re és futtatásonként 0,01 $-ra”).
- **Futtatások**: A Chat legfeljebb egy percet vár a futtatásra, majd közli az eredményt:
  - Prompt-csomag esetén: az egyes modellek sikeres futtatásainak számát és a sikertelen eseteket.
  - Ügynökcsomag esetén: a sikerességi arányt, a sikertelen ellenőrzéseket és a bázisvonaltól való eltérést.
  - A hosszabb futtatás folytatódik az Evals-ban; kérje meg a Chatet, hogy ellenőrizze újra.

Miután a Chat létrehoz vagy módosít egy csomagot, a válaszban megjelenik egy kártya a csomag nevével, típusával és egy **Megnyitás az Evals-ban** gombbal, hasonlóan a mentett workflow kártyájához. MCP-n keresztül a `heym_chat` eredmény felsorolja az adott hívásban mentett összes csomag hivatkozását.

Ugyanez működik MCP-kliensből is a `heym_chat` segítségével (lásd [A Chat használata MCP-kliensből](#a-chat-használata-mcp-kliensből)). Az értékelési eszközök a `heym_chat` belsejében maradnak; az MCP-kliensek nem látják őket különálló eszközökként.

A szerkesztő AI-asszisztense nem hoz létre csomagokat.

## Kapcsolódó

- [MCP / A2A lap](./mcp-tab.md) – Tegye elérhetővé ezt a motort MCP kliensek számára `heym_chat` eszközként
- [Beállítások](../reference/user-settings.md) – Állítsa be az összes chat-kérésre érvényes felhasználói szabályokat
- [Hitelesítési adatok lap](./credentials-tab.md) – API-kulcsok hozzáadása és kezelése
- [Változók lap](./global-variables-tab.md) – A Chat számára elérhető globális változók
- [Csomóponttípusok](../reference/node-types.md) – LLM és Agent csomópontok workflow-khoz
- [Agent csomópont](../nodes/agent-node.md) – AI Agent eszközhívással
- [AI-asszisztens](../reference/ai-assistant.md) – Szerkesztőasszisztens, amelyet ugyanaz a workflow-építő DSL hajt meg
- [Futtatási előzmények](../reference/execution-history.md) – Korábbi futtatások megtekintése (Előzmények gomb a fejlécben)
- [Ütemezések lap](./scheduled-tab.md) – A közelgő cron-futtatások naptára (ugyanazok az adatok, amelyeket a Chat össze tud foglalni)
- [Riasztások lap](./alerts-tab.md) – Küszöbérték-riasztások, amelyeket a Chat listázni és magyarázni tud
- [Kontextuális bemutató](../reference/contextual-showcase.md) – Kompakt, alkalmazáson belüli eligazítás ehhez az oldalhoz
- [Chat hang (TTS és STT)](../reference/chat-voice.md) – Üzenetek felolvasása és kéz nélküli beszélgetés ElevenLabs segítségével

## Eszközhívások és kontextusméret

Minden alkalommal, amikor az asszisztens meghív egy eszközt (workflow futtatása, futtatások listázása, új workflow építése), egy összecsukható kártya jelenik meg a beszélgetésben. A kártya automatikusan kinyílik, amíg az eszköz fut, és megmutatja a pontos argumentumokat. Amikor az eszköz befejeződik, a kártya egy egysoros összefoglalóvá csuklik össze az eltelt idővel együtt. Kattintson bármelyik kártyára az argumentumok és a válasz összefoglalójának újbóli kinyitásához.

A beviteli mező alatti kis gyűrű alakú jelvény a jelenlegi kontextushasználatot mutatja a modell ablakának százalékában (pl. `12% · ~9.2k`). Vigye az egérmutatót a jelvény fölé a részletes bontásért: rendszer-prompt, AGENTS.md, workflow-blokk, felhasználói szabályok, előzmények és az Ön által beírt szöveg. Amikor a használat átlépi a 80%-ot, a gyűrű borostyánsárgára vált; 95%-nál pirosra.

Ha a használat közel kerül a korláthoz, a Heym automatikusan tömöríti a régebbi üzeneteket egy rövid összefoglalóvá, ugyanazzal a mechanizmussal, amelyet az agent csomópontok is használnak. Egy „Kontextus tömörítve" kártya jelenik meg a szövegben, hogy megmutassa, mi történt.
