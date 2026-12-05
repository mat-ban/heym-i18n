# Versleuteling van uitvoeringsgeschiedenis

Versleuteling van de uitvoeringsgeschiedenis houdt de invoer, uitvoer en noderesultaten van de uitvoeringen van een workflow versleuteld in rust. Standaard ziet niemand ze, ook de workflow-eigenaar en instantiebeheerders niet. Wanneer iemand een uitvoering nodig heeft, ontgrendelt die persoon deze in de [Uitvoeringsgeschiedenis](./execution-history.md), ontsleutelt de server deze voor dat ene verzoek, en wordt het ontgrendelen vastgelegd in de [Audit Logging](./audit.md).

## Wanneer u het gebruikt

Gebruik het voor productieworkflows waarvan de uitvoeringen gegevens bevatten die mensen niet zouden moeten doorbladeren: persoonsgegevens uit formulieren, chats en inboxen, HR- en loonstappen, patiënt- of klantgegevens, betalingsgegevens. De workflow blijft draaien en behoudt zijn geschiedenis; alleen de inhoud is verzegeld, en het openen ervan is een vastgelegde beslissing in plaats van een klik die iedereen kan maken.

Het rapport van de [Workflow-analyse](./workflow-analysis.md) stelt voor om het in te schakelen wanneer een workflow persoonsgegevens lijkt te verwerken of met andere mensen wordt gedeeld.

## Inschakelen

Open de workflow, hef de selectie van alle nodes op en schakel **Encrypt run history** in het **Properties**-paneel op workflowniveau in. Alleen de workflow-eigenaar kan dit wijzigen; medewerkers zien de status. Elke wijziging wordt geaudit als `workflow.run_history_encryption` met `enabled=true` of `enabled=false`.

De instelling geldt vanaf dat moment:

- Uitvoeringen die worden geschreven terwijl de instelling aan staat, zijn versleuteld, ongeacht wat de uitvoering heeft gestart: webhooks, triggers, cron, MCP, het portaal, boards, dashboardwidgets en testuitvoeringen van de editor op het canvas.
- Subworkflow-uitvoeringen die door een versleutelde uitvoering worden gestart, zijn ook versleuteld.
- Uitschakelen ontsleutelt niets. Uitvoeringen die zijn vastgelegd terwijl de instelling aan stond, blijven versleuteld.

## Wat wordt opgeslagen

| Onderdeel van de uitvoering | Opgeslagen als |
|-----------------|-----------|
| Invoer, uitvoer | Versleuteld |
| Node-uitvoer, fouten, tool-aanroepen, beoordelingsdetails | Versleuteld |
| Welke nodes hebben gedraaid, hun status en duur | Onversleuteld, zodat tijdlijnen, analyses en waarschuwingen blijven werken |
| Status, starttijd, duur, trigger, instantie | Onversleuteld, zoals bij elke uitvoering |

Terwijl een uitvoering nog bezig is, bevat de registry-rij waaruit andere instanties deze lezen, de invoer en noderesultaten op dezelfde manier verzegeld.

