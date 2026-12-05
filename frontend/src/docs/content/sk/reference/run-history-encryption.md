# Šifrovanie histórie spustení

Šifrovanie histórie spustení uchováva vstupy, výstupy a výsledky uzlov jednotlivých behov workflowu šifrované v pokoji. Predvolene ich nikto nevidí, vrátane vlastníka workflowu a administrátorov inštancie. Keď niekto beh potrebuje, odomkne ho v [Histórii spustení](./execution-history.md), server ho pre túto jednu požiadavku dešifruje a odomknutie sa zapíše do [auditného logu](./audit.md).

## Kedy ho použiť

Použite ho pre produkčné workflowy, ktorých behy obsahujú údaje, ktoré by ľudia nemali prechádzať: osobné údaje z formulárov, chatov a schránok, kroky HR a miezd, záznamy pacientov alebo zákazníkov, platobné údaje. Workflow beží ďalej a uchováva si históriu; zapečatený je iba obsah a jeho otvorenie je zaznamenané rozhodnutie, nie kliknutie, ktoré môže vykonať ktokoľvek.

Správa [Analýza workflow](./workflow-analysis.md) navrhuje toto nastavenie zapnúť, keď sa zdá, že workflow spracúva osobné údaje alebo je zdieľaný s ďalšími ľuďmi.

## Zapnutie

Otvorte workflow, zrušte výber všetkých uzlov a zapnite **Encrypt run history** v paneli **Properties** na úrovni workflowu. Zmeniť ho môže iba vlastník workflowu; spolupracovníci vidia jeho stav. Každá zmena sa zapisuje do auditu ako `workflow.run_history_encryption` s `enabled=true` alebo `enabled=false`.

Nastavenie platí od tohto okamihu:

- Behy zapísané, kým je zapnuté, sú šifrované bez ohľadu na to, čo ich spustilo: webhooky, triggery, cron, MCP, Portál, nástenky, widgety dashboardu a testovacie behy z editora na plátne.
- Behy pod-workflowov spustené šifrovaným behom sú šifrované tiež.
- Vypnutie nič nedešifruje. Behy zaznamenané, kým bolo zapnuté, zostávajú šifrované.

## Čo sa ukladá

| Časť behu | Ukladá sa ako |
|-----------------|-----------|
| Vstupy, výstupy | Šifrovane |
| Výstupy uzlov, chyby, volania nástrojov, podrobnosti revízie | Šifrovane |
| Ktoré uzly bežali, ich stav a trvanie | Nešifrovane, aby časové osi, analytika a upozornenia fungovali ďalej |
| Stav, čas začiatku, trvanie, trigger, inštancia | Nešifrovane, ako pri každom behu |

Kým beh stále prebieha, riadok registra, z ktorého ho čítajú iné inštancie, uchováva jeho vstupy a výsledky uzlov zapečatené rovnakým spôsobom.

