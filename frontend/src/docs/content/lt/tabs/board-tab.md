# Lenta

**Lentos** skirtas agentiniam kanban valdymui. Darbas juda per stulpelius, o kiekvienas stulpelis gali vykdyti Heym workflows. Kortelė nėra tik užduotis — tai nuolatinis agentinis darbas, kuris neša kontekstą, pokalbių istoriją, vykdymo būseną, išvestis ir workflow vykdymus.

<video src="/features/showcase/board.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/board.webm">▶ Watch Board demo</a></p>

## Lentų ir stulpelių kūrimas

- Galite sukurti tiek lentų, kiek Jums reikia. Nauja lenta prasideda su numatytais stulpeliais **Atidėta → Planavimas → Vystymas → Baigta**.
- Kiekvienai lentei reikalingas **Agentinis Kanban Modelis** (kredencialas plius modelis). Tai yra privaloma — naujos lentos dialogas nesukurs lentos be jo, o lenta, neturinti modelio, išlaiko savo veiksmus neaktyvius — nes būtent modelis priskiria kiekvieną kortelę prie workflows įvesties ir paverčia jų išvestį į skaitomą tekstą.
- Pavaros piktograma lentos antraštėje atidaro lentos nustatymus: pavadinimą, aprašymą (rodoma po antrašte) ir Agentinį Kanban Modelį.
- Stulpeliai yra visiškai redaguojami: pridėkite, pervadinkite, pakeiskite spalvą, pertvarkykite arba ištrinkite juos iš stulpelių nustatymų (stulpelis turi būti tuščias, kad būtų galima jį ištrinti).
- Kortelės yra išdėstytos vertikaliai pagal prioritetą — vilkite, kad pertvarkytumėte.
- Taip pat galite sukurti kortelę iš [Chat skirtuko](./chat-tab.md) su natūralios kalbos užklausa. Chat paprašys Jūsų pasirinkti lentą, kai to prireiks, ir visada pridės kortelę prie tos lentos pirmo stulpelio.

## Lentų dalijimasis

Lentos nustatymai taip pat leidžia dalintis lenta su **naudotojais** (pagal el. paštą) ir su **komandomis**, suteikiant `read` arba `write` teises:

- **read** — lenta ir jos kortelės yra matomos, tačiau nieko negalima keisti: jokių naujų kortelių, jokių judesių, jokių komentarų, jokių vykdymų.
- **write** — visiškas lentos naudojimas: kortelės, judesiai, komentarai ir vykdymai.
- Tik **savininkas** mato pavaros ir ištrynimo mygtukus, ir tik savininkas gali keisti lentos nustatymus, jos Agentinį Kanban Modelį arba dalijimosi nustatymus.

### Kieno prisijungimo duomenis naudoja vykdymas

Grandinė vykdoma kaip vartotojas, kuris ją **paleido**: tas, kuris perkėlė kortelę, paspaudė **Run** arba atsakė į planavimo etape laukiančią kortelę. Jos workflow naudoja to vartotojo prisijungimo duomenis ir globaliuosius kintamuosius, kaip ir vykdymas, paleistas iš redaktoriaus, nepriklausomai nuo to, kam priklauso lenta ar kas pridėjo workflow prie stulpelio. Workflow įrašyti globalieji kintamieji taip pat išsaugomi tam vartotojui.

