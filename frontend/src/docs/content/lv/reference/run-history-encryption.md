# Izpildes vēstures šifrēšana

Izpildes vēstures šifrēšana saglabā workflow izpildes ievades, izvades un mezglu rezultātus šifrētus miera stāvoklī. Pēc noklusējuma tos neredz neviens, tostarp workflow īpašnieks un instanču administratori. Kad kādam ir nepieciešama izpilde, viņš to atbloķē [Izpildes vēsturē](./execution-history.md), serveris to atšifrē šim vienam pieprasījumam, un atbloķēšana tiek ierakstīta [audita žurnālā](./audit.md).

## Kad to izmantot

Izmantojiet to produkcijas workflow, kuru izpildes satur datus, ko cilvēkiem nevajadzētu pārlūkot: personas dati no formām, čatiem un iesūtnēm, personāla un algu soļi, pacientu vai klientu ieraksti, maksājumu dati. Workflow turpina darboties un saglabā savu vēsturi; tikai saturs ir aizzīmogots, un tā atvēršana ir reģistrēts lēmums, nevis klikšķis, ko var veikt ikviens.

[Workflow analīze](./workflow-analysis.md) atskaite iesaka to ieslēgt, kad workflow šķietami apstrādā personas datus vai ir koplietots ar citiem cilvēkiem.

## Tās ieslēgšana

Atveriet workflow, noņemiet visu mezglu atlasi un workflow līmeņa **Īpašības** panelī ieslēdziet **Šifrēt izpildes vēsturi**. To var mainīt tikai workflow īpašnieks; līdzstrādnieki redz tās stāvokli. Katra izmaiņa tiek auditēta kā `workflow.run_history_encryption` ar `enabled=true` vai `enabled=false`.

Iestatījums ir spēkā no tā brīža:

- Izpildes, kas ierakstītas, kamēr tas ir ieslēgts, tiek šifrētas neatkarīgi no tā, kas tās sāka: webhook, triggeri, cron, MCP, portāls, dēļi, dashboard logrīki un redaktora testa izpildes uz kanvas.
- Apakš-workflow izpildes, ko sākusi šifrēta izpilde, arī tiek šifrētas.
- Izslēgšana neko neatšifrē. Izpildes, kas ierakstītas, kamēr tas bija ieslēgts, paliek šifrētas.

## Kas tiek saglabāts

| Izpildes daļa | Saglabāts kā |
|-----------------|-----------|
| Ievades, izvades | Šifrēts |
| Mezglu izvades, kļūdas, rīku izsaukumi, pārskatīšanas detaļas | Šifrēts |
| Kuri mezgli darbojās, to statuss un ilgums | Vienkāršā tekstā, lai laika skalas, analītika un brīdinājumi turpinātu darboties |
| Statuss, sākuma laiks, ilgums, trigger, instance | Vienkāršā tekstā, kā katrai izpildei |

Kamēr izpilde vēl notiek, reģistra rinda, no kuras citas instances to nolasa, glabā tās ievades un mezglu rezultātus tāpat aizzīmogotus.

