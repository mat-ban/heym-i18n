# Vykdymo istorijos šifravimas

Vykdymo istorijos šifravimas saugo workflow vykdymų įvestis, išvestis ir mazgų rezultatus šifruotus ramybės būsenoje. Pagal numatytuosius nustatymus jų nemato niekas, įskaitant workflow savininką ir instancijų administratorius. Kai kam nors reikia vykdymo, jis jį atrakina [Vykdymo istorijoje](./execution-history.md), serveris jį iššifruoja šiai vienai užklausai, o atrakinimas įrašomas į [audito žurnalą](./audit.md).

## Kada jį naudoti

Naudokite jį produkciniams workflow, kurių vykdymai neša duomenis, kurių žmonės neturėtų naršyti: asmens duomenis iš formų, pokalbių ir pašto dėžučių, personalo ir darbo užmokesčio veiksmus, pacientų ar klientų įrašus, mokėjimo duomenis. Workflow toliau veikia ir išlaiko savo istoriją; tik turinys yra užantspauduotas, o jo atidarymas yra įrašytas sprendimas, o ne spustelėjimas, kurį gali atlikti bet kas.

[Workflow analizė](./workflow-analysis.md) ataskaita siūlo jį įjungti, kai workflow atrodo apdorojantis asmens duomenis arba yra bendrinamas su kitais žmonėmis.

## Jo įjungimas

Atidarykite workflow, panaikinkite visų mazgų pasirinkimą ir workflow lygio **Ypatybės** skydelyje įjunkite **Šifruoti vykdymo istoriją**. Jį gali keisti tik workflow savininkas; bendradarbiai mato jo būseną. Kiekvienas pakeitimas audituojamas kaip `workflow.run_history_encryption` su `enabled=true` arba `enabled=false`.

Nustatymas galioja nuo to momento:

- Vykdymai, įrašyti jam esant įjungtam, šifruojami, nepaisant to, kas juos pradėjo: webhook, triggeriai, cron, MCP, portalas, lentos, dashboard valdikliai ir redaktoriaus bandomieji vykdymai drobėje.
- Sub-workflow vykdymai, kuriuos pradėjo šifruotas vykdymas, taip pat šifruojami.
- Išjungimas nieko neiššifruoja. Vykdymai, įrašyti jam esant įjungtam, lieka šifruoti.

## Kas saugoma

| Vykdymo dalis | Saugoma kaip |
|-----------------|-----------|
| Įvestys, išvestys | Šifruota |
| Mazgų išvestys, klaidos, įrankių kvietimai, peržiūros informacija | Šifruota |
| Kurie mazgai veikė, jų būsena ir trukmė | Paprastu tekstu, kad laiko juostos, analitika ir įspėjimai toliau veiktų |
| Būsena, pradžios laikas, trukmė, trigger, instancija | Paprastu tekstu, kaip ir kiekvieno vykdymo atveju |

Kol vykdymas dar vyksta, registro eilutė, iš kurios jį nuskaito kitos instancijos, saugo jo įvestis ir mazgų rezultatus taip pat užantspauduotus.