Beh, ktorý čaká vo [fronte súbehu](./webhooks.md#concurrency-limit-and-queued-runs) alebo prechádza [Rozdeľovaním záťaže](./cluster.md), tiež zanecháva riadok frontu. Jeho vstupy a výstupná časť výsledku sú zapečatené rovnakým kľúčom a inštancia, ktorá ho vykonáva, ich dešifruje v pamäti.

Nastavenie sa týka histórie spustení. Volania LLM a Agent sa tiež zaznamenávajú ako [Traces](../tabs/traces-tab.md), ktoré sa ukladajú oddelene od histórie spustení.

Šifrovanie je AES-256-GCM. Každý beh je zapečatený kľúčom, ktorý patrí vlastníkovi workflowu a je odvodený z náhodného tajomstva uchovávaného pre tohto používateľa. Tajomstvo je zabalené kľúčom `ENCRYPTION_KEY` servera, žiadne API ho nikdy nevracia a pri [rotácii kľúča](./security.md#rotating-the-key) je znova zašifrované rovnako ako prihlasovacie údaje. Každý šifrovaný text je zviazaný s vlastným behom, takže ho nemožno skopírovať k inému.

## Odomknutie behu

Šifrované behy zobrazujú v oboch dialógoch histórie ikonu zámku. Po výbere sa namiesto ich údajov zobrazí **Encrypted run**.

1. Kliknite na **Unlock**.
2. Potvrďte v dialógu. Oznámi vám, že váš účet, workflow, beh a čas sa zapíšu do auditného logu.
3. Beh sa otvorí so svojimi vstupmi, výstupmi a výsledkami uzlov do konca relácie.

Dialógy histórie nikdy nedostanú údaje šifrovaného behu pred jeho odomknutím, takže sa cez sieť neprenášajú vopred. Odomknutie vyžaduje aspoň prístup na čítanie workflowu a zapisuje sa ako `workflow.history_unlock` pre vlastníkov, spolupracovníkov aj administrátorov, s poľami `permission` a `owned`. Odmietnuté odomknutie sa zapisuje s `outcome=denied`.

Zamknutý beh nemožno preniesť na plátno, a to ani pomocou **Bring to Canvas**, ani dvojklikom, kým nie je odomknutý. Odkaz na spustenie vedúci k zamknutému behu najprv zobrazí otázku **Open this encrypted run?** a jeho potvrdenie je to isté auditované odomknutie.

Hľadanie v histórii beží na serveri, ktorý šifrovaný beh priraďuje iba podľa workflowu, stavu a triggera. Behy, ktoré ste v tejto relácii odomkli, sa priraďujú tiež podľa obsahu, vo vašom prehliadači, v oboch dialógoch histórie.

## Sledovanie bežiaceho behu

Keď sa plátno pripojí k behu takého workflowu, ktorý stále beží alebo čaká na [revíziu](./human-in-the-loop.md), prostredníctvom **Open live**, odkazu na spustenie alebo sledovaním niekoho iného, najprv sa opýta **Watch this encrypted run?** (alebo **Open this encrypted run?** pri pozastavenom behu). Beh spustený v editore, ktorý sa pozastaví kvôli revízii, sa opýta tiež, než ho plátno začne ďalej sledovať. Nič sa neprenáša, kým to nepotvrdíte. Potvrdenie sa zapisuje ako `workflow.live_run_unlock` a beh sa potom prenáša so svojimi vstupmi, výsledkami uzlov a konečným výsledkom. Osoba, ktorá beh spustila v editore, ho sleduje priamo.

[Heym Work](./heym-work.md) zobrazuje šifrované behy rovnakým spôsobom v časti Aktivita a v paneli Quick Drawer a odomyká ich tým istým auditovaným krokom.

## Čo preskakuje šifrované behy

Všetko ostatné, čo číta obsah behov, šifrované behy vynecháva a uvádza, koľko ich vynechalo:

| Čítačka | Správanie |
|--------|----------|
| Chat `get_workflow_run_history` (tiež `heym_chat` cez MCP) | Vypisuje behy bez šifrovaných, pridáva `encrypted_runs_skipped`; odmieta podrobnosti šifrovaného behu |
| Chat `get_recent_executions` | Vynecháva šifrované behy, pridáva `encrypted_runs_skipped` |
| [Uzol Heym](../nodes/heym-node.md) **Get Execution History** | Vynecháva šifrované behy z `executions`, pridáva `encrypted_skipped` |
| URL stavu behu a MCP `heym_execution_status` | Vracajú výstupy iba volajúcemu, ktorý beh spustil, s `status_token` (MCP: `run_token`), ktorý vrátila odpoveď z frontu; všetci ostatní dostanú stav s `encrypted: true` a bez výstupov |
| Vzorové vstupy [Evals](../tabs/evals-tab.md) | Používa najnovší beh, ktorý nie je šifrovaný |
| Hľadanie v histórii | Priraďuje názov workflowu, stav a trigger šifrovaných behov, nikdy ich obsah |

Počty a trvania stále zahŕňajú šifrované behy, takže [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) a prehľady stavov zostávajú bez zmeny. Práca, ktorá pokračuje v pozastavenom behu, napríklad obnovenie [Human-in-the-Loop](./human-in-the-loop.md) alebo reťaz [Board](../tabs/board-tab.md), dešifruje na serveri, aby mohla pokračovať, a údaje nikdy nezobrazuje.

## Súvisiace

- [História spustení](./execution-history.md)
- [Audit Logging](./audit.md)
- [Zabezpečenie](./security.md)
- [Analýza workflow](./workflow-analysis.md)
