# Valdymo pultas

**Valdymo pulto** skirtukas yra Grafana stiliaus erdvė, kurioje kuriate diagramų valdiklių tinklus. Kiekvienas valdiklis yra generuojamas iš savo paslėpto Heym workflow rezultato, todėl bet kokie duomenys, kuriuos galite gauti workflow — duomenų bazės užklausos, API skambučiai, RAG paieškos, LLM išvestis — gali tapti diagrama. Galite turėti kelis valdymo pultus ir dalintis kiekvienu su žmonėmis ar komandomis.

<video src="/features/showcase/dashboard.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/dashboard.webm">▶ Watch Dashboard demo</a></p>

## Valdymo pultai

Kiekvienas pradeda nuo vieno valdymo pulto, sukurtos pirmą kartą atidarius skirtuką. Naudokite valdymo pulto pasirinkimo mygtuką viršuje, kad pereitumėte tarp valdymo pultų, ir **+** šalia jo, kad sukurtumėte naują. Pasirinkimo sąraše pirmiausia rodomi jūsų patys valdymo pultai, o po to tie, kurie buvo su jumis pasidalinti, pažymėti asmens, kuris juos pasidalino, vardu.

Skirtukas atidaro paskutinį naudojamą valdymo pultą, o adreso juostoje yra atidaryto valdymo pulto adresas (`?tab=dashboard&dashboard=<id>`), todėl nuoroda atidaro tą konkretų valdymo pultą visiems, turintiems prieigą prie jo.

