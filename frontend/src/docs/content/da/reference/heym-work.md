# Heym Work

**Heym Work** er en ekstra brugerflade til forretningsteams, bygget oven på Heym. Brugere beskriver en opgave med egne ord, besvarer et par spørgsmål og modtager et workflow, som Heym har bygget og testet. Arbejdet foregår fra sider tilpasset formålet, anmeldelser håndteres direkte, og enhver kørsel vises med navnet på den person, der startede den. Heym afvikler alle opgaver i baggrunden.

Heym Work kører som en selvstændig container ved siden af Heym med en separat licens fra Heym-teamet. Læs mere og anmod om en prøveperiode på [heym.run/enterprise](https://heym.run/enterprise). Se [Heym Work-filmen](https://youtu.be/5Z2gGo6bcpU) for en to minutters introduktion.

## Hvad forretningsteams får

| Område | Funktion |
|--------|----------|
| **Chat** | Beskrivelse af en opgave sker via tekst eller stemme. Heym efterspørger de nødvendige oplysninger, opbygger et workflow, tester det og markerer det som Verificeret. |
| **Flows** | Redaktører opbygger et flow ud fra valg frem for på et lærred: hvad der starter det, et valgfrit AI-udkast samt handlinger i Slack, Google Sheets og e-mail. Svar fra Slack fortsætter kørslen, og godkendelser afventer også i Aktivitet. Se [Flows](#flows). |
| **Sider** | Fastgjorte sider med widgets: tal, grafer, tabeller med statuschips, filoverførselsfelter og godkendelser. En tabelrække kan åbne sin egen detaljeside. |
| **Godkendelser** | Gennemgange fra [Human-in-the-Loop](./human-in-the-loop.md)-trin afventer i Aktivitet og på sider med valgmulighederne Godkend, Anmod om ændringer og Afvis. |
| **Aktivitet** | Hver kørsel med angivelse af den person, der startede den, og instansen, der udførte den. |
| **Roller** | Ejer, Redaktør og Læser. Log ind foregår via det [Single Sign-On](./sso.md), som Heym allerede benytter. |
| **Brancheudgaver** | Udgaver til jura, uddannelse, finans, logistik, energi og e-handel åbnes med færdige sider, eksempeldata og tilpassede workflows til branchen. |

## Flows

**Flows** findes i menuen i Heym Work for Redaktører og Ejere. Et flow er sammensat af valg i stedet for noder, og Heym Work gemmer det som et almindeligt Heym-workflow via Heym-API'et på vegne af den person, der oprettede det. Heyms adgangsregler, redigeringshistorik og triggersynkronisering gælder som i editoren, og hver kørsel vises i Aktivitet som enhver anden.

| Del | Valgmuligheder |
|---|---|
| **Hvad der starter det** | Efter behov, ifølge en tidsplan, ved en Slack-meddelelse, når en Google Sheets-fane ændres (rækker tilføjet, ændret eller slettet), eller når en e-mail modtages i en Gmail-konto, en Outlook- eller Microsoft 365-postkasse eller en IMAP-indbakke. En Gmail-trigger kan overvåge indbakken, én fane som Primary, Important, Starred, Sent, all mail eller en etiket, reagere kun på valgte adresser og markere e-mailen som læst, arkivere den eller flytte den til Papirkurven, når kørslen starter. En Outlook-trigger kan overvåge indbakken, Focused eller Other, high importance, Sent Items, all mail eller en mappe, reagere kun på flaggede e-mails eller valgte adresser og markere e-mailen som læst, flytte den til Archive eller flytte den til Deleted Items, når kørslen starter. Forbindelsen **Email inbox** viser Gmail-konti, Outlook-postkasser og IMAP-indbakker sammen, og den valgte afgør, hvilken trigger flowet bruger. Flow, der blev gemt før Gmail, beholder deres IMAP-indbakke. Regnearks- og e-mailtriggere kontrollerer hvert 1., 5., 15. eller 60. minut. |
| **AI-udkast** (valgfrit) | En model og instruktioner omdanner det, der startede flowet, til tekst for de efterfølgende trin. Et flow, der ikke starter fra et regneark eller en e-mail, kan først læse seneste Slack-meddelelser fra en kanal eller tråd. |
| **Hvad der sker derefter** | Handlinger i rækkefølge i et af de tre værktøjer, uanset hvad der startede flowet. **Slack:** kanalmeddelelse, direkte besked, formular, meddelelse med knapper, godkendelse, trådsvar, meddelelsesopdatering og endeligt resultat. **Google Sheets:** tilføj en række eller opdater den række, der blev ændret. **E-mail:** send en e-mail fra en Gmail-konto, en Outlook- eller Microsoft 365-postkasse eller en SMTP-server. Forbindelsen **Email sending** viser alle tre sammen, og den valgte afgør, hvilken node der sender. |

- **Svar fortsætter kørslen.** En godkendelse, knapper eller en formular sætter kørslen på pause, indtil nogen svarer i Slack. En godkendelse afventer også i Aktivitet, og en beslutning truffet et af stederne fjerner knapperne fra Slack-meddelelsen. Senere Slack-trin forbliver i den første meddelelses tråd.
- **Ét enkelt Forbindelseskort.** Hvert flow viser Slack-arbejdsområdet, Google Sheets-kontoen og de indbakker, det læser fra og sender med. Det er Heym-legitimationsoplysninger: **Slack Bot** (et bot-token, `xoxb-…`), **Google Sheets**, **Gmail**, **Outlook**, **IMAP** og **SMTP**; manglende legitimationsoplysninger kan tilføjes direkte fra flowet.
- **Én Slack-app til hvert flow.** I Slack-appen indstilles URL'en for interaktivitetsanmodninger til `https://<dit Heym>/api/slack/interactions/<legitimations-id>` og URL'en for hændelsesabonnementer til `https://<dit Heym>/api/slack/events/<legitimations-id>`. Heym Work viser begge for den valgte forbindelse. Alle flows på disse legitimationsoplysninger deler dem.
- **Slack-triggere vælger, hvad de lytter til:** meddelelser i kanaler og direkte beskeder, direkte beskeder til botten, omtaler af botten eller meddelelser i en enkelt kanal. Bottens egne indlæg starter aldrig et flow.
- **Krav.** Flows kræver Heym 0.0.131 eller nyere.

De trin, et flow opbygger, er de samme noder, som kan bruges på lærredet: [Slack](../nodes/slack-node.md), [Slack Trigger](../nodes/slack-trigger-node.md), [Google Sheets](../nodes/google-sheets-node.md), [Google Sheets Trigger](../nodes/google-sheets-trigger-node.md), [Gmail Trigger](../nodes/gmail-trigger-node.md), [Outlook Trigger](../nodes/outlook-trigger-node.md), [IMAP Trigger](../nodes/imap-trigger-node.md), [Gmail Send](../nodes/gmail-send-node.md), [Outlook Send](../nodes/outlook-send-node.md), [Send Email](../nodes/send-email-node.md) og [Cron](../nodes/cron-node.md).

## Tilslutning af Heym Work

Se [installationsvideoen](https://youtu.be/zXGfg1HPSLk) for hele installationsprocessen, fra den første kommando til startsiden.

Forbindelsen konfigureres under **Indstillinger → Heym Work**. Fanen vises udelukkende for instansadministratorer angivet i `HEYM_ADMIN_EMAILS`.

| Felt | Funktion |
|------|----------|
| **Heym Work-adresse** | Placeringen, hvor Heym Work kører, for eksempel `https://work.example.com`. Login returnerer hertil. Tryk på **Gem**. |
| **Integrationsnøgle** | **Generer nøgle** opretter den nøgle, Heym Work anvender til hver anmodning til Heym. Den vises en enkelt gang med en kopieringsknap. Heym gemmer udelukkende dens hash. |
| **Aktivér Heym Work** | Tænder for forbindelsen. Kræver, at adresse og nøgle er angivet forinden. |
| **Branche- og teamudgaver** | Udgave til jura, uddannelse, finans, logistik, energi og e-handel samt udgaver til IT, salg, marketing og HR for virksomhedsteams åbner med sider, eksempeldata og workflows til dette arbejde. |

Åbn derefter Heym Work-adressen og afslut konfigurationen:

1. **Licens**: indtast licensnøglen modtaget fra Heym-teamet.
2. **Heym**: angiv Heym-adressen og integrationsnøglen.
3. **Ejer**: log ind med en konto, der er angivet som Heym Work-ejer.

Startsiden åbnes, klar til teamets arbejde.

### Rotation af nøglen

**Roter nøgle** erstatter integrationsnøglen. Heym Work ophører med at fungere, indtil den nye nøgle er indtastet der, og alle brugere logget på Heym Work logges ud. Anvend denne handling, hvis der er mistanke om lækage, eller hvis en medarbejder med adgang til nøglen fratræder.

### Deaktivering af forbindelsen

Slå **Aktivér Heym Work** fra for at afbryde forbindelsen. Heym Work vil derefter anmode om Heym-nøglen på ny. Heym fortsætter med at afvikle alle workflows, tidsplaner og webhooks under alle omstændigheder.

## Chat og MCP

Heyms [Chat-fane](../tabs/chat-tab.md#asking-about-heym-work), [`heym_chat` via MCP](../tabs/mcp-tab.md#heym-agent) og [A2A-agenten](./a2a.md) kan besvare spørgsmål om Heym Work: verdenen, flows, skills, Discover og Heym Works dokumentation. Heym Works egen Chat kører sine ture i Heym og får de samme svar.

- **Heym spørger Heym Work.** For hver chattur spørger Heym Heym Work, hvilke værktøjer den loggede person må bruge, og videresender derefter hvert kald. Heym Work afgør, hvad hver rolle må se, som på dets skærme.
- **Heym skal nå Heym Works adresse.** Heym kalder **Heym Work-adresse** fra Indstillinger → Heym Work. Når Heym ikke kan nå den, siger chatten, at Heym Work ikke svarer, og fortsætter uden det.
- **Hvert kald bærer et kortlivet token.** Heym signerer et token til personen, bundet til integrationsnøglen, gyldigt i fem minutter (35 minutter til at starte en Discover-søgning), og sender det i en header. Heym gemmer det ikke, og det virker ikke uden integrationsnøglen. Heym følger ikke omdirigeringer med det.
- **Heym Works skills kan læse Drive.** En skill, som Heym Work sender med en Chat-meddelelse eller sætter på en agent med **Use in Workflow**, får **Drive files** slået til, så dens Python kan læse personens Drive-filer, såsom dem der er vedhæftet i Heym Works Chat. Den læser kun det, som personen kan åbne.
- **Hvert kald revideres.** Heym skriver en `work.assistant_call`-linje til sin [revisionslogg](./audit.md) for hvert kald, og Heym Work registrerer kaldet i sin egen log.

## Sikkerhedsmodel

- **Enhver ændring går igennem Heym.** Heym Work indlæser de viste data fra Heym-databasen og sender hver handling over den nøglebeskyttede kanal til Heym, hvor Heym anvender sine egne adgangsregler. Heym Work opbevarer sine egne data i et separat `heym_work`-skema.
- **Nøglen er hashet ved hvile.** Heym sammenligner et hash af den fremlagte nøgle og gemmer aldrig selve nøglen i klartekst.
- **Log ind forbliver hos Heym.** Brugere logger ind via Heym med den valgte identitetsudbyder, når [SSO](./sso.md) er slået til.
- **Ændringer revideres.** Gemning af forbindelsen og rotation af nøglen skriver `work_integration.update`- og `work_integration.key_rotate`-linjer i [revisionsloggen](./audit.md).

## Licensering

Heym Work kræver en særskilt licensnøgle udstedt af Heym-teamet. Hver dag sender Heym Work sit licens-ID, et installations-ID, antallet af aktive brugere over de seneste 30 dage, det samlede antal medlemmer, antallet af kørsler inden for de seneste 24 timer samt Heym- og Heym Work-versionerne til heym.run. Indhold i workflows, input, output og legitimationsoplysninger forbliver altid på lokale servere.

Hvis den daglige synkronisering mislykkes i 30 dage, påbegyndes en frist på 14 dage, hvorefter Heym Work-brugerfladen vil anmode en Ejer om en nøgle. En prøveperiode løber frem til den sidste dag og genoptages, så snart Heym-teamet forlænger den (højst én prøveperiode pr. installation). Selve Heym fungerer ufortrødent videre gennem hele forløbet. Netværk uden internetadgang anvender en offline-licens via enterprise@heym.run.

## Videoer

Alle Heym Work-videoer findes samlet i [Heym Work-spillelisten](https://www.youtube.com/playlist?list=PLBLCDjFQgoPQ).

## Relaterede emner

- [Enterprise](./enterprise.md): Kommerciel licensering og support
- [Single Sign-On](./sso.md): Log ind-løsningen anvendt af Heym Work
- [Human-in-the-Loop](./human-in-the-loop.md): Gennemgangene vist i Heym Work
- [Revisionslogning](./audit.md): Hændelserne genereret ved forbindelsesændringer
- [Indstillinger](./user-settings.md): Placeringen af Heym Work-fanen
