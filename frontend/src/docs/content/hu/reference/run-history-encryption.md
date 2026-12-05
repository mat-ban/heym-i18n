# Futási előzmények titkosítása

A futási előzmények titkosítása a workflow futásainak bemeneteit, kimeneteit és csomópont-eredményeit titkosítva tartja nyugalmi állapotban. Ezeket alapértelmezés szerint senki nem látja, a workflow tulajdonosa és az instance-rendszergazdák sem. Amikor valakinek szüksége van egy futásra, feloldja azt a [Végrehajtási előzmények](./execution-history.md) felületén, a kiszolgáló arra az egy kérésre visszafejti, és a feloldás bekerül az [auditnaplóba](./audit.md).

## Mikor használja

Olyan éles workflow-khoz használja, amelyek futásai olyan adatokat hordoznak, amelyeket a felhasználóknak nem kellene böngészniük: űrlapokból, csevegésekből és postafiókokból származó személyes adatok, HR- és bérszámfejtési lépések, páciens- vagy ügyféladatok, fizetési adatok. A workflow tovább fut, és megőrzi az előzményeit; csak a tartalom van lezárva, és annak megnyitása rögzített döntés, nem pedig bárki által megtehető kattintás.

A [Workflow elemzése](./workflow-analysis.md) riport javasolja a bekapcsolását, ha egy workflow láthatóan személyes adatokat dolgoz fel, vagy másokkal van megosztva.

## Bekapcsolása

Nyissa meg a workflow-t, szüntesse meg az összes csomópont kijelölését, és kapcsolja be az **Encrypt run history** beállítást a workflow szintű **Properties** panelen. Csak a workflow tulajdonosa módosíthatja; a közreműködők látják az állapotát. Minden változás `workflow.run_history_encryption` néven kerül auditálásra `enabled=true` vagy `enabled=false` értékkel.

A beállítás attól a pillanattól érvényes:

- A bekapcsolt állapotban írt futások titkosítottak, függetlenül attól, mi indította őket: webhookok, triggerek, cron, MCP, a Portal, táblák, irányítópult-widgetek és a vászon szerkesztői tesztfutásai.
- A titkosított futás által indított al-workflow-futások szintén titkosítottak.
- A kikapcsolás semmit nem fejt vissza. A bekapcsolt állapotban rögzített futások titkosítva maradnak.

## Mi kerül tárolásra

| A futás része | Tárolás módja |
|-----------------|-----------|
| Bemenetek, kimenetek | Titkosítva |
| Csomópont-kimenetek, hibák, eszközhívások, felülvizsgálati részletek | Titkosítva |
| Mely csomópontok futottak, azok állapota és időtartama | Egyszerű szöveg, hogy az idővonalak, az analitika és a riasztások továbbra is működjenek |
| Állapot, kezdési idő, időtartam, trigger, példány | Egyszerű szöveg, mint minden futásnál |

Amíg egy futás még folyamatban van, a registry-sor, amelyből más példányok olvassák, ugyanúgy lezárva tartalmazza a bemeneteit és a csomópont-eredményeit.

