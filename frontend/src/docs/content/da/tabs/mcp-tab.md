# MCP- / A2A-fanen

**MCP**-fanen konfigurerer integration af Model Context Protocol (MCP), og som [Agent2Agent](https://github.com/google/A2A) (A2A 1.0)-servere, som andre agenter kan delegere opgaver til. MCP gør det muligt for AI-klienter (Claude, ChatGPT, Gemini, Cursor og andre MCP-kompatible værktøjer) at kalde Heym-workflows som værktøjer.

Heym understøtter to tilstande: en **standardserver**, der eksponerer alle MCP-aktiverede workflows under et enkelt endpoint, og **navngivne servere**, der giver hver logisk gruppe af workflows sin egen dedikerede URL og API-nøgle.

Begge tilstande kan eksponere to typer værktøjer: individuelle **workflows** og **Heym Chat-værktøjet** – hele [Chat-fanens](./chat-tab.md) motor bag ét `heym_chat`-værktøj.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ Se MCP-demo</a></p>

## Standardserver for MCP

Standardserveren er altid tilgængelig på `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Alle workflows med MCP aktiveret vises som værktøjer her.

### MCP API-nøgle

- Nøgler gemmes som SHA-256-digests, så Heym kan ikke vise en eksisterende nøgle. Fanen rapporterer kun, om der er angivet en, ikke hvad den er.
- **Generer** / **Regenerer** – Den nye nøgle vises én gang, lige efter oprettelse. Kopier den her; genindlæsning af fanen skjuler den permanent.
- Anvend denne nøgle, når Claude Desktop, Cursor eller andre MCP-klienter skal forbindes til Heym
- Mistet en nøgle? Regenerer den. Den forrige nøgle ophører med at virke med det samme.

### Forbindelsesmetoder

- **API-nøgle** – Brug MCP API-nøglen til programmatiske forbindelser. Fanen kan kopiere en klar-til-brug JSON-konfiguration og inkluderer en **Tilføj til Cursor**-knap til opsætning med ét klik i Cursor.
- **Claude** – Fanen viser MCP-serverens URL og opsætningsinstruktioner til Claude. Efterlad OAuth Client ID og Secret tomme; Claude registrerer automatisk og autentificerer via Heym OAuth.
- **ChatGPT** – Fanen viser MCP-serverens URL og opsætningstrin for en ChatGPT-app. Slå udviklertilstand til, opret en app med URL'en, og vælg OAuth; ChatGPT registrerer sig automatisk.
- **Gemini** – Fanen viser MCP-serverens URL og opsætningstrin for en brugerdefineret Gemini-app: i gemini.google.com skal du vælge **Settings → Connected Apps → Add a custom app**, indsætte URL'en og lade **Advanced features** være lukket; Gemini registrerer sig automatisk og godkender via Heym OAuth. Når forbindelsen er oprettet, fungerer Heym også i Gemini-mobilappen.

### MCP-toggle for workflow

Hvert workflow kan eksponeres som et MCP-værktøj:

- **Aktivér** – Workflowets værktøjer bliver tilgængelige for alle klienter forbundet til standardserveren
- **Deaktivér** – Workflowet eksponeres ikke

Workflow-kort viser beskrivelsen og en forhåndsvisning af inputfeltnavne, så det er muligt at se, hvad hvert værktøj forventer, før det aktiveres.

Et workflows værktøjsnavn er dets navn med små bogstaver, hvor mellemrum og bindestreger bliver understreger, og øvrig tegnsætning fjernes: "Invoice sync" bliver `invoice_sync`. Når to eksponerede workflows ender med samme navn, får hver især stadig sit eget værktøj: én beholder det enkle navn, og de øvrige får `_2`, `_3` og så videre. Dine egne workflows kommer før dem, der er delt med dig (på en navngivet server serverejerens), og inden for hver gruppe kommer den ældste først. Et workflow med højere rang kan dog stadig overtage det enkle navn: et ældre eget workflow omdøbt til det navn, eller et ældre delt, da det enkle navn lå på et andet delt workflow. Et workflow, hvis navn bliver et af Heyms egne værktøjer, `heym_chat` eller `heym_execution_status`, starter på `_2`. Giv eksponerede workflows forskellige navne, når klienter kalder dem ved navn.

### Kørsler i kø og heym_execution_status

Et workflow med en [samtidighedsgrænse](../reference/webhooks.md#concurrency-limit-and-queued-runs) kan være optaget, når en klient kalder det. Kaldet returnerer straks et resultat, der ikke er en fejl:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

Klienten poller værktøjet `heym_execution_status` med dette `execution_id`. Det returnerer samme krop som [status-URL'en](../reference/webhooks.md#status-url): `queued` med den aktuelle position, `running`, derefter `success` eller `error` med outputtene. For et workflow med [krypteret kørselshistorik](../reference/run-history-encryption.md) indeholder det køede resultat også et `run_token`; send det til `heym_execution_status` som `run_token` for at få output, som ellers kommer tilbage som `null` med `encrypted: true`. Det finder kun kørsler af workflows, som den samme server udstiller. Værktøjet vises på standardserveren og på hver navngiven server kun, så længe mindst ét af dens workflows har en samtidighedsgrænse. Når køen er fuld, returnerer kaldet fejlen "Concurrency queue is full".
## Heym-agent

Sektionen **Heym-funktioner** omdanner Chat-fanens motor til ét MCP-værktøj ved navn `heym_chat`. Aktiver det på standardserveren, på enhver navngiven server eller på begge – hver overflade har sin egen toggle og modelvalg.

Når det er aktiveret, vises `heym_chat` i `tools/list` sammen med workflow-værktøjerne. En MCP-klient sender én besked på naturligt sprog, og Heym-motoren tager det derfra med samme evner som Chat-fanen har:

- Opret et workflow, testkør det med eksempelinput, ret det til, og afslut når en kørsel gennemføres (se [Build-tilstand](#build-mode))
- Inspicer og kør dine eksisterende workflows
- Rapporter analytics, seneste kørsler og kommende cron-planer
- Forklare hvor arbejdsgange fejler og hvorfor de er langsomme: de arbejdsgange der kørte mest, fejlede mest og er langsomst, samt de nodetyper med mest tid, fejl og kald i løbet af de sidste 1, 3 eller 6 timer, 24 timer, 7 eller 30 dage eller nogensinde
- Rapporter kørehistorikken for ét workflow: hvor mange gange det er kørt, statusfordeling, hvornår det kørte, og på anmodning input, output og fejl pr. node for en enkelt kørsel
- Rapporter, hvad der kører lige nu: hvor mange eksekveringer der er aktive, deres workflownavne, hvor længe hver har kørt, hvilken node hver er på, og et link til den aktive kørsel
- Læs boards, kolonner og kortdetaljer direkte med board-værktøjer, og opret kort efter anmodning. Se [fanen Board](./board-tab.md).
- Opremse dashboards (Heym Work-sider) og deres widgets, finde ud af hvilket dashboard en arbejdsgang er på, tilføje en ny widget og opbygge dens arbejdsgang, placere en eksisterende arbejdsgang som en widget, omdøbe eller slette widgets eller rydde op i layoutet (se [Dashboard › Fra Chat og MCP](./dashboard-tab.md#from-chat-and-mcp))
- Inspicere datatabeller og rækker, oprette tabeller, tilføje eller fjerne kolonner, indsætte, opdatere eller slette rækker og koble tabeller ind i arbejdsgange
- Vis dine vidensbaser ([vector stores](./vectorstores-tab.md)) og dokumenterne i hver, og besvar spørgsmål ud fra deres indhold med kildedokumenterne: når en vidensbases navn eller beskrivelse passer til et spørgsmål, søger `heym_chat` i den, før et workflow køres
- Oprette, redigere og køre evalueringspakker til prompts og agenter ([Eval suites](./evals-tab.md#from-chat-and-mcp)), inklusive en agents udgangspunkt: rapporteret, bygget ud fra kørsler eller angivet numerisk. Resultatet lister Evals-linket for hver gemt pakke.
- Opret eller opdater dine legitimationsoplysninger på Heyms egen side (se [Legitimationsoplysninger](#legitimationsoplysninger))
- Læs teams og globale variabler, og søg i dokumentationen
- Når [Heym Work](../reference/heym-work.md) er forbundet, svar fra det som dig: hjørnerne i din verden og deres datatabeller, hvor mange flows du har, og hvordan de sidst kørte, dine skills med antal og detaljer, Discover-søgninger og deres resultater, start en ny Discover-søgning, og søg i Heym Works dokumentation (se [Chat › Spørgsmål om Heym Work](./chat-tab.md#spørgsmål-om-heym-work))
- Godkend, rediger eller afvis afventende human-in-the-loop-godkendelser

Funktioner tilføjet til Chat-fanen senere bliver automatisk tilgængelige via `heym_chat` – der er ingen per-funktions-toggle at holde synkroniseret.

Disse funktioner kører inde i `heym_chat`: `tools/list` viser `heym_chat` og dine arbejdsgangsværktøjer, aldrig chattens interne værktøjer såsom dem til evalueringspakker.

### Build-tilstand

`heym_chat` kører altid Chat-motoren i build-tilstand. I ét kald kan assistenten gemme et nyt workflow, køre det med realistiske eksempelinput, læse kørselsrapporten, rette det der fejlede og køre det igen – op til fem testkørsler pr. kald. Når den seneste kørsel af den seneste gemte version gennemføres, afslutter den med et resumé på én sætning, og svaret slutter med `Verified: the latest test run of the saved workflow passed.`

Når et kald opretter eller redigerer et workflow, viser svaret hvert enkelt med dets fulde editor-link, såsom `https://heym.example.com/workflows/<id>`, og linkene inde i assistentens svar er også fulde links. De bruger din konfigurerede Heym-adresse (`FRONTEND_URL`) og åbner for personer, der er logget ind på Heym og har adgang til dette workflow.

- Testkørsler er rigtige kørsler. Deres sideeffekter udføres, og de fremgår af workflowets kørselshistorik som enhver anden kørsel.
- Gem handlinger følger editorens sti: en ændring af grafen bevarer den tidligere graf i workflowets **Edit History**.
- For at ændre et workflow, den tidligere har oprettet, skal du fortsætte tråden med samme `conversation_id`. Assistenten opdaterer det pågældende workflow i stedet for at oprette et nyt, og den ændrer kun workflows, du har rettigheder til at redigere.
- Når de fem testkørsler er brugt op, stopper assistenten og forklarer, hvad der stadig fejler.

Datatabeller er anderledes. En tabel indeholder ingen hemmeligheder, så `heym_chat` kan liste tabellerne, spørge hvilken et workflow skal bruge, og oprette en ny med dens kolonner. Den læser eller skriver aldrig rækker.

### Legitimationsoplysninger

`heym_chat` ser de legitimationsoplysninger, du ejer, og dem, der er delt med dig, efter navn og type, på samme måde som fanen Chat. Når et workflow, den bygger, har brug for legitimationsoplysninger, spørger den, hvilke der skal bruges, som et spørgsmål i resultatet. Svar med det samme `conversation_id`.

For at tilføje legitimationsoplysninger eller opdatere nogle, du ejer, åbner assistenten Heyms formular på en Heym-side, `/credentials/setup/<id>`. Du logger ind på Heym der, indtaster nøglen eller forbinder kontoen og gemmer. Værdien sendes direkte til Heym: MCP-klienten og dens model modtager kun legitimationsoplysningernes navn og type. Indsæt ikke nøgler i MCP-klienten; bed om formularen i stedet.

| Klient | Hvad der sker |
|--------|---------------|
| Understøtter MCP URL-elicitering | Klienten beder dig om at åbne Heym-siden. Kaldet venter, mens du udfylder formularen (op til ti minutter), og fortsætter derefter med de nye legitimationsoplysninger. |
| Alt andet | Resultatet indeholder linket og beder klienten om at kalde `heym_chat` igen med `wait_for_credential_form`. Det kald venter op til fem minutter, mens du udfylder formularen, og genoptager derefter samtalen. Hvis klienten ikke venter, gem formularen og svar med det samme `conversation_id`; det næste kald ved, at formularen blev gemt, og hvilke legitimationsoplysninger den oprettede. |

Siden åbnes kun for den Heym-konto, der startede anmodningen, så et videresendt link er ubrugeligt for alle andre. En formular forbliver åben i 24 timer og kan afvises fra siden. Når du gemmer eller afviser den, viser trinnet i fanen Chats samtale resultatet.


### Agenthukommelse

Bed `heym_chat` om at føje viden til en agent, for eksempel: "Føj disse produktfakta til supportagentens hukommelse: …". Teksten indsættes i agentens [vedvarende hukommelsesgraf](../reference/agent-persistent-memory.md) med agentens egne legitimationsoplysninger og model, på samme måde som **AI insert** i grafredigeringen, højst 24.000 tegn pr. indsættelse. Når agentens vedvarende hukommelse er slået fra, slår samme trin den til som en normal gemning, bevaret i workflowets Edit History.

Når din besked allerede indeholder viden, indsættes den med det samme. Når den ikke gør, for eksempel "Slå supportagentens hukommelse til, jeg vil tilføje nogle fakta", spørger Heym, hvad der skal indsættes:

| Klient | Hvad der sker |
|--------|--------------|
| Understøtter MCP-formularelicitering | Klienten viser et fritekstfelt, der angiver workflowet, agenten og om hukommelsen slås til. Kaldet venter op til fem minutter; det, du skriver, indsættes. Afvisning eller tomt felt ændrer intet. |
| Alt andet | Resultatet indeholder spørgsmålet. Svar med teksten og samme `conversation_id`, så indsætter assistenten den. |

Indsættelse kræver skriveadgang til workflowet, og agenten skal have en legitimationsoplysning og en model.

### Legitimationsoplysninger og model

`heym_chat` kører motoren på Heym-kontoen, så den har brug for sin egen LLM-legitimationsoplysning:

| Felt | Adfærd |
|-------|----------|
| **Legitimationsoplysninger** | Vælg enhver OpenAI-, Google- eller Brugerdefineret legitimationsoplysning, der er tilgængelig. Forududfyldt fra den foretrukne legitimationsoplysning i [Indstillinger](../reference/user-settings.md), når der ikke er valgt en. |
| **Model** | Indlæst fra den valgte legitimationsoplysning. Forududfyldt fra den foretrukne model, når legitimationsoplysningen matcher. |

Hvis noget mangler, vises værktøjet stadig i `tools/list`, men hvert kald returnerer en fejl, der beder om at fuldføre opsætningen i denne fane.


LLM- og Agent-noder i et workflow, som `heym_chat` bygger, kører på disse legitimationsoplysninger og denne model, inklusive legitimationsoplysninger, som nogen har delt med dig, så testkørsler fungerer uden yderligere opsætningstrin. Når `heym_chat` redigerer et workflow, beholder LLM- og Agent-noder, der allerede har legitimationsoplysninger, disse sammen med deres model.
### Argumenter og historik

| Argument | Påkrævet | Beskrivelse |
|----------|----------|-------------|
| `message` | Ja | Instruktionen eller spørgsmålet på naturligt sprog. |
| `conversation_id` | Nej | En `conversation_id` fra et tidligere `heym_chat`-resultat for at fortsætte den tråd. |
| `wait_for_credential_form` | Nej | Med `conversation_id`: vent, indtil brugeren gemmer eller afviser legitimationsformularen, som tråden åbnede, og send derefter `message`. |

Hvert kald skrives til [Chat-fanens](./chat-tab.md) historik som en normal samtale, markeret med et stik-ikon i samtaleoversigten. Beskeder, værktøjskort og afklaringspauser ser nøjagtigt ud som en samtale startet manuelt, og det er muligt at åbne tråden og fortsætte samtalen i browseren. Hvert resultat returnerer sin `conversation_id`, så MCP-klienten kan fortsætte den samme tråd i stedet for at åbne en ny ved hvert kald.

Når assistenten har brug for afklaring, pauser den og gør opmærksom på det; svar med oplysningerne ved at bruge den samme `conversation_id`.
### Aktivér A2A

Når Heym-agenten er slået til, viser kortet et afkrydsningsfelt til **Aktivér A2A**. Markér det, og andre agenter kan sende opgaver til Heym-agenten via Agent2Agent-protokollen (A2A 1.0). Kortet viser derefter URL'en til **Agent Card** og slutpunktet **JSON-RPC endpoint**, hver med en kopieringsknap, samt en `curl`-kommando til at hente kortet. A2A bruger samme nøgle og OAuth-login som MCP. Deaktivering af agenten slår også A2A fra. Se [A2A](../reference/a2a.md) for metoder, opgavestatuser og et eksempel.

### Forløb

Et længerevarende `heym_chat`-kald rapporterer hvad agenten foretager sig som MCP-forløb (`notifications/progress`), med de formuleringer der vises i Chat-fanen, for eksempel `Tester arbejdsgangen · forsøg 2/5`. Klienter, der nulstiller deres timeout ved forløbsmeddelelser, venter fortsat, mens agenten arbejder.

## Navngivne MCP-servere

Navngivne servere gør det muligt at segmentere workflows i isolerede MCP-endpoints. Hver server har sin egen URL og API-nøgle, så forskellige AI-klienter, teams eller brugsscenarier kan forbinde til præcis de workflows, de har brug for.

### Oprettelse af navngiven server

1. Indtast et navn i inputfeltet i bunden af MCP-fanen (f.eks. **CRM-værktøjer**)
2. Klik på **Opret** – en ny serverkort vises umiddelbart
3. Klik på kortet for at udvide det

### Indstillinger pr. server

Hvert serverkort viser:

| Indstilling | Beskrivelse |
|---------|-------------|
| **SSE-endpoint** | Unik URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API-nøgle** | Uafhængig nøgle, vises kun én gang ved generering eller regenerering. Kopier den med det samme; den lagres hashet og kan ikke vises senere |
| **Sådan forbindes** | **Kopier JSON** kopierer den klar-til-indsættelse MCP-konfiguration; **Tilføj til Cursor** installerer den med ét klik |
| **Heym Capabilities** | Slå Heym-agenten (`heym_chat`) til eller fra for denne server, og vælg dens credential og model |
| **Aktivér A2A** | Serverens egen A2A-kontakt med sit eget Agent Card på `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Aktivér A2A** | Serverens egen A2A-kontakt med sit eget Agent Card på `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Tildelte workflows** | Vælg hvilke af workflowene denne server skal eksponere |

### Workflow-tildeling

Workflow-tildeling er pr. server og uafhængig af standardserverens tilknytning. Et workflow kan være aktiveret på standardserveren og på flere navngivne servere samtidigt, eller på ingen af dem.

Ved at slå et workflow til eller fra flyttes det til toppen af den tildelte liste, så den række, der lige er ændret, forbliver synlig i stedet for at forsvinde ved scrolling.

### Autentificering

Navngivne servere understøtter de samme autentificeringsmetoder som standardserveren:

- **X-MCP-Key-header** – Send serverens API-nøgle direkte (API-klienter, Cursor). Kun header: nøgler accepteres ikke som en `?key=`-forespørgselsparameter, da URL'er ender i adgangslogs, proxy-logs og browserhistorik.
- **Claude, ChatGPT og Gemini OAuth** – Tilføj serverens URL til klientens connectors eller brugerdefinerede apps; lad legitimationsoplysninger være tomme, og klienten registrerer sig automatisk via OAuth. Bearer-tokenet skal sendes i `Authorization`-headeren, ikke som `?token=`.
- **Session-token** – Udstedt under SSE-håndtrykket; begrænset til den specifikke server, så tokens fra én navngiven server ikke kan få adgang til en anden. Denne kortlivede `?session=`-parameter påvirkes ikke.

### Sletning af navngiven server

Klik på **X**-ikonet på en serverkorts header. Sletning fjerner serveren og alle dens workflow-tildelinger; workflowene selv påvirkes ikke.

## SSE-endpoint

| Server | Endpoint |
|--------|----------|
| Standard | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Navngiven | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Begge endpoints understøtter SSE-transport (GET, MCP-specifikation 2024-11-05) og Streamable HTTP-transport (POST, MCP-specifikation 2025-03-26). Claude, ChatGPT og Gemini bruger OAuth 2.1 / PKCE til sikker login på begge.

## Relateret

- [Hvorfor Heym](../getting-started/why-heym.md) – MCP som førsteklasses primitiv i Heym
- [Agent-node](../nodes/agent-node.md) – Agent-node med MCP-værktøjsunderstøttelse
- [Agentarkitektur](../reference/agent-architecture.md) – MCP-klient, værktøjsdistribution, orchestrator
- [Triggers](../reference/triggers.md) – MCP som workflow-indgangspunkt
- [Chat-fane](./chat-tab.md) – Motoren bag `heym_chat`-værktøjet
- [Workflows-fane](./workflows-tab.md) – Opret og administrer workflows
- [Nodetyper](../reference/node-types.md) – Oversigt over AI-noder
- [Kontekstuel showcase](../reference/contextual-showcase.md) – Kompakt sidevejledning til dashboard-overflader

### Memory tools: get_user_memory and set_user_memory

The default server always lists two more tools, with or without `heym_chat`, so any MCP client shares one memory with Heym's Chat and Heym Work. The memory is your [User Rules](../reference/user-settings.md#user-rules-as-memory).

| Tool | Arguments | Returns |
|------|-----------|---------|
| `get_user_memory` | none | `content` (your User Rules), `revision`, `length`, `max_length` |
| `set_user_memory` | `mode` (`append` or `replace`), `content`, `revision` (required for `replace`) | `status` (`added`, `replaced`, `unchanged`, `conflict`, `refused`) and the memory after the write |

- `append` adds one line.
- `replace` rewrites the whole text and only lands when `revision` matches the stored text. On `conflict`, the result carries the current text and revision to merge and retry.
- Text that looks like an API key, token, password or other credential is refused, and nothing is saved.
- Named servers do not list these tools. A workflow named `get_user_memory` or `set_user_memory` is not listed on the default server.
