# Kryptering av körhistorik

Kryptering av körhistorik håller indata, utdata och nodresultat från ett workflows körningar krypterade i vila. Ingen ser dem som standard, inte heller workflowets ägare eller instansadministratörer. När någon behöver en körning låses den upp i [Execution History](./execution-history.md), servern dekrypterar den för just den begäran och upplåsningen skrivs till [granskningsloggen](./audit.md).

## När den ska användas

Använd den för produktionsworkflows vars körningar bär data som människor inte bör bläddra i: personuppgifter från formulär, chattar och inkorgar, HR- och lönesteg, patient- eller kundregister, betalningsuppgifter. Workflowet fortsätter att köra och behåller sin historik; endast innehållet är förseglat, och att öppna det är ett registrerat beslut i stället för ett klick som vem som helst kan göra.

Rapporten [Workflow-analys](./workflow-analysis.md) föreslår att den slås på när ett workflow verkar behandla personuppgifter eller delas med andra människor.

## Slå på den

Öppna workflowet, avmarkera alla noder och slå på **Kryptera körhistorik** i panelen **Egenskaper** på workflow-nivå. Endast workflowets ägare kan ändra den; medarbetare ser dess tillstånd. Varje ändring granskas som `workflow.run_history_encryption` med `enabled=true` eller `enabled=false`.

Inställningen gäller från och med den stunden:

- Körningar som skrivs medan den är på krypteras, oavsett vad som startade dem: webhooks, triggers, cron, MCP, Portalen, boards, instrumentpanelswidgetar och testkörningar i editorn på canvas.
- Körningar av underworkflows som startas av en krypterad körning krypteras också.
- Att slå av den dekrypterar ingenting. Körningar som registrerades medan den var på förblir krypterade.

## Vad som lagras

| Del av körningen | Lagras som |
|-----------------|-----------|
| Indata, utdata | Krypterade |
| Nodutdata, fel, verktygsanrop, granskningsdetaljer | Krypterade |
| Vilka noder som kördes, deras status och varaktighet | Okrypterat, så tidslinjer, analys och varningar fortsätter att fungera |
| Status, starttid, varaktighet, trigger, instans | Okrypterat, som för varje körning |

Medan en körning pågår håller registerraden som andra instanser läser den från dess indata och nodresultat förseglade på samma sätt.

En körning som väntar i en [concurrency-kö](./webhooks.md#concurrency-limit-and-queued-runs) eller går genom [Lastfördelning](./cluster.md) lämnar också en körad efter sig. Dess indata och utdatadelen av resultatet förseglas med samma nyckel, och instansen som kör den dekrypterar dem i minnet.

Inställningen omfattar körhistorik. LLM- och Agent-anrop registreras också som [Traces](../tabs/traces-tab.md), vilka hålls åtskilda från körhistoriken.

Krypteringen är AES-256-GCM. Varje körning förseglas med en nyckel som tillhör workflowets ägare och härleds från en slumpmässig hemlighet som sparas för den användaren. Hemligheten lindas in med serverns `ENCRYPTION_KEY`, returneras aldrig av något API och krypteras om av [nyckelrotation](./security.md#rotating-the-key) precis som autentiseringsuppgifter. Varje chiffertext är bunden till sin egen körning, så den kan inte kopieras till en annan.

## Låsa upp en körning

Krypterade körningar visar en låsikon i båda historikdialogerna. När en väljs visas **Krypterad körning** i stället för dess data.

1. Klicka på **Lås upp**.
2. Bekräfta i dialogrutan. Den talar om att kontot, workflowet, körningen och tiden kommer att skrivas till granskningsloggen.
3. Körningen öppnas med sina indata, utdata och nodresultat för resten av sessionen.

Historikdialogerna tar aldrig emot data från en krypterad körning förrän den har låsts upp, så den färdas inte över nätverket i förväg. Upplåsning kräver minst läsåtkomst till workflowet och granskas som `workflow.history_unlock` för ägare, medarbetare och administratörer lika, med fälten `permission` och `owned`. En nekad upplåsning granskas med `outcome=denied`.

En låst körning kan inte föras till canvas, varken med **Bring to Canvas** eller genom att dubbelklicka på den, förrän den har låsts upp. En körningslänk till en låst körning frågar **Öppna denna krypterade körning?** först, och att bekräfta är samma granskade upplåsning.

Historiksökningen körs på servern, som matchar en krypterad körning endast efter dess workflow, status och trigger. Körningar som har låsts upp i den här sessionen matchas också efter sitt innehåll, i webbläsaren, i båda historikdialogerna.

## Bevaka en pågående körning

När canvas ansluter till en körning av ett sådant workflow som fortfarande pågår eller väntar på en [granskning](./human-in-the-loop.md), via **Öppna live**, en körningslänk eller genom att följa någon, frågar det först **Bevaka denna krypterade körning?** (eller **Öppna denna krypterade körning?** för en pausad körning). En körning som startades i editorn och pausar för granskning frågar också innan canvas fortsätter att följa den. Ingenting streamas förrän bekräftelsen ges. Bekräftelsen granskas som `workflow.live_run_unlock`, och körningen streamas sedan med sina indata och nodresultat, inklusive sitt slutresultat. Den som startade en körning i editorn bevakar den direkt.

[Heym Work](./heym-work.md) visar krypterade körningar på samma sätt i Aktivitet och i Snabbpanelen och låser upp dem genom samma granskade steg.

## Vad som hoppar över krypterade körningar

Allt annat som läser körningsinnehåll utelämnar krypterade körningar och anger hur många som utelämnats:

| Läsare | Beteende |
|--------|----------|
| Chat `get_workflow_run_history` (även `heym_chat` över MCP) | Listar körningar utan krypterade, lägger till `encrypted_runs_skipped`; nekar detaljerna för en krypterad körning |
| Chat `get_recent_executions` | Utelämnar krypterade körningar, lägger till `encrypted_runs_skipped` |
| [Heym-noden](../nodes/heym-node.md) **Get Execution History** | Utelämnar krypterade körningar från `executions`, lägger till `encrypted_skipped` |
| Körningens status-URL och MCP `heym_execution_status` | Returnerar utdata endast till anroparen som startade körningen, med `status_token` (MCP: `run_token`) som det köade svaret returnerade; alla andra får statusen med `encrypted: true` och inga utdata |
| [Evals](../tabs/evals-tab.md) exempelindata | Använder den senaste körningen som inte är krypterad |
| Historiksökning | Matchar workflowets namn, status och trigger för krypterade körningar, aldrig deras innehåll |

Antal och varaktigheter inkluderar fortfarande krypterade körningar, så [Analytics](../tabs/analytics-tab.md), [Alerts](../tabs/alerts-tab.md) och statusuppdelningar är oförändrade. Arbete som fortsätter en pausad körning, som en återupptagning av [Human-in-the-Loop](./human-in-the-loop.md) eller en [Board](../tabs/board-tab.md)-kedja, dekrypterar på servern för att fortsätta och visar aldrig data.

## Relaterat

- [Execution History](./execution-history.md)
- [Granskningsloggning](./audit.md)
- [Säkerhet](./security.md)
- [Workflow-analys](./workflow-analysis.md)
