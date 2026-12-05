# Criptarea istoricului de execuție

Criptarea istoricului de execuție păstrează criptate în repaus intrările, ieșirile și rezultatele nodurilor rulărilor unui workflow. Nimeni nu le vede implicit, inclusiv proprietarul workflow-ului și administratorii instanței. Când cineva are nevoie de o rulare, o deblochează în [Istoric de execuție](./execution-history.md), serverul o decriptează pentru acea singură cerere, iar deblocarea este înregistrată în [jurnalul de audit](./audit.md).

## Când să îl utilizați

Utilizați-l pentru workflow-uri de producție ale căror rulări transportă date pe care oamenii nu ar trebui să le răsfoiască: date personale din formulare, conversații și căsuțe poștale, pași HR și de salarizare, dosare de pacienți sau clienți, detalii de plată. Workflow-ul continuă să ruleze și își păstrează istoricul; doar conținutul este sigilat, iar deschiderea lui este o decizie înregistrată, nu un clic pe care oricine îl poate face.

Raportul [Analiza Workflow-ului](./workflow-analysis.md) sugerează activarea sa când un workflow pare să proceseze date personale sau este partajat cu alte persoane.

## Activarea

Deschideți workflow-ul, deselectați toate nodurile și activați **Encrypt run history** în panoul **Properties** la nivel de workflow. Doar proprietarul workflow-ului îl poate modifica; colaboratorii îi văd starea. Fiecare modificare este auditată ca `workflow.run_history_encryption` cu `enabled=true` sau `enabled=false`.

Setarea se aplică din acel moment:

- Rulările scrise cât timp este activă sunt criptate, indiferent ce le-a pornit: webhook-uri, trigger-e, cron, MCP, Portalul, board-uri, widgeturi de dashboard și rulările de test din editor pe canvas.
- Rulările de sub-workflow pornite de o rulare criptată sunt și ele criptate.
- Dezactivarea nu decriptează nimic. Rulările înregistrate cât timp a fost activă rămân criptate.

## Ce este stocat

| Partea rulării | Stocată ca |
|-----------------|-----------|
| Intrări, ieșiri | Criptate |
| Ieșirile nodurilor, erorile, apelurile de instrumente, detaliile revizuirii | Criptate |
| Ce noduri au rulat, statusul și durata lor | Text simplu, pentru ca cronologiile, analitica și alertele să funcționeze în continuare |
| Status, oră de început, durată, trigger, instanță | Text simplu, ca pentru fiecare rulare |

În timp ce o rulare este încă în desfășurare, rândul din registry din care o citesc alte instanțe îi conține intrările și rezultatele nodurilor sigilate în același mod.