- Automatinis perėjimas išlaiko tą patį vartotoją: vieno asmens perkelta kortelė vykdo kiekvieno vėlesnio stulpelio grandinę kaip tas asmuo.
- Atsakius į [peržiūrą arba Codex klausimą](#human-in-the-loop-and-codex-questions), likusi grandinės dalis vis dar vykdoma kaip ją paleidęs vartotojas, o ne kaip atsakęs asmuo.
- Grandinėje esantis workflow turi būti **bendrinamas su** vartotoju, kuris paleido vykdymą (arba priklausyti jam). Jei ne, tas veiksmas nevykdomas: kortelė rodo „*Workflow* did not run: it is not shared with the user who started the run”, tampa raudona, o likę veiksmai praleidžiami.
- Workflow, kuris nuskaito `$credentials.<name>` arba naudoja mazge pasirinktus prisijungimo duomenis, veikia tik tiems bendradarbiams, kurie gali naudoti tuos duomenis: bendrinkite juos su jais arba kiekvienas bendradarbis prideda savo duomenis tuo pačiu pavadinimu.
- Agentic Kanban Model išlieka lentos nustatymu: kortelių susiejimas ir išvesties suvestinės visiems naudoja savininko modelį.

## Kortelių priedai

Atidarykite kortelę ir naudokite **Pridėti failą**, kad pridėtumėte failus — vilkite juos į dėžutę arba pasirinkite juos mygtuku, ir pašalinkite juos iš tos pačios sąrašo. Priedai saugomi [Drive](./drive-tab.md).

Kiekvienas vykdymas **išsprendžia priedus prieš pradedant workflows**, pagal tipą:

- **Dokumentai** (pdf, markdown, csv, json, text) yra ištraukiami į tekstą, ribojant iki 20,000 simbolių vienam failui, priedo `text` lauke.
- **Vaizdai** perduodami kaip `url`, kurį vizijos mazgo įvestis priima tiesiogiai (LLM mazgo vaizdo įvestis priima jį tokį, koks yra).
- **Kiti failai** perduodami kaip paprastas nuoroda (`name`, `url`, `mime_type`).

Workflows juos skaito adresu `$input.card.attachments` (ir visada adresu `$input.board.attachments`, nesvarbu, kaip mapperis juos priskyrė). Agentinis Kanban Modelis mato ištrauktą tekstą ir vaizdų URL, todėl gali priskirti priedą tiesiai į lauką, kurio tikisi workflow.

## Stulpelių workflow grandinės

Kiekvienas stulpelis gali būti sukonfigūruotas su **užsakytų workflows sąrašu** (grandine). Kai kortelė juda į stulpelį, kuriame yra grandinė:

1. Grandinė automatiškai prasideda fone — judėjimas niekada nesulaukia.
2. Workflows vykdomi **nuosekliai**. Kiekvieno workflow išvestis pridedama prie kortelės konteksto prieš pradedant kitą.
3. Jei workflow nepavyksta, grandinė sustoja: likusios nuorodos praleidžiamos, o kortelė tampa **raudona**.
4. Kai kiekviena nuoroda pavyksta, kortelė tampa **žalia**. Kol grandinė vykdoma, kortelė pulsuoja **geltonai**; vykdymas, sustabdytas žmogaus peržiūrai, rodo statišką geltoną būseną.

Vykdymai registruojami [Vykdymo istorijoje](../reference/execution-history.md) su `board` trigger šaltiniu, o kiekviena kortelė išlaiko savo vykdymo sąrašą su kiekvieno workflow išvestimis ir klaidomis. Atidarykite kortelę, kol vyksta workflow, ir pasirinkite **Atidaryti gyvai** šalia vykdymo, kad prijungtumėte redaktorių prie to tikslaus vykdymo. Ta pati drobės animacija, palaipsniui Debug žurnalai ir galutinis rezultatas pasirodo be antro vykdymo pradėjimo.
## Ką gauna workflows

Grandinė perduoda standartinį payload kaip workflow įvestį. Ją galima perskaityti naudojant įprastas
[expressions](../reference/expression-dsl.md), tokias kaip `$input.card.title`:

```json
{
  "triggered_by": "board",
  "rerun": false,
  "card": {
    "id": "…",
    "title": "Write launch email",
    "content": "Draft the launch email for the beta",
    "metadata": { "attachments": [{ "name": "brief", "url": "…" }] },
    "comments": [{ "author": "user", "content": "…", "created_at": "…" }],
    "history": [{ "kind": "event", "content": "…", "created_at": "…" }],
    "previous_outputs": [{ "workflow_name": "…", "output": {}, "finished_at": "…" }]
  },
  "board": { "id": "…", "name": "…" },
  "move": { "from_column": "Backlog", "to_column": "Planning" },
  "chain": { "position": 0, "length": 2, "previous_workflow_outputs": [] }
}
```

- `comments` — kiekvienas komentaras kortelėje, nuo seniausio iki naujausio.
- `history` — visa veiklos laiko juosta (komentarai, judėjimai, išvestys), apribota iki
  200 naujausių įrašų.
- `previous_outputs` — ankstesnių užbaigtų vykdymų išvestys (ankstesnės kolonos ir
  sekantys raundai).
- `chain.previous_workflow_outputs` — ankstesnių nuorodų išvestys *dabartinėje*
  grandinėje.
- Sekančiuose raunduose `move` yra `null`, o `rerun` yra `true`.

## Planavimo ciklas (sekantys raundai)

Įprasta schema yra įdėti planavimo workflow į **antrą koloną** (pagal numatytuosius nustatymus
vadinama Planavimas — pavadinimas nėra svarbus; svarbu yra vieta). Tas workflow praturtina
kortelę ir užduoda sekantį klausimą:

1. Perkelkite kortelę į antrą koloną — workflow rašo praturtintą planą ir jo
   klausimus atgal į kortelę kaip išvestį.
2. Atsakykite kortelės komentarų srityje. Atsakymas išlaisvina kortelę: ji pereina į
   kitą koloną, kuri ją paima su atsakymu kontekste. Antros kolonos grandinė nebebus vykdoma.
3. Norint patobulinti planą vietoje, paspauskite **Vykdyti sekantį raundą**. Ta pati
   grandinė vėl vykdoma su visais sukauptais kontekstais, tada kortelė laukia toje kolonoje,
   kol pridėsite komentarą, kad ją išlaisvintumėte.

Planavimo vartai yra poziciniai, o ne pavadinimo pagrindu: kairiausia kolona ir kolona
tiesiai dešinėje niekada nesikels pačios — jos vykdo savo grandinę ir laukia
jūsų (komentaras išlaisvina antrą koloną). Nuo trečios kolonos sėkminga grandinė
pati perkelia kortelę į dešinę, visą kelią iki paskutinės kolonos. Pervadinimas ar
šalinti numatytąjį "Planavimo" etiketę nekeičia, kuri vieta yra vartai. Kortelė gali turėti
tik vieną aktyvų vykdymą vienu metu.

## Žmogus cikle ir Codex klausimai

Jei grandinės workflow sustoja — ant [Human-in-the-Loop](../reference/human-in-the-loop.md)
mazgo, ant agento HITL įrankio, arba todėl, kad [Codex](../nodes/codex-node.md) mazgas
reikia daugiau informacijos — vykdymas išsaugomas kaip laukiamas, o kortelė rodo
oranžinę laukimo būseną. Kiekvienas sustojimas turi savo atsakymo paviršių: HITL
peržiūros nuorodą HITL, Codex sekimo ekraną Codex.

Kai atsakote, grandinė tęsiasi pati: sustabdytas workflow baigiasi, jo išvestis
nukeliauja į kortelę, likusi tos kolonos grandinė vykdoma, ir kortelė juda kaip įprasta.
Jei atnaujintas vykdymas nepavyksta, kortelė tampa raudona, o likusios nuorodos
yra praleidžiamos.

## Susiję

- [Workflows](./workflows-tab.md)
- [Execution History](../reference/execution-history.md)
- [Expression DSL](../reference/expression-dsl.md)
- [Human-in-the-Loop](../reference/human-in-the-loop.md)

- **Advance cards automatically** in the board settings is on by default. Turn it off for
  a plain team task board: cards then stay in the column people put them in, and column
  workflows still run when a card enters their column.
- You can also manage the board from the [Chat tab](./chat-tab.md) or any MCP client; see
  [From Chat and MCP](#from-chat-and-mcp).

## Card details

Card details open in a wide dialog on desktop and fit the viewport on phones.

Atidarius kortelę, adresas atnaujinamas į `/b/<board-id>/cards/<card-id>`. Nukopijuokite šį URL, kad grįžtumėte prie kortelės arba bendrintumėte ją su asmeniu, turinčiu prieigą prie lentos. Paskutinis segmentas yra UUID, kurį [Heym mazgas](../nodes/heym-node.md#board-reads) naudoja veiksme **Get Board Card by ID**.
Use **Preview** beside **Description** to view Markdown formatting, including unsaved
edits. Choose **Edit** to return to the source text, then **Save description** to keep
your changes. Label chips use brighter text in dark mode; hover over a shortened label
to read its full name.

Open a card to set its **Details**:

- **Assignee** — anyone who can open the board: its owner, and the people and team
  members it is shared with.
- **Priority** — Urgent, High, Medium or Low.
- **Due date** — the card shows it as a chip, amber when it is due today and red when it
  is overdue.
- **Labels** — up to ten short labels, such as a client or a project.

Column workflows receive these fields in the card's `metadata` (`assignee_user_id`,
`priority`, `due_date`, `labels`).

If someone else changes the card while you edit it, saving shows a notice and loads their
version instead of overwriting it. An open board checks for changes made elsewhere (by a
teammate, in Heym Work, from Chat or MCP) every few seconds and redraws.

Moving a card that waits for a review asks first: the move cancels that review. A move
never approves a review; reviews are approved only from the review itself.

## From Chat and MCP

The [Chat tab](./chat-tab.md), Heym Work's chat, and any MCP client through `heym_chat`
can manage boards in plain language, with the same permissions as the Board tab:

- list boards, read a board's columns and cards, and list cards across boards filtered by
  assignee ("my tasks"), column, priority, due date (overdue, today, this week), label or
  review state;
- create a board (Chat turns off automatic advancing for a plain task board), rename it or
  change its settings, and delete it after you confirm its name (owner only). A board Chat
  creates uses the chat's credential and model as its Agentic Kanban Model; ask Chat to
  give its model to one of your boards that has none, such as a board made before this;
- add, rename, reorder and delete columns;
- add, edit, assign, move, reorder and delete cards;
- comment on a card, as you. A comment on a card waiting at the planning step answers its
  agent's questions, and the card moves on, as in the card's own comment box. A comment
  never approves a review.
