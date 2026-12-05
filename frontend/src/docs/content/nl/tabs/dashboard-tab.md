# Dashboard

Het tabblad **Dashboard** is een ruimte in Grafana-stijl waar u rasters van grafiekwidgets bouwt. Elke widget wordt weergegeven op basis van de uitvoer van zijn eigen verborgen Heym-workflow, zodat alle gegevens die u in een workflow kunt produceren — databasequery's, API-aanroepen, RAG-opzoekacties, LLM-uitvoer — in een grafiek kunnen worden omgezet. U kunt meerdere dashboards bijhouden en elk dashboard delen met personen of teams.

<video src="/features/showcase/dashboard.webm" controls playsinline muted preload="metadata" style="width:100%;border-radius:12px;margin:16px 0"></video>
<p class="github-video-link"><a href="../../../../public/features/showcase/dashboard.webm">▶ Watch Dashboard demo</a></p>

## Dashboards

Iedereen begint met één dashboard, dat wordt aangemaakt wanneer het tabblad voor het eerst wordt geopend. Gebruik de dashboardselector boven aan het tabblad om tussen dashboards te wisselen, en **+** ernaast om een nieuw dashboard te maken. De selector toont eerst uw eigen dashboards en daarna de dashboards die met u zijn gedeeld, voorzien van de naam van de persoon die ze heeft gedeeld.

Het tabblad opent opnieuw het dashboard dat u het laatst hebt gebruikt, en de adresbalk bevat het geopende dashboard (`?tab=dashboard&dashboard=<id>`), zodat een link dat exacte dashboard opent voor iedereen die er toegang toe heeft.

