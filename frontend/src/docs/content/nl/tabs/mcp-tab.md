# MCP- / A2A-tabblad

Het tabblad **MCP** configureert de integratie van het Model Context Protocol (MCP), en als [Agent2Agent](https://github.com/google/A2A) (A2A 1.0)-servers waaraan andere agenten taken kunnen delegeren. Met MCP kunnen AI-clients (Claude, ChatGPT, Gemini, Cursor en elk MCP-compatibel hulpmiddel) uw Heym-workflows als tools aanroepen.

Heym ondersteunt twee modi: een **standaardserver** die alle MCP-ingeschakelde workflows onder één endpoint beschikbaar stelt, en **benoemde servers** die elke logische groep workflows een eigen URL en API-key geven.

Beide modi kunnen twee soorten tools beschikbaar stellen: afzonderlijke **workflows**, en de **Heym chat-tool** — de volledige engine van het [Chat-tabblad](./chat-tab.md) achter één `heym_chat`-tool.

<video src="/features/showcase/mcp.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/mcp.webm">▶ MCP-demo bekijken</a></p>

## Standaard MCP-server

De standaardserver is altijd beschikbaar op `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)`. Alle workflows waarvoor MCP is ingeschakeld, verschijnen hier als tools.

### MCP API-key

- Keys worden opgeslagen als SHA-256-digests, dus Heym kan een bestaande key niet aan u tonen. Het tabblad meldt of er een is ingesteld, niet wat deze is.
- **Genereren** / **Opnieuw genereren** – De nieuwe key wordt één keer weergegeven, direct nadat u deze aanmaakt. Kopieer deze dan; bij het herladen van het tabblad wordt deze definitief verborgen.
- Gebruik deze key bij het verbinden van Claude Desktop, Cursor of andere MCP-clients met Heym
- Key kwijt? Genereer deze opnieuw. De vorige key werkt onmiddellijk niet meer.

### Verbindingsmethoden

- **API-key** – Gebruik de MCP API-key voor programmatische verbindingen. Het tabblad kan een kant-en-klare JSON-configuratie kopiëren en bevat een knop **Toevoegen aan Cursor** voor eenmalige Cursor-installatie.
- **Claude** – Het tabblad toont de MCP-server-URL en de installatiestappen voor Claude. Laat OAuth Client ID en Secret leeg; Claude registreert zich automatisch en authenticeert via Heym OAuth.
- **ChatGPT** – Het tabblad toont de MCP-server-URL en de instellingsstappen voor een ChatGPT-app. Schakel de ontwikkelaarsmodus in, maak een app aan met de URL en kies OAuth; ChatGPT registreert zich automatisch.
- **Gemini** – Het tabblad toont de MCP-server-URL en de instellingsstappen voor een aangepaste Gemini-app: ga in gemini.google.com naar **Settings → Connected Apps → Add a custom app**, plak de URL en laat **Advanced features** gesloten; Gemini registreert zich automatisch en authenticeert via Heym OAuth. Eenmaal verbonden werkt Heym ook in de mobiele Gemini-app.

### MCP-schakelaar per workflow

Elke workflow kan als MCP-tool beschikbaar worden gesteld:

- **Inschakelen** – De tools van de workflow worden beschikbaar voor alle clients die met de standaardserver zijn verbonden
- **Uitschakelen** – De workflow wordt niet beschikbaar gesteld

Workflowkaarten tonen de beschrijving en een voorbeeld van de namen van invoervelden, zodat u kunt zien wat elke tool verwacht voordat u deze inschakelt.

De toolnaam van een workflow is zijn naam in kleine letters, waarbij spaties en koppeltekens in underscores veranderen en overige leestekens vervallen: "Invoice sync" wordt `invoice_sync`. Als twee beschikbaar gestelde workflows dezelfde naam krijgen, krijgt elk toch een eigen tool: één behoudt de eenvoudige naam, de andere krijgen `_2`, `_3` enzovoort. Je eigen workflows gaan voor op workflows die met je zijn gedeeld (op een benoemde server die van de servereigenaar), en binnen elke groep komt de oudste eerst. Een workflow die hoger staat kan de eenvoudige naam alsnog overnemen: een oudere eigen workflow die naar die naam is hernoemd, of een oudere gedeelde workflow wanneer de eenvoudige naam bij een andere gedeelde workflow lag. Een workflow waarvan de naam een van Heyms eigen tools wordt, `heym_chat` of `heym_execution_status`, begint bij `_2`. Geef beschikbaar gestelde workflows verschillende namen wanneer clients ze bij naam aanroepen.

### Uitvoeringen in de wachtrij en heym_execution_status

Een workflow met een [gelijktijdigheidslimiet](../reference/webhooks.md#concurrency-limit-and-queued-runs) kan bezet zijn wanneer een client deze aanroept. De aanroep retourneert dan direct een resultaat dat geen fout is:

```json
{
  "status": "queued",
  "execution_id": "6f1c0c2e-...",
  "queue": { "position": 2, "size": 5, "running": 1, "limit": 1 },
  "next_step": "Call heym_execution_status with this execution_id every 5-10 seconds until status is success, error, cancelled or expired."
}
```

De client pollt de tool `heym_execution_status` met dat `execution_id`. Het retourneert dezelfde body als de [status-URL](../reference/webhooks.md#status-url): `queued` met de huidige positie, `running`, en vervolgens `success` of `error` met de uitvoer. Voor een workflow met [versleutelde uitvoeringsgeschiedenis](../reference/run-history-encryption.md) bevat het wachtrijresultaat ook een `run_token`; geef het als `run_token` mee aan `heym_execution_status` om de uitvoer te krijgen, die anders terugkomt als `null` met `encrypted: true`. Het vindt alleen uitvoeringen van workflows die dezelfde server beschikbaar stelt. De tool wordt alleen vermeld op de standaardserver en op elke benoemde server zolang ten minste één van de workflows een gelijktijdigheidslimiet heeft. Wanneer de wachtrij vol is, retourneert de aanroep de fout "Concurrency queue is full".
## Heym-agent

De sectie **Heym Capabilities** verandert de engine van het Chat-tabblad in één MCP-tool met de naam `heym_chat`. Schakel deze in op de standaardserver, op een benoemde server, of op beide — elk oppervlak behoudt zijn eigen schakelaar en modelselectie.

Wanneer deze is ingeschakeld, verschijnt `heym_chat` in `tools/list` naast uw workflow-tools. Een MCP-client stuurt één bericht in natuurlijke taal en de Heym-engine neemt het vanaf daar over, met dezelfde mogelijkheden als het Chat-tabblad:

- Een workflow bouwen, testen met voorbeeldinvoer, corrigeren en voltooien zodra een uitvoering slaagt (zie [Build-modus](#build-mode))
- Uw bestaande workflows inspecteren en uitvoeren
- Analytics, recente uitvoeringen en aankomende cron-schema's rapporteren
- Uitleggen waar workflows mislukken en waarom ze traag zijn: de workflows die het vaakst zijn uitgevoerd, het vaakst zijn mislukt en het traagst zijn, evenals de knooppunttypen met de meeste tijd, fouten en aanroepen over de afgelopen 1, 3 of 6 uur, 24 uur, 7 of 30 dagen of alle tijden
- De uitvoeringsgeschiedenis van één workflow rapporteren: hoe vaak deze is uitgevoerd, statusaantallen, wanneer deze is uitgevoerd, en op verzoek de inputs, outputs en fouten per knooppunt van één uitvoering
- Rapporteren wat er nu actief is: hoeveel uitvoeringen actief zijn, hun workflownamen, hoe lang elk al draait, op welk knooppunt elk zich momenteel bevindt, en een link naar de live uitvoering
- Lees boards, kolommen en kaartdetails rechtstreeks met board-tools, en maak kaarten op verzoek aan. Zie het [tabblad Board](./board-tab.md).
- Uw dashboards (pagina's van Heym Work) en hun widgets weergeven, nagaan op welk dashboard een workflow staat, een nieuwe widget toevoegen en de bijbehorende workflow bouwen, een bestaande workflow als widget op een dashboard plaatsen, widgets hernoemen of verwijderen of de dashboardindeling opruimen (zie [Dashboard › Vanuit Chat en MCP](./dashboard-tab.md#from-chat-and-mcp))
- Gegevenstabellen en rijen inspecteren, tabellen aanmaken, kolommen toevoegen of verwijderen, rijen invoegen, bijwerken of verwijderen en tabellen koppelen in workflows
- Je kennisbanken ([vector stores](./vectorstores-tab.md)) en de documenten daarin opvragen, en vragen beantwoorden op basis van hun inhoud met de brondocumenten: wanneer de naam of beschrijving van een kennisbank bij een vraag past, doorzoekt `heym_chat` die voordat een workflow wordt uitgevoerd
- Prompt- en agent-[evaluatiesuites](./evals-tab.md#from-chat-and-mcp) aanmaken, bewerken en uitvoeren, inclusief de baseline van een agent: gerapporteerd, opgebouwd uit uitvoeringen of als getallen opgegeven. Het resultaat vermeldt de Evals-koppeling van elke opgeslagen suite.
- Referenties aanmaken of bijwerken op Heyms eigen pagina (zie [Referenties](#referenties))
- Teams en globale variabelen lezen, en de documentatie doorzoeken
- Wanneer [Heym Work](../reference/heym-work.md) is verbonden, namens jou daaruit antwoorden: de hoeken van je wereld en hun datatabellen, hoeveel flows je hebt en hoe ze laatst liepen, je skills met aantallen en details, Discover-zoekopdrachten en hun resultaten, een nieuwe Discover-zoekopdracht starten en de documentatie van Heym Work doorzoeken (zie [Chat › Vragen over Heym Work](./chat-tab.md#vragen-over-heym-work))
- Openstaande human-in-the-loop-reviews goedkeuren, bewerken of weigeren

Mogelijkheden die later aan het Chat-tabblad worden toegevoegd, worden automatisch beschikbaar via `heym_chat` — er is geen schakelaar per mogelijkheid die gesynchroniseerd moet blijven.

Deze mogelijkheden draaien binnen `heym_chat`: `tools/list` toont `heym_chat` en uw workflow-tools, nooit de interne tools van de chat zoals die van de evaluatiesuites.

### Build-modus

`heym_chat` voert de Chat-engine altijd uit in de build-modus. In één aanroep kan de assistent een nieuwe workflow opslaan, deze uitvoeren met realistische voorbeeldinvoer, het uitvoeringsrapport lezen, herstellen wat mislukte en de workflow opnieuw uitvoeren, tot maximaal vijf testruns per aanroep. Wanneer de laatste uitvoering van de laatste opslag slaagt, rondt hij af met een samenvatting van één zin en eindigt het antwoord met `Verified: the latest test run of the saved workflow passed.`

Wanneer een aanroep een workflow maakt of bewerkt, vermeldt het antwoord elk van hen met de volledige editor-link, zoals `https://heym.example.com/workflows/<id>`, en de links in het antwoord van de assistent zijn ook volledige links. Ze gebruiken uw geconfigureerde Heym-adres (`FRONTEND_URL`) en openen voor mensen die zijn aangemeld bij Heym en toegang hebben tot die workflow.

- Testruns zijn echte uitvoeringen. De neveneffecten vinden daadwerkelijk plaats en ze verschijnen net als elke andere uitvoering in de uitvoeringsgeschiedenis van de workflow.
- Opslagacties volgen het pad van de editor: een wijziging in de grafiek behoudt de vorige grafiek in de **Edit History** van de workflow.
- Om een eerder gebouwde workflow te wijzigen, zet u de thread voort met dezelfde `conversation_id`. De assistent werkt die workflow bij in plaats van een nieuwe aan te maken, en wijzigt alleen workflows die u mag bewerken.
- Wanneer de vijf testruns zijn verbruikt, stopt de assistent en legt hij uit wat er nog steeds mislukt.

Gegevenstabellen zijn anders. Een tabel bevat geen geheim, dus `heym_chat` kan uw tabellen weergeven, vragen welke een workflow moet gebruiken, en een nieuwe aanmaken met de bijbehorende kolommen. Het leest of schrijft nooit rijen.

### Referenties

`heym_chat` ziet de referenties die u bezit en de referenties die met u zijn gedeeld, op naam en type, op dezelfde manier als het tabblad Chat. Wanneer een workflow die het bouwt een referentie nodig heeft, vraagt het als vraag in het resultaat welke moet worden gebruikt. Beantwoord dit met hetzelfde `conversation_id`.

Om een referentie toe te voegen of een eigen referentie bij te werken, opent de assistent Heyms referentieformulier op een Heym-pagina, `/credentials/setup/<id>`. U meldt zich daar aan bij Heym, voert de sleutel in of koppelt het account en slaat op. De waarde gaat rechtstreeks naar Heym: de MCP-client en zijn model leren alleen de naam en het type van de referentie kennen. Plak geen sleutels in de MCP-client; vraag in plaats daarvan om het formulier.

| Client | Wat er gebeurt |
|--------|----------------|
| Ondersteunt MCP-URL-elicitatie | De client vraagt u om de Heym-pagina te openen. De aanroep wacht terwijl u het formulier invult (maximaal tien minuten) en gaat dan verder met de nieuwe referentie. |
| Alle andere | Het resultaat bevat de link en vraagt de client om `heym_chat` opnieuw aan te roepen met `wait_for_credential_form`. Die aanroep wacht maximaal vijf minuten terwijl u het formulier invult en hervat vervolgens het gesprek. Als de client niet wacht, sla het formulier dan op en antwoord met hetzelfde `conversation_id`; de volgende aanroep weet dat het formulier is opgeslagen en welke referentie is aangemaakt. |

De pagina opent alleen voor het Heym-account dat het verzoek heeft gestart, dus een doorgestuurde link is voor niemand anders bruikbaar. Een formulier blijft 24 uur open en kan vanaf de pagina worden afgewezen. Zodra u het opslaat of afwijst, toont de stap in het gesprek van het tabblad Chat het resultaat.


### Agentgeheugen

Vraag `heym_chat` kennis aan een agent toe te voegen, bijvoorbeeld: "Voeg deze productfeiten toe aan het geheugen van de supportagent: …". De tekst wordt met de eigen referentie en het eigen model van de agent ingevoegd in de [persistente geheugengraaf](../reference/agent-persistent-memory.md), net als **AI insert** in de graafeditor, met maximaal 24.000 tekens per invoeging. Staat het persistente geheugen van de agent uit, dan zet dezelfde stap het aan als een normale opslag, bewaard in de Edit History van de workflow.

Bevat je bericht de kennis al, dan wordt die meteen ingevoegd. Zo niet, bijvoorbeeld "Zet het geheugen van de supportagent aan, ik wil wat feiten toevoegen", dan vraagt Heym wat er ingevoegd moet worden:

| Client | Wat er gebeurt |
|--------|--------------|
| Ondersteunt MCP-form elicitation | De client toont een vrij tekstveld met de workflow, de agent en of het geheugen wordt aangezet. De aanroep wacht tot vijf minuten; wat je typt wordt ingevoegd. Weigeren of leeg laten verandert niets. |
| Al het andere | Het resultaat bevat de vraag. Antwoord met de tekst en dezelfde `conversation_id`, en de assistent voegt die in. |

Invoegen vereist schrijftoegang tot de workflow, en de agent heeft een referentie en een model nodig.

### Referentie en model

`heym_chat` voert de engine uit op uw Heym-account, dus het heeft een eigen LLM-referentie nodig:

| Veld | Gedrag |
|-------|----------|
| **Referentie** | Kies een OpenAI-, Google- of Custom-referentie waartoe u toegang hebt. Vooraf ingevuld op basis van de voorkeursreferentie in [Instellingen](../reference/user-settings.md) wanneer u er nog geen hebt gekozen. |
| **Model** | Geladen op basis van de geselecteerde referentie. Vooraf ingevuld op basis van uw voorkeursmodel wanneer de referentie overeenkomt. |

Als een van beide ontbreekt, verschijnt de tool nog steeds in `tools/list`, maar elke aanroep retourneert een fout die aangeeft dat u de configuratie op dit tabblad moet voltooien.


LLM- en Agent-knooppunten in een workflow die `heym_chat` bouwt, worden uitgevoerd met deze referentie en dit model, inclusief referenties die iemand met u heeft gedeeld, zodat testuitvoeringen werken zonder verdere instellingsstap. Wanneer `heym_chat` een workflow bewerkt, behouden LLM- en Agent-knooppunten die al een referentie hebben deze samen met hun model.
### Argumenten en geschiedenis

| Argument | Vereist | Beschrijving |
|----------|----------|-------------|
| `message` | Ja | De instructie of vraag, in natuurlijke taal. |
| `conversation_id` | Nee | Een `conversation_id` uit een eerder `heym_chat`-resultaat, om dat gesprek voort te zetten. |
| `wait_for_credential_form` | Nee | Met `conversation_id`: wachten tot de gebruiker het referentieformulier dat de thread heeft geopend opslaat of weigert, en vervolgens `message` verzenden. |

Elke aanroep wordt als een normaal gesprek in de geschiedenis van uw [Chat-tabblad](./chat-tab.md) vastgelegd, gemarkeerd met een stekkerpictogram in de gesprekkenlijst. Berichten, toolkaarten en verduidelijkingspauzes zien er precies zo uit als een gesprek dat u zelf bent begonnen, en u kunt het gesprek openen en in de browser blijven praten. Elk resultaat retourneert zijn `conversation_id`, zodat de MCP-client hetzelfde gesprek kan voortzetten in plaats van bij elke aanroep een nieuw gesprek te openen.

Wanneer de assistent verduidelijking nodig heeft, pauzeert deze en geeft dit aan; antwoord met de antwoorden via hetzelfde `conversation_id`.

### A2A inschakelen

Zolang de Heym-agent actief is, toont de kaart een selectievakje **A2A inschakelen**. Vink dit aan en andere agenten kunnen de Heym-agent taken sturen via het Agent2Agent-protocol (A2A 1.0). De kaart toont vervolgens de URL van de **Agent Card** en het **JSON-RPC-endpoint**, elk met een kopieerknop, en een `curl`-opdracht om de kaart op te halen. A2A gebruikt dezelfde sleutel en OAuth-aanmelding als MCP. Het uitschakelen van de agent schakelt ook A2A uit. Zie [A2A](../reference/a2a.md) voor de methoden, taakstatussen en een voorbeeld.

### Voortgang

Een langdurige `heym_chat`-aanroep rapporteert wat de agent doet als MCP-voortgang (`notifications/progress`), met de bewoordingen die het Chat-tabblad toont, bijvoorbeeld `Workflow testen · poging 2/5`. Clients die hun time-out bij voortgang resetten, blijven wachten terwijl de agent werkt.

## Benoemde MCP-servers

Met benoemde servers kunt u workflows opsplitsen in geïsoleerde MCP-endpoints. Elke server heeft een eigen URL en API-key, zodat verschillende AI-clients, teams of use cases verbinding kunnen maken met precies de workflows die zij nodig hebben.

### Een benoemde server aanmaken

1. Typ een naam in het invoerveld onderaan het tabblad MCP (bijv. **CRM Tools**)
2. Klik op **Create** — er verschijnt direct een nieuwe serverkaart
3. Klik op de kaart om deze uit te klappen

### Instellingen per server

Elke serverkaart toont:

| Instelling | Beschrijving |
|---------|-------------|
| **SSE Endpoint** | Unieke URL: `{origin}/api/mcp/servers/{uuid}/sse` |
| **API Key** | Onafhankelijke key, eenmalig getoond bij generatie of regeneratie. Kopieer deze direct; de key wordt gehasht opgeslagen en kan later niet meer worden onthuld |
| **How to connect** | **Copy JSON** kopieert de direct te plakken MCP-configuratie; **Add to Cursor** installeert deze met één klik |
| **Heym Capabilities** | Schakel de Heym-agent (`heym_chat`) voor deze server in of uit en kies de referentie en het model |
| **A2A inschakelen** | Eigen A2A-schakelaar van deze server, met een eigen Agent Card op `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **A2A inschakelen** | Eigen A2A-schakelaar van deze server, met een eigen Agent Card op `{origin}/api/a2a/servers/{uuid}/agent-card.json` |
| **Assigned Workflows** | Schakel in welke van uw workflows deze server beschikbaar stelt |

### Workflow-toewijzing

Workflow-toewijzing is per server en onafhankelijk van de schakelaar van de standaardserver. Een workflow kan tegelijkertijd ingeschakeld zijn op de standaardserver en op meerdere benoemde servers, of op geen enkele.

Bij het in- of uitschakelen van een workflow verplaatst deze naar de bovenkant van de toegewezen lijst, zodat de regel die zojuist is gewijzigd zichtbaar blijft in plaats van uit het beeld te scrollen.

### Authenticatie

Benoemde servers ondersteunen dezelfde authenticatiemethoden als de standaardserver:

- **X-MCP-Key header** – Geef de API-key van de server direct door (API-clients, Cursor). Alleen als header: keys worden niet geaccepteerd als `?key=`-queryparameter, omdat URL's terechtkomen in access logs, proxy logs en browsergeschiedenis.
- **Claude, ChatGPT en Gemini OAuth** – Voeg de server-URL toe aan de connectoren of aangepaste apps van de client; laat de referenties leeg en de client registreert zich automatisch via OAuth. Het bearer token moet worden meegestuurd in de `Authorization`-header, niet als `?token=`.
- **Session token** – Uitgegeven tijdens de SSE-handshake; gebonden aan de specifieke server, zodat tokens van de ene benoemde server geen toegang krijgen tot een andere. Deze kortlevende `?session=`-parameter wordt niet beïnvloed.

### Een benoemde server verwijderen

Klik op het **X**-pictogram in de koptekst van een serverkaart. Verwijdering verwijdert de server en alle bijbehorende workflow-toewijzingen; de workflows zelf worden niet beïnvloed.

## SSE Endpoint

| Server | Endpoint |
|--------|----------|
| Default | `{origin}/api/mcp (with backwards compatibility for existing connections at {origin}/api/mcp/sse)` |
| Named | `{origin}/api/mcp/servers/{server-uuid}/sse` |

Beide endpoints ondersteunen het SSE-transport (GET, MCP-specificatie 2024-11-05) en het Streamable HTTP-transport (POST, MCP-specificatie 2025-03-26). Claude, ChatGPT en Gemini gebruiken OAuth 2.1 / PKCE voor veilige aanmelding op beide.

## Gerelateerd

- [Why Heym](../getting-started/why-heym.md) – MCP als eersteklas primitief in Heym
- [Agent Node](../nodes/agent-node.md) – Agent-knooppunt met MCP-toolondersteuning
- [Agent Architecture](../reference/agent-architecture.md) – MCP-client, tool-dispatch, orchestrator
- [Triggers](../reference/triggers.md) – MCP als workflow-entrypoint
- [Chat Tab](./chat-tab.md) – De engine achter de `heym_chat`-tool
- [Workflows Tab](./workflows-tab.md) – Workflows aanmaken en beheren
- [Node Types](../reference/node-types.md) – Overzicht van AI-knooppunten
- [Contextual Showcase](../reference/contextual-showcase.md) – Compacte paginagids voor dashboard-oppervlakken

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
