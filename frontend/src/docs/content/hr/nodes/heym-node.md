# Heym

**Heym** čvor čita workflows, povijest izvršavanja i [kanban ploče](../tabs/board-tab.md) te šalje poruke u [Heym Chat](../tabs/chat-tab.md). Upotrijebite ga za izgradnju inventara instanci, sažetaka izvršavanja ili izvješća o karticama na ploči, ili za predaju zadatka Heym asistentu iz workflowa.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------------|
| Ulazi | 1 |
| Izlazi | 1 ili 2 (OUT i QUESTION) uz Send Chat Message dok čeka odgovor i sprema povijest razgovora |
| Operacije | `listWorkflows`, `getWorkflow`, `getExecutionHistory`, `getBoard`, `getBoardColumn`, `getBoardCardId`, `sendChatMessage` |
| Vjerodajnica | Nije potrebna |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `heymOperation` | Select | Koje čitanje izvršiti |
| `heymWorkflowId` | UUID | Ciljni workflow. Obavezno za `getWorkflow` i `getExecutionHistory`. Postavite ga na `all` kod `getExecutionHistory` kako biste pročitali svaki workflow koji možete dosegnuti. Podržava izraze. |
| `heymLimit` | String | Maksimalan broj redaka za vraćanje. **Ostavite prazno ili unesite `0` za vraćanje svega** — to je zadano. Podržava izraze. |
| `heymStatus` | String | Neobavezni filtar statusa za `getExecutionHistory`. Podržava izraze. |
| `heymSinceDays` | String | Neobavezni period pregleda u danima za `getExecutionHistory`. Podržava izraze. |
| `heymBoardId` | UUID | **Board ID** za `getBoard`. Upotrijebite UUID ploče iz URL-a kartice Board. |
| `heymBoardColumnId` | UUID | **Column ID** za `getBoardColumn`. Upotrijebite UUID stupca iz `getBoard`. |
| `heymBoardCardId` | UUID | **Card ID** za `getBoardCardId`. Upotrijebite UUID kartice iz `getBoardColumn` ili posljednji segment URL-a kartice. |
| `heymChatMessage` | String | **Message** za `sendChatMessage`. Obavezno, do 20 000 znakova. Podržava izraze. |
| `heymChatNoHistory` | Boolean | **Don't save chat history**. Isključeno prema zadanim postavkama. |
| `heymChatContinue` | Boolean | **Continue a conversation**. Isključeno prema zadanim postavkama. Ne može biti uključeno zajedno s **Don't save chat history**. |
| `heymChatConversationId` | UUID | **Conversation ID** za nastavak. Prikazuje se kada je **Continue a conversation** uključeno. Podržava izraze. |
| `heymChatFireAndForget` | Boolean | **Don't wait for the reply**. Isključeno prema zadanim postavkama. |

Odabir workflowa je padajući izbornik s pretraživanjem koji prikazuje svaki workflow koji možete dosegnuti. Za Get Execution History njegova prva stavka je **All workflows**.

Upotrijebite izbornik s pretraživanjem da biste odabrali dostupnu ploču po nazivu. Za stupac ili karticu prvo odaberite njezinu ploču, a zatim odaberite stupac po nazivu ili karticu po naslovu. Odabir popunjava odgovarajuće polje ID. Možete i izravno upisati UUID ili izraz u to polje. Kada je Heym povezan kao Agent alat, upotrijebite ikonu Agent pokraj ID-a kako bi ga agent mogao dostaviti tijekom izvršavanja.

## Opseg pristupa

Rezultati su ograničeni na **korisnika kojem izvršavanje pripada** — istog korisnika za kojeg se razrješavaju njegove vjerodajnice i globalne varijable:

- **Netko pokreće workflow.** Izvršavanje pokrenuto s canvasa, API-ja, execution tokena, Chata ili MCP-a čita s dosegom osobe koja ga je pokrenula. Suradnik koji pokrene podijeljeni workflow vidi workflowe koje sam može otvoriti, a ne vlasnikove.
- **Nitko ga ne pokreće.** Izvršavanja iz Crona, portala, platformskog događaja, anonimnog webhooka i druga aktivirana izvršavanja pripadaju **vlasniku workflowa**, pa čvor čita s dosegom vlasnika.