De instellingenknop (alleen voor eigenaren) wijzigt de naam van het dashboard, stelt in welke records het accepteert als [detailpagina](#detail-pages), beheert het delen en verwijdert het. Bij het verwijderen van een dashboard worden de widgets en hun workflows verwijderd. U behoudt altijd ten minste één eigen dashboard, zodat het laatste dashboard niet kan worden verwijderd.

## Widgets

Een widget is een enkele grafiek op het raster. Ondersteunde grafiektypen:

- **Bar** (verticaal of horizontaal)
- **Line**
- **Area** (gevulde trend, ondersteunt meerdere reeksen)
- **Pie**
- **Table** (scrollbaar; klik op een kolomkop om oplopend te sorteren en klik er nogmaals op om aflopend te sorteren. Eén kolom kan worden weergegeven als [statuschips](../nodes/chart-output-node.md#status-chips), één kolom kan [linkknoppen](../nodes/chart-output-node.md#link-buttons) bevatten die een URL in een nieuw tabblad openen, en rijen kunnen een [detailpagina](#detailpaginas) openen)
- **Numeric** (één KPI-waarde met een optionele eenheid)
- **Gauge** (één waarde tegen een min–max-bereik, bijvoorbeeld een percentage)
- **Scatter** (X/Y-punten voor correlatiegrafieken)
- **Proportion** (één balk opgesplitst in aandelen met een percentagelegenda, bijvoorbeeld een taalverdeling)
- **Gantt** (taakdatums, voltooiing en afhankelijkheden)
- **Entity relationships (DB)** (tabellen, velden, PK/FK-sleutels en verbindingen)
- **Bar gauge** (één horizontale gauge per rij met een rood→groen verloop en een waarde, bijvoorbeeld vrije schijfruimte)
- **Text** (een markdown-bericht, bijvoorbeeld een statusnotitie zoals "Laatste uitvoering om 19:47"; ondersteunt [interactieve selectievakjes](../nodes/chart-output-node.md#interactive-task-lists) wanneer de markdown statisch is, en [expliciete genummerde lijsten](../nodes/chart-output-node.md#numbered-lists) voor aangepaste of aflopende nummering)
- **HTML** (uw eigen HTML, CSS en JavaScript in een sandboxed frame. Gebruik de [Action-uitvoer](../nodes/chart-output-node.md#action-output) om een knopklik en JSON-gegevens naar de workflow te sturen en de kaart met het resultaat bij te werken.)
- **HITL** (uw openstaande menselijke beoordelingen. De kop toont `1/n pending`. De workflownaam opent die uitvoering op het canvas. **Approve**, **Request changes** en **Reject** lossen deze op. Het geschiedenis-pictogram naast de widgettitel opent die uitvoering in het geschiedenisdialoogvenster op deze pagina. De widget gebruikt geen bovenliggende rijen en elke persoon ziet zijn eigen wachtrij. Het kan in plaats daarvan de beoordelingen van één Workflow tonen, voor iedereen die die Workflow kan openen; zie [HITL-widgets](#hitl-widgets))

Naast grafieken voert een **Run a workflow**-widget een van uw workflows rechtstreeks vanaf het dashboard uit: op een gesleept bestand, met de invoervelden ervan, of met een knop Run; zie [Run-widgets](#run-widgets).

Elke widget laadt zijn gegevens asynchroon wanneer u het tabblad opent, zodat de pagina responsief blijft terwijl de grafieken worden gevuld.

## Een widget toevoegen

1. Klik op **Add widget**, geef het een titel en kies een grafiektype. Onder de kiezer toont het dialoogvenster een voorbeeld van dat grafiektype met voorbeeldgegevens en worden de verwachte rijen benoemd, zodat u typen kunt vergelijken voordat u iets bouwt.
2. De widget wordt geopend in de workflow-editor met een startgraaf: een [Set](../nodes/set-node.md)-knooppunt dat de rijen produceert, verbonden met een [Chart Output](../nodes/chart-output-node.md)-knooppunt. Vervang het Set-knooppunt door een willekeurige gegevensbron. Een **HITL**-widget is alleen het Chart Output-knooppunt; het leest uw openstaande beoordelingen en heeft geen gegevensbron nodig.
3. Bouw de workflow zodat het knooppunt dat **Chart Output** voedt een array van rijen produceert, en configureer vervolgens de veldtoewijzing van het Chart Output-knooppunt (labelveld, waardeveld, enz.).
4. Sla op, keer terug naar het tabblad Dashboard en de widget wordt weergegeven.

Voor een **Run a workflow**-widget kiest u in plaats daarvan de workflow die moet worden uitgevoerd; de kiezer vermeldt hoe de widget elke workflow zal uitvoeren. De widget wordt rechtstreeks aan het raster toegevoegd; er hoeft geen nieuwe workflow te worden gebouwd.

Dubbelklik op een widget (of gebruik de bewerkknop) om de bijbehorende workflow op elk moment opnieuw te openen. Gebruik **Clone widget** in de widgetkop om zowel de widget als de volledige workflow te dupliceren. De kopie wordt onder het origineel geplaatst en voorzien van het label **(Copy)**, zodat u deze onafhankelijk kunt bewerken.

## HITL-widgets

Een nieuwe HITL-widget toont elke beoordeling die in uw eigen wachtrij staat te wachten. Om alleen die van één Workflow te tonen, opent u de **Instellingen** van de widget:

1. Kies onder **Workflow** de Workflow. De lijst bevat de Workflows die u kunt openen, van uzelf of gedeeld met u of uw team, met een stap die op een persoon wacht: een Agent met menselijke beoordeling, of een Slack-goedkeurings-, knoppen- of formulierstap. Het pictogram ernaast opent die Workflow in een nieuw tabblad.
2. Heeft de Workflow één zo'n stap, dan wordt die automatisch gekozen. Heeft hij er meerdere, dan toont **Select agent** ze op node-naam, met **All agents** bovenaan; Slack-stappen zijn gemarkeerd met **(Slack)**.
3. Sla op. De `1/n pending` in de kop telt alleen die beoordelingen. Kies **Alle workflows** om weer uw eigen wachtrij te tonen.

Dezelfde keuze staat op het canvas, in de eigenschappen van de Chart Output-node. **Verfijnen met AI** kan haar maken (“toon alleen de factuurgoedkeuringen”), en dat kan ook door een nieuwe widget te beschrijven waarin de Workflow wordt genoemd. Elke wijziging is een Workflow-bewerking en verschijnt dus in de Edit History.

- **Wie de beoordelingen ziet.** Een widget die op een Workflow is gefilterd, toont de beoordelingen van die Workflow aan iedereen die de Workflow kan openen, en zij kunnen vanuit de widget goedkeuren, wijzigingen aanvragen of afwijzen, net zoals zij de Workflow zouden kunnen uitvoeren. Een niet-gefilterde widget toont iedereen de eigen wachtrij.
- **Wie de widget ziet.** Wie de gekozen Workflow niet kan openen, ziet de widget helemaal niet, ook niet op een dashboard dat met hem is gedeeld. Als de eigenaar van het dashboard de toegang tot de Workflow verliest of de Workflow wordt verwijderd, ziet de eigenaar “You no longer have access to the workflow this widget shows” en kan hij in de **Instellingen** een andere kiezen.
- **Alleen bereikbare keuzes.** Een Workflow die u niet kunt openen, wordt geweigerd wanneer de widget wordt opgeslagen, of dat nu via de instellingen, het canvas of de AI gebeurt.

## Detailpagina's

Een tabelwidget kan zijn rijen koppelen aan een ander dashboard, dat vervolgens werkt als een detailpagina: één dashboard dat elke klant, factuur of ticket bedient.

1. Open de **Settings** van de tabelwidget en kies het dashboard onder **Row link**.
2. Voer de **Record column** in, de kolom waarvan de waarde de rij identificeert (bijvoorbeeld `id`), en optioneel een **Label column** die deze een naam geeft (bijvoorbeeld `name`).
3. Sla op. Als u op een rij klikt (of deze focust en op Enter drukt), wordt het gekoppelde dashboard geopend met `?record=<value>&label=<name>`.

Op het detaildashboard leest elke widget-workflow de waarde als `$page.record` (zie [Chart Output](../nodes/chart-output-node.md#detail-pages-pagerecord)), en toont de pagina `Dashboard / <label>` boven het raster met een knop om het record te wissen. Met Terug keert u terug naar de tabel waar u vandaan kwam.

- **Wie het kan openen.** Rijen zijn alleen klikbaar voor kijkers die het gekoppelde dashboard kunnen openen. Anderen zien dezelfde tabel zonder links.
- **Recordformaat.** Het record komt uit de URL, dus het detaildashboard bepaalt wat het accepteert. In de instellingen ervan is **Detail page records** een van de volgende: ID's (letters, cijfers, `-`, `_` en `.`, tot 128 tekens; de standaardwaarde), getallen, UUID's of e-mailadressen. Elke andere waarde wordt geweigerd voordat een widget wordt uitgevoerd, en de widgets tonen "This page does not accept that record".
- **Nog steeds uitgevoerd als de eigenaar.** Ook op een detailpagina worden widgets uitgevoerd als de eigenaar van het dashboard. Bouwers moeten `$page.record` alleen doorgeven waar een node het escapet, nooit rechtstreeks in querytekst.
- **Caching.** Elke widget cachet zijn grafiek per record, gedurende dezelfde time-to-live als de widget, en bewaart de 50 meest recent gebruikte records.
- **Checklists.** Het aanvinken van een selectievakje in een tekstwidget op een detailpagina wordt alleen voor dat record opgeslagen; andere records en het dashboard zonder record behouden de hunne (zie [Interactieve takenlijsten](../nodes/chart-output-node.md#interactive-task-lists)).

## Run-widgets

Een **Run a workflow**-widget voert een van uw workflows uit en toont het resultaat: status, uitvoeringstijd en uitvoer. Wat er wordt getoond, hangt af van wat de workflow verwacht:

- **Een bestand.** Voor een workflow die begint met een [File Upload Trigger](../nodes/file-upload-trigger-node.md), sleept u er een bestand naartoe (of klikt u om er een te kiezen), waarna de widget het uploadt via de eenmalige uploadlink van de trigger. De widget toont de bestandstypen en -grootte die de trigger accepteert en weigert andere bestanden vóór het uploaden. Wanneer de workflow ook begint met een Text Input-node, toont de widget de bijbehorende velden naast de dropzone: kies een bestand, vul de velden in en **Run** verzendt beide. De waarden reizen mee met de uploadlink die de widget aanmaakt, zodat een gedeelde uploadlink ze niet kan instellen.
- **Invoervelden.** Voor een workflow die begint met een Text Input-node, toont de widget de velden met hun standaardwaarden; **Run** voert de workflow uit met uw waarden. Waarden voor velden die de workflow niet heeft, worden genegeerd.
- **Niets.** Een workflow zonder invoer krijgt een **Run**-knop.

De knop **Wrap** bij het resultaat breekt lange uitvoerregels binnen het vak af; schakel deze uit om de JSON-indeling van de uitvoer te lezen.

- Iedereen die het dashboard kan openen, kan de widget uitvoeren, net zoals iedereen een grafiek kan vernieuwen. Toegang tot de workflow verloopt via de eigenaar van het dashboard: voor het toevoegen van de widget is een workflow nodig die zowel u als de eigenaar kunnen uitvoeren, en de uitvoering zelf gebruikt de referenties van de workflow-eigenaar, net als elke uploadlink.
- Het resultaat blijft op uw scherm staan totdat u de pagina verlaat; andere kijkers zien uw bestanden, waarden of resultaten niet. De uitvoering verschijnt in de uitvoeringsgeschiedenis met de trigger `dashboard`.
- Het delen van een dashboard verleent nooit toegang tot de workflow zelf. **Edit workflow** opent deze voor mensen die al toegang hebben, en **Fine-tune with AI** wordt niet aangeboden.
- Bestandsuitvoeringen worden uitgevoerd op de hoofdinstantie, waar geüploade bestanden worden opgeslagen, net als elke uitvoering van een File Upload Trigger.

## Een widget genereren met AI

Klik op **AI**, beschrijf de gewenste metriek (bijvoorbeeld "workflow success rate over the last 30 days as a bar chart") en kies een LLM-referentie en -model. Heym genereert een volledige widgetworkflow die eindigt in een Chart Output-knooppunt en voegt deze toe aan het raster. Zie [Chart Output](../nodes/chart-output-node.md#example-ai-prompts) voor voorbeeldprompts per grafiektype.

De widget krijgt een korte titel van een of twee woorden in de taal van uw verzoek, zoals “Open dossiers”. Een titel bevat nooit de id van een datatabel; als het model de widget met een zin benoemt, houdt Heym de eerste paar woorden over.

De widget-API kan ook zonder AI een **telkaart** maken: een `text`-widget op een datatabel (`data_table_id`) met `count_column` en `count_value` toont hoeveel rijen die waarde hebben; de titel van de widget noemt de waarde. Heym Work laat pagina's die uit een datatabel zijn gemaakt beginnen met één telkaart per status.

Gebruik de knop **Fine-tune with AI** van een widget om een bestaande widget met een nieuwe instructie te herzien. Elke AI-finetuning maakt een momentopname van de vorige workflow in de **Edit History** van de widget, zodat u wijzigingen kunt bekijken of terugdraaien vanuit de workflow-editor.

## Vanuit Chat en MCP

[Chat](./chat-tab.md), en MCP-clients via de [`heym_chat`-tool](./mcp-tab.md), kunnen uw dashboards lezen, widgets toevoegen, hernoemen of verwijderen en de indeling van een dashboard opschonen. Heym Work toont elk dashboard als een pagina, zodat dezelfde antwoorden ook de pagina's dekken.

- **Welke dashboards er zijn en wat erop staat.** Vraag "welke dashboards heb ik?", "wat staat er op het Sales-dashboard?" of "op welk dashboard staat de omzet-workflow?". Chat somt uw eigen dashboards en de met u gedeelde dashboards op, met uw toegangsrechten en een link naar elk dashboard, plus elke widget erop: titel, grafiektype en de workflow erachter. Een [HITL-widget](#hitl-widgets) gefilterd op een workflow die u niet kunt openen, blijft verborgen, net als op het dashboard zelf.
- **Een nieuwe widget.** Vraag "voeg een grafiek van openstaande cases per status toe aan het Sales-dashboard". Chat plaatst eerst een lege widget op het dashboard, schrijft vervolgens de eigen workflow van de widget, voert testruns uit en lost fouten op totdat een run slaagt, op dezelfde manier waarop het [workflows bouwt](./chat-tab.md#workflows-maken). Er blijft geen afzonderlijke workflow achter en elke opslag verschijnt in de Edit History van de widget. De titel en het grafiektype van de widget volgen wat Chat opslaat.
- **Een bestaande workflow.** Vraag "plaats de omzet-workflow op het Sales-dashboard". Een workflow die eindigt in een Chart Output-node wordt een grafiekwidget met een eigen kopie van de workflow, zodat latere wijzigingen aan de widget het origineel nooit beïnvloeden. Een workflow met een trigger- of input-node kan geen grafiekwidget worden. Elke andere workflow wordt een [run-widget](#run-widgets), waarvoor ook een workflow nodig is die de dashboardeigenaar kan uitvoeren.
- **Een widget hernoemen of verwijderen.** Vraag "hernoem de Omzet-widget naar Sales" of "verwijder de widget Openstaande cases". De workflow van een grafiekwidget krijgt ook de nieuwe naam; de workflow van een run-widget behoudt zijn eigen naam. Het verwijderen van een grafiekwidget verwijdert ook de workflow ervan, net zoals de verwijderknop van de widget; de workflow van een run-widget blijft behouden. Chat verwijdert alleen een widget die u expliciet hebt aangevraagd, en vraagt eerst om verduidelijking als uw woorden overeenkomen met meerdere widgets.
- **Opschonen.** Vraag "schoon het Sales-dashboard op", of "voeg deze drie widgets toe en schoon op". Chat rangschikt de widgets die u ziet in hun volgorde, net zoals de knop **Opschonen** doet: rijen van twee of drie willekeurig, zodat opnieuw vragen een andere opstelling oplevert. Vraag om een aantal per rij ("drie per rij") om rijen van die grootte te krijgen. Dit ordent het dashboard in Heym; Heym Work behoudt zijn eigen rangschikking van een pagina, die via de eigen **Opschonen**-knop van de pagina wordt gewijzigd.

Nieuwe widgets komen onder de bestaande widgets van het dashboard en worden, zoals elke widget, uitgevoerd als de dashboardeigenaar. Toevoegen, hernoemen, verwijderen en opschonen vereisen schrijftoegang tot het dashboard. Het bouwen van een nieuwe widget vereist een chat die workflows kan bouwen: het tabblad Chat, Heym Work Chat voor editors en `heym_chat`.

## De lay-out bewerken

Schakel **Edit** in om de bewerkingsmodus te openen, waarin u widgets kunt slepen en het formaat ervan kunt wijzigen op een raster van 12 kolommen. Lay-outwijzigingen worden automatisch opgeslagen. Widgettitels kunnen inline vanuit de widgetkop worden bewerkt.

## Caching en vernieuwen

Elke widget cachet zijn laatst berekende gegevens op de server gedurende een configureerbare time-to-live (TTL). Zolang de cache vers is, levert het opnieuw openen van het dashboard het opgeslagen resultaat in plaats van de workflow opnieuw uit te voeren. De cache wordt telkens ter plaatse vervangen wanneer de gegevens opnieuw worden berekend (één cache per widget, plus één per record op een [detailpagina](#detail-pages)), en wordt automatisch ongeldig gemaakt wanneer u de workflow van de widget bewerkt.

Gebruik de knop **Refresh** van een widget (of **Refresh** in de werkbalk) om de cache te omzeilen en onmiddellijk opnieuw te berekenen.

## Delen

Eigenaren delen een dashboard vanuit de instellingen, met individuele gebruikers (via e-mail) of met elk [team](teams-tab.md) waartoe zij behoren. Elke deling is **Lezen** of **Schrijven**; wanneer iemand zowel een persoonlijke als een teamdeling heeft, geldt de sterkste.

| Actie | Eigenaar | Schrijven | Lezen |
|--------|:-----:|:-----:|:----:|
| Widgets bekijken, vernieuwen, automatisch vernieuwen gebruiken | ✓ | ✓ | ✓ |
| Detailpagina's openen, run-widgets uitvoeren | ✓ | ✓ | ✓ |
| Widgets toevoegen, klonen, verwijderen, hernoemen en formaat wijzigen; AI-generatie en fijnafstelling; checklistitems afvinken | ✓ | ✓ | |
| De workflow van een widget openen in de editor | ✓ | ✓ | |
| Het dashboard hernoemen of verwijderen, het recordformaat instellen, deling beheren | ✓ | | |

**Widgets worden altijd uitgevoerd als de eigenaar van het dashboard.** Wie er ook meekijkt, een widget gebruikt de inloggegevens en globale variabelen van de eigenaar, en de uitvoeringen verschijnen in de uitvoeringsgeschiedenis en traces van de eigenaar. Teamleden zien dus dezelfde gegevens zonder toegang tot de onderliggende accounts, en elke kijker deelt het ene gecachte resultaat per widget. Widgets die een samenwerker met schrijfrechten toevoegt of kloont, behoren eveneens toe aan de eigenaar.

Daarom draagt **Schrijven** hetzelfde vertrouwen als het delen van een workflow ter bewerking: een samenwerker met schrijfrechten kan wijzigen wat met uw inloggegevens wordt uitgevoerd. Verleen dit alleen aan personen die u uw workflows zou laten bewerken. Een testuitvoering die een samenwerker vanuit de workflow-editor start, gebruikt diens eigen inloggegevens, zoals bij elke gedeelde workflow; alleen het dashboard zelf wordt uitgevoerd als de eigenaar. **Lezen** verleent geen toegang tot de widget-workflows, en alleen-lezen-kijkers ontvangen de grafiek zelf, maar niet de uitvoeringsdetails per knooppunt erachter.

Het verwijderen van een deling, of het verlagen van schrijven naar lezen, wordt onmiddellijk van kracht.

## Gerelateerd

- [Chart Output-knooppunt](../nodes/chart-output-node.md)
- [Analytics-tab](analytics-tab.md) — ingebouwde uitvoeringsstatistieken (te onderscheiden van door gebruikers gebouwde dashboards)

## Planningen en databasediagrammen

Kies **Gantt** in Widget toevoegen om taken in de loop van de tijd met voltooiing en afhankelijkheidskoppelingen weer te geven, of **Entity relationships (DB)** om tabellen, velden en hun relaties in kaart te brengen. Beide typen gebruiken de [Chart Output-node](../nodes/chart-output-node.md#gantt-schedules) en zijn ook beschikbaar op Heym Work-pagina's. Wanneer Work widgets voorstelt voor een planning of databaseschema, tekent het voorbeelden op basis van de voorgestelde taken of entiteiten.

After a fine-tune, or a change Chat made, the widget shows **Revert previous** (an undo arrow). It puts the widget back as it was before that change. The button stays until you reload the page, revert, or the widget changes again. When the widget's workflow was saved after the change, Heym refuses the revert and says so, so a later edit is never overwritten; restore an older version from the workflow's Edit History instead.