Izpilde, kas gaida [vienlaicības rindā](./webhooks.md#concurrency-limit-and-queued-runs) vai iet caur [Slodzes sadalījumu](./cluster.md), arī atstāj rindas rindu. Tās ievades un rezultāta izvades daļa tiek aizzīmogotas ar to pašu atslēgu, un instance, kas to izpilda, tās atšifrē atmiņā.

Iestatījums aptver izpildes vēsturi. LLM un Agent izsaukumi tiek ierakstīti arī kā [Traces](../tabs/traces-tab.md), kas tiek glabāti atsevišķi no izpildes vēstures.

Šifrēšana ir AES-256-GCM. Katra izpilde tiek aizzīmogota ar atslēgu, kas pieder workflow īpašniekam un tiek atvasināta no nejauša noslēpuma, kas glabāts šim lietotājam. Noslēpums tiek ietīts ar servera `ENCRYPTION_KEY`, to nekad neatgriež neviens API, un [atslēgu rotācija](./security.md#rotating-the-key) to atkārtoti šifrē tāpat kā akreditācijas datus. Katrs šifrētais teksts ir piesaistīts savai izpildei, tāpēc to nevar nokopēt uz citu.

## Izpildes atbloķēšana

Šifrētās izpildes rāda slēdzenes ikonu abos vēstures dialogos. Atlasot vienu, tās datu vietā tiek parādīts **Šifrēta izpilde**.

1. Noklikšķiniet uz **Atbloķēt**.
2. Apstipriniet dialogā. Tas paziņo, ka Jūsu konts, workflow, izpilde un laiks tiks ierakstīti audita žurnālā.
3. Izpilde atveras ar tās ievadēm, izvadēm un mezglu rezultātiem uz atlikušo sesiju.

Vēstures dialogi nekad nesaņem šifrētas izpildes datus pirms tās atbloķēšanas, tāpēc tie iepriekš netiek pārsūtīti pa tīklu. Atbloķēšanai nepieciešama vismaz workflow lasīšanas piekļuve, un tā tiek auditēta kā `workflow.history_unlock` vienādi īpašniekiem, līdzstrādniekiem un administratoriem, ar laukiem `permission` un `owned`. Atteikta atbloķēšana tiek auditēta ar `outcome=denied`.

Bloķētu izpildi nevar pārvietot uz kanvas ne ar **Bring to Canvas**, ne ar dubultklikšķi, līdz tā ir atbloķēta. Izpildes saite uz bloķētu izpildi vispirms jautā **Vai atvērt šo šifrēto izpildi?**, un apstiprināšana ir tā pati auditētā atbloķēšana.

Vēstures meklēšana darbojas serverī, kas šifrētu izpildi saskaņo tikai pēc tās workflow, statusa un triggera. Šajā sesijā atbloķētās izpildes tiek saskaņotas arī pēc to satura Jūsu pārlūkprogrammā, abos vēstures dialogos.

## Notiekošas izpildes vērošana

Kad kanvas pievienojas šāda workflow izpildei, kas vēl notiek vai gaida [pārskatīšanu](./human-in-the-loop.md), izmantojot **Atvērt tiešraidē**, izpildes saiti vai kāda vērošanu, tas vispirms jautā **Vai vērot šo šifrēto izpildi?** (vai apturētai izpildei **Vai atvērt šo šifrēto izpildi?**). Arī redaktorā sākta izpilde, kas apstājas pārskatīšanai, jautā pirms kanvas turpina to vērot. Nekas netiek straumēts pirms apstiprināšanas. Apstiprināšana tiek auditēta kā `workflow.live_run_unlock`, un pēc tam izpilde tiek straumēta ar tās ievadēm un mezglu rezultātiem, ieskaitot gala rezultātu. Persona, kas sāka izpildi redaktorā, to vēro tieši.

[Heym Work](./heym-work.md) rāda šifrētās izpildes tāpat sadaļā Aktivitāte un Ātrajā panelī un atbloķē tās ar to pašu auditēto soli.

## Kas izlaiž šifrētās izpildes

Viss cits, kas nolasa izpildes saturu, izlaiž šifrētās izpildes un norāda, cik daudz tika izlaists:

| Lasītājs | Darbība |
|--------|----------|
| Čats `get_workflow_run_history` (arī `heym_chat` caur MCP) | Uzskaita izpildes bez šifrētajām, pievieno `encrypted_runs_skipped`; atsakās no šifrētas izpildes detaļām |
| Čats `get_recent_executions` | Izlaiž šifrētās izpildes, pievieno `encrypted_runs_skipped` |
| [Heym mezgls](../nodes/heym-node.md) **Get Execution History** | Izlaiž šifrētās izpildes no `executions`, pievieno `encrypted_skipped` |
| Izpildes statusa URL un MCP `heym_execution_status` | Atgriež izvades tikai zvanītājam, kas sāka izpildi, ar `status_token` (MCP: `run_token`), ko atgrieza tā rindā ievietotā atbilde; visi pārējie saņem statusu ar `encrypted: true` un bez izvadēm |
| [Evals](../tabs/evals-tab.md) parauga ievades | Izmanto jaunāko izpildi, kas nav šifrēta |
| Vēstures meklēšana | Saskaņo šifrētās izpildes pēc to workflow nosaukuma, statusa un triggera, nekad pēc satura |

Skaits un ilgumi joprojām ietver šifrētās izpildes, tāpēc [Analītika](../tabs/analytics-tab.md), [Brīdinājumi](../tabs/alerts-tab.md) un statusa sadalījumi paliek nemainīgi. Darbs, kas turpina apturētu izpildi, piemēram, [Human-in-the-Loop](./human-in-the-loop.md) atsākšana vai [Board](../tabs/board-tab.md) ķēde, serverī atšifrē, lai turpinātu, un nekad neparāda datus.

## Saistītie

- [Izpildes vēsture](./execution-history.md)
- [Audita žurnālošana](./audit.md)
- [Drošība](./security.md)
- [Workflow analīze](./workflow-analysis.md)
