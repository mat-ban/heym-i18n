# Heym

Nodul **Heym** citește workflow-uri, istoricul execuțiilor și [board-uri kanban](../tabs/board-tab.md) și trimite mesaje către [Heym Chat](../tabs/chat-tab.md). Utilizați-l pentru a construi inventare de instanțe, sinteze ale execuțiilor sau rapoarte despre cardurile de pe un board, ori pentru a încredința o sarcină asistentului Heym dintr-un workflow.

## Prezentare generală

| Proprietate | Valoare |
|----------|-------|
| Intrări | 1 |
| Ieșiri | 1, sau 2 (OUT și QUESTION) cu Send Chat Message cât timp așteaptă răspunsul și salvează istoricul conversației |
| Operațiuni | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Acreditare | Nu sunt necesare |

## Parametri

| Parametru | Tip | Descriere |
|-----------|------|-------------|
| `heymOperation` | Select | Ce citire se efectuează |
| `heymWorkflowId` | UUID | Workflow-ul țintă. Necesar pentru `getWorkflow` și `getExecutionHistory`. Setați-l la `all` la `getExecutionHistory` pentru a citi fiecare workflow la care aveți acces. Suportă expresii. |
| `heymLimit` | String | Numărul maxim de rânduri returnate. **Lăsați gol sau introduceți `0` pentru a returna tot** — aceasta este valoarea implicită. Suportă expresii. |
| `heymStatus` | String | Filtru opțional de status pentru `getExecutionHistory`. Suportă expresii. |
| `heymSinceDays` | String | Interval opțional de căutare în urmă, în zile, pentru `getExecutionHistory`. Suportă expresii. |
| `heymBoardId` | UUID | **ID-ul board-ului** pentru `getBoard`. Folosiți UUID-ul board-ului din URL-ul filei Board. |
| `heymBoardColumnId` | UUID | **ID-ul coloanei** pentru `getBoardColumn`. Folosiți UUID-ul unei coloane din `getBoard`. |
| `heymBoardCardId` | UUID | **ID-ul cardului** pentru `getBoardCardId`. Folosiți UUID-ul unui card din `getBoardColumn` sau ultimul segment al URL-ului cardului. |
| `heymChatMessage` | String | **Mesajul** pentru `sendChatMessage`. Obligatoriu, până la 20.000 de caractere. Suportă expresii. |
| `heymChatNoHistory` | Boolean | **Nu salva istoricul conversației**. Dezactivat implicit. |
| `heymChatContinue` | Boolean | **Continuă o conversație**. Dezactivat implicit. Nu poate fi activat împreună cu **Nu salva istoricul conversației**. |
| `heymChatConversationId` | UUID | **ID-ul conversației** de continuat. Afișat când **Continuă o conversație** este activat. Suportă expresii. |
| `heymChatFireAndForget` | Boolean | **Nu aștepta răspunsul**. Dezactivat implicit. |

Selectorul de workflow-uri este o listă derulantă căutabilă care afișează fiecare workflow la care aveți acces. Pentru Get Execution History, primul element este **All workflows**.

Folosiți selectorul căutabil pentru a alege un board accesibil după nume. Pentru o coloană sau un card, selectați mai întâi board-ul acestuia, apoi alegeți coloana după nume sau cardul după titlu. Selecția completează câmpul ID corespunzător. Puteți introduce direct în acel câmp și un UUID sau o expresie. Când Heym este conectat ca instrument Agent, folosiți pictograma Agent de lângă ID pentru ca agentul să îl poată furniza la rulare.

## Domeniu de acces

Rezultatele sunt limitate la **utilizatorul căruia îi aparține rularea**, același utilizator pentru care se rezolvă acreditările și variabilele globale ale acesteia:

