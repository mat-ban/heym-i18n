# Šifrování historie spuštění

Šifrování historie spuštění uchovává vstupy, výstupy a výsledky uzlů jednotlivých spuštění workflow šifrované v klidu. Ve výchozím nastavení je nikdo nevidí, včetně vlastníka workflow a správců instance. Když někdo spuštění potřebuje, odemkne je v [Historii spuštění](./execution-history.md), server je pro tento jeden požadavek dešifruje a odemčení se zapíše do [auditního logu](./audit.md).

## Kdy jej použít

Použijte jej pro produkční workflow, jejichž spuštění obsahují data, která by lidé neměli procházet: osobní údaje z formulářů, chatů a schránek, kroky HR a mezd, záznamy pacientů nebo zákazníků, platební údaje. Workflow běží dál a uchovává si historii; zapečetěný je pouze obsah a jeho otevření je zaznamenané rozhodnutí, nikoli kliknutí, které může provést kdokoli.

Zpráva [Analýza workflow](./workflow-analysis.md) navrhuje toto nastavení zapnout, když se zdá, že workflow zpracovává osobní údaje nebo je sdíleno s dalšími lidmi.

## Zapnutí

Otevřete workflow, zrušte výběr všech uzlů a zapněte **Encrypt run history** v panelu **Properties** na úrovni workflow. Změnit jej může pouze vlastník workflow; spolupracovníci vidí jeho stav. Každá změna se zapisuje do auditu jako `workflow.run_history_encryption` s `enabled=true` nebo `enabled=false`.

Nastavení platí od tohoto okamžiku:

- Spuštění zapsaná, dokud je zapnuté, jsou šifrovaná bez ohledu na to, co je spustilo: webhooky, triggery, cron, MCP, Portál, tabule, widgety dashboardu a testovací spuštění z editoru na plátně.
- Spuštění pod-workflow spuštěná šifrovaným spuštěním jsou šifrovaná také.
- Vypnutí nic nedešifruje. Spuštění zaznamenaná, dokud bylo zapnuté, zůstávají šifrovaná.

## Co se ukládá

| Část spuštění | Ukládá se jako |
|-----------------|-----------|
| Vstupy, výstupy | Šifrovaně |
| Výstupy uzlů, chyby, volání nástrojů, podrobnosti revize | Šifrovaně |
| Které uzly běžely, jejich stav a doba trvání | Nešifrovaně, aby časové osy, analytika a upozornění fungovaly dál |
| Stav, čas zahájení, doba trvání, trigger, instance | Nešifrovaně, jako u každého spuštění |

Dokud spuštění stále běží, řádek registru, ze kterého je čtou jiné instance, uchovává jeho vstupy a výsledky uzlů zapečetěné stejným způsobem.