Za tog korisnika vidljivi skup čine:

- workflowi koje posjeduje,
- workflowi koji su izravno podijeljeni s njim,
- workflowi podijeljeni s timom kojem pripada,
- svaki workflow na instanci kada je [administrator instance](../tabs/workflows-tab.md#instance-administration).

Isti workflow stoga može vraćati različite rezultate ovisno o tome tko ga pokreće. Zakazano izvješće izgrađeno na ovom čvoru vraća vlasnikov pogled pri svakom Cron izvršavanju, dok suradnik koji ga testira iz editora vidi svoj.

> **Write pristup doseže aktivirana izvršavanja.** Svatko s **Write** na workflowu može postaviti Cron ili drugi trigger ispred Heym čvora. To izvršavanje pripada vlasniku, pa čita s njegovim dosegom, a njegov izlaz završava u povijesti izvršavanja workflowa koju suradnici mogu otvoriti. Dajte **Read** ljudima koji ne bi trebali dosezati ono što vi dosežete; pogledajte [Sharing Workflows](../reference/workflow-organization.md#sharing-workflows). Da biste podatke izvršavanja workflowa držali podalje od svakog Heym čvora, uključite [Encrypt run history](../reference/run-history-encryption.md): kriptirana izvršavanja se broje, ali nikada ne navode. Držite tajne u vjerodajnicama umjesto da ih lijepite u polja čvora, jer **Get Workflow** vraća konfiguraciju čvora onako kako je spremljena.

Workflow koji ne možete dosegnuti i workflow koji ne postoji daju istu poruku o pogrešci, pa se čvor ne može koristiti za ispitivanje workflow id-jeva.

Operacije s pločama koriste dopuštenja ploča. Korisnik izvršavanja može čitati ploče koje posjeduje ili koje su s njim podijeljene izravno ili putem tima. Stupci i kartice nasljeđuju pristup od nadređene ploče.

**Send Chat Message** slijedi isto pravilo: poruka ide u Chat osobe koja je pokrenula workflow, a kod Crona, portala, događaja ili drugog aktiviranog izvršavanja u Chat vlasnika workflowa. Suradnik koji pokrene podijeljeni workflow piše u svoj Chat sa svojim zadanim modelom, nikada u vlasnikov. Budući da suradnik s **Write** može postaviti trigger ispred čvora, može natjerati vlasnikov Chat da djeluje, uključujući izgradnju workflowa, na isti način na koji aktivirana izvršavanja koriste vlasnikove vjerodajnice. Podijelite **Read** s ljudima koji ne bi trebali.

## Operacije

### List Workflows

Vraća svaki workflow koji korisnik izvršavanja može dosegnuti, prvo najnedavnije ažurirane.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.workflows` | Polje sažetaka workflowa |
| `$nodeLabel.workflows[0].id` | UUID workflowa |
| `$nodeLabel.workflows[0].name` | Naziv workflowa |
| `$nodeLabel.workflows[0].description` | Opis ili `null` |
| `$nodeLabel.workflows[0].active` | Je li workflow aktivan |
| `$nodeLabel.workflows[0].folder_id` | UUID mape ili `null` |
| `$nodeLabel.workflows[0].updated_at` | ISO vremenska oznaka zadnjeg spremanja |
| `$nodeLabel.workflows[0].node_count` | Koliko čvorova workflow sadrži |
| `$nodeLabel.total` | Potpuni dostupni broj **prije** primjene ograničenja |

`total` je namjerno neograničeni broj, tako da `$inventory.total` i dalje prijavljuje stvarnu veličinu kada ograničite vraćene retke. Brisanje **Limit** ili postavljanje na `0` vraća svaki workflow — što je zadano.

### Get Workflow

Vraća identitet i oblik jednog workflowa.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.id`, `$nodeLabel.name`, `$nodeLabel.description` | Identitet workflowa |
| `$nodeLabel.active`, `$nodeLabel.folder_id`, `$nodeLabel.updated_at` | Metapodaci workflowa |
| `$nodeLabel.node_count` | Broj čvorova |
| `$nodeLabel.nodes` | Polje `{ id, type, label, position, data }` |
| `$nodeLabel.edges` | Polje `{ id, source, target, sourceHandle, targetHandle }` |

`data` je **potpuna konfiguracija čvora** — svako polje onako kako je spremljeno. To omogućuje reviziju: ne možete skenirati workflow radi API ključa koji je netko zalijepio u polje ako čvor odbija prikazati to polje.

To ne daje nikakav doseg koji korisnik izvršavanja već nije imao. Čvor je ograničen na workflows koje taj korisnik ionako može otvoriti u editoru (vlasnik, kod aktiviranog izvršavanja), a pohranjeni tajni podaci vjerodajnica i dalje nisu ovdje: podaci čvora sadrže samo **id-jeve** vjerodajnica, dok sami tajni podaci žive šifrirani u tablici vjerodajnica.

### Skeniranje radi otkrivanja tvrdo kodiranih tajni

```
cron → heym (listWorkflows) → loop → heym (getWorkflow) → agent → slack
```

Dajte agentu `$detail.nodes` i zamolite ga da označi svaku vrijednost `data` koja izgleda kao aktivni ključ ili token. Polja vrijedna pažnje su ona slobodnog teksta — `curl` na HTTP čvorovima, `userMessage` i `systemInstruction` na LLM i Agent čvorovima te tijela Python alata — jer je id vjerodajnice bezopasan UUID, ali zalijepljeni `sk-…` nije.

### Dohvat povijesti izvršavanja

Vraća zapise povijesti izvršavanja za jedan workflow ili za svaki workflow koji možete dosegnuti kada odaberete **All workflows**, najnovije prvo.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.executions` | Polje zapisa povijesti |
| `$nodeLabel.executions[0].id` | UUID izvršavanja |
| `$nodeLabel.executions[0].status` | `success`, `error` i tako dalje |
| `$nodeLabel.executions[0].started_at` | ISO vremenska oznaka |
| `$nodeLabel.executions[0].execution_time_ms` | Stvarno trajanje |
| `$nodeLabel.executions[0].trigger_source` | Što je pokrenulo izvršavanje, na primjer `cron` ili `heym_event` |
| `$nodeLabel.executions[0].recovered` | Je li izvršavanje oporavljeno nakon pada |
| `$nodeLabel.executions[0].inputs` | Što je izvršavanje primilo – trigger payload ili ulaz pozivatelja |
| `$nodeLabel.executions[0].outputs` | Izlaz workflowa za to izvršavanje |
| `$nodeLabel.workflow_id`, `$nodeLabel.workflow_name` | Workflow kojem povijest pripada ili `null` uz **All workflows** |
| `$nodeLabel.executions[0].workflow_id`, `$nodeLabel.executions[0].workflow_name` | Uz **All workflows**, Workflow kojem pripada svako izvršavanje |
| `$nodeLabel.total` | Ukupan broj odgovarajućih izvršavanja **prije** ograničenja |
| `$nodeLabel.by_status` | Brojanja po statusu, na primjer `{ "success": 41, "error": 3 }` |
| `$nodeLabel.since` | Početak razdoblja ili `null` za cijelu povijest |
| `$nodeLabel.encrypted_skipped` | Izvršavanja izostavljena iz `executions` jer njihov workflow [šifrira svoju povijest izvršavanja](../reference/run-history-encryption.md) |

Zapisi sadrže i `inputs` i `outputs` – što je izvršavanje primilo i što je vratilo – ali nikada `node_results`: trag po pojedinim čvorovima najveći je stupac u tablici i zasjenio bi sve nizvodno. Dohvatite pojedinačno izvršavanje putem API-ja kada vam je potreban cijeli trag.

`total` i `by_status` uvijek opisuju **cijelu** odgovarajuću povijest, čak i kada **Limit** ograničava vraćene zapise — tako možete dohvatiti pet najnovijih izvršavanja i pritom prijaviti točan broj neuspjeha.

Ostavite **Since (days)** prazno da obuhvatite sve, **Status filter** prazno da uključite svaki status, a **Limit** prazno ili `0` da vratite svaki zapis.

**All workflows** obuhvaća isti skup kao [List Workflows](#list-workflows), a `total` i `by_status` tada broje izvršavanja kroz cijeli njega. Odgovara na pitanja o cijeloj instanci jednim čvorom, poput toga koliko je izvršavanja neuspješno završilo u posljednjem danu, bez prethodnog prolaska kroz popis workflowa.

### Čitanje ploča

| Operacija | Rezultat |
|-----------|--------|
| **Get Board** (`getBoard`) | `id`, `name`, `description`, `auto_advance` i `columns` ploče u redoslijedu ploče. Svaki stupac ima `id`, `board_id`, `name`, `position` i `color`. |
| **Get Board Column** (`getBoardColumn`) | Polja stupca, `ai_instructions` i `cards` u redoslijedu stupca. Svaka kartica ima `id`, `board_id`, `column_id`, `title`, `position`, `run_status` i `path`. Prazan stupac vraća `cards: []`. |
| **Get Board Card by ID** (`getBoardCardId`) | Polja kartice plus `content`, `card_metadata`, `created_at` i `updated_at`. Objekt `fields` sadrži `assignee_user_id`, `priority`, `due_date` i `labels`. |

Na primjer, postavite **Board ID** na `$input.board_id` na čvoru s oznakom `board`. Na sljedećem Heym čvoru, s oznakom `column`, postavite **Column ID** na `$board.columns[0].id`. Ako stupac ima kartice, proslijedite `$column.cards[0].id` u **Get Board Card by ID**. Upotrijebite vraćeni `path` sa svojom Heym adresom za izravnu poveznicu na karticu.

Upotrijebite `$board.columns[0].name` za naziv stupca i `$column.cards[0].title` za prikazani naziv kartice.

### Send Chat Message

Šalje jednu poruku u [Heym Chat](../tabs/chat-tab.md), istog asistenta kao kartica Chat, MCP `heym_chat` i A2A. Može odgovoriti, koristiti svoje alate, pokretati workflowe i graditi: spremati, testirati i dovršavati workflowe te stvarati skills. Potez koristi **Chat default model** korisnika kojem izvršavanje pripada, pa čvor nema polje modela ni vjerodajnice. Odaberite taj model na kartici Chat; bez njega čvor ne uspijeva i to navodi.

| Prekidač | Isključeno (zadano) | Uključeno |
|--------|---------------|----|
| **Don't save chat history** | Potez se sprema kao razgovor na kartici Chat, prikazan ikonom workflowa | Potez se izvodi u privremenom razgovoru koji se nikada ne navodi i briše se kada potez završi |
| **Continue a conversation** | Započinje novi razgovor | Poruka se upisuje u razgovor iz **Conversation ID** |
| **Don't wait for the reply** | Čvor čeka odgovor | Čvor se vraća čim se poruka prihvati; potez završava u pozadini |

**Don't save chat history** i **Continue a conversation** ne mogu biti uključeni istodobno: razgovor koji se nastavlja sprema se.

Uz **Continue a conversation**, razgovor koji je izbrisan, ne postoji ili pripada nekome drugome ruši čvor s `Conversation not found or not accessible`. Čvor nikada umjesto toga ne započinje novi razgovor. Razgovor koji još traje također ruši čvor. Uz **Don't wait for the reply** te se provjere ipak izvode prije nego se čvor vrati.

**Izlazi.** Dok čvor čeka odgovor i sprema povijest razgovora, ima dva izlaza:

| Potez završava s | Izlaz | `status` |
|--------------------|--------|----------|
| Odgovorom | OUT | `completed` |
| Stop na kartici Chat dok čvor čeka | OUT | `canceled` |
| Pitanje za pojašnjenje | QUESTION | `input_required` |
| Obrazac vjerodajnice za ispunjavanje | QUESTION | `auth_required` |

Izlaz QUESTION ne pauzira izvršavanje. Povežite ga s čvorom koji pita osobu, na primjer Slack ili email, i odgovorite u kasnijem izvršavanju uz **Continue a conversation** i isti `conversation_id`.

Uz **Don't wait for the reply** odgovor nikada ne dolazi do čvora, a uz **Don't save chat history** razgovor se briše, pa se na pitanje ne bi moglo odgovoriti kasnije. U oba slučaja čvor ima samo OUT: aktivira se sa `status: "started"` bez čekanja, i sa svakim `status`, uključujući `input_required`, bez povijesti. Uključivanje bilo kojeg prekidača uklanja veze koje su ostavljale QUESTION.

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.conversation_id` | Razgovor u koji je poruka otišla ili `null` bez povijesti |
| `$nodeLabel.status` | `completed`, `canceled`, `input_required`, `auth_required` ili `started` |
| `$nodeLabel.reply` | Odgovor asistenta |
| `$nodeLabel.questions` | Kod QUESTION, pitanja za pojašnjenje koja je postavio, svako s `id`, `text` (samo pitanje) i `type`, plus `options` kada nudi izbore; `[]` inače |
| `$nodeLabel.tool_names` | Alati koje je potez koristio |
| `$nodeLabel.verified` | `true` kada je potez spremio workflow čije je posljednje testno izvršavanje prošlo |
| `$nodeLabel.workflow_links` | `{ name, url }` za svaki workflow koji je potez spremio |
| `$nodeLabel.eval_suite_links` | `{ name, url }` za svaki eval suite koji je potez spremio |
| `$nodeLabel.credential_form_urls` | Obrasci vjerodajnica za otvaranje u Heymu, kod `auth_required` |

Bez čekanja, izlaz je samo `conversation_id` i `status: "started"`.

**Zaustavljanje i vremenska ograničenja.** Zaustavljanje izvršavanja ili dostizanje vremenskog ograničenja workflowa dok čvor čeka također zaustavlja potez razgovora. Potez pokrenut s **Don't wait for the reply** nastavlja se izvoditi nakon završetka workflowa. Uz spremljenu povijest razgovora zaustavite ga na kartici Chat, gdje se pojavljuje njegov razgovor. Uz također uključen **Don't save chat history**, razgovor se nikada ne navodi, pa potez ide do svog kraja.

**Petlje.** Potez razgovora može pokrenuti workflow koji ponovno šalje poruku razgovora. Svaki takav skok i svaki poziv pod-workflowa računaju se u ograničenje od 5; sljedeća poruka ne uspijeva s `Max Heym Chat call depth exceeded`.

**Clusters.** Workflow s ovom operacijom izvodi se na glavnoj instanci.

## Primjer workflowa

**Dnevni pregled instanci**

```
cron → heym (listWorkflows) → loop → heym (getExecutionHistory) → llm → sendEmail
```

- **Heym** `listWorkflows` s oznakom `inventory`
- **Loop** po `$inventory.workflows`
- **Heym** `getExecutionHistory` s `heymWorkflowId` postavljenim na `id` stavke petlje, `heymSinceDays` na `1` i `heymLimit` na `5`
- **LLM** pretvara prikupljena izvršavanja i brojanja statusa u čitljiv sažetak

## Napomene

- Vjerodajnice nisu potrebne; čvor čita istu bazu podataka na kojoj Heym radi. Send Chat Message koristi Chat default model korisnika izvršavanja.
- **Limit** je isto polje za obje operacije popisa i znači isto u obje: prazno ili `0` vraća sve.
- Čvor prima uobičajeni ulaz i može se priložiti Agent čvoru kao alat, pa agent može odgovarati na pitanja o vašoj Heym instanci — ili je revidirati.
- `getWorkflow` payloadi rastu s workflowom: dugi promptovi i tijela Python alata putuju unutar `data`.
- Upotrijebite ga zajedno s [Heym Trigger](./heym-trigger-node.md) kako biste reagirali na promjene workflowa čim se dogode, umjesto anketiranja prema rasporedu.

## Povezano

- [Heym Trigger](./heym-trigger-node.md) – Pokrenite workflow iz događaja platforme
- [Execute](./execute-node.md) – Pokrenite drugi workflow umjesto da ga opisujete
- [Loop](./loop-node.md) – Iterirajte po vraćenom popisu workflowa
