# Chat-fane

**Chat**-fanen giver en direkte LLM-chatgrænseflade. Den kan anvendes til at teste modeller, stille spørgsmål, køre eksisterende workflows eller oprette et nyt workflow ud fra en anmodning i naturligt sprog.

<video src="/features/showcase/chat.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/chat.webm">▶ Se Chat-demo</a></p>

## Opsætning

1. Vælg en [legitimationsoplysning](./credentials-tab.md) (API-nøgle til OpenAI, Google osv.)
2. Vælg en model fra rullemenuen (modeller indlæses fra den valgte legitimationsoplysning)
3. Begynd at skrive for at sende beskeder

En samtale kan også startes fra chatfeltet på [Workflows-fanen](./workflows-tab.md). Første besked sendes, og den nye samtale åbnes her med svaret, der allerede streames.

## Funktioner

- **Kontekst for globale variabler** – [Globale variabler](../reference/global-variables.md) er tilgængelige for LLM'en, så der kan spørges til eller refereres til lagrede værdier
- **Kontekst for workspace-skabeloner** – Delte workflow- og node-skabeloner i workspacet inkluderes som kontekst, så Chat kan besvare spørgsmål om tilgængelige skabeloner
- **Langvarig agent** – Chat fortsætter med at arbejde på backend, selv om browseren lukkes, så en samtale kan genoptages fra en anden enhed
- **Oprettelse af workflows** – Chat kan anmodes om at oprette eller sætte et workflow op, og den anvender samme Workflow AI Builder-motor som editorassistenten til at generere og gemme workflowet
- **Oprettelse af Kanban-opgaver** – Der kan naturligt anmodes om at tilføje en opgave eller oprette et kort. Chat tilføjer det til første kolonne på det ønskede board; når der findes flere boards og intet board navngives, viser Chat en board-vælger, før kortet oprettes
- **Opkøede opfølgninger** – Flere beskeder kan sendes, mens et svar streames. Opkøede beskeder bevares, kan redigeres eller slettes før start og køres i rækkefølge efter det aktive svar
- **Kanban boards** – Ask naturally to add, assign, move, update or comment on a task, list your overdue tasks or what waits for a review, or create and arrange boards and columns. When you have multiple boards and do not name one, Chat presents a board picker before creating a card. See [Board › From Chat and MCP](./board-tab.md#from-chat-and-mcp)
- **Send now** – Click **Send now** beside a queued message to stop the active reply and send that message immediately. The partial reply stays in the conversation, followed by your message and the new answer. The message keeps its files and chosen model; the other queued messages remain and resume in order afterward
- **Changing direction** – After **Send now**, your latest message controls the task. A cancelled question stays as context and is not another pending job. Interrupted requests appear as **cancelled** in Traces and run history, including ones stopped before the model answers
- **Planlægningspauser** – Når Chat har brug for planlægningsdetaljer, stilles afklarende spørgsmål, og opkøede opfølgninger sættes på pause, indtil der svares. Når planlægningssvaret er færdigt, genoptages opkøede beskeder
- **Legitimationsoplysninger** – Når et workflow, som Chat opretter eller redigerer, har brug for en legitimationsoplysning, spørger Chat hvilken der skal anvendes, tilbyder at oprette en ny i samtalen eller lader arbejdet fortsætte uden. Chat kan også anmodes om at oprette en legitimationsoplysning eller opdatere en, der ejes; den åbner legitimationsformularen i samtalen. Modellen ser kun legitimationsoplysningens navn og type, aldrig dens værdier, både for legitimationsoplysninger, du ejer, og dem, der er delt med dig. LLM- og Agent-noder, som Chat tilføjer, kører på de legitimationsoplysninger og den model, der er valgt til chatten, inklusive delte legitimationsoplysninger; når Chat redigerer et workflow, beholder dets eksisterende LLM- og Agent-noder deres legitimationsoplysninger og model. Se [AI-assistent › Legitimationsoplysninger](../reference/ai-assistant.md#credentials)
- **Dashboards** – Spørg hvilke [dashboards](./dashboard-tab.md) du har, hvad der er på et dashboard, eller hvilket dashboard et workflow befinder sig på. Bed Chat om at tilføje en ny widget til et dashboard (den placerer en tom widget der, bygger og tester derefter dens workflow), placere et eksisterende workflow på et dashboard som en widget, omdøbe eller slette en widget eller rydde op i et dashboards layout. Heym Work viser disse dashboards som sine sider. Se [Dashboard › Fra Chat og MCP](./dashboard-tab.md#fra-chat-og-mcp)
- **Datatabeller** – Når et workflow, som Chat opretter eller redigerer, gemmer poster, spørger Chat hvilken [datatabel](./datatable-tab.md) der skal bruges, eller tilbyder at oprette en med de nødvendige kolonner. Den kan også inspicere rækker, tilføje eller fjerne kolonner samt indsætte, opdatere eller slette rækker direkte i tabeller, du ejer eller kan redigere. Giv den et tabelnavn eller et DataTable-link. Fjernelse af kolonner og rydning af alle rækker beder om bekræftelse; tilføjelse af kolonner bevarer eksisterende data. Se [AI-assistent › Datatabeller](../reference/ai-assistant.md#data-tables)
- **Agenthukommelse** – Bed Chat om at føje noter, fakta eller et dokument til en agents hukommelse, for eksempel "føj disse produktfakta til supportagentens hukommelse". Agentens egen model udtrækker entiteter og relationer til sin [vedvarende hukommelsesgraf](../reference/agent-persistent-memory.md#fra-chat-og-mcp), højst 24.000 tegn pr. indsættelse. Hvis du spørger uden at angive teksten, beder Chat om den i et fritekstspørgsmål. Hvis agentens vedvarende hukommelse er slået fra, slår indsættelsen den til som en normal gemning
- **Vidensbaser** – Stil et spørgsmål, som dine dokumenter besvarer, for eksempel "hvad siger vores returpolitik om digitale varer?", og Chat søger i de [vector stores](./vectorstores-tab.md#fra-chat-og-mcp), hvis navn eller beskrivelse passer, før den kører et workflow, og svarer ud fra de matchende afsnit med navn på de anvendte dokumenter. Den søger i de stores, du ejer, og dem, der er delt med dig direkte eller via et team, på samme måde som søgningen på fanen Vector Stores. Du kan også spørge, hvilke vidensbaser du har, eller hvilke dokumenter der er i en. En god beskrivelse på hver store hjælper Chat med at vælge den rigtige. Se [Vector Stores › Fra Chat og MCP](./vectorstores-tab.md#fra-chat-og-mcp)
- **Streaming-svar** – Modellens output vises, mens det streames
- **Stop svar** – Det aktuelle streaming-svar kan afbrydes til enhver tid; stop rydder også opkøede beskeder for den pågældende samtale
- **Markdown-gengivelse** – Svar understøtter markdown-formatering, herunder inline-billeder
- **Billedvisning** – Billeder indlejret i svar (f.eks. fra LLM-billedgenerering) vises inline; klik på et billede for at se det i fuldskærm. Tryk på **Esc** eller tilbage-knappen (mobil) for at lukke fuldskærmsvisningen
- **Beskedtider** – Under hver besked står det tidspunkt, hvor du sendte den, eller svaret ankom, i din browsers tidszone og sprog, for eksempel `14:32`, `I går 14:32` eller `27. nov. 14:32`. Et svar viser også, hvor lang tid det tog efter din besked, for eksempel `14:33 · 48s`. Hold musen over en tid for at se den fulde dato med sekunder og tidszone. Chat i Heym Work viser de samme tider
- **Kopier beskeder** – Enhver besked kan kopieres til udklipsholderen
- **Ryd chat** – Start en ny samtale
- **Stemmeinput** – Anvend mikrofonknappen til tale-til-tekst (understøttet af browseren). Når optagelsen stopper, kan Heym let rense transskriptionen, før den sendes
- **Tidsplanlagte workflows** – Spørg hvornår cron-workflows kører (i dag, denne uge, denne måned eller et brugerdefineret datointerval). Assistenten anvender samme tidsplandata som [Tidsplaner](./scheduled-tab.md)-fanen og kan begrænse resultater til egne workflows eller inkludere dem, der er delt. 
- **Kørselshistorik for workflows** – Spørg til et enkelt workflow ("hvor mange gange kørte den daglige rapport?", "fejlede den?", "hvornår kørte den sidst?"). Chat slår workflowet op via dets ID og svarer ud fra antal kørsler, statusfordeling, første og sidste kørselstidspunkt samt gennemsnitlig varighed. Spørg hvorfor en kørsel fejlede, eller hvad den returnerede, og Chat åbner den pågældende kørsel for at læse input, output og fejl pr. node
- **Hvor kørsler mislykkes og hvorfor de er langsomme** – Spørg hvor dine workflow mislykkes eller hvorfor de er langsomme, og Chat nævner de workflow, der kørte mest, fejlede mest og er langsomst, samt de nodetyper, der tager mest tid (gennemsnit pr. kald og total), fejler mest og kører mest, de samme tal som under fanen [Analytics](./analytics-tab.md). Nodetyper tælles for kørsler fra og med udgivelsen, der introducerede nodeanalyse. Spørg om den seneste time, 3 eller 6 timer, 24 timer, 7 eller 30 dage eller al tid; timevinduerne starter ved hele timer, så "den seneste time" kl. 15:20 dækker 14:00 indtil nu.
- **Live kørselsstatus** – Spørg hvad der kører lige nu, og Chat svarer med antallet, workflow-navnene, hvor længe hver kørsel har været i gang, hvilken node den er på, samt et direkte link til den aktive kørsel
## Brug af Chat fra en MCP-klient

Chat-motoren kan også tilgås uden for browseren. Slå **Heym Agent** til under [fanen MCP / A2A](./mcp-tab.md), og MCP-klienter (Claude, Cursor og ethvert andet værktøj, der taler MCP) får et enkelt `heym_chat`-værktøj, der kører samme motor med alle dens funktioner. Markér også **Aktivér A2A**, så andre agenter kan sende opgaver til den over [A2A](../reference/a2a.md); disse samtaler viser et netværksikon på listen. Et workflow kan også sende denne motor en besked via operationen **Send Chat Message** på [Heym-noden](../nodes/heym-node.md); disse samtaler viser et workflow-ikon.

Disse samtaler lander i denne fanes historik og markeres med et stikikon i samtalelisten. Åbn en for at læse, hvad klienten spurgte om, se de værktøjskort, den udløste, og fortsæt selv tråden. Besvarelse af et afklarende spørgsmål fungerer på samme måde, uanset om turen startede her eller fra en MCP-klient.

Over MCP viser Chat ikke, vælger ikke og opretter ikke legitimationsoplysninger. Workflows, som den bygger, efterlader legitimationsfelter tomme, og svaret navngiver de noder, der kræver en legitimationsoplysning, så de kan angives i editoren.

Datatabeller fungerer også over MCP: Chat kan redigere kolonner og rækker direkte, oprette tabeller og integrere dem i workflow. Tabelspørgsmål og sletningsbekræftelser ankommer som tekst i resultatet; svar med samme `conversation_id`.

Vidensbaser fungerer også via MCP: stil `heym_chat` et spørgsmål, som dine dokumenter besvarer, og den søger i de matchende vidensbaser og svarer med svaret og kildedokumenterne.

Agenthukommelse fungerer også via MCP. Når teksten, der skal indsættes, mangler, beder en klient, der understøtter MCP-formularelicitering, om den i et fritekstfelt; andre klienter får spørgsmålet i resultatet. Se [Fanen MCP › Agenthukommelse](./mcp-tab.md#agenthukommelse).

## Kontekstgrænse

Chatten holder op til 25 seneste beskeder i kontekst. Ældre beskeder trimmes for at overholde modellens grænser.

## Oprettelse af Workflows

Når Chat anmodes om at oprette, bygge, generere eller sætte en workflow op, oprettes en ny gemt workflow med et genereret navn og en genereret beskrivelse. Svaret indeholder en skrivebeskyttet canvas-forhåndsvisning af de genererede noder og kanter samt et **Åbn workflow**-link, der åbner workflow-editoren i en ny browserfane. Brug forhåndsvisningskortets **Kør**-knap, når workflowen ønskes eksekveret.

Opfølgende feedback i samme chat redigerer denne workflow i stedet for at oprette en ny. Efter at Chat har oprettet en workflow, kan der eksempelvis siges "tilføj et godkendelsestrin", "ændr outputformatet" eller "şöyle yap", hvorefter Chat opdaterer den gemte workflow og genindlæser forhåndsvisningen.

Dette er bedst til anmodninger, hvor arbejdet ønskes udført som en genanvendelig automatisering, ikke blot som et enkeltstående svar.

## Oprettelse af Kanban-opgaver

Anmod Chat i almindeligt sprog, for eksempel "Tilføj en opgave kaldet Fix login bug" eller
"Opret et nyt kort Update documentation på tavlen Launch." En beskrivelse kan inkluderes i
samme anmodning. Chat opretter altid kortet i den valgte tavles første kolonne.

Hvis arbejdsområdet har flere tavler, og ingen identificeres, sætter Chat pause med en
enkeltvalgs-tavlevælger. Vælg en tavle for at færdiggøre oprettelsen af kortet. Der kræves
ingen slash-kommando eller særligt beskedformat.

## Spørgsmål om Heym Work

Når [Heym Work](../reference/heym-work.md) er forbundet, kan Chat svare fra det som dig. Spørg i almindeligt sprog, for eksempel "hvor mange flows har jeg, og hvordan kørte de sidst?", "hvad er i Orders-hjørnet af min verden?", "hvor mange skills har jeg, og hvilke er delt med mig?", "hvad fandt min seneste Discover-søgning?" eller "start en Discover-søgning efter et skill, der læser fakturaer".

| Du spørger om | Chat svarer med |
|---------------|-------------------|
| **World** | Hjørnerne i din brancheverden med datatabellen eller workflows bag hvert. For rækkerne i en hjørnetabels tabel læser Chat den [datatabel](./datatable-tab.md) i Heym, så Heym kontrollerer din adgang igen. |
| **Flows** | Hvor mange flows du har (alle tæller som aktive, da hver triggers er live), hver flows trigger, trin og seneste kørsel. For en flow, der kører nu, spørger Chat [hvad der kører](#forespørgsel-om-hvad-der-kører). |
| **Skills** | Hvor mange skills du har, hvor mange der er dine, og hvor mange der er delt med dig, antallet pr. mappe og detaljerne for ét skill: dets `SKILL.md`, filer og hvad Discover sagde om det. |
| **Discover** | Dine seneste søgninger og hvad hver fandt, og en ny søgning ud fra et link eller en beskrivelse. En søgning kører i baggrunden i Heym Work; spørg igen for at læse resultaterne, og importér et resultat på Heym Works Discover-skærm. |
| **Documentation** | Heym Works egne artikler med links ind i Heym Work. |

Heym Work anvender din Heym Work-rolle, ligesom på dens skærme: en Viewer kan spørge om verdenen og dokumentationen, og Flows, Skills og Discover kræver en Editor eller en Owner. En person, der ikke er Heym Work-medlem, eller en installation, hvis licens ikke er aktiv, kan kun søge i Heym Works dokumentation. En deaktiveret Heym-konto får intet. Hvis Heym Work ikke svarer, siger Chat det i stedet for at gætte.

## Forespørgsel om, hvad der kører

Spørg i almindeligt sprog — "hvad kører?", "hvor mange workflows er aktive lige nu?",
"hvilken node er den natlige rapport på?" — og Chat rapporterer det aktuelle billede:

- **Hvor mange** kørsler der er i gang, opdelt i kørende og afventende menneskelig gennemgang
- **Hvilke workflows** de tilhører, ved navn
- **Hvor længe** hver kørsel har været i gang (for eksempel `1m 35s`, `3h 25m`)
- **Hvilken node** der eksekverer lige nu, ved dens canvas-label, plus den seneste node, der blev færdig
- **Et link** til hver aktiv kørsel, som åbner canvas med denne kørsel afspillet

Kørsler, der er sat på pause til en [Human-in-the-Loop](../reference/human-in-the-loop.md) eller Codex-gennemgang, rapporteres som afventende, ikke som kørende. Dette er de samme data som aktiv-kørsler-badgen i headeren, så Chat og badgen er aldrig uenige. For kørsler, der allerede er afsluttet, spørges der i stedet til seneste kørsler — dette læser [Kørselshistorik](../reference/execution-history.md).

## Forespørgsel om en kørsel

Vælg en Workflow-kørsel i [Execution History](../reference/execution-history.md#ask-ai), fra editoren eller fra All History, og klik på **Spørg AI** ved siden af dialogens titel. Chat åbner en ny samtale med to chips over meddelelsesfeltet:

- **Workflow:** navnet på Workflow
- **Execution:** de første tegn i det valgte kørsels-id

Fjern et chip med dets **×** for at udelade det. Stil derefter spørgsmålet, for eksempel ”hvorfor tog denne kørsel så lang tid?”, ”hvad fejlede her?” eller ”kan du rette det?”. De resterende chips vedhæftes denne meddelelse med fulde id'er, så Chat læser kørslens input, output og nodetrace direkte i stedet for at søge efter Workflow. For at rette Workflow gemmer, testkører og verificerer Chat ændringen som beskrevet i [Oprettelse af workflows](#oprettelse-af-workflows).

Den sendte meddelelse viser chipsene under spørgsmålet. De tilhører kun denne meddelelse; opfølgende spørgsmål i samme samtale bevarer konteksten fra historikken.

## Forespørgsel om advarsler

Chat kan besvare spørgsmål om de [advarsler](./alerts-tab.md), der er defineret:

- **Hvad findes** — "hvilke advarsler har jeg?", "er der en advarsel på faktura-workflowen?",
  "hvilke advarsler udløses lige nu?"
- **Hvordan en er sat op** — "hvad er tærsklen på omkostningsadvarslen?", "hvordan er den konfigureret?"
- **Hvorfor og hvornår den blev udløst** — "hvorfor blev omkostningsadvarslen udløst?", "hvornår blev denne senest udløst?"

Ved et "hvorfor blev den udløst"-spørgsmål læser Chat udløsningsregistreringen og citerer den faktisk observerede værdi, tærsklen og det præcise evaluerede vindue samt de bidragende detaljer: fejlende kørsels-id'er og fejlmeddelelser for fejladvarsler, forbrug pr. model for omkostningsadvarsler eller trigger-kildeopdelingen for advarsler om antal kørsler. Det rapporteres, hvad der var sandt, da advarslen blev udløst, i stedet for at genberegne vinduet, fordi vinduet er passeret, og en ny beregning kan give et andet svar.

## Brugerregler

[Brugerregler](../reference/user-settings.md) (konfigureret i Indstillinger) injiceres automatisk i hver Chat-samtale som instruktioner på systemniveau. Angiv dem én gang for at anvende vedvarende præferencer på alle chat-anmodninger.

## Arbejde med Evals

Chat kan oprette, ændre og køre suiterne i [Evals](./evals-tab.md), både prompt-suiter og agentsuiter:

- **Prompt-suite**: "lav en prompt-suite til min supportsvars-prompt med 8 testcases og sammenlign gpt-4o med gpt-4.1-mini". Chat skriver testcasene med deres forventede svar, vælger en scoringsmetode og gemmer suiten.
  - Før den opretter suiten, afklarer den hvilke LLM-legitimationsoplysninger og modeller der skal bruges. Med præcis én LLM-legitimationsoplysning bruges denne og det meddeles; ellers spørger den.
  - Til LLM-as-Judge-scoring spørger den også om en separat dommer skal bedømme svarene.
- **Agentsuite**: "tjek at min supportagent altid søger i dokumentationen og aldrig sender e-mail". Chat finder agenten og gemmer værktøjstjek og tærskelværdier. Når du beder om det, kører den workflowet og genererer et nyt input for hver kørsel.
  - Agentsuitekørsler er rigtige workflow-kørsler, så deres bivirkninger finder sted. Chat angiver hvor mange kørsler den starter.
- **Baseline**: Chat kan arbejde med en agents baseline på tre måder:
  - Rapportere den fra agentens seneste kørsler.
  - Opbygge den fra kørsler den starter ("kør den 5 gange og brug det som baseline").
  - Gemme tal du angiver ("sæt baseline til 3 sekunder p95 og $0,01 pr. kørsel").
- **Kørsler**: Chat venter op til et minut på en kørsel og rapporterer derefter resultatet:
  - For en prompt-suite: hver models antal beståede og de cases der fejlede.
  - For en agentsuite: beståelsesprocenten, de fejlede tjek og afvigelsen fra baseline.
  - En længere kørsel fortsætter i Evals; bed Chat om at tjekke den igen.

Efter Chat opretter eller ændrer en suite, viser svaret et kort med suitens navn, dens type og en knap til **Åbn i Evals**, ligesom kortet for et gemt workflow. Over MCP lister `heym_chat`-resultatet linket til hver suite, der er gemt i det kald.

Det samme fungerer fra en MCP-klient via `heym_chat` (se [Brug af Chat fra en MCP-klient](#brug-af-chat-fra-en-mcp-klient)). Eval-værktøjerne forbliver inde i `heym_chat`; MCP-klienter ser dem ikke som separate værktøjer.

Editorens AI-assistent opretter ikke suiter.

## Arbejde med Evals

Chat kan oprette, ændre og køre suiterne i [Evals](./evals-tab.md), både prompt-suiter og agentsuiter:

- **Prompt-suite**: "lav en prompt-suite til min supportsvars-prompt med 8 testcases og sammenlign gpt-4o med gpt-4.1-mini". Chat skriver testcasene med deres forventede svar, vælger en scoringsmetode og gemmer suiten.
  - Før den opretter suiten, afklarer den hvilke LLM-legitimationsoplysninger og modeller der skal bruges. Med præcis én LLM-legitimationsoplysning bruges denne og det meddeles; ellers spørger den.
  - Til LLM-as-Judge-scoring spørger den også om en separat dommer skal bedømme svarene.
- **Agentsuite**: "tjek at min supportagent altid søger i dokumentationen og aldrig sender e-mail". Chat finder agenten og gemmer værktøjstjek og tærskelværdier. Når du beder om det, kører den workflowet og genererer et nyt input for hver kørsel.
  - Agentsuitekørsler er rigtige workflow-kørsler, så deres bivirkninger finder sted. Chat angiver hvor mange kørsler den starter.
- **Baseline**: Chat kan arbejde med en agents baseline på tre måder:
  - Rapportere den fra agentens seneste kørsler.
  - Opbygge den fra kørsler den starter ("kør den 5 gange og brug det som baseline").
  - Gemme tal du angiver ("sæt baseline til 3 sekunder p95 og $0,01 pr. kørsel").
- **Kørsler**: Chat venter op til et minut på en kørsel og rapporterer derefter resultatet:
  - For en prompt-suite: hver models antal beståede og de cases der fejlede.
  - For en agentsuite: beståelsesprocenten, de fejlede tjek og afvigelsen fra baseline.
  - En længere kørsel fortsætter i Evals; bed Chat om at tjekke den igen.

Efter Chat opretter eller ændrer en suite, viser svaret et kort med suitens navn, dens type og en knap til **Åbn i Evals**, ligesom kortet for et gemt workflow. Over MCP lister `heym_chat`-resultatet linket til hver suite, der er gemt i det kald.

Det samme fungerer fra en MCP-klient via `heym_chat` (se [Brug af Chat fra en MCP-klient](#brug-af-chat-fra-en-mcp-klient)). Eval-værktøjerne forbliver inde i `heym_chat`; MCP-klienter ser dem ikke som separate værktøjer.

Editorens AI-assistent opretter ikke suiter.

## Relateret

- [MCP / A2A-fane](./mcp-tab.md) – Eksponér denne engine for MCP-klienter som `heym_chat`-værktøjet
- [Indstillinger](../reference/user-settings.md) – Angiv brugerregler, der anvendes på alle chatforespørgsler
- [Legitimationsoplysninger-fane](./credentials-tab.md) – Tilføj og administrer API-nøgler
- [Variabler-fane](./global-variables-tab.md) – Globale variabler tilgængelige for Chat
- [Node-typer](../reference/node-types.md) – LLM- og Agent-noder til workflows
- [Agent-node](../nodes/agent-node.md) – AI-agent med værktøjskald
- [AI-assistent](../reference/ai-assistant.md) – Editorassistent drevet af den samme workflow-builder-DSL
- [Kørselshistorik](../reference/execution-history.md) – Se tidligere kørsler (Historik-knappen i headeren)
- [Tidsplaner-fane](./scheduled-tab.md) – Kalender over kommende cron-kørsler (samme data, som Chat kan opsummere)
- [Advarsler-fane](./alerts-tab.md) – Tærskeladvarsler, som Chat kan liste og forklare
- [Kontekstuel præsentation](../reference/contextual-showcase.md) – Kompakt orientering i appen til denne side
- [Chat-stemme (TTS & STT)](../reference/chat-voice.md) – Læs beskeder højt, og tal håndfrit med ElevenLabs

## Værktøjskald og kontekststørrelse

Hver gang assistenten kalder et værktøj (kører et workflow, viser kørsler, opbygger et nyt workflow), vises et sammenklappeligt kort i samtalen. Kortet udvides automatisk, mens værktøjet kører, og viser de præcise argumenter. Når værktøjet afsluttes, klappes kortet sammen til et resumé på én linje med den forbrugte tid. Der kan klikkes på et vilkårligt kort for at udvide argumenterne og resumésvaret igen.

Et lille ringmærke under inputfeltet viser den aktuelle kontekstanvendelse som en procentdel af modellens vindue (f.eks. `12% · ~9.2k`). Hold musen over mærket for at se en opdeling: systemprompt, AGENTS.md, workflows-blok, brugerregler, historik og det indtastede udkast. Når anvendelsen overstiger 80%, skifter ringen til ravfarve; ved 95% skifter den til rød.

Hvis anvendelsen nærmer sig grænsen, komprimerer Heym automatisk ældre beskeder til et kort resumé ved hjælp af samme mekanisme, som agent-noder anvender. Et "Kontekst komprimeret"-kort vises inline for at vise, hvad der er sket.