Spuštění, které čeká ve [frontě souběhu](./webhooks.md#concurrency-limit-and-queued-runs) nebo prochází [Rozložením zátěže](./cluster.md), také zanechává řádek fronty. Jeho vstupy a výstupní část výsledku jsou zapečetěny stejným klíčem a instance, která je provádí, je dešifruje v paměti.

Nastavení se týká historie spuštění. Volání LLM a Agent se také zaznamenávají jako [Traces](../tabs/traces-tab.md), které se ukládají odděleně od historie spuštění.

Šifrování je AES-256-GCM. Každé spuštění je zapečetěno klíčem, který patří vlastníkovi workflow a je odvozen z náhodného tajemství uchovávaného pro tohoto uživatele. Tajemství je zabaleno klíčem `ENCRYPTION_KEY` serveru, žádné API jej nikdy nevrací a při [rotaci klíče](./security.md#rotating-the-key) je znovu zašifrováno stejně jako přihlašovací údaje. Každý šifrovaný text je svázán s vlastním spuštěním, takže jej nelze zkopírovat k jinému.

## Odemčení spuštění

Šifrovaná spuštění zobrazují v obou dialozích historie ikonu zámku. Po výběru se místo jejich dat zobrazí **Encrypted run**.

1. Klikněte na **Unlock**.
2. Potvrďte v dialogu. Sdělí vám, že váš účet, workflow, spuštění a čas se zapíší do auditního logu.
3. Spuštění se otevře se svými vstupy, výstupy a výsledky uzlů po zbytek relace.

Dialogy historie nikdy nedostanou data šifrovaného spuštění před jeho odemčením, takže se přes síť nepřenášejí předem. Odemčení vyžaduje alespoň přístup ke čtení workflow a zapisuje se jako `workflow.history_unlock` pro vlastníky, spolupracovníky i správce, s poli `permission` a `owned`. Odmítnuté odemčení se zapisuje s `outcome=denied`.

Uzamčené spuštění nelze přenést na plátno, a to ani pomocí **Bring to Canvas**, ani dvojklikem, dokud není odemčeno. Odkaz na spuštění vedoucí k uzamčenému spuštění nejprve zobrazí dotaz **Open this encrypted run?** a jeho potvrzení je stejné auditované odemčení.

Hledání v historii běží na serveru, který šifrované spuštění přiřazuje pouze podle workflow, stavu a triggeru. Spuštění, která jste v této relaci odemkli, se přiřazují také podle obsahu, ve vašem prohlížeči, v obou dialozích historie.

## Sledování běžícího spuštění

Když se plátno připojí ke spuštění takového workflow, které stále běží nebo čeká na [revizi](./human-in-the-loop.md), prostřednictvím **Open live**, odkazu na spuštění nebo sledováním někoho jiného, nejprve se zeptá **Watch this encrypted run?** (nebo **Open this encrypted run?** u pozastaveného spuštění). Spuštění spuštěné v editoru, které se pozastaví kvůli revizi, se zeptá také, než je plátno začne dál sledovat. Nic se nepřenáší, dokud to nepotvrdíte. Potvrzení se zapisuje jako `workflow.live_run_unlock` a spuštění se poté přenáší se svými vstupy, výsledky uzlů a konečným výsledkem. Osoba, která spuštění spustila v editoru, je sleduje přímo.

[Heym Work](./heym-work.md) zobrazuje šifrovaná spuštění stejným způsobem v části Aktivita a v panelu Quick Drawer a odemyká je stejným auditovaným krokem.

## Co přeskakuje šifrovaná spuštění

Vše ostatní, co čte obsah spuštění, šifrovaná spuštění vynechává a uvádí, kolik jich vynechalo:

| Čtečka | Chování |
|--------|----------|
| Chat `get_workflow_run_history` (také `heym_chat` přes MCP) | Vypisuje spuštění bez šifrovaných, přidává `encrypted_runs_skipped`; odmítá podrobnosti šifrovaného spuštění |
| Chat `get_recent_executions` | Vynechává šifrovaná spuštění, přidává `encrypted_runs_skipped` |
| [Uzel Heym](../nodes/heym-node.md) **Get Execution History** | Vynechává šifrovaná spuštění z `executions`, přidává `encrypted_skipped` |
| URL stavu spuštění a MCP `heym_execution_status` | Vracejí výstupy pouze volajícímu, který spuštění spustil, s `status_token` (MCP: `run_token`), který vrátila odpověď z fronty; všichni ostatní dostanou stav s `encrypted: true` a bez výstupů |
| Vzorové vstupy [Evals](../tabs/evals-tab.md) | Používá nejnovější spuštění, které není šifrované |
| Hledání v historii | Přiřazuje název workflow, stav a trigger šifrovaných spuštění, nikdy jejich obsah |

Počty a doby trvání stále zahrnují šifrovaná spuštění, takže [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) a přehledy stavů zůstávají beze změny. Práce, která pokračuje v pozastaveném spuštění, například obnovení [Human-in-the-Loop](./human-in-the-loop.md) nebo řetěz [Board](../tabs/board-tab.md), dešifruje na serveru, aby mohla pokračovat, a data nikdy nezobrazuje.

## Související

- [Historie spuštění](./execution-history.md)
- [Audit Logging](./audit.md)
- [Zabezpečení](./security.md)
- [Analýza workflow](./workflow-analysis.md)