Een uitvoering die in een [wachtrij](./webhooks.md#concurrency-limit-and-queued-runs) wacht of door [Load Distribution](./cluster.md) gaat, laat ook een wachtrijrij achter. De invoer en het uitvoergedeelte van het resultaat zijn met dezelfde sleutel verzegeld, en de instantie die de uitvoering draait, ontsleutelt ze in het geheugen.

De instelling dekt de uitvoeringsgeschiedenis. LLM- en Agent-aanroepen worden ook vastgelegd als [Traces](../tabs/traces-tab.md), die afzonderlijk van de uitvoeringsgeschiedenis worden bewaard.

Versleuteling is AES-256-GCM. Elke uitvoering wordt verzegeld met een sleutel die eigendom is van de workflow-eigenaar en is afgeleid van een geheim dat willekeurig voor die gebruiker wordt bewaard. Het geheim is verpakt met de `ENCRYPTION_KEY` van de server, wordt door geen enkele API teruggegeven en wordt bij [sleutelrotatie](./security.md#rotating-the-key) opnieuw versleuteld, net als referenties. Elke ciphertext is aan de eigen uitvoering gebonden, zodat deze niet naar een andere kan worden gekopieerd.

## Een uitvoering ontgrendelen

Versleutelde uitvoeringen tonen een slotpictogram in beide geschiedenisdialogen. Wanneer u er een selecteert, verschijnt **Encrypted run** in plaats van de gegevens.

1. Klik op **Unlock**.
2. Bevestig in de dialoog. Deze meldt dat uw account, de workflow, de uitvoering en het tijdstip in de auditlog worden vastgelegd.
3. De uitvoering opent met de invoer, uitvoer en noderesultaten voor de rest van de sessie.

De geschiedenisdialogen ontvangen de gegevens van een versleutelde uitvoering nooit voordat deze is ontgrendeld, zodat ze niet vooraf over het netwerk reizen. Ontgrendelen vereist ten minste leestoegang tot de workflow en wordt voor eigenaren, medewerkers en beheerders gelijkelijk geaudit als `workflow.history_unlock`, met de velden `permission` en `owned`. Een geweigerde ontgrendeling wordt geaudit met `outcome=denied`.

Een vergrendelde uitvoering kan niet naar het canvas worden gebracht, niet via **Bring to Canvas** en niet door erop te dubbelklikken, totdat deze is ontgrendeld. Een uitvoeringslink naar een vergrendelde uitvoering vraagt eerst **Open this encrypted run?**, en het bevestigen daarvan is dezelfde geauditeerde ontgrendeling.

Het zoeken in de geschiedenis draait op de server, die een versleutelde uitvoering alleen matcht op de workflow, status en trigger. Uitvoeringen die u in deze sessie hebt ontgrendeld, worden ook op inhoud gematcht, in uw browser, in beide geschiedenisdialogen.

## Een lopende uitvoering volgen

Wanneer het canvas verbinding maakt met een uitvoering van zo'n workflow die nog draait of op een [beoordeling](./human-in-the-loop.md) wacht, via **Open live**, een uitvoeringslink of het volgen van iemand, vraagt het eerst **Watch this encrypted run?** (of **Open this encrypted run?** voor een gepauzeerde uitvoering). Een uitvoering die u in de editor hebt gestart en die voor een beoordeling pauzeert, vraagt dit ook voordat het canvas deze blijft volgen. Er wordt niets gestreamd totdat u bevestigt. De bevestiging wordt geaudit als `workflow.live_run_unlock`, en de uitvoering streamt daarna met de invoer en noderesultaten, inclusief het eindresultaat. De persoon die een uitvoering in de editor heeft gestart, volgt deze rechtstreeks.

[Heym Work](./heym-work.md) toont versleutelde uitvoeringen op dezelfde manier in Activiteit en de Quick Drawer, en ontgrendelt ze via dezelfde geauditeerde stap.

## Wat versleutelde uitvoeringen overslaat

Al het overige dat uitvoeringsinhoud leest, laat versleutelde uitvoeringen buiten beschouwing en meldt hoeveel het er heeft overgeslagen:

| Lezer | Gedrag |
|--------|----------|
| Chat `get_workflow_run_history` (ook `heym_chat` via MCP) | Vermeldt alleen niet-versleutelde uitvoeringen, voegt `encrypted_runs_skipped` toe; weigert de details van een versleutelde uitvoering |
| Chat `get_recent_executions` | Laat versleutelde uitvoeringen buiten beschouwing, voegt `encrypted_runs_skipped` toe |
| [Heym-node](../nodes/heym-node.md) **Get Execution History** | Laat versleutelde uitvoeringen weg uit `executions`, voegt `encrypted_skipped` toe |
| Status-URL van een uitvoering en MCP `heym_execution_status` | Geven uitvoer alleen terug aan de aanroeper die de uitvoering heeft gestart, met het `status_token` (MCP: `run_token`) dat de wachtrijrespons heeft geretourneerd; iedereen krijgt de status met `encrypted: true` en zonder uitvoer |
| Voorbeeldinvoer van [Evaluaties](../tabs/evals-tab.md) | Gebruikt de meest recente uitvoering die niet versleuteld is |
| Zoeken in de geschiedenis | Matcht workflownaam, status en trigger van versleutelde uitvoeringen, nooit de inhoud |

Aantallen en duurgegevens omvatten versleutelde uitvoeringen nog steeds, dus [Analytics](../tabs/analytics-tab.md), [Waarschuwingen](../tabs/alerts-tab.md) en statusuitsplitsingen blijven ongewijzigd. Werk dat een gepauzeerde uitvoering vervolgt, zoals een Human-in-the-Loop-hervatting of een [Board](../tabs/board-tab.md)-keten, ontsleutelt op de server om door te gaan en toont de gegevens nooit.

## Gerelateerd

- [Uitvoeringsgeschiedenis](./execution-history.md)
- [Audit Logging](./audit.md)
- [Beveiliging](./security.md)
- [Workflow-analyse](./workflow-analysis.md)