Nustatymų mygtukas (tik savininkams) pervadina valdymo pultą, nustato, kokius įrašus jis priima kaip [išsami puslapio peržiūra](#detail-pages), tvarko dalijimąsi ir jį ištrina. Ištrynus valdymo pultą, pašalinami jo valdikliai ir jų workflow. Jūs visada turite bent vieną savo valdymo pultą, todėl paskutinio negalima ištrinti.

## Valdikliai

Valdiklis yra viena diagrama tinkle. Palaikomi diagramų tipai:

- **Stulpelinė** (vertikali arba horizontali)
- **Linijinė**
- **Plotinė** (užpildyta tendencija, palaiko kelias serijas)
- **Pyrago**
- **Lentelė** (slinktina; spustelėkite stulpelio antraštę, kad rūšiuotumėte didėjančia tvarka, ir spustelėkite dar kartą, kad rūšiuotumėte mažėjančia tvarka. Stulpelis gali būti atvaizduojamas kaip [būsenos lustai](../nodes/chart-output-node.md#status-chips), stulpelyje gali būti [nuorodų mygtukai](../nodes/chart-output-node.md#link-buttons), kurie atveria URL naujoje kortelėje, o eilutės gali atverti [išsamios informacijos puslapį](#issamios-informacijos-puslapiai))
- **Skaitinė** (vienas KPI vertė su neprivalomu vienetu)
- **Matuoklis** (viena vertė pagal min–max intervalą, pvz., procentas)
- **Taškų** (X/Y taškai koreliacijos diagramoms)
- **Proporcija** (vienas stulpelis padalintas į dalis su procentų legenda, pvz., kalbos pasiskirstymas)
- **Gantt** (užduočių datos, užbaigimas ir priklausomybės)
- **Entity relationships (DB)** (lentelės, laukai, PK/FK raktai ir ryšiai)
- **Stulpelinio matuoklio** (vienas horizontalus matuoklis kiekviename eilutėje su raudona→žalia gradientu ir verte, pvz., laisvos disko vietos)
- **Tekstas** (markdown žinutė, pvz., statuso pastaba kaip "Paskutinis vykdymas 19:47"; palaiko [interaktyvius žymeklius](../nodes/chart-output-node.md#interactive-task-lists), kai markdown yra statinis, ir [aiškius numeruotus sąrašus](../nodes/chart-output-node.md#numbered-lists) pagal užsakymą arba mažėjimo tvarka)
- **HTML** (savo HTML, CSS ir JavaScript smėlio dėžės rėmelyje. Naudokite [Action išvestį](../nodes/chart-output-node.md#action-output), kad nusiųstumėte mygtuko paspaudimą ir JSON duomenis workflow'ui bei atnaujintumėte kortelę rezultatu.)
- **HITL** (jūsų laukiančios žmogaus apžvalgos. Antraštėje rodomas `1/n laukia`. Workflow pavadinimas atidaro tą vykdymą drobėje. **Patvirtinti**, **Prašyti pakeitimų** ir **Atmesti** išsprendžia tai. Istorijos piktograma šalia valdiklio pavadinimo atidaro tą vykdymą istorijos dialoge šioje pusėje. Valdiklis nenaudoja aukštesnių eilučių, ir kiekvienas asmuo mato savo eilę. Vietoj to jis gali rodyti vieno Workflow peržiūras visiems, kurie gali atverti tą Workflow; žr. [HITL valdikliai](#hitl-valdikliai))

Be diagramų, **Run a workflow** valdiklis paleidžia vieną iš jūsų workflow tiesiai iš valdymo pulto: su numestu failu, su įvesties laukais arba mygtuku Run; žr. [Vykdymo valdikliai](#run-widgets).

Kiekvienas valdiklis asinkroniškai įkelia savo duomenis, kai atidarote skirtuką, todėl puslapis išlieka reaguojantis, kol diagramos užpildomos.

## Valdiklio pridėjimas

1. Paspauskite **Pridėti valdiklį**, suteikite jam pavadinimą ir pasirinkite diagramų tipą. Po pasirinkimo, dialogas piešia to diagramų tipo pavyzdį su pavyzdiniais duomenimis ir pavadina laukus, kurių tikisi, kad galėtumėte palyginti tipus prieš pradėdami kurti.
2. Valdiklis atsidaro workflow redaktoriuje su pradiniu grafiku: [Set](../nodes/set-node.md) mazgas, kuris generuoja eiles, prijungtas prie [Chart Output](../nodes/chart-output-node.md) mazgo. Pakeiskite Set mazgą bet kokiu duomenų šaltiniu. **HITL** valdiklis yra tik Chart Output mazgas; jis skaito jūsų laukiančias apžvalgas ir jam nereikia duomenų šaltinio.
3. Sukurkite workflow, kad mazgas, tiekiantis **Chart Output**, generuotų eilių masyvą, tada sukonfigūruokite Chart Output mazgo laukų žemėlapį (etiketės laukas, vertės laukas ir kt.).
4. Išsaugokite, grįžkite į Valdymo pulto skirtuką, ir valdiklis bus sugeneruotas.

**Run a workflow** valdikliui vietoj to pasirinkite workflow, kurį jis turi vykdyti; parinkiklis nurodo, kaip valdiklis vykdys kiekvieną iš jų. Valdiklis pridedamas tiesiai į tinklelį; naujo workflow kurti nereikia.

Dvigubai spustelėkite valdiklį (arba naudokite jo redagavimo mygtuką), kad bet kada atidarytumėte jo workflow. Naudokite **Kopijuoti valdiklį** valdiklio antraštėje, kad padvigubintumėte tiek valdiklį, tiek jo visą workflow. Kopija bus įdėta po originalu ir pažymėta **(Kopija)**, kad galėtumėte ją redaguoti nepriklausomai.

## HITL valdikliai

Naujas HITL valdiklis rodo kiekvieną peržiūrą, laukiančią jūsų asmeninėje eilėje. Norėdami rodyti tik vieno Workflow peržiūras, atverkite valdiklio **Nustatymai**:

1. Lauke **Workflow** pasirinkite Workflow. Sąraše pateikiami Workflow, kuriuos galite atverti – jūsų pačių arba bendrinami su jumis ar jūsų komanda –, turintys žingsnį, laukiantį asmens: Agent su žmogaus peržiūra arba Slack patvirtinimo, mygtukų ar formos žingsnį. Šalia esanti piktograma atveria šį Workflow naujoje kortelėje.
2. Jei Workflow turi lygiai vieną tokį žingsnį, jis pasirenkamas automatiškai. Jei jų yra keli, **Select agent** išvardija juos pagal mazgo pavadinimą, pirmiausia nurodant **All agents**; Slack žingsniai pažymėti kaip **(Slack)**.
3. Išsaugokite. Antraštės `1/n pending` skaičiuoja tik šias peržiūras. Pasirinkite **Visi Workflow**, kad vėl matytumėte savo asmeninę eilę.

Tas pats pasirinkimas yra drobėje Chart Output mazgo ypatybėse. Jį gali atlikti **Patobulinti su AI** („rodyti tik sąskaitų faktūrų patvirtinimus“), taip pat naujo valdiklio aprašymas, kuriame nurodomas Workflow. Kiekvienas pakeitimas yra Workflow redagavimas, todėl jis rodomas Edit History.

- **Kas mato peržiūras.** Pagal Workflow filtruotas valdiklis rodo to Workflow peržiūras visiems, kurie gali atverti Workflow, ir jie gali patvirtinti, prašyti pakeitimų arba atmesti tiesiai iš jo, lygiai taip pat, kaip galėtų vykdyti Workflow. Nefiltruotas valdiklis kiekvienam rodo jo asmeninę eilę.
- **Kas mato valdiklį.** Kiekvienas, kuris negali atverti pasirinkto Workflow, valdiklio išvis nemato, net ir su juo bendrinamame prietaisų skydelyje. Kai prietaisų skydelio savininkas praranda prieigą prie Workflow arba jis ištrinamas, savininkas mato pranešimą „You no longer have access to the workflow this widget shows“ ir gali pasirinkti kitą **Nustatymuose**.
- **Tik pasiekiamos parinktys.** Workflow, kurio negalite atverti, atmetamas išsaugant valdiklį, nesvarbu, ar tai daroma iš nustatymų, drobės, ar per AI.

## Išsamios informacijos puslapiai

Lentelės valdiklis gali susieti savo eilutes su kitu valdymo pultu, kuris tuomet veikia kaip išsamios informacijos puslapis: vienas valdymo pultas, aptarnaujantis kiekvieną klientą, sąskaitą faktūrą ar užklausą.

1. Atidarykite lentelės valdiklio **Settings** ir dalyje **Row link** pasirinkite valdymo pultą.
2. Įveskite **Record column** – stulpelį, kurio reikšmė identifikuoja eilutę (pavyzdžiui, `id`), ir pasirinktinai **Label column**, kuris jai suteikia pavadinimą (pavyzdžiui, `name`).
3. Išsaugokite. Spustelėjus eilutę (arba sufokusavus ją ir paspaudus Enter), atidaromas susietas valdymo pultas su `?record=<value>&label=<name>`.

Išsamios informacijos valdymo pulte kiekvienas valdiklio workflow nuskaito reikšmę kaip `$page.record` (žr. [Chart Output](../nodes/chart-output-node.md#detail-pages-pagerecord)), o puslapis virš tinklelio rodo `Dashboard / <label>` su mygtuku įrašui išvalyti. Mygtukas Atgal grąžina į lentelę, iš kurios atėjote.

- **Kas gali jį atidaryti.** Eilutės yra spustelėjamos tik tiems žiūrovams, kurie gali atidaryti susietą valdymo pultą. Kiti mato tą pačią lentelę be nuorodų.
- **Įrašo formatas.** Įrašas gaunamas iš URL, todėl išsamios informacijos valdymo pultas nusprendžia, ką priimti. Jo nustatymuose **Detail page records** yra vienas iš šių: ID (raidės, skaitmenys, `-`, `_` ir `.`, iki 128 simbolių; numatytasis), skaičiai, UUID arba el. pašto adresai. Bet kokia kita reikšmė atmetama prieš paleidžiant valdiklį, o valdikliai rodo „This page does not accept that record".
- **Vis tiek vykdoma savininko vardu.** Išsamios informacijos puslapyje valdikliai taip pat vykdomi kaip valdymo pulto savininkas. Kūrėjai turėtų perduoti `$page.record` tik ten, kur mazgas jį ekranuoja (escape), niekada tiesiai į užklausos tekstą.
- **Talpinimas podėlyje.** Kiekvienas valdiklis talpina savo diagramą pagal kiekvieną įrašą tam pačiam galiojimo laikui (TTL) kaip ir pats valdiklis, bei saugo 50 paskutinių naudotų įrašų.
- **Kontroliniai sąrašai.** Teksto valdiklio žymės langelio pažymėjimas išsamios informacijos puslapyje išsaugomas tik tam įrašui; kiti įrašai ir prietaisų skydelis be įrašo išsaugo savo (žr. [Interaktyvūs užduočių sąrašai](../nodes/chart-output-node.md#interactive-task-lists)).

## Vykdymo valdikliai

**Run a workflow** valdiklis paleidžia vieną iš jūsų workflow ir parodo rezultatą: būseną, vykdymo laiką ir išvestis. Tai, ką jis rodo, priklauso nuo to, kokius įvesties duomenis workflow priima:

- **Failas.** Workflow, kuris prasideda [File Upload Trigger](../nodes/file-upload-trigger-node.md) mazgu, užmeskite ant jo failą (arba spustelėkite, kad pasirinktumėte), ir valdiklis jį įkels per vienkartinę triggerio įkėlimo nuorodą. Valdiklis rodo failų tipus ir dydį, kuriuos triggeris priima, ir atmeta kitus prieš įkeliant. Kai workflow taip pat prasideda Text Input mazgu, valdiklis rodo jo laukus šalia numetimo zonos: pasirinkite failą, užpildykite laukus, o **Run** išsiųs abu. Reikšmės keliauja kartu su valdiklio sugeneruota įkėlimo nuoroda, todėl bendrinama įkėlimo nuoroda negali jų nustatyti.
- **Įvesties laukai.** Workflow, kuris prasideda Text Input mazgu, valdiklis rodo jo laukus su numatytosiomis reikšmėmis; **Run** paleidžia workflow su jūsų reikšmėmis. Reikšmės laukams, kurių workflow neturi, yra atmetamos.
- **Nieko.** Workflow be įvesčių gauna mygtuką **Run**.

Rezultato mygtukas **Wrap** laužo ilgas išvesties eilutes dėžutės viduje; išjunkite jį, kad skaitytumėte išvesties JSON išdėstymą.

- Bet kas, galintis atidaryti valdymo pultą, gali paleisti valdiklį, lygiai taip pat, kaip bet kas gali atnaujinti diagramą. Prieiga prie workflow priklauso valdymo pulto savininkui: norint pridėti valdiklį, reikia workflow, kurį galite paleisti ir jūs, ir savininkas, o pats vykdymas naudoja workflow savininko kredencialus, kaip ir bet kuri įkėlimo nuoroda.
- Rezultatas lieka jūsų ekrane, kol neišeinate iš puslapio; kiti žiūrovai nemato jūsų failų, reikšmių ar rezultatų. Vykdymas rodomas vykdymo istorijoje su triggeriu `dashboard`.
- Valdymo pulto bendrinimas niekada nesuteikia prieigos prie paties workflow. **Edit workflow** atidaro jį žmonėms, kurie jau turi prieigą, o **Fine-tune with AI** nesiūloma.
- Failų vykdymai atliekami pagrindiniame egzemplioriuje, kur saugomi įkelti failai, kaip ir kiekvienas File Upload Trigger vykdymas.

## Valdiklio generavimas naudojant AI

Paspauskite **AI**, apibūdinkite norimą metriką (pavyzdžiui, "workflow sėkmės rodiklis per pastarąsias 30 dienų kaip stulpelinė diagrama"), ir pasirinkite LLM kredencialą ir modelį. Heym generuoja pilną valdiklio workflow, baigiančią Chart Output mazgu, ir prideda jį prie tinklo. Žr. [Chart Output](../nodes/chart-output-node.md#example-ai-prompts) pavyzdinius užklausimus pagal diagramų tipus.

Valdiklis gauna trumpą vieno ar dviejų žodžių pavadinimą jūsų užklausos kalba, pavyzdžiui, „Atviros bylos“. Pavadinime niekada nebūna duomenų lentelės ID; kai modelis pavadina valdiklį sakiniu, Heym išsaugo pirmuosius jo žodžius.

Valdiklių API taip pat gali sukurti **skaitiklio kortelę** be AI: `text` valdiklis duomenų lentelėje (`data_table_id`) su `count_column` ir `count_value` rodo, kiek eilučių turi šią reikšmę; valdiklio pavadinimas nurodo reikšmę. Heym Work iš duomenų lentelės sukurtus puslapius pradeda viena skaitiklio kortele kiekvienai būsenai.

Naudokite valdiklio **Tobulinti su AI** mygtuką, kad peržiūrėtumėte esamą valdiklį su nauja instrukcija. Kiekvienas AI tobulinimas užfiksuoja ankstesnį workflow valdiklio **Redagavimo istorijoje**, todėl galite peržiūrėti arba grąžinti pakeitimus iš workflow redaktoriaus.

## Iš Chat ir MCP

[Chat](./chat-tab.md) ir MCP klientai per [`heym_chat` įrankį](./mcp-tab.md) gali skaityti jūsų informacijos suvestines, pridėti prie jų valdiklių, pervadinti ar ištrinti valdiklius ir sutvarkyti suvestinės išdėstymą. Heym Work kiekvieną suvestinę rodo kaip puslapį, todėl tie patys atsakymai apima ir jos puslapius.

- **Kokios suvestinės yra ir kas jose yra.** Paklauskite "kokias informacijos suvestines turiu?", "kas yra Pardavimų suvestinėje?" arba "kurioje suvestinėje yra pajamų workflow?". Chat išvardija jūsų suvestines ir bendrinamas su jumis suvestines, nurodydamas jūsų prieigos teises ir nuorodą į kiekvieną iš jų, taip pat kiekvieną jose esantį valdiklį: pavadinimą, diagramos tipą ir susietą workflow. [HITL valdiklis](#hitl-widgets), filtruojamas pagal workflow, kurio negalite atidaryti, lieka paslėptas, kaip ir pačioje suvestinėje.
- **Naujas valdiklis.** Paprašykite "pridėk atvirų atvejų diagramą pagal būseną į Pardavimų suvestinę". Chat pirmiausia įkelia tuščią valdiklį į suvestinę, tada sukuria paties valdiklio workflow, atlieka bandomuosius vykdymus ir taiso klaidas, kol vykdymas bus sėkmingas, lygiai taip pat, kaip [kuria workflows](./chat-tab.md#workflows-kurimas). Jokio atskiro workflow nepaliekama, o kiekvienas išsaugojimas rodomas valdiklio Edit History. Valdiklio pavadinimas ir diagramos tipas atitinka tai, ką išsaugo Chat.
- **Esamas workflow.** Paprašykite "įkelk pajamų workflow į Pardavimų suvestinę". Workflow, kuris baigiasi Chart Output mazgu, tampa diagramos valdikliu su savo workflow kopija, todėl vėlesni valdiklio pakeitimai niekada nepaveikia originalo. Workflow su trigger arba input mazgu negali tapti diagramos valdikliu. Bet koks kitas workflow tampa [vykdymo valdikliu](#run-widgets), kuriam taip pat reikalingas workflow, kurį suvestinės savininkas gali vykdyti.
- **Valdiklio pervadinimas arba ištrynimas.** Paprašykite "pervadink Pajamų valdiklį į Pardavimai" arba "ištrink valdiklį Atviri atvejai". Diagramos valdiklio workflow taip pat perima naują pavadinimą; vykdymo valdiklio workflow išlaiko savąjį. Ištrynus diagramos valdiklį, ištrinamas ir jo workflow, lygiai taip pat, kaip veikia valdiklio trynimo mygtukas; vykdymo valdiklio workflow lieka. Chat ištrina tik tą valdiklį, kurio aiškiai paprašėte, ir pirmiausia paprašo patikslinti, jei žodžiai atitinka kelis valdiklius.
- **Sutvarkymas.** Paprašykite "sutvarkyk Pardavimų suvestinę" arba "pridėk šiuos tris valdiklius ir sutvarkyk". Chat išdėsto matomus valdiklius jų tvarka, lygiai taip pat, kaip mygtukas **Sutvarkyti**: atsitiktinės dviejų ar trijų eilutės, todėl paklausus dar kartą pateikiamas kitoks išdėstymas. Nurodykite skaičių eilutėje ("po tris eilutėje"), kad gautumėte tokio dydžio eilutes. Tai sutvarko suvestinę Heym sistemoje; Heym Work išlaiko savo puslapio išdėstymą, kurį keičia paties puslapio mygtukas **Sutvarkyti**.

Nauji valdikliai perkeliami po esamais suvestinės valdikliais ir, kaip ir kiekvienas valdiklis, vykdomi suvestinės savininko vardu. Pridėjimui, pervadinimui, trynimui ir tvarkymui reikalinga rašymo prieiga prie suvestinės. Norint sukurti naują valdiklį, reikalingas pokalbis, galintis kurti workflows: skirtukas Chat, Heym Work Chat redaktoriams ir `heym_chat`.

## Išdėstymo redagavimas

Perjunkite **Redaguoti**, kad patektumėte į redagavimo režimą, kur galite vilkti valdiklius ir keisti jų dydį 12 stulpelių tinkle. Išdėstymo pakeitimai automatiškai išsaugomi. Valdiklių pavadinimai yra redaguojami tiesiogiai iš valdiklio antraštės.

## Talpykla ir atnaujinimas

Kiekvienas valdiklis talpina savo paskutinius apskaičiuotus duomenis serveryje nustatytam galiojimo laikui (TTL). Kol talpykla yra šviežia, atidarius valdymo pultą pateikiamas saugomas rezultatas, o ne vėl vykdomas workflow. Talpykla yra pakeičiama kiekvieną kartą, kai duomenys yra perskaičiuojami (viena talpykla kiekvienam valdikliui, plius viena kiekvienam įrašui [išsamios informacijos puslapyje](#detail-pages)), ir ji automatiškai invaliduojama, kai redaguojate valdiklio workflow.

Naudokite valdiklio **Atnaujinti** mygtuką (arba **Atnaujinti** įrankių juostoje), kad apeitumėte talpyklą ir nedelsdami perskaičiuotumėte.
## Dalijimasis

Savininkai dalijasi informacine lentele iš jos nustatymų su individualiais vartotojais (pagal el. paštą) arba su bet kuria [komanda](teams-tab.md), kuriai jie priklauso. Kiekvienas dalijimasis yra **Skaityti** arba **Rašyti**; kai kas nors turi tiek asmeninį, tiek komandos dalijimąsi, taikomas stipresnis.

| Veiksmas | Savininkas | Rašyti | Skaityti |
|----------|:----------:|:------:|:--------:|
| Peržiūrėti valdiklius, atnaujinti juos, naudoti automatinį atnaujinimą | ✓ | ✓ | ✓ |
| Atidaryti išsamios informacijos puslapius, vykdyti vykdymo valdiklius | ✓ | ✓ | ✓ |
| Pridėti, kopijuoti, ištrinti, pervadinti ir pakeisti valdiklių dydį; AI generuoti ir tobulinti; pažymėti kontrolinio sąrašo elementus | ✓ | ✓ | |
| Atidaryti valdiklio workflow redaktoriuje | ✓ | ✓ | |
| Pervadinti arba ištrinti informacinę lentelę, nustatyti jos įrašo formatą, valdyti dalijimąsi | ✓ | | |

**Valdikliai visada veikia kaip informacinės lentelės savininkas.** Kas bebūtų žiūrintis, valdiklis naudoja savininko kredencialus ir globalius kintamuosius, o jo vykdymai pasirodo savininko vykdymo istorijoje ir pėdsakuose. Todėl komandos nariai mato tuos pačius duomenis be prieigos prie už jų slypinčių paskyrų, o kiekvienas žiūrovas dalijasi vienu talpintu rezultatu per valdiklį. Valdikliai, kuriuos pridėjo arba kopijavo rašymo bendradarbis, taip pat priklauso savininkui.

Dėl to **Rašyti** turi tokią pačią pasitikėjimo lygį kaip dalijimasis workflow redagavimui: bendradarbis su rašymo prieiga gali keisti tai, kas vyksta su Jūsų kredencialais. Teikite ją tik tiems žmonėms, kuriems leistumėte redaguoti savo workflows. Bandymo vykdymas, kurį bendradarbis pradeda iš workflow redaktoriaus, naudoja jų pačių kredencialus, kaip ir bet kuris bendrinamas workflow; tik pati informacinė lentelė veikia kaip savininkas. **Skaityti** nesuteikia prieigos prie valdiklių workflows, o tik skaitymo teisę turintys žiūrovai gauna patį grafiką, bet ne detalių apie kiekvieną mazgą vykdymo.

Pašalinus dalijimąsi arba sumažinus jį iš rašymo į skaitymą, tai įsigalioja iš karto.

## Susiję

- [Chart Output mazgas](../nodes/chart-output-node.md)
- [Analizės skirtukas](analytics-tab.md) — integruoti vykdymo metrikai (skirtingi nuo vartotojų sukurtų informacinių lentelių)

## Grafikai ir duomenų bazių diagramos

Pasirinkite **Gantt** skiltyje Pridėti valdiklį, kad parodytumėte užduotis laike su užbaigimo ir priklausomybės ryšiais, arba **Entity relationships (DB)**, kad susietumėte lenteles, laukus ir jų ryšius. Abu tipai naudoja [Chart Output mazgą](../nodes/chart-output-node.md#gantt-schedules) ir yra prieinami Heym Work puslapiuose. Kai Work siūlo valdiklius grafikui ar duomenų bazės schemai, ji nubraižo peržiūras pagal siūlomas užduotis ar esybes.

After a fine-tune, or a change Chat made, the widget shows **Revert previous** (an undo arrow). It puts the widget back as it was before that change. The button stays until you reload the page, revert, or the widget changes again. When the widget's workflow was saved after the change, Heym refuses the revert and says so, so a later edit is never overwritten; restore an older version from the workflow's Edit History instead.
