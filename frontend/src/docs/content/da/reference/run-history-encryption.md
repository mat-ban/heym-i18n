# Kryptering af kørselshistorik

Kryptering af kørselshistorik holder input, output og noderesultater fra et workflows kørsler krypteret på disk. Ingen ser dem som standard, hverken workflow-ejeren eller instansadministratorer. Når nogen har brug for en kørsel, låser de den op i [Kørselshistorik](./execution-history.md), serveren dekrypterer den til netop denne forespørgsel, og oplåsningen skrives til [audit-loggen](./audit.md).

## Hvornår den skal bruges

Brug den til produktionsworkflows, hvis kørsler bærer data, som mennesker ikke bør gennemse: personoplysninger fra formularer, chats og indbakker, HR- og lønningstrin, patient- eller kunderegistre, betalingsoplysninger. Workflowet fortsætter med at køre og beholder sin historik; kun indholdet er forseglet, og åbning af det er en registreret beslutning i stedet for et klik, som enhver kan foretage.

Rapporten [Workflow-analyse](./workflow-analysis.md) foreslår at slå den til, når et workflow ser ud til at behandle personoplysninger eller er delt med andre mennesker.

## Sådan slås den til

Åbn workflowet, fjern markeringen af alle noder, og slå **Krypter kørselshistorik** til i panelet **Egenskaber** på workflowniveau. Kun workflow-ejeren kan ændre den; bidragydere ser dens tilstand. Hver ændring registreres i audit-loggen som `workflow.run_history_encryption` med `enabled=true` eller `enabled=false`.

Indstillingen gælder fra det øjeblik:

- Kørsler, der skrives, mens den er slået til, krypteres, uanset hvad der startede dem: webhooks, triggers, cron, MCP, Portalen, boards, dashboard-widgets og testede kørsler i editoren på canvas.
- Underworkflow-kørsler, der startes af en krypteret kørsel, krypteres også.
- Slå den fra dekrypterer intet. Kørsler, der blev registreret, mens den var slået til, forbliver krypterede.

## Hvad der gemmes

| Del af kørslen | Gemmes som |
|-----------------|-----------|
| Input, output | Krypteret |
| Noderesultater, fejl, værktøjskald, gennemgangsdetaljer | Krypteret |
| Hvilke noder der kørte, deres status og varighed | Ukrypteret, så tidslinjer, analyser og alarmer fortsætter med at virke |
| Status, starttid, varighed, trigger, instans | Ukrypteret, som for enhver kørsel |

Mens en kørsel stadig er i gang, holder den registerrække, som andre instanser læser den fra, dens input og noderesultater forseglet på samme måde.

En kørsel, der venter i en [concurrency-kø](./webhooks.md#concurrency-limit-and-queued-runs) eller går gennem [Lastfordeling](./cluster.md), efterlader også en række i køen. Dens input og outputdelen af dens resultat forsegles med den samme nøgle, og den instans, der kører den, dekrypterer dem i hukommelsen.

Indstillingen dækker kørselshistorik. LLM- og Agent-kald registreres også som [Traces](../tabs/traces-tab.md), som holdes adskilt fra kørselshistorikken.

Krypteringen er AES-256-GCM. Hver kørsel forsegles med en nøgle, der tilhører workflow-ejeren, og som udledes af en tilfældig hemmelighed, der opbevares for den bruger. Hemmeligheden indpakkes med serverens `ENCRYPTION_KEY`, returneres aldrig af nogen API og krypteres igen af [nøglerotation](./security.md#rotating-the-key) ligesom legitimationsoplysninger. Hver ciphertext er bundet til sin egen kørsel, så den kan ikke kopieres over til en anden.

## Låse en kørsel op

Krypterede kørsler viser et låseikon i begge historikdialoger. Når man vælger en, vises **Krypteret kørsel** i stedet for dens data.

1. Klik på **Lås op**.
2. Bekræft i dialogboksen. Den fortæller, at kontoen, workflowet, kørslen og tidspunktet skrives til audit-loggen.
3. Kørslen åbnes med sine input, output og noderesultater for resten af sessionen.

Historikdialogerne modtager aldrig data fra en krypteret kørsel, før den er låst op, så den rejser ikke over netværket på forhånd. Oplåsning kræver mindst læseadgang til workflowet og registreres i audit-loggen som `workflow.history_unlock` for ejere, bidragydere og administratorer på samme måde, med felterne `permission` og `owned`. En afvist oplåsning registreres med `outcome=denied`.

En låst kørsel kan ikke bringes til canvas, hverken med **Bring to Canvas** eller ved at dobbeltklikke på den, før den er låst op. Et kørselslink til en låst kørsel spørger først **Åbn denne krypterede kørsel?**, og bekræftelse er den samme registrerede oplåsning.

Historiksøgning kører på serveren, som kun matcher en krypteret kørsel efter dens workflow, status og trigger. Kørsler, der er låst op i denne session, matches også efter deres indhold, i browseren, i begge historikdialoger.

## Overvågning af en kørende kørsel

Når canvas tilslutter sig en kørsel af et sådant workflow, der stadig kører eller venter på en [gennemgang](./human-in-the-loop.md), via **Open live**, et kørselslink eller ved at følge nogen, spørger den først **Overvåg denne krypterede kørsel?** (eller **Åbn denne krypterede kørsel?** for en kørsel sat på pause). En kørsel, der blev startet i editoren, og som sætter på pause til gennemgang, spørger også, før canvas fortsætter med at følge den. Intet streames, før der bekræftes. Bekræftelsen registreres i audit-loggen som `workflow.live_run_unlock`, og kørslen streames derefter med sine input og noderesultater, inklusive sit endelige resultat. Den, der startede en kørsel i editoren, overvåger den direkte.

[Heym Work](./heym-work.md) viser krypterede kørsler på samme måde i Aktivitet og i Hurtigpanel og låser dem op gennem det samme registrerede trin.

## Hvad springer krypterede kørsler over

Alt andet, der læser kørselsindhold, udelader krypterede kørsler og angiver, hvor mange der blev udeladt:

| Læser | Adfærd |
|--------|----------|
| Chat `get_workflow_run_history` (også `heym_chat` over MCP) | Viser kørsler uden krypterede, tilføjer `encrypted_runs_skipped`; afviser detaljerne for en krypteret kørsel |
| Chat `get_recent_executions` | Udelader krypterede kørsler, tilføjer `encrypted_runs_skipped` |
| [Heym-noden](../nodes/heym-node.md) **Get Execution History** | Udelader krypterede kørsler fra `executions`, tilføjer `encrypted_skipped` |
| Kørslens status-URL og MCP `heym_execution_status` | Returnerer kun output til den kalder, der startede kørslen, med `status_token` (MCP: `run_token`) som dens svar i køen returnerede; alle andre får status med `encrypted: true` og ingen output |
| [Evals](../tabs/evals-tab.md) eksempelinput | Bruger den seneste kørsel, der ikke er krypteret |
| Historiksøgning | Matcher workflowets navn, status og trigger for krypterede kørsler, aldrig deres indhold |

Antal og varigheder inkluderer stadig krypterede kørsler, så [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) og statusopdelinger er uændrede. Arbejde, der fortsætter en kørsel sat på pause, såsom en genoptagelse af [Human-in-the-Loop](./human-in-the-loop.md) eller en [Board](../tabs/board-tab.md)-kæde, dekrypterer på serveren for at fortsætte og viser aldrig dataene.

## Relateret

- [Kørselshistorik](./execution-history.md)
- [Audit Logging](./audit.md)
- [Sikkerhed](./security.md)
- [Workflow-analyse](./workflow-analysis.md)