Vykdymas, kuris laukia [vienalaikių vykdymų eilėje](./webhooks.md#concurrency-limit-and-queued-runs) arba eina per [Apkrovos paskirstymą](./cluster.md), taip pat palieka eilės eilutę. Jo įvestys ir rezultato išvesties dalis užantspauduojamos tuo pačiu raktu, o jį vykdanti instancija jas iššifruoja atmintyje.

Nustatymas apima vykdymo istoriją. LLM ir Agent kvietimai taip pat įrašomi kaip [Traces](../tabs/traces-tab.md), kurie saugomi atskirai nuo vykdymo istorijos.

Šifravimas yra AES-256-GCM. Kiekvienas vykdymas užantspauduojamas raktu, kuris priklauso workflow savininkui ir išvedamas iš atsitiktinės paslapties, saugomos tam naudotojui. Paslaptis apvyniojama serverio `ENCRYPTION_KEY`, jos niekada negrąžina joks API, ir [raktų rotacija](./security.md#rotating-the-key) ją iš naujo užšifruoja kaip kredencialus. Kiekvienas šifruotas tekstas susietas su savo vykdymu, todėl jo negalima nukopijuoti į kitą.

## Vykdymo atrakinimas

Šifruoti vykdymai rodo spynos piktogramą abiejuose istorijos dialoguose. Pasirinkus vieną, jo duomenų vietoje rodoma **Šifruotas vykdymas**.

1. Spustelėkite **Atrakinti**.
2. Patvirtinkite dialoge. Jis praneša, kad Jūsų paskyra, workflow, vykdymas ir laikas bus įrašyti į audito žurnalą.
3. Vykdymas atidaromas su jo įvestimis, išvestimis ir mazgų rezultatais likusiai sesijai.

Istorijos dialogai niekada negauna šifruoto vykdymo duomenų prieš jį atraktinus, todėl jie iš anksto nekeliauja per tinklą. Atrakinimui reikia bent workflow skaitymo prieigos, ir jis audituojamas kaip `workflow.history_unlock` vienodai savininkams, bendradarbiams ir administratoriams, su laukais `permission` ir `owned`. Atmestas atrakinimas audituojamas su `outcome=denied`.

Užrakinto vykdymo negalima perkelti į drobę nei su **Bring to Canvas**, nei dukart spustelėjus, kol jis neatrakintas. Vykdymo nuoroda į užrakintą vykdymą pirmiausia klausia **Atidaryti šį šifruotą vykdymą?**, o patvirtinimas yra tas pats audituotas atrakinimas.

Istorijos paieška vykdoma serveryje, kuris šifruotą vykdymą sutapatina tik pagal jo workflow, būseną ir trigger. Šioje sesijoje atrakinti vykdymai taip pat sutapatinami pagal jų turinį Jūsų naršyklėje, abiejuose istorijos dialoguose.

## Vykdomo vykdymo stebėjimas

Kai drobė prisijungia prie tokio workflow vykdymo, kuris dar vyksta arba laukia [peržiūros](./human-in-the-loop.md), per **Atidaryti tiesiogiai**, vykdymo nuorodą ar ką nors stebint, ji pirmiausia klausia **Stebėti šį šifruotą vykdymą?** (arba pristabdytam vykdymui **Atidaryti šį šifruotą vykdymą?**). Redaktoriuje pradėtas vykdymas, kuris sustoja peržiūrai, taip pat klausia prieš drobei toliau jį stebint. Niekas neperduodama srautu prieš patvirtinimą. Patvirtinimas audituojamas kaip `workflow.live_run_unlock`, o tada vykdymas perduodamas srautu su jo įvestimis ir mazgų rezultatais, įskaitant galutinį rezultatą. Asmuo, pradėjęs vykdymą redaktoriuje, jį stebi tiesiogiai.

[Heym Work](./heym-work.md) rodo šifruotus vykdymus taip pat skiltyje Veikla ir Greitajame Dėkle bei atrakina juos tuo pačiu audituotu veiksmu.

## Kas praleidžia šifruotus vykdymus

Visa kita, kas nuskaito vykdymų turinį, praleidžia šifruotus vykdymus ir nurodo, kiek jų praleido:

| Skaitytuvas | Elgsena |
|--------|----------|
| Pokalbis `get_workflow_run_history` (taip pat `heym_chat` per MCP) | Išvardija vykdymus be šifruotų, prideda `encrypted_runs_skipped`; atsisako šifruoto vykdymo informacijos |
| Pokalbis `get_recent_executions` | Praleidžia šifruotus vykdymus, prideda `encrypted_runs_skipped` |
| [Heym mazgas](../nodes/heym-node.md) **Get Execution History** | Praleidžia šifruotus vykdymus iš `executions`, prideda `encrypted_skipped` |
| Vykdymo būsenos URL ir MCP `heym_execution_status` | Grąžina išvestis tik vykdymą pradėjusiam kvietėjui su `status_token` (MCP: `run_token`), kurį grąžino jo eilėje buvęs atsakymas; visi kiti gauna būseną su `encrypted: true` ir be išvesčių |
| [Vertinimų](../tabs/evals-tab.md) pavyzdinės įvestys | Naudoja naujausią vykdymą, kuris nėra šifruotas |
| Istorijos paieška | Sutapatina šifruotų vykdymų workflow pavadinimą, būseną ir trigger, niekada jų turinio |

Skaičiai ir trukmės vis dar apima šifruotus vykdymus, todėl [Analitika](../tabs/analytics-tab.md), [Įspėjimai](../tabs/alerts-tab.md) ir būsenos pasiskirstymai nesikeičia. Darbas, kuris tęsia pristabdytą vykdymą, pavyzdžiui, [Human-in-the-Loop](./human-in-the-loop.md) atnaujinimas arba [Lentos](../tabs/board-tab.md) grandinė, iššifruoja serveryje, kad galėtų tęsti, ir niekada nerodo duomenų.

## Susiję

- [Vykdymo istorija](./execution-history.md)
- [Audito žurnalas](./audit.md)
- [Saugumas](./security.md)
- [Workflow analizė](./workflow-analysis.md)