O rulare care așteaptă într-o [coadă de concurență](./webhooks.md#concurrency-limit-and-queued-runs) sau trece prin [Distribuirea încărcării](./cluster.md) lasă de asemenea în urmă un rând de coadă. Intrările sale și partea de ieșiri a rezultatului său sunt sigilate cu aceeași cheie, iar instanța care o rulează le decriptează în memorie.

Setarea acoperă istoricul execuțiilor. Apelurile LLM și Agent sunt înregistrate și ca [Traces](../tabs/traces-tab.md), care sunt păstrate separat de istoricul execuțiilor.

Criptarea este AES-256-GCM. Fiecare rulare este sigilată cu o cheie care aparține proprietarului workflow-ului și este derivată dintr-un secret aleatoriu păstrat pentru acel utilizator. Secretul este împachetat cu `ENCRYPTION_KEY` al serverului, nu este returnat niciodată de vreun API și este re-criptat de [rotirea cheii](./security.md#rotating-the-key) ca acreditările. Fiecare text criptat este legat de propria rulare, astfel încât nu poate fi copiat pe alta.

## Deblocarea unei rulări

Rulările criptate afișează o pictogramă de lacăt în ambele dialoguri de istoric. Selectarea uneia afișează **Encrypted run** în locul datelor sale.

1. Faceți clic pe **Unlock**.
2. Confirmați în dialog. Acesta vă informează că contul dumneavoastră, workflow-ul, rularea și momentul vor fi scrise în jurnalul de audit.
3. Rularea se deschide cu intrările, ieșirile și rezultatele nodurilor sale pentru restul sesiunii.

Dialogurile de istoric nu primesc niciodată datele unei rulări criptate până când aceasta nu este deblocată, astfel încât acestea nu circulă anterior prin rețea. Deblocarea necesită cel puțin acces de citire la workflow și este auditată ca `workflow.history_unlock` pentru proprietari, colaboratori și administratori deopotrivă, cu câmpurile `permission` și `owned`. O deblocare refuzată este auditată cu `outcome=denied`.

O rulare blocată nu poate fi adusă pe canvas, nici prin **Bring to Canvas**, nici prin dublu clic, până când nu este deblocată. Un link de execuție către o rulare blocată întreabă mai întâi **Open this encrypted run?**, iar confirmarea este aceeași deblocare auditabilă.

Căutarea în istoric rulează pe server, care potrivește o rulare criptată doar după workflow, status și trigger. Rulările pe care le-ați deblocat în această sesiune sunt potrivite și după conținutul lor, în browserul dumneavoastră, în ambele dialoguri de istoric.

## Urmărirea unei rulări în curs

Când canvas-ul se atașează la o rulare a unui astfel de workflow care încă rulează sau așteaptă o [revizuire](./human-in-the-loop.md), prin **Open live**, un link de execuție sau urmărirea cuiva, întreabă mai întâi **Watch this encrypted run?** (sau **Open this encrypted run?** pentru una pusă pe pauză). O rulare pe care ați pornit-o în editor și care se oprește pentru revizuire întreabă și ea înainte ca canvas-ul să o urmărească. Nimic nu se transmite în flux până când nu confirmați. Confirmarea este auditată ca `workflow.live_run_unlock`, iar rularea transmite apoi în flux intrările și rezultatele nodurilor, inclusiv rezultatul final. Persoana care a pornit o rulare în editor o urmărește direct.

[Heym Work](./heym-work.md) afișează rulările criptate la fel în Activity și în Quick Drawer și le deblochează prin același pas auditabil.

## Ce omite rulările criptate

Tot ce altceva citește conținutul rulărilor omite rulările criptate și indică câte au fost omise:

| Cititor | Comportament |
|--------|----------|
| Chat `get_workflow_run_history` (și `heym_chat` prin MCP) | Listează rulările fără cele criptate, adaugă `encrypted_runs_skipped`; refuză detaliile unei rulări criptate |
| Chat `get_recent_executions` | Omite rulările criptate, adaugă `encrypted_runs_skipped` |
| [Nodul Heym](../nodes/heym-node.md) **Get Execution History** | Omite rulările criptate din `executions`, adaugă `encrypted_skipped` |
| URL-ul de status al rulării și MCP `heym_execution_status` | Returnează ieșirile doar apelantului care a pornit rularea, cu `status_token` (MCP: `run_token`) returnat de răspunsul său din coadă; toți ceilalți primesc statusul cu `encrypted: true` și fără ieșiri |
| [Evals](../tabs/evals-tab.md) intrări eșantion | Utilizează cea mai recentă rulare care nu este criptată |
| Căutarea în istoric | Potrivește numele workflow-ului, statusul și trigger-ul rulărilor criptate, niciodată conținutul lor |

Numărătorile și duratele includ în continuare rulările criptate, astfel încât [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) și defalcările de status rămân neschimbate. Lucrul care continuă o rulare pusă pe pauză, cum ar fi o reluare [Human-in-the-Loop](./human-in-the-loop.md) sau un lanț [Board](../tabs/board-tab.md), decriptează pe server pentru a continua și nu afișează niciodată datele.

## Resurse conexe

- [Istoric de execuție](./execution-history.md)
- [Jurnalizare de Audit](./audit.md)
- [Securitate](./security.md)
- [Analiza Workflow-ului](./workflow-analysis.md)