Egy [konkurenciasorban](./webhooks.md#concurrency-limit-and-queued-runs) várakozó vagy a [Terheléselosztáson](./cluster.md) áthaladó futás sorszemet is hátrahagy. A bemenetei és az eredménye kimeneti része ugyanazzal a kulccsal van lezárva, és az azt futtató példány memóriában fejti vissza őket.

A beállítás a futási előzményekre vonatkozik. Az LLM- és Agent-hívások [Nyomkövetésekként](../tabs/traces-tab.md) is rögzítésre kerülnek, amelyeket a futási előzményektől elkülönítve tárol a rendszer.

A titkosítás AES-256-GCM. Minden futás a workflow tulajdonosához tartozó kulccsal van lezárva, amely egy, az adott felhasználóhoz tartott véletlen titokból származik. A titok a kiszolgáló `ENCRYPTION_KEY` kulcsával van becsomagolva, semmilyen API nem adja vissza, és a [kulcsrotáció](./security.md#rotating-the-key) ugyanúgy újratitkosítja, mint a hitelesítési adatokat. Minden rejtjelezett szöveg a saját futásához kötődik, így nem másolható át egy másikra.

## Futás feloldása

A titkosított futások lakat ikont jelenítenek meg mindkét előzmény-párbeszédablakban. Egy kiválasztása az adatai helyén az **Encrypted run** feliratot jeleníti meg.

1. Kattintson az **Unlock** gombra.
2. Erősítse meg a párbeszédablakban. Az tájékoztatja Önt, hogy a fiókja, a workflow, a futás és az időpont bekerül az auditnaplóba.
3. A futás a bemeneteivel, kimeneteivel és csomópont-eredményeivel nyílik meg a munkamenet hátralévő részére.

Az előzmény-párbeszédablakok soha nem kapják meg egy titkosított futás adatait a feloldásig, így azok előzetesen nem haladnak át a hálózaton. A feloldáshoz legalább olvasási hozzáférés szükséges a workflow-hoz, és `workflow.history_unlock` néven kerül auditálásra a tulajdonosok, a közreműködők és a rendszergazdák esetében egyaránt, `permission` és `owned` mezőkkel. Egy elutasított feloldás `outcome=denied` értékkel kerül auditálásra.

Egy zárolt futás nem hozható a vászonra, sem a **Bring to Canvas** funkcióval, sem dupla kattintással, amíg fel nem oldják. Egy zárolt futásra mutató végrehajtási hivatkozás először az **Open this encrypted run?** kérdést teszi fel, és a megerősítés ugyanaz az auditált feloldás.

Az előzménykeresés a kiszolgálón fut, amely egy titkosított futást csak a workflow-ja, állapota és triggerje alapján talál meg. Az ebben a munkamenetben feloldott futásokat a rendszer a tartalmuk alapján is egyezteti, a böngészőjében, mindkét előzmény-párbeszédablakban.

## Futó futás követése

Amikor a vászon csatlakozik egy ilyen workflow még folyamatban lévő vagy [felülvizsgálatra](./human-in-the-loop.md) váró futásához az **Open live** funkcióval, egy végrehajtási hivatkozással vagy valaki követésével, először a **Watch this encrypted run?** kérdést teszi fel (vagy szüneteltetett futás esetén az **Open this encrypted run?** kérdést). Egy, a szerkesztőben indított, felülvizsgálatra váró futás esetén szintén rákérdez, mielőtt a vászon követné. Semmi nem streamel, amíg meg nem erősíti. A megerősítés `workflow.live_run_unlock` néven kerül auditálásra, és a futás ezután a bemeneteivel és csomópont-eredményeivel együtt streamel, a végső eredményét is beleértve. Azt, aki a szerkesztőben indított egy futást, közvetlenül követi.

A [Heym Work](./heym-work.md) ugyanígy jeleníti meg a titkosított futásokat az Activityben és a Quick Drawerben, és ugyanazon az auditált lépésen keresztül oldja fel őket.

## Mi hagyja ki a titkosított futásokat

Minden más, a futások tartalmát olvasó elem kihagyja a titkosított futásokat, és jelzi, hányat hagyott ki:

| Olvasó | Viselkedés |
|--------|----------|
| Chat `get_workflow_run_history` (`heym_chat` MCP-n keresztül is) | A futásokat titkosítottak nélkül listázza, hozzáadja az `encrypted_runs_skipped` értéket; megtagadja egy titkosított futás részleteit |
| Chat `get_recent_executions` | Kihagyja a titkosított futásokat, hozzáadja az `encrypted_runs_skipped` értéket |
| [Heym csomópont](../nodes/heym-node.md) **Get Execution History** | Kihagyja a titkosított futásokat az `executions` listából, hozzáadja az `encrypted_skipped` értéket |
| Futásállapot-URL és MCP `heym_execution_status` | Csak annak a hívónak adja vissza a kimeneteket, amely elindította a futást, a sorba állított válasza által visszaadott `status_token` (MCP: `run_token`) token segítségével; mindenki más az állapotot kapja `encrypted: true` értékkel és kimenetek nélkül |
| [Evals](../tabs/evals-tab.md) mintabemenetek | A legutóbbi, nem titkosított futást használja |
| Előzménykeresés | A titkosított futások workflow-nevére, állapotára és triggerére illeszkedik, soha nem a tartalmukra |

A számok és az időtartamok továbbra is tartalmazzák a titkosított futásokat, így az [Analytics](../tabs/analytics-tab.md), a [Riasztások](../tabs/alerts-tab.md) és az állapotbontások változatlanok. A szüneteltetett futást folytató munka, például a [Human-in-the-Loop](./human-in-the-loop.md) folytatása vagy egy [Tábla](../tabs/board-tab.md) lánc a kiszolgálón fejt vissza a folytatáshoz, és soha nem jeleníti meg az adatokat.

## Kapcsolódó

- [Végrehajtási előzmények](./execution-history.md)
- [Audit naplózás](./audit.md)
- [Biztonság](./security.md)
- [Workflow elemzése](./workflow-analysis.md)