- **Cineva rulează workflow-ul.** O rulare pornită din canvas, din API, cu un token de execuție, din Chat sau prin MCP citește cu accesul persoanei care a pornit-o. Un colaborator care rulează un workflow partajat vede workflow-urile pe care le poate deschide el însuși, nu pe cele ale proprietarului.
- **Nimeni nu îl rulează.** Rulările Cron, din portal, declanșate de evenimente ale platformei, de webhook-uri anonime și alte rulări declanșate aparțin **proprietarului workflow-ului**, astfel încât nodul citește cu accesul proprietarului.

Pentru acel utilizator, setul vizibil este:

- workflow-urile pe care le deține,
- workflow-urile partajate direct cu el,
- workflow-urile partajate cu o echipă din care face parte,
- fiecare workflow de pe instanță atunci când este [administrator de instanță](../tabs/workflows-tab.md#instance-administration).

Prin urmare, același workflow poate returna rezultate diferite în funcție de cine îl rulează. Un raport programat construit pe acest nod returnează perspectiva proprietarului la fiecare rulare Cron, în timp ce un coleg care îl testează din editor vede propria perspectivă.

> **Accesul de scriere ajunge la rulările declanșate.** Oricine are **Write** pe un workflow poate pune un Cron sau alt trigger în fața unui nod Heym. Acea rulare aparține proprietarului, așa că citește cu accesul proprietarului, iar rezultatul ei ajunge în istoricul de rulări al workflow-ului, pe care colaboratorii îl pot deschide. Acordați **Read** persoanelor care nu ar trebui să ajungă la ceea ce puteți accesa dumneavoastră; consultați [Partajarea workflow-urilor](../reference/workflow-organization.md#sharing-workflows). Pentru a ține datele de rulare ale unui workflow în afara oricărui nod Heym, activați [Criptarea istoricului de rulări](../reference/run-history-encryption.md): rulările criptate sunt numărate, dar niciodată listate. Păstrați secretele în acreditări, nu le lipiți în câmpurile nodului, deoarece **Get Workflow** returnează configurația nodului așa cum a fost salvată.

Un workflow la care nu aveți acces și un workflow care nu există produc același mesaj de eroare, astfel încât nodul nu poate fi folosit pentru a sonda ID-uri de workflow-uri.

Operațiile cu board-uri folosesc permisiunile board-ului. Utilizatorul rulării poate citi board-urile pe care le deține sau care sunt partajate cu el direct ori prin intermediul unei echipe. Coloanele și cardurile moștenesc accesul de la board-ul părinte.

**Send Chat Message** urmează aceeași regulă: mesajul ajunge în Chat-ul persoanei care a rulat workflow-ul și în Chat-ul proprietarului workflow-ului la o rulare Cron, din portal, declanșată de un eveniment sau altă rulare declanșată. Un colaborator care rulează un workflow partajat scrie în propriul Chat cu propriul model implicit, niciodată în al proprietarului. Deoarece un colaborator cu **Write** poate pune un trigger în fața nodului, el poate face Chat-ul proprietarului să acționeze, inclusiv să construiască workflow-uri, la fel cum rulările declanșate folosesc acreditările proprietarului. Partajați **Read** persoanelor care nu ar trebui.

## Operațiuni

### List Workflows

Returnează fiecare workflow la care utilizatorul rulării are acces, cel mai recent actualizat primul.

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.workflows` | Array de rezumate de workflow-uri |
| `$nodeLabel.workflows[0].id` | UUID-ul workflow-ului |
| `$nodeLabel.workflows[0].name` | Numele workflow-ului |
| `$nodeLabel.workflows[0].description` | Descrierea, sau `null` |
| `$nodeLabel.workflows[0].active` | Dacă workflow-ul este activ |
| `$nodeLabel.workflows[0].folder_id` | UUID-ul folderului, sau `null` |
| `$nodeLabel.workflows[0].updated_at` | Timestamp ISO al ultimei salvări |
| `$nodeLabel.workflows[0].node_count` | Câte noduri conține workflow-ul |
| `$nodeLabel.total` | Numărul total accesibil **înainte** de aplicarea limitei |

`total` este în mod deliberat numărul nelimitat, astfel încât `$inventory.total` să raporteze în continuare dimensiunea reală atunci când limitați rândurile returnate. Golirea câmpului **Limit**, sau setarea acestuia la `0`, returnează fiecare workflow — aceasta fiind valoarea implicită.

### Get Workflow

Returnează identitatea și structura unui singur workflow.

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identitatea workflow-ului |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metadatele workflow-ului |
| `$nodeLabel.node_count` | Numărul de noduri |
| `$nodeLabel.nodes` | Array de `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Array de `{ id, source, target, sourceHandle, targetHandle }` |

`data` este **configurația completă a nodului** — fiecare câmp așa cum a fost salvat. Aceasta este ceea ce face posibilă auditarea: nu puteți scana un workflow pentru a găsi un API key pe care cineva l-a lipit într-un câmp dacă nodul refuză să afișeze câmpul.

Aceasta nu acordă niciun acces pe care utilizatorul rulării nu îl avea deja. Nodul este limitat la workflow-urile pe care acel utilizator le poate deschide oricum în editor (proprietarul, la o rulare declanșată), iar secretele acreditărilor stocate nu se află aici: datele nodului conțin doar **ID-uri** de acreditări, în timp ce secretele în sine sunt stocate criptat în tabelul de acreditări.

### Scanarea după secrete codificate direct

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Furnizați agentului `$detail.nodes` și cereți-i să semnaleze orice valoare din `data` care pare a fi un key sau un token activ. Câmpurile care merită urmărite sunt cele cu text liber — `curl` pe nodurile HTTP, `userMessage` și `systemInstruction` pe nodurile LLM și Agent, precum și corpurile uneltelor Python — deoarece un ID de acreditare este un UUID inofensiv, dar un `sk-…` lipit nu este.

### Obținerea istoricului execuțiilor

Returnează intrările din istoricul execuțiilor pentru un workflow sau pentru fiecare workflow la care aveți acces când alegeți **All workflows**, cele mai recente primele.

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.executions` | Array de intrări din istoric |
| `$nodeLabel.executions[0].id` | UUID-ul execuției |
| `$nodeLabel.executions[0].status` | `success`, `error` și așa mai departe |
| `$nodeLabel.executions[0].started_at` | Marcaj temporal ISO |
| `$nodeLabel.executions[0].execution_time_ms` | Durata în timp real |
| `$nodeLabel.executions[0].trigger_source` | Ce a pornit rularea, de exemplu `cron` sau `heym_event` |
| `$nodeLabel.executions[0].recovered` | Dacă rularea a fost recuperată după o cădere |
| `$nodeLabel.executions[0].inputs` | Ce a primit rularea - payload-ul trigger-ului sau input-ul apelantului |
| `$nodeLabel.executions[0].outputs` | Output-ul workflow-ului pentru acea rulare |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow-ul căruia îi aparține istoricul sau `null` cu **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Cu **All workflows**, workflow-ul căruia îi aparține fiecare rulare |
| `$nodeLabel.total` | Totalul execuțiilor care corespund **înainte** de limită |
| `$nodeLabel.by_status` | Numărători indexate după status, de exemplu `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Începutul ferestrei sau `null` pentru istoricul complet |
| `$nodeLabel.encrypted_skipped` | Rulări omise din `executions` deoarece workflow-ul lor [își criptează istoricul de rulări](../reference/run-history-encryption.md) |

Intrările conțin atât `inputs`, cât și `outputs` - ce a primit rularea și ce a răspuns - dar niciodată `node_results`: urma per nod este cea mai mare coloană din tabel și ar eclipsa tot ce urmează. Obțineți o singură execuție prin API atunci când aveți nevoie de urma completă.

`total` și `by_status` descriu întotdeauna **întregul** istoric care corespunde, chiar și atunci când **Limit** limitează intrările returnate — astfel încât puteți extrage cele mai recente cinci rulări și totuși să raportați un număr exact de eșecuri.

Lăsați **Since (days)** gol pentru a acoperi totul, **Status filter** gol pentru a include fiecare status și **Limit** gol sau `0` pentru a returna fiecare intrare.

**All workflows** acoperă același set ca [List Workflows](#list-workflows), iar `total` și `by_status` numără apoi rulări din întregul set. Răspunde la întrebări la nivel de instanță într-un singur nod, cum ar fi câte rulări au eșuat în ultima zi, fără a parcurge mai întâi lista de workflow-uri.

### Citirea board-urilor

| Operațiune | Rezultat |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` și `columns` ale board-ului, în ordinea board-ului. Fiecare coloană are `id`, `board_id`, `name`, `position` și `color`. |
| **Get Board Column** (`getBoardColumn`) | Câmpurile coloanei, `ai_instructions` și `cards` în ordinea coloanei. Fiecare card are `id`, `board_id`, `column_id`, `title`, `position`, `run_status` și `path`. O coloană goală returnează `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Câmpurile cardului plus `content`, `card_metadata`, `created_at` și `updated_at`. Obiectul `fields` conține `assignee_user_id`, `priority`, `due_date` și `labels`. |

De exemplu, setați **Board ID** la `$input.board_id` pe un nod etichetat `board`. Pe următorul nod Heym, etichetat `column`, setați **Column ID** la `$board.columns[0].id`. Dacă coloana are carduri, transmiteți `$column.cards[0].id` la **Get Board Card by ID**. Folosiți `path` returnat împreună cu adresa dvs. Heym pentru a crea un link direct către card.

Folosiți `$board.columns[0].name` pentru numele coloanei și `$column.cards[0].title` pentru numele afișat al cardului.

### Send Chat Message

Trimite un mesaj către [Heym Chat](../tabs/chat-tab.md), același asistent ca fila Chat, MCP `heym_chat` și A2A. Poate răspunde, își poate folosi instrumentele, poate rula workflow-uri și poate construi: salva, testa și finaliza workflow-uri și crea abilități. Tura folosește **modelul implicit al Chat-ului** al utilizatorului căruia îi aparține rularea, astfel încât nodul nu are câmp de model sau acreditare. Alegeți acel model în fila Chat; fără el, nodul eșuează și o semnalează.

| Comutator | Dezactivat (implicit) | Activat |
|--------|---------------|----|
| **Nu salva istoricul conversației** | Tura este salvată ca o conversație în fila Chat, afișată cu o pictogramă de workflow | Tura rulează într-o conversație temporară care nu este niciodată listată și este ștearsă la sfârșitul turei |
| **Continuă o conversație** | Începe o conversație nouă | Mesajul este scris în conversația din **ID-ul conversației** |
| **Nu aștepta răspunsul** | Nodul așteaptă răspunsul | Nodul returnează imediat ce mesajul este acceptat; tura se termină în fundal |

**Nu salva istoricul conversației** și **Continuă o conversație** nu pot fi activate ambele: o conversație continuată este salvată.

Cu **Continuă o conversație**, o conversație care a fost ștearsă, nu există sau aparține altcuiva face nodul să eșueze cu `Conversation not found or not accessible`. Nodul nu începe niciodată o conversație nouă în schimb. O conversație care încă rulează face și ea nodul să eșueze. Cu **Nu aștepta răspunsul**, aceste verificări au loc înainte ca nodul să returneze.

**Ieșiri.** Cât timp nodul așteaptă răspunsul și salvează istoricul conversației, are două ieșiri:

| Tura se termină cu | Ieșire | `status` |
|--------------------|--------|----------|
| Un răspuns | OUT | `completed` |
| Oprire din fila Chat cât timp nodul așteaptă | OUT | `canceled` |
| O întrebare de clarificare | QUESTION | `input_required` |
| Un formular de acreditare de completat | QUESTION | `auth_required` |

Ieșirea QUESTION nu întrerupe rularea. Conectați-o la un nod care întreabă o persoană, de exemplu Slack sau e-mail, și răspundeți într-o rulare ulterioară cu **Continuă o conversație** și același `conversation_id`.

Cu **Nu aștepta răspunsul**, răspunsul nu ajunge niciodată la nod, iar cu **Nu salva istoricul conversației**, conversația este ștearsă, deci la o întrebare nu s-ar putea răspunde mai târziu. În ambele cazuri, nodul are doar OUT: se declanșează cu `status: "started"` fără așteptare și cu orice `status`, inclusiv `input_required`, fără istoric. Activarea oricăruia dintre comutatoare elimină muchiile care plecau din QUESTION.

| Expresie | Descriere |
|------------|-------------|
| `$nodeLabel.conversation_id` | Conversația către care a mers mesajul sau `null` fără istoric |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` sau `started` |
| `$nodeLabel.reply` | Răspunsul asistentului |
| `$nodeLabel.questions` | La QUESTION, întrebările de clarificare puse, fiecare cu `id`, `text` (întrebarea în sine) și `type`, plus `options` când oferă alegeri; `[]` în caz contrar |
| `$nodeLabel.tool_names` | Instrumentele folosite de tură |
| `$nodeLabel.verified` | `true` când tura a salvat un workflow a cărui ultimă rulare de test a trecut |
| `$nodeLabel.workflow_links` | `{ name, url }` pentru fiecare workflow salvat de tură |
| `$nodeLabel.eval_suite_links` | `{ name, url }` pentru fiecare suită de evaluare salvată de tură |
| `$nodeLabel.credential_form_urls` | Formulare de acreditare de deschis în Heym, la `auth_required` |

Fără așteptare, ieșirea este doar `conversation_id` și `status: "started"`.

**Oprirea și expirările.** Oprirea rulării sau atingerea timeout-ului workflow-ului în timp ce nodul așteaptă oprește și tura de chat. O tură pornită cu **Nu aștepta răspunsul** continuă să ruleze după terminarea workflow-ului. Cu istoricul conversației salvat, opriți-o din fila Chat, unde apare conversația ei. Cu **Nu salva istoricul conversației** activat de asemenea, conversația nu este niciodată listată, așa că tura rulează până la capăt.

**Bucle.** O tură de chat poate rula un workflow care trimite din nou un mesaj de chat. Fiecare astfel de salt și fiecare apel de sub-workflow contează spre o limită de 5; următorul mesaj eșuează cu `Max Heym Chat call depth exceeded`.

**Clustere.** Un workflow cu această operațiune rulează pe instanța principală.

## Exemplu de workflow

**Rezumat zilnic al instanței**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` etichetat `inventory`
- **Loop** peste `$inventory.workflows`
- **Heym** `getExecutionHistory` cu `heymWorkflowId` setat la `id`-ul elementului din buclă, `heymSinceDays` de `1` și `heymLimit` de `5`
- **LLM** transformă rulările colectate și numărătorile de status într-un rezumat lizibil

## Note

- Nu este necesară nicio acreditare; nodul citește aceeași bază de date pe care rulează Heym. Send Chat Message folosește modelul implicit al Chat-ului utilizatorului rulării.
- **Limit** este același câmp pentru ambele operații de listare și înseamnă același lucru în ambele: gol sau `0` returnează totul.
- Nodul primește un input normal și poate fi atașat la un nod Agent ca instrument, astfel încât un agent poate răspunde la întrebări despre instanța dvs. Heym — sau o poate audita.
- Payload-urile `getWorkflow` cresc odată cu workflow-ul: prompt-urile lungi și corpurile uneltelor Python călătoresc toate în interiorul `data`.
- Asociați-l cu [Heym Trigger](./heym-trigger-node.md) pentru a reacționa la modificările workflow-ului pe măsură ce se produc, în loc să interogați periodic conform unui program.

## Resurse conexe

- [Heym Trigger](./heym-trigger-node.md) – Porniți un workflow din evenimente ale platformei
- [Execute](./execute-node.md) – Rulați un alt workflow în loc să îl descrieți
- [Loop](./loop-node.md) – Iterați peste lista de workflow-uri returnată
